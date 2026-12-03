# MediPlug 使用说明 (v1.1.4)

## 1. 安装与首次配置（适配 Mediary v3.5.0+）

1. 将打包产物 `dist/mediplug-1.1.4-linux-amd64.tar.gz` 在 Mediary「**插件 → 插件中心**」上传安装（或通过 `ydddj/mediary-plugins` 索引源一键安装与热更新）。
2. 在「**已安装**」页点击 **MediPlug** 卡片的「**配置**」：
   - 勾选授予 `plugins:read`、`settings:read`、`notifications:send` 权限；
   - 开启「**启用插件**」（自动拉起本地 `http://127.0.0.1:18119/catalog.json` 常驻转换服务，停用时 3 秒内自动回收退出）并保存。
3. 打开 **MediPlug「工作台」**：
   - 首次使用时，前往 Mediary「**设置 → 安全**」复制 **管理员 API Token**，粘贴到 MediPlug 工作台顶部提示框或「**全局设置与记录**」页保存，即可解锁 `/api/plugin-store/sources` 增删管理能力。

## 2. 工作台五大功能页

1. **宿主插件源管理**：
   - 可视化列出 Mediary 当前所有已注册插件源（含内置受保护的 `official` 官方源、第三方直连 `catalog.json` 源及 MediPlug 本地/Gist 桥接源）；
   - 支持一键 **添加标准 `catalog.json` 源**、**启用 / 停用**、**编辑地址** 与 **删除**，操作后即刻在原生「插件中心」生效（适配 v3.5.0 第三方源数量上限与公网 HTTPS 源策略）。
2. **GitHub 仓库桥接（无 `catalog.json` 仓库自动转换）**：
   - 针对只发布 `.tar.gz` Release 资产、未编写 `catalog.json` 的第三方 GitHub 仓库，直接输入 `https://github.com/owner/repo` 点击「**解析并接入插件中心**」；
   - MediPlug 会自动拉取 Release 资产、校验包内 `plugin.json`（自动同步 `id`、`version`、`min_mediary_version`、`requested_scopes -> permissions` 及扩展能力标识）与 64 位小写 `sha256`，结合宿主官方源自动标记命名空间冲突并展示版本/权限一致性核验结果，写入本地 `http://127.0.0.1:18119/catalog.json` 并自动注册进宿主 `/api/plugin-store/sources`（若宿主限制公网 HTTPS 源且已配置含 `gist` 权限的 GitHub Token，将自动发布至公开 Gist 完成注册）；
   - 支持选择「合并入统一桥接源」或「注册为独立插件源（`/catalog/<id>.json`）」，定时巡检到新 Release 后宿主「插件中心」会自动亮起「**可更新**」按钮。
3. **插件中心聚合预览与一键更新**：
   - 实时读取宿主 `GET /api/plugin-store` 与已安装插件元数据，展示插件扩展能力徽章（`playback_hook (+/prefetch)`、`resource_search`、`interactive_view`、`site_adapter`、`ui` 等）、宿主兼容状态与 `conflicts` 命名空间冲突详情，支持单卡点击「**一键安装 / 热升级**」或在顶部一键「**预览待更新 / 一键更新全部（含自我更新）**」。
   - 当更新命中 `MediPlug` 自身时，会通过独立后台进程 `self-update-worker` 零死锁完成宿主校验替换，当前工作台安全释放，数秒后点击刷新即可加载新版本。
4. **包校验与索引生成（对齐 Mediary v3.5.0 强校验规范）**：
   - 选择本地构建的 `*-linux-amd64.tar.gz` / `*-linux-arm64.tar.gz` 包，自动按宿主 v3.5.0 标准核验：
     - 根目录直接包含 `plugin.json` 与 `0755` 权限可执行文件 `plugin`；
     - 严禁包含 `config.json` 或 `data/` 运行态目录，禁止符号链接越界；
     - 解压后体积 `<= 250 MB`；
     - `requested_scopes` 仅允许 Mediary v3.5.0 权威 32 项合法 scope（含 `dashboard:read`、`downloads:create`、`media-migration:write`、`media-cast:write`、`cookiecloud:read`、`downloader:read`、`downloads:write`、`sites:write`、`sites:adapt`、`filters:write`、`logs:read`）；
     - `playback_hook`：须同时声明常驻 `runtime`；`transport="unix"` 时不得填写 `endpoint` 且 `socket` 必须位于插件 `data/` 目录内相对非符号链接路径；`transport="http"` 时须填写不含凭据的本机回环 `endpoint` 且不得填写 `socket`；`path` 与 `timeout_ms` 合法；
     - `resource_search`：须同时声明 `action_runtime`，`source_id <= -2`，`action` / `transfer_action` 有效，`timeout_seconds` 在 `1 ~ 300` 秒合法范围内；
     - `interactive_view`：须同时声明 `action_runtime`，合法 `action` / `search_action`，`fields` 为非空数组且每项 `key` 合法无重复；
     - `site_adapter`：须同时声明 `action_runtime`、`sites:adapt` 权限、合法动作名，且 `timeout_seconds` 在 `1 ~ 120` 秒内；
     - `external_actions`：非空时须同时声明 `action_runtime` 与合法无重动作名；
     - `ui_dir` / `ui.dir` / `ui.entry`：`ui_dir` 与 `ui.dir` 须指向同一安全相对非隐藏/非 `data/`/非根目录，`ui.entry` 须为 `.html` 或 `.htm` 文件；
     - 自动检测官方源插件 ID 命名空间冲突，并展示包内 `version`/`requested_scopes` 同索引 `version`/`permissions` 一致性核验结果。
   - 自动展示检测到的扩展能力徽章与兼容说明，计算精确字节数 `size` 与 `sha256`，支持将多个插件合并导出标准 `catalog.json`，或一键挂载到本地桥接源测试安装。
5. **全局设置与记录**：
   - 配置管理员 API Token、本地 HTTP 监听端口（默认 `127.0.0.1:18119`）、GitHub Token（防匿名 60 次/小时限流，勾选 `gist` 可启用公网 HTTPS 自动桥接）、HTTP/SOCKS 代理、GitHub 下载加速镜像前缀（如 `https://ghfast.top/`）；
   - 配置「**自动更新策略（含 MediPlug 自我更新）**」：开关定时自动更新（默认已启用，每 4 小时自动检查并更新，前提是已配置管理员 API Token；可按需手动关闭）、自我更新开关、仅更新已启用插件、官方/第三方源筛选、排除插件 ID 名单、失败冷却分钟数与通知开关，以及配置导入导出与操作日志查询。
