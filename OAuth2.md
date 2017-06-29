The starter provides a built-in HTTP endpoint which redirects the user agent to finish [WeChat OAuth2 protocol](http://admin.wechat.com/wiki/index.php?title=User_Profile_via_Web). 

The URI is `/wechat/oauth/authorize`. The user agent is allowed to specify the URI to redirect to once the OAuth2 protocol succeeds, this can be done by using the query parameter named `origin`, the redirect URI should be URL encoded:

```javascript
   window.location.href = "/wechat/oauth/authorize?origin=" + encodeURIComponent(window.location.href);
```

Currently, you need to provide the base URI of your MP application in the `application{-profile}.properties` or `application{-profile}.yml`, the URI should be registered in your MP admin console(see [Web-based Authorization Callback Domain Name](http://admin.wechat.com/wiki/index.php?title=User_Profile_via_Web) section for detail)

```yaml
wechat:
  mp:
    appBaseUri: https://98867544.ap.ngrok.io
```