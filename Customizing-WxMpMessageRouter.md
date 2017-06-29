[weixin-java-tools](https://github.com/wechat-group/weixin-java-tools) provides WxMpMessageRouter to dispatch inbound WeChat message/event to custom handlers. You can provide a subclass of `WeChatMpInboundMessagingConfigurerAdapter` to configure the dispatching [rules](https://github.com/wechat-group/weixin-java-tools/wiki/MP_%E5%BE%AE%E4%BF%A1%E6%B6%88%E6%81%AF%E8%B7%AF%E7%94%B1%E5%99%A8): 

```java
import com.github.hippoom.wechat.mp.autoconfigure.messaging.WeChatMpInboundMessagingConfigurerAdapter;
import lombok.RequiredArgsConstructor;
import me.chanjar.weixin.common.api.WxConsts;
import me.chanjar.weixin.mp.api.WxMpMessageRouter;
import org.springframework.context.annotation.Configuration;

@Configuration
@RequiredArgsConstructor
public class WeChatMpInboundMessageConfiguration 
    extends WeChatMpInboundMessagingConfigurerAdapter {

    private final QrCodeScannedEventHandler qrCodeScannedEventHandler;

    @Override
    protected void configure(WxMpMessageRouter router) {
        // @formatter:off
        router
            .rule()
                .msgType(WxConsts.XML_MSG_EVENT)
                .event(WxConsts.EVT_SCAN).event(WxConsts.EVT_SUBSCRIBE)
                .handler(qrCodeScannedEventHandler)
            .end();
        // @formatter:on
    }
}
```