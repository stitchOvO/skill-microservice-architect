# 示例：Rust 微服务性能优化实战

## 场景描述

- **服务类型**：用户中心服务（Rust + Actix-web）
- **问题现象**：
  - 高峰期 P99 响应时间从 50ms 升至 500ms
  - CPU 使用率 80%，内存使用率正常
  - 数据库连接池耗尽
- **流量特征**：读多写少（95:5）

## 性能分析

### 1. 定位瓶颈

```bash
# 使用 flamegraph 生成火焰图
cargo flamegraph --bin user-service

# 使用 perf 分析热点函数
perf record -g -p $(pidof user-service) -- sleep 30
perf script | stackcollapse-perf.pl | flamegraph.pl > perf.svg
```

### 2. 识别问题

通过分析发现：
- `serde_json::to_string` 占 CPU 30%（序列化开销）
- `sqlx::query::fetch` 占 CPU 25%（数据库查询）
- `String::clone` 占 CPU 15%（不必要的克隆）

## 优化方案

### 优化一：减少内存分配

#### 问题代码

```rust
// Bad: 每个请求创建临时 String
async fn get_user(web::Path(id): web::Path<u64>) -> HttpResponse {
    let user_id_str = id.to_string();
    let user = db.fetch_user(&user_id_str).await?;
    HttpResponse::Ok().json(&user)
}
```

#### 优化后

```rust
// Good: 使用 Cow 避免不必要的分配
async fn get_user(web::Path(id): web::Path<u64>) -> HttpResponse {
    let user = db.fetch_user(id).await?; // 直接传递数字
    HttpResponse::Ok().json(&user)
}
```

#### 效果

| 指标 | 优化前 | 优化后 | 提升 |
|------|--------|--------|------|
| CPU | 80% | 45% | -44% |
| P99 | 500ms | 180ms | -64% |

### 优化二：使用零拷贝序列化

#### 问题代码

```rust
use serde_json::Value;

async fn list_users() -> HttpResponse {
    let users: Vec<User> = db.fetch_all_users().await?;
    let json_value = serde_json::to_value(&users)?; // 完全反序列化
    let response = serde_json::to_string(&json_value)?; // 再序列化
    HttpResponse::Ok().body(response)
}
```

#### 优化后

```rust
// 使用 rkyv 替代 serde_json
use rkyv::{Archive, Deserialize, Serialize};

#[derive(Archive, Deserialize, Serialize)]
struct User {
    id: u64,
    name: String,
    // ...
}

async fn list_users() -> HttpResponse {
    let users: Vec<User> = db.fetch_all_users().await?;
    let bytes = rkyv::to_bytes::<_, 1024>(&users)?; // 更高效的序列化
    HttpResponse::Ok().body(bytes.into_vec())
}
```

#### 效果

| 指标 | 优化前 | 优化后 | 提升 |
|------|--------|--------|------|
| 序列化时间 | 15ms | 3ms | -80% |
| 内存占用 | 20MB | 5MB | -75% |

### 优化三：数据库连接池调优

#### 问题配置

```rust
// Bad: 默认连接池大小
let pool = PgPoolOptions::new()
    .max_connections(10) // 太少
    .connect(&database_url)
    .await?;
```

#### 优化后

```rust
// Good: 根据 CPU 核心数配置
let pool_size = num_cpus::get() * 4 + 4; // 经验公式
let pool = PgPoolOptions::new()
    .max_connections(pool_size as u32)
    .min_connections(5) // 预热连接
    .connect_timeout(Duration::from_secs(5))
    .idle_timeout(Duration::from_secs(60))
    .connect(&database_url)
    .await?;
```

#### 效果

| 指标 | 优化前 | 优化后 | 提升 |
|------|--------|--------|------|
| 连接等待时间 | 200ms | 5ms | -97% |
| 数据库 QPS | 500 | 2000 | +300% |

### 优化四：多级缓存

#### 架构设计

```
请求 → L1 本地缓存 (10ms)
       ↓ miss
       L2 Redis 缓存 (5ms)
       ↓ miss
       L3 数据库 (50ms)
```

#### 实现代码

