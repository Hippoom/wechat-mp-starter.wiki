The starter provides a built-in HTTP endpoint to handle inbound message. The endpoint handles [authentication](http://admin.wechat.com/wiki/index.php?title=Message_Authentication) and asks [WxMpMessageRouter](https://github.com/Hippoom/wechat-mp-starter/wiki/Customizing-WxMpMessageRouter) to dispatch [common messages](http://admin.wechat.com/wiki/index.php?title=Common_Messages) and [event based messages](http://admin.wechat.com/wiki/index.php?title=Event-based_Messages).

You need to provide `token` in the `application{-profile}.properties` or `application{-profile}.yml`
```yaml
    wechat:
      mp:
        appId: your-app-id
        appSecret: your-app-secret
        token: your-token

```

You can put this `http(s)://{your-host}:{your-port}//wechat/mp/webhooks/messaging` URI on your WeChat MP admin console. 