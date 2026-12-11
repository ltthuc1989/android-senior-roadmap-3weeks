# Android Core — Interview Questions

*Lifecycle, Services, Intents, Context, Handler, process death.*

**Questions:** 10

← [Back to index](README.md) | [Repo root](../../../README.md)

---

### Q019. Giải thích lifecycle Activity khi xoay màn hình. onSaveInstanceState chạy khi nào?
**EN:** Explain Activity lifecycle during rotation; when is onSaveInstanceState called?

**Source:** [Glassdoor (via search summary — direct 403)](https://www.glassdoor.co.nz/Interview/Grab-Senior-Developer-Interview-Questions-EI_IE958580.0,4_KO5,21.htm) — 2024, ⚠️ medium-confidence
**Quote:** *"Android activity lifecycle (reported topic in Grab Android interview reviews)"*
**Asked at:** Grab
**Difficulty:** ⭐ (easy)
**Related reading:** [day-03-android-fundamentals.md](../../week-1/day-03-android-fundamentals.md)

#### 🇻🇳 Trả lời

Rotation: onPause→onSaveInstanceState→onStop→onDestroy→onCreate(bundle)→onStart→onRestoreInstanceState→onResume. onSaveInstanceState chạy trước onStop (API 28+).

**Điểm interviewer hay đào sâu:**
- configChanges attribute trade-off
- ViewModel surviving rotation
- SavedStateHandle vs Bundle size limit

#### 🇬🇧 Answer

Rotate: onPause→onSaveInstanceState→onStop→onDestroy→onCreate(savedBundle)→onStart→onRestoreInstanceState→onResume. API 28+ saves before onStop.

**What interviewers probe deeper:**
- configChanges attribute trade-off
- ViewModel surviving rotation
- SavedStateHandle vs Bundle size limit

#### 🪤 Trap / common wrong answer

> Relying on onSaveInstanceState for large data — TransactionTooLargeException.

#### 🔗 Follow-up questions

- *configChanges attribute trade-off?*
- *ViewModel surviving rotation?*
- *SavedStateHandle vs Bundle size limit?*

---

### Q020. Process death là gì? Làm thế nào xử lý khi app bị kill nhưng Activity được restore?
**EN:** What is process death and how do you handle restoration?

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#android) — 2024, ✅ high-confidence
**Quote:** *"What is process death?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-03-android-fundamentals.md](../../week-1/day-03-android-fundamentals.md)

#### 🇻🇳 Trả lời

OS kill process khi low mem; Activity state restore qua Bundle + SavedStateHandle; test bằng Don't Keep Activities + kill process via adb; reload từ source of truth.

**Điểm interviewer hay đào sâu:**
- SavedStateHandle in ViewModel
- DataStore vs SharedPreferences for recovery
- Application.onCreate re-run

#### 🇬🇧 Answer

OS kills process under memory pressure; Activity re-created via Bundle+SavedStateHandle; test with Don't Keep Activities + adb kill; always reload from source-of-truth.

**What interviewers probe deeper:**
- SavedStateHandle in ViewModel
- DataStore vs SharedPreferences for recovery
- Application.onCreate re-run

#### 🪤 Trap / common wrong answer

> Assuming singletons survive process death — they don't.

#### 🔗 Follow-up questions

- *SavedStateHandle in ViewModel?*
- *DataStore vs SharedPreferences for recovery?*
- *Application.onCreate re-run?*

---

### Q021. ViewModel sống đến bao giờ? Khi nào bị huỷ? Cơ chế internal?
**EN:** How does ViewModel work internally and when is it cleared?

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#android) — 2024, ✅ high-confidence
**Quote:** *"What is ViewModelScope and How does it work internally?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-03-android-fundamentals.md](../../week-1/day-03-android-fundamentals.md)

#### 🇻🇳 Trả lời

Stored in ViewModelStore gắn với ViewModelStoreOwner (Activity/Fragment/NavBackStackEntry); survive rotation; cleared khi owner finish (not isChangingConfigurations).

**Điểm interviewer hay đào sâu:**
- viewModelScope cancellation on clear
- Hilt @HiltViewModel scoping
- shared ViewModel between Fragments

#### 🇬🇧 Answer

Held in ViewModelStore keyed to StoreOwner; survives config change via NonConfigurationInstances; onCleared on finish.

**What interviewers probe deeper:**
- viewModelScope cancellation on clear
- Hilt @HiltViewModel scoping
- shared ViewModel between Fragments

#### 🪤 Trap / common wrong answer

> Leaking Context/View refs into ViewModel — memory leak across rotation.

#### 🔗 Follow-up questions

- *viewModelScope cancellation on clear?*
- *Hilt @HiltViewModel scoping?*
- *shared ViewModel between Fragments?*

---

### Q022. Service vs IntentService vs ForegroundService vs WorkManager — chọn cái nào khi nào?
**EN:** Service vs IntentService vs ForegroundService vs WorkManager — when to choose?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android) — 2024, ✅ high-confidence
**Quote:** *"Service vs IntentService"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-03-android-fundamentals.md](../../week-1/day-03-android-fundamentals.md)

