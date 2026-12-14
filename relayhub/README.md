# RelayHub v1.0.0

**RelayHub** 是面向 Mediary 生态的 Rust 单二进制统一告警接收与多渠道通知路由器，融合了 **MediRecv v1.3.0**（有状态告警收敛、HMAC-SHA256 验签、去重冷却与 ACK 状态机）与 **Notify-Router**（持久化出站队列、指数退避重试与多渠道分发）核心能力。

## 核心特性

1. **100% 向后兼容 MediRecv v1.3.0 与无损迁移**：
   - 直接挂载原 MediRecv 数据卷（`/data/queue.db` 与 `/data/runtime_config.json`），自动保留全部存量告警记录并平滑扩展通知路由表；
   - 完整保留 `GET /health`、`POST /webhook`（兼 `POST /`）、`GET /queue`、`POST /ack`、`GET/PUT /config`（含三级来源优先级与 `RECV-120-01` `<redacted>` 递归防护）。
2. **零配置启动 + 人机分离三权鉴权（`/data/secrets.json`）**：
   - 首次无配置启动自动生成随机 16 位管理员密码（Argon2id 哈希落盘）、64 位 `API Token`、64 位 `Webhook Secret` 与会话签名密钥，**仅在首次创建时于容器 stdout 打印一次**；后续重启绝不再打印明文。
   - **Web 会话（人用）**：用户名 + 密码登录 → HMAC-SHA256 签名 `HttpOnly; SameSite=Lax` Cookie + 单 IP 300 秒 10 次失败限流（`429`）+ CSRF 防护 + 改密自增 `session_version` 即时踢掉旧会话。
   - **API Token（机器/脚本/推送源）**：独立用于 `/api/service/notify`、`/queue`、`/ack`、`/config`，支持 Web 后台一键轮换与自定义设置，改 Web 密码绝不中断自动化调用。
   - **Webhook Secret（MediBell 入站）**：独立用于 `/webhook` 的 HMAC-SHA256 验签，支持 Web 后台一键轮换与自定义设置。
   - **凭据优先级**：`/run/secrets/*` 文件（只读锁定） **>** `/data/secrets.json` **>** 环境变量（`RELAYHUB_*` > `MEDIRECV_*` > `DOORBELL_*` > `NOTIFY_API_TOKEN`） **>** 自动生成。
3. **多渠道通知路由核心（Phase 1 MVP 首批 4 渠道）**：
   - 兼容 `POST/GET /api/service/notify` 与 Bark 路径传参 `/api/service/notify/{route_id}/{title}/{content}`；
   - 内置 `qywx`（企微自建应用，含 `access_token` 缓存、`40014`/`42001` 自动刷新重试与 UTF-8 安全字节截断）、`webhook`、`bark`（JSON POST / URL 编码 GET）、`telegram`（安全 HTML 转义 + `sendPhoto`/`sendMessage`）；
   - SQLite `outbox`/`deliveries` 持久队列 + `tokio::sync::Notify` 零延迟唤醒 + 指数退避 `[10, 60, 300, 1800]` 秒 + 启动崩溃自愈。
4. **超时未确认告警双轨升级**：
   - 支持通过 `escalate_route_id` 直连内部多渠道路由投递，同时 100% 保留外部 `escalate_webhook_url` 回调。

## 快速启动（零配置）

```bash
docker compose up -d
# 查看首次启动一次性打印的初始管理员密码、API Token 与 Webhook Secret
docker logs relayhub
```

访问 `http://<宿主机IP>:18118/admin` 登录 Liquid Glass 工作台。

## 从 MediRecv 数据卷无损迁移

直接将原 MediRecv 的 `/data` 挂载目录指向 RelayHub 的 `/data`，并保留原有环境变量或 `/run/secrets/*` 挂载即可无缝接管：

```bash
docker run -d --name relayhub -u 10001:10001 \
  -p 18118:18118 \
  -v /path/to/medirecv_data:/data \
  ghcr.io/ydddj/relayhub:1.0.0
```

## 防锁死：重置管理员密码

如果忘记 Web 管理台密码，直接在容器内执行内置 CLI（不传 `--password` 时自动生成 16 位随机新密码并打印，同时踢掉全部旧会话）：

```bash
docker exec -it relayhub relayhub reset-password
# 或指定新密码：
docker exec -it relayhub relayhub reset-password --password 'YourNewStrongPassword123'
```

## 对接 MediBell 与外部通知推送

- **MediBell Webhook 入站**：目标 URL 填 `http://<relayhub>:18118/webhook`，签名密钥填安全页中的 `Webhook Secret`。
- **外部推送入站（兼容 Notify-Router）**：

```bash
curl -X POST "http://127.0.0.1:18118/api/service/notify" \
  -H "Authorization: Bearer <API_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"route_id":"ops_alert","title":"备份完成","content":"Media 库已完成每日增量备份"}'
```

## 投递可靠性、补账机制与幂等边界

- **发送成功本地补账**：上游渠道返回 2xx 后，Worker 先退避重试主库写 `sent`；若主库因瞬时 I/O 或锁异常未能立即落库，会原子追加记录至 `/data/sent_acks.jsonl`（权限 `0600` + `fsync`）绝不重发消息，并由 Worker 循环与重启启动阶段**优先重放补账日志核销为 `sent`**，再将剩余未出现在补账日志中的崩溃 `processing` 任务恢复为 `retry`。
- **分布式 at-least-once 边界**：若进程在发出上游 HTTP 请求后、尚未收到上游 HTTP 响应的瞬间被强杀（`SIGKILL` / 断电），系统无法获知上游是否已接收，重启后将按 at-least-once 语义重投，该窗口内依赖上游通道自身幂等性。
- **双轨超时升级**：`escalate_route_id`（内部路由，同事务幂等入队）与 `escalate_webhook_url`（外部回调）按目标分别记录在 `event_escalations` 表中；单边失败独立重试，互不覆盖也不重复触发已成功目标。

## 本地研发与测试

```bash
make ui-check      # JS 语法 + UI_STANDARD.md 静态门禁
make test          # Rust 单元与集成测试（自动检测本机 rustc 或使用 rust:1.86-bookworm 容器）
make clippy        # cargo clippy --all-targets -- -D warnings
make docker-e2e    # 构建非 root Docker 镜像并执行全链路 E2E
```
