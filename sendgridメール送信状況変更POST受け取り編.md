前回送信[[sendgridメール送信編]]を作成したが(正確にはsendGridへの送信要求)  
sendGridでは、要求を受け、そのあとに送信実施成功や、失敗等を、POSTしてくれる機能がある。  
それもダッシュボートでPOST先を設定するだけである。その方法はsendGridの下記ページにある。  
[Event Webhook](https://sendgrid.kke.co.jp/docs/Tutorials/C_Manage_Events/using_event_webhook.html)  
今回は、POSTされてきた場合のクラス作成を記載する。  
(前提として、POSTされる情報をこちら側で指定できる。今回はdelivered、dropped、bounceのみPOSTされる設定とする)  

```
/**
 * 
 * sendgridから、メールのステータス情報が変更された場合の情報フォーム
 *
 */
@Data
public class MailUpdateForm {

    List<SendgridUpdateInfoForm> mailUpdateBeanList;

}

```

```
/**
 * 
 * sendgridから、メール配信状況が更新された場合情報格納用bean
 *
 */
public class SendgridUpdateInfoForm {

    private String ip;

    private String timestamp;

    @JsonProperty("smtp-id")
    private String smtpId;

    private String tls;

    /**
     * こちら側で設定した1通単位のユニークキー
     */
    private String uniqueId;
    
    /**
     * こちら側で設定した1通単位のユニークキー2
     */
    private String uniqueId2;

    @JsonProperty("sg_event_id")
    private String sgEventId;

    @JsonProperty("sg_message_id")
    private String sgMessageId;
    
    private String event;
    
    private String email;
    
    private String status;
    
    private String reason;
    
    private String type;
    
    private String response;
}
```
上記を、POSTされたJSONとのマッピングに使用するオブジェクトとする。

```
    /**
     * メール配信状況を更新する
     * 
     * @param form sendgridからの更新情報格納用フォーム(マッピングはJSONのアノテーションでしているものとする。)
     * @throws Exception システム例外
     */
public class CrisisDistributionMailUpdateLogic {
    /**
     * メール配信状況を更新する
     * 
     * @param form sendgridからの更新情報格納用フォーム
     * @throws Exception システム例外
     */
    public void mailDeliveryUpdate(List<SendgridUpdateInfoForm> form) throws Exception {

        // POSTされてきた情報分繰り返す
        for (SendgridUpdateInfoForm sendgridInfo :form) {
            
            // 送信編で設定した、ユニークIDを取得
            String uniqueId = sendgridInfo.getUniqueId();
            // 送信編で設定した、ユニークID2を取得
            String uniqueId2 = sendgridInfo.getUniqueId2();

            // あとはほかに取得したい情報があれば取得すればよいだけ。
        }
        logger.debug("メール配信状況を更新:終了");
    }
}
```

ざっくり
delivered、dropped、bounce以外も欲しいなら、sendGridでのPOST情報みてプロパティ増やしたりする。  
[sendGridからの更新POST情報](https://sendgrid.kke.co.jp/docs/API_Reference/Webhooks/event.html)