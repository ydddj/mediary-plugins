# MediCast 演职员中文化引擎 (v1.0.3)

面向 Mediary（`v3.5.5+` / `v3.5.6`）的三层渐进式演职员简体中文化插件，通过官方授权 HTTP API 对媒体库中的电影与剧集演职员表进行安全、可预览、可回滚的渐进中文化。

> **v1.0.3 全面加固亮点**：
> - **宿主相对图片代理 + 裂图兜底**：工作台海报与头像统一经 `./_tmdb/image/{w342|w185}/<file>` 渲染并严格校验文件名防穿越；Mode B2 自动用 `/search/tmdb` 回填内置库空白封面；外部推送通知保持完整 HTTPS 封面图。
> - **兼容模式覆盖写入与角色引导**：`tmdb_credits` 基线已带中文演员名时仍允许「同步覆盖中文演职员」（`can_apply`），未开 L3 时清晰标注英文角色 `需启用L3`。
> - **精确 `start` 游标 + 冷却接续 + 并发锁**：批处理采用 `BEGIN IMMEDIATE` 互斥锁与精确偏移量游标（满批截断不漏扫、冷却空转自动接续存量）。
> - **AI 与缓存加固**：L1/L2 临时网络异常绝不污染 7 天 `miss` 负缓存；AI 成功后才扣配额、400/422 自动降级跳过 `response_format`、15 分钟预览→应用指纹复用、单部 `max_cast_per_item` 上限保留龙套不删减、`probe_libraries` 10 分钟缓存、工作台新增 `ui_test_ai` / 防连点锁 / 二次确认弹窗 / 清空代理 / 行内纠偏锁定 / 移动端短标题。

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