```rust
use moka::sync::Cache; // 高性能本地缓存
use redis::Client;

struct UserCache {
    l1: Cache<u64, User>,        // 本地缓存
    l2: redis::Client,            // Redis 缓存
}

impl UserCache {
    fn new(redis_client: redis::Client) -> Self {
        let l1 = Cache::builder()
            .max_capacity(10_000)
            .time_to_idle(Duration::from_secs(300))
            .build();
        
        Self { l1, l2: redis_client }
    }
    
    async fn get(&self, id: u64) -> Result<Option<User>> {
        // L1 缓存查询
        if let Some(user) = self.l1.get(&id) {
            return Ok(Some(user));
        }
        
        // L2 缓存查询
        let mut conn = self.l2.get_async_connection().await?;
        let cached: Option<String> = redis::cmd("GET")
            .arg(format!("user:{}", id))
            .query_async(&mut conn)
            .await?;
            
        if let Some(data) = cached {
            let user: User = serde_json::from_str(&data)?;
            self.l1.insert(id, user.clone());
            return Ok(Some(user));
        }
        
        Ok(None)
    }
    
    async fn set(&self, user: &User) -> Result<()> {
        // 写入 L1
        self.l1.insert(user.id, user.clone());
        
        // 写入 L2
        let mut conn = self.l2.get_async_connection().await?;
        let data = serde_json::to_string(user)?;
        redis::cmd("SET")
            .arg(format!("user:{}", user.id))
            .arg(data)
            .arg("EX")
            .arg(300) // 5分钟过期
            .query_async(&mut conn)
            .await?;
            
        Ok(())
    }
}
```

#### 效果

| 指标 | 优化前 | 优化后 | 提升 |
|------|--------|--------|------|
| 缓存命中率 | 60% | 95% | +58% |
| 平均响应时间 | 100ms | 15ms | -85% |

### 优化五：异步运行时调优

#### Tokio 配置

```rust
use tokio::runtime::Builder;

fn create_runtime() -> Runtime {
    let num_workers = num_cpus::get();
    
    Builder::new_multi_thread()
        .worker_threads(num_workers)
        .enable_all()
        .thread_name("user-service-worker")
        .thread_stack_size(8 * 1024 * 1024) // 8MB
        .build()
        .unwrap()
}
```

#### 效果

| 指标 | 优化前 | 优化后 | 提升 |
|------|--------|--------|------|
| 上下文切换 | 10000/s | 3000/s | -70% |
| 吞吐量 | 1000 QPS | 2500 QPS | +150% |

## 最终效果

### 综合优化

| 指标 | 优化前 | 优化后 | 提升 |
|------|--------|--------|------|
| QPS | 800 | 3000 | +275% |
| P50 | 30ms | 8ms | -73% |
| P99 | 500ms | 50ms | -90% |
| CPU | 80% | 50% | -38% |
| 内存 | 512MB | 256MB | -50% |

### 优化成本

- **开发时间**：3天
- **测试时间**：1天
- **上线风险**：低（逐步灰度）

## 监控与维护

### 关键指标

```yaml
# Prometheus 监控配置
metrics:
  counters:
    - name: http_requests_total
      help: Total HTTP requests
      labels: [method, path, status]
  
  histograms:
    - name: http_request_duration_seconds
      help: Request duration
      buckets: [0.01, 0.05, 0.1, 0.5, 1.0, 2.0, 5.0]
  
  gauges:
    - name: actix_workers
      help: Number of worker threads
    
    - name: db_connections
      help: Active database connections
    
    - name: cache_hit_ratio
      help: Cache hit ratio
```

### 告警规则

```yaml
alerting:
  rules:
    - alert: HighLatency
      expr: http_request_duration_seconds{quantile="0.99"} > 0.2
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "P99 latency > 200ms"
        
    - alert: DBConnectionPoolExhausted
      expr: db_connections / max_db_connections > 0.9
      for: 2m
      labels:
        severity: critical
      annotations:
        summary: "Database connection pool nearly exhausted"
```

## 版权声明

本示例为开源项目 `microservice-architect` 的组成部分，遵循 MIT 许可证。

© 2026 your-github-username
