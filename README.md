# SayMint

SayMint 官方安装包与版本更新记录。源码保持私有，本仓库仅托管公开发布产物；应用内更新无需 GitHub 账号。

## 最新版本

**v1.0.9** · 2026-12-22

### 下载

- [macOS（Apple Silicon） v1.0.9](https://github.com/tianwening/saymint-releases/releases/download/v1.0.9/SayMint-1.0.9-arm64.dmg)
- [macOS（Intel） v1.0.9](https://github.com/tianwening/saymint-releases/releases/download/v1.0.9/SayMint-1.0.9-x64.dmg)
- [Windows（安装程序） v1.0.8](https://github.com/tianwening/saymint-releases/releases/download/v1.0.8/SayMint-1.0.8-x64-setup.exe)
- [Windows（MSI） v1.0.8](https://github.com/tianwening/saymint-releases/releases/download/v1.0.8/SayMint-1.0.8-x64.msi)
- [Android（arm64） v1.0.8](https://github.com/tianwening/saymint-releases/releases/download/v1.0.8/SayMint-1.0.8-android.apk)
- [SHA-256 校验值](https://github.com/tianwening/saymint-releases/releases/download/v1.0.9/SHA256SUMS.txt)

### Homebrew 安装（macOS）

```bash
brew tap tianwening/saymint
brew trust tianwening/saymint
brew install --cask saymint
```

Homebrew 会按电脑芯片自动选择 Apple 芯片版或 Intel 版安装包。安装包为自签名且未经 Apple 公证，首次打开如提示「无法验证开发者」，请在「系统设置 → 隐私与安全性」中点「仍要打开」。

### 本次更新

本次更新平台 macOS

- macOS 与 Android 的包固定在本机打，托管 runner 不再构建这两个平台；托管全平台 `Release` 工作流已下线，推送 `main` 不再触发任何构建，`[release]` 提交标记也不再有构建入口。
- Windows 优先由 GitHub Actions 托管 runner 打包；托管额度不可用时改走 Windows 电脑的自托管 runner。
- 新增 `docs/release-workflow.md` 作为发布流程唯一入口，写清打包分工、路径选择、节奏上限与日常发版步骤。
- 加固 macOS 上 Electron 壳应用（如 Antigravity）的辅助功能焦点增强路径：为兜底路径补回元素进程归属校验，并新增单测防止增强路径再次失效。

### 各平台下载
- [macOS（Apple Silicon） v1.0.9](https://github.com/tianwening/saymint-releases/releases/download/v1.0.9/SayMint-1.0.9-arm64.dmg)
- [macOS（Intel） v1.0.9](https://github.com/tianwening/saymint-releases/releases/download/v1.0.9/SayMint-1.0.9-x64.dmg)
- [Windows（安装程序） v1.0.8](https://github.com/tianwening/saymint-releases/releases/download/v1.0.8/SayMint-1.0.8-x64-setup.exe)
- [Windows（MSI） v1.0.8](https://github.com/tianwening/saymint-releases/releases/download/v1.0.8/SayMint-1.0.8-x64.msi)
- [Android（arm64） v1.0.8](https://github.com/tianwening/saymint-releases/releases/download/v1.0.8/SayMint-1.0.8-android.apk)

macOS 安装包未公证，Windows 安装包未签名；首次安装时系统可能提示确认。

## 历史版本

- [v1.0.8](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.8) · 2026-12-22
- [v1.0.7](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.7) · 2026-12-22
- [v1.0.6](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.6) · 2026-12-22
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
