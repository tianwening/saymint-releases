# SayMint

SayMint 官方安装包与版本更新记录。源码保持私有，本仓库仅托管公开发布产物；应用内更新无需 GitHub 账号。

## 最新版本

**v1.0.25** · 2027-01-02

### 下载

- [macOS（Apple Silicon） v1.0.25](https://github.com/tianwening/saymint-releases/releases/download/v1.0.25/SayMint-1.0.25-arm64.dmg)
- [macOS（Intel） v1.0.25](https://github.com/tianwening/saymint-releases/releases/download/v1.0.25/SayMint-1.0.25-x64.dmg)
- [Windows（安装程序） v1.0.25](https://github.com/tianwening/saymint-releases/releases/download/v1.0.25/SayMint-1.0.25-x64-setup.exe)
- [Windows（MSI） v1.0.25](https://github.com/tianwening/saymint-releases/releases/download/v1.0.25/SayMint-1.0.25-x64.msi)
- [Android（arm64） v1.0.25](https://github.com/tianwening/saymint-releases/releases/download/v1.0.25/SayMint-1.0.25-android.apk)
- [SHA-256 校验值](https://github.com/tianwening/saymint-releases/releases/download/v1.0.25/SHA256SUMS.txt)

### Homebrew 安装（macOS）

```bash
brew tap tianwening/saymint
brew trust tianwening/saymint
brew install --cask saymint
```

Homebrew 会按电脑芯片自动选择 Apple 芯片版或 Intel 版安装包。安装包为自签名且未经 Apple 公证，首次打开如提示「无法验证开发者」，请在「系统设置 → 隐私与安全性」中点「仍要打开」。

### Scoop 安装（Windows）

```powershell
scoop bucket add tianwening/saymint
scoop install saymint
```

Scoop 会把 SayMint 装进自己的目录并创建 `saymint` 命令，升级用 `scoop update saymint`。Windows 安装包未签名，首次运行可能提示未知发布者，选择「仍要运行」即可。用 Scoop 安装后，应用内自动更新不会改动 Scoop 管理的文件，请统一用 `scoop update saymint` 升级。

### 本次更新

本次更新平台 macOS、Windows、Android

- Android 端现已打通完整的应用内更新流程：每 12 小时后台自动检查新版本（有更新时发出系统通知，同一版本不重复打扰），设置页直接显示「下载并安装」与下载进度条，流式校验 APK 大小、SHA-256、包名与版本号后拉起安装，并支持在授予「允许安装未知应用」权限返回后自动继续更新。
- 更新界面、通知与安装结果提示全部补齐中英文文案，并将常见安装失败（取消、签名冲突、空间不足、系统拦截等）转换为清晰提示。
- 修复在 Codex 中听写时多次提示「输入位置已变化，完整文字已复制」、文字没有自动写进输入框的问题。
- 修复讯飞、千问、豆包在线渠道在服务端提前返回终态后，已有识别结果被弹出「仅有部分文字，请手动选择」的问题。

### 各平台下载
- [macOS（Apple Silicon） v1.0.25](https://github.com/tianwening/saymint-releases/releases/download/v1.0.25/SayMint-1.0.25-arm64.dmg)
- [macOS（Intel） v1.0.25](https://github.com/tianwening/saymint-releases/releases/download/v1.0.25/SayMint-1.0.25-x64.dmg)
- [Windows（安装程序） v1.0.25](https://github.com/tianwening/saymint-releases/releases/download/v1.0.25/SayMint-1.0.25-x64-setup.exe)
- [Windows（MSI） v1.0.25](https://github.com/tianwening/saymint-releases/releases/download/v1.0.25/SayMint-1.0.25-x64.msi)
- [Android（arm64） v1.0.25](https://github.com/tianwening/saymint-releases/releases/download/v1.0.25/SayMint-1.0.25-android.apk)

macOS 安装包未公证，Windows 安装包未签名；首次安装时系统可能提示确认。

## 历史版本

- [v1.0.24](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.24) · 2027-01-02
- [v1.0.23](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.23) · 2027-01-02
- [v1.0.22](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.22) · 2027-01-01
- [v1.0.21](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.21) · 2027-01-01
- [v1.0.20](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.20) · 2027-01-01
- [v1.0.19](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.19) · 2027-01-01
- [v1.0.18](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.18) · 2027-01-01
- [v1.0.17](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.17) · 2027-01-01
- [v1.0.16](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.16) · 2027-01-01
- [r2t2-runtime](https://github.com/tianwening/saymint-releases/releases/tag/r2t2-runtime) · 2026-12-31
- [v1.0.14](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.14) · 2026-12-29
- [sherpa-runtime](https://github.com/tianwening/saymint-releases/releases/tag/sherpa-runtime) · 2026-12-29
- [v1.0.13](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.13) · 2026-12-28
- [v1.0.12](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.12) · 2026-12-24
- [v1.0.11](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.11) · 2026-12-24
- [v1.0.10](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.10) · 2026-12-22
- [v1.0.9](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.9) · 2026-12-22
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
