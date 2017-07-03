A fixture with builder pattern to populate `me.chanjar.weixin.mp.bean.result.WxMpUser`

```java
import me.chanjar.weixin.mp.bean.result.WxMpUser;
import static com.github.hippoom.wechat.mp.test.fixture.WxMpUserFixture.aWxMpUser;

//Declare OpenId openId = ...

WxMpUser wxMpUser = aWxMpUser().with(openId).build();
```

