# MediCast 演职员中文化引擎 (v1.2.1)

面向 Mediary（`v3.5.7+` 全量原生闭环，向下兼容 `v3.5.5` / `v3.5.6`）的三层渐进式演职员简体中文化插件，通过官方 `/api/plugin/*` 授权 HTTP API 对媒体库中的全部电影与剧集演职员表进行无损、可预览、可回滚的渐进中文化。

> **v1.2.1 亮点（根治冷启动 45s 超时 + UTF-8 年份安全扫描 + 豆瓣影视类型白名单）**：
> - **纯外文角色跳过无意义 `zhwiki` 串行等待**：仅当 L3 待译角色中存在华语拼音角色且豆瓣未全部解决时才触发 `Wikidata → zhwiki`，欧美片（如《酷儿》）直接跳过 `zhwiki` 立刻省下 8~15s 耗时。
> - **单片预览 40s 分层时间预算与紧超时**：`ui_preview_item` 强制注入 40s 总预算（预留 5s 缓冲，严防撞宿主 45s 强杀）；L1 串行上限 12s（超时自动把剩余演员转交 L2/豆瓣/L3 批量层且不写负缓存）；收紧单次外部冷查超时（L1/TMDB details/Wikidata 标题/zhwiki/豆瓣均为 6s，Wikidata P4985 批量 8s）；剩余 `<16s` 自动跳过非必需辅助源保底给 L3，L3 HTTP 超时按剩余预算动态限幅 `12..=35s`（后台定时任务仍保留 60s）。
> - **P0 线上热修**：`extract_valid_4digit_year` 改用纯 Unicode 字符扫描提取合法 4 位年份，彻底根治中文副标题字节切片 Panic；豆瓣搜索收紧显式影视类型白名单，拦截 `book`/`music`/`celebrity` 等非影视条目混入。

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
