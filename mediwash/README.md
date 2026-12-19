# MediWash 归档入库与权重洗版引擎 (v3.3.10)

面向 **Mediary v3.5.0+** 的 Rust 115 监控目录自动归档入库与双引擎权重洗版插件（`rusqlite` WAL 瘦身存储 + 纯 `action_runtime` 零常驻进程，零新增权限、零新增第三方依赖）。

在 `medifind`（找片转存进货） → **`mediwash`（监控目录归档入库 + 权重洗版覆盖）** → `medinext`（302 播放负载）三段式全栈媒体流水线中，承担中游核心职责：

- **115 监控目录归档入库（内置权重洗版选项）**：监控 115 待整理目录（电影/剧集/动漫全部混放即可），胜出文件直接调用 Mediary 原生 `POST /api/plugin/open115/files/organize` 一步完成二级分类（`category.yaml`）、字幕跟随与 STRM 入库；命名模板全程实时读取主程序全局电影/剧集重命名模板（`movie_rename_format` / `tv_rename_format`），在 MediWash 显式选好归档目标库 `target_cid` 即可完全脱离宿主转存任务运行（若宿主仍保留转存任务也会继续透传 `task_name` 复用目标目录缓存）；自动保护「蓝光原盘」专区的 `.iso` 文件。
- **全面适配 Mediary v3.5.0+ `{{resourceType}}` 片源类型与 `{{webSource}}` 流媒体平台重命名**：
  - 宿主 115 原生归档与 PT 整理双链路原生注入 **`{{resourceType}}` / `{{resource_type}}`**（14 项词边界标准化：`BDRemux` / `REMUX` / `UHD BluRay` / `BluRay` / `WEB-DL` / `WEBRip` / `BDRip` / `BDISO` / `BDMV` / `MiniBD` / `HDTV` / `HDRip` / `DVDRip` / `DVD`）与 **`{{webSource}}` / `{{web_source}}`**（20 个国际与国内/亚洲流媒体平台缩写：`NF` / `AMZN` / `DSNP` / `ATVP` / `HMAX` / `HULU` / `PMTP` / `PCOK` / `ITUN` / `CR`、`BILI` / `IQ` / `YK` / `TX` / `MGTV` / `BAHA` / `KKTV` / `MYTV` / `VIU` / `FRIDAY`），推荐组合判空写法 `{% if webSource %}.{{webSource}}{% endif %}{% if resourceType %}.{{resourceType}}{% endif %}`。
- **低分落败直移 115 回收站 + 正向证据闭环安全删旧**：对接 `POST /api/plugin/open115/files/delete`（`open115:write`），低分淘汰或已在库内的重复文件可直接移入 115 官方回收站；洗版升级删旧前强制实时核验同 TMDB、剧集显式季集（严格区分 `S00` 与缺失季号）、本次新源 `file_id`/SHA1、`.strm` 到达、ISO 分区隔离与胜出保留集合，并在工作台提供可视化删旧证据确认弹窗。
- **分集持久化执行与恢复台账 + PT 未决回读认领与手工结案（v3.3.0）**：在 `organize` / `move` / `media-downloads/create` 发包前单事务持久化 `submitting` 意图；遇 5xx、超时、断连或进程中断转 `submission_uncertain`，严禁盲目重提写请求，优先通过宿主只读回读自动认领转正，并支持显式人工结案与核实无单解锁。
- **RFC 2104 HMAC-SHA256 签名只读预览与选择性执行（v3.3.0）**：纯标准库实现高熵密钥与常时间 HMAC 校验；只读预览零写盘、零 `-shm`、零宿主写请求，令牌强绑定源身份、目标分类、显式季集、策略指纹与 TTL，执行前原子防重放消费，任何漂移/过期/篡改/重放均 Fail-Closed 且 0 宿主 POST。
- **崩溃安全分页通知队列 `notify_outbox` + 纯只读全量脱敏诊断导出（v3.3.0）**：按 `≤512B` UTF-8 单事务预入队并持 `sending` 租约发包，中断或写库失败统一转 `uncertain`（0 自动重发），支持人工重试、软隐藏 `dismissed` 保留去重与模板关闭 `skipped_disabled`（0 POST）；纯只读导出单管线/全局 BFS 耗时、空扫率、锁单原因、缓存/DB 及通知统计，全量覆盖 URL/IPv6/RFC 7230 认证头/Cookie/Token/代理及转义嵌套凭据脱敏。
- **媒体历史、任务记录与通知队列分栏管理**：工作台独立「历史记录」页面分栏展示「🎬 媒体处理历史」、「⚙️ 任务执行记录」与「🔔 通知队列」，支持按通道、动作与关键词检索、历史重整、撤回与批量删除；宿主卡片「数据」弹窗仅展示干净的媒体历史记录。
- **存量库低负载多版本精洗**：针对数万电影与数十万剧集提供断点续扫，严格限制在同二级分类 + 同版本槽位内比较，仅落盘拟清理与待复核记录（零 `keep` 膨胀），清理前强制二次复核并保留至少 1 个胜出版本。
- **PT 主动搜种洗版**：支持毕业分数线（默认电影 75 / 剧集 65）、站点筛选、免费与排除 H&R 限制、`mr/mp` 季集身份核验，走 `defer_organize=true` 暂缓整理下载与入库核验删旧闭环（原生支持下载拆包选集与整理就绪校验）。
- **Symedia 100 分 & MediaTidy 1000 分（27 槽）双引擎**：参考 Symedia 源码 1:1 兼容 36 项权重字段、逐维度路径黑白名单与版本控制槽位，完整支持 MediaTidy 70% 对数码率评分、27 槽位与 `MuRongYun8` 远程自动订阅（逐跳 SSRF/DNS IP 固定与受控代理保护）及本地 `mr / mp / tmdb_override` 覆盖。

详细操作步骤请参阅 **[使用说明 (USAGE.md)](USAGE.md)**。

## 构建、测试与打包

```sh
make test && make package
python3 tests/workflows.py ./plugin
```
