如果使用oracle，必须设置，否则在插入空值时会报错， `java.sql.SQLException: 无效的列类型: 1111`

 **这点我们默认设置的就是Types.OTHER，目的就是与mybatis保持一致** 

```java
norm.setJdbcNullType(Types.NULL);
```