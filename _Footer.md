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

Accompanist WebView を使わない場合の変更点

AndroidView Composable の使用:

factory ラムダで WebView インスタンスを生成して返します。このブロックはComposablesが最初にCompositionに入るときに一度だけ呼び出されます。
update ラムダは、Recompositionが発生したときに factory で作成された View を更新するために呼び出されます。URLのロードなど、動的な変更をここに記述できます。
WebView インスタンスの手動管理:

remember を使用して WebView インスタンスを保持します。これにより、Recompositionが発生しても同じ WebView インスタンスが再利用されます。
WebViewClient の設定や JavaScriptEnabled の設定も、この remember ブロック内で WebView インスタンスに対して直接行います。
URLのロード:

LaunchedEffect を使用して、webView.loadUrl() を呼び出します。これは WebView インスタンスが Compose に組み込まれた後にのみ実行されるようにするためです。
なぜ Accompanist WebView が推奨されるのか？

AndroidView を直接使用する方法でも機能しますが、Accompanist WebView は以下のような利点を提供するため、多くの場合推奨されます。

状態管理の簡素化: rememberWebViewState や WebViewNavigator のようなヘルパー関数が提供されており、WebViewのライフサイクルやナビゲーションの状態管理がより簡単になります。
ライフサイクルとの連携: Accompanist WebView は内部でWebViewのライフサイクルイベント（一時停止、再開など）を適切に処理します。AndroidView を直接使う場合、これらのライフサイクルイベントを手動で処理する必要がある場合があります（特にパフォーマンスが重要なアプリの場合）。
バックプレスハンドリング: captureBackPresses などの便利な機能があり、WebView内部の履歴を使った戻る操作を簡単に実装できます。
一般的なユースケースへの対応: Webコンテンツの表示に関する一般的な課題（例えば、JavaScriptとの連携やファイルダウンロードなど）に対して、より最適化されたAPIを提供していることがあります。
したがって、特別な理由がない限り、Accompanist WebView を使う方が、より簡潔でメンテナンスしやすいコードになる傾向があります。しかし、もし依存関係を最小限に抑えたい、あるいは特定のカスタム動作が必要で Accompanist が提供する抽象化が邪魔になる場合は、AndroidView を直接使用する方法が有効です。


ソース






if (url == lastLoadedUrl) {こちらで最終的なページである可能性が高いと判定できるのはなぜですか


if (url == lastLoadedUrl) で最終的なページである可能性が高いと判断できるのは、リダイレクトの動作原理に基づいています。

Web ページの読み込みでは、ある URL をリクエストした際に、サーバー側またはクライアント側で別の URL へ自動的に転送されることがあります。これがリダイレクトです。

WebViewClient のコールバックメソッドの呼び出し順序と、url および lastLoadedUrl の値の変化は以下のようになります。

shouldOverrideUrlLoading(view: WebView?, url: String?):

新しい URL の読み込みが開始される直前に呼び出されます。
ここで lastLoadedUrl = url を実行することで、次に読み込まれる予定の URL を lastLoadedUrl に保持します。
onPageStarted(view: WebView?, url: String?, favicon: Bitmap?):

実際にページの読み込みが開始されたときに呼び出されます。
ここでも lastLoadedUrl = url を実行していますが、これは shouldOverrideUrlLoading で設定された lastLoadedUrl が、リダイレクト後の実際の開始 URL と一致していることを確認する意味合いもあります。
onPageFinished(view: WebView?, url: String?):

ページの読み込みが完了したときに呼び出されます。
引数の url は、読み込みが完了したページの最終的な URL を示します。
if (url == lastLoadedUrl) の論理
リダイレクトが発生している場合:

例えば、http://example.com/old をリクエストしたが、これが http://example.com/new にリダイレクトされる場合を考えます。
shouldOverrideUrlLoading や onPageStarted が http://example.com/old で呼ばれた後、http://example.com/new へリダイレクトが発生すると、再度 shouldOverrideUrlLoading や onPageStarted が http://example.com/new で呼ばれ、lastLoadedUrl は http://example.com/new に更新されます。
このとき、http://example.com/old の onPageFinished が呼ばれたとしても、その際の url は http://example.com/old ですが、lastLoadedUrl はすでに http://example.com/new に更新されているため、url == lastLoadedUrl は false になります。
リダイレクトが完了し、最終的なページが読み込まれた場合:

リダイレクトが収束し、ある URL（例: http://example.com/final）のページが実際に最後まで読み込まれたとします。
この場合、shouldOverrideUrlLoading や onPageStarted で lastLoadedUrl が http://example.com/final に設定され、その後の onPageFinished も同じ http://example.com/final で呼び出されます。
結果として、onPageFinished の引数 url と、あなたが保持している lastLoadedUrl が一致するため、if (url == lastLoadedUrl) が true になります。
まとめ
この条件は、「現在読み込みが完了したページの URL が、最後に WebView がロードを開始した（またはリダイレクトによって次にロードしようとした）URL と同じである」ことを意味します。つまり、それ以上リダイレクトが発生せず、この URL が最終的な目的地であると判断できる可能性が高い、ということです。

これにより、リダイレクト途中で何度も onPageFinished が呼ばれることを考慮し、最終的に表示されているページに対してのみスクロール判定の JavaScript を実行できます。






-------





@Composable
fun WebViewWithScrollDetection(
    url: String,
    modifier: Modifier = Modifier,
    onButtonClick: () -> Unit
) {
    // スクロール要否フラグ
    var canScroll by remember { mutableStateOf(false) }

    Column(modifier = modifier.fillMaxSize()) {
        // 1. WebView 部分（縦に伸ばす）
        AndroidView(
            factory = { context ->
                WebView(context).apply {
                    layoutParams = ViewGroup.LayoutParams(
                        ViewGroup.LayoutParams.MATCH_PARENT,
                        ViewGroup.LayoutParams.MATCH_PARENT
                    )
                    // JS 評価を許可
                    settings.javaScriptEnabled = true
                    webViewClient = object : WebViewClient() {
                        override fun onPageFinished(view: WebView, url: String) {
                            // 2. ページ読み込み完了ごとに「スクロール可能か？」を JS でチェック
                            view.evaluateJavascript(
                                """
                                (function() {
                                  // body 全体の高さとビューポートの高さを比較
                                  return document.body.scrollHeight > window.innerHeight;
                                })();
                                """.trimIndent()
                            ) { result ->
                                // result は "true" または "false" の文字列
                                canScroll = (result == "true")
                            }
                        }
                    }
                    loadUrl(url)
                }
            },
            update = { /* 必要なら URL の再読み込み など */ },
            modifier = Modifier
                .weight(1f)              // 画面の残りをぜんぶ WebView に使う
                .fillMaxWidth()
        )

        Spacer(modifier = Modifier.height(8.dp))

        // 3. WebView 外のボタン
        Button(
            onClick = onButtonClick,
            enabled = canScroll,
            // 見た目の差をなくす：有効／無効どちらも同じ色
            colors = ButtonDefaults.buttonColors(
                containerColor = MaterialTheme.colorScheme.primary,
                disabledContainerColor = MaterialTheme.colorScheme.primary,
                contentColor = MaterialTheme.colorScheme.onPrimary,
                disabledContentColor = MaterialTheme.colorScheme.onPrimary
            ),
            modifier = Modifier
                .fillMaxWidth()
                .height(48.dp)
        ) {
            Text("次へ")
        }
    }
}
