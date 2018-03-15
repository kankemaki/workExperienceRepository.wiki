導入でjavaでsendgridを使用できるようにしたので、実際にjavaコードで送信してみる。
※送信する際には、必ず、sendgridでidを作成し、それを送信時に設定する必要がある。
なので、必ず、無料でsendgrid登録し、APPkeyを作成すること。
その手順は別ページに載せる。

```
// まずメールオブジェクトを作成しそのオブジェクトに情報を設定していく。
Mail mail = new Mail();

// 送信元の情報を作成する
Email from = new Email("kankeFrom@soft.com");

// メールオブジェクトのフォームに送信元のフォームを設定する
mail.setFrom(from);

// 件名を設定する
mail.setSubject("お試し送信します！");

// メールの形式を設定する。(今回はただのテキスト形式で送信するためプレーンテキストにする。html形式等にしたい場合はそれを指定する)
Content content = new Content("text/plain", "メールの本文ですぜい");

// メールオブジェクトにコンテントを設定する。
mail.addContent(content);

//送信先が10件あるとする
for(int i = 0; i < 10; i++) {
    // 次は宛先単位の情報を設定していく。送信先個別に設定
    Personalization personalization = new Personalization();

    // 送信先個別に設定するemailオブジェクト作成
    Email email = new Email();
    email.setEmail(mailAddress);
    personalization.addTo(email);


```