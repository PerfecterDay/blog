# Spring Boot 项目集成线程池最佳实践

> **适用范围**：Spring Boot / Spring Cloud 微服务，Java 21。
>
> **核心建议**：
>
> - Spring 应用优先使用 `ThreadPoolTaskExecutor` 管理平台线程池。
> - 业务代码依赖 `TaskExecutor` / `Executor` 接口。
> - 需要特殊底层控制时再使用 JDK `ThreadPoolExecutor`。
> - Java 21 虚拟线程优先使用 JDK `ExecutorService`，并单独做好并发限流。

---

## 1. 设计目标与基本原则

线程池不是简单地设置几个线程数参数。生产环境需要同时考虑：

1. **隔离**：不同资源类型、不同故障域的任务不要互相拖垮。
2. **容量**：线程数和队列都要有边界，防止任务无限堆积。
3. **背压**：资源耗尽时明确拒绝或限制提交，不能静默丢任务。
4. **上下文**：正确传递 TraceId、MDC 等必要上下文，并在任务结束后清理。
5. **异常**：异步任务失败必须可观测、可处理。
6. **生命周期**：应用关闭时停止接收新任务，并在限定时间内等待任务完成。
7. **监控**：观察活跃线程、队列、完成数、拒绝数和任务耗时。
8. **下游保护**：线程数不能脱离数据库连接池、HTTP 连接池和下游服务容量单独决定。

> 不要为了"异步"而给每个方法创建一个线程池。应按资源隔离边界划分线程池。

## 2. 推荐的线程池划分

一个普通微服务可以从以下几类执行器开始：

| 执行器 | 典型任务 | 说明 |
| --- | --- | --- |
| `ioExecutor` | 阻塞式 HTTP 调用、外部服务访问、异步通知 | 受 HTTP 连接池和下游并发能力约束 |
| `cpuExecutor` | 加密、复杂计算、数据转换 | 线程数通常接近 CPU 核数 |
| `scheduler` | 定时任务 | 与普通业务任务隔离 |
| Kafka Listener Container | Kafka 消息消费 | 使用容器自身的并发和消费控制，不要随意把消息转交线程池后立即提交 Offset |

线程池划分应遵循 **"资源类型 + 故障隔离"** 原则，而不是机械地每个业务方法一个池。

### 2.1 为什么不建议所有任务共用一个池？

例如，第三方 HTTP 服务响应变慢，可能导致大量调用任务占满线程。如果短信通知、普通异步业务也共用该池，它们会一起受影响。独立线程池可以缩小故障影响范围。

但线程池也不是越多越好。每个线程池都有线程、队列和监控开销，应避免过度拆分。

## 3. 理解 ThreadPoolExecutor 的执行顺序

JDK `ThreadPoolExecutor` 的任务处理顺序是：

1. 当前线程数小于 `corePoolSize`：创建核心线程执行任务。
2. 否则，尝试将任务放入工作队列。
3. 队列已满时，若线程数小于 `maximumPoolSize`：创建非核心线程执行任务。
4. 线程数已达到最大值且队列已满：执行拒绝策略。

例如：

```java
corePoolSize = 8;
maximumPoolSize = 20;
queueCapacity = 100;
```

这意味着线程池通常先使用 8 个核心线程；当核心线程忙碌后，任务先进入队列；队列满了才继续扩容到最多 20 个线程。

### 3.1 使用有界队列

✅ 推荐：

```java
new ArrayBlockingQueue<>(200);
```

或通过 `ThreadPoolTaskExecutor#setQueueCapacity(200)` 设置有界队列。

❌ 避免无界队列：

```java
new LinkedBlockingQueue<>();
```

无界队列可能不断积压任务，使线程池长期无法扩容，最终造成内存压力甚至 OOM。

队列容量不是越大越好。队列越大，任务等待时间可能越长。应结合可接受的排队延迟和任务到达速率压测确定。

## 4. 线程数如何估算

线程数需要根据任务类型、CPU 核数、阻塞比例和下游容量压测确定。

