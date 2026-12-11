# Live Coding — Mock Transcripts (5 sessions)

5 mock live-coding sessions đầy đủ: problem → clarifying → think-aloud → code → complexity → follow-ups → grading rubric.

← [Back to index](README.md)

---

> **Cách luyện:** Mở timer 45 phút. ĐỌC problem statement, che phần còn lại. Viết code vào editor khác (không copy từ transcript). Think-aloud bằng English (ghi âm nếu có thể). Sau 45 phút mở transcript so sánh với Phase 2 narration + Phase 3 solution + Phase 7 rubric để tự chấm.

---

## Session 1: LRU cache with TTL (Grab TLRU variant)

**Setup:** Difficulty ⭐⭐⭐ | Kotlin stdlib + coroutines | 45 min
**Source context:** Grab Engineering blog — [Project Bonsai TLRU for geo-cache](https://engineering.grab.com/project-bonsai) describes a time-aware LRU (TLRU) where entries also expire by TTL. Classic interview variant.

### Problem statement

> Implement an LRU cache in Kotlin with capacity N **and** per-entry TTL in milliseconds. `get(key)` returns the value if present and not expired; otherwise null and evicts the stale entry. `put(key, value, ttlMs)` inserts, evicting LRU if over capacity. Thread-safe for concurrent reads/writes.

### Phase 1 — Clarifying questions

- **Candidate:** "Should TTL be absolute expiration time or sliding (reset on each get)?"
- Interviewer: "Absolute — set at `put` time."
- **Candidate:** "Thread-safety level — do we need lock-free (reads common) or coarse lock is OK?"
- Interviewer: "Coarse single lock is fine for V1. Discuss optimization at the end."
- **Candidate:** "On `get` of expired key, should I return null AND remove, or just return null?"
- Interviewer: "Return null and evict — we don't want zombie entries bloating size."
- **Candidate:** "Memory-bound or latency-bound? Any size per entry?"
- Interviewer: "Memory-bound. Assume small values (< 1KB)."

### Phase 2 — Think-aloud

> *"LRU alone is `LinkedHashMap(accessOrder = true)`. The TTL layer is the twist. Two designs:*
>
> *(a) **Lazy expiration** — keep `expiresAt` next to the value; check only when `get()` or `put()` touches it. Pro: no background thread. Con: expired entries bloat memory until touched.*
>
> *(b) **Active sweep** — background coroutine periodically scans + evicts. Pro: bounded memory. Con: more complexity, dispatcher overhead.*
>
> *For an interview V1 I'd go **lazy** — simpler, meets the contract. Mention active sweep as follow-up for 'memory-strict' environments like Grab's low-end India/Vietnam fleet.*
>
> *Thread-safety: `LinkedHashMap` is not synchronized. Wrap with `Mutex` (coroutine-friendly) or `synchronized`. I'll go `Mutex` to keep it suspend-aware — interview signal that we're coroutine-native. Complexity O(1) amortized — `LinkedHashMap` keeps that."*

### Phase 3 — Code solution

```kotlin
class TtlLruCache<K : Any, V : Any>(
    private val capacity: Int,
    private val clock: () -> Long = { System.currentTimeMillis() }
) {
    private data class Entry<V>(val value: V, val expiresAt: Long)

    private val map = object : LinkedHashMap<K, Entry<V>>(capacity, 0.75f, true) {
        override fun removeEldestEntry(eldest: Map.Entry<K, Entry<V>>?) = size > capacity
    }
    private val mutex = kotlinx.coroutines.sync.Mutex()

    suspend fun get(key: K): V? = mutex.withLock {
        val entry = map[key] ?: return null
        if (entry.expiresAt <= clock()) {
            map.remove(key)
            return null
        }
        entry.value
    }

    suspend fun put(key: K, value: V, ttlMs: Long) = mutex.withLock {
        require(ttlMs > 0) { "ttlMs must be positive" }
        map[key] = Entry(value, clock() + ttlMs)
    }

    suspend fun size(): Int = mutex.withLock { map.size }
}
```

### Phase 4 — Complexity

- **Time:** `get`, `put` = O(1) amortized (LinkedHashMap).
- **Space:** O(capacity).
- Lock contention: single `Mutex` = sequential critical section. For heavy read workloads, swap to `ReadWriteLock` or segmented locks (see follow-up 2).

### Phase 5 — Edge cases to mention

- `ttlMs <= 0` → reject (require).
- Clock skew / monotonic clock — use `System.nanoTime()` style monotonic to avoid NTP jumps breaking TTL in prod. (`System.currentTimeMillis()` is wall clock; demo only.)
- Overflow: `clock() + ttlMs` — check `Long` overflow for very large TTL (practically fine but worth mentioning).
- Null values: generic constraint `V : Any` disallows nullable — explain if interviewer asks.

### Phase 6 — Interviewer follow-ups

- **Follow-up 1:** "What if get() is called 10K times/s and put() rarely?" → Replace `Mutex` with `ReentrantReadWriteLock`, but then `LinkedHashMap.accessOrder` needs write lock on get (it mutates order). Trade-off: lose access-order tracking, or batch access updates off-lock. Alternative: **Caffeine** library in prod — W-TinyLFU + async evictions, well-tested.
- **Follow-up 2:** "Make it memory-strict — expired entries must be evicted within 1s even if not touched." → Add active sweep: `scope.launch { while (isActive) { delay(1_000); sweep() } }`. Must shutdown via `scope.cancel()` in cache close().
- **Follow-up 3 (hardest):** "Design for 1M entries, distributed across 3 processes. What changes?" → Signal awareness: shift to **Caffeine local + Redis/Memcached shared** with consistent hashing; invalidation via Pub/Sub on key change; cache-aside pattern + negative caching for 404s. Mention CAP trade-offs.

### Phase 7 — Grading rubric

- ✅ **Must-have:** Correct TTL semantics (expired → null + evict); LinkedHashMap access-order; O(1); thread-safety wrapping; input validation.
- ⭐ **Senior-signal:** Mentions lazy vs active sweep trade-off upfront; uses `Mutex` (coroutine-aware) or justifies synchronized; discusses clock choice (wall vs monotonic); mentions Caffeine in prod; proposes read-write lock for read-heavy workload WITHOUT just saying "ReentrantReadWriteLock" but explaining why access-order breaks it.
- ❌ **Fail-signal:** HashMap instead of LinkedHashMap (misses ordering); forgets to evict in `get()` on expired; no thread-safety; uses `GlobalScope` for sweep.

---

## Session 2: Design a rate limiter class

**Setup:** Difficulty ⭐⭐ | Kotlin + coroutines | 45 min
**Source context:** Standard distributed systems question, variant very common in BigTech Android pv (adapted for client-side).

### Problem statement

> Implement a client-side rate limiter in Kotlin: no more than **N requests per T seconds**. `suspend fun acquire()` suspends until a permit is available. Must be thread-safe. Prefer precision over latency (OK to suspend briefly rather than drop).

### Phase 1 — Clarifying

- **C:** "Sliding window or fixed window?" → **Interviewer:** "Sliding — fixed window has edge effects (burst at boundary)."
- **C:** "If a request is cancelled while waiting, must the permit be returned?" → "Yes, cancellation must not leak permits."
- **C:** "Max concurrent waiters?" → "Assume bounded by caller's coroutine count — don't overthink queue cap."

### Phase 2 — Think-aloud

> *"Three classic approaches:*
>
> *1. **Token bucket** — tokens refill at rate N/T, each acquire takes one. Allows bursts up to bucket size. Good for throughput-smoothing.*
>
> *2. **Sliding window log** — store timestamps of last N requests; new acquire checks if oldest is older than T ago. Precise, but memory grows with N.*
>
> *3. **Sliding window counter** — approximate with two buckets (current + previous), weighted by position in window. Memory O(1). Lose some precision at boundaries.*
>
> *Interviewer wants precision → **sliding window log**. Memory bounded by N. Use `ArrayDeque<Long>` + `Mutex` for thread-safety. Cancellation-safe: `Mutex.withLock` releases on cancellation automatically.*
>
> *Suspension: if full, compute `delayUntilOldestExpires` and `delay()`. Loop in case of race (another waiter claimed the slot)."*

### Phase 3 — Code

```kotlin
class SlidingWindowRateLimiter(
    private val maxRequests: Int,
    private val windowMs: Long,
    private val clock: () -> Long = { System.currentTimeMillis() }
) {
    private val timestamps = ArrayDeque<Long>()
    private val mutex = kotlinx.coroutines.sync.Mutex()

    suspend fun acquire() {
        while (true) {
            val waitMs = mutex.withLock {
                val now = clock()
                // evict expired
                while (timestamps.isNotEmpty() && timestamps.first() <= now - windowMs) {
                    timestamps.removeFirst()
                }
                if (timestamps.size < maxRequests) {
                    timestamps.addLast(now)
                    return
                }
                // next slot opens when oldest expires
                timestamps.first() + windowMs - now
            }
            if (waitMs > 0) kotlinx.coroutines.delay(waitMs)
        }
    }
}
```

### Phase 4 — Complexity

- **Time:** O(expired count) per acquire — amortized O(1) if bursts don't exceed window.
- **Space:** O(maxRequests).
- `delay()` is non-blocking — doesn't hold the lock.

### Phase 5 — Edge cases

- Two coroutines wake at the same time after delay → one gets the slot, other loops. Loop is correct.
- Clock going backward (NTP sync) → monotonic clock in prod.
- `maxRequests = 0` or `windowMs <= 0` → `require()` with meaningful error.
- Cancellation during `delay()` → `CancellationException` propagates, no permit consumed. Correct.

### Phase 6 — Follow-ups

- **F1:** "Add token bucket mode alongside sliding window." → Introduce `interface RateLimiter { suspend fun acquire() }`; implement both; let caller inject.
- **F2:** "Distribute across 3 clients hitting the same server-side quota." → Client-side rate-limiting is best-effort; server must enforce truth. Options: (a) coordinate via Redis `INCR` + TTL; (b) exponential backoff on 429 responses; (c) prefer server telling client via `Retry-After` header.
- **F3:** "Measure fairness — one aggressive caller shouldn't starve others." → Switch to a queue-based implementation: `Channel<Unit>` with buffered permits + refiller coroutine. FIFO guarantees fairness.

### Phase 7 — Rubric

- ✅ Must-have: correct expiry eviction before size check; `Mutex` thread-safety; loop after delay.
- ⭐ Senior: explains sliding log vs counter trade-off explicitly; monotonic clock caveat; mentions server-side truth in distributed setting.
- ❌ Fail: forgets to release lock before `delay()` (deadlock); uses `Thread.sleep()` instead of `delay()`; no cancellation handling.

---

## Session 3: Parse JSON into nested data class without libraries

**Setup:** Difficulty ⭐⭐⭐ | Pure Kotlin stdlib — no Moshi/Gson/kotlinx.serialization | 45 min
**Source context:** Appears on [tauqir295 interview prep bank](https://tauqir295.github.io/android-interview-prep/) and similar. Tests parser hand-rolling, not library knowledge.

### Problem statement

> Parse a JSON string into a `User(id: Long, name: String, email: String?, addresses: List<Address>)` where `Address(street: String, zip: String)`. No external library. Handle invalid JSON gracefully (throw with position).

### Phase 1 — Clarifying

- **C:** "Does JSON follow strict RFC 8259 — no comments, no trailing commas?" → "Yes, strict."
- **C:** "Input size max?" → "Small, in-memory. No streaming needed."
- **C:** "Field order guaranteed?" → "No — object keys can appear in any order."
- **C:** "Unknown keys → ignore or fail?" → "Ignore."

### Phase 2 — Think-aloud

> *"Need a recursive-descent parser. Tokenize first (position-aware for errors), then parse tokens into a generic `JsonValue` sealed class, then map to data class.*
>
> *Alternative: skip the intermediate tree, go straight from characters to data class. More efficient but less reusable. For interview, intermediate tree shows cleaner design — I'll go that way, mention optimization later.*
>
> *Tokens: LBRACE, RBRACE, LBRACKET, RBRACKET, COLON, COMMA, STRING, NUMBER, TRUE, FALSE, NULL. Whitespace skipped.*
>
> *Grammar:*
>  - *`value = object | array | string | number | true | false | null`*
>  - *`object = '{' (string ':' value (',' ...)*) '}'`*
>  - *`array = '[' (value (',' ...)*) ']'`*
>
> *Error reporting: carry `(line, col)` through tokenizer."*

### Phase 3 — Code (abbreviated — full version would be ~200 lines; interview expects core skeleton)

```kotlin
sealed class JsonValue {
    data class JObject(val fields: Map<String, JsonValue>) : JsonValue()
    data class JArray(val items: List<JsonValue>) : JsonValue()
    data class JString(val s: String) : JsonValue()
    data class JNumber(val n: Double) : JsonValue()
    data object JTrue : JsonValue()
    data object JFalse : JsonValue()
    data object JNull : JsonValue()
}

class JsonParser(private val src: String) {
    private var pos = 0

    fun parse(): JsonValue {
        skipWs()
        val v = parseValue()
        skipWs()
        require(pos == src.length) { "Trailing chars at pos=$pos" }
        return v
    }

    private fun parseValue(): JsonValue {
        skipWs()
        return when (peek()) {
            '{' -> parseObject()
            '[' -> parseArray()
            '"' -> JsonValue.JString(parseString())
            't', 'f' -> parseBool()
            'n' -> parseNull()
            else -> JsonValue.JNumber(parseNumber())
        }
    }

    private fun parseObject(): JsonValue.JObject {
        expect('{')
        val m = mutableMapOf<String, JsonValue>()
        skipWs()
        if (peek() == '}') { pos++; return JsonValue.JObject(m) }
        while (true) {
            skipWs()
            val key = parseString()
            skipWs(); expect(':')
            m[key] = parseValue()
            skipWs()
            when (peek()) {
                ',' -> pos++
                '}' -> { pos++; return JsonValue.JObject(m) }
                else -> error("Expected , or } at pos=$pos")
            }
        }
    }

    // parseArray, parseString, parseNumber, parseBool, parseNull, expect, peek, skipWs — similar pattern
    private fun peek(): Char = if (pos < src.length) src[pos] else error("EOF at pos=$pos")
    private fun skipWs() { while (pos < src.length && src[pos].isWhitespace()) pos++ }
    private fun expect(c: Char) { if (peek() != c) error("Expected '$c' at pos=$pos"); pos++ }

    // ... other methods
    private fun parseString(): String = TODO()
    private fun parseNumber(): Double = TODO()
    private fun parseArray(): JsonValue.JArray = TODO()
    private fun parseBool(): JsonValue = TODO()
    private fun parseNull(): JsonValue = TODO()
}

// Map JsonValue → User
fun jsonToUser(j: JsonValue): User {
    require(j is JsonValue.JObject) { "Expected object" }
    val id = (j.fields["id"] as? JsonValue.JNumber)?.n?.toLong() ?: error("id required")
    val name = (j.fields["name"] as? JsonValue.JString)?.s ?: error("name required")
    val email = (j.fields["email"] as? JsonValue.JString)?.s
    val addrs = (j.fields["addresses"] as? JsonValue.JArray)?.items?.map { jsonToAddress(it) } ?: emptyList()
    return User(id, name, email, addrs)
}
```

### Phase 4 — Complexity

- **Time:** O(n) in input length — single pass.
- **Space:** O(n) for the tree + O(depth) recursion.

### Phase 5 — Edge cases

- Escaped characters in strings (`\n`, `\"`, `\uXXXX`).
- Scientific notation numbers (`1.5e10`).
- Deep nesting → stack overflow at ~5K depth (JVM default). Mention iterative parsing for strict safety.
- UTF-8 surrogate pairs in `\uXXXX`.

### Phase 6 — Follow-ups

- **F1:** "Make it streaming — parse a 1GB file without loading all into memory." → Replace String with Reader; use SAX-like callback API: `onObjectStart()`, `onKey(k)`, `onValue(v)`, `onObjectEnd()`.
- **F2:** "Add compile-time safety — no reflection, no cast risk." → Kotlinx.serialization uses `@Serializable` + compiler plugin generates typed parsers. In interview, mention this is why we have libraries.
- **F3:** "Why would you ever write this by hand in prod?" → Rare: embedded systems, minimizing APK size (strip libraries), teaching. In production: always use a well-tested library (Moshi or kotlinx.serialization).

### Phase 7 — Rubric

- ✅ Must-have: tokenizer/parser separation clear; position-aware errors; handles all JSON types; maps to data class.
- ⭐ Senior: sealed class for JsonValue (signals ADT fluency); mentions streaming alternative; discusses library trade-off (why we normally use Moshi).
- ❌ Fail: parses by regex (misses nested); no error positions; infinite loop on unexpected char.

---

## Session 4: Debounce + throttle Flow operator

**Setup:** Difficulty ⭐⭐⭐ | Kotlin Coroutines + Flow | 45 min
**Source context:** Grab Message Center chat uses debounced typing indicators; classic Flow operator question.

### Problem statement

> Implement two custom Flow operators WITHOUT using built-in `debounce`/`sample`:
> 1. `fun <T> Flow<T>.myDebounce(timeoutMs: Long): Flow<T>` — emit after `timeoutMs` of silence from source.
> 2. `fun <T> Flow<T>.myThrottleFirst(windowMs: Long): Flow<T>` — emit first item, suppress following for windowMs.

### Phase 1 — Clarifying

- **C:** "If source completes with pending debounced item, should we emit it?" → "Yes, flush on completion."
- **C:** "On downstream cancellation, must upstream cancel promptly?" → "Yes, standard cold Flow contract."
- **C:** "Test strategy — use `kotlinx-coroutines-test` virtual time?" → "Not required but bonus."

### Phase 2 — Think-aloud

> *"Debounce: need to track last item + a timer job. When new item arrives, cancel pending emit, schedule new one for `timeoutMs`. On source completion, emit any pending.*
>
> *Throttle-first: accept first item immediately, set a `windowEnds` timestamp, drop subsequent items until `windowEnds` reached.*
>
> *Both are cold Flows — must use `channelFlow` because we need concurrent producer (source collect) + emitter (timer). `flow { }` single-threaded won't work."*

### Phase 3 — Code

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.channels.*
import kotlinx.coroutines.flow.*

fun <T> Flow<T>.myDebounce(timeoutMs: Long): Flow<T> = channelFlow {
    require(timeoutMs > 0)
    var pendingJob: Job? = null
    var lastItem: T? = null

    collect { item ->
        lastItem = item
        pendingJob?.cancel()
        pendingJob = launch {
            delay(timeoutMs)
            @Suppress("UNCHECKED_CAST")
            send(lastItem as T)
        }
    }
    // Source done — await pending emit
    pendingJob?.join()
}

fun <T> Flow<T>.myThrottleFirst(windowMs: Long): Flow<T> = channelFlow {
    require(windowMs > 0)
    var windowEnds = 0L
    collect { item ->
        val now = System.currentTimeMillis()
        if (now >= windowEnds) {
            windowEnds = now + windowMs
            send(item)
        }
    }
}
```

### Phase 4 — Complexity

- **Time:** O(1) per item for both.
- **Space:** O(1) — single pending job / timestamp.

### Phase 5 — Edge cases

- Cancellation mid-debounce: `channelFlow` propagates cancellation; `pendingJob` is a child, cancels automatically.
- `null` items in debounce: avoid `T?` pattern — use a sentinel or `Optional`. (Shown here with UNCHECKED_CAST — not ideal but passes for non-null generics.)
- Monotonic clock for throttle (`System.nanoTime()` div 1M) in prod.
- `timeoutMs = 0` → equivalent to just forwarding; validate.

### Phase 6 — Follow-ups

- **F1:** "Write a unit test using virtual time." → `runTest { flow { emit(1); delay(50); emit(2) }.myDebounce(100).test { ... } }`. Virtual scheduler advances deterministically. Use Turbine library for Flow assertions.
- **F2:** "Compare to stdlib `debounce` — any correctness gap?" → Stdlib uses `scope.coroutineContext` scheduler; handles null-safe emits via sentinels; uses monotonic time source. Our version is pedagogical.
- **F3:** "Add `myThrottleLatest` — emit last item in each window." → Different pattern: start timer on first, track last, emit last when timer fires, repeat.

### Phase 7 — Rubric

- ✅ Must-have: `channelFlow` (not `flow { }`); cancel pending on new item; flush pending on completion.
- ⭐ Senior: discusses null-handling risk explicitly; mentions virtual-time test strategy; monotonic clock caveat.
- ❌ Fail: uses `flow { }` + `GlobalScope.launch` (leak); forgets to cancel pending job (emits stale item).

---

## Session 5: Ride-matching — nearest driver (mini system)

**Setup:** Difficulty ⭐⭐⭐ | Kotlin + algorithm | 45 min
**Source context:** Direct Grab product domain — ride-matching is a published Grab Engineering topic.

### Problem statement

> Design a `DriverIndex` that supports: `addDriver(id: String, lat: Double, lng: Double)`, `removeDriver(id)`, `queryNearest(lat: Double, lng: Double, radiusKm: Double, k: Int = 5)`: returns up to k drivers within radius, sorted by distance ascending. Start with brute force; optimize for 100K drivers in a city.

### Phase 1 — Clarifying

- **C:** "Driver location updates frequently or static once added?" → "Updates every ~5s via `addDriver` on same id."
- **C:** "Exact geodesic or Euclidean OK?" → "Haversine for prod; cosine lat scaling fine for this interview."
- **C:** "Query latency target?" → "P99 < 50ms at 100K drivers, 1K QPS per city."

### Phase 2 — Think-aloud

> *"Brute force: iterate all drivers, Haversine distance, filter radius, sort, take k. O(N) per query. For 100K drivers at 1K QPS = 100M dist calls/s. Not feasible on a single node but OK as starting point.*
>
> *Options for optimization:*
>
> *(a) **Grid partitioning** — bucket lat/lng into cells of ~1km. Query touches only cells overlapping radius. O(cells × cell_size). For 1km cells in a 10km radius, ~314 cells → much smaller N.*
>
> *(b) **Geohash** — hierarchical string prefix encoding. Good for sharding + partial-prefix queries. Classic Uber/Grab approach for planet scale. More complex, better for distributed.*
>
> *(c) **k-d tree / R-tree** — balanced tree in 2D. O(log N) query. Great for static data; rebalance cost on frequent updates is a drawback.*
>
> *(d) **Google S2 / H3 (Uber's)** — hex cells, uniform shape, handles poles better than grid. Production-grade.*
>
> *For 100K drivers with frequent updates: grid partitioning is pragmatic and fast to implement. Mention H3/S2 as prod upgrade."*

### Phase 3 — Code (grid-based)

```kotlin
class DriverIndex(private val cellDegrees: Double = 0.01) {
    // cellDegrees ≈ 1.1 km at equator. Longitude scales with cos(lat) in reality.
    private data class Pos(val lat: Double, val lng: Double)
    private val positions = mutableMapOf<String, Pos>()
    private val cells = mutableMapOf<Pair<Int, Int>, MutableSet<String>>()

    private fun cell(lat: Double, lng: Double) = Pair(
        (lat / cellDegrees).toInt(), (lng / cellDegrees).toInt()
    )

    fun addDriver(id: String, lat: Double, lng: Double) {
        positions[id]?.let { old ->
            cells[cell(old.lat, old.lng)]?.remove(id)
        }
        positions[id] = Pos(lat, lng)
        cells.getOrPut(cell(lat, lng)) { mutableSetOf() }.add(id)
    }

    fun removeDriver(id: String) {
        positions.remove(id)?.let { p ->
            cells[cell(p.lat, p.lng)]?.remove(id)
        }
    }

    fun queryNearest(lat: Double, lng: Double, radiusKm: Double, k: Int = 5): List<Pair<String, Double>> {
        val cellRadius = ((radiusKm / 111.0) / cellDegrees).toInt() + 1  // 1° ≈ 111 km
        val (cx, cy) = cell(lat, lng)
        val candidates = mutableListOf<Pair<String, Double>>()
        for (dx in -cellRadius..cellRadius) {
            for (dy in -cellRadius..cellRadius) {
                cells[cx + dx to cy + dy]?.forEach { id ->
                    val p = positions[id] ?: return@forEach
                    val d = haversine(lat, lng, p.lat, p.lng)
                    if (d <= radiusKm) candidates.add(id to d)
                }
            }
        }
        return candidates.sortedBy { it.second }.take(k)
    }

    private fun haversine(lat1: Double, lng1: Double, lat2: Double, lng2: Double): Double {
        val r = 6371.0
        val dLat = Math.toRadians(lat2 - lat1)
        val dLng = Math.toRadians(lng2 - lng1)
        val a = Math.sin(dLat / 2).let { it * it } +
            Math.cos(Math.toRadians(lat1)) * Math.cos(Math.toRadians(lat2)) *
            Math.sin(dLng / 2).let { it * it }
        return 2 * r * Math.asin(Math.sqrt(a))
    }
}
```

### Phase 4 — Complexity

- **Add/Remove:** O(1) amortized.
- **Query:** O(cells × avg_drivers_per_cell). For 100K drivers in 1000 cells, ~100 drivers/cell. Query 314 cells (10km radius) → ~31K distance calcs. P99 ~ 5-10ms on modern HW.

### Phase 5 — Edge cases

- Driver at cell boundary — covered by `cellRadius + 1`.
- Lat near poles — longitude cells span more area. Grid breaks. Use H3 / S2 in prod.
- Thread safety on updates — wrap in `Mutex` or use `ConcurrentHashMap` + atomic cell moves.
- Stale positions — add TTL to `addDriver`; evict stale on query.

### Phase 6 — Follow-ups

- **F1:** "Scale to 1M drivers across a region." → Shard by geohash prefix; route queries to shard; replicate index.
- **F2:** "Driver surge area — queries all target downtown at 5pm." → Hot cell contention. Mitigate: finer cell size in dense areas (quadtree), or random jitter in cell assignment.
- **F3:** "Match considers more than distance — rating, ETA, surge." → `queryNearest` returns candidates; a scoring layer applies multi-criteria. Pass a `Scorer` lambda / strategy pattern.

### Phase 7 — Rubric

- ✅ Must-have: starts with brute force, identifies O(N) limit; proposes grid/geohash; implements Haversine correctly; handles driver update semantics.
- ⭐ Senior: compares grid vs H3/S2 trade-off; discusses lat-dependent cell distortion; mentions scoring layer for business criteria; proposes sharding path to 1M+.
- ❌ Fail: Euclidean distance on lat/lng (ignores Earth curvature); no indexing — brute force only; forgets to remove driver from old cell on update.

---

## 📊 Overall scoring guidance

Across all 5 sessions, a **senior-signal pass** needs:

- ≥4/5 sessions reach a working solution in 45 min
- ≥3/5 sessions mention at least one production trade-off (library choice, scaling path, failure mode)
- Think-aloud is continuous — no silent 5+ min stretches
- Clarifying questions asked BEFORE coding, not during
- Code compiles mentally when read aloud (no obvious syntax errors)

← [Back to index](README.md)