#### 🇻🇳 Trả lời

Service: background, dễ bị kill. ForegroundService: user-visible notif, không bị kill lúc idle. WorkManager: deferrable constraint-based, guaranteed exec. IntentService deprecated (replace by JobIntentService/WorkManager).

**Điểm interviewer hay đào sâu:**
- foregroundServiceType requirement API 34+
- WorkManager retry backoff
- ExpeditedWorkRequest cost

#### 🇬🇧 Answer

Service: generic bg. ForegroundService: user-visible, needs type + notif. WorkManager: deferrable, constraint-based, guaranteed. IntentService: deprecated.

**What interviewers probe deeper:**
- foregroundServiceType requirement API 34+
- WorkManager retry backoff
- ExpeditedWorkRequest cost

#### 🪤 Trap / common wrong answer

> Using plain Service for long-running work on Android 8+ — killed in minutes.

#### 🔗 Follow-up questions

- *foregroundServiceType requirement API 34+?*
- *WorkManager retry backoff?*
- *ExpeditedWorkRequest cost?*

---

### Q023. Handler, Looper, MessageQueue hoạt động thế nào? Vì sao chỉ UI thread default có Looper?
**EN:** Explain Handler, Looper, MessageQueue — why does only the UI thread have a Looper by default?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android) — 2024, ✅ high-confidence
**Quote:** *"Explain Looper, Handler, and HandlerThread."*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-03-android-fundamentals.md](../../week-1/day-03-android-fundamentals.md)

#### 🇻🇳 Trả lời

Looper chạy vòng lặp đọc Message từ MessageQueue, delegate tới Handler. UI thread tự prepare Looper trong ActivityThread; worker thread phải Looper.prepare() hoặc dùng HandlerThread.

**Điểm interviewer hay đào sâu:**
- Choreographer and frame pulse
- IdleHandler use
- HandlerThread lifecycle

#### 🇬🇧 Answer

Looper pumps MessageQueue, dispatches Messages to Handlers. ActivityThread prepares the main Looper; worker threads must Looper.prepare() or use HandlerThread.

**What interviewers probe deeper:**
- Choreographer and frame pulse
- IdleHandler use
- HandlerThread lifecycle

#### 🪤 Trap / common wrong answer

> Posting to a Handler of a dead HandlerThread — messages silently dropped.

#### 🔗 Follow-up questions

- *Choreographer and frame pulse?*
- *IdleHandler use?*
- *HandlerThread lifecycle?*

---

### Q024. Context có bao nhiêu loại? Pass Activity vs Application Context sai hậu quả gì?
**EN:** What is Context? Activity vs Application vs Service context — what breaks if you use the wrong one?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android) — 2024, ✅ high-confidence
**Quote:** *"What is `Context`? How is it used?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-03-android-fundamentals.md](../../week-1/day-03-android-fundamentals.md)

#### 🇻🇳 Trả lời

Application: process lifetime; Activity: UI + theme; Service: no UI. Giữ Activity ref trong singleton → leak. Gọi startActivity từ App context → cần FLAG_ACTIVITY_NEW_TASK.

**Điểm interviewer hay đào sâu:**
- ApplicationContext @Qualifier Hilt
- View.context vs itemView.context in RecyclerView
- Theme inflation from app context

#### 🇬🇧 Answer

Application lives for process; Activity carries theme/UI; Service has no UI. Leaking Activity causes memory leak; startActivity from app context needs NEW_TASK flag.

**What interviewers probe deeper:**
- ApplicationContext @Qualifier Hilt
- View.context vs itemView.context in RecyclerView
- Theme inflation from app context

#### 🪤 Trap / common wrong answer

> Injecting Activity context into singleton via Hilt — leak on rotation.

#### 🔗 Follow-up questions

- *ApplicationContext @Qualifier Hilt?*
- *View.context vs itemView.context in RecyclerView?*
- *Theme inflation from app context?*

---

### Q025. ANR là gì? Làm sao reproduce và chẩn đoán?
**EN:** What is ANR — how to prevent, reproduce, and diagnose?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android) — 2024, ✅ high-confidence
**Quote:** *"What is ANR? How can the ANR be prevented?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-03-android-fundamentals.md](../../week-1/day-03-android-fundamentals.md)

#### 🇻🇳 Trả lời

Input ANR 5s / FG service 20s / BroadcastReceiver 10s. Reproduce: StrictMode + Debug.waitForDebugger. Chẩn đoán: /data/anr/traces.txt, Android Vitals, Perfetto trace, sampled main-thread stack.

**Điểm interviewer hay đào sâu:**
- Vitals user-perceived ANR metric 2025
- SharedPreferences.commit on main
- deadlock inside Handler

#### 🇬🇧 Answer

Input 5s / FG service 20s / Broadcast 10s. StrictMode + Vitals ANR dashboard + Perfetto traces + anr/traces.txt.

