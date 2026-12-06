# Apache Seata (incubating): Simple Extensible Autonomous Transaction Architecture
{docsify-updated}

> https://seata.apache.org/zh-cn/docs/user/quickstart


```
create databse seata;
source /Users/demo/Workspace/incubator-seata-samples/at-sample/springboot-seata/src/main/resources/all.sql

docker run -d --name seata -p 8091:8091 -p 7091:7091 apache/seata-server:2.3.0
```

Seata 能够回滚数据库操作，但它不能自动回滚你的 Java 业务代码，更不能自动撤销已经发生的外部副作用。**Seata AT 只管理纳入其事务机制的数据库资源。** 
它并不会记录：
- 你发送了什么短信。
- 你调用了什么第三方 API。
- 你修改了什么 Redis 数据。
- 你执行了什么 Java 方法。

数据库事务回滚，不等于整个业务世界回滚。