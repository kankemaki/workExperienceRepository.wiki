アラート画面をカスタムする場合。
アクションタイプにはcancel、destructive、Defaultがある。
```
        let alert:UIAlertController =
            UIAlertController(title:"確認",
                              message: "よいのであれば",
                              preferredStyle: UIAlertControllerStyle.alert)
        
        //Cancel 一つだけしか指定できない
        let cancelAction:UIAlertAction =
            UIAlertAction(title: "Cancel",
                          style: UIAlertActionStyle.cancel,
                          handler:{
                            (action:UIAlertAction!) -> Void in
                            print("Cancel")
            })
        
        //Destructive 複数指定可（これ指定すると赤文字になる）
        let destructiveAction:UIAlertAction =
            UIAlertAction(title: "OK",
                          style: UIAlertActionStyle.destructive,
                          handler:{
                            (action:UIAlertAction!) -> Void in
                            print("Destructive")
            })
        
        //Default 複数指定可
        let defaultAction:UIAlertAction =
            UIAlertAction(title: "Default",
                          style: UIAlertActionStyle.default,
                          handler:{
                            (action:UIAlertAction!) -> Void in
                            print("Default")
            })
        
        //Alertにカスタムしたアクションを追加
        alert.addAction(destructiveAction)
        alert.addAction(cancelAction)
        
        
        
        // アラート画面を表示させる
        present(alert, animated: true, completion: nil)
```