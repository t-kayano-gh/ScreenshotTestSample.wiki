Jetpack Compose + Hilt + MVVM構成で Room と MockK を使っていて、SQLException（たとえば DB破損や不整合）が発生したことを テストコードで確認したい場合、以下の手順で行うのが一般的です。


---

🔧 前提

Room は実際の SQLite データベースにアクセスするため、インメモリ or 実データベースを使うテスト or DAO のモック化テストが必要です。

SQLException は通常、DAO 実行時などに発生します。

mockk で DAO や Repository の特定メソッドに対して例外を投げさせるよう設定し、ViewModelなどの振る舞いを検証します。



---

✅ 方法①: mockk で DAO / Repository をモックして SQLException を投げさせる

1. テスト対象の ViewModel（例）

@HiltViewModel
class SampleViewModel @Inject constructor(
    private val repository: SampleRepository
) : ViewModel() {

    private val _error = MutableStateFlow<Throwable?>(null)
    val error: StateFlow<Throwable?> = _error

    fun loadData() {
        viewModelScope.launch {
            try {
                repository.getData()
            } catch (e: SQLException) {
                _error.value = e
            }
        }
    }
}


---

2. Repository interface

interface SampleRepository {
    suspend fun getData(): List<String>
}


---

3. テストコードで mockk を使って SQLException をスロー

@OptIn(ExperimentalCoroutinesApi::class)
class SampleViewModelTest {

    private val repository = mockk<SampleRepository>()
    private lateinit var viewModel: SampleViewModel

    @Before
    fun setUp() {
        // モックの設定
        coEvery { repository.getData() } throws SQLException("DB error")
        viewModel = SampleViewModel(repository)
    }

    @Test
    fun `SQLException should be caught and exposed`() = runTest {
        viewModel.loadData()

        advanceUntilIdle() // coroutine 完了待ち

        val error = viewModel.error.value
        assert(error is SQLException)
        assertEquals("DB error", error?.message)
    }
}


---

✅ 方法②: Room のテスト環境で実際に SQLException を発生させる（応用）

Room データベースに対して明示的に不整合を発生させることで SQLiteException を誘発することもできますが、これは fragile かつ非推奨で、Unitテストとしては MockKによる例外注入の方が安全です。


---

✅ ポイント

項目	説明

coEvery { ... } throws SQLException(...)	非同期関数の例外スロー設定
advanceUntilIdle()	coroutine の完了を待つために使用
StateFlowの検証	viewModel.error.value などで検証



---

必要であれば RoomDatabase 自体のテストコード（インメモリDBで）で例外をテストする方法も紹介できます。ご希望あればお知らせください。

