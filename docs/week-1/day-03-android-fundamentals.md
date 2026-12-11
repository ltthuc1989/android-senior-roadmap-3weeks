# Day 03 — Android Fundamentals + Process/Memory

> **Thời lượng:** 10h | **Mục tiêu:** Nắm vững lifecycle, process death, modern Services, WorkManager.

## 🎯 Mục tiêu học được

- Phân biệt config change, process death, Activity restart
- Dùng SavedStateHandle đúng cách
- Modern background work: WorkManager vs Services vs Coroutines
- Memory leak patterns + LeakCanary
- Lifecycle-aware components (`DefaultLifecycleObserver`)

## 🆕 What's new 2024-2026

| Trước | Hiện tại |
|-------|---------|
| Service background cho work dài | ❌ Bị kill từ Android 8+ → **WorkManager** |
| `IntentService` | ❌ Deprecated → `JobIntentService` cũng deprecated → `WorkManager` |
| `BroadcastReceiver` dynamic/static | Static restricted từ Android 8, chỉ 1 số action system |
| `Handler(Looper.getMainLooper())` | ✅ Vẫn OK, nhưng prefer coroutines |
| `onSaveInstanceState` Bundle | Vẫn OK, nhưng ViewModel + SavedStateHandle hay hơn |
| Android 14 Foreground Service types | Phải khai báo `foregroundServiceType` trong manifest |
| Predictive back gesture | Android 13+ opt-in, 14 default |
| `onBackPressed` | Deprecated → `OnBackPressedCallback` |
| Permissions | Granular media permissions Android 13+ (`READ_MEDIA_IMAGES`, etc.) |

## 📚 Lý thuyết (07:00–10:00)

### 1. Lifecycle depth (60p)

```
Activity: onCreate → onStart → onResume → onPause → onStop → onDestroy
Fragment: + onCreateView → onViewCreated → onViewDestroyed
Process: Foreground → Visible → Service → Cached → Empty (memory pressure kills low priority first)
```

| Scenario | Activity call | ViewModel sống | Bundle giữ data |
|----------|---------------|---------------|-----------------|
| Rotation | onDestroy → onCreate | ✅ | ✅ (via onSaveInstanceState) |
| Config change khác | Same | ✅ | ✅ |
| Home pressed | onPause → onStop | ✅ | ✅ |
| Back pressed | onPause → onStop → onDestroy | ❌ cleared | ❌ |
| Process death (bg too long) | All methods not called next time | ❌ | ✅ (SavedStateHandle) |
| App crash | Terminated | ❌ | ❌ |

### 2. SavedStateHandle (30p)
```kotlin
@HiltViewModel
class ChatViewModel @Inject constructor(
    private val savedState: SavedStateHandle,
    private val repo: ChatRepository
) : ViewModel() {
    // Survives process death
    val draftMessage: StateFlow<String> = savedState.getStateFlow("draft", "")

    fun updateDraft(text: String) {
        savedState["draft"] = text
    }
}
```

### 3. Modern background work (45p)

| Task | Tool |
|------|------|
| Immediate, UI-driven | `viewModelScope` / Coroutine |
| Deferred, guaranteed | **WorkManager** |
| Need user attention | `ForegroundService` |
| Ongoing media/location | `ForegroundService` with type |
| One-time delayed | WorkManager `OneTimeWorkRequest` |
| Periodic | WorkManager `PeriodicWorkRequest` (min 15min) |

### 4. Memory leak patterns (45p)
- Static Context, static View
- Inner class non-static (holds outer reference)
- Handler + Message pending → activity leak
- Singleton giữ Activity Context → luôn dùng `applicationContext`
- Rx/Coroutine không cancel khi lifecycle gone
- Compose: `remember` giữ ref lambda capture outer

## 💻 Code thực chiến (10:00–16:00)

### Task 1 (2h): Process death demo
Tạo Activity với form 5 fields. Test:
1. Force stop process: `adb shell am kill com.example.app`
2. Mở Developer options → "Don't keep activities" → nhấn Home → mở lại
3. Observe: fields giữ được với SavedStateHandle, mất với local var

