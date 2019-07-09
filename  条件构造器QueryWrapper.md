QueryWrapper用于生成 sql 的 where 条件, entity 属性也用于生成 sql 的 where 条件，用于支持比较复杂的查询

用法
```java
QueryWrapper wrapper = new QueryWrapper();
wrapper.where(...);
wrapper.like(...);
```

支持的有：
* where
    * 自定义where语句，例如 `where("a=1")`
    * 支持?传参，例如 `where("a=?",1)`
* addEntity
    * 设置查询的entity，相当于findOne(entity)和findAll(entity)，entity的所有非null属性会作为where条件
* allEq
    * Map中所有的值作为where等于的条件
    * 默认map中value为null值会被忽略，如果不想忽略请使用 `allEq(map,true)`
* eq
    * where等于的条件，例如eq("a",1)
    * value为null值会被忽略，如果不想忽略请使用 `Eq(value,true)`
* condition
    * 自定义逻辑谓词，例如condition("a",">",1);
* between、notBetween
* like
* isNull、isNotNull
* in、notIn
* orderBy
*
* and、or：更改当前where语句的逻辑是and还是or，对所有谓词都生效