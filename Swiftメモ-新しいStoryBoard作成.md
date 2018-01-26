StoryBoardを新しく作成し、シンプルな画面遷移を実装させる。

1. StoryBoardフォルダで、右クリック、new fileでStoryBoardを選択し、ファイル名を入力し作成
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像1.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像2.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像3.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像4.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像5.png)

この段階だと、何も画面がない状態。  
2. 画面を追加する。  
右側のユーティリティエリアの、objectライブラリを開き、View Controllerを選択し、真ん中にドラッグ&ドロップする。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像6.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像7.png)
これで画面の作成が完了。  
このままだと、何も表示しない画面となるので、Labelも配置する。  
要領は、ViewControllerと同じで選択するものをLabelに変えるだけ。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像10.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像11.png)


ついでに、画面の識別名が未設定なので設定する。(コードから条件によってこの画面に飛ばす処理等々が必要になった時に識別名の設定が必要。特に不要であれば設定しなくても良い。キャプチャでは設定しているが設定しなくても良い。名前はsampleView1とする。キャプチャだと頭文字が大文字だが小文字とすること)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像8.png)
また、下記のチェックがデフォルト未チェックなので、かならずstoryBoard内で初めに遷移させたい画面にはチェックを入れること。一つもチェックが入らないと、シミュレーターで真っ黒い画面になる。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像9.png)
StoryBoardでScene(画面)作成は完了したので、それに紐づくViewControllerを作成する。  
作成の仕方は、上記StoryBoardと同じで、作成先をViewController内にして、ファイルの種類をswiftにするだけで良い。  
ファイル名をわかりやすいようにSampleView1とする。(Scene(画面)の識別名と同じ名前にしているが、完全一致だと、コード上でアクセスしたいときに弊害が出る？なので小文字と大文字に変更してみているが正しいのかは不明。参考にしたコードがそうなっていた)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像12.png)
SampleView1を開き、下記変更する
```
//
//  SampleView1.swift
//  SampleProject
//
//  Created by eB-B-N0023 on 2018/01/26.
//  Copyright © 2018年 eB-B-N0023. All rights reserved.
//
// UIKitに変更
import UIKit

// UIViewControllerを継承したSampleView1クラスを作成する
class SampleView1: UIViewController {
    // 起動時(インスタンス生成時)に呼ばれるメソッド
    override func viewDidLoad() {
        super.viewDidLoad()
    }
    // メモリリーク時に呼び出されるメソッド
    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
    } 
}
```
Scene(画面)に、ViewControllerを紐づける
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像13.png)

ラベルの文字を書き換えるため、  
Scene(画面)のLabelオブジェクトをSampleView1で扱えるようにする。  
まず、Scene(画面)とSampleView1を画面上に二つ表示させる。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像14.png)
見辛いので右の上にあるボタンで、ユーティリティエリアを非表示にする  
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像15.png)
二画面でそれぞれの画面を開く、optionボタンを押下しながら、LabelをドラッグしSampleView1上にドロップさせる。  

![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像16.png)

ドロップさせると下記のように出るので、適当に名前をつける
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像17.png)

コードにlabelの接続コードが設定されていることがわかる
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像18.png)

起動時にlabelに文字列を設定するように、SampleView1を開き、下記変更する
```
//
//  SampleView1.swift
//  SampleProject
//
//  Created by eB-B-N0023 on 2018/01/26.
//  Copyright © 2018年 eB-B-N0023. All rights reserved.
//
// UIKitに変更
import UIKit

// UIViewControllerを継承したSampleView1クラスを作成する
class SampleView1: UIViewController {
    @IBOutlet weak var labelObject: UILabel!
    // 起動時(インスタンス生成時)に呼ばれるメソッド
    override func viewDidLoad() {
        super.viewDidLoad()
        // 書き換える
        labelObject.text = "Wryyyyyyyyyyy"
    }
    // メモリリーク時に呼び出されるメソッド
    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
    } 
}
```

これで完成。
シミュレーターで確認する。
Main.storyboardが最初の遷移先に指定されている場合は、下記を一時的に今回のstoryBoardCreate.storyboardに変更して確認する。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像19.png)
左上の再生ボタンを押下するとシミュレーターが立ち上がり下記画面が出力される。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像20.png)

以上！
注意点として、label等をソースコードにドロップして、接続をコードに作成した際に、消す場合には必ず、ソースコードから消すだけでなく、StoryBoardからの接続も消すこと！でないと実行時にエラーとなるので注意！  
コメントアウトして削除する。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像21.png)
StoryBoardで見ると、接続部分に！マークが出ているのがわかる。ちゃんとこちらもバツボタンで削除すること。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/新しいStoryBoard作成画像22.png)
