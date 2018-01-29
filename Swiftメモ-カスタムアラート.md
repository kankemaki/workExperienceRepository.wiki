        let alert:UIAlertController = UIAlertController(title:"alert",
                                                        message: "alertView",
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
        
        //AlertもActionSheetも同じ
        alert.addAction(destructiveAction)
        alert.addAction(cancelAction)

        
        
        //表示。UIAlertControllerはUIViewControllerを継承している。
        present(alert, animated: true, completion: nil)
