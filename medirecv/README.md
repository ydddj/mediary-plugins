# MediRecv（v1.3.0）

**MediRecv** 是与 Mediary **MediBell** 插件配对使用的通用轻量级 Docker Webhook 事件接收端（Python 3.12 标准库，零外部第三方依赖），内置与 Medi 家族视觉统一的零 CDN 侧栏工作台 Web 管理后台（`/admin`）。

核心能力：
- **标准 HMAC-SHA256 验签与时间戳防重放**：默认仅接受 UTF-8 密钥的 `ts.body`（Mediary 宿主标准）与 `raw_body`（MediBell 出站标准），可选开启 `MEDIRECV_LEGACY_HMAC_COMPAT=true` 兼容旧版格式；支持密钥文件热轮换。
- **内置 Medi 家族 4 菜单侧栏工作台（`/admin`）**：独立居中毛玻璃登录页 + 登录后固定侧栏导航（`#overview` 概览仪表盘 / `#queue` 事件队列 / `#settings` 运行参数 / `#system` 系统与安全），支持深/浅双主题（默认暗色）、零 CDN、零 `innerHTML`、Portal 自定义下拉与 SVG 数字微调器、弹窗查看脱敏详情与移动端自适应。
- **3 分组可编辑运行参数（热生效 + 持久化 + 切页草稿保护）**：按业务职责拆分为「去重与留存策略」「升级通知与回调」「准入与过滤策略」3 张分组卡片，实时编辑 9 项运行参数，严格遵循 **`UI 配置 > 环境变量 > 默认值`** 三级优先级，原子持久化至 `/data/runtime_config.json`（权限 `0600`），支持单项/全量恢复上级、来源徽章展示与跨菜单切换草稿保护。
- **持久化待处理队列（SQLite WAL）**：自动归一化签名去重合并、ACK 后冷却节流、过期已确认记录定期清理。
- **未确认超时升级回调**：可选在事件超时未确认时，以通用 JSON `POST` 或 URL Query `GET/POST` 自动推送到外部通知网关。
- **默认安全与凭据脱敏**：非 root 容器（UID 10001）、默认强制验签、支持 IP/CIDR 来源白名单，入库前自动脱敏 Cookie/Token/Password/Secret/认证 URL；`/config` 对升级 URL 仅回显 `scheme://host[:port]`，对附加参数敏感键自动脱敏。

---

## 一、快速部署

### 方式 A：直接拉取 GHCR 预构建镜像（最简）

```bash
docker pull ghcr.io/ydddj/medirecv:latest

mkdir -p ./data && chown -R 10001:10001 ./data
docker run -d \
  --name medirecv \
  --restart unless-stopped \
  -p 127.0.0.1:18118:18118 \
  -v "$(pwd)/data:/data" \
  -e MEDIRECV_WEBHOOK_SECRET="$(openssl rand -hex 32)" \
  -e MEDIRECV_ADMIN_TOKEN="$(openssl rand -hex 32)" \
  ghcr.io/ydddj/medirecv:latest
```

### 方式 B：极简 Docker Compose（凭据二选一）

1. 初始化数据目录（赋予容器非 root 用户 `UID 10001 / GID 10001` 写权限）并复制环境模板：

```bash
mkdir -p ./data && chown -R 10001:10001 ./data
cp .env.example .env
```

2. 选择凭据配置方式（**二选一**）：
   - **方式一（最简，推荐快速上手）**：编辑 `.env`，将 `MEDIRECV_WEBHOOK_SECRET` 与 `MEDIRECV_ADMIN_TOKEN` 替换为随机密钥，然后直接运行 `docker compose up -d`。
   - **方式二（生产推荐，支持热轮换）**：提前创建只读密钥文件、赋予 `10001:10001` 读权限（`chmod 400`），并取消 `docker-compose.yml` 中的 `secrets` 挂载注释（文件存在且非空时优先于环境变量，无需重启容器即可轮换）：
     ```bash
     mkdir -p ./secrets
     openssl rand -hex 32 > ./secrets/webhook_secret
     openssl rand -hex 32 > ./secrets/admin_token
     chown 10001:10001 ./secrets/webhook_secret ./secrets/admin_token
     chmod 400 ./secrets/webhook_secret ./secrets/admin_token
     ```

3. 启动服务并检查健康状态：

```bash
docker compose up -d
curl -s http://127.0.0.1:18118/health
# {"ok": true, "service": "medirecv", "version": "1.3.0", "pending": 0, "time": 1734160000}
```