### 4.1 CPU 密集型

例如加密、压缩、复杂计算和大量数据转换。可从以下经验值开始测试：

```text
线程数 ≈ CPU 核数 或 CPU 核数 + 1
```

线程过多会增加上下文切换，通常不会提升 CPU 密集型任务吞吐量。

### 4.2 IO 密集型

例如阻塞式 HTTP 调用、数据库访问、文件 IO。常见估算公式：

```text
线程数 ≈ CPU 核数 × (1 + 等待时间 / 计算时间)
```

例如 CPU 为 8 核，平均等待时间 90ms，计算时间 10ms：

```text
8 × (1 + 90 / 10) = 80
```

> 80 只是压测起点，不是可直接照搬的生产值。

还必须考虑：

- HTTP 客户端连接池大小。
- 数据库连接池最大连接数。
- Redis 连接池容量。
- 下游服务的并发承载能力。
- 请求超时和重试策略。
- 容器 CPU、内存限制及实际 CPU 配额。

例如数据库连接池只有 30 个连接，增加到 200 个工作线程并不会让数据库同时处理 200 个请求，反而可能增加等待和超时。

## 5. ThreadPoolExecutor 还是 Spring TaskExecutor？

### 5.1 三个类型的区别

| 类型 | 所属 | 定位 |
| --- | --- | --- |
| `ThreadPoolExecutor` | JDK | 线程池底层实现 |
| `TaskExecutor` | Spring | Spring 的任务执行器接口 |
| `ThreadPoolTaskExecutor` | Spring | 对 JDK 线程池的 Spring 封装 |

`ThreadPoolTaskExecutor` 底层使用 JDK `ThreadPoolExecutor`，并提供 Spring Bean 生命周期、`TaskDecorator`、Spring 异步机制等集成能力。

### 5.2 推荐选择

| 使用场景 | 推荐 |
| --- | --- |
| Spring Boot 普通业务异步任务 | `ThreadPoolTaskExecutor` |
| 配合 `@Async` | `ThreadPoolTaskExecutor` |
| `CompletableFuture` | `Executor` / `TaskExecutor`，显式传入 |
| CPU 密集型平台线程池 | 有界 `ThreadPoolTaskExecutor` |
| 独立 Java SDK，不依赖 Spring | JDK `ThreadPoolExecutor` |
| 需要特殊底层线程池控制 | JDK `ThreadPoolExecutor` |
| Java 21 虚拟线程 | JDK `ExecutorService`，并做好并发限制 |

推荐分层：

- **配置层**：创建并配置 `ThreadPoolTaskExecutor`。
- **业务层**：依赖 `TaskExecutor` 或 `Executor`，避免耦合具体实现。
- **特殊基础设施代码**：确实需要时，通过 `getThreadPoolExecutor()` 访问底层实现。

> 不要为了统一形式而强行把所有 `ExecutorService`（例如虚拟线程执行器）包装成 `ThreadPoolTaskExecutor`。

## 6. Spring Boot 配置示例

以下参数仅作示例，应根据实际机器、业务和下游容量调整。

### 6.1 application.yml

```yaml
app:
  executor:
    io:
      core-size: 8
      max-size: 32
      queue-capacity: 200
      keep-alive-seconds: 60
    cpu:
      core-size: 8
      max-size: 10
      queue-capacity: 100
      keep-alive-seconds: 60
```

### 6.2 配置属性类

```java
@ConfigurationProperties(prefix = "app.executor")
public class ExecutorProperties {

    private Pool io = new Pool();
    private Pool cpu = new Pool();

    public Pool getIo() {
        return io;
    }

    public void setIo(Pool io) {
        this.io = io;
    }

    public Pool getCpu() {
        return cpu;
    }

    public void setCpu(Pool cpu) {
        this.cpu = cpu;
    }

    public static class Pool {
        private int coreSize;
        private int maxSize;
        private int queueCapacity;
        private int keepAliveSeconds = 60;

        public int getCoreSize() { return coreSize; }
        public void setCoreSize(int value) { this.coreSize = value; }

        public int getMaxSize() { return maxSize; }
        public void setMaxSize(int value) { this.maxSize = value; }

        public int getQueueCapacity() { return queueCapacity; }
        public void setQueueCapacity(int value) { this.queueCapacity = value; }

        public int getKeepAliveSeconds() { return keepAliveSeconds; }
        public void setKeepAliveSeconds(int value) { this.keepAliveSeconds = value; }
    }
}
```

