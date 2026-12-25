# XBuddy Desktop Packaging

用于通过 GitHub Actions 从阿里云云效（Codeup）拉取 `xbuddy` 业务仓与 `xbuddy-harness` 引擎仓，完成桌面端（macOS arm64 / Windows x64）构建、macOS 签名公证、更新日志并发生成与同步、阿里云 OSS 发布与飞书通知。

本仓库零账号硬编码，可直接整体推送至其他 GitHub 私有仓库并按下方清单配置 Variables / Secrets 后启用。

构建运行环境：各 Job 统一使用 Node.js `^24.22.3`；Windows 构建机（`windows-latest`）自动安装 `.NET 10.0.x SDK` 以编译 CUA 原生组件；macOS 构建机（`macos-26`）通过临时 `DSH_DESKTOP_MACOS_ENV_FILE` 统一完成主应用与 `<productName> Computer Use.app` 签名与公证。

## 手动触发参数（Actions → Build Desktop）

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `platform` | `all` | 构建平台：`all`、`macos` 或 `windows` |
| `brand` | `xbuddy` | 品牌目录名（对应 `brand/<brand>/brand.json`） |
| `mode` | `prod` | 构建环境（对应 `brand/<brand>/.env.<mode>`） |
| `xbuddy_ref` | `main` | XBuddy 业务仓分支、标签或完整提交哈希 |
| `engine_ref` | `main` | DSH 引擎仓分支、标签或完整提交哈希 |
| `macos_signed` | `true` | macOS 是否打签名与公证包（关闭时跳过证书与公证检查） |
| `windows_signed` | `false` | Windows 是否打签名包（当前托管 Runner 仅支持无签名，勾选会前置拦截提示） |
| `upload_oss` | `true` | 是否上传安装包与更新清单到阿里云 OSS |
| `generate_release_notes` | `true` | 处理更新日志（开启 `upload_oss` 时生效：`prod` 全品牌及 `dev`/`test` 均基于上个 `v*` 标签到当前提交并合并 DSH 上游更新日志自动生成；仅 `xbuddy`+`prod` 同步至 `bkms-doc` `main` 分支，其他品牌 `prod` 同版本优先复用 `bkms-doc`） |
| `breaking_update` | `false` | 是否为破坏性更新（主更新源清单始终写入 `breakingUpdate`，默认 `false`；开启后写入 `true`，客户端更新确认弹窗会提示用户升级前备份数据） |
| `release_notes_base_ref` | 空 | 更新日志基准提交或标签（可选；留空时自动取上个 `v*` 标签共同祖先或历史版本首次提交） |
| `auto_bump_version` | `true` | `prod` 正式发版时自动递增 `package.json` 末位版本号（若 `HEAD` 已有同名 `v*` 标签或为纯升版提交则自动跳过；填写 `release_version` 时以指定值为准） |
| `release_version` | 空 | 手动指定 `prod` 目标版本号（如 `0.4.0`，优先级高于 `auto_bump_version`；留空则按自动升版策略处理） |

## 更新日志、自动升版打标与失败补跑

当 `upload_oss=true` 时：

- **自动升版与单 Tag 策略**（仅 `mode=prod`）：`validate` 阶段先计算目标版本号（`release_version` > `auto_bump_version` 末位 `+1`；若 `HEAD` 已定版则自动跳过）并锁定 `xbuddy` 的 `base_sha` 与 `xbuddy-harness` 的 `engine_base_sha`，各构建 Job 按锁定提交编译。待 `upload_oss` 全绿后，`sync_release` 将 `package.json` 升版提交推回目标分支（`xbuddy_ref` 为 `main` 时顺手同步 `dev` 分支版本号，且不降级更高版本）；仅 `xbuddy` 品牌会打并推送 `v<version>` 标签（同名同提交幂等跳过，同名不同提交跳过不覆盖并告警），同时联动给 `xbuddy-harness` 的本次构建提交打同版本号 `v<version>` 标签（若该提交已存在任意 `v<x>.<y>.<z>` 发版标签说明引擎未更新则自动跳过，忽略上游 `dsh-v*` 标签；同名不同提交同样跳过不覆盖并告警）。
- **更新日志并发生成**（需 `generate_release_notes=true`）：`generate_release_notes` 与 `build` 并发执行，拉取 `xbuddy` 完整历史与所有 `v*` 标签（基准优先级：`release_notes_base_ref` > `merge-base(上个 v* 标签, HEAD)` > 历史版本首次生效提交 > 最近 30 条），若 `engines.dsh` 升级还会自动拉取 `deepseek-ai/deepseek-harness` GitHub Releases 中文更新说明并结合桌面端禁用模块清单裁剪。
  - **`xbuddy` 品牌 `prod`**：若 `bkms-doc` 已包含当前版本则直接复用，否则调 AI 生成并在 `upload_oss` 全绿后由 `sync_bkms_doc` 推送至 `bkms-doc` `main` 分支。
  - **其他品牌 `prod`**：`bkms-doc` 已有同版本则复用，否则独立调 AI 生成并仅写入该品牌自己的 OSS 更新清单（不写 `bkms-doc`、不打标签）。
  - **`dev` / `test` 环境**：跳过文档查重（传 `--force`），基于上个 `v*` 标签分叉点到当前提交生成日志并写入对应环境 OSS 更新清单（不写 `bkms-doc`、不打标签、不改 `package.json`）。
