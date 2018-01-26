プロジェクト作成時にできたファイルについての説明。
下記は[swiftメモ　プロジェクト作成](https://github.com/kankemaki/workExperienceRepository/wiki/Swiftメモ-プロジェクト作成)
を参照で、説明する。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/はじめに画像8.png)

* StoryBoradとは  
画面のレイアウトや画面遷移をGUIベースで作成（設定）できる。  
※自分でコードで、画面遷移させたり、画面のオブジェクト作成して追加等もできる。　　

  * LaunchScreen.storyboardとは  
  アプリ起動時に、アプリ起動処理等々の処理が終了するまでの待ち画面の役割。（要はアプリタッチして処理が終わるまで何も表示されないとユーザーが分かりらいので、こちらで用意した待ち画面を表示するだけ）

  * Main.storyboardとは  
  アプリ起動時に初めに呼ばれるストーリーボード(デフォルトで設定されているだけなので、変更可能)

  * Sceneとは
  Main.storyboardを開くと、下記のようにView Controller Sceneというものが存在する。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/はじめに画像9.png)
  これは、storyboard内の画面一つに対し、一つ作成され、その画面の作成（設定）に使用する。
  サンプルはMain.storyboardには、現在画面一つのため一つのSceneのみ存在している状態。
  
　

* ViewControllerとは  
その名の通り、画面をコントロールする。  
原則、一つの画面に一つのViewControllerを作成し、その中に処理を実装する。

* AppDelegate.swiftとは  
アプリ全体のライフサイクルイベントを処理する。  
例えば、アプリを起動した時に処理を実行させたい場合は下記のメソッドを定義する
```
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {ここにアプリ起動時にさせたい処理を記載}
```