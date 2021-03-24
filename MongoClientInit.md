## Config
<code>spring.data.mongodb.uri[custom_name]=mongodb://127.0.0.1:17017/db_name?maxPoolSize=150&minPoolSize=30</code>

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

