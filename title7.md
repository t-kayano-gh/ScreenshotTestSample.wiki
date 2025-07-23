Room の標準 API には、allowDataLossOnRecovery=true でファイル破損時に復旧（＝データベースファイルの削除＆再作成）が起こったことを直接通知するコールバックは用意されていません。しかし、以下のような方法で「再作成された」ことを検知できます。

1. SupportSQLiteOpenHelper.Callback#onCorruption のフック
allowDataLossOnRecovery が true のとき、最初の開放処理で SQLiteException（例: SQLiteCantOpenDatabaseException）が発生すると、内部で

kotlin
コピーする
編集する
// （Qiita 記事より抜粋）
context.deleteDatabase(name)
return getWritableOrReadableDatabase(writable)
とファイルを削除→再オープンが行われます 
[Qiita](https://qiita.com/ryo_mm2d/items/985c79869072d8ef9d7a)
。
ただし、その前段階で「破損検知」のイベントとして SupportSQLiteOpenHelper.Callback.onCorruption(db) が呼び出されます 
[Android Developers](https://developer.android.com/reference/android/arch/persistence/db/SupportSQLiteOpenHelper.Callback?utm_source=chatgpt.com)
。
したがって、以下のように openHelperFactory で Configuration.callback をラップし、

kotlin
コピーする
編集する
val decoratedFactory = SupportSQLiteOpenHelper.Configuration.builder(context)
    .name(config.name)
    .callback(object: SupportSQLiteOpenHelper.Callback(config.version) {
        override fun onConfigure(db: SupportSQLiteDatabase) {
            config.callback.onConfigure(db)
        }
        override fun onCorruption(db: SupportSQLiteDatabase) {
            // ここで「破損 → 復旧」が始まるタイミングを検知
            Log.w("DB", "データベース破損検知！再作成されます。")
            config.callback.onCorruption(db)
        }
        override fun onCreate(db: SupportSQLiteDatabase) {
            config.callback.onCreate(db)
        }
        override fun onUpgrade(db: SupportSQLiteDatabase, oldV: Int, newV: Int) {
            config.callback.onUpgrade(db, oldV, newV)
        }
        override fun onOpen(db: SupportSQLiteDatabase) {
            config.callback.onOpen(db)
        }
    })
    .allowDataLossOnRecovery(true)
    .noBackupDirectory(config.useNoBackupDirectory)
    .build()

val openHelperFactory = FrameworkSQLiteOpenHelperFactory().create(decoratedFactory)

val db = Room.databaseBuilder(context, MyDatabase::class.java, DB_NAME)
    .openHelperFactory { openHelperFactory }
    .build()
というようにカスタム生成すると、onCorruption の中で「復旧処理が走る」ことをフックできます。

2. ファイルシステム側での監視
あるいは、アプリ起動時にデータベースファイルの存在／最終更新時刻を SharedPreferences 等に保存しておき、次回起動時に

/data/data/…/databases/DB_NAME のファイルが存在しない

最終更新時刻が前回記録時点より新しい（＝再作成された）

といった条件で「再作成された」と判断する方法もあります。
これは Room 側に依存せず確実ですが、実装が若干冗長になります。

3. マイグレーション破棄時の検知
参考までに、マイグレーションパスが見つからず Room 側でデータベースを再作成する場合には、RoomDatabase.Callback.onDestructiveMigration() が呼び出されます 
[kotlinlang #announcements](https://slack-chats.kotlinlang.org/t/13152775/re-phrasing-a-previous-question-the-database-in-our-app-is-e)
。
こちらはマイグレーションの破棄（fallbackToDestructiveMigration()）時に限定されますが、同様に「再作成された」ことを検知可能です。

まとめ
allowDataLossOnRecovery 復旧→SupportSQLiteOpenHelper.Callback.onCorruption をラップして検知

マイグレーション破棄→RoomDatabase.Callback.onDestructiveMigration で検知

その他→ファイル存在／タイムスタンプ監視

必要に応じてこれらを組み合わせることで、データベース再作成（データ消失）を検知できます。