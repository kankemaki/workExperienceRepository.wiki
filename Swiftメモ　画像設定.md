1. 画像をプロジェクトに追加する。
  * Assets.xcassetsフォルダを開き、中央辺りにあるApplconに表示させてい画像をドロップする。
  ![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/プロジェクト画像追加1.png)

  * ドロップすると、下記のように画像が登録される。
    1x,2x,3xは同じ画像で、別サイズパターンを登録できる？
    1x通常画像、2xは2倍の画像サイズ等々に利用？
  ![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/プロジェクト画像追加2.png)

2. コードで画像設定処理を行う
```
import UIKit

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()

        // 画像インスタンス生成（読み込みたいファイル名を記載）
        let imageTmp:UIImage = UIImage(named:"image1")!
        
        // 画像の枠を作成(UIImageView)
        let imageView:UIImageView = UIImageView(frame: CGRect(x: 0, y: 0, width: 300, height: 300))

        // 画像をUIImageViewに設定
        imageView.image = imageTmp
        
        // 画面のサイズを取得
        let width = UIScreen.main.bounds.size.width
        let height = UIScreen.main.bounds.size.height

        // 画像の表示位置を設定
        imageView.layer.position = CGPoint(x: width/2, y:  height/2)
        
        // UIImageViewをViewに追加する.
        self.view.addSubview(imageView)
    }

    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
        // Dispose of any resources that can be recreated.
    }
}
```

※画像に日本語名を使うと、ファイルが認識されなかったので、英名に変更。