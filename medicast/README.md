# MediCast 演职员中文化引擎 (v1.5.0)

面向 Mediary `v3.5.7+` 原生闭环的三层渐进式演职员简体中文化插件，通过官方 `/api/plugin/*` 授权 HTTP API 对媒体库中的全部电影与剧集演职员表进行无损、可预览、可回滚的渐进中文化。

> **v1.5.0 亮点（全量流水线提速 2.5x~4x + 通知定时汇总降频与单卡防刷屏）**：
> - **进程内 HTTP 连接池复用**：内置线程安全 `ureq::Agent` LRU 连接池（上限 16），覆盖 L2 Wikidata、L2.5 豆瓣与 L3 AI 全部外网请求路径，消除重复建连与 TLS 握手开销。
> - **跨片 L2 聚合 + 有界并发流水线**：候选片 4 路只读演职员预拉取、跨片去重聚合 L2 Wikidata 一次批量查询、L1 TMDB 人物 6 路有界并发与批内共享缓存、L3 AI 2~3 路有界并发（全局速率门控 + 月度/日度预算线程安全校验 + 并行剧情/维基佐证），主线程串行提交 SQLite 与宿主 `PUT` 保持原子快照安全；单轮批上限放宽至 `1..=200`（新装默认 `20`），工作台首屏宿主代理探测增加 120s TTL 缓存。
> - **通知定时汇总降频与单卡封顶**：新增 SQLite 持久化汇总缓冲表 `notify_digest_buffer`（跨重启不丢失、仅发送成功后按 `max_id` 精准清理、失败保留并退避），支持 `digest`（`2h`/`6h`/`12h`/`daily`，默认 `6h`）/ `per_run` / `alerts_only` 三模式与可配置夜间免打扰（默认 `23:00–08:00`，跨午夜兼容、出窗自动合并补发，异常告警即时穿透）；汇总卡片按企微 `<= 512` UTF-8 字节动态裁切 Top 5 代表片目严格封顶 1 条消息，工作台新增「立即发摘要」主动推送入口。

> **v1.4.1 亮点（适配 Mediary v3.6.13 64 位负数合成 ID 写回 + 历史冷却自动解除）**：
> - **放开超 32 位负数合成 ID 整片拦截**：移除 `v1.4.0` 的超 `i32` 静态预检阻断，保留单条演职员 `tmdb_id <= 0` 保护跳过红线；同片其余正数 `tmdb_id` 演职员恢复正常三层翻译，并连同原样保留的 64 位负数合成 ID 演职员一起安全 `PUT` 写回宿主。
> - **启动幂等自动解除历史「合成ID跳过」冷却**：启动时在单事务内一次性精准清理 `v1.4.0` 写入的 `合成ID跳过` 30 天冷却与对应 `media_scan_index` 状态（已写回条目严格保留 `written` 状态及统计，仅清零 `cooldown_until`；不影响其他正常跳过或失败冷却条目），历史受阻影片立即可重新入队翻译。

> **v1.4.0 亮点（现网 P0/P1 全量收口 + 性能/Token 优化 + UI v2.0 极简重构）**：
> - **现网稳定性全量收口**：解耦增量扫描 `skipped` 30 天冷却与 `missing_zh_count` 彻底消除游标活锁与已汉化数据覆写清零；新增超 `i32` 负数合成演员 ID 预检防 `PUT 422` 死循环；全端点熔断/预算熔断批内早退 + 失败退避防饿死；补全草稿端点 URL 绑定校验、非 `sk-` 密钥脱敏、禁用 3xx 重定向防 SSRF、阿里云元数据 IP 拦截、RFC4180 CSV 解析与繁转简高危误伤映射清理。
> - **提速与省 Token 优化**：L3 Prompt 按切片动态裁剪（仅按需附带 `overview` 与过滤后的维基参考，显著节省输入 Token）；调整为先批量 L2 Wikidata 再串行 L1 TMDB；消除 SQLite N+1 与冗余写盘，补齐 4 个组合索引与定期过期清理/`incremental_vacuum`；Pending 队列懒拉取与多媒体库轮转防饿死。
> - **UI v2.0 全量封装与极简界面**：去重 4 处冗余配置（宿主 `notify` 开关成为通知唯一真源），采用卡片级 `<details>` 收起高频以外运维/策略/预算/代理设置，聚合顶部告警 Callout，修复弹窗 `Escape` 优先顺序与 Toast 层级，新增零依赖 `tests/ui_smoke.mjs` 运行时冒烟门禁。

> **v1.3.4 亮点（GLIBC 门禁 + 模块化拆分 + L3 月度预算护栏 / 词典冲突导入锁定 / 增量巡检队列）**：
> - **L3 月度预算护栏与按批限速**：支持配置月度 Token 上限（`llm_monthly_token_limit`）、月度预估费用上限（`llm_monthly_cost_limit_usd` 与可配置输入/输出每百万 Token 单价）及按批调用间隔（`llm_batch_interval_ms`）；SQLite 按自然月累计真实/保守估算消耗，超限时安全降级跳过 L3 不阻塞 L1/L2 与词典命中，并发送当月去重预警通知。
> - **人物词典人工锁定与冲突导入导出**：支持单条/批量一键切换人工锁定（`locked = true` 严禁被 L1/L2/L3 自动覆盖）；批量导入支持冲突预检与三种策略（`skip` / `overwrite_unlocked` / `force_overwrite`）及严格大小与格式校验。
> - **增量巡检队列**：新增「增量巡检 / 全量扫描」切换，通过 `media_scan_index` 快照与水位索引优先将新入库或仍缺中文译名的影片入队，保留手动全量重扫入口与跳过/入队统计。
> - **基座加固**：默认采用 `rust:1.86-bookworm` 容器构建与 `GLIBC <= 2.36` 门禁校验，将 `translator` 与核心测试模块化拆分，零编译告警。

