人のソースを見た際の勝手なメモ
よくわかっていないが。


おそらくやっていること
アプリでログインAPIを呼び出し、webViewでTOPページ等を表示させる場合に、アプリでのログイン情報を持ち回させる方法？
一部だけメモ。いずれやりたい時が来た時のためのメモ

AppDelegate.swift<br>
通常アプリケーションデリゲートクラス
```
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {

        // Cookie取得
        let cookies = HTTPCookieStorage.shared.cookies(for: NSURL(string: "持ち回りさせるURL") as! URL)
        
        // 取得したCookie情報を削除
        for cookie in cookies! {
            HTTPCookieStorage.shared.deleteCookie(cookie)
        }
        
        return true
    }
```
Top.swift
webView読み込み時にリクエストにCookie情報を設定して、WebViewをロードさせている。<br>ログイン情報のCookie設定は割愛
```
func openUrl(stringUrl: String) {
  if let url = URL(string: stringUrl) {
    var urlReq = URLRequest(url: url)
    let cookies = HTTPCookieStorage.shared.cookies(for: NSURL(string: 持ち回りさせたいURL) as! URL)
    urlReq.allHTTPHeaderFields = HTTPCookie.requestHeaderFields(with: cookies!)
    webView.loadRequest(urlReq)
  }
}
```