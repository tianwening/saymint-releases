# SayMint

SayMint 官方安装包与版本更新记录。源码保持私有，本仓库仅托管公开发布产物；应用内更新无需 GitHub 账号。

## 最新版本

**v1.0.6** · 2026-12-22

### 下载

- [macOS（Apple Silicon） v1.0.6](https://github.com/tianwening/saymint-releases/releases/download/v1.0.6/SayMint-1.0.6-arm64.dmg)
- [macOS（Intel） v1.0.6](https://github.com/tianwening/saymint-releases/releases/download/v1.0.6/SayMint-1.0.6-x64.dmg)
- [Windows（安装程序） v1.0.6](https://github.com/tianwening/saymint-releases/releases/download/v1.0.6/SayMint-1.0.6-x64-setup.exe)
- [Windows（MSI） v1.0.6](https://github.com/tianwening/saymint-releases/releases/download/v1.0.6/SayMint-1.0.6-x64.msi)
- [Android（arm64） v1.0.6](https://github.com/tianwening/saymint-releases/releases/download/v1.0.6/SayMint-1.0.6-android.apk)
- [SHA-256 校验值](https://github.com/tianwening/saymint-releases/releases/download/v1.0.6/SHA256SUMS.txt)

### Homebrew 安装（macOS）

```bash
brew tap tianwening/saymint
brew trust tianwening/saymint
brew install --cask saymint
```

Homebrew 会按电脑芯片自动选择 Apple 芯片版或 Intel 版安装包。安装包为自签名且未经 Apple 公证，首次打开如提示「无法验证开发者」，请在「系统设置 → 隐私与安全性」中点「仍要打开」。

### 本次更新

本次更新平台 macOS、Windows、Android

- 修复部分 OpenAI 兼容服务地址被重复拼接 `/v1` 的问题，兼容 Base URL、`/v1/models` 和完整 `/v1/chat/completions` 等粘贴形式。
- 在硅基流动上使用支持关闭思考的千问模型时，连接测试与实际润色请求会自动传入 `enable_thinking: false`，避免默认思考模式拖慢短句请求。
- 连接失败或服务端拒绝时，界面会显示实际请求地址、HTTP 状态码、响应摘录、请求耗时和底层错误原因；日志同样记录这些字段，API Key 始终脱敏。

### 各平台下载
- [macOS（Apple Silicon） v1.0.6](https://github.com/tianwening/saymint-releases/releases/download/v1.0.6/SayMint-1.0.6-arm64.dmg)
- [macOS（Intel） v1.0.6](https://github.com/tianwening/saymint-releases/releases/download/v1.0.6/SayMint-1.0.6-x64.dmg)
- [Windows（安装程序） v1.0.6](https://github.com/tianwening/saymint-releases/releases/download/v1.0.6/SayMint-1.0.6-x64-setup.exe)
- [Windows（MSI） v1.0.6](https://github.com/tianwening/saymint-releases/releases/download/v1.0.6/SayMint-1.0.6-x64.msi)
- [Android（arm64） v1.0.6](https://github.com/tianwening/saymint-releases/releases/download/v1.0.6/SayMint-1.0.6-android.apk)

macOS 安装包未公证，Windows 安装包未签名；首次安装时系统可能提示确认。

## 历史版本

- [v1.0.5](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.5) · 2026-12-22
- [v1.0.4](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.4) · 2026-12-21
- [v1.0.3](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.3) · 2026-12-21
- [v1.0.2](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.2) · 2026-12-21
- [v1.0.1](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.1) · 2026-12-21
- [v1.0.0](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.0) · 2026-12-20
- [v1.14.22](https://github.com/tianwening/saymint-releases/releases/tag/v1.14.22) · 2026-12-19
- [v1.14.21](https://github.com/tianwening/saymint-releases/releases/tag/v1.14.21) · 2026-12-17
- [v1.14.19](https://github.com/tianwening/saymint-releases/releases/tag/v1.14.19) · 2026-12-17
- [asr-models](https://github.com/tianwening/saymint-releases/releases/tag/asr-models) · 2026-12-17
