Jetpack ComposeのSingle Activity構成で、プッシュ通知からの画面遷移を新規Activity起動なしで実現し、アプリが起動していない状態からの遷移で戻るボタンでアプリを終了させる方法は、以下のようになります。

前提:

ローカル通知を使用しているため、Firebase Cloud Messaging (FCM) などの外部プッシュ通知サービスの設定は不要です。
androidx.navigation.compose を使用して画面遷移を実装していることを前提とします。
1. アプリが起動している場合の画面遷移 (新規Activityを起動しない)

この要件を実現するには、プッシュ通知をタップした際に発行される PendingIntent を適切に設定する必要があります。PendingIntent は、アプリがフォアグラウンドまたはバックグラウンドにある場合に、既存のActivityのインスタンスにインテントを送信するように構成します。

Kotlin

import android.app.NotificationChannel
import android.app.NotificationManager
import android.app.PendingIntent
import android.content.Context
import android.content.Intent
import android.os.Build
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.rememberCoroutineScope
import androidx.core.app.NotificationCompat
import androidx.core.app.NotificationManagerCompat
import androidx.navigation.NavHostController
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.launch

// 通知を送信する関数 (例: Compose UI内から呼び出す)
fun showNotification(
    context: Context,
    navController: NavHostController,
    targetRoute: String // 遷移先のルート
) {
    val channelId = "my_channel_id"
    val notificationId = 1

    // 通知タップ時に起動するIntent
    val intent = Intent(context, context::class.java).apply {
        flags = Intent.FLAG_ACTIVITY_SINGLE_TOP or Intent.FLAG_ACTIVITY_CLEAR_TOP
        putExtra("targetRoute", targetRoute) // 遷移先のルートをIntentに含める
    }

    // PendingIntentの作成 (FLAG_UPDATE_CURRENT を使用)
    val pendingIntent = PendingIntent.getActivity(
        context,
        0,
        intent,
        PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
    )

    // NotificationChannelの作成 (Android 8.0以降)
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
        val channel = NotificationChannel(channelId, "My Channel", NotificationManager.IMPORTANCE_DEFAULT)
        val notificationManager = context.getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
        notificationManager.createNotificationChannel(channel)
    }

    // Notificationの作成
    val builder = NotificationCompat.Builder(context, channelId)
        .setSmallIcon(android.R.drawable.ic_dialog_info) // 通知アイコン
        .setContentTitle("プッシュ通知のタイトル")
        .setContentText("プッシュ通知の本文")
        .setContentIntent(pendingIntent)
        .setAutoCancel(true) // タップで通知を自動的に消去

    // 通知の送信
    with(NotificationManagerCompat.from(context)) {
        notify(notificationId, builder.build())
    }
}

// MainActivity (Composeのエントリーポイント)
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            val navController = rememberNavController()
            val coroutineScope = rememberCoroutineScope()

            // 通知からの遷移を処理
            LaunchedEffect(key1 = Unit) {
                intent.getStringExtra("targetRoute")?.let { route ->
                    navController.navigate(route)
                }
            }

            // Compose UIの実装 (NavHostなど)
            NavHost(navController = navController, startDestination = "home") {
                composable("home") { HomeScreen(navController) }
                composable("detail/{id}") { DetailScreen(navController) }
                // 他のcomposable...
            }
        }
    }
}

// HomeScreenとDetailScreenはComposeの画面コンポーネント
@Composable
fun HomeScreen(navController: NavHostController) {
    Button(onClick = { navController.navigate("detail/123") }) {
        Text("詳細画面へ")
    }
    Button(onClick = {
        val context = LocalContext.current
        val coroutineScope = rememberCoroutineScope()
        coroutineScope.launch {
            showNotification(context, navController, "detail/456")
        }
    }) {
        Text("通知を送信 (詳細画面へ遷移)")
    }
}

@Composable
fun DetailScreen(navController: NavHostController) {
    val context = LocalContext.current
    val arguments = remember { navController.currentBackStackEntry?.arguments }
    val id = arguments?.getString("id")
    Text("詳細画面 ID: $id")
    Button(onClick = { navController.popBackStack() }) {
        Text("戻る")
    }
}
解説:

