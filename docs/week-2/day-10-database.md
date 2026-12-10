# Day 10 — Database: Room + Realm + DataStore

> **Thời lượng:** 10h | **Mục tiêu:** Room migration, FTS, DataStore thay SharedPreferences, awareness Realm.

## 🎯 Mục tiêu

- Room entities + relations + migrations
- Full-text search (FTS4) cho chat search
- DataStore (Preferences + Proto) thay SharedPreferences
- Realm concepts (MoMo dùng)
- Transaction + concurrent access

## 🆕 What's new 2024-2026

| Trước | Hiện tại |
|-------|---------|
| SharedPreferences | ❌ Legacy → **DataStore** |
| Room auto-migration | **Auto migration** supported (giới hạn nhất định) |
| Room multi-instance | Vẫn tránh — 1 database instance toàn app |
| SQLite FTS3 | FTS4 preferred, spatial R*Tree hỗ trợ |
| `@TypeConverter` for enum | Vẫn OK, hoặc dùng intersection |

## 📚 Lý thuyết (07:00–10:00)

### 1. Room entity + relations (45p)
```kotlin
@Entity(tableName = "conversations")
data class ConversationEntity(
    @PrimaryKey val id: String,
    val title: String,
    val lastMessageTs: Long,
    val unreadCount: Int,
)

@Entity(
    tableName = "messages",
    foreignKeys = [ForeignKey(
        entity = ConversationEntity::class,
        parentColumns = ["id"],
        childColumns = ["conversationId"],
        onDelete = ForeignKey.CASCADE
    )],
    indices = [Index("conversationId"), Index("timestamp")]
)
data class MessageEntity(
    @PrimaryKey val id: String,
    val conversationId: String,
    val senderId: String,
    val text: String,
    val timestamp: Long,
    val state: MessageState,
)

data class ConversationWithMessages(
    @Embedded val conversation: ConversationEntity,
    @Relation(parentColumn = "id", entityColumn = "conversationId")
    val messages: List<MessageEntity>
)

@Dao
interface ChatDao {
    @Transaction
    @Query("SELECT * FROM conversations WHERE id = :id")
    fun observeWithMessages(id: String): Flow<ConversationWithMessages>
}
```

### 2. Migration (45p)
```kotlin
val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("ALTER TABLE messages ADD COLUMN edited INTEGER NOT NULL DEFAULT 0")
    }
}

@Database(
    entities = [ConversationEntity::class, MessageEntity::class],
    version = 2,
    autoMigrations = [AutoMigration(from = 1, to = 2)]  // auto when schema diff simple
)
abstract class AppDatabase : RoomDatabase() {
    abstract fun chatDao(): ChatDao
}

Room.databaseBuilder(context, AppDatabase::class.java, "app.db")
    .addMigrations(MIGRATION_1_2)
    .fallbackToDestructiveMigration()  // ❌ không dùng prod
    .build()
```

**Test migration:**
```kotlin
@get:Rule
val helper = MigrationTestHelper(
    InstrumentationRegistry.getInstrumentation(),
    AppDatabase::class.java
)

@Test
fun migrate_1_to_2() {
    helper.createDatabase("test.db", 1).use { db ->
        db.execSQL("INSERT INTO messages VALUES ('1', 'c1', 's1', 'hi', 100, 'SENT')")
    }
    helper.runMigrationsAndValidate("test.db", 2, true, MIGRATION_1_2)
}
```

### 3. FTS4 (30p)
```kotlin
@Entity(tableName = "messages_fts")
@Fts4(contentEntity = MessageEntity::class)
data class MessageFts(
    val text: String
)

@Dao
interface ChatDao {
    @Query("""
        SELECT messages.* FROM messages
        JOIN messages_fts ON messages.rowid = messages_fts.rowid
        WHERE messages_fts MATCH :query
        ORDER BY timestamp DESC
    """)
    suspend fun search(query: String): List<MessageEntity>
}
```

### 4. DataStore (30p)
```kotlin
// Preferences DataStore (type-unsafe like SharedPref but Flow-based)
val Context.dataStore by preferencesDataStore(name = "settings")

val userIdKey = stringPreferencesKey("user_id")

val userId: Flow<String?> = context.dataStore.data.map { it[userIdKey] }

suspend fun saveUserId(id: String) {
    context.dataStore.edit { it[userIdKey] = id }
}

// Proto DataStore (type-safe)
val Context.userStore by dataStore("user.pb", UserSerializer)
```

### 5. Realm basics (30p) — awareness cho MoMo
```kotlin
// Realm Kotlin (not Realm Java)
val realm = Realm.open(RealmConfiguration.create(schema = setOf(Message::class)))

class Message : RealmObject {
    @PrimaryKey var id: String = ""
    var text: String = ""
    var timestamp: Long = 0
}

// Write
realm.write {
    copyToRealm(Message().apply { id = "1"; text = "hi" })
}

// Query — live, auto-updating
val messages: Flow<List<Message>> = realm.query<Message>("timestamp > $0", 1000)
    .asFlow()
    .map { it.list }
```

Room vs Realm:
- Room: SQL base, Google first-party
- Realm: object DB, auto-sync (Atlas), MoMo prefer

## 💻 Code thực chiến (10:00–16:00)

### Task 1 (3h): Chat DB với Room
- 2 entities: Conversation, Message
- Relation + FTS
- Pagination 3 (`PagingSource`)

### Task 2 (2h): Migration test
- Tạo schema v1, insert data
- Add column, schema v2 với auto migration
- Test migration pass

### Task 3 (1h): DataStore proto
- Define user settings proto
- Setup serializer
- Read/write

## 🧪 Bài tập đóng cửa (17:00–19:00)

1. Room `@Transaction` vs manual transaction — khi nào cần?
2. Khi nào auto-migration không được, phải manual?
3. FTS4 index size vs search speed trade-off?
4. DataStore Preferences vs Proto — tiêu chí chọn?
5. SharedPreferences `.apply()` vs `.commit()` — khác gì? Vì sao DataStore khắc phục?
6. Room vs Realm — so sánh pros/cons, khi nào Realm hơn?
7. Pagination 3 vs cursor-based — mobile prefer cái nào?
8. Design: 1M messages trong DB — index ra sao để search nhanh?

## ✅ Checkpoint

- [ ] Room + relation + FTS chạy
- [ ] Migration test pass
- [ ] DataStore proto setup

## 🔗 Resources

- [Room guide](https://developer.android.com/training/data-storage/room)
- [Room migrations](https://developer.android.com/training/data-storage/room/migrating-db-versions)
- [DataStore](https://developer.android.com/topic/libraries/architecture/datastore)
- [Realm Kotlin](https://www.mongodb.com/docs/realm/sdk/kotlin/)
- [Paging 3](https://developer.android.com/topic/libraries/architecture/paging/v3-overview)