- `upload_oss` 会将取得的纯文本更新日志写入主更新源清单 `stable[-mac].yml`（同时在同目录镜像一份 `nightly[-mac].yml` 以兼容旧版客户端自动升级；未配置 `UPDATE_FEED_URL` 的品牌会跳过主更新源清单上传）；即便 `generate_release_notes` 失败，`upload_oss` 仍会继续发布安装包，不阻塞发版。
- 飞书通知精简为状态汇总与各平台安装包直链（不再展示 `主更新渠道` 和更新日志正文）；仅当 `generate_release_notes`、`sync_bkms_doc` 或 `sync_release` 失败时附带 1 行告警。
- 失败补跑：发布目录产物（`desktop-release-*`）与日志产物（`desktop-release-notes`）均保留 **3 天**，可直接在对应 Actions 运行页点击 **Re-run failed jobs**，跳过重新打包，单独补跑更新日志生成/获取、`upload_oss --resume` 补刷清单、`bkms-doc` 推送与版本号/标签同步。

## Settings → Secrets and variables → Actions 配置清单

### Variables

| 名称 | 必填条件 | 说明 |
| --- | --- | --- |
| `YUNXIAO_XBUDDY_REPO_URL` | 必填 | 云效 `xbuddy` 仓库 HTTPS 地址 |
| `YUNXIAO_HARNESS_REPO_URL` | 必填 | 云效 `xbuddy-harness` 仓库 HTTPS 地址 |
| `YUNXIAO_BKMS_DOC_REPO_URL` | `xbuddy` 正式版启用 `generate_release_notes` 时必填（其他品牌或非 `prod` 可选） | 云效 `bkms-doc` 文档仓 HTTPS 地址（同步目标固定为 `main` 分支；有配置时其他品牌与非 `prod` 可用于复用同版本日志或提取风格范例） |
| `RELEASE_NOTES_AI_BASE_URL` | `upload_oss=true` 且 `generate_release_notes=true` 时必填 | OpenAI 兼容接口 Base URL（如 `https://host/v1` 或完整 `/chat/completions` 地址） |
| `RELEASE_NOTES_AI_MODEL` | `upload_oss=true` 且 `generate_release_notes=true` 时必填 | 生成更新日志所使用的模型名称 |
| `MACOS_SIGNING_IDENTITY` | macOS 签名时必填 | Developer ID Application 证书名称 |
| `MACOS_TEAM_ID` | macOS 签名时必填 | Apple Team ID |
| `ALIYUN_OSS_BUCKET` | `upload_oss=true` 时必填 | 阿里云 OSS Bucket 名称 |
| `ALIYUN_OSS_REGION` | `upload_oss=true` 时必填 | OSS 地域 ID（如 `cn-shenzhen`） |
| `ALIYUN_OSS_ENDPOINT` | 可选 | 自定义 Endpoint（如传输加速域名） |
| `ALIYUN_OSS_PREFIX` | 可选 | 对象路径前缀（映射根目录时留空） |

### Secrets

| 名称 | 必填条件 | 说明 |
| --- | --- | --- |
| `YUNXIAO_GIT_TOKEN` | 必填 | 云效个人访问令牌（按 `oauth2` 认证）：需具备 `xbuddy-harness` 读取及（`prod` 自动打标时）标签推送权限；`prod` 自动升版打标还需具备 `xbuddy` 目标分支（如 `main`）、`dev` 分支及标签读写推送权限；`xbuddy` 正式版启用 `generate_release_notes` 时还需具备 `bkms-doc` `main` 分支读写与推送权限 |
| `RELEASE_NOTES_AI_API_KEY` | `upload_oss=true` 且 `generate_release_notes=true` 时必填 | 调用更新日志生成 AI 接口的 API Key |
| `MACOS_P12_BASE64` | macOS 签名时必填 | Developer ID Application `.p12` 证书标准 Base64 编码 |
| `MACOS_P12_PASSWORD` | macOS 签名时必填 | `.p12` 证书导出密码 |
| `MACOS_APPLE_ID` | macOS 签名时必填 | Apple 公证账号 |
| `MACOS_APPLE_APP_SPECIFIC_PASSWORD` | macOS 签名时必填 | Apple App 专用密码 |
| `ALIYUN_OSS_ACCESS_KEY_ID` | `upload_oss=true` 时必填 | 阿里云 RAM AccessKey ID |
| `ALIYUN_OSS_ACCESS_KEY_SECRET` | `upload_oss=true` 时必填 | 阿里云 RAM AccessKey Secret |
| `FEISHU_WEBHOOK_URL` | `upload_oss=true` 时必填 | 飞书自定义机器人 Webhook 地址 |
