当配置了Mybatis时，可用Norm增强Mybatis。基本的增删改查，由Norm框架执行；复杂的查询，由Mybatis框架执行。
在dao类上，可增加自定义方法，由Mybatis去实现。

用`norm.support.mybatis.MyMapperScannerConfigurer`去替换Mybatis默认的`MapperScannerConfigurer`，配置与Mybatis默认的`MapperScannerConfigurer`一样，只是多一个normBeanName属性，例如：

```xml

    <bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">
        <property name="driverClassName" value="${jdbc.driverClass}"></property>
        <property name="url" value="${jdbc.jdbcUrl}"></property>
        <property name="username" value="${jdbc.user}"></property>
        <property name="password" value="${jdbc.password}"></property>
    </bean>

    <bean id="norm" class="norm.Norm">
        <property name="showSql" value="true"/>
        <property name="dataSource" ref="dataSource"/>
        <property name="formatSql" value="true"/>
    </bean>

    <bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
        <property name="dataSource" ref="dataSource" />
    </bean>

    <bean class="norm.support.mybatis.MyMapperScannerConfigurer">
        <property name="sqlSessionFactoryBeanName" value="sqlSessionFactory"/>
        <property name="basePackage" value="norm.test"/>
        <property name="normBeanName" value="norm"/>
    </bean>
```

同时norm提供了一个mybatis分页插件，与norm分页策略一致

`norm.support.mybatis.page`

用法是

```xml
  <plugins>
    <plugin interceptor="norm.support.mybatis.page">
      <property name="database" value="mysql" /> <!--配置数据库类型-->
    </plugin>
  </plugins>
```
