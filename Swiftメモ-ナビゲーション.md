シングルでプロジェクトを作成している。
構成については[swiftメモ　プロジェクト作成](https://github.com/kankemaki/workExperienceRepository/wiki/Swiftメモ-プロジェクト作成)と同じ。  
今回は一覧から選択し、遷移するサンプルで実装。  
ナビゲーションコントローラーをドラッグ＆ドロップする。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/ナビゲーション画像1.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/ナビゲーション画像2.png)
Storyboard内の初期画面遷移の設定をナビゲーションコントローラーに行う。  
Is initial View Controllerwをチェックする。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/ナビゲーション画像3.png)
一覧に表示する項目単位の設定を行う。  
Styleをsubtitleに変更(2項目表示になる)  
StyleをIdentifierにCellと命名(コード上で設定時に使用するため)  
AccessoryにDisclosure Indicatorを設定(cellに矢印的なマークがつき押下するとわかるように)  
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/ナビゲーション画像4.png)
Cellから遷移するように、Cellを選択し、Controlボタンを押しながらドラッグして結ぶ
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/ナビゲーション画像5.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/ナビゲーション画像6.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/ナビゲーション画像7.png)
一覧から遷移後の最後の画面や一覧画面にタイトルをつけておく
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/ナビゲーション画像8.png)
ナビゲーションアイテムをドラッグして、タイトルの部分にドロップして詳細という名前を設定
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/ナビゲーション画像9.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/ナビゲーション画像10.png)
一覧のViewControllerを作成する。
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/ナビゲーション画像11.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/ナビゲーション画像12.png)
作成したファイルの中身を以下に。
```
//
//  ListViewController.swift
//  SampleProject
//
//  Created by eB-B-N0023 on 2018/01/30.
//  Copyright © 2018年 eB-B-N0023. All rights reserved.
//

import UIKit

class ListViewController: UITableViewController {
    
    // 一覧で表示する情報
    let dispList = [(name: "test1", tall:"165cm"),(name: "test2", tall:"175cm"),(name: "test3", tall:"185cm")]

    override func viewDidLoad() {
        super.viewDidLoad()
    }

    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
    }

    override func numberOfSections(in tableView: UITableView) -> Int {
        // セクション数
        return 1
    }

    override func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        // cellの項目数
        return dispList.count
    }

    override func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        
        // 項目毎のCellの情報設定
        let cell = tableView.dequeueReusableCell(withIdentifier: "Cell", for: indexPath)
        
        // 1項目目と、2項目目に名前と身長を設定
        cell.textLabel?.text = dispList[(indexPath as NSIndexPath).row].name
        cell.detailTextLabel?.text = dispList[(indexPath as NSIndexPath).row].tall

        return cell
    }

    override func prepare(for segue: UIStoryboardSegue, sender: Any?) {
        // 遷移のsegueを取得し、一覧から詳細の遷移の場合(storyboardで遷移のsegueに名前つけること！)
        if segue.identifier == "showDetail" {
            // 選択されたindex取得
            let indexPath = self.tableView.indexPathForSelectedRow
            
            // そのcell取得
            let cell = tableView.cellForRow(at: indexPath!) as UITableViewCell!
            
　　　　　　　// 遷移先のコントローラに値を受け渡す
　　　　　　　(segue.destination as! ViewController).data = (name: cell?.textLabel?.text, tall: cell?.detailTextLabel?.text) as? (name: String, tall: String)
        }
    }
}
```

```
//
//  ViewController.swift
//  SampleProject
//
//  Created by eB-B-N0023 on 2018/01/30.
//  Copyright © 2018年 eB-B-N0023. All rights reserved.
//

import UIKit

class ViewController: UIViewController {
    
　　 // 一覧から値を引き継ぐための変数
    var data:(name: String, tall: String)?

　　 // 表示させるものがなかったので,storyboardにラベル二個追加して、コードと接続
    @IBOutlet weak var test2: UILabel!
    @IBOutlet weak var test1: UILabel!
    override func viewDidLoad() {
        super.viewDidLoad()
　　　　　// ラベルに選択された項目を設定
        test1.text = data?.name
        test2.text = data?.tall
    }

    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
        // Dispose of any resources that can be recreated.
    }
}
```

あとはsceneと作成したViewControllerを結ぶだけ。  
結果問題なし
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/ナビゲーション画像13.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/ナビゲーション画像14.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/ナビゲーション画像15.png)
![](https://github.com/kankemaki/workExperienceRepository/blob/master/swift/images/imageAdd/ナビゲーション画像16.png)
