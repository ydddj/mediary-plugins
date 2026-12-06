# MediCast 演职员中文化引擎 (v1.1.0)

面向 Mediary（`v3.5.7+` 全量原生闭环，向下兼容 `v3.5.5` / `v3.5.6`）的三层渐进式演职员简体中文化插件，通过官方 `/api/plugin/*` 授权 HTTP API 对媒体库中的全部电影与剧集演职员表进行无损、可预览、可回滚的渐进中文化。

> **v1.1.0 里程碑亮点（全面接入 Mediary v3.5.7 官方 `/api/plugin/*` 全量原生闭环）**：
> - **彻底告别 `/api/media-service/*` 401，零新增权限（6 项 `requested_scopes` 不变）**：
>   - 媒体库枚举主路径切换为 `GET /api/plugin/library/libraries`，真实展示全部媒体库名称、条目数与 `metadata_source`，`local_only` 库硬性禁用跳过；
>   - 现网演职员读取主路径切换为 `GET /api/plugin/media-cast/:id`（`cast_source = "host_cast"`），完整保留库内已有中文演员名、本地 NFO 导演/制片人成员、头像与简介，实现真正无损增量写入（`can_apply == has_changes`）与原样回滚；
>   - 全量存量电影与剧集统一走 `GET /api/plugin/library/items?provider=internal&item_type=movie|series`（严格不传冲突的 `media_type=tv`），原生解锁全库 2 万+ 存量剧集根条目搜索与双游标渐进调度；
>   - 配合 `v3.5.7` 的 `PUT /api/plugin/media-cast/:id?force=true` 真正支持非 `local_only` 存量条目覆盖写，同时保留 `saved: false / builtin: true` 严格校验、批处理自动熔断止损与旧版 `v3.5.5/v3.5.6` 404 优雅降级兼容模式。
> - **升级即生效**：`KV_LIB_PROBE_CACHE` 纳入插件版本号与 Schema 校验，升级至 `v1.1.0` 后立即重探 `/api/plugin/library/libraries` 自动切换至全量原生模式。
> - **L3 角色精译剧情语境注入**：按需拉取 `GET /api/search/tmdb/details` 中文 `overview`（360 字截断），精准译出国产新剧拼音角色名（如 `Tang Jinze → 唐晋责`、`Yang Jingya → 杨静雅`）。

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
