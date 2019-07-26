
在Spring环境中使用时，norm框架的核心类是`norm.support.spring.NormScannerConfigurer`，配置后将支持Dao的自动扫描：

例子：
```xml
    <bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">
        <property name="driverClassName" value="${jdbc.driverClass}"></property>
        <property name="url" value="${jdbc.jdbcUrl}"></property>
        <property name="username" value="${jdbc.user}"></property>
        <property name="password" value="${jdbc.password}"></property>
    </bean>

    <bean id="norm" class="norm.Norm">
        <property name="dataSource" ref="dataSource"/>
        <property name="showSql" value="true"/>
    </bean>

    <bean class="norm.support.spring.NormScannerConfigurer">
        <property name="basePackage" value="norm.test.dao"></property>
        <property name="normBeanName" value="norm"></property>
    </bean>
```

这样，norm.test.dao包下的所有CrudDao接口，都会被自动注册为Norm实现类。
`basePackage`属性是要扫描的包，**支持（\**）通配符，支持逗号分隔**。
`normBeanName`属性，是上面norm bean的id。
