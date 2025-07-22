以下のサンプルでは、

1. MVVM のレイヤー構成

UI → Compose

ViewModel → UI イベントを受け取って UseCase を呼び出し、UIState を expose

Domain → UseCase（ビジネスロジック）

Data → RemoteDataSource（Retrofit API）、LocalDataSource（Room + ファイルマーカー）、Repository 実装



2. 「DB の不整合／破損検知」 → LocalDataSource（Repository 内部）で PRAGMA integrity_check か SQLiteException 捕捉


3. 「ファイルマーカー作成・参照・削除」 → LocalDataSource が context.filesDir/marker を扱う


4. 「API 発生時にマーカーファイルがあれば全件再取得」 → Repository の fetchAll() 実装で条件分岐


5. モックと単体テスト → Mockk で Repository をテスト




---

1. データモデル／DAO／API 定義

// Entity + Domain モデル + マッパー
@Entity(tableName = "items")
data class ItemEntity(
  @PrimaryKey val id: Long,
  val name: String
)
data class Item(val id: Long, val name: String)

fun ItemEntity.toDomain() = Item(id, name)
fun Item.toEntity() = ItemEntity(id, name)

// DAO
@Dao
interface ItemDao {
  @Query("SELECT * FROM items")
  suspend fun getAll(): List<ItemEntity>

  @Insert(onConflict = OnConflictStrategy.REPLACE)
  suspend fun insertAll(items: List<ItemEntity>)

  @Query("DELETE FROM items")
  suspend fun clearAll()
}

// Retrofit API
interface ApiService {
  @GET("items")
  suspend fun fetchItems(): List<ItemDto>
}

data class ItemDto(val id: Long, val name: String)
fun ItemDto.toDomain() = Item(id, name)


---

2. RoomDatabase ＆ Hilt Module

@Database(entities = [ItemEntity::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
  abstract fun itemDao(): ItemDao
}

@Module
@InstallIn(SingletonComponent::class)
object DatabaseModule {
  @Provides @Singleton
  fun provideDb(@ApplicationContext ctx: Context): AppDatabase =
    Room.databaseBuilder(ctx, AppDatabase::class.java, "app.db").build()

  @Provides @Singleton
  fun provideDao(db: AppDatabase): ItemDao = db.itemDao()
}

@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {
  @Provides @Singleton
  fun provideApi(): ApiService = Retrofit.Builder()
    .baseUrl("https://api.example.com/")
    .addConverterFactory(MoshiConverterFactory.create())
    .build()
    .create(ApiService::class.java)
}


---

3. Repository 実装：DB 整合性チェック＋ファイルマーカー

class ItemRepositoryImpl @Inject constructor(
  private val api: ApiService,
  private val dao: ItemDao,
  @ApplicationContext private val ctx: Context
) : ItemRepository {

  private val markerFile = File(ctx.filesDir, "db_corrupt.marker")

  // DB 整合性チェック (PRAGMA integrity_check)
  private suspend fun isDbCorrupt(): Boolean = withContext(Dispatchers.IO) {
    try {
      val db = (ctx.getDatabasePath("app.db"))
      val helper = SupportSQLiteDatabaseApi.create(db.path) // 擬似コード：実際は RoomDatabase.getOpenHelper().writableDatabase
      val cursor = helper.query("PRAGMA integrity_check", emptyArray())
      cursor.moveToFirst().let { cursor.getString(0) != "ok" }
    } catch (e: SQLiteException) {
      true
    }
  }

  override suspend fun fetchAll(): List<Item> = withContext(Dispatchers.IO) {
    // 整合性不良を検知したらマーカーを作成
    if (isDbCorrupt()) markerFile.createNewFile()

    // マーカー有り→DBクリア＆リモート全件取得
    if (markerFile.exists()) {
      dao.clearAll()
      val remote = api.fetchItems().map { it.toDomain() }
      dao.insertAll(remote.map { it.toEntity() })
      markerFile.delete()
      return@withContext remote
    }

    // 通常パス：まずローカル
    dao.getAll().takeIf { it.isNotEmpty() }?.let {
      return@withContext it.map { e -> e.toDomain() }
    }

    // ローカル空 or 強制フェッチ
    val remote = api.fetchItems().map { it.toDomain() }
    dao.insertAll(remote.map { it.toEntity() })
    remote
  }
}


---

4. UseCase ＆ ViewModel

// Domain 層
interface GetItemsUseCase {
  suspend operator fun invoke(): List<Item>
}

class GetItems @Inject constructor(
  private val repo: ItemRepository
): GetItemsUseCase {
  override suspend fun invoke() = repo.fetchAll()
}

// ViewModel
@HiltViewModel
class ItemViewModel @Inject constructor(
  private val getItems: GetItemsUseCase
): ViewModel() {
  private val _uiState = MutableStateFlow<List<Item>>(emptyList())
  val uiState: StateFlow<List<Item>> = _uiState.asStateFlow()

  fun load() = viewModelScope.launch {
    _uiState.value = try {
      getItems()
    } catch(e: Exception) {
      // エラーハンドリング
      emptyList()
    }
  }
}


---

5. UI （Jetpack Compose）

@Composable
fun ItemScreen(vm: ItemViewModel = hiltViewModel()) {
  val items by vm.uiState.collectAsState()
  LaunchedEffect(Unit) { vm.load() }

  LazyColumn {
    items(items) { item ->
      Text("• ${item.name}")
    }
  }
}


---

6. Mockk を使った Repository の単体テスト例

@ExtendWith(MockKExtension::class)
class ItemRepositoryTest {

  @MockK lateinit var api: ApiService
  @MockK lateinit var dao: ItemDao
  private lateinit var ctx: Context

  private lateinit var repo: ItemRepositoryImpl

  @BeforeEach
  fun setUp(tmpDir: @TempDir Path) {
    // テスト用 context: filesDir を一時ディレクトリに向ける
    ctx = ApplicationProvider.getApplicationContext<Context>().apply {
      // filesDir: tmpDir/toFile()
      ReflectionHelpers.setField(this, "mFilesDir", tmpDir.toFile())
    }
    repo = ItemRepositoryImpl(api, dao, ctx)
  }

  @Test
  fun `marker exists triggers full fetch and clear`() = runBlocking {
    // マーカーファイルを事前作成
    File(ctx.filesDir, "db_corrupt.marker").createNewFile()
    every { dao.clearAll() } returns Unit
    val dto = listOf(ItemDto(1, "A"))
    coEvery { api.fetchItems() } returns dto
    coEvery { dao.insertAll(any()) } returns Unit

    val result = repo.fetchAll()

    coVerifySequence {
      dao.clearAll()
      api.fetchItems()
      dao.insertAll(listOf(ItemEntity(1, "A")))
    }
    assertEquals(listOf(Item(1, "A")), result)
  }

  // DB corruption path やローカルキャッシュパスのテストも同様に追加
}


---

以上の構成で、

DB 整合性チェック → PRAGMA integrity_check もしくは例外キャッチ

ファイルマーカー → ctx.filesDir/db_corrupt.marker の作成・参照・削除

全件再取得 → マーカー検知後に DAO.clearAll() ＋ API 再フェッチ


を MVVM アーキテクチャの Data → Repository 層に実装できます。Mockk を使った単体テスト例も合わせてご参照ください。

