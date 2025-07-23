ThinkingThoughts
(experimental)
Auto
Expand to view model thoughts

chevron_right
はい、Jetpack Compose, Room, Hilt, MockK を使用したMVVMアーキテクチャのアプリで、onDestructiveMigration を利用してデータベースの再生成を検知し、それをテストする具体的な実装方法を解説します。
全体の流れ
RoomDatabase.Callbackの実装: データベースが再生成された時に呼び出される処理を記述します。
通知用クラスの作成: コールバックからViewModelへイベントを通知するためのクラスを作成します。
Hiltによる依存性の注入: Roomデータベース、コールバック、通知用クラスをHiltで提供します。
ViewModelでの検知: ViewModelで再生成イベントを購読し、UIに通知します。
MockKによるテスト: データベースが意図通り再生成され、コールバックが呼び出されることをテストで確認します。
1. RoomDatabase.Callbackの実装
まず、onDestructiveMigrationをオーバーライドしたコールバッククラスを作成します。このクラスは、後述する通知用クラス（DestructiveMigrationNotifier）をコンストラクタで受け取り、イベントを通知する責務を持ちます。
MyRoomCallback.kt
Generated kotlin
import androidx.room.RoomDatabase
import androidx.sqlite.db.SupportSQLiteDatabase
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch
import javax.inject.Inject

