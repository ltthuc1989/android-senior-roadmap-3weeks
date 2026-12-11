# Database — Interview Questions

*Room, migrations, DataStore, SQLite tricks.*

**Questions:** 5

← [Back to index](README.md) | [Repo root](../../../README.md)

---

### Q053. Room migration — thêm cột NOT NULL vào bảng có data cũ xử lý ra sao?
**EN:** Room migration — add NOT NULL column with existing data?

**Source:** [Standard Android interview canon](https://developer.android.com/training/data-storage/room/migrating-db-versions) — 2024, ✅ high-confidence
**Quote:** *"Room migration best practices"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-10-database.md](../../week-2/day-10-database.md)

#### 🇻🇳 Trả lời

ALTER TABLE ADD COLUMN NOT NULL DEFAULT 0 trong Migration(X→Y). Hoặc create table mới, copy, drop, rename. Test migration via MigrationTestHelper.

**Điểm interviewer hay đào sâu:**
- AutoMigration @RenameColumn
- destructive migration fallback
- schema export for CI

#### 🇬🇧 Answer

ALTER TABLE ADD COLUMN NOT NULL DEFAULT ... in Migration, or create new table / copy / drop / rename. Validate with MigrationTestHelper.

**What interviewers probe deeper:**
- AutoMigration @RenameColumn
- destructive migration fallback
- schema export for CI

#### 🪤 Trap / common wrong answer

> Skipping version without migration path → IllegalStateException.

#### 🔗 Follow-up questions

- *AutoMigration @RenameColumn?*
- *destructive migration fallback?*
- *schema export for CI?*

---

### Q054. DataStore vs SharedPreferences — khác gì về correctness và thread?
**EN:** DataStore vs SharedPreferences — correctness and threading?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android) — 2024, ✅ high-confidence
**Quote:** *"Jetpack DataStore Preferences"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-10-database.md](../../week-2/day-10-database.md)

#### 🇻🇳 Trả lời

SharedPreferences: apply() lazy fsync, commit() blocking, main-thread safe nhưng strict mode warn. DataStore: suspending, Flow, type-safe (Proto), transactional updateData.

**Điểm interviewer hay đào sâu:**
- Proto DataStore vs Preferences DataStore
- migration from SharedPreferences
- corruption handler

#### 🇬🇧 Answer

SharedPreferences: apply/commit, blocking issues. DataStore: suspend-based, Flow-observable, transactional via updateData, Proto typed.

**What interviewers probe deeper:**
- Proto DataStore vs Preferences DataStore
- migration from SharedPreferences
- corruption handler

#### 🪤 Trap / common wrong answer

> Using SharedPreferences.commit on main thread — ANR under lock contention.

#### 🔗 Follow-up questions

- *Proto DataStore vs Preferences DataStore?*
- *migration from SharedPreferences?*
- *corruption handler?*

---

### Q055. Room queries trả Flow — có tự re-emit không? Cơ chế gì?
**EN:** Room queries returning Flow — do they auto re-emit? How?

**Source:** [Standard Android interview canon](https://developer.android.com/training/data-storage/room/async-queries) — 2024, ✅ high-confidence
**Quote:** *"Room Flow queries"*
**Asked at:** Generic
**Difficulty:** ⭐⭐ (medium)
**Related reading:** [day-10-database.md](../../week-2/day-10-database.md)

#### 🇻🇳 Trả lời

Room dùng InvalidationTracker (observer trên bảng) → re-execute query và emit. Chỉ trigger khi bảng đổi, không phải khi query result đổi.

**Điểm interviewer hay đào sâu:**
- @Transaction read correctness
- RxJava3 variant
- limit/offset with paging

#### 🇬🇧 Answer

InvalidationTracker observes tables → re-runs query and emits new Flow value on any write to touched tables.

**What interviewers probe deeper:**
- @Transaction read correctness
- RxJava3 variant
- limit/offset with paging

#### 🪤 Trap / common wrong answer

> Expecting Flow re-emit when unrelated table changes — doesn't happen.

#### 🔗 Follow-up questions

- *@Transaction read correctness?*
- *RxJava3 variant?*
- *limit/offset with paging?*

---

### Q056. Write-Ahead Logging (WAL) là gì? Vì sao Room dùng?
**EN:** What is WAL and why is it used in SQLite/Room?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android-tools-and-technologies) — 2024, ✅ high-confidence
**Quote:** *"What is Write-Ahead Logging (WAL) and why it is used internally in databases?"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-10-database.md](../../week-2/day-10-database.md)

#### 🇻🇳 Trả lời

WAL: write đi vào -wal file trước, reader song song read từ main DB (MVCC). Cho phép đọc + ghi đồng thời, nhanh hơn rollback journal. Room enable mặc định.

**Điểm interviewer hay đào sâu:**
- checkpoint behavior
- shm memory-mapped file
- WAL vs journal_mode=DELETE

#### 🇬🇧 Answer

WAL writes to -wal file first, allowing readers to use main DB in parallel (MVCC). Faster than rollback journal; Room enables by default.

**What interviewers probe deeper:**
- checkpoint behavior
- shm memory-mapped file
- WAL vs journal_mode=DELETE

#### 🪤 Trap / common wrong answer

> Deleting -wal file manually — DB corruption.

#### 🔗 Follow-up questions

- *checkpoint behavior?*
- *shm memory-mapped file?*
- *WAL vs journal_mode=DELETE?*

---

### Q057. Query SQLite tối ưu thế nào cho performance (index, join, EXPLAIN)?
**EN:** Query optimization in SQLite for better performance?

**Source:** [amitshekhariitbhu/android-interview-questions (GitHub)](https://github.com/amitshekhariitbhu/android-interview-questions#android-system-design) — 2024, ✅ high-confidence
**Quote:** *"Query Optimization in SQLite for Better Performance"*
**Asked at:** Generic
**Difficulty:** ⭐⭐⭐ (hard)
**Related reading:** [day-10-database.md](../../week-2/day-10-database.md)

#### 🇻🇳 Trả lời

Tạo index trên WHERE/JOIN columns; dùng EXPLAIN QUERY PLAN; tránh SELECT *; VACUUM định kỳ; LIMIT; covering index; ANALYZE statistics.

**Điểm interviewer hay đào sâu:**
- FTS virtual tables
- foreign key + cascade
- Room @RawQuery

#### 🇬🇧 Answer

Index WHERE/JOIN columns; EXPLAIN QUERY PLAN; avoid SELECT *; VACUUM; LIMIT; covering indexes; ANALYZE.

**What interviewers probe deeper:**
- FTS virtual tables
- foreign key + cascade
- Room @RawQuery

#### 🪤 Trap / common wrong answer

> Over-indexing — slows writes, bloats DB.

#### 🔗 Follow-up questions

- *FTS virtual tables?*
- *foreign key + cascade?*
- *Room @RawQuery?*

---

## 🧪 Self-check

- [ ] Tôi đã trả lời được 5/5 câu không nhìn hint
- [ ] Tôi đã mock đọc EN answer của ≥50% câu, tự nhiên < 90 giây mỗi câu
- [ ] Tôi biết ≥1 follow-up cho mỗi câu khi interviewer đào sâu

← [Back to index](README.md)
