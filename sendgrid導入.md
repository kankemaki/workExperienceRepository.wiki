javaでsendgridのwebAPIを使用する際のメモ。
jarをダウンロードして取得したりなんなり、いろいろ方法があるが、今回はgradleを使用した場合の手順について記載する。

下記ファイルに読み込み追加
build.gradle

Mavenリポジトリにsendgridのjarが存在するためmavenリポジトリから取得する。

リポジトリをmavenセントラル指定
```
repositories {
    mavenCentral()
}
```

ライブラリ指定
```
dependencies {
    // 追加ライブラリ
    compile group: 'com.sendgrid', name: 'sendgrid-java', version: '4.1.2'
}
```
新規でgradle使うようにするなら他の記載も必要だが、すでに使っていて、これで追加して使えるようにしたい場合は上記でOK