class MyRoomCallback @Inject constructor(
    private val notifier: DestructiveMigrationNotifier
) : RoomDatabase.Callback() {

    private val scope = CoroutineScope(Dispatchers.IO)

    override fun onDestructiveMigration(db: SupportSQLiteDatabase) {
        super.onDestructiveMigration(db)
        // IOスレッドで通知処理を行う
        scope.launch {
            notifier.notifyDestructiveMigration()
        }
    }
}
Use code [with caution](https://support.google.com/legal/answer/13505487).
Kotlin
2. 通知用クラスの作成 (DestructiveMigrationNotifier)
コールバックとViewModelの間の架け橋となるクラスです。SharedFlowを使い、イベントを一度だけ関係先に通知する（ブロードキャストする）仕組みを実装します。
DestructiveMigrationNotifier.kt
Generated kotlin
import kotlinx.coroutines.flow.MutableSharedFlow
import kotlinx.coroutines.flow.asSharedFlow
import javax.inject.Inject
import javax.inject.Singleton

@Singleton
class DestructiveMigrationNotifier @Inject constructor() {

    private val _onDestructiveMigration = MutableSharedFlow<Unit>(replay = 0)
    val onDestructiveMigration = _onDestructiveMigration.asSharedFlow()

    suspend fun notifyDestructiveMigration() {
        _onDestructiveMigration.emit(Unit)
    }
}
Use code [with caution](https://support.google.com/legal/answer/13505487).
Kotlin
3. Hiltによる依存性の注入
次に、Hiltモジュールを作成し、AppDatabase、MyRoomCallback、DestructiveMigrationNotifierのインスタンスを提供します。
DatabaseModule.kt
Generated kotlin
import android.content.Context
import androidx.room.Room
import dagger.Module
import dagger.Provides
import dagger.hilt.InstallIn
import dagger.hilt.android.qualifiers.ApplicationContext
import dagger.hilt.components.SingletonComponent
import javax.inject.Singleton

@Module
@InstallIn(SingletonComponent::class)
object DatabaseModule {

    // MyRoomCallbackをHiltに提供する
    // DestructiveMigrationNotifierはHiltが自動で注入してくれる
    @Provides
    fun provideRoomCallback(notifier: DestructiveMigrationNotifier): MyRoomCallback {
        return MyRoomCallback(notifier)
    }

    @Provides
    @Singleton
    fun provideAppDatabase(
        @ApplicationContext context: Context,
        callback: MyRoomCallback // 提供したCallbackをインジェクト
    ): AppDatabase {
        return Room.databaseBuilder(
            context,
            AppDatabase::class.java,
            "my_app_database"
        )
        // データ損失を許容して回復させる
        .allowDataLossOnRecovery()
        // スキーマバージョン不一致時にDBを破棄して再生成する
        // onDestructiveMigrationをテストするのに便利
        .fallbackToDestructiveMigration()
        // 作成したコールバックを登録
        .addCallback(callback)
        .build()
    }

    @Provides
    fun provideUserDao(appDatabase: AppDatabase): UserDao {
        return appDatabase.userDao()
    }
}
Use code [with caution](https://support.google.com/legal/answer/13505487).
Kotlin
fallbackToDestructiveMigration(): allowDataLossOnRecovery() はDB破損時に発動するためテストが困難です。一方で fallbackToDestructiveMigration() はスキーマのバージョンアップ時にマイグレーションパスがない場合に onDestructiveMigration を呼び出すため、テストでこの状況を簡単に再現できます。両方設定しておくのが一般的です。
4. ViewModelでの検知とUIへの通知
ViewModelで DestructiveMigrationNotifier をインジェクトし、onDestructiveMigration Flowを購読します。イベントを検知したら、UI（Jetpack Compose）に状態を通知します。
MainViewModel.kt
Generated kotlin
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import dagger.hilt.android.lifecycle.HiltViewModel
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.launchIn
import kotlinx.coroutines.flow.onEach
import javax.inject.Inject

@HiltViewModel
class MainViewModel @Inject constructor(
    private val notifier: DestructiveMigrationNotifier
) : ViewModel() {

    private val _showDbRecreatedMessage = MutableStateFlow(false)
    val showDbRecreatedMessage = _showDbRecreatedMessage.asStateFlow()

    init {
        // データベース再生成イベントを購読
        notifier.onDestructiveMigration
            .onEach {
                _showDbRecreatedMessage.value = true
            }
            .launchIn(viewModelScope)
    }

    fun onMessageShown() {
        _showDbRecreatedMessage.value = false
    }
}
Use code [with caution](https://support.google.com/legal/answer/13505487).
Kotlin
MainScreen.kt (Jetpack Compose)```kotlin
import androidx.compose.material3.Scaffold
import androidx.compose.material3.SnackbarHost
import androidx.compose.material3.SnackbarHostState
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import androidx.compose.runtime.remember
import androidx.hilt.navigation.compose.hiltViewModel
@Composable
fun MainScreen(viewModel: MainViewModel = hiltViewModel()) {
val snackbarHostState = remember { SnackbarHostState() }
val showMessage by viewModel.showDbRecreatedMessage.collectAsState()
Generated code
// データベースが再生成されたらSnackbarを表示
if (showMessage) {
    LaunchedEffect(snackbarHostState) {
        snackbarHostState.showSnackbar("データベースが再生成されました。")
        viewModel.onMessageShown() // メッセージ表示済みをViewModelに通知
    }
}

Scaffold(
    snackbarHost = { SnackbarHost(hostState = snackbarHostState) }
) { paddingValues ->
    // ... 他のUIコンテンツ ...
}
Use code [with caution](https://support.google.com/legal/answer/13505487).
}
Generated code
---

### 5. MockKによるテスト

最後に、`onDestructiveMigration`が正しく呼び出されることを確認するインストルメンテーションテストを記述します。`fallbackToDestructiveMigration`の仕組みを利用して、意図的にマイグレーションを発生させます。

**`DatabaseMigrationTest.kt` (androidTest)**
```kotlin
import android.content.Context
import androidx.room.Room
import androidx.room.RoomDatabase
import androidx.test.core.app.ApplicationProvider
import dagger.hilt.android.testing.HiltAndroidRule
import dagger.hilt.android.testing.HiltAndroidTest
import io.mockk.spyk
import io.mockk.verify
import kotlinx.coroutines.runBlocking
import org.junit.Before
import org.junit.Rule
import org.junit.Test
import javax.inject.Inject

@HiltAndroidTest
class DatabaseMigrationTest {

    @get:Rule
    var hiltRule = HiltAndroidRule(this)

    // DIする代わりにテスト用のCallbackをSpyとして作成
    // Hiltのテストモジュールで差し替える方法もあるが、こちらの方がシンプル
    private lateinit var spiedCallback: MyRoomCallback

    @Inject
    lateinit var notifier: DestructiveMigrationNotifier

    private lateinit var db: AppDatabase
    private val context: Context = ApplicationProvider.getApplicationContext()

    @Before
    fun setUp() {
        hiltRule.inject()
        // notifierをSpykしたCallbackを作成
        spiedCallback = spyk(MyRoomCallback(notifier))
    }

    @Test
    fun onDestructiveMigration_isCalled_whenVersionIncreases() = runBlocking {
        // 1. まずバージョン1でDBを作成する
        db = Room.databaseBuilder(context, AppDatabase::class.java, "test-db")
            .addCallback(spiedCallback)
            .build()
        db.close()

        // 2. バージョンを上げてDBインスタンスを再取得する
        //    (fallbackToDestructiveMigrationが設定されている前提)
        @Database(entities = [User::class], version = 2) // バージョンを上げる
        abstract class AppDatabaseV2 : AppDatabase()
        
        db = Room.databaseBuilder(context, AppDatabaseV2::class.java, "test-db")
            .addCallback(spiedCallback)
            .fallbackToDestructiveMigration()
            .build()

        // 3. onDestructiveMigrationが呼び出されたことを確認
        verify(exactly = 1) {
            spiedCallback.onDestructiveMigration(any())
        }
        
        db.close()
    }
}
Use code [with caution](https://support.google.com/legal/answer/13505487).
このテストでは、HiltのDIを使いつつも、テスト対象のRoomDatabase.Callbackをspykでラップし、特定のメソッド(onDestructiveMigration)が呼び出されたかをverifyで検証しています。これにより、データベースの破棄的な再生成が起きたことを確実にテストで捉えることができます。