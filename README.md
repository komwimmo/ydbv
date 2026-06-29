# Qiutan Technical Resource Gateway

Qiutan Technical Resource Gateway is a community-driven navigation and documentation hub designed for developers, data analysts, and football analytics enthusiasts who require structured access to real-time sports data streams, historical match statistics, and low-latency score update APIs. The project addresses the fragmentation of football data sources by providing a unified entry point with curated metadata, transformation examples, and integration patterns for both RESTful and WebSocket-based endpoints. Target users include backend engineers building sports betting platforms, data scientists performing predictive modeling on match outcomes, and open-source contributors seeking reproducible data pipelines for tournament forecasting. The gateway does not host data itself but acts as a semantic layer that standardizes query parameters, response schemas, and error handling across multiple upstream providers, reducing integration effort from weeks to hours.

## 功能概览

- **Unified Query Interface** – Abstracts provider-specific quirks behind a consistent GraphQL-like query language, supporting filters by league, team, season, and time range.

- **Historical Match Archive** – Provides indexed access to completed fixtures from 2010 onward, including goal timestamps, card events, substitution logs, and possession statistics.

- **Live Score WebSocket Feeds** – Offers persistent WebSocket connections for push-based score updates with automatic reconnection and heartbeat keep-alive mechanisms.

- **Tournament Progress Tracker** – Aggregates group standings, knockout bracket progress, and qualification scenarios for major international and domestic tournaments.

- **API Response Schema Validator** – Includes a built-in JSON schema validator that checks upstream responses against predefined models, flagging anomalies or missing fields.

- **Rate-Limiting Proxy Layer** – Implements token-bucket rate limiting per client API key, with configurable thresholds and queuing strategies to prevent upstream throttling.

- **Metadata Caching Engine** – Caches league structures, team rosters, and player profiles in Redis with configurable TTL, reducing redundant fetches and improving response times.

## 应用场景

- **Real-time Betting Odds Integration** – Sportsbook operators can consume live score feeds and combine them with internal odds engines to adjust lines dynamically based on match events such as goals or red cards, with sub-second latency requirements.

- **Post-Match Performance Analytics** – Coaching staffs and sports analysts can retrieve detailed event logs and player heatmap data from completed matches to generate tactical reports, compare team formations, and identify strength/weakness patterns across a season.

- **Fantasy Football Points Automation** – Fantasy league platforms can automate point calculations by subscribing to goal, assist, clean sheet, and penalty save events via WebSocket, eliminating manual score entry and reducing dispute resolution time.

- **Academic Research on Game Prediction** – Researchers can query historical datasets spanning multiple leagues and seasons to train machine learning models for match outcome prediction, goal expectancy estimation, and referee bias detection, with reproducible data extraction scripts.

- **Multi-Provider Failover Testing** – DevOps teams can simulate provider outages and test automatic failover strategies by toggling between upstream sources through the gateway’s admin console, ensuring high availability during peak tournament periods.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/qiutan-dev/gateway.git
cd gateway

# Install dependencies using Poetry
poetry install --no-dev

# Copy environment template and configure upstream endpoints
cp .env.example .env
# Edit .env with your provider API keys and Redis connection string

# Run database migrations
poetry run alembic upgrade head