> **v1.3.2 亮点（通知封面/图标预签名 URL 防泄露安全加固）**：
> - **云存储预签名 URL 双重拦截**：在 `GET /settings` 提取宿主通知图标与 `POST /plugin/notifications` 最终发信前，统一通过 `sanitize_https_image_url`（含百分号解码防绕过）拦截 S3 SigV4/SigV2、Azure SAS、OSS/COS/GCS/OBS/七牛等含临时签名/凭证参数的预签名图片链接，并安全回退至官方默认 HTTPS 封面；普通公开图片携带的无害展示参数（如 `?w=780&v=2`、`?format=webp&quality=80`）原样放行。
>

> **v1.3.1 亮点（移动端全页面深度适配 + 端点一键「读取模型」）**：
> - **移动端全页面深度适配**：全面修复 360px~430px 手机视口下端点操作栏溢出、顶栏导航裁切、超长模型名/URL 折行、5 卡 KPI 孤立残行与全部 4 张业务表格卡片化展示（`.mc-card-table` + `data-label`），全页零横向溢出。
> - **端点编辑新增「读取模型」按钮**：新增 `ui_fetch_ai_models` 接口与模型快速选择器（Liquid Glass Portal 自定义下拉，≥10 项自动模糊搜索），支持 OpenAI `/v1/models`、自建 Ollama 免鉴权 `/v1/models` 与 `/api/tags` 自动回退、私网直连豁免代理、SSRF 防护与严格按端点 ID 隔离的密钥回退。
>
> **v1.3.0 亮点（Ollama 全链路 + 多端点负载均衡与熔断 + 功能与性能全面升级）**：
> - **自建 Ollama 全链路兼容**：支持空 API Key（不发空 `Authorization` 头）、Base URL 智能补全 `/v1/chat/completions`、放行回环与 RFC1918 私网且自动跳过宿主代理直连（严拦截云元数据地址）、端点级思考强度控制（`reasoning_effort`: `inherit`/`none`/`low`/`medium`/`high`，Ollama 预设默认 `none` 禁用思考，遇 400/422 自动剥离降级）、思考模型 `<think>` / `reasoning_content` 兼容、HTTP 200 空串/非 JSON 自动剥离 `response_format` 重试、`max_tokens = 1024` 与端点级超时（Ollama 默认 120s）。
> - **多翻译接口 + 负载均衡 + 故障托底**：支持同时配置多个 OpenAI / Ollama / 自定义端点，提供 `failover` / `round_robin` / `weighted` / `health_first` 四种调度策略、跨进程 SQLite 熔断器（`healthy`/`open`/`half_open`）与按端点 `max_batch_size` 自动切片，旧版 v1.2.4 单端点配置自动零破坏迁移。
> - **高优功能与性能补齐**：通用非角色词跳过名单（`Self`/`Himself`/`Uncredited`/`Archive Footage`/`Voice`）、人物词典 JSON/CSV 导出、回滚快照搜索/库筛选与变更对比预览、日志后端筛选分页、全量进度重置入口、预览搜索进度状态徽标、宿主写入熔断与 AI 全端点熔断 6 小时防刷屏告警通知。

## 核心特性

1. **三层渐进中文化引擎（数据落插件自有 `data/medicast.db`）**
   - **L1 免费精准层**：通过宿主代理读取 TMDB 人物 `also_known_as` 中文别名，优先简体并用内置纯 Rust 繁转简表转为大陆简体中文；命中结果写入全局 `person_dict`，同一演员跨全库所有影片永久复用、只查一次。
   - **L2 公开译名层（可开关）**：对 L1 未命中的正数 TMDB 人物，严格按 TMDB Person ID 属性 `P4985` 批量精准反查 Wikidata 中文标签（严禁仅凭英文名模糊匹配），复用宿主代理。
   - **L3 AI 精译层（OpenAI 兼容接口，可开关）**：整片批量 JSON 打包翻译长尾演员名与上下文角色名（如 `Doctor Cotter → 科特医生`），可选开启演员简介翻译（默认关闭），内置每日调用配额与每轮批大小限流保护。
2. **数据安全与防覆盖红线**
   - 强制跳过 `metadata_source == "local_only"` 媒体库；
   - 严禁修改 `tmdb_id <= 0`（负数合成 ID）演员；
   - 已有简体中文字符的演员名/角色名默认跳过，不乱改已有中文；
   - 写回时原样保留 `profile_path`、`birthday`、`place_of_birth`、`biography`、`order`，严防丢失头像；
   - 每次写入前自动保存完整原始快照至 `cast_backups`，支持工作台一键回滚原值。
3. **五区液态玻璃工作台**
   - 总览与调度、单片试译预览（Dry-Run 对比）、人物中文词典（检索/手动纠偏锁定/导入/清空未锁定缓存）、引擎与策略配置、历史与回滚（集成宿主通知模板引擎与测试通知）。

## 申请的宿主权限（`requested_scopes`）

- `media-cast:write`
- `media-service:read`
- `media-library:read`
- `catalog:read`
- `settings:read`
- `notifications:send`
