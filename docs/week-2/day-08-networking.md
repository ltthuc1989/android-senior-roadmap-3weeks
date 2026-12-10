# Day 08 — Networking: Retrofit + OkHttp

> **Thời lượng:** 10h | **Mục tiêu:** Networking production-grade — auth refresh, cache, error handling.

## 🎯 Mục tiêu

- Retrofit + OkHttp + Moshi/Kotlinx-serialization stack
- Interceptor pattern: logging, auth, cache
- Auth refresh không race condition
- Error handling: network vs HTTP vs parse
- Certificate pinning
- Ktor như alternative (KMP)

## 🆕 What's new 2024-2026

| Trước | Hiện tại |
|-------|---------|
| Gson | ❌ Deprecated → **Moshi** hoặc **kotlinx-serialization** |
| OkHttp logging | Interceptor + `HttpLoggingInterceptor.Level.BODY` |
| RxJava Retrofit adapter | ❌ Legacy → suspend Retrofit native support |
| Retrofit 2.x | 2.11+ stable, hoặc chuyển Ktor cho KMP |
| OkHttp 5 | Stable, kotlinized API |

## 📚 Lý thuyết (07:00–10:00)

### 1. Stack layers (45p)
```
Retrofit (type-safe REST)
    ↓
OkHttp (HTTP client, interceptor)
    ↓
Okio (I/O library)
```

### 2. Suspend Retrofit (30p)
```kotlin
interface ChatApi {
    @GET("chat/{id}/messages")
    suspend fun getMessages(@Path("id") id: String): List<MessageDto>

    @POST("chat/{id}/messages")
    suspend fun sendMessage(
        @Path("id") id: String,
        @Body message: MessageDto
    ): Response<MessageDto>  // Response<T> to access HTTP code
}
```

### 3. Interceptor chain (45p)
```kotlin
val okHttp = OkHttpClient.Builder()
    .addInterceptor(HttpLoggingInterceptor().apply {
        level = if (BuildConfig.DEBUG) HttpLoggingInterceptor.Level.BODY
                else HttpLoggingInterceptor.Level.NONE
    })
    .addInterceptor(AuthInterceptor(tokenStore))
    .authenticator(TokenRefreshAuthenticator(tokenStore, authApi))
    .addInterceptor(CacheInterceptor())
    .cache(Cache(cacheDir, 10 * 1024 * 1024))  // 10MB
    .connectTimeout(30, TimeUnit.SECONDS)
    .readTimeout(30, TimeUnit.SECONDS)
    .certificatePinner(pinner)
    .build()
```

### 4. Auth refresh pattern (60p) — câu hỏi pv hot

**Problem:** Khi 401, refresh token — nhiều request fail song song không được refresh nhiều lần.

```kotlin
class TokenRefreshAuthenticator @Inject constructor(
    private val tokenStore: TokenStore,
    private val authApi: AuthApi,
) : Authenticator {
    private val mutex = Mutex()

    override fun authenticate(route: Route?, response: Response): Request? {
        // responseCount prevent infinite loop
        if (responseCount(response) >= 2) return null

        val currentToken = tokenStore.accessToken ?: return null
        val failedWith = response.request.header("Authorization")?.removePrefix("Bearer ")

        return runBlocking {
            mutex.withLock {
                // Check if another thread already refreshed
                val latest = tokenStore.accessToken
                if (latest != null && latest != failedWith) {
                    return@withLock response.request.newBuilder()
                        .header("Authorization", "Bearer $latest")
                        .build()
                }
                // Refresh
                val newToken = try {
                    authApi.refresh(tokenStore.refreshToken!!).accessToken
                } catch (e: Exception) {
                    tokenStore.clear()
                    return@withLock null
                }
                tokenStore.accessToken = newToken
                response.request.newBuilder()
                    .header("Authorization", "Bearer $newToken")
                    .build()
            }
        }
    }

    private fun responseCount(response: Response): Int {
        var r: Response? = response
        var count = 1
        while (r?.priorResponse.also { r = it } != null) count++
        return count
    }
}
```

### 5. Error wrapping (30p)
```kotlin
sealed interface ApiResult<out T> {
    data class Success<T>(val data: T) : ApiResult<T>
    data class HttpError(val code: Int, val message: String) : ApiResult<Nothing>
    data class NetworkError(val throwable: Throwable) : ApiResult<Nothing>
    data class UnknownError(val throwable: Throwable) : ApiResult<Nothing>
}

suspend fun <T> safeApiCall(call: suspend () -> T): ApiResult<T> = try {
    ApiResult.Success(call())
} catch (e: HttpException) {
    ApiResult.HttpError(e.code(), e.message())
} catch (e: IOException) {
    ApiResult.NetworkError(e)
} catch (e: Exception) {
    ApiResult.UnknownError(e)
}
```

## 💻 Code thực chiến (10:00–16:00)

### Task 1 (2h): Build full API stack
- Retrofit + OkHttp + Moshi
- 3 endpoints: list/create/update
- Hilt module provide everything

### Task 2 (2h): Auth refresh + test
- Implement `TokenRefreshAuthenticator` như trên
- Test race condition: 3 request fail 401 cùng lúc → chỉ 1 refresh call

### Task 3 (1h): Certificate pinning
```kotlin
val pinner = CertificatePinner.Builder()
    .add("api.grab.com", "sha256/AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=")
    .add("api.grab.com", "sha256/BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB=")  // backup
    .build()
```

### Task 4 (1h): Cache strategy
```kotlin
@GET("news")
suspend fun getNews(
    @Header("Cache-Control") cacheControl: String = "public, max-age=60"
): List<News>

// Offline-friendly: force cache when no network
class OfflineInterceptor @Inject constructor(private val net: NetworkMonitor) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val request = if (!net.isConnected()) {
            chain.request().newBuilder()
                .cacheControl(CacheControl.Builder().onlyIfCached().maxStale(7, TimeUnit.DAYS).build())
                .build()
        } else chain.request()
        return chain.proceed(request)
    }
}
```

## 🧪 Bài tập đóng cửa (17:00–19:00)

1. `Authenticator` vs `Interceptor` — khi nào mỗi cái?
2. Race condition refresh token — giải thích + fix
3. Moshi vs kotlinx-serialization — pick cái nào cho KMP?
4. Certificate pinning: khi nào worth trade-off (phải update app khi cert đổi)?
5. OkHttp cache: `max-age` vs `max-stale` vs `only-if-cached`?
6. Ktor advantage so Retrofit?
7. gRPC vs REST cho mobile — khi nào?
8. Exponential backoff cho retry — code snippet.

## ✅ Checkpoint

- [ ] Full stack chạy
- [ ] Auth refresh race test pass
- [ ] Cert pinning setup OK

## 🔗 Resources

- [Retrofit docs](https://square.github.io/retrofit/)
- [OkHttp recipes](https://square.github.io/okhttp/recipes/)
- [Ktor client](https://ktor.io/docs/client-create-new-application.html)
- [Moshi vs kotlinx-serialization](https://proandroiddev.com/moshi-vs-kotlinx-serialization)