> 容器内固定监听 `18118` 端口；如需修改宿主机访问端口，直接在 `.env` 中调整 `MEDIRECV_PORT` 即可（`docker-compose.yml` 会自动将宿主机 `${MEDIRECV_PORT}` 映射到容器 `18118`）。
> 如需从本地源码构建，将 `docker-compose.yml` 中的 `image:` 替换为 `build: .` 后执行 `docker compose up -d --build`。

---

## 二、内置 Web 管理后台（`/admin`）

浏览器访问 `http://127.0.0.1:18118/`（自动 302 跳转至 `/admin`）或直接打开 `http://127.0.0.1:18118/admin`：

- **鉴权机制**：未登录时 HTML 壳页不含任何队列数据或配置信息；输入 `MEDIRECV_ADMIN_TOKEN`（或 `/run/secrets/admin_token` 内容）后仅缓存在当前浏览器标签页的 `sessionStorage` 中，通过 `Authorization: Bearer <token>` 请求后端接口，支持一键退出清除。
- **Fail-Closed 提示**：若后端未配置任何 `admin_token`，接口将严格返回 `503`，页面会直接给出环境变量或只读密钥文件的配置指引。
- **4 菜单侧栏工作台（支持 URL Hash 路由 `#overview` / `#queue` / `#settings` / `#system`）**：
  - **概览仪表盘（`#overview` · 登录后默认页）**：4 列等宽数字 KPI 状态卡（服务状态 / 待处理 / 已确认 / 已触发升级，支持点击直达对应视图）+ 双栏摘要区（左卡展示最近 5 条待处理告警速览与快捷详情/Ack，右卡展示当前生效运行策略摘要与来源徽标）；
  - **事件队列（`#queue` · 左侧菜单实时展示 Pending 数量角标）**：状态分段托盘（`待处理` / `已确认` / `全部`）、事件类型与关键字实时过滤、居中/移动端底部抽屉详情弹窗（支持 `Escape` 关闭与一键复制脱敏 JSON）、单条/批量/全部 Ack；
  - **运行参数（`#settings` · 存在未保存修改时菜单显示未保存角标）**：按「去重与留存策略」「升级通知与回调」「准入与过滤策略」3 张分组卡片组织 9 项运行参数，完整支持来源徽章（`UI 配置` / `环境变量` / `默认值`）、单项/全量恢复上级、跨菜单切换未保存草稿保护，修改实时热生效并原子写入 `/data/runtime_config.json`（权限 `0600`）；
  - **系统与安全（`#system`）**：拆为「服务运行时信息（只读）」与「安全边界与凭据状态（只读）」双卡，直观语义徽标展示端口、绑定地址、数据目录、`WEBHOOK_SECRET` / `ADMIN_TOKEN` 来源与 HMAC/XFF 安全态（**绝不返回明文**），API 严格拒绝通过 `/config` 修改任何只读字段。

---

## 三、与 MediBell 插件对接步骤

在 Mediary 工作台打开 **MediBell → 转发目标 → 新增转发目标**，按以下对照填写：

| MediBell 工作台字段 | 推荐配置值 | 说明 |
| --- | --- | --- |
| **目标名称** | `MediRecv`（可自定义） | 便于在投递日志中识别 |
| **接收地址（URL）** | `http://<medirecv-host>:18118/webhook` | 也兼容 `POST /` |
| **下游签名密钥** | 与 MediRecv 的 `webhook_secret` 完全一致 | 建议使用 `openssl rand -hex 32` 生成 |
| **监听事件** | `logs.anomaly`、`subscriptions.total_unverified` | 按需勾选 |
| **高级选项 → 载荷格式** | `原生透传`（默认） | 与 MediRecv 解析逻辑一致 |
| **高级选项 → 签名头** | `X-MediBell-Signature-256`（默认） | 同时兼容 `X-Mediary-Signature-256` / `X-Signature-256` |
| **高级选项 → 签名前缀** | `sha256=`（默认） | MediRecv 自动剥离 `sha256=` 前缀 |

> **签名契约说明**：MediRecv 默认仅接受 UTF-8 密钥的 `raw_body`（MediBell 默认出站）与 `"{timestamp}.{raw_body}"`（Mediary 宿主直发），并校验时间戳防重放窗口。仅在对接旧版定制发送端时，才需显式设置 `MEDIRECV_LEGACY_HMAC_COMPAT=true`。

---

## 四、环境变量说明

配置读取优先级：**`MEDIRECV_*` > `DOORBELL_*`（旧版兼容） > 默认值**。

