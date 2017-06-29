Firstly, please make sure the starter is on the classpath, you can get it from [Maven Central Repository](http://mvnrepository.com/artifact/com.github.hippoom/wechat-mp-starter):

- Gradle
```groovy
   compile 'com.github.hippoom:wechat-mp-starter:${version}'
```
- Maven
```xml
   <dependency>
      <groupId>com.github.hippoom</groupId>
      <artifactId>wechat-mp-starter</artifactId>
      <version>0.1.0</version>
   </dependency>
```

Now you can annotate your `@SpringBootApplication` with `@EnableWeChatMpApplication`. The starter will handle the rest for you. Now you can autowire a pre-configured `WxMpService` in your components: 
```java
    import com.github.hippoom.wechat.mp.autoconfigure.annotation.EnableWeChatMpApplication;
    import me.chanjar.weixin.mp.api.WxMpUserService;
    import org.springframework.boot.SpringApplication;
    import org.springframework.boot.autoconfigure.SpringBootApplication;
    
    @EnableWeChatMpApplication
    @SpringBootApplication
    public class Application {
      
        @Autowired
        private WxMpService wxMpService
    
        public static void main(String[] args) {
            SpringApplication.run(Application.class, args);
        }
    }
```
You can setup your WeChat MP appId and secret in the `application{-profile}.properties` or `application{-profile}.yaml`
```yaml
    wechat:
      mp:
        appId: your-app-id
        appSecret: your-app-secret
```