showNotification 関数:
Intent の作成時に Intent.FLAG_ACTIVITY_SINGLE_TOP と Intent.FLAG_ACTIVITY_CLEAR_TOP を設定することで、既存のActivityインスタンスを再利用し、必要に応じてその上のActivityをクリアします。
遷移先のルート (targetRoute) を Intent の Extra データとして格納します。
PendingIntent.FLAG_UPDATE_CURRENT を使用することで、以前に作成された PendingIntent が存在する場合は、その Extra データを更新します。
MainActivity:
onCreate メソッド内で LaunchedEffect を使用して、Activity起動時に Intent の Extra データ (targetRoute) を確認します。
Extra データが存在する場合は、navController.navigate(route) を呼び出して指定されたルートへ遷移します。
2. アプリが起動していない場合の画面遷移と戻るボタンでのアプリ終了

アプリが起動していない状態でプッシュ通知をタップした場合、通常通り MainActivity が起動します。このとき、戻るボタンを押すと、アプリがバックグラウンドに移動するのではなく、終了するようにする必要があります。

Kotlin

import android.app.NotificationChannel
import android.app.NotificationManager
import android.app.PendingIntent
import android.content.Context
import android.content.Intent
import android.os.Build
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.OnBackPressedDispatcher
import androidx.activity.OnBackPressedDispatcherOwner
import androidx.activity.compose.setContent
import androidx.compose.material.Button
import androidx.compose.material.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.remember
import androidx.compose.runtime.rememberCoroutineScope
import androidx.compose.ui.platform.LocalContext
import androidx.core.app.NotificationCompat
import androidx.core.app.NotificationManagerCompat
import androidx.navigation.NavHostController
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.rememberNavController
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.launch

class MainActivity : ComponentActivity(), OnBackPressedDispatcherOwner {

    private lateinit var onBackPressedDispatcher: OnBackPressedDispatcher
    private var launchedFromNotification: Boolean = false

    override fun getOnBackPressedDispatcher(): OnBackPressedDispatcher {
        return onBackPressedDispatcher
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        onBackPressedDispatcher = OnBackPressedDispatcher(this)

        // アプリが通知から起動されたかどうかを判定
        if (intent?.getStringExtra("targetRoute") != null) {
            launchedFromNotification = true
        }

        setContent {
            val navController = rememberNavController()

            // 通知からの遷移を処理
            LaunchedEffect(key1 = Unit) {
                intent.getStringExtra("targetRoute")?.let { route ->
                    navController.navigate(route)
                }
            }

            // Compose UIの実装 (NavHostなど)
            NavHost(navController = navController, startDestination = "home") {
                composable("home") { HomeScreen(navController) }
                composable("detail/{id}") { DetailScreen(navController) }
                // 他のcomposable...
            }
        }

        // 戻るボタンの処理をオーバーライド
        onBackPressedDispatcher.addCallback(this) {
            if (launchedFromNotification) {
                finishAffinity() // アプリを完全に終了
            } else {
                isEnabled = false // デフォルトの戻る処理を有効にする
                onBackPressedDispatcher.onBackPressed()
            }
        }
    }
}

// showNotification関数は上記と同じ

// HomeScreenとDetailScreenは上記と同じ
解説:

launchedFromNotification フラグ:
MainActivity のプロパティとして launchedFromNotification という Boolean 型のフラグを追加します。
onCreate メソッド内で、起動時の Intent に targetRoute の Extra データが含まれているかどうかを確認し、含まれていれば launchedFromNotification を true に設定します。
OnBackPressedDispatcher の使用:
MainActivity が OnBackPressedDispatcherOwner インターフェースを実装します。
onCreate メソッド内で OnBackPressedDispatcher のインスタンスを作成し、addCallback を使用して戻るボタンの処理を登録します。
コールバック内では、launchedFromNotification フラグの値を確認します。
true の場合 (finishAffinity() を呼び出してアプリを完全に終了します。
false の場合、isEnabled = false を設定してデフォルトの戻る処理を有効にし、onBackPressedDispatcher.onBackPressed() を呼び出します。
注意点:

finishAffinity() は、そのActivityに関連付けられたすべてのActivityを終了させるため、タスク全体が終了します。
上記コードは基本的な実装例です。実際のアプリでは、通知の種類や遷移先の画面に応じて、より複雑なロジックが必要になる場合があります。
ローカル通知の作成と送信は、アプリの任意の場所で行うことができます（例：ボタンのクリックイベント、特定の条件が満たされた場合など）。
これらの実装により、Jetpack ComposeのSingle Activity構成において、プッシュ通知からの画面遷移をスムーズに行い、アプリの状態に応じた戻るボタンの挙動を実現できます。