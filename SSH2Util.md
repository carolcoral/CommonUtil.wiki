### SSH2Util
#### Simply use
```java
public static void main(String[] args) {
    ConnectEntity connectEntity = new ConnectEntity();
    connectEntity.setHostname("193.0.0.10");
    connectEntity.setUsername("username");
    connectEntity.setPassword("password");
    Connection connection = login(connectEntity);
    String cmd = "cd /usr && ls";
    String execute = execute(connection, cmd);
    System.out.println(execute);
}
```