### Task 2 (2h): WorkManager chain
```kotlin
class UploadWorker(ctx: Context, params: WorkerParameters) : CoroutineWorker(ctx, params) {
    override suspend fun doWork(): Result {
        val fileUri = inputData.getString("uri") ?: return Result.failure()
        return try {
            api.upload(fileUri)
            Result.success()
        } catch (e: IOException) {
            if (runAttemptCount < 3) Result.retry() else Result.failure()
        }
    }
}

// Chain: compress → upload → notify
val compress = OneTimeWorkRequestBuilder<CompressWorker>().build()
val upload = OneTimeWorkRequestBuilder<UploadWorker>()
    .setConstraints(Constraints.Builder()
        .setRequiredNetworkType(NetworkType.UNMETERED)
        .build())
    .build()
val notify = OneTimeWorkRequestBuilder<NotifyWorker>().build()

WorkManager.getInstance(ctx)
    .beginWith(compress)
    .then(upload)
    .then(notify)
    .enqueue()
```

### Task 3 (2h): Lifecycle-aware component
```kotlin
class AnalyticsObserver(private val tracker: Tracker) : DefaultLifecycleObserver {
    override fun onStart(owner: LifecycleOwner) { tracker.startSession() }
    override fun onStop(owner: LifecycleOwner) { tracker.endSession() }
}

// Register in Activity
lifecycle.addObserver(AnalyticsObserver(tracker))
```

### Task 4 (1h): LeakCanary setup + intentional leak
```kotlin
// Create intentional leak
object Singleton {
    var activity: Activity? = null  // ❌ leak
}

class LeakyActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        Singleton.activity = this  // leak starts
    }
}
```
Run → rotate → see LeakCanary notification → fix bằng `applicationContext` hoặc clear on destroy.

### Task 5 (1h): OnBackPressedCallback
```kotlin
// Modern back handling in Fragment
override fun onViewCreated(view: View, saved: Bundle?) {
    super.onViewCreated(view, saved)
    val callback = object : OnBackPressedCallback(true) {
        override fun handleOnBackPressed() {
            if (hasUnsavedChanges()) showDiscardDialog()
            else isEnabled = false  // let system handle
        }
    }
    requireActivity().onBackPressedDispatcher.addCallback(viewLifecycleOwner, callback)
}
```

## 🧪 Bài tập đóng cửa (17:00–19:00)

1. Config change vs process death — ViewModel ứng xử ra sao? Bundle thế nào?
2. Khi nào `postValue` khác `setValue` trong LiveData? Race condition xảy ra thế nào?
3. ForegroundService Android 14+ cần khai báo gì? Vì sao?
4. WorkManager vs Coroutine trong `viewModelScope` — tiêu chí chọn?
5. Code sau có leak gì?
   ```kotlin
   class MyActivity : AppCompatActivity() {
       private val handler = Handler(Looper.getMainLooper())
       override fun onCreate(s: Bundle?) {
           super.onCreate(s)
           handler.postDelayed({ updateUI() }, 60_000)
       }
   }
   ```
6. `applicationContext` vs `this` (Activity) trong constructor singleton — khi nào mỗi cái?
7. Process priority: foreground, visible, service, cached — Android kill cái nào trước?
8. Granular media permissions Android 13+ — khác `READ_EXTERNAL_STORAGE` cũ thế nào?

## ✅ Checkpoint cuối ngày

- [ ] Vẽ ra lifecycle flow + process death trong 3 phút
- [ ] WorkManager chain chạy + retry hoạt động
- [ ] LeakCanary phát hiện + fix xong

## 🔗 Resources

- [Activity lifecycle](https://developer.android.com/guide/components/activities/activity-lifecycle)
- [Saved state module](https://developer.android.com/topic/libraries/architecture/viewmodel-savedstate)
- [WorkManager guide](https://developer.android.com/develop/background-work/background-tasks/persistent)
- [LeakCanary](https://square.github.io/leakcanary/)
- [Predictive back](https://developer.android.com/guide/navigation/custom-back/predictive-back-gesture)

---

## 📝 Interview questions về chủ đề này

- [Android Core — 03-android-core.md](../references/interview-questions/03-android-core.md)

(Xem [index đầy đủ](../references/interview-questions/README.md) — 120 Q&A bilingual + 33 bài thực hành pv)
