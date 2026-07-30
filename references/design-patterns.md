# 微服务设计模式参考

## 一、架构设计模式

### 1. 服务拆分模式

#### 按业务能力拆分
```
订单服务 (Order Service)
├── 创建订单
├── 查询订单
├── 取消订单
└── 订单状态管理

支付服务 (Payment Service)
├── 创建支付单
├── 处理支付
├── 支付回调
└── 退款处理
```

#### 按子域拆分 (DDD)
```
核心域 (Core Domain)
├── 订单
├── 支付
└── 库存

支撑域 (Supporting Domain)
├── 用户
├── 商品
└── 消息通知

通用域 (Generic Domain)
├── 认证授权
├── 日志审计
└── 文件存储
```

### 2. 服务通信模式

#### 同步调用 (REST/gRPC)
```
优点：
- 实时性好
- 请求响应模型简单
- 易于调试

缺点：
- 耦合度高
- 网络延迟
- 需要处理超时重试

适用场景：
- 用户请求必须立即返回结果
- 服务间强依赖
- 实时数据查询
```

#### 异步消息 (Kafka/RabbitMQ)
```
优点：
- 解耦
- 高可用
- 削峰填谷

缺点：
- 最终一致性
- 消息丢失风险
- 调试困难

适用场景：
- 非实时通知
- 高并发写入
- 数据同步
```

#### 混合模式 (推荐)
```
同步：用户请求 -> 订单服务 -> 返回订单号
异步：订单服务 -> 消息队列 -> 支付服务 -> 处理支付
      支付服务 -> 消息队列 -> 库存服务 -> 扣减库存
```

## 二、数据管理模式

### 1. 数据库模式

#### 每个服务独立数据库
```
服务 A -> 数据库 A (PostgreSQL)
服务 B -> 数据库 B (MySQL)
服务 C -> 数据库 C (MongoDB)

优点：
- 服务独立
- 技术异构
- 易于扩展

缺点：
- 跨服务查询困难
- 数据一致性挑战
```

#### 共享数据库 (不推荐)
```
所有服务 -> 同一个数据库

优点：
- 简单
- 跨服务查询方便

缺点：
- 耦合严重
- 性能瓶颈
- 扩展困难
```

### 2. 数据同步模式

#### 双写模式
```
应用 -> 服务 A -> 数据库 A
                 -> 数据库 B (同步写入)

问题：
- 原子性问题
- 性能影响
```

#### CDC (变更数据捕获)
```
应用 -> 数据库 A
           ↓ binlog/WAL
        CDC 工具 (Debezium)
           ↓
        消息队列
           ↓
        服务 B -> 数据库 B

优点：
- 解耦
- 异步
- 可追溯
```

## 三、服务治理模式

### 1. 服务发现

#### 客户端发现
```
服务启动 -> 注册到 Consul
客户端 -> 查询 Consul -> 获取服务列表 -> 负载均衡调用

优点：
- 灵活的负载均衡策略
- 服务端无感知

缺点：
- 客户端需要集成发现逻辑
```

#### 服务端发现
```
服务启动 -> 注册到 Consul
客户端 -> 调用 Nginx/ALB -> 查询 Consul -> 转发请求

优点：
- 客户端简单
- 统一管理

缺点：
- 需要维护中间层
```

### 2. 熔断降级

#### 熔断器模式 (Circuit Breaker)
```
三种状态：
1. Closed (关闭)：正常调用
2. Open (打开)：直接失败，不调用
3. Half-Open (半开)：尝试调用，成功则关闭，失败则打开

实现：Hystrix, Sentinel, Resilience4j
```

#### 舱壁模式 (Bulkhead)
```
限制并发数，防止雪崩：
- 服务 A 调用服务 B：最多 100 并发
- 服务 A 调用服务 C：最多 50 并发

实现：线程池隔离，信号量隔离
```

### 3. 限流模式

#### 令牌桶 (Token Bucket)
```
以固定速率生成令牌，请求消耗令牌，无令牌则拒绝。

实现：Guava RateLimiter, Redis Lua
```

#### 漏桶 (Leaky Bucket)
```
请求进入桶，以固定速率处理，桶满则拒绝。

适用：流量整形
```

## 四、可观测性模式

### 1. 监控 (Metrics)

#### 黄金指标
```
1. Latency (延迟)
2. Traffic (流量)
3. Errors (错误)
4. Saturation (饱和度)
```

#### RED 指标
```
Rate (请求速率)
Errors (错误数)
Duration (耗时)
```

### 2. 日志 (Logging)

#### 结构化日志
```
{
  "timestamp": "2024-01-01T00:00:00Z",
  "level": "INFO",
  "service": "order-service",
  "trace_id": "abc123",
  "span_id": "def456",
  "message": "订单创建成功",
  "order_id": "ORD001",
  "user_id": "USR001",
  "duration_ms": 15
}
```

### 3. 链路追踪 (Tracing)

#### Trace 上下文传递
```
请求进入网关 -> 生成 trace_id
网关 -> 服务 A (传递 trace_id, span_id)
服务 A -> 服务 B (生成新的 span_id, 传递 trace_id)

实现：OpenTelemetry, Jaeger, Zipkin
```

## 五、安全模式

### 1. 认证授权

#### API Gateway 统一认证
```
客户端 -> API Gateway (JWT 验证) -> 后端服务
                                    ↓
                              透传用户信息
                              (X-User-Id, X-Role)
```

#### 零信任架构
```
每个服务 -> 每个服务都需要认证
服务间使用 mTLS
```

### 2. 数据安全

#### 分级保护
```
公开数据：用户头像、商品信息
内部数据：用户 ID、订单号
敏感数据：密码、支付信息 -> 加密存储
```

#### 加密策略
```
传输层：TLS 1.3
存储层：AES-256-GCM
密钥管理：HSM/Vault
```

## 六、可靠性模式

### 1. 重试策略

```python
# 指数退避重试
def retry_with_backoff(max_retries=3, base_delay=1):
    for attempt in range(max_retries):
        try:
            return do_something()
        except Exception as e:
            if attempt == max_retries - 1:
                raise
            delay = base_delay * (2 ** attempt)  # 1s, 2s, 4s
            time.sleep(delay)
```

### 2. 幂等性设计

#### 幂等键
```
POST /api/orders
Header: X-Idempotency-Key: abc123

服务端：
if Redis.exists("order:idem:abc123"):
    return existing_order
else:
    create_order()
    Redis.set("order:idem:abc123", order_id, EX=3600)
```

### 3. 降级策略

```
主服务不可用 -> 返回缓存数据
           -> 返回默认值
           -> 返回友好提示

实现：
- Fallback 方法
- 多级缓存
- 静态资源 CDN
```

## 七、参考资料

### 书籍
- 《微服务架构设计模式》- Chris Richardson
- 《构建微服务》- Sam Newman
- 《分布式系统设计》- Martin Kleppmann

### 开源项目
- [Netflix OSS](https://github.com/Netflix) - 微服务组件
- [Spring Cloud](https://spring.io/projects/spring-cloud) - Java 微服务框架
- [go-zero](https://github.com/zeromicro/go-zero) - Go 微服务框架

### 标准规范
- [OpenTelemetry](https://opentelemetry.io/) - 可观测性标准
- [gRPC](https://grpc.io/) - RPC 框架
- [CloudEvents](https://cloudevents.io/) - 事件格式

## 版权声明

本文档为开源项目 `microservice-architect` 的组成部分，遵循 MIT 许可证。

© 2026 your-github-username
