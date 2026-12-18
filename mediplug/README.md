# MediPlug 插件源管理与 GitHub 桥接引擎 (v1.2.3)

面向 **Mediary v3.5.0+** 的原生 Rust 第三方插件源可视化管理与 GitHub Releases 自动转换桥接插件（`rusqlite` WAL 持久化存储 + 轻量回环 HTTP `catalog.json` 常驻服务 + GitHub Gist 公网 HTTPS 自动托管）。

与 `medifind`（上游找片进货） → `mediwash`（中游归档入库与权重洗版） → `medinext`（下游 302 播放负载与风控）同构开发，补齐 Mediary v3.5.0 多插件源聚合能力的最后一块可视化与自动化拼图：

- **全插件健康与版本漂移总览看板 + 宿主插件源管理**：
  - 顶部 4 卡片总览已安装总数、可更新漂移数、源健康异常数与待处理回执数，并展示紧凑漂移清单与「一键检查更新」入口（在未配管理员 Token 时自动回退 `plugins:read` 比对本地桥接源）；如实披露宿主暂不支持一键版本回滚，引导安全手工回退与版本锁定（Pin）；
  - 免手敲 `curl` 命令，图形化查看、新增、编辑、一键启停与删除 Mediary 已注册的第三方 `catalog.json` 插件源，自动保护内置 `official` 官方源并实时展示命名空间冲突告警（`conflicts`），兼容 v3.5.0 第三方源数量上限与公网 HTTPS 源校验。
- **无 `catalog.json` 的普通 GitHub Release 仓库自动桥接 + Cosign 4 态验签 + 镜像自动测速择优**：
  - 支持读取 Catalog/Release 可选签名产物（`cosign_bundle_url` / `sig_url` / `.bundle` / `.sig` / `SHA256SUMS.sig`），本机存在 `cosign` 时只读执行超时受控的 `cosign verify-blob`，并在插件列表/卡片以四态徽章清晰呈现（`已通过 SHA256 + Cosign 双校验` / `未安装 cosign / 仅 SHA256 校验` / `无签名产物` / `验签失败`），缺少 `cosign` 绝不阻断安装；
  - 内置轻量级「GitHub 镜像自动测速择优」（并发探测候选镜像与直连，严格单次超时与整体预算、持久化结果、失败自动回退直连或次优健康镜像，并支持同步前自动择优）；
  - 用户只需填入任意 `https://github.com/owner/repo`（或 `owner/repo`，支持单插件仓库与多插件合集 Release 仓库），MediPlug 自动解析其 GitHub Releases 资产（`.tar.gz`）、提取 `digest` / `SHA256SUMS` 或流式计算 64 位小写 `sha256` 并核验包内 `plugin.json` 的 `version`/`requested_scopes` 同索引 `version`/`permissions` 一致性，同时自动检测官方源插件 ID 命名空间冲突；
  - 常驻本地轻量服务动态提供标准 `http://127.0.0.1:18119/catalog.json`（及单仓独立源 `/catalog/<id>.json`），并在宿主强制公网 HTTPS 源时自动同步至公开 GitHub Gist 注册，让没有编写 `catalog.json` 的第三方仓库也能直接在原生「**插件中心**」卡片安装与一键热升级。
- **原生「插件中心」聚合预览、签名选择性更新与版本锁定（含零死锁自我更新）**：
  - 工作台实时预览宿主合并后的官方源 + 第三方源插件列表、版本对比、「可更新」状态、插件扩展能力徽章（`playback_hook (+/prefetch)`、`resource_search`、`interactive_view`、`site_adapter`、`ui`、`定时任务` 等）与兼容状态，支持一键调用宿主原生校验安装器（`POST /api/plugin-store/:id/install`）；
  - 内置可配置策略的**插件自动更新与签名选择性执行引擎**（默认开启每 4 小时定时任务 `auto_update`，需已配置管理员 API Token）：
    - **纯只读 HMAC-SHA256 签名预览 + 选择性执行 + 版本锁定 (Pin)**：`ui_auto_update_preview` 严格零落盘只读预览待更新清单并签发 15 分钟有效 HMAC-SHA256 令牌（防篡改、防过期、SQLite `preview_consumed_items` 防重放，并在执行前二次核验实时商店快照）；支持按插件锁定版本 (`Pin`) 与备注，自动更新、预览与选择性执行均跳过已锁定插件；命中 `MediPlug` 自身时严格排在最后通过独立脱离进程 `self-update-worker` 零死锁安全自我更新，并在重启后经 CAS 事务与独占通知租约自动完成状态核销。
    - **安装/更新回执台账（`install_receipts`）+ 安全手工回退指引**：全链路记录手动安装、自动更新、选择更新与自我更新的宿主 `GET /api/plugin-store` 真实回读版本、来源、SHA256 与核验状态（`verified`/`mismatch`/`pending_verify`/`failed`/`scheduled`）；遵循 `Mediary v3.6.2` 宿主契约（无一键版本回滚接口），提供清晰的安全手工回退 4 步指引与一键版本锁定防回升。
    - **持久化分页通知补发队列（`notify_outbox`）+ 单源健康诊断与只读脱敏导出**：多页通知单事务原子预入队固化权威载荷（免疫模板变更），复接有界宿主 DNS、共享批次截止时间与显式 `2xx` 校验；明确非 `2xx`/建连失败走指数退避至 `dead_letter`，`uncertain` 严禁自动重发且绝不阻塞后续页；软隐藏（`dismissed=1`）保留去重键；单源健康诊断（`source_health`）记录连续失败、退避重试、HTTP 状态、耗时与缓存命中，支持纯只读零凭据导出完整脱敏诊断包（覆盖 IPv6 凭据 URL 与 RFC 7230 转义引号认证头）。
- **插件发布者工具箱（对齐 v3.5.0 `.tar.gz` 与 Manifest 扩展强校验器 + `catalog.json` 生成器）**：
  - 严格对齐 Mediary v3.5.0 安装器与扩展强校验规范：根目录 `plugin.json`、`plugin` `0755` 可执行权限、严禁包含 `config.json` 或 `data/`、解压后总大小 `<= 250 MB`、全量 32 项合法 `requested_scopes`（含 `dashboard:read`、`downloads:create` 与 v3.5.0 新增的全部权限）；
  - 强校验 `playback_hook`（须同时声明常驻 `runtime`，`transport=unix` 禁填 `endpoint` 且 `socket` 位于 `data/` 目录内相对非符号链接路径 / `transport=http` 本机回环 `endpoint`）、`resource_search`（须声明 `action_runtime`、`source_id <= -2`）、`interactive_view`（须声明 `action_runtime`、合法 `action`/`search_action` 与 `fields[].key`）、`site_adapter`（须声明 `action_runtime`、`sites:adapt` 权限、合法动作名与 `1~120s` 超时）、`external_actions`（须声明 `action_runtime` 与合法动作名）以及 `ui_dir`/`ui.dir` 一致性与 `ui.entry` `.html/.htm` 边界规则，并结合宿主官方源自动拦截命名空间冲突与展示索引一致性核验结果。

详细操作步骤请参阅 **[使用说明 (USAGE.md)](USAGE.md)**。

## 构建、测试与打包

```sh
make test && make package
python3 tests/workflows.py ./plugin
```