### 6.3 线程池 Bean

```java
@Configuration
@EnableAsync
@EnableConfigurationProperties(ExecutorProperties.class)
public class ExecutorConfig {

    @Bean("ioExecutor")
    public ThreadPoolTaskExecutor ioExecutor(
            ExecutorProperties properties,
            MdcTaskDecorator taskDecorator) {
        return buildExecutor(properties.getIo(), "io-", taskDecorator);
    }

    @Bean("cpuExecutor")
    public ThreadPoolTaskExecutor cpuExecutor(
            ExecutorProperties properties,
            MdcTaskDecorator taskDecorator) {
        return buildExecutor(properties.getCpu(), "cpu-", taskDecorator);
    }

    private ThreadPoolTaskExecutor buildExecutor(
            ExecutorProperties.Pool properties,
            String threadNamePrefix,
            TaskDecorator taskDecorator) {

        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(properties.getCoreSize());
        executor.setMaxPoolSize(properties.getMaxSize());
        executor.setQueueCapacity(properties.getQueueCapacity());
        executor.setKeepAliveSeconds(properties.getKeepAliveSeconds());

        executor.setThreadNamePrefix(threadNamePrefix);
        executor.setAllowCoreThreadTimeOut(false);
        executor.setTaskDecorator(taskDecorator);

        // 队列和线程均达到上限时明确拒绝，不静默丢弃
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.AbortPolicy());

        // 容器关闭时等待已提交任务，最长等待 30 秒
        executor.setWaitForTasksToCompleteOnShutdown(true);
        executor.setAwaitTerminationSeconds(30);

        return executor;
    }
}
```

`ThreadPoolTaskExecutor` 会在 Spring Bean 初始化和销毁阶段管理底层线程池。通常不需要手动调用 `initialize()` 或 `shutdown()`。

> [!NOTE]
> 如果项目中还使用 Spring MVC、WebFlux、框架内部异步执行等功能，不要随意将自定义业务线程池命名为 `applicationTaskExecutor` 或 `taskExecutor`。Spring Boot 和 Spring Framework 对默认执行器有约定，可能影响框架组件的执行器选择。
>
> 业务线程池使用明确的 Bean 名称，例如 `ioExecutor`、`cpuExecutor`，并通过 `@Qualifier` 显式注入。

## 7. MDC / TraceId 上下文传递

线程池线程会被复用，MDC 等 `ThreadLocal` 上下文不会自动从提交任务的线程传递到工作线程。可以使用 `TaskDecorator`：

```java
public class MdcTaskDecorator implements TaskDecorator {

    @Override
    public Runnable decorate(Runnable runnable) {
        Map<String, String> contextMap = MDC.getCopyOfContextMap();

        return () -> {
            Map<String, String> previous = MDC.getCopyOfContextMap();
            try {
                if (contextMap != null) {
                    MDC.setContextMap(contextMap);
                } else {
                    MDC.clear();
                }
                runnable.run();
            } finally {
                if (previous != null) {
                    MDC.setContextMap(previous);
                } else {
                    MDC.clear();
                }
            }
        };
    }
}
```

注册为 Bean：

```java
@Bean
public MdcTaskDecorator mdcTaskDecorator() {
    return new MdcTaskDecorator();
}
```

关键点：

1. 在提交任务时捕获 MDC。
2. 执行任务前设置上下文。
3. 执行结束后恢复工作线程原有上下文，防止线程复用导致 TraceId 串号。

