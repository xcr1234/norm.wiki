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

不要在`application.properties`中配置Mybatis，要手动配置

完整例子:[springboot-norm-mybatis](https://github.com/xcr1234/springboot-norm/tree/mybatis)

```java
@Configuration
public class DataSourceConfiguration {
    @Bean(name = "sqlSessionFactory")
    public SqlSessionFactoryBean sqlSessionFactoryBean(DataSource dataSource){
        SqlSessionFactoryBean sqlSessionFactoryBean = new SqlSessionFactoryBean();
        sqlSessionFactoryBean.setDataSource(dataSource);
        return sqlSessionFactoryBean;
    }
    
    
    @Bean
    public MyMapperScannerConfigurer mapperScannerConfigurer(){
        MyMapperScannerConfigurer configurer = new MyMapperScannerConfigurer();
        configurer.setSqlSessionFactoryBeanName("sqlSessionFactory");
        configurer.setBasePackage("com.example.dao");
        configurer.setNormBeanName("norm");
        return configurer;
    }
}
```