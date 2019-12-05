### Redis
#### 1.First import it in your application.
```java
@SpringBootApplication
@ComponentScan(basePackages = "site.cnkj.*",
        basePackageClasses = {
                RedisConfig.class
        })
public class Application {
    
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
    
    @Resource(name = "redisUtil")
    public RedisUtil redisUtil;
}
```

#### 2.Then autowired in your class, for example to use like this.
```java
@Component
public class TestClass {
    @Autowired
    RedisUtil redisUtil;
    
    public void test(){
        redisUtils.scanAll();
    }
}
```

#### Redis single
> Add these config info in your application.properties
```yaml
//set prefix name for all key
spring.redis.name=
//set database which you want to use
spring.redis.database=0
//set redis connection host
spring.redis.host=127.0.0.1
//set redis connection port
spring.redis.port=6379
//set redis connection failed callback time
spring.redis.timeout=10s
//set redis subdescripton channel when you wanto to use it
spring.redis.subDescription.channel= ${spring.application.name}:flush
```

#### Redis sentinel
> Add these config info in your application.properties
```yaml
//set prefix name for all key
spring.redis.prefixName=
//set database which you want to use
spring.redis.database=0
//set redis connection failed callback time
spring.redis.timeout=10s
spring.redis.sentinel.nodes = 127.0.0.1:6381,127.0.0.1:6382,127.0.0.1:6383
spring.redis.sentinel.master = sentinel-127.0.0.1-6379
```

#### Redis cluster
> Add these config info in your application.properties
```yaml
//set prefix name for all key
spring.redis.prefixName=
//set database which you want to use
spring.redis.database=0
//set redis connection failed callback time
spring.redis.timeout=10s
spring.redis.cluster.nodes = 127.0.0.1:6379,127.0.0.1:6380,127.0.0.1:6381,127.0.0.1:6382,127.0.0.1:6383
```

#### Redis SubDescription/Publish(订阅/发布)
1.Implements Receiver
```java
@Component
@Slf4j
public class SubDescription implements Receiver {
    /**
     * @param message redis published message
     * @return
     */
    @Override
    public Object receiver(String message) {
        //TODO what you want to do by use received message
        return true;
    }
}

```

2.Add this configuration in your application.properties after redis config
```yaml
spring.redis.subDescription.channel= //SubDescription or Publish of name
```