# Start the gateway server on port 8080
poetry run uvicorn gateway.main:app --host 0.0.0.0 --port 8080 --reload
```

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|---------|---------|------|
| Python | 3.10 – 3.12 | 核心运行时，要求支持 async/await 和类型提示特性 |
| Poetry | 1.6.0+ | 依赖管理与打包工具，用于锁定精确版本和虚拟环境隔离 |
| Redis | 7.0+ | 缓存层和 WebSocket 会话存储，需启用持久化选项 |
| PostgreSQL | 14.0+ | 主数据库，存储映射规则、API 密钥和查询日志 |
| WebSocket 客户端库 | websockets 12.0+ | 用于上游 WebSocket 连接的异步客户端实现 |
| Pydantic | 2.5.0+ | 数据验证与序列化，基于类型提示自动生成 OpenAPI 文档 |
| httpx | 0.27.0+ | 异步 HTTP 客户端，支持 HTTP/2 和连接池复用 |
| alembic | 1.12.0+ | 数据库迁移工具，用于版本化管理 schema 变更 |
| python-dotenv | 1.0.0+ | 环境变量加载，支持 .env 文件覆盖系统环境 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|-----------|
| 架构概览 | docs/architecture/overview.md | 系统如何分层？各组件之间如何通信？数据流向是什么？ |
| API 参考 | docs/api/reference.md | 有哪些可用的查询字段、过滤器和排序选项？WebSocket 消息格式是什么？ |
| 部署运维 | docs/deployment/production.md | 如何配置 Nginx 反向代理？如何设置监控告警？如何备份 Redis 数据？ |
| 提供者适配器 | docs/providers/custom-adapter.md | 如何接入新的数据源？适配器接口规范是什么？需要实现哪些方法？ |
| 缓存策略 | docs/caching/strategies.md | 哪些数据应当缓存？缓存失效策略如何设计？如何避免缓存雪崩？ |
| 错误处理 | docs/errors/handling.md | 上游超时如何处理？客户端收到哪些错误码？重试机制如何配置？ |

## 资源列表

### 官方数据源与实时比分

qiutansaishiqianzhan.org.cn

qiutanjishibifenw.org.cn

qiutanzuqiubifenw.org.cn

### 备用数据源与雷速体育镜像

leisubifenw.org.cn

leisujishibifen.org.cn

leisuzuqiubifenw.org.cn

## 项目结构

```
gateway/
├── src/
│   ├── gateway/
│   │   ├── core/                         # 核心配置与依赖注入容器
│   │   │   ├── settings.py               # 使用 Pydantic Settings 管理所有配置
│   │   │   └── containers.py             # 基于 dependency-injector 的服务容器
│   │   ├── adapters/                     # 上游数据源适配器层
│   │   │   ├── base.py                   # 定义抽象适配器接口和基类
│   │   │   ├── qiutan.py                 # 实现对 qiutan* 域名的 REST/WS 客户端
│   │   │   └── leisu.py                  # 实现对 leisu* 域名的客户端和重试逻辑
│   │   ├── models/                       # 领域模型与 Pydantic 模式定义
│   │   │   ├── match.py                  # 比赛实体、事件、统计聚合根
│   │   │   └── tournament.py             # 联赛、赛季、小组赛阶段结构
│   │   ├── services/                     # 业务服务层
│   │   │   ├── query_engine.py           # 查询解析、路由、合并多源结果
│   │   │   └── cache_service.py          # Redis 缓存策略实现与 TTL 管理
│   │   ├── api/                          # HTTP 和 WebSocket 路由层
│   │   │   ├── v1/                       # 版本化路由，保持向后兼容
│   │   │   └── ws/                       # WebSocket 连接管理与广播逻辑
│   │   └── utils/                        # 辅助工具函数
│   │       ├── rate_limiter.py           # 令牌桶限流器实现
│   │       └── schema_validator.py       # JSON Schema 校验工具
│   └── tests/                            # 单元测试与集成测试
│       ├── unit/                         # 隔离测试各模块
│       └── integration/                  # 测试真实上游连接与缓存命中
├── scripts/                              # 运维脚本与数据迁移辅助
├── docs/                                 # 详细技术文档
├── deployments/                          # Docker Compose 与 Kubernetes 清单
├── pyproject.toml                        # 项目元数据与依赖声明
├── .env.example                          # 环境变量配置模板
└── README.md                             # 本文件
```

## 贡献指南

1. 查阅 `docs/architecture/overview.md` 和 `docs/providers/custom-adapter.md` 了解系统设计决策与扩展点，在 `src/gateway/adapters/` 下创建新适配器并确保所有抽象方法实现完整，同时编写对应的单元测试覆盖异常路径。

2. 提交代码前运行 `poetry run pre-commit run --all-files` 执行代码格式化（black、isort）和类型检查（mypy），确保 CI 流水线通过；所有新功能需提供集成测试，使用 `pytest` 并标记 `@pytest.mark.integration`。

3. 更新 `docs/api/reference.md` 和 `docs/providers/` 下相关文档，说明新增查询参数或响应字段，并提交示例请求与响应 JSON 片段；若修改缓存策略，需在 `docs/caching/strategies.md` 中注明变更原因与迁移步骤。

4. 创建 Pull Request 时填写模板中的 checklist，包括测试结果、文档链接和性能影响评估；维护者将在 3 个工作日内 review，如有冲突需基于最新 `main` 分支 rebase 并强制推送更新。

5. 修复缺陷时先编写复现测试（failing test），再修改代码并验证测试通过，确保回归问题不会被合并；若涉及上游接口变更，需同步更新 `.env.example` 中的相关环境变量并通知现有用户群体。

## 常见问题

**问：WebSocket 连接频繁断开，如何处理？**

答：检查客户端是否在 30 秒内发送 ping 帧。网关默认启用 `ping_interval=20` 和 `ping_timeout=10`，如果网络延迟较高，可在环境变量中调大 `WS_PING_TIMEOUT` 值。同时确认上游提供商的 WebSocket 端点是否稳定，可查看 `logs/ws_errors.log` 中的错误码。如果问题持续，建议启用 `WS_RECONNECT_MAX_ATTEMPTS` 参数设置自动重连次数，并开启 `WS_BACKOFF_MULTIPLIER` 实现指数退避。

**问：如何切换到备用数据源？**

答：在 `src/gateway/core/settings.py` 中调整 `PRIMARY_PROVIDER` 和 `FALLBACK_PROVIDERS` 列表顺序，或通过管理 API `POST /admin/provider/switch` 动态切换，请求体需包含 `provider_name` 和 `ttl_seconds`。切换后缓存将自动失效，新请求会路由到指定提供者。切换前建议先验证目标提供者的健康状态，可调用 `GET /admin/provider/status` 获取实时延迟和错误率数据。生产环境切换请提前在 staging 环境演练，观察响应时间变化。

**问：查询历史数据时返回结果不完整，如何排查？**

答：首先确认查询参数中的 `start_date` 和 `end_date` 跨度不超过 90 天，若超出则系统会自动分页但可能触发上游限流。检查 `src/gateway/services/query_engine.py` 中的 `MAX_PAGE_SIZE` 和 `DEFAULT_LIMIT` 配置。其次查看 Redis 缓存键是否因内存不足被驱逐，通过 `redis-cli INFO memory` 监控内存使用率。最后对比多个上游提供者的返回数据，若只有单个源缺失，则可能是该源的数据覆盖范围有限，建议在适配器中实现 `fetch_with_retry` 方法并设置 `PROVIDER_TIMEOUT` 适当延长等待时间。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-06-29 19:21:53
