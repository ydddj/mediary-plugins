# MediCast 演职员中文化引擎 (v1.0.6)

面向 Mediary（`v3.5.5+` / `v3.5.6`）的三层渐进式演职员简体中文化插件，通过官方授权 HTTP API 对媒体库中的电影与剧集演职员表进行安全、可预览、可回滚的渐进中文化。

> **v1.0.6 亮点（L3 角色精译剧情简介上下文注入）**：
> - **按需拉取 TMDB 中文剧情简介（`overview`）**：仅在启用 L3 且存在待译角色名时调用 `GET /api/search/tmdb/details?id=<tmdb_id>&media_type=<movie|tv>`（安全逐层解包 `data -> details -> root`、合并空白并按 Unicode 字符安全截断至 360 字；未开 L3 或无待译角色零额外请求，任意失败静默降级不阻断翻译）。
> - **根治国产新剧拼音角色名与海外新片盲猜幻觉**：自动将中文 `overview` 与补全后的 `original_title` 注入 L3 请求上下文，并在 System Prompt 明确约束优先严格采用剧情简介中的准确中文角色名（如 `Tang Jinze → 唐晋责`、`Yang Jingya → 杨静雅`），严禁生造同音字或附带双语括号。
> - **延续 v1.0.5 全部止损与配置统一能力**：`PUT` `saved: false / builtin: true` 严格校验与批处理自动熔断止损、`dry_run` 归宿插件卡片 `settings_schema` 单一真相源、`pending` `(after_at, after_id)` 游标翻页、回滚跨片共享警示。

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