> [!IMPORTANT]
> 该装饰器只处理 MDC，不会自动传播 Spring Security `SecurityContext`、Micrometer Observation 或所有其他 `ThreadLocal`。需要传播其他上下文时，应使用相应的 Delegating / Context Propagation 机制，并明确传播范围，避免不必要地传播安全上下文。

## 8. 如何使用线程池

### 8.1 通过 @Async

```java
@Service
public class NotificationService {

    @Async("ioExecutor")
    public CompletableFuture<Void> sendSms(String phone) {
        // 调用第三方短信接口
        return CompletableFuture.completedFuture(null);
    }
}
```

调用：

```java
notificationService.sendSms("13800000000");
```

注意：

- `@Async` 依赖 Spring 代理，默认代理模式下，同一个类内部通过 `this.method()` 调用异步方法不会经过代理。
- 异步方法应通过另一个 Spring Bean 调用，或使用显式 Executor。
- 对 `void` 异步方法，调用方无法直接取得任务异常，需要配置 `AsyncUncaughtExceptionHandler`。
- 重要任务不能只依赖内存线程池队列保证不丢失。

### 8.2 通过 CompletableFuture

```java
CompletableFuture<String> taskA =
        CompletableFuture.supplyAsync(() -> serviceA.query(), ioExecutor);

CompletableFuture<String> taskB =
        CompletableFuture.supplyAsync(() -> serviceB.query(), ioExecutor);

CompletableFuture<String> result =
        taskA.thenCombine(taskB, (a, b) -> a + b);
```

> [!WARNING]
> 务必显式指定 Executor。否则 `supplyAsync()` 默认使用 `ForkJoinPool.commonPool()`，可能造成业务任务与其他公共池任务竞争。

`thenApply`、`thenCombine` 等非 `Async` 后缀的后续阶段，可能由完成前一阶段的线程执行。若后续阶段也需要隔离执行，应使用带 `Async` 后缀且显式指定 Executor 的方法。

### 8.3 业务层依赖接口

```java
@Service
public class OrderService {

    private final TaskExecutor ioExecutor;

    public OrderService(@Qualifier("ioExecutor") TaskExecutor ioExecutor) {
        this.ioExecutor = ioExecutor;
    }

    public void processAsync() {
        ioExecutor.execute(() -> {
            // 异步业务逻辑
        });
    }
}
```

这样业务代码依赖 Spring 接口，而不是绑定到 `ThreadPoolTaskExecutor` 具体实现。

## 9. 拒绝策略与背压

线程数达到最大值且队列已满时，会触发拒绝策略。

| 策略 | 行为 | 使用建议 |
| --- | --- | --- |
| `AbortPolicy` | 抛出 `RejectedExecutionException` | 通常推荐，显式暴露过载 |
| `CallerRunsPolicy` | 由提交任务的线程执行 | 仅在调用线程允许被阻塞时使用 |
| `DiscardPolicy` | 静默丢弃新任务 | 通常不推荐 |
| `DiscardOldestPolicy` | 丢弃队列最旧任务 | 通常不推荐 |

推荐默认使用：

```java
new ThreadPoolExecutor.AbortPolicy()
```

在 Spring `@Async` 场景中，拒绝异常可能被 Spring 包装为 `TaskRejectedException`。

调用方应根据业务语义处理拒绝：

- **非关键、可重试任务**：记录失败并交由可靠重试机制处理。
- **重要业务任务**：不要只依赖内存队列；使用数据库任务表、消息队列或 Outbox 等持久化机制。
- **面向 HTTP 请求**：可以返回明确的过载响应，而不是无限等待。
- 不要捕获拒绝异常后只打日志，却让上游误以为任务已成功提交。

> [!CAUTION]
> `CallerRunsPolicy` 会让提交线程亲自执行任务。如果提交线程是 HTTP 请求线程，响应可能被阻塞；如果是 WebFlux EventLoop 或 Kafka 消费线程，可能影响事件处理和消费进度，因此必须谨慎。

## 10. 异常处理

### 10.1 @Async void 方法

