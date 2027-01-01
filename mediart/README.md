# MediArt 多源艺术图引擎 (`mediart` v1.0.6)

Mediary 内置媒体库多源海报与艺术图优选引擎（最低宿主版本 `v3.7.3`）。

## 核心特性

- **双艺术图真源（Fanart.tv v3 + 可选 TMDB Images API）**：
  - 电影直查 Fanart.tv `/v3/movies/{tmdb_id}`；剧集通过宿主 `GET /api/plugin/tmdb/external-ids/tv/:id` 反查 `tvdb_id`（永久 SQLite 缓存 + 7 天负缓存），再查 `/v3/tv/{tvdb_id}`。
  - 可选配置个人 TMDB API Key 或 Read Access Token 补齐冷门/华语/无字海报；未配置时自动静默降级为纯 Fanart.tv 源。
- **4 档预设策略 + 自定义规则链**：
  - `clean_fanart`（纯净极简 · 默认推荐）
  - `zh_first`（中文优先）
  - `textless_art`（无字质感）
  - `anime_native`（动漫原味）
  - `custom`（自定义来源 × 语言 × 点赞/宽度门槛规则链）
- **四类艺术图独立开关 & 按媒体库分流**：
  - 支持 `poster`（海报）、`backdrop`（背景图）、`logo`（透明 ClearLogo）、`textless_poster`（无字海报），默认开启 `poster` + `logo`。
  - 支持按媒体库独立开关、独立绑定预设与作用图类型，默认自动跳过 `local_only` 库。
- **原图快照回滚 & 锁图防回刷守护**：
  - 写入前自动归档替换前原图到 `data/snapshots/`（默认 500 MB / 500 条 FIFO 配额，严格防路径穿越），支持一键回滚。
  - 手动选图自动锁定，定时任务绝不覆盖已锁条目；可选开启「防回刷守护」巡检恢复被宿主重置的艺术图。
- **安全与宿主契约**：
  - 100% 走宿主 `/api/plugin/*` API，绝不直写 `/strm` 或宿主 SQLite。
  - 严格网络代理隔离：默认 100% 直连，绝不隐式继承宿主机代理环境变量，仅当工作台显式填写代理地址时生效。
  - 严格校验图片格式（JPEG/PNG/WebP/GIF magic bytes）与体积（`<= 10 MB`）。
  - 抗风控节流与限流保护：后台批量补图支持按真实外网刮削影片数随机批间歇息、单请求 ±25% 随机抖动、统一 `User-Agent`，以及 HTTP `429`/`503` + `Retry-After` 智能指数退避与连续 3 次限流自动暂停保断点。
  - 接入宿主通知模板与卡片规范（100% 合法 HTTPS `image_url`、`<= 512` UTF-8 字节分页、全链路凭据脱敏）。

## 构建与测试

```bash
make test
make package
timeout 120 python3 tests/workflows.py ./plugin
```

## 宿主接口兼容说明

- `POST /api/plugin/library/items/:id/artwork` 上传逻辑集中封装在 `src/host.rs` 的 `upload_item_artwork` 方法中（默认 `multipart/form-data`，字段 `kind` 与 `file`，`kind` 枚举 `poster`/`backdrop`/`logo`/`textless_poster`）。若宿主正式文档有字段名微调，可在单一结构体常量处即时对齐。
