以下の手順で実装すると、ローカル通知をタップしたときに既存の Activity を再利用して Compose のナビゲーションで画面遷移し、かつ「アプリが起動していない状態」→「通知タップ→該当画面」→「戻るボタンでアプリ終了」という挙動が実現できます。

1. 通知の PendingIntent を作成する
kotlin
コピーする
編集する
fun showNotification(context: Context) {
    // 遷移先を表すキー／値を Intent にセット
    val intent = Intent(context, MainActivity::class.java).apply {
        putExtra("destination_route", "screen2") 
        // 既存の Activity があれば再利用し（CLEAR_TOP）、onNewIntent で受け取る
        flags = Intent.FLAG_ACTIVITY_CLEAR_TOP or Intent.FLAG_ACTIVITY_SINGLE_TOP
    }

    val pendingIntent = PendingIntent.getActivity(
        context,
        0,
        intent,
        PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
    )

    NotificationCompat.Builder(context, CHANNEL_ID)
        .setSmallIcon(R.drawable.ic_notification)
        .setContentTitle("タイトル")
        .setContentText("ここをタップすると Screen2 へ")
        .setContentIntent(pendingIntent)
        .setAutoCancel(true)
        .also { nm ->
            NotificationManagerCompat.from(context).notify(NOTIF_ID, it.build())
        }
}
FLAG_ACTIVITY_CLEAR_TOP：既存の MainActivity がタスクにあればそれを最前面に持ってきて（上にあった UI 層をすべて落とし）

FLAG_ACTIVITY_SINGLE_TOP：最前面にある MainActivity に対しては新規生成せず onNewIntent() を呼ぶ

extras の "destination_route" で「どの画面へ行くか」を指定します

2. MainActivity 側で Intent をキャッチして Compose ナビゲーションを動かす
kotlin
コピーする
編集する
class MainActivity : ComponentActivity() {
    // onNewIntent から呼び出せるようクラス変数にしておく
    private var navController: NavHostController? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // コールドスタート時の遷移先
        val initialRoute = intent.getStringExtra("destination_route")

        setContent {
            // NavController を初期化し、フィールドに保持
            val nav = rememberNavController()
            navController = nav

            NavHost(
                navController = nav,
                startDestination = initialRoute ?: "home"   // 通知経由なら最初から目的地を startDestination に
            ) {
                composable("home")   { HomeScreen() }
                composable("screen1"){ Screen1()   }
                composable("screen2"){ Screen2()   }
                // … 必要な画面を登録
            }
        }
    }

    // 既に起動済みのときに通知タップで呼ばれる
    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent)
        setIntent(intent)  // getIntent() が常に最新になるように

        val route = intent.getStringExtra("destination_route") ?: return
        navController?.navigate(route) {
            launchSingleTop = true  // 重複した戻しを防止
        }
    }
}
コールドスタート（アプリが死んでいる状態）
onCreate() の時点で initialRoute に "screen2" が入っているので、
startDestination = "screen2" として NavHost を立ち上げ。
→ バックスタックは "screen2" のみ。戻るボタンでアプリ終了。

ウォームスタート（バックグラウンドにいる状態）
既存の MainActivity があれば onNewIntent() が呼ばれ、
navController.navigate("screen2") によって通常のナビ遷移。
→ 前の画面が残るので、戻ると「遷移前の画面」に戻ります。

ポイントまとめ
Activity の再生成を防ぐ

Manifest の launchMode="singleTop" は使わず、通知用 Intent にフラグで CLEAR_TOP＋SINGLE_TOP を指定

コールド vs ウォーム起動の分岐

onCreate で Intent extras を読み取り → 動的に startDestination を切り替え

onNewIntent で extras を読み取り → navController.navigate(...)

戻るボタンの挙動

コールド起動時はスタックに目的画面しかないのでそのまま終了

通常遷移時はバックスタックに前の画面が残るので戻ると前画面へ

このパターンなら Activity は常に 1 インスタンス、Deep Link を使わなくてもローカル通知のタップで Compose 内の任意画面へ遷移でき、かつ要件通り「通知→起動→戻るで終了」が実現できます。