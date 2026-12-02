# 微服务中用户信息的获取与传递方案
{docsify-updated}

我现在有一个场景：我有多个微服务 A、B、C、D，各个微服务可能需要获取用户不同的信息。我是在gateway 中统一获取用户信息放在请求中还是让各个微服务自己去获取 ?


我的建议是：**不要在 Gateway中统一获取所有用户信息并传递给下游微服务，而是采用「Gateway负责身份认证，微服务按需获取用户信息」的方式。**

这是微服务架构中比较推荐的设计。核心思想是：**身份认证集中化，业务数据获取分散化。**

不过，这里需要区分用户身份信息和用户业务信息。

## 一、先区分两类用户信息

假设你的系统有 A、B、C、D 四个微服务。

用户请求经过 Gateway，需要获取用户信息。用户信息可以分为两类：

  ----------------------------------------------------------------------------------------------
  类型                    具体内容                示例
  ----------------------- ----------------------- ----------------------------------------------
  身份信息                用户是谁                userId、tenantId、登录身份

  业务信息                用户的业务数据          用户姓名、手机号、账户信息、权限、设备信息等
  ----------------------------------------------------------------------------------------------

这两类信息的处理方式应该不同。

### 1. 身份信息：Gateway 统一认证

例如用户携带 Token：

``` http
POST /api/order/create
Authorization: Bearer xxxxx
```

Gateway 负责：

1.  校验 Token 是否有效。
2.  获取用户身份。
3.  解析 userId、tenantId 等必要信息。
4.  将可信身份信息传递给下游服务。

例如传递：

``` http
X-User-Id: 10001
X-Tenant-Id: tenant001
```

下游服务就可以知道当前请求来自哪个用户。

这里需要强调：Gateway 必须删除客户端自行传入的同名身份
Header，再写入经过验证的值，不能直接信任客户端传入的 `X-User-Id`。

### 2. 业务信息：微服务按需获取

假设：

-   A 服务需要用户基本信息。
-   B 服务需要用户账户信息。
-   C 服务需要用户设备信息。
-   D 服务需要用户权限信息。

我更推荐各个微服务根据自己的业务需要，调用对应的服务获取信息。

这样有几个好处：

-   不会让 Gateway 承担过多业务职责。
-   避免每个请求都获取一大堆不需要的用户数据。
-   微服务之间的业务边界更加清晰。
-   用户信息变化时，不需要依赖 Gateway 统一维护所有字段。

## 二、为什么不建议 Gateway 获取全部用户信息？

假设 Gateway 统一获取用户的全部信息：

``` text
客户端
  |
  v
Gateway
  |
  +---- 获取用户基本信息
  |
  +---- 获取用户账户信息
  |
  +---- 获取用户设备信息
  |
  +---- 获取用户权限信息
  |
  v
A / B / C / D
```

这种方式初期看起来很方便，但会产生几个问题。

### 问题 1：增加不必要的网络调用

假设：

-   A 服务只需要 userId。
-   B 服务只需要账户信息。
-   C 服务只需要设备信息。

但 Gateway 每次请求都获取全部用户信息。

那么一个原本只需要一次认证的请求，可能额外产生 3～4 次 RPC 调用。

这不仅增加延迟，也增加了用户中心等服务的负载。

### 问题 2：Gateway 与业务系统产生强耦合

假设 D 服务新增一个业务，需要获取用户的风险等级。

如果采用 Gateway 统一获取用户信息的方式：

1.  Gateway 需要新增风险等级获取逻辑。
2.  Gateway 需要调整用户信息对象。
3.  Gateway 需要调整 Header 或请求上下文传递逻辑。
4.  可能需要调整其他服务的接口契约。

最终 Gateway 会逐渐变成一个业务聚合服务。

这不符合 API Gateway 应该尽量保持轻量的设计原则。

### 问题 3：安全风险

假设 Gateway 将所有用户信息都放入 Header：

``` http
X-User-Id: 10001
X-User-Phone: 138xxxx
X-User-Account: 123456
X-User-Permission: ADMIN
X-User-Risk-Level: HIGH
```

那么所有下游微服务都能接触这些信息。

可能导致：

-   敏感信息在日志中泄露。
-   不需要用户账户信息的服务也能获取账户信息。
-   Header 越来越大。
-   不同服务之间产生隐式依赖。

这实际上违背了最小权限原则。

## 三、我更推荐的架构：认证上下文 + 用户信息按需查询

``` text
                         Client
                           |
                    Authorization: Bearer
                           |
                           v
                       API Gateway
                           |
                    Token 校验与解析
                           |
                 可信身份上下文传递
                  userId / tenantId
                           |
          +----------------+----------------+
          |                |                |
          v                v                v
       A 服务            B 服务            C 服务
          |                |                |
          v                v                v
       用户中心           账户中心           设备中心
```

