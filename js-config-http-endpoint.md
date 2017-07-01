The starter provides a built-in HTTP endpoint to fetch config for JS SDK. See [Inject Correct Authentication Configuration via the config API](http://admin.wechat.com/wiki/index.php?title=JS_SDK_DOCUMENT#Step_3:_Inject_Correct_Authentication_Configuration_via_the_config_API).

```javascript
fetch('/wechat/mp/js/config', {
    method: 'get'
}).then((response) => {
    return response.json()
}).then((config)=> {
    wx.config({
        appId: config.appId,
        timestamp: config.timestamp, 
        nonceStr: config.nonceStr, 
        signature: config.signature, 
        jsApiList: [] // Required, list of JS APIs to be used. See Appendix 2 for the list of all JS APIs
    }); 
});
```