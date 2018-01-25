二種類のプロパティファイル読み込み方法を記載する。  
プロパティファイルは下記とする。  
Sample.properties
```
sampleId=12345
sampleName=baki
sampleAge=
```
* java.util.ResourceBundleを使用する方法
実行クラス
```
package main;
import java.util.ResourceBundle;

public class Main {
	public static void main(String[] args) {
		// プロパティファイルを読み込む
		ResourceBundle rb = ResourceBundle.getBundle("Sample");

		// 先頭のkeyを取得
		String key = rb.getKeys().nextElement();

		// 先頭のkeyの値を取得する
		System.out.println(rb.getString(key));
	}
}
```
ResourceBundle使用する際の注意点
  1. ファイルは実行ファイルと同じディレクトリに配置し、拡張子は付けない。
  2. パス/ファイルのような指定はできない。

* java.util.Propertiesを使用する方法  
こちらの場合はパス/ファイルの指定ができる。
実行クラス
```
package main;

import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.IOException;
import java.io.InputStream;
import java.util.Properties;

public class Main {
	public static void main(String[] args) {
		// プロパティインスタンス作成
		Properties properties = new Properties();
		try {
			// 読み込みたいプロパティファイルの接続オブジェクト作成
			InputStream inStream = new FileInputStream("C:/workspace_kanke/Sample/src/Sample.properties");

			// プロパティ読み込み
			properties.load(inStream);

			// プロパティ取得
			System.out.println(properties.getProperty("sampleId"));
			System.out.println(properties.getProperty("sampleName"));

			// 存在するが値がない場合=""
			System.out.println(properties.getProperty("sampleAge"));

			// 存在しないkeyを指定した場合=null
			System.out.println(properties.getProperty("nasi"));
		} catch (FileNotFoundException e) {
			// TODO 自動生成された catch ブロック
			e.printStackTrace();
		} catch (IOException e) {
			// TODO 自動生成された catch ブロック
			e.printStackTrace();
		}
	}
}
```

実行結果
```
12345
baki

null
```

上記に種類がある。

作成時の文字コード注意点
