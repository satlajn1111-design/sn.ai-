name: Build Debug APK

on:
  workflow_dispatch:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - name: Grant execute permission for gradlew
        run: chmod +x gradlew

      - name: Build Debug APK
        run: ./gradlew assembleDebug

      - name: Upload APK artifact
        uses: actions/upload-artifact@v4
        with:
          name: app-debug-apk
          path: app/build/outputs/apk/debug/app-debug.apk
package com.example.mycomposeapp

import android.app.DownloadManager
import android.content.Context
import android.net.Uri
import android.os.Environment
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.delay
import kotlinx.coroutines.withContext
import okhttp3.MediaType.Companion.toMediaType
import okhttp3.OkHttpClient
import okhttp3.Request
import okhttp3.RequestBody.Companion.toRequestBody
import org.json.JSONObject

data class JobResult(
    val jobId: String,
    val status: String,
    val downloadUrl: String?
)

object ClipApiClient {
    private val client = OkHttpClient()
    private const val BASE_URL = "https://your-backend.example.com" // तुमचा backend URL

    suspend fun createClipJob(
        videoUrl: String,
        prompt: String,
        clipSeconds: Int = 45,
        aspectRatio: String = "9:16",
        captions: Boolean = true
    ): Result<String> = withContext(Dispatchers.IO) {
        runCatching {
            val payload = JSONObject()
                .put("source_type", "authorized_url")
                .put("video_url", videoUrl)
                .put("prompt", prompt)
                .put("clip_seconds", clipSeconds)
                .put("aspect_ratio", aspectRatio)
                .put("captions", captions)

            val body = payload.toString()
                .toRequestBody("application/json; charset=utf-8".toMediaType())

            val request = Request.Builder()
                .url("$BASE_URL/jobs")
                .post(body)
                .build()

            client.newCall(request).execute().use { response ->
                if (!response.isSuccessful) {
                    error("Create job failed: HTTP ${response.code}")
                }
                val json = JSONObject(response.body?.string().orEmpty())
                json.optString("job_id").ifBlank { error("job_id missing") }
            }
        }
    }

    suspend fun pollUntilDone(
        jobId: String,
        maxAttempts: Int = 30,
        intervalMs: Long = 3000L,
        onStatus: (String) -> Unit = {}
    ): Result<String> = withContext(Dispatchers.IO) {
        runCatching {
            repeat(maxAttempts) { attempt ->
                val request = Request.Builder()
                    .url("$BASE_URL/jobs/$jobId")
                    .get()
                    .build()

                client.newCall(request).execute().use { response ->
                    if (!response.isSuccessful) {
                        error("Poll failed: HTTP ${response.code}")
                    }
                    val json = JSONObject(response.body?.string().orEmpty())
                    val status = json.optString("status", "processing")
                    withContext(Dispatchers.Main) {
                        onStatus("Job $jobId: $status (${attempt + 1}/$maxAttempts)")
                    }

                    when (status) {
                        "done" -> {
                            val url = json.optString("download_url")
                            if (url.isBlank()) error("download_url missing")
                            return@runCatching url
                        }
                        "failed" -> error(json.optString("error", "Clip generation failed"))
                    }
                }
                delay(intervalMs)
            }
            error("Timed out waiting for clip")
        }
    }

    fun startDownload(context: Context, downloadUrl: String, fileName: String = "kixy_clip.mp4") {
        val request = DownloadManager.Request(Uri.parse(downloadUrl))
            .setTitle(fileName)
            .setDescription("Downloading generated clip")
            .setNotificationVisibility(DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED)
            .setDestinationInExternalPublicDir(Environment.DIRECTORY_DOWNLOADS, fileName)

        val manager = context.getSystemService(Context.DOWNLOAD_SERVICE) as DownloadManager
        manager.enqueue(request)
    }
}
