# 隔离机制-Bulkhead
{docsify-updated}

## 介绍
**Bulkhead（舱壁隔离）是一种服务隔离和故障隔离机制，核心目的是：防止一个依赖服务的故障或性能下降，导致整个应用的资源被耗尽，最终引发级联故障。**

它的名字来源于船舶的舱壁设计。船舶会将船体划分成多个独立舱室：一个舱室进水，不会导致整个船沉没；其他舱室仍然可以正常工作。微服务中的 Bulkhead 也是同样的思想：

**将线程、连接、并发请求等资源分隔开，让某个依赖的异常不会影响其他业务。**

### 为什么需要 Bulkhead？
假设 Spring Boot 服务 A 需要调用三个下游服务：
- B：用户信息服务
- C：交易服务
- D：短信服务

假设 A 使用一个共享线程池处理所有 HTTP 请求，线程池最大线程数为 200。

正常情况下：

| 下游服务 | 平均响应时间 | 请求量 |
|---|---:|---:|
| B 用户服务 | 50ms | 500 QPS |
| C 交易服务 | 100ms | 300 QPS |
| D 短信服务 | 100ms | 100 QPS |

但 D 短信服务突然出现故障，请求发出后一直没有响应，调用耗时从 100ms 增加到 30s，A 中调用 D 的线程就会一直阻塞。

### 没有 Bulkhead 会发生什么？
假设 D 的请求量是 100 QPS，每个请求需要等待 30 秒。根据 Little's Law：

\[
L=\lambda W
\]

其中：

- \(L\)：系统中正在处理的请求数量
- \(\lambda\)：请求到达速率
- \(W\)：请求平均耗时

那么：

\[
L=100\times30=3000
\]

理论上需要 3000 个并发执行位置才能持续处理这些请求，但 A 只有 200 个线程。

结果：

1. 调用 D 的请求占用大量线程。
2. A 的线程池逐渐耗尽。
3. 调用 B、C 的请求也无法获得线程。
4. B、C 明明正常，却无法正常响应。
5. A 整体服务不可用。

这就是典型的**故障扩散和级联故障**。

> 3000 是稳态并发需求的理论值；实际线程占用和请求排队取决于线程池、队列和限流配置。

### Bulkhead 如何解决问题？
核心思想：**不要让所有下游服务共享同一份有限资源。**

可以给每个下游服务分配独立的线程池或并发许可：

| 下游服务 | 独立线程池 | 最大并发 |
|---|---|---:|
| B 用户服务 | pool-user | 80 |
| C 交易服务 | pool-trade | 80 |
| D 短信服务 | pool-sms | 20 |

如果 D 出现故障：

- pool-sms 的 20 个线程全部被占用。
- 后续 D 的调用被拒绝或快速失败。
- pool-user 仍然可以正常处理 B 的请求。
- pool-trade 仍然可以正常处理 C 的请求。

这样，D 的故障不会直接耗尽 B、C 的处理资源。

**故障隔离：D 可以故障，但 A 不至于因为 D 的故障而整体瘫痪。**


```
public Result createOrder() {
    saveOrder();
    SmsResult smsResult = smsClient.sendSms();
    return Result.success(smsResult);
}
```

Tomcat 线程 T1: 执行 `createOrder()` ，保存订单
短信隔离线程池线程 S1: 执行 `sendSms()` 发送短信
Tomcat 线程 T1： 拿到 SmsResult，继续执行并返回 HTTP 响应

线程切换不等于异步返回。实际执行大概如下：
```
ThreadPoolBulkhead bulkhead =
        ThreadPoolBulkhead.of("smsService", config);

CompletableFuture<SmsResult> future =
        bulkhead.executeSupplier(
                () -> smsClient.sendSms()
        ).toCompletableFuture();

SmsResult result = future.get();
```


虽然 Tomcat 线程仍然会等待，但隔离仍然有意义：
|资源	|没有Bulkhead|	使用 Bulkhead|
|短信调用线程	|共享业务线程池	|独立短信线程池|
|短信最大并发	|可能占满整个业务线程池	|限制为 20|
|短信故障影响	|可能耗尽业务线程	|限制短信任务并发|
|Tomcat 线程占用|	会被阻塞	|同样可能被阻塞|
|短信调用拒绝	|不一定有独立限制	|超限可快速拒绝|

因此，**Bulkhead 的作用是隔离下游调用资源，而不是自动释放上游等待线程。**

## R4j 的实现
Resilience4j提供了两种隔离的实现方式，可以限制并发执行的数量。
- `SemaphoreBulkhead`使用了信号量
- `FixedThreadPoolBulkhead`使用了有界队列和固定大小线程池

`SemaphoreBulkhead`可以在各种线程和I/O模型上正常工作。与Hystrix不同，它不提供基于shadow的thread选项。由客户端来确保正确的线程池大小与隔离配置一致。

## 创建BulkheadRegistry

