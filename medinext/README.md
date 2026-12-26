# MediNext 302 播放负载与风控引擎 (v2.6.8)

面向 **Mediary 3.6.17+** 的纯原生 Rust 302 播放调度与观影风控插件（基于宿主 `playback_hook` 常驻 Unix Socket + 官方播放生命周期事件回环 Webhook + `rusqlite` WAL 高并发存储，**零额外反代端口**；声明 `playback_hook.timeout_ms = 3000` 并全链路对齐宿主 `X-Mediary-Hook-Timeout-Ms` 动态预算透传）。

在 `medifind`（找片转存进货） → `mediwash`（监控目录归档入库 + 权重洗版） → **`medinext`（302 播放负载与观影风控）** 三段式全栈媒体流水线中，承担下游核心播放调度职责，原生平替 NextEmby：

- **纯宿主原生 `playback_hook` 架构（零额外端口）**：
  - 常驻监听插件私有 `data/playback-hook.sock` Unix Domain Socket，由 Mediary 内置媒体服务（`:8118`）在 `/Videos/*/stream` 与 `/api/302` 直链解析前毫秒级同步调用，超时/异常自动 Fail-Open 回退宿主默认 `/api/302`。
- **多路 115 播放调度与原生秒传引擎**：
  - **多号负载均衡池 (`lb_accounts`)**：按物理 UID 总并发优先均衡 + 单终端并发次级均衡 + 调用次数 + 同用户亲和偏置 + 设备粘性算法，将媒体文件自动秒传分流至各负载号缓存目录（如 `/Next`）并签发对应客户端 `User-Agent` 直链；遇 115 `405` 风控自动冷却熔断并故障转移；v2.6.7 在 3000ms 预算下将 Pass 2 首候选与单飞合并切片放宽至 80%（上限 2300ms、保留 ≥450ms 取链余量），并对后续冷故障转移设置 1100ms 最低预算门槛及切候选前/早停前本地 `link_cache`/`sha1_pool` 复查，杜绝碎片化冗余秒传与并发漏复用。
  - **用户独立 115 秒传复用**：支持用户绑定独立 115 Cookie，播放时优先命中 `sha1 + uid` 秒传池，未命中时优先调用宿主原生 `POST /api/plugin/open115/range-sha1` 完成 `sign_check` 分段二次校验并秒传至 `/EmbyCache`，无需在插件内重复维护主号明文 Cookie。
  - **Mediary 3.6.17+ 小号负载智能预热与跨入口缓存复用**：原生对接宿主 `POST /prefetch` 三大入口（详情页停留、多版本 `PlaybackInfo` 切换即时预热、片尾 `Progress` 下一集预热与剩余 `< 300s` 临期自动续签，受宿主透传的 `4000ms` 预算严格约束），并内置跨入口无 `device_id` 回退匹配机制大幅提升 1800s 直链缓存命中率；**需同时开启宿主「STRM 工具 → 详情页直链预热」（总闸，存在已批准的 `medinext` 时自动跳过主号内置预热）与插件预热开关**。
  - **宿主主号原生直连与多重保护**：管理员直连与小体积文件（默认 `≤ 200 MB`）自动透传或签发直链，内置 **1800s 直链缓存自动续期**、**设备级并发互斥锁** 与风控提示流（`fallback_video_url`）。
- **115 扫码绑号、按 UID 多端聚合健康管理与安全配额清理**：
  - 工作台内置多终端 115 扫码登录（`tv` / `android` / `web` / `ios` / `clouddrive` OpenAPI）、按物理 115 UID 聚合的多客户端视图、细粒度健康分项（`可用` / `405冷却` / `网络波动` / `凭证失效`，单次网络超时不误判失效且轻探活不提前解除活跃 405 冷却）与单号手动探活；
  - 配额清理支持纯只读目录隔离预览（`UID + cache_cid/cache_path`）、Fail-Closed 跨客户端活动播放保护（执行前重核，关键表异常立即中止 0 删除）、持久化清理恢复队列（异常/重启后先核实远端 115 状态再收敛销账），清空 115 回收站保持独立显式操作。
- **播放调度诊断、7 类通知预览与持久化续发队列**：
  - 记录单次 `/resolve` 分阶段耗时、缓存策略复核与候选号尝试轨迹（支持工作台展开、失败分类统计与白名单结构化脱敏 JSON 导出）；
  - 全量兼容宿主 `notification_templates.plugin`、100% HTTPS `image_url` 与企微 `<= 512B` 分页，提供 7 类场景只读预览、按 `(账号, 失败原因分类)` 短时聚合，以及持久化 `notify_outbox`（脱敏落库 + 指数退避续发 + 死信管理）。
