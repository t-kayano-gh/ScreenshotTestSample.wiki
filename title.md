以下の手順で、Room のデータ不整合を検知したらログテーブルに記録しつつ、DB をクリア＆再構築する実装が可能です。

1. 不整合ログ用のエンティティ＆DAO を用意する
まず、DB 不整合を記録するためのテーブル（db_inconsistency）を作成します。

kotlin
コピーする
編集する
@Entity(tableName = "db_inconsistency")
data class DbInconsistency(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val timestamp: Long,
    val details: String
)

@Dao
interface DbInconsistencyDao {
    @Insert
    suspend fun insert(entry: DbInconsistency)
}
2. RoomDatabase に Callback を追加して整合性チェック
AppDatabase クラスに RoomDatabase.Callback を仕込み、起動時（onOpen）に SQLite の整合性チェックを実行します。

kotlin
コピーする
編集する
@Database(
    entities = [/* 他のエンティティ */, DbInconsistency::class],
    version = 1
)
abstract class AppDatabase : RoomDatabase() {
    abstract fun inconsistencyDao(): DbInconsistencyDao
    // …他の DAO 定義…

    companion object {
        @Volatile private var INSTANCE: AppDatabase? = null

        fun getInstance(context: Context): AppDatabase =
            INSTANCE ?: synchronized(this) {
                INSTANCE ?: buildDatabase(context).also { INSTANCE = it }
            }

        private fun buildDatabase(context: Context): AppDatabase {
            // Callback の外側で INSTANCE をキャプチャ
            val callback = object : Callback() {
                override fun onOpen(db: SupportSQLiteDatabase) {
                    super.onOpen(db)
                    // integrity_check を実行
                    CoroutineScope(Dispatchers.IO).launch {
                        val cursor = db.query("PRAGMA integrity_check")
                        cursor.use {
                            if (it.moveToFirst()) {
                                val result = it.getString(0)
                                if (result != "ok") {
                                    // 不整合をログ
                                    INSTANCE?.inconsistencyDao()?.insert(
                                        DbInconsistency(
                                            timestamp = System.currentTimeMillis(),
                                            details = result
                                        )
                                    )
                                    // 全テーブルをクリア
                                    INSTANCE?.clearAllTables()
                                }
                            }
                        }
                    }
                }
            }

            return Room.databaseBuilder(context, AppDatabase::class.java, "app_db")
                // スキーマバージョン落ちでも破壊的マイグレーション
                .fallbackToDestructiveMigration()
                .addCallback(callback)
                .build()
        }
    }
}
PRAGMA integrity_check は SQLite が内部的に整合性検査を行い、 "ok" 以外の結果が返ると不整合と判断できます

不整合検知後は inconsistencyDao().insert(…) でログを残し、clearAllTables() で全テーブルのデータを消去します

3. Hilt モジュールでの提供例
Hilt を使って依存注入する場合は、上記の getInstance を呼ぶ代わりにモジュールで提供するとスッキリします。

kotlin
コピーする
編集する
@Module
@InstallIn(SingletonComponent::class)
object DatabaseModule {

    @Provides @Singleton
    fun provideAppDatabase(@ApplicationContext context: Context): AppDatabase {
        return AppDatabase.getInstance(context)
    }

    @Provides
    fun provideDbInconsistencyDao(db: AppDatabase): DbInconsistencyDao =
        db.inconsistencyDao()

    // 他の DAO も同様に提供…
}
4. MVVM 層での活用
Repository 側では、通常の Room DAO を叩くだけで、起動時に不整合チェック＆再構築が自動で行われます。

ViewModel では特別なコード不要ですが、もし「再構築後に初期データを流し込みたい」などの要件がある場合は、AppDatabase.Callback.onCreate もしくはアプリ起動直後にリポジトリ経由で投入ロジックを呼び出します。

補足
clearAllTables() はあくまで全行削除なので、テーブル定義そのものは残ります。

スキーマ変更時（バージョンアップ）にも合わせて fallbackToDestructiveMigration() を併用すると、マイグレーションを自前で書かなくても DB が空状態で再生成されます。

本番環境では不整合の原因を突き止めログを分析すべきですが、アプリ側ではまずユーザー影響を最小化するこの手法が有効です。

以上の実装で、Room DB の不整合を検知→ログ保存→データクリア→再構築が MVVM＋Hilt の環境下でも実現できます。







あなた:
この対応を確認できるサンプルアプリケーションのコードを教えてください


ChatGPT:

思考時間: 7 秒
Sample Db Integrity App
コード一式をまとめたサンプルプロジェクトを作成しました。以下の構成で、起動時にSQLite の PRAGMA integrity_check による整合性チェックを行い、問題があればログを残して全テーブルをクリア→再構築します。

