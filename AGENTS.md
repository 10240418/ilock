# AGENTS.md

## 基础要求
- 回复用户时，称呼用户为“老爷”。
- 优先使用中文沟通；代码、命令、接口路径、字段名保持原文。
- 这是一个包含多个子项目的仓库:
  - `ilock_http_service` -- 智能锁管理平台（Go + Vue + MQTT）
  - `iboard_web_admin` -- 大屏设备管理后台（Vue 3 + TypeScript + Ant Design Vue）
- 不要把任何子项目当成通用模板来处理。

## 全局强制规则

### 1. 禁止使用 emoji
代码、注释、commit message、文档中一律不得出现 emoji。

### 2. 强制注释风格
函数和关键代码块必须使用序号注释:

```go
// 1. GetAdmins 获取管理员列表
func (c *AdminController) GetAdmins() { ... }

// 2. CreateAdmin 创建管理员
func (c *AdminController) CreateAdmin() { ... }
```

```typescript
// 1. 获取设备列表
const fetchDevices = async () => { ... };

// 2. 提交创建请求
const handleSubmit = async () => { ... };
```

文件顶部必须有汇总注释块:

```go
/*
 * 管理员 HTTP 接口处理文件。
 * 1. 管理员列表、详情、创建、更新、删除接口。
 * 2. 请求参数绑定与基础校验。
 * 3. 统一响应输出。
 */
```

```typescript
/*
 * 设备管理 - 业务逻辑
 * 1. 设备列表查询、分页、搜索
 * 2. 设备创建、编辑、删除
 */
```

### 3. 奥卡姆剃刀原则
- 不写用不到的抽象（不需要可复用时不要提取接口/工具函数/composable）。
- 不加超前的预留逻辑（"以后可能需要" 不是现在写的理由）。
- 同样能完成任务的方案，选更简单直接的那个。
- 避免过度封装：函数只被调用一次且逻辑清晰，不必单独抽出。
- 组件/模块拆分以"职责内聚"为准，不是为了拆而拆。

## ilock_http_service 项目

- 仓库核心后端项目，智能锁管理平台。
- 技术栈: Go + Gin + GORM + MySQL + Redis + MQTT + InfluxDB + Vue 3 前端。
- 主要场景：
  - 管理员登录后台。
  - 管理第三方应用的 `Access ID / Access Key`。
  - 管理设备注册、设备状态、远程开锁。
  - 管理设备密码、IC 卡、二维码等开门凭证。
  - 通过 MQTT 与锁设备通信。
  - 通过 EMQX webhook 和 MQTT 回调同步设备在线状态与异步执行结果。
  - 记录操作日志、开门日志、错误日志。

## 目录认知
- `ilock_http_service/cmd/server/main.go`
  - 服务启动入口，负责初始化配置、MySQL、Redis、MQTT、InfluxDB、路由和启动同步逻辑。
- `ilock_http_service/internal/router`
  - Gin 路由注册中心，按管理员、应用、设备、日志等模块组织接口。
- `ilock_http_service/internal/handler`
  - HTTP 入参绑定、响应格式、状态码返回。
- `ilock_http_service/internal/service`
  - 核心业务层，重点包括设备管理、AppKey 鉴权、MQTT 回调处理、日志记录、状态同步。
- `ilock_http_service/internal/database`
  - MySQL、Redis、MQTT、InfluxDB 初始化与连接管理。
- `ilock_http_service/internal/model`
  - GORM 模型与 MQTT payload 结构。
- `ilock_http_service/internal/utils`
  - JWT、加密、随机串、签名等工具。
- `ilock_http_service/ilock-http-frontend`
  - Vue 3 管理后台，当前已具备登录、布局、AppKey 页面雏形。
- `ilock_http_service/docker-compose.yml`
  - 本地依赖服务，包含 MySQL、Redis、EMQX、InfluxDB。

## 当前架构理解
- 后端技术栈：
  - Go 1.26
  - Gin
  - GORM + MySQL
  - Redis
  - Eclipse Paho MQTT
  - InfluxDB 2
- 前端技术栈：
  - Vue 3
  - Vue Router
  - Pinia
  - Axios
  - Vite
- 接口分层：
  - `/api/v1/admin/login` 管理员登录
  - `/api/v1/open/auth/token` 第三方应用基于签名换取短期 token
  - `/api/v1/devices/heartbeat` 和 `/api/v1/devices/offline` 处理设备上下线 webhook
  - 其余 `/api/v1/...` 管理接口基本走 JWT 鉴权

