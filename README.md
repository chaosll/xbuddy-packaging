# XBuddy Desktop Packaging

用于通过 GitHub Actions 从阿里云云效（Codeup）拉取 `xbuddy` 业务仓与 `xbuddy-harness` 引擎仓，完成桌面端（macOS arm64 / Windows x64）构建、macOS 签名公证、阿里云 OSS 发布与飞书通知。

本仓库零账号硬编码，可直接整体推送至其他 GitHub 私有仓库并按下方清单配置 Variables / Secrets 后启用。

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

## Settings → Secrets and variables → Actions 配置清单

### Variables

| 名称 | 必填条件 | 说明 |
| --- | --- | --- |
| `YUNXIAO_XBUDDY_REPO_URL` | 必填 | 云效 `xbuddy` 仓库 HTTPS 地址 |
| `YUNXIAO_HARNESS_REPO_URL` | 必填 | 云效 `xbuddy-harness` 仓库 HTTPS 地址 |
| `MACOS_SIGNING_IDENTITY` | macOS 签名时必填 | Developer ID Application 证书名称 |
| `MACOS_TEAM_ID` | macOS 签名时必填 | Apple Team ID |
| `ALIYUN_OSS_BUCKET` | `upload_oss=true` 时必填 | 阿里云 OSS Bucket 名称 |
| `ALIYUN_OSS_REGION` | `upload_oss=true` 时必填 | OSS 地域 ID（如 `cn-shenzhen`） |
| `ALIYUN_OSS_ENDPOINT` | 可选 | 自定义 Endpoint（如传输加速域名） |
| `ALIYUN_OSS_PREFIX` | 可选 | 对象路径前缀（映射根目录时留空） |

### Secrets

| 名称 | 必填条件 | 说明 |
| --- | --- | --- |
| `YUNXIAO_GIT_TOKEN` | 必填 | 对上述两个云效仓库有代码读取权限的个人访问令牌（按 `oauth2` 认证） |
| `MACOS_P12_BASE64` | macOS 签名时必填 | Developer ID Application `.p12` 证书标准 Base64 编码 |
| `MACOS_P12_PASSWORD` | macOS 签名时必填 | `.p12` 证书导出密码 |
| `MACOS_APPLE_ID` | macOS 签名时必填 | Apple 公证账号 |
| `MACOS_APPLE_APP_SPECIFIC_PASSWORD` | macOS 签名时必填 | Apple App 专用密码 |
| `ALIYUN_OSS_ACCESS_KEY_ID` | `upload_oss=true` 时必填 | 阿里云 RAM AccessKey ID |
| `ALIYUN_OSS_ACCESS_KEY_SECRET` | `upload_oss=true` 时必填 | 阿里云 RAM AccessKey Secret |
| `FEISHU_WEBHOOK_URL` | `upload_oss=true` 时必填 | 飞书自定义机器人 Webhook 地址 |