| 环境变量 | 旧版兼容变量 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `MEDIRECV_PORT` | `DOORBELL_PORT` | `18118` | 宿主机映射端口（`docker-compose.yml` 固定容器内监听 `18118`，避免修改后端口错位） |
| `MEDIRECV_BIND` | — | `0.0.0.0` | 容器内绑定地址 |
| `MEDIRECV_DATA_DIR` | `DOORBELL_DATA` | `/data` | SQLite 数据目录（`queue.db`） |
| `MEDIRECV_WEBHOOK_SECRET_FILE` | `DOORBELL_SECRET_FILE` | `/run/secrets/webhook_secret` | Webhook 签名密钥文件路径（动态读取，支持热轮换） |
| `MEDIRECV_WEBHOOK_SECRET` | — | 空 | 备选环境变量密钥（文件存在且非空时优先读文件） |
| `MEDIRECV_ADMIN_TOKEN_FILE` | `DOORBELL_ADMIN_FILE` | `/run/secrets/admin_token` | 管理员令牌文件路径（动态读取，支持热轮换） |
| `MEDIRECV_ADMIN_TOKEN` | — | 空 | 备选环境变量管理员令牌（文件优先） |
| `MEDIRECV_REQUIRE_SIGNATURE` | — | `true` | 是否强制验签；为 `true` 且未配置密钥时返回 `503` 拒绝入站 |
| `MEDIRECV_LEGACY_HMAC_COMPAT` | — | `false` | 是否开启旧版 HMAC 候选格式兼容（`hex`/`sha256` 密钥及旧拼接格式） |
| `MEDIRECV_TIMESTAMP_WINDOW_SECS` | — | `300` | 时间戳防重放窗口（秒），兼容秒级与毫秒级时间戳 |
| `MEDIRECV_ALLOWED_SOURCES` | `DOORBELL_ALLOWED_SOURCES` | 空 | 允许的来源 IP/CIDR（逗号分隔）；留空允许任意来源，始终放行回环地址 |
| `MEDIRECV_TRUST_PROXY_HEADERS` | — | `false` | 设为 `true` 时从 `X-Forwarded-For` 第一跳取来源 IP |
| `MEDIRECV_THROTTLE_SECS` | `DOORBELL_THROTTLE_SECS` | `1800` | 同签名去重合并及 ACK 后冷却节流窗口（秒） |
| `MEDIRECV_ACCEPT_LEVELS` | — | `ERROR,FATAL,CRITICAL` | 接收级别（逗号分隔，设为 `*` 接收全部级别） |
| `MEDIRECV_ALWAYS_ACCEPT_EVENTS` | — | `subscriptions.total_unverified` | 跳过级别过滤的事件类型列表（逗号分隔） |
| `MEDIRECV_MAX_BODY_BYTES` | — | `1048576` | 入站请求体上限（字节），超限返回 `413` |
| `MEDIRECV_RETENTION_DAYS` | — | `30` | 已 ACK 事件留存天数（`> 0` 时由后台定期清理） |
| `MEDIRECV_ESCALATE_SECS` | `DOORBELL_ESCALATE_SECS` | `7200` | 未确认超时升级阈值（秒），`<= 0` 禁用 |
| `MEDIRECV_ESCALATE_CHECK_SECS` | — | `300` | 后台升级与清理扫描间隔（秒） |
| `MEDIRECV_ESCALATE_WEBHOOK_URL` | `DOORBELL_NOTIFY_URL` | 空 | 超时升级目标回调 URL；留空则禁用外部推送 |
| `MEDIRECV_ESCALATE_METHOD` | — | `POST` | 升级请求方法：`POST` 或 `GET` |
| `MEDIRECV_ESCALATE_FORMAT` | — | `json` | 升级载荷格式：`json`（JSON 请求体）或 `query`（URL Query 参数） |
| `MEDIRECV_ESCALATE_TITLE_PREFIX` | — | `MediRecv 未确认告警` | 升级通知标题前缀 |
| `MEDIRECV_ESCALATE_EXTRA_PARAMS` | — | 空 | 附加参数 JSON 对象字符串（`query` 模式拼入 Query，`json` 模式放入 `extra`） |
| `MEDIRECV_ESCALATE_HEADERS` | — | 空 | 升级请求自定义请求头 JSON 对象字符串 |
| `MEDIRECV_ESCALATE_TIMEOUT_SECS` | — | `10` | 升级请求超时（秒） |
| `MEDIRECV_DEBUG_SIG_LOG` | — | `false` | 是否记录验签匹配调试日志 `sig_debug.log`（默认关闭） |