```java
@Configuration
public class AsyncExceptionConfig implements AsyncConfigurer {

    @Override
    public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return (ex, method, params) ->
                log.error("Async method failed: {}", method.getName(), ex);
    }
}
```

该处理器主要针对返回 `void` 的异步方法。对于返回 `Future` / `CompletableFuture` 的任务，应通过 Future 的异常完成状态处理，例如 `exceptionally()`、`handle()` 或调用方的 `join()` / `get()`。

### 10.2 不要吞掉异常

```java
CompletableFuture<Void> future =
        CompletableFuture.runAsync(() -> doBusiness(), ioExecutor);

future.whenComplete((result, ex) -> {
    if (ex != null) {
        log.error("异步任务执行失败", ex);
    }
});
```

日志记录不等于业务恢复。需要重试、补偿或人工处理时，应设计明确的失败处理流程。

## 11. 优雅关闭

推荐配置：

```java
executor.setWaitForTasksToCompleteOnShutdown(true);
executor.setAwaitTerminationSeconds(30);
```

应用关闭时应：

1. 停止接收新任务。
2. 等待已提交任务完成。
3. 在限定时间内结束线程池。
4. 超时后按应用的关闭策略处理未完成任务。

注意：

- 等待时间不是任务一定成功的保证。
- 进程被强制终止、容器被强制杀死或机器故障时，内存中的任务仍可能丢失。
- 对不能丢失的任务，应采用持久化队列、消息队列或任务表。
- 任务本身应有合理的超时，避免关闭时无限等待。

## 12. 线程池监控

至少监控以下指标：

| 指标 | 含义 | 关注点 |
| --- | --- | --- |
| `poolSize` | 当前线程数 | 是否长期接近上限 |
| `activeCount` | 活跃线程数 | 是否持续接近最大线程数 |
| `queueSize` | 队列等待任务数 | 是否持续堆积 |
| `completedTaskCount` | 已完成任务数 | 吞吐量变化 |
| `taskCount` | 已提交任务总数 | 任务规模 |
| rejected count | 拒绝任务数 | 是否过载 |
| task duration | 任务执行耗时 | 是否出现慢任务 |

获取底层线程池状态：

```java
ThreadPoolExecutor executor = ioExecutor.getThreadPoolExecutor();

int poolSize = executor.getPoolSize();
int activeCount = executor.getActiveCount();
int queueSize = executor.getQueue().size();
long completedCount = executor.getCompletedTaskCount();
```

可以使用 Micrometer 对底层 Executor 绑定指标：

```java
@Bean
public MeterBinder ioExecutorMetrics(
        @Qualifier("ioExecutor") ThreadPoolTaskExecutor executor) {

    return registry -> ExecutorServiceMetrics.monitor(
            registry,
            executor.getThreadPoolExecutor(),
            "ioExecutor"
    );
}
```

确保引入对应的 Micrometer 依赖，并避免对同一个 Executor 重复注册指标。

生产环境建议结合 Prometheus / Grafana 观察：

- 活跃线程数持续偏高。
- 队列使用率持续偏高。
- 任务拒绝数大于零。
- 任务执行时间持续增长。
- 完成任务速率低于任务提交速率。

> [!NOTE]
> 拒绝数需要单独埋点或通过自定义拒绝处理器计数；不能假设所有 Executor 指标绑定器都会自动暴露业务所需的拒绝计数。

## 13. Java 21 虚拟线程

Java 21 正式支持虚拟线程。对于大量阻塞式 IO 任务，可以考虑使用虚拟线程：

```java
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
```

Spring Boot 支持通过配置启用虚拟线程：

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

### 13.1 虚拟线程与平台线程池比较

| 对比项 | 平台线程池 | 虚拟线程 |
| --- | --- | --- |
| 创建成本 | 相对较高 | 较低 |
| 适用场景 | CPU 任务、需要固定并发容量的任务 | 大量阻塞式 IO |
| 线程数量 | 通常有限 | 可以创建大量 |
| CPU 密集任务 | 适合 | 不会凭空增加 CPU 能力 |
| 并发限制 | 线程池容量和队列 | 需要额外限流 |

