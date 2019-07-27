spring boot正在编写norm-starter，自动配置 以后就不用下面这些了。。

完整例子:[springboot-norm](https://github.com/xcr1234/springboot-norm)

```java
@Configuration
public class DataSourceConfiguration {
    @Bean
    public Norm norm(DataSource dataSource){
        Norm norm = new Norm();
        norm.setShowSql(true);
        norm.setDataSource(dataSource);
        return norm;
    }

    @Bean
    public NormScannerConfigurer scannerConfigurer(){
        NormScannerConfigurer configurer = new NormScannerConfigurer();
        configurer.setNormBeanName("norm");
        configurer.setBasePackage("com.example.dao");
        return configurer;
    }
}
```

## Spring Boot + Mybatis



完整例子:[springboot-norm-mybatis](https://github.com/xcr1234/springboot-norm/tree/mybatis)
目前暂不支持自动配置，也就是不能用`mybatis-spring-boot-starter`，手动配置方法如下：

maven引入：

```xml
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-jdbc</artifactId>
        </dependency>
        <dependency>
            <groupId>org.mybatis</groupId>
            <artifactId>mybatis</artifactId>
            <version>3.4.6</version>
        </dependency>
        <dependency>
            <groupId>org.mybatis</groupId>
            <artifactId>mybatis-spring</artifactId>
            <version>1.3.2</version>
        </dependency>
        <dependency>
            <groupId>com.zaxxer</groupId>
            <artifactId>HikariCP</artifactId>
            <version>3.2.0</version>
        </dependency>
        <dependency>
            <groupId>io.github.xcr1234</groupId>
            <artifactId>norm</artifactId>
            <version>2.1</version>
        </dependency>
```

`application.properties`内容参考如下

```properties

spring.datasource.type=com.zaxxer.hikari.HikariDataSource
spring.datasource.driver-class-name=com.mysql.jdbc.Driver
spring.datasource.url=jdbc:mysql://127.0.0.1:3306/test?useUnicode=true&characterEncoding=utf8
spring.datasource.username=root
spring.datasource.password=root
spring.datasource.hikari.maximumPoolSize=30
spring.datasource.hikari.connectionTimeout=30000
spring.datasource.hikari.idleTimeout=300000 
spring.datasource.hikari.minimumIdle=10
spring.datasource.hikari.leakDetectionThreshold=10000
spring.datasource.hikari.maxLifetime=1800000
```

然后Java代码中配置如下：

```java
@Configuration
public class MybatisConfig {

    @Autowired
    private DataSource dataSource;

    private static final String SQL_SESSION_BEAN = "sqlSessionFactory";
    private static final String NORM_BEAN = "norm";

    @Bean(name = SQL_SESSION_BEAN)
    public SqlSessionFactoryBean sqlSessionFactory(ApplicationContext context) throws IOException {
        SqlSessionFactoryBean sqlSessionFactoryBean = new SqlSessionFactoryBean();
        sqlSessionFactoryBean.setDataSource(dataSource);
        sqlSessionFactoryBean.setMapperLocations(context.getResources("classpath:mapper/*.xml"));
        return sqlSessionFactoryBean;
    }


    @Bean(name = NORM_BEAN)
    public Norm norm(){
        Norm norm = new Norm();
        norm.setDataSource(dataSource);
        norm.setJdbcNullType(Types.NULL);
        norm.setShowSql(false);
        norm.setColumnNameStrategy(new UnderLineTableNameStrategy());
        norm.setPageSql(new MySQLPage());
        return norm;
    }

    @Bean
    public static MyMapperScannerConfigurer myMapperScannerConfigurer(){
        MyMapperScannerConfigurer scannerConfigurer = new MyMapperScannerConfigurer();
        scannerConfigurer.setSqlSessionFactoryBeanName(SQL_SESSION_BEAN);
        scannerConfigurer.setNormBeanName(NORM_BEAN);
        scannerConfigurer.setBasePackage(Application.class.getPackage().getName());
        return scannerConfigurer;
    }


}

```