『textdoc_id: 6876cba5e3bc819192ae1fe4cbb4a60d』には

build.gradle（モジュール）：Compose, Room, Hilt の依存関係

Application クラス：@HiltAndroidApp を付与

エンティティ：Data1/Data2/Data3 のサンプル３テーブル + DbInconsistency ログ用テーブル

DAO：各エンティティと不整合ログ用の DAO

AppDatabase：RoomDatabase.Callback 内 onOpen で PRAGMA integrity_check を実行、結果が "ok" でなければ DbInconsistency へ記録し clearAllTables() で全データ削除

Hilt モジュール：@Provides で Database/API層を注入

あとは、好きな MVVM 層（Repository/ViewModel）→Compose UI を追加すれば、起動時に自動で不整合検知→クリア→再構築の流れを確認できます。
例えば、ViewModel で各 DAO から Flow を取得し、Compose 側に LaunchedEffect で起動時にテーブル件数や不整合ログを取得して UI に表示すると、処理の動きを目で追えます。

このサンプルをベースに、自動投入データやデバッグ用の UI ボタンを追加して動作確認してみてください。





あなた:
dbの不整合を再現させる方法はありますか


ChatGPT:

思考時間: 2 ～ 3 秒
不整合を意図的に再現するには、大きく分けて以下のような方法があります。

1. エミュレータ／実機上で直接 SQLite コマンドを叩く
アプリを一度起動 して、Room が通常通り DB を生成していることを確認

adb shell でアプリのデータベースにアクセス

bash
コピーする
編集する
adb shell
run-as com.example.sampledbintegrity   # アプリID を適宜変更
cd databases
sqlite3 app_db
テーブルを DROP（もしくはカラムを DROP）して不整合を作る

sql
コピーする
編集する
DROP TABLE data2;      -- テーブルごと消去
-- あるいは
ALTER TABLE data1 DROP COLUMN name;   -- SQLite のバージョンによっては未サポート
Integrity Check の結果を確認

sql
コピーする
編集する
PRAGMA integrity_check;
アプリを再起動すると PRAGMA integrity_check が "ok" 以外を検知して不整合処理が走ります。

2. サンプルアプリ内に「不整合を作る」デバッグ用ボタンを置く
開発中のサンプルアプリに、Room の SupportSQLiteDatabase に対して直接 SQL を叩くデバッグ用 UI を組み込みます。

kotlin
コピーする
編集する
@Composable
fun DebugScreen(
    db: AppDatabase
) {
    val context = LocalContext.current
    Button(onClick = {
        // IO スレッドで DROP TABLE を実行
        CoroutineScope(Dispatchers.IO).launch {
            db.openHelper.writableDatabase.apply {
                execSQL("DROP TABLE IF EXISTS data2")
            }
            // 次回 onOpen で不整合検知が走る
        }
        Toast.makeText(context, "data2 テーブルを DROP しました", Toast.LENGTH_SHORT).show()
    }) {
        Text("DB 不整合を強制発生")
    }
}
ボタンタップ → data2 を DROP → 次の onOpen で整合性チェックが失敗 → ログ記録＆クリア処理が実行される流れ。

3. Migration をわざと失敗させる
Room のマイグレーション機能を使って、実際には対応していないスキーマ変更（例えばカラム追加のみを書いておきながら、実 DB には別の変更を加えてしまう）を行うと、アプリ起動時に「Room が想定するスキーマ」と「実 DB のスキーマ」が不一致になり、RoomDatabase.MigrationNotFoundException や IllegalStateException が発生します。

kotlin
コピーする
編集する
// Migration を v1→v2 に定義しておきつつ、実際にはテーブル名を変えてしまう、など
val BAD_MIGRATION = object : Migration(1, 2) {
    override fun migrate(db: SupportSQLiteDatabase) {
        // 何もしない or 誤った処理を書く
    }
}

Room.databaseBuilder(context, AppDatabase::class.java, "app_db")
    .addMigrations(BAD_MIGRATION)
    .build()
このケースでは Room 自体が例外を投げますので、PRAGMA チェックの前にそもそも DB オープンに失敗します。テスト目的なら、それをキャッチしてアプリ側で「強制クリア」する実装も可能です。

まとめ
ADB／sqlite3 で手動 DROP → 最も確実で目に見える

デバッグ用ボタンを組み込む → 実装確認しやすい

意図的に Migration を壊す → Room 側の例外検知を利用

上記いずれかの方法で DB の不整合を再現し、サンプルアプリの動作（不整合ログ記録→クリア→再構築）が正しく動くことを確認してみてください。
[sample_db_integrity_app.kt.zip](https://github.com/user-attachments/files/21244117/sample_db_integrity_app.kt.zip)
