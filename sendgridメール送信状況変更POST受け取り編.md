前回送信を作成したが(正確にはsendGridへの送信要求)、sendGridでは、要求を受け、そのあとに送信実施成功や、失敗等を、POSTしてくれる機能がある。それもダッシュボートでPOST先を設定するだけである。その方法は別のページで説明する。
今回は、POSTされてきた場合のクラス作成を記載する。(前提として、POSTされる情報をこちら側で指定できる。今回はdelivered、dropped、bounceのみPOSTされる設定とする)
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