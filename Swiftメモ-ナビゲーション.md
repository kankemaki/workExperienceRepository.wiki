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