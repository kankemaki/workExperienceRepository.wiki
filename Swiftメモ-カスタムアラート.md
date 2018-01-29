```
let alert:UIAlertController = UIAlertController(title:"最終店員確認",
                                                message: "クーポンを本当に本当に本当に使用していいならOKをだめならキャンセルをおしてくださいな",
                                                preferredStyle: UIAlertControllerStyle.alert)
        
//Cancel 一つだけしか指定できない
let cancelAction:UIAlertAction = UIAlertAction(title: "Cancel",
                                               style: UIAlertActionStyle.cancel,
        　　　　　　　　　　　　　　　　　　　　　　　 handler:{
                                                   (action:UIAlertAction!) -> Void in
                                                    print("Cancel")
                                               })

//Destructive 複数指定可
let destructiveAction:UIAlertAction = UIAlertAction(title: "OK",
                                                    style: UIAlertActionStyle.destructive,
                                                    handler:{
                                                        (action:UIAlertAction!) -> Void in
                                                        print("Destructive")
                                                    })
        
//Alertにカスタムしたアクションを追加
alert.addAction(destructiveAction)
alert.addAction(cancelAction)

        
        
// アラート画面を表示させる
present(alert, animated: true, completion: nil)