**What interviewers probe deeper:**
- Vitals user-perceived ANR metric 2025
- SharedPreferences.commit on main
- deadlock inside Handler

#### 🪤 Trap / common wrong answer

> Blaming slow network — ANR is main-thread blocking not slow IO.

#### 🔗 Follow-up questions

- *Vitals user-perceived ANR metric 2025?*
- *SharedPreferences.commit on main?*
- *deadlock inside Handler?*

---

### Q026. setValue vs postValue trong LiveData — race condition nào có thể xảy ra?
**EN:** Difference between setValue and postValue in LiveData?

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#android) — 2024, ✅ high-confidence
**Quote:** *"What is the difference between setValue and postValue in LiveData?"*
**Asked at:** Generic
**Difficulty:** ⭐ (easy)
**Related reading:** [day-03-android-fundamentals.md](../../week-1/day-03-android-fundamentals.md)

#### 🇻🇳 Trả lời

setValue sync main thread; postValue post qua Handler, coalesce nhiều update thành 1. Race: nhiều postValue nhanh → chỉ observer thấy giá trị cuối.

**Điểm interviewer hay đào sâu:**
- LiveData vs StateFlow migration
- MediatorLiveData
- distinctUntilChanged built-in?

#### 🇬🇧 Answer

setValue synchronous main thread; postValue schedules via Handler, coalesces rapid updates — observers only see final value.

**What interviewers probe deeper:**
- LiveData vs StateFlow migration
- MediatorLiveData
- distinctUntilChanged built-in?

#### 🪤 Trap / common wrong answer

> Mixing setValue from bg thread — crashes.

#### 🔗 Follow-up questions

- *LiveData vs StateFlow migration?*
- *MediatorLiveData?*
- *distinctUntilChanged built-in??*

---

### Q027. Serializable vs Parcelable khác nhau gì? Kotlin @Parcelize làm gì?
**EN:** Serializable vs Parcelable — differences and @Parcelize?

**Source:** [anandwana001/android-interview (GitHub)](https://github.com/anandwana001/android-interview#android) — 2024, ✅ high-confidence
**Quote:** *"Difference between Serializable and Parcelable? What are the disadvantages of Serializable?"*
**Asked at:** Generic
**Difficulty:** ⭐ (easy)
**Related reading:** [day-03-android-fundamentals.md](../../week-1/day-03-android-fundamentals.md)

#### 🇻🇳 Trả lời

Serializable: reflection, chậm, nhiều garbage. Parcelable: manual marshalling, nhanh. @Parcelize (kotlin-parcelize) sinh code tự động.

**Điểm interviewer hay đào sâu:**
- Bundle size limits
- custom @TypeParceler
- safe-args for compile-time safety

#### 🇬🇧 Answer

Serializable uses reflection (slow, garbage); Parcelable manual marshalling (fast); @Parcelize generates it.

**What interviewers probe deeper:**
- Bundle size limits
- custom @TypeParceler
- safe-args for compile-time safety

#### 🪤 Trap / common wrong answer

> Passing large Parcelable via Intent — TransactionTooLargeException over 1MB Binder limit.

#### 🔗 Follow-up questions

- *Bundle size limits?*
- *custom @TypeParceler?*
- *safe-args for compile-time safety?*

---

### Q028. Push notification FCM flow từ server → device → app. Token xử lý thế nào?
**EN:** Explain the Android push notification system (FCM) end-to-end.

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android) — 2024, ✅ high-confidence
**Quote:** *"Explain the Android push notification system?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-03-android-fundamentals.md](../../week-1/day-03-android-fundamentals.md)

#### 🇻🇳 Trả lời

Server → FCM endpoint với device token → Google push qua persistent socket → FirebaseMessagingService.onMessageReceived. Token rotate → onNewToken, phải đồng bộ lên server.

**Điểm interviewer hay đào sâu:**
- notification channel requirement API 26+
- high-priority data msg limits
- Android 13 POST_NOTIFICATIONS runtime permission

#### 🇬🇧 Answer

Server→FCM→persistent socket→FirebaseMessagingService.onMessageReceived. Token rotates→onNewToken→sync to server.

**What interviewers probe deeper:**
- notification channel requirement API 26+
- high-priority data msg limits
- Android 13 POST_NOTIFICATIONS runtime permission

#### 🪤 Trap / common wrong answer

> Relying on data-only payload while app killed — not shown without foreground service.

#### 🔗 Follow-up questions

- *notification channel requirement API 26+?*
- *high-priority data msg limits?*
- *Android 13 POST_NOTIFICATIONS runtime permission?*

---

## 🧪 Self-check

- [ ] Tôi đã trả lời được 10/10 câu không nhìn hint
- [ ] Tôi đã mock đọc EN answer của ≥50% câu, tự nhiên < 90 giây mỗi câu
- [ ] Tôi biết ≥1 follow-up cho mỗi câu khi interviewer đào sâu

← [Back to index](README.md)
