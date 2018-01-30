プロジェクトからtabbed appを選択して作成。(デフォルトで用意した状態になるので便利。)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像1.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像2.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像3.png)
シミュレータを動かすと、この時点ですでに動く状態ににはなっている。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像4.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像5.png)
ここから色々手を加えて行く。  
tabの画像を変更する。  
変更したい、tabの画像を格納する。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像6.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像7.png)
今回は、一番左のtabの画像と表示文字を変更。  
Firstのtabを選択し、Titleを変更後にし、imageを先ほど追加した画像に設定。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像9.png)
シミュレーターで動かすと変更されていることがわかる。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像10.png)
今度は、tabにバッチをつけたい場合  
まず、tab bar全体の動作を追加したい場合は、下記のTab Bar Controllerに紐づくViewControllerを作成する。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像11.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像12.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像13.png)
作成したファイルの中身を下記に変更。
```
//
//  TabBarViewController.swift
//  SampleProject
//
//  Created by eB-B-N0023 on 2018/01/30.
//  Copyright © 2018年 eB-B-N0023. All rights reserved.
//

import UIKit

class TabBarViewController: UITabBarController {

    override func viewDidLoad() {
        // 起動時(インスタンス生成時)
        super.viewDidLoad()

        // Tab Barの二番目(Second)を取得
        let tab = tabBar.items?[1]
        
        // 二番目(Second)にnewというバッチを付与
        tab?.badgeValue = "new"
    }

    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
        // Dispose of any resources that can be recreated.
    }
    
    override func tabBar(_ tabBar: UITabBar, didSelect item: UITabBarItem) {
        // tabが切り替わるたびに呼ばれるメソッド
        
        // 二番目(Second)のTab Barの場合
        if item.title == "Second" {
            // バッチを削除
            item.badgeValue = nil
        }
    }
}
```
Tab Bar Controllerに紐づける
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像14.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像15.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像16.png)

First画面やSecond画面の後にViewを追加した場合について、通常通り画面を追加してみる。  
単純に、Third画面を追加し、First画面にボタンを追加し、押下するとThird画面に遷移するようにしてみる。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像17.png)
シミュレータを動かして確認。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像18.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像19.png)
結果、当然戻るボタンもないし、Tab Bar もない。  
Tab Bar単位で遷移処理をさせる場合は、単純にTab Bar ControllerとFirst画面(Secondでもならそこにも)の間にNavigation Controllerを挿入すれば良い。  
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像20.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像21.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像22.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像23.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/タブバー画像24.png)