就像CircuitBreaker模块，这个模块提供了一个内存中的`BulkheadRegistry`，和一个`ThreadPoolBulkheadRegistry`，你可以使用它们管理（创建和检索）隔离实例。

```java
BulkheadRegistry bulkheadRegistry = BulkheadRegistry.ofDefaults();

ThreadPoolBulkheadRegistry threadPoolBulkheadRegistry = 
  ThreadPoolBulkheadRegistry.ofDefaults();
```

## 创建和配置BulkHead

你可以提供一个自定义的全局BulkheadConfig，你可以使用BulkheadConfig建造者模式来创建自定义的全局BulkheadConfig，可以使用builder来配置下面的属性。

| 配置属性           | 默认值 | 描述                                                         |
| ------------------ | ------ | ------------------------------------------------------------ |
| maxConcurrentCalls | 25     | 隔离允许线程并发执行的最大数量                               |
| maxWaitDuration    | 0      | 当达到并发调用数量时，新的线程执行时将被阻塞，这个属性表示最长的等待时间。 |

```java
//为Bulkhead创建自定义的配置
BulkheadConfig config = BulkheadConfig.custom()
    .maxConcurrentCalls(150)
    .maxWaitDuration(Duration.ofMillis(500))
    .build();

// 使用自定义全局配置创建BulkheadRegistry
BulkheadRegistry registry = BulkheadRegistry.of(config);

// 使用默认的配置从registry中创建Bulkhead
Bulkhead bulkheadWithDefaultConfig = registry.bulkhead("name1");

// 使用自定义的配置从regidtry中创建bulkhead
Bulkhead bulkheadWithCustomConfig = registry.bulkhead("name2", custom);
```



## 创建和执行函数式接口

正如你所猜的一样，和断路器相似，Bulkhead可以作为装饰器为函数式接口进行装饰。你可以使用bulkhead装饰任意的`Callable`, `Supplier`, `Runnable`, `Consumer`, `CheckedRunnable`, `CheckedSupplier`, `CheckedConsumer` 或 `CompletionStage`。

```java
Bulkhead bulkhead = Bulkhead.of("name", config);

// 使用bulkhead装饰函数
CheckedFunction0<String> decoratedSupplier = Bulkhead
  .decorateCheckedSupplier(bulkhead, () -> "This can be any method which returns: 'Hello");

// 使用map链接其他的函数
Try<String> result = Try.of(decoratedSupplier)
  .map(value -> value + " world'");

// 如果所有的函数执行成功将返回Success<String>函子
assertThat(result.isSuccess()).isTrue();
assertThat(result.get()).isEqualTo("This can be any method which returns: 'Hello world'");
assertThat(bulkhead.getMetrics().getAvailableConcurrentCalls()).isEqualTo(1);
```

```java
ThreadPoolBulkheadConfig config = ThreadPoolBulkheadConfig.custom()
    .maxThreadPoolSize(10)
    .coreThreadPoolSize(2)
    .queueCapacity(20)
    .build();

ThreadPoolBulkhead bulkhead = ThreadPoolBulkhead.of("name", config);

CompletionStage<String> supplier = ThreadPoolBulkhead
    .executeSupplier(bulkhead, backendService::doSomething);
```



## 处理RegistryEvent事件

您可以在BulkheadRegistry上注册事件使用者，并在创建、替换或删除隔板时执行操作。

```java
BulkheadRegistry registry = BulkheadRegistry.ofDefaults();
registry.getEventPublisher()
  .onEntryAdded(entryAddedEvent -> {
    Bulkhead addedBulkhead = entryAddedEvent.getAddedEntry();
    LOG.info("Bulkhead {} added", addedBulkhead.getName());
  })
  .onEntryRemoved(entryRemovedEvent -> {
    Bulkhead removedBulkhead = entryRemovedEvent.getRemovedEntry();
    LOG.info("Bulkhead {} removed", removedBulkhead.getName());
  });
```

##  处理BulkheadEvents事件

```java
BulkheadRegistry registry = BulkheadRegistry.ofDefaults();
registry.getEventPublisher()
  .onEntryAdded(entryAddedEvent -> {
    Bulkhead addedBulkhead = entryAddedEvent.getAddedEntry();
    LOG.info("Bulkhead {} added", addedBulkhead.getName());
  })
  .onEntryRemoved(entryRemovedEvent -> {
    Bulkhead removedBulkhead = entryRemovedEvent.getRemovedEntry();
    LOG.info("Bulkhead {} removed", removedBulkhead.getName());
  });
```

## 处理BulkheadEvent事件

隔离发出隔离事件流。发出的事件有两种类型：允许执行、拒绝执行和完成执行。如果要使用这些事件，则必须注册事件使用者。

```java
bulkhead.getEventPublisher()
    .onCallPermitted(event -> logger.info(...))
    .onCallRejected(event -> logger.info(...))
    .onCallFinished(event -> logger.info(...));
```
