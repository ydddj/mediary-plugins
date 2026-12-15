# MediCast 演职员中文化引擎 (v1.3.0)

面向 Mediary `v3.5.7+` 原生闭环的三层渐进式演职员简体中文化插件，通过官方 `/api/plugin/*` 授权 HTTP API 对媒体库中的全部电影与剧集演职员表进行无损、可预览、可回滚的渐进中文化。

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
