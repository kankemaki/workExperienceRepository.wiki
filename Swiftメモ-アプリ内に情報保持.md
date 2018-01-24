アプリ内で情報保持する方法。

* アプリ内情報保持処理
```
// アプリ内で保持する、情報を取得
let userDefaults = UserDefaults.standard

```

* アプリ内情報取得処理
```
// アプリ内で保持する、情報を取得
let userDefaults = UserDefaults.standard

// アプリ内で保持するキー指定の情報を取得
let id = userDefaults.string(forKey: "キー値を記載")

// パスワード
let pwd = AppDelegate.decryptPassword(encryptPassword: userDefaults.string(forKey: DefineCommon.FILE_PWD))
```

* アプリ内情報取得処理
```

```