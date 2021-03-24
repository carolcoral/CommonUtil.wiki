## Config
```java
# Required parameter
spring.data.mongodb.uri[custom_name]=mongodb://127.0.0.1:17017/db_name?maxPoolSize=150&minPoolSize=30
# Not required
spring.data.mongodb.applicationName = "";
spring.data.mongodb.retryWrites = true;
spring.data.mongodb.retryReads = true;
spring.data.mongodb.minConnectionsPerHost = 10;
spring.data.mongodb.maxConnectionsPerHost = 100;
spring.data.mongodb.serverSelectionTimeout = 1000 * 30;
spring.data.mongodb.maxWaitTime = 1000 * 60 * 2;
spring.data.mongodb.maxConnectionIdleTime = 6000;
spring.data.mongodb.maxConnectionLifeTime = 6000;
spring.data.mongodb.connectTimeout = 1000 * 10;
spring.data.mongodb.socketTimeout = 0;
spring.data.mongodb.sslEnabled = false;
spring.data.mongodb.sslInvalidHostNameAllowed = false;

spring.data.mongodb.heartbeatFrequency = 10000;
spring.data.mongodb.minHeartbeatFrequency = 500;
spring.data.mongodb.heartbeatConnectTimeout = 20000;
spring.data.mongodb.heartbeatSocketTimeout = 20000;
spring.data.mongodb.localThreshold = 15;
```

## Use
1. Include it in your program and Resource it.
```java
@ComponentScan(basePackages = "site.cnkj.*",
        basePackageClasses = {
                MongoClientConfig.class

})
@EnableAutoConfiguration(exclude = {MongoAutoConfiguration.class})
@SpringBootApplication
public class TestCommonApplication {

    public static void main(String[] args) {
        try {
            SpringApplication.run(TestCommonApplication.class, args);
        }catch (Exception e){
            e.printStackTrace();
        }
    }

    @Resource(name = "mongoClientsInit")
    private MongoClientsInit mongoClientsInit;

}
```

2. Autowired it and get yourself db object to operating.
```java
@Autowired
private MongoClientsInit mongoClientsInit;

public void test() throws Exception {
    for (Document document : mongoClientsInit.getMongoClientDatabases().get("custom_name").getCollection("collection_name").find().limit(1)) {
        System.out.println(document.toJson());
    }
}
```

