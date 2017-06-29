The starter will provide a `WxMpService` instance by default. You can provide a `WxMpService` instance instead:

```java
    @Configuration
    public class YourWeChatMpConfiguration { 
        @Bean
        protected WxMpService wxMpService(WxMpConfigStorage wxMpConfigStorage) {
            WxMpService wxMpService = new WxMpServiceImpl();
            wxMpService.setWxMpConfigStorage(wxMpConfigStorage);
            // omitted setters
            return wxMpService;
        }
    }
``` 