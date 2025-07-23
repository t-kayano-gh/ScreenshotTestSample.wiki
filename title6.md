はい、Roomデータベースが破損（corruption）して再構築されたことを検知する方法はあります。ただしRoomには「再構築イベントを直接検知するリスナー」は用意されていません。その代わりに、DatabaseのCorruptionHandler（RoomDatabase.Callback）やファイル存在チェック、Migrationエラー時の動作を利用して間接的に検知する方法があります。


---

1. RoomDatabase.Callback を使う方法

Roomではデータベースが新規作成された時や開いた時にフックできるコールバックが用意されています。

val db = Room.databaseBuilder(context, AppDatabase::class.java, "app_db")
    .addCallback(object : RoomDatabase.Callback() {
        override fun onCreate(db: SupportSQLiteDatabase) {
            super.onCreate(db)
            // 新規作成時に呼ばれる
            // → 破損時に再構築された場合もここに来る可能性あり
            Log.d("DB", "Database created (可能性: 再構築)")
        }

        override fun onOpen(db: SupportSQLiteDatabase) {
            super.onOpen(db)
            // DBオープン時（通常利用時も呼ばれる）
        }
    })
    .fallbackToDestructiveMigration() // 破損やバージョン不整合時に再構築する
    .build()

ポイント

fallbackToDestructiveMigration() を指定している場合、マイグレーションできない場合や破損検知時にDBが削除され再作成されます。

その際、onCreate() が呼ばれるので、再構築を検知できます。

ただし「純粋な破損」と「バージョン不一致による再構築」の区別は難しいです。



---

2. SupportSQLiteOpenHelper.Callback の onCorruption を使う方法

Room内部で利用しているSQLiteOpenHelperには、破損時に呼ばれるコールバックがあります。
Room 2.4以降では**DatabaseConfiguration.sqliteOpenHelperFactory をカスタムして検知**できます。

class CorruptionHandlerFactory(
    private val context: Context
) : SupportSQLiteOpenHelper.Factory {
    override fun create(configuration: SupportSQLiteOpenHelper.Configuration): SupportSQLiteOpenHelper {
        return FrameworkSQLiteOpenHelperFactory().create(configuration).apply {
            // Corruption検知時にここが呼ばれる
            setCorruptionListener {
                Log.e("DB", "Database corrupted: ${it.path}")
                // ログ送信やフラグ保存など可能
            }
        }
    }
}

Roomのビルダーで利用：

Room.databaseBuilder(context, AppDatabase::class.java, "app_db")
    .openHelperFactory(CorruptionHandlerFactory(context))
    .fallbackToDestructiveMigration()
    .build()


---

3. ファイル存在チェック＋フラグ管理

再構築された後に初期データ挿入処理などを行う場合は、
以下のようにSharedPreferencesや専用テーブルでフラグ管理する方法もあります。

1. DBファイルが存在するか起動時にチェック


2. 存在しなければ新規構築として扱う


3. RoomDatabase.Callback#onCreateでフラグをセットして再構築を記録する




---

4. 破損検知時の動作まとめ

破損発生 → SQLiteOpenHelper の onCorruption() が呼ばれる

Roomが破損DBを削除 → fallbackToDestructiveMigration() により再作成

RoomDatabase.Callback#onCreate() が呼ばれる
→ ここで「破損後再構築」と「初回起動新規作成」の両方を扱えるようにする



---

破損と初回作成を区別する方法

SharedPreferencesに「DB初期化済みフラグ」を保存しておき、
onCreate() が呼ばれた時にフラグがあるかどうかで破損再構築か初回作成か判別可能です。



---

実装例（破損再構築を検知してフラグ管理）

Room.databaseBuilder(context, AppDatabase::class.java, "app_db")
    .addCallback(object : RoomDatabase.Callback() {
        override fun onCreate(db: SupportSQLiteDatabase) {
            val prefs = context.getSharedPreferences("db_prefs", Context.MODE_PRIVATE)
            val isFirstInit = prefs.getBoolean("db_initialized", false)

            if (isFirstInit) {
                Log.d("DB", "Database was corrupted and recreated")
            } else {
                Log.d("DB", "Database created for the first time")
                prefs.edit().putBoolean("db_initialized", true).apply()
            }
        }
    })
    .fallbackToDestructiveMigration()
    .build()


---

まとめ

破損検知そのものは onCorruption() で可能

再構築後の検知は RoomDatabase.Callback#onCreate() で可能

初回作成と再構築の区別はフラグ管理で実現するのが現実的



---

質問

あなたのケースでは「再構築されたことを検知したい理由」は何ですか？

ユーザーに通知するため？

再同期や初期データ投入のため？

エラーログ送信用？


理由に合わせて、検知後の処理（ログ送信・再同期・UI表示）もサンプルコードに組み込みますがどうしますか？