---

## 五、HTTP API 一览

所有 API 响应均携带 `Cache-Control: no-store` 与 `X-Content-Type-Options: nosniff`；管理后台 HTML 携带严格 `Content-Security-Policy`。

| 方法与路径 | 鉴权 | 说明 |
| --- | --- | --- |
| `GET /` | 无 | `302` 重定向至 `/admin` |
| `GET /admin` | 壳页无 / 数据需 Admin Token | 内置暗色 Web 管理后台（零外链 CDN、零内嵌数据） |
| `GET /health` | 无 | 健康检查与待处理计数 |
| `GET /config` | Admin Token | 返回当前生效的脱敏配置、各参数来源（`ui`/`env`/`default`）、凭据装载来源与队列统计 |
| `PUT /config`（兼容 `POST /config`） | Admin Token | 修改或重置 9 项可编辑运行参数（原子写入 `/data/runtime_config.json` 并热生效；拒绝修改受保护字段） |
| `GET /queue` | Admin Token | 查询队列（支持 `status=pending\|acked\|all`、`limit=1..5000`） |
| `POST /ack` | Admin Token | 确认事件（支持 `{"id":1}`、`{"ids":[1,2]}`、`{"signature":"..."}`、`{"all":true}`） |
| `POST /webhook` / `POST /` | Webhook HMAC | 接收 MediBell / Mediary Webhook 事件 |

管理员鉴权支持以下任意请求头（常量时间比对）：`Authorization: Bearer <token>`、`X-MediRecv-Admin: <token>`、`X-Doorbell-Admin: <token>`。

---

## 六、超时升级回调配置示例

### 1. 通用 JSON POST 模式（默认）

```dotenv
MEDIRECV_ESCALATE_SECS=7200
MEDIRECV_ESCALATE_WEBHOOK_URL=https://hooks.example.com/alerts
MEDIRECV_ESCALATE_METHOD=POST
MEDIRECV_ESCALATE_FORMAT=json
MEDIRECV_ESCALATE_EXTRA_PARAMS={"channel":"ops","severity":"high"}
MEDIRECV_ESCALATE_HEADERS={"Authorization":"Bearer replace-with-notify-token"}
```

### 2. Query GET 模式（兼容通用 Query 通知网关）

```dotenv
MEDIRECV_ESCALATE_SECS=7200
MEDIRECV_ESCALATE_WEBHOOK_URL=https://notify.example.com/api/send
MEDIRECV_ESCALATE_METHOD=GET
MEDIRECV_ESCALATE_FORMAT=query
MEDIRECV_ESCALATE_EXTRA_PARAMS={"route_id":"ops_oncall"}
```

---

## 七、从旧版 `DOORBELL_*` 平滑迁移

MediRecv 完全兼容旧版 SQLite 数据库（`/data/queue.db`）、HTTP 接口（`/health`、`/queue`、`/ack`、`/webhook`、`/`）、管理员头（`X-Doorbell-Admin`）及以下旧版环境变量：

- `DOORBELL_PORT` → `MEDIRECV_PORT`
- `DOORBELL_DATA` → `MEDIRECV_DATA_DIR`
- `DOORBELL_SECRET_FILE` → `MEDIRECV_WEBHOOK_SECRET_FILE`
- `DOORBELL_ADMIN_FILE` → `MEDIRECV_ADMIN_TOKEN_FILE`
- `DOORBELL_ALLOWED_SOURCES` → `MEDIRECV_ALLOWED_SOURCES`
- `DOORBELL_THROTTLE_SECS` → `MEDIRECV_THROTTLE_SECS`
- `DOORBELL_ESCALATE_SECS` → `MEDIRECV_ESCALATE_SECS`
- `DOORBELL_NOTIFY_URL` → `MEDIRECV_ESCALATE_WEBHOOK_URL`

> 若原版使用 `DOORBELL_NOTIFY_URL` 的 Query 通知网关，迁移时请显式设置 `MEDIRECV_ESCALATE_METHOD=GET`、`MEDIRECV_ESCALATE_FORMAT=query` 及 `MEDIRECV_ESCALATE_EXTRA_PARAMS`。

---

## 八、本地测试与验证

```bash
# 运行前端 JS 语法检查、单元测试与本地 HTTP E2E
make test

# 构建本地 Docker 镜像
make build

# 运行真实 Docker 容器全链路 E2E 验证（/admin、/config、/webhook、/queue、/ack、SIGTERM 优雅退出）
make e2e-docker
```