### 1. Gateway 传递什么信息？

建议只传递必要的身份上下文：

``` http
X-User-Id: 10001
X-Tenant-Id: tenant001
X-Client-Id: mobile-app
X-Auth-Time: 1796200000
```

实际字段根据业务需要确定。

这里有一个安全要求：**不能让外部客户端直接伪造这些 Header。**

建议 Gateway：

1.  删除外部请求中的内部身份 Header。
2.  验证 Token。
3.  从可信的认证结果中提取身份。
4.  重新写入内部 Header。

另外，如果微服务可以绕过 Gateway
被直接访问，那么还需要通过内网隔离、mTLS
或服务间认证来保证身份上下文的可信性。

### 2. 微服务如何获取用户信息？

以 Java Spring Boot 为例，可以封装一个公共模块：

``` java
public record UserContext(
        String userId,
        String tenantId,
        String clientId
) {
}
```

每个微服务通过统一的 Filter 或 WebFilter 解析内部身份 Header，构造
UserContext。

业务代码：

``` java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final UserClient userClient;

    public void createOrder(UserContext context) {

        String userId = context.userId();

        // 按需获取用户信息
        UserInfo user = userClient.getUserInfo(userId);

        // 执行业务逻辑
    }
}
```

这里建议把 UserContext
设计为请求级上下文，不要使用全局单例保存当前用户信息。

如果使用 WebFlux，还需要特别注意 Reactor Context 与 ThreadLocal 的区别。

## 四、还有一种值得考虑的方案：微服务本地缓存用户信息

如果 A、B、C、D 都需要调用用户中心获取信息，可能会产生大量 RPC
调用。这时可以采用：

**微服务按需获取 + 本地缓存 + 事件驱动更新。**

例如：

``` text
                 用户中心
                    |
                    | 用户信息变更事件
                    v
                  Kafka
              /     |     \\
             v      v      v
          A服务   B服务   C服务
            |      |      |
            v      v      v
          Redis  Redis  Redis
```

例如 A 服务需要用户基本信息：

``` java
public UserInfo getUserInfo(String userId) {

    UserInfo cached = redisTemplate.opsForValue()
            .get("user:info:" + userId);

    if (cached != null) {
        return cached;
    }

    UserInfo user = userClient.getUserInfo(userId);

    redisTemplate.opsForValue()
            .set("user:info:" + userId, user, Duration.ofMinutes(5));

    return user;
}
```

用户中心发生信息变更时，通过 Kafka 发布事件，让相关服务更新或删除缓存。

不过，账户余额、交易权限、风控状态等对实时性和安全性要求高的信息，不能简单依赖普通缓存，需要根据业务一致性要求设计。

## 五、三种方案对比

  -----------------------------------------------------------------------------------
  维度              Gateway            微服务自己获取    身份集中认证、业务按需获取
                    获取全部信息                         
  ----------------- ------------------ ----------------- ----------------------------
  Gateway 复杂度    高                 低                低

  下游 RPC 调用     少（但可能冗余）   较多              按需

  服务耦合          高                 低                低

  信息安全          容易过度暴露       较好              较好

  扩展性            较差               好                好

  推荐程度          不推荐             可行              最推荐
  -----------------------------------------------------------------------------------

## 六、结合 Spring Cloud 技术栈的最终建议

建议将系统拆成三个层次：

  ----------------------------------------------------------------------------
  层次                    职责                         实现方式
  ----------------------- ---------------------------- -----------------------
  Gateway                 身份认证、Token              Spring Cloud Gateway
                          校验、基础访问控制           GlobalFilter

  公共基础模块            身份上下文传递、解析、统一   Spring Boot Starter
                          RPC 客户端                   

  各业务微服务            按需获取用户业务信息         OpenFeign /
                                                       RestClient + Redis
  ----------------------------------------------------------------------------

特别建议再考虑一个问题：

**不要把 Gateway 传递用户身份信息的 Header 当成最终的安全凭证。**

如果 A 服务还会调用 B 服务，建议使用经过认证的服务间身份传递机制，例如
OAuth2 Token Exchange
或受信任的内部身份令牌，而不是让任意微服务都可以随意构造 `X-User-Id`。

## 七、还需要确认的架构细节

A、B、C、D 微服务是直接被 Gateway 调用，还是存在 A 调用 B、B 再调用 C
这种微服务之间的级联调用？

这两种情况在用户身份上下文传递方面有明显区别，尤其涉及
OpenFeign、RestClient 的 Header 透传，以及服务间身份可信性。