- **官方播放生命周期事件联动（v2.4.1）**：
  - 声明订阅 `playback.started`、`playback.progress`、`playback.stopped`，在 `daemon` 内与 Unix Socket `playback_hook` 并行运行本地回环 HTTP Webhook 接收器（默认 `127.0.0.1:18121/webhook`，支持 `MEDINEXT_WEBHOOK_ADDR` 覆盖与 `GET /health` 只读探活）；
  - 严格回环 Host 校验、防 HTTP 走私（拒绝重复关键头与 `TE+CL` 混合，支持 `chunked`）、RFC 2104 `HMAC-SHA256(timestamp + "." + raw_body)` 常量时间验签与 300s 防重放窗口（未配置 `signing_secret` 时默认 Fail-Closed 拒绝外部伪造事件）；
  - SQLite 持久化 `event_id` 有界幂等去重 + `occurred_at` 乱序状态机（已 `stopped` 会话不被迟到 `progress`/`started` 复活，同 `session_key` 新 `session_id` 正常激活）；
  - `playback.stopped` 秒级释放本地并发槽位 Overlay、`playback.started` 对齐补全活跃会话（不重复发开播通知）、`playback.progress` 达配置阈值（默认 `70%`）且未暂停/未失败时异步单次触发精准下集预热；事件通道活跃时后台 `/media-service/active-playbacks` 自动降频为 `60s` 低频对账兜底，未就绪或旧宿主平滑回退 `6s` 轮询兜底。
- **播放与预热前后台资源隔离与热路径加速（v2.4.0）**：
  - 常驻 `daemon` 后台周期刷新 `active-playbacks`（6s）与 `users`（180s）进程内热快照，`/resolve` 热路径零网络等待读取快照并同步本地活动会话视图，大幅压低 `risk_ms` 与 `total_ms` P99；缺失或弱 `device_id` 自动降级为 `client + device_name + ua` 组合指纹参与设备锁与限流；
  - 进程内按 `(UID, SHA1)` 合并并发秒传（Singleflight，零重复写入），实时播放独占高优通道，后台预热按场景（下集/详情/临期续签）可独立启停并受并发与队列上限约束；
  - `playback_history` 按真实播放（4000 条）与预热（1000 条）分池保留，`pickcode_meta` / `sha1_pool` / `lb_affinity` 滚动清理，工作台提供「性能诊断 & 预热 ROI」观测面板（24h/7d 分阶段 P50/P95/P99、回退率、预热转化率与通知 Outbox 队列监控）；
  - 115 账号卡片展示受影响纳管用户与「原地扫码换绑」闭环（同 UID 原子刷新凭据并保留配额/目录/用户映射、自动解除 405 冷却并复检；异 UID 默认拦截防误覆盖，显式确认后安全失效旧目录 ID 与缓存）；
  - 通知 Outbox 升级为小批领取（≤10）+ 逐条发送前租约续期与 `claim_token` fencing 防并发双发；`medinext.db` 权限收紧为 `0600`，自动清理临时导入 `-wal/-shm` 伴生文件，超限 `Content-Length` 显式拒绝并回退 `pass`。
- **原生媒体服务用户同步、会话强踢与防爬风控**：深度对接 Mediary `media-service:read` / `media-service:write`，支持同步观影用户、实时校准活跃会话、一键强踢下线（下发 WebSocket `Stop` 并吊销会话票据 12 小时，同步失效该设备与无 `device_id` 共享直链缓存）、到期自动停用账号、UA 黑白名单防爬及 **NextEmby `config.db` 一键迁移**。
- **媒体用户批量邀请与存量邀请管理（v2.5.0）**：工作台新增「**媒体邀请**」标签页，支持批量生成（`1~50` 条）全部或指定媒体库邀请链接、预设/自定义有效期、外网访问域名读取与自定义保存、一键复制全部链接与导出 `.txt`、存量邀请状态筛选（有效/已过期/已使用/已撤销）及单条/批量撤销；内置「插件作用域优先 + 同源宿主管理员直连兜底」双轨调用，凭据 `0600` 隔离落盘，一次性明文邀请链接永不写入数据库、日志或 `dashboard.json`。
- **并发流主限与模板/用户级预加载细粒度控制（v2.5.2）**：
  - 新建默认配置与默认策略模板切换为「主限同时播放数（默认 `max_streams = 2`）、默认关闭历史登录设备数上限拦截（`enforce_device_limit = false`、`max_devices = 0`）」，并严格向后兼容已有数据库保存的既有配置（不静默篡改老配置）；
  - 策略模板新增「允许预加载（`enable_prewarm`，默认 `true`）」开关，观影用户策略新增「预加载（`prewarm_mode`: 跟随模板 / 开启 / 关闭）」与「同时播放上限（`max_streams_override`，`0 = 跟随模板`）」覆盖项；预加载开关统一作用于详情页/多版本预热、临期续签预热、实时播放下一集预热与 Webhook 进度下一集预热全链路（与全局预热开关取交集，且不受管理员风控豁免影响）。

详细操作请参阅 **[使用说明 (USAGE.md)](USAGE.md)**。

## 构建、测试与打包

```sh
make test && make package
```