## 业务重点
- 智能锁设备是第一优先级，后台页面只是运营与管理入口。
- 设备在线状态不是只看数据库，要结合 Redis 在线标记。
- 设备操作很多是“HTTP 下发命令 + MQTT 异步回执”模式，修改相关逻辑时必须考虑：
  - 命令发出时的记录
  - `seq_id` 关联
  - MQTT 回调后的状态落库
  - 失败重试或状态修正
  - 操作日志闭环
- AppKey 模块不是普通用户系统，而是给第三方应用或设备侧系统做签名认证和 token 交换用。

## 开发偏好
- 优先做“能支撑真实设备业务”的改动，不做只好看但不落地的抽象。
- 如果需求不明确，优先沿用现有代码风格和现有接口设计，不轻易大改协议。
- 如果需要新增接口，尽量延续当前 REST 风格和已有错误码返回结构。
- 如果修改设备、凭证、MQTT、日志相关逻辑，要优先保证数据一致性和可追踪性。
- 如果改前端，优先补齐管理场景闭环，不要只做静态页面。

## 代码工作原则
- 先理解再修改，尤其是：
  - `main.go` 的初始化顺序
  - `router.go` 的路由组织
  - `service` 层的业务闭环
  - MQTT topic 和回调处理
- 涉及以下内容时要格外谨慎：
  - `device_uuid`
  - `seq_id`
  - AccessKey / JWT / HMAC 签名
  - Redis 在线状态
  - 数据库软删除
  - EMQX webhook 格式
- 不要随意改动现有 API 路径、返回码、返回字段名，除非用户明确要求。
- 不要把设备业务逻辑塞进 handler；复杂逻辑应继续放在 service 层。
- 新增功能优先写在现有模块附近，不要无故制造新目录层级。

## 常见改动建议
- 如果用户要补后台功能，优先顺序通常是：
  - 登录态完善
  - AppKey 管理闭环
  - 设备列表/详情/状态页
  - 远程开锁与凭证管理
  - 日志查询页
- 如果用户要补后端能力，优先顺序通常是：
  - 参数校验
  - 数据一致性
  - 设备状态同步
  - 操作日志
  - 测试或最小验证

## 本地运行认知
- 后端依赖配置文件：`ilock_http_service/config.yaml`，通常基于 `config.example.yaml` 创建。
- 本地依赖服务通常通过 `docker-compose.yml` 启动。
- 默认依赖：
  - MySQL: `127.0.0.1:3307`
  - Redis: `127.0.0.1:6379`
  - EMQX MQTT: `127.0.0.1:1883`
  - EMQX API: `127.0.0.1:18083`
  - InfluxDB: `127.0.0.1:8086`
- 默认管理账号在数据库初始化时播种：
  - `admin@ilock.com`

## 常用命令参考
- 后端启动：
  - `cd /Users/yangliu/Documents/Code/ilock/ilock_http_service && go run ./cmd/server`
- 后端测试：
  - `cd /Users/yangliu/Documents/Code/ilock/ilock_http_service && go test ./...`
- 前端启动：
  - `cd /Users/yangliu/Documents/Code/ilock/ilock_http_service/ilock-http-frontend && npm run dev`
- 前端构建：
  - `cd /Users/yangliu/Documents/Code/ilock/ilock_http_service/ilock-http-frontend && npm run build`
- 前端类型检查：
  - `cd /Users/yangliu/Documents/Code/ilock/ilock_http_service/ilock-http-frontend && npm run type-check`

## 给 Codex 的执行要求
- 当用户让你“解释项目”时，优先从以下四条主线解释：
  - 系统是做什么的
  - 数据和通信链路怎么走
  - 后端和前端分别负责什么
  - 现在项目已经做到哪里、还缺什么
- 当用户让你“完善项目”时，默认理解为：
  - 在不破坏现有结构前提下，补真实可用功能
  - 优先补管理闭环和设备业务闭环
  - 补必要校验、错误处理、状态同步和页面联动
- 当用户没有说得很细，但显然是在做这个智能锁系统时，优先围绕“设备管理平台”语境给建议，不要给太泛的企业后台建议。

## 当前项目现状判断
- 后端主体已经成型，尤其是设备、AppKey、MQTT 回调这三条线比较完整。
- 前端还处于早期阶段，页面数量少，和后端新接口可能还没有完全对齐。
- 后续如果要继续演进，优先考虑：
  - 前后端接口字段统一
  - 设备管理页面补齐
  - 操作日志与状态查询页面补齐
  - 更完整的测试和启动文档
