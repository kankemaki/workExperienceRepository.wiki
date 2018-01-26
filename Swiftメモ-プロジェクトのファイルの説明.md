プロジェクト作成時にできたファイルについての説明。
下記は[swiftメモ　プロジェクト作成](https://github.com/kankemaki/workExperienceRepository/wiki/Swiftメモ-プロジェクト作成)
を参照で、説明する。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/はじめに画像8.png)

* StoryBoradとは  
画面のレイアウトや画面遷移をGUIベースで作成（設定）できる。  
※StoryBoradを使わずにコードで、画面遷移させたり、画面のオブジェクト作成して追加等もできる。　　

  * LaunchScreen.storyboardとは  
  アプリ起動時に、アプリの起動が完了するまでに表示させる待ち画面のストーリーボードの役割のはず。（デフォルト設定、変更可能）

  * Main.storyboardとは  
  アプリ起動時に初めに呼ばれるストーリーボード(デフォルト設定、変更可能)
  
  上記、待ち画面や、最初のストーリーボードの設定は下記で変更できると思われる。  
  Main Interfaceに初期遷移ストーリーボードの指定  
  Launch Screen Fileに待ち画面のストーリーボードの指定
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/はじめに画像10.png)


  * Sceneとは  
  Main.storyboardを開くと、下記のようにView Controller Sceneというものが存在する。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/はじめに画像9.png)
  これは、storyboard内の画面一つに対し、一つ作成され、その画面の作成(設定)情報になる。  
  サンプルのMain.storyboardには、現在画面一つの定義しかないため、一つのSceneのみ存在している状態。  
  　

* ViewControllerとは  
その名の通り、画面をコントロールする。  
原則、一つの画面に一つのViewControllerを作成し、その中に処理を実装する。

* AppDelegate.swiftとは  
アプリ全体のライフサイクルイベントを処理する。  
例えば、アプリを起動した時に処理を実行させたい場合は下記のメソッドを定義する
```
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {ここにアプリ起動時にさせたい処理を記載}
```

以上が、簡単な説明。  
では、一つのSence(画面)に、一つのViewControllerが原則とあるが、その紐付けをどこで行うかというと、 
Story Boradの対象のSence(画面)を選択した状態で、画面右側のインスペクタエリアを選択し、Custom ClassのClassに紐づけたいViewControllerを設定する。  
これで紐づけは完了  
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/はじめに画像11.png)

ついでに、StoryBoradの初期画面はどのSence(画面)になるかの設定は下記  
Is initial View Controllerにチェックをつければ、その画面がそのストーリーボード内の初期遷移画面となる。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/はじめに画像12.png)