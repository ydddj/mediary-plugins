# MediCast 演职员中文化引擎 (v1.0.5)

面向 Mediary（`v3.5.5+` / `v3.5.6`）的三层渐进式演职员简体中文化插件，通过官方授权 HTTP API 对媒体库中的电影与剧集演职员表进行安全、可预览、可回滚的渐进中文化。

> **v1.0.5 实盘止损与配置统一亮点**：
> - **严格校验 `PUT` 返回体 `saved` / `builtin` + 自动熔断止损**：写回接口显式解析宿主 JSON 响应，遇 `saved: false` 或 `builtin: true`（如 `Mediary v3.5.6` 对已同步存量条目的内置保护）绝不误报成功、不标 `written`、立即清理预备份、不标已回滚；后台批处理命中拦截自动熔断冻结游标，彻底杜绝空烧 AI 配额。
> - **`dry_run` 迁至宿主 `settings_schema` 单一真相源**：与 `MediWash` 对齐，在插件卡片「配置 → 仅预览模式（干跑）」统一开关定时任务干跑，工作台改为只读状态横幅与徽标并保留手动一次性试跑/写入按钮。
> - **`/media-cast/pending` 游标翻页**：支持 `(after_at, after_id)` 自动翻页拉取（最多 5 页 / 1,000 条），消除 200 条截断。
> - **安全提示增强**：回滚确认弹窗显式提醒宿主 `media_people` 全局跨片共享影响；`translate_biography` 开关增补大库高 Token 消耗醒目警示。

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
