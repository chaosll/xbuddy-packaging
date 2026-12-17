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
| `generate_release_notes` | `true` | 正式发版时处理更新日志（仅 `xbuddy` 品牌在 `mode=prod` 且 `upload_oss=true` 时调用 AI 自动生成并追加到 `bkms-doc` `main` 分支；其他品牌不自动生成、不推文档，仅复用 `bkms-doc` 中 `xbuddy` 同版本日志，无则跳过） |
| `breaking_update` | `false` | 是否为破坏性更新（主更新源清单始终写入 `breakingUpdate`，默认 `false`；开启后写入 `true`，客户端更新确认弹窗会提示用户升级前备份数据） |

## 更新日志并发生成与失败补跑

当 `mode=prod` 且 `upload_oss=true` 时：

- **`xbuddy` 品牌**（需 `generate_release_notes=true`）：`generate_release_notes` 与 `build` 并发执行，拉取 `xbuddy` 完整历史与 `bkms-doc` `main` 分支；若 `bkms-doc/docs/guide/08-版本/xbuddy客户端.md` 已包含当前版本则直接复用，否则按上个版本到本次的提交调用 AI 生成品牌中立的更新日志。待 `upload_oss` 全绿且 `bkms-doc` 尚未包含当前版本时，`sync_bkms_doc` 会将更新日志追加并直推至 `bkms-doc` 的 `main` 分支。
- **其他品牌**：不调用 AI、不校验 AI 配置、不执行 `sync_bkms_doc`，仅浅拉取 `bkms-doc` `main` 分支查找 `xbuddy客户端.md` 中同版本更新日志；命中则写入该品牌自己的更新清单，未命中（或未配置 `YUNXIAO_BKMS_DOC_REPO_URL`）则直接跳过。
- `upload_oss` 会将取得的纯文本更新日志写入主更新源清单 `stable[-mac].yml`（同时在同目录镜像一份 `nightly[-mac].yml` 以兼容旧版客户端自动升级；未配置 `UPDATE_FEED_URL` 的品牌会跳过主更新源清单上传）；即便 `generate_release_notes` 失败，`upload_oss` 仍会继续发布安装包，不阻塞发版。
- 飞书通知在更新日志成功或跳过时保持静默（不额外输出更新文案）；仅当 `generate_release_notes` 或 `sync_bkms_doc` 失败时附带告警。
- 失败补跑：发布目录产物（`desktop-release-*`）与日志产物（`desktop-release-notes`）均保留 **3 天**，可直接在对应 Actions 运行页点击 **Re-run failed jobs**，跳过重新打包，单独补跑更新日志生成/获取、`upload_oss --resume` 补刷清单与 `bkms-doc` 推送。

## Settings → Secrets and variables → Actions 配置清单

### Variables

| 名称 | 必填条件 | 说明 |
| --- | --- | --- |
| `YUNXIAO_XBUDDY_REPO_URL` | 必填 | 云效 `xbuddy` 仓库 HTTPS 地址 |
| `YUNXIAO_HARNESS_REPO_URL` | 必填 | 云效 `xbuddy-harness` 仓库 HTTPS 地址 |
| `YUNXIAO_BKMS_DOC_REPO_URL` | `xbuddy` 启用 `generate_release_notes` 时必填（其他品牌可选） | 云效 `bkms-doc` 文档仓 HTTPS 地址（同步目标固定为 `main` 分支；其他品牌未配置时跳过复用同版本日志） |
| `RELEASE_NOTES_AI_BASE_URL` | `xbuddy` 启用 `generate_release_notes` 时必填 | OpenAI 兼容接口 Base URL（如 `https://host/v1` 或完整 `/chat/completions` 地址） |
| `RELEASE_NOTES_AI_MODEL` | `xbuddy` 启用 `generate_release_notes` 时必填 | 生成更新日志所使用的模型名称 |
| `MACOS_SIGNING_IDENTITY` | macOS 签名时必填 | Developer ID Application 证书名称 |
| `MACOS_TEAM_ID` | macOS 签名时必填 | Apple Team ID |
| `ALIYUN_OSS_BUCKET` | `upload_oss=true` 时必填 | 阿里云 OSS Bucket 名称 |
| `ALIYUN_OSS_REGION` | `upload_oss=true` 时必填 | OSS 地域 ID（如 `cn-shenzhen`） |
| `ALIYUN_OSS_ENDPOINT` | 可选 | 自定义 Endpoint（如传输加速域名） |
| `ALIYUN_OSS_PREFIX` | 可选 | 对象路径前缀（映射根目录时留空） |

### Secrets

| 名称 | 必填条件 | 说明 |
| --- | --- | --- |
| `YUNXIAO_GIT_TOKEN` | 必填 | 云效个人访问令牌（按 `oauth2` 认证）：需具备 `xbuddy`、`xbuddy-harness` 读取权限；启用 `generate_release_notes` 时还需具备 `bkms-doc` `main` 分支读写与推送权限 |
| `RELEASE_NOTES_AI_API_KEY` | `xbuddy` 启用 `generate_release_notes` 时必填 | 调用更新日志生成 AI 接口的 API Key |
| `MACOS_P12_BASE64` | macOS 签名时必填 | Developer ID Application `.p12` 证书标准 Base64 编码 |
| `MACOS_P12_PASSWORD` | macOS 签名时必填 | `.p12` 证书导出密码 |
| `MACOS_APPLE_ID` | macOS 签名时必填 | Apple 公证账号 |
| `MACOS_APPLE_APP_SPECIFIC_PASSWORD` | macOS 签名时必填 | Apple App 专用密码 |
| `ALIYUN_OSS_ACCESS_KEY_ID` | `upload_oss=true` 时必填 | 阿里云 RAM AccessKey ID |
| `ALIYUN_OSS_ACCESS_KEY_SECRET` | `upload_oss=true` 时必填 | 阿里云 RAM AccessKey Secret |
| `FEISHU_WEBHOOK_URL` | `upload_oss=true` 时必填 | 飞书自定义机器人 Webhook 地址 |
