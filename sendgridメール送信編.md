導入でjavaでsendgridを使用できるようにしたので、実際にjavaコードで送信してみる。  
※送信する際には、必ず、sendgridでAppkeyを作成し、それを送信時に設定する必要がある。  
なので、必ず、会員登録(無料で動作検証等は問題なし)でsendgrid登録し、APPkeyを作成すること。  
[APP_KEY作成](https://sendgrid.kke.co.jp/docs/User_Manual_JP/Settings/api_keys.html) 


```
public class SendgridCreate {

// まずメールオブジェクトを作成しそのオブジェクトに情報を設定していく。
Mail mail = new Mail();

// 送信元の情報を作成する（送信元のアドレス設定）
Email from = new Email("kankeFrom@soft.com");

// メールオブジェクトのフォームに送信元のフォームを設定する
mail.setFrom(from);

// 件名を設定する
mail.setSubject("お試し送信します！");

// メールの形式を設定する。(今回はただのテキスト形式で送信するためプレーンテキストにする。html形式等にしたい場合はそれを指定する)
// 本文にある-index-はこのあと説明するので一旦気にしなくてよい
Content content = new Content("text/plain", "メールの本文ですぜい -index-");

// メールオブジェクトにコンテントを設定する。
mail.addContent(content);

//送信先が10件あるとする(要素だと0からだが、今回は1からとしている。なので要素にアクセスする際は-1する)
for(int i = 1; i <= 10; i++) {
    // 次は宛先単位の情報を設定していく。送信先個別に設定
    Personalization personalization = new Personalization();

    // 送信先個別に設定するemailオブジェクト作成
    Email email = new Email();

    // eメールオブジェクトに宛先アドレスを設定
    email.setEmail("kankeTO" + i + "@soft.com");

    // 宛先単位のオブジェクトの宛先に設定
    personalization.addTo(email);

    // 送信先一通単位での、ユニークキーを作成し、リクエストに設定(これは宛先単位で情報を識別したいときに好きな名前で設定できる)
    String id = "識別ID:";
    String uniqueId = id + "_" + i;

    // addCustomArgでユニークキーを追加していく、第一引数でユニークキーの名前、第二引数で値
    personalization.addCustomArg("uniqueId", uniqueId);

    // もう一個ユニークキーを追加
    String test = "ユニークテスト:"
    String uniqueId2 = test + "_" + i;
    personalization.addCustomArg("uniqueId2 ", uniqueId2);

    // 宛先単位で本文に個別に値を設定したい場合(今回は今ループしているインデックス番号入れる)ループ前に本文設定した際に-index-という文字を記載したが
    // そこを置換して、宛先単位で可変にする。addSubstitutionで置換対象の設定を追加していく、
    // この設定がないと置換されないので当然-index-がそのまま出力される。
    personalization.addSubstitution("-index-", i);
    
    // 宛先単位の情報をmailオブジェクトに追加していく
    mail.addPersonalization(personalization);

    // sendgridでは、最大で1000件単位で一度送信しなくてはならない制限があるため条件いれてその場合は送信する
    // 今回は10件ループにしているので、5件単位で、一度送信するようにしてみる
    // iは1からなので5なら5件なので割って余りがなければ送信タイミング、または最後の宛先なら送信タイミング
    if ( (i % 5 == 0) || 
                (mailUserIndex == mailUserListSize)) {
        // 送信用のインスタンス生成(引数にはappkeyを設定。sendgridを無料登録してダッシュボードにappkey作成があるので作ってできた値を指定)
        SendGrid sg = new SendGrid("appId");
        Request request = new Request();
        request.setMethod(Method.POST);
        request.setEndpoint("mail/send");
        request.setBody(mail.build());
        Response response;
　　　　 // 実行
        response = sg.api(request);

        // 送信要求済みの情報を削除
        mail.getPersonalization().clear();
    }
}
}
```
これで送信完了。  
しかし、この状態だと、sendgridへ送信要求しただけなので、そのあとにsendgridで送信した結果を確認する必要がある。  
sendGridの管理画面でその情報は確認できるが、ソース上で管理したい場合はwebhook機能を使用して管理できる。  
sendgridのマイページで、送信要求した情報の状況に変更があった場合にその情報をPOSTする先の指定ができる。  
ではそれを受け取る場合の処理等々上の話も含めて下記ページに記載。  
[[sendgridメール送信状況変更POST受け取り編]]

