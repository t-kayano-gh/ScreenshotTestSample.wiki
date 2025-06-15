import android.content.Context
import android.graphics.Bitmap
import android.view.ViewGroup
import android.webkit.WebView
import android.webkit.WebViewClient
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import androidx.compose.ui.viewinterop.AndroidView

@Composable
fun WebViewScreenWithButtonWithoutAccompanist() {
    val context = LocalContext.current
    var isScrollNeeded by remember { mutableStateOf(false) }
    var lastLoadedUrl by remember { mutableStateOf<String?>(null) } // 最後に読み込まれたURLを追跡

    // WebViewインスタンスを保持するためのmutableStateOf
    // rememberSaveable はライフサイクル中に状態を保持するのに役立ちますが、
    // ここではWebViewインスタンス自体は再作成されるためrememberで十分なことが多い
    val webView = remember {
        WebView(context).apply {
            // JavaScriptを有効にする (スクロール判定に必要)
            settings.javaScriptEnabled = true
            // WebViewClientを設定
            webViewClient = object : WebViewClient() {
                override fun onPageStarted(view: WebView?, url: String?, favicon: Bitmap?) {
                    super.onPageStarted(view, url, favicon)
                    // ページの読み込みが開始されたら、前回のスクロール状態をリセットする
                    isScrollNeeded = false
                    lastLoadedUrl = url
                    println("onPageStarted: $url")
                }

                override fun onPageFinished(view: WebView?, url: String?) {
                    super.onPageFinished(view, url)
                    println("onPageFinished: $url")
                    // ページが完全に読み込まれたら、スクロール判定を行うJavaScriptを注入
                    // リダイレクトが続く場合、最終的なページで判定したい
                    if (url == lastLoadedUrl) { // 最終的なページである可能性が高い場合に判定
                        view?.evaluateJavascript(
                            "(function() { " +
                                    "var contentHeight = document.body.scrollHeight;" +
                                    "var viewportHeight = window.innerHeight;" +
                                    "return contentHeight > viewportHeight;" +
                                    "})();"
                        ) { result ->
                            // JavaScriptの実行結果をパースして、スクロールが必要かどうかを設定
                            isScrollNeeded = result.toBoolean()
                            println("Scroll Needed: $isScrollNeeded for URL: $url")
                        }
                    }
                }

                // リダイレクトを検知して、lastLoadedUrlを更新する
                override fun shouldOverrideUrlLoading(view: WebView?, url: String?): Boolean {
                    lastLoadedUrl = url
                    println("shouldOverrideUrlLoading: $url")
                    return false // デフォルトのロード処理を継続
                }
            }
        }
    }

    Column(modifier = Modifier.fillMaxSize()) {
        AndroidView(
            modifier = Modifier
                .weight(1f) // WebViewが画面の大部分を占めるようにする
                .fillMaxWidth(),
            factory = {
                // ここでWebViewインスタンスを生成し、返却
                // rememberで生成したインスタンスをここで返す
                webView.apply {
                    layoutParams = ViewGroup.LayoutParams(
                        ViewGroup.LayoutParams.MATCH_PARENT,
                        ViewGroup.LayoutParams.MATCH_PARENT
                    )
                }
            },
            update = { view ->
                // recomposition時にWebViewのプロパティを更新する必要がある場合
                // 例: URLが変わった場合などにここでloadUrlを呼び出す
                // ただし、今回はWebViewClientでURLの追跡と読み込みを行うため、
                // 基本的にはここに特別なロジックは不要
            }
        )

        Spacer(modifier = Modifier.height(16.dp))

        Button(
            onClick = {
                // ボタンが活性な時の処理
                println("Button clicked!")
            },
            enabled = !isScrollNeeded, // isScrollNeededがtrueなら非活性、falseなら活性
            modifier = Modifier
                .fillMaxWidth()
                .padding(horizontal = 16.dp)
        ) {
            Text(text = "WebView外のボタン")
        }
    }

    // デバッグ用にURLをセット
    LaunchedEffect(Unit) {
        // テスト用のURLを設定
        // スクロールが必要なページと不要なページを切り替えて試してみてください
        webView.loadUrl("https://developer.android.com/jetpack/compose/documentation") // スクロールが必要なページ例
        // webView.loadUrl("https://example.com/") // スクロールが不要なページ例
    }
}