### 13.2 虚拟线程不等于无限并发

例如：

```text
大量虚拟线程
      │
      ▼
同时访问数据库
      │
      ▼
数据库连接池只有 30 个连接
```

最终仍然只有有限数量的请求能同时获得数据库连接。使用虚拟线程时，仍然要保护：

- 数据库连接池。
- HTTP 客户端连接池。
- Redis 连接池。
- 第三方服务并发配额。
- CPU 和内存。

可以使用 `Semaphore`、Resilience4j Bulkhead 或连接池本身的容量限制控制并发。

> [!WARNING]
> 虚拟线程适合大量阻塞式 IO，不适合用来替代 CPU 密集型计算线程池。启用 Spring Boot 虚拟线程后，也要检查框架默认执行器的变化，避免误以为之前配置的业务线程池仍然自动承接所有任务。

## 14. Kafka 消费场景的特别注意事项

Kafka Listener Container 有自己的消费线程、分区分配、心跳和 Offset 管理机制。

如果在 Listener 中把消息转交给另一个线程池，然后 Listener 立即返回：

```text
Kafka Consumer Thread
        │
        ▼
提交任务到业务线程池
        │
        ▼
Listener 返回
        │
        ▼
Offset 可能被提交
        │
        ▼
异步业务任务才开始执行
```

可能出现 Offset 已提交，但异步业务还未成功处理的情况。因此：

- 明确 Offset 提交模式和提交时机。
- 处理异步任务失败、重试和重复消费。
- 控制转交线程池的队列和并发。
- 不要让消费线程无限制地向另一个线程池提交任务。
- 对可靠性要求高的场景，优先使用 Kafka Listener Container 的并发、Ack 和错误处理机制，或设计明确的持久化处理流程。

## 15. 最终推荐

对于普通 Spring Boot 微服务，推荐从以下方案开始：

| 领域 | 推荐实践 |
| --- | --- |
| 普通业务异步任务 | `ThreadPoolTaskExecutor` |
| 业务代码依赖 | `TaskExecutor` / `Executor` |
| CPU 密集型任务 | 有界平台线程池 |
| 阻塞式 IO 任务 | 有界平台线程池或经评估的虚拟线程 |
| 队列 | 有界队列 |
| 拒绝策略 | 默认 `AbortPolicy` |
| 上下文传递 | `TaskDecorator` / Micrometer Context Propagation |
| 异步异常 | Future 异常处理 + `AsyncUncaughtExceptionHandler` |
| 生命周期 | Spring 管理，配置优雅关闭 |
| 监控 | Micrometer + Prometheus + Grafana |
| 可靠任务 | Kafka、数据库任务表、Outbox 等持久化机制 |

### 15.1 推荐落地结构

```text
Spring Boot Application
├── ioExecutor
│   ├── 阻塞式 HTTP 调用
│   ├── 外部服务访问
│   └── 异步通知
├── cpuExecutor
│   ├── 加密
│   ├── 数据计算
│   └── 复杂转换
├── scheduler
│   └── 定时任务
└── Kafka Listener Container
    └── 消息消费并发与 Offset 管理
```

统一治理：

- 有界容量
- 拒绝策略
- MDC / TraceId 传递
- 异常处理
- 优雅关闭
- Micrometer 监控

如果多个微服务都需要这套能力，可以进一步封装成 `thread-pool-spring-boot-starter`，统一配置属性、线程池 Bean、上下文传递和监控，但应允许各服务根据资源规格和业务负载独立设置参数。

---

## 参考资料
- [Spring Boot Reference - Task Execution and Scheduling](https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html)
- [Spring Framework Reference - Task Execution and Scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
- [Java 21 ThreadPoolExecutor API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html)
- [Java 21 Executors API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Executors.html)
- [Micrometer Documentation](https://docs.micrometer.io/micrometer/reference/)