# MediCast 演职员中文化引擎 (v1.0.4)

面向 Mediary（`v3.5.5+` / `v3.5.6`）的三层渐进式演职员简体中文化插件，通过官方授权 HTTP API 对媒体库中的电影与剧集演职员表进行安全、可预览、可回滚的渐进中文化。

> **v1.0.4 大库生产级加固亮点**：
> - **兼容模式双通道 + 彻底根除 `media_type=tv` 单集空转**：在 `Mediary v3.5.6` 下严格禁止对 `/api/plugin/library/items?provider=internal` 发起 `media_type=tv` 查询（避免扫描数十万单集行）；`sync_cast` 改为「新入库优先通道（`/api/plugin/media-cast/pending` 同时覆盖电影与剧集根条目）+ 存量电影精确 `start` 游标通道」双轨并行；单片搜剧走待补队列并附温和 Issue #10 说明。
> - **大库防循环写入与防数据库膨胀**：已写入影片永久跳过不再 7 天后重复覆盖，`skipped` 冷却 30 天；`dry_run` 试跑绝不推进游标；新增 `ui_reset_progress`（重置游标 / 补扫未译角色影片 L3）且 100% 保留词典与快照；`cast_backups` 不再冗余存 `updated_cast_json`、列表查询零加载大 JSON 并自动保留最新 1000 条快照。
> - **全系推理大模型兼容 + 脏译名清洗 + 单调词典缓存**：自动剥离 `<think>...</think>` 思考块；HTTP 400/422 同时降级剥离 `response_format` 与 `temperature`；L3 严禁括号附带英文原名并自动清洗双语括号、拒绝残留拉丁词；L1 查询支持单轮时间预算截断且不污染 `miss` 缓存；重复预览命中指纹缓存且词典任意增删改均单调递增 `person_dict_rev` 实时失效。
> - **工作台体验收口**：草稿实时高亮未保存徽章、权限/禁用告警横幅、跨 Tab 同步回滚状态、捕获阶段无竞态裂图兜底、游标维护面板、`ui_test_ai` 全量草稿代理直测，以及诚实的兼容同步通知/回滚文案。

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
