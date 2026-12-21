# SayMint

SayMint 官方安装包与版本更新记录。源码保持私有，本仓库仅托管公开发布产物；应用内更新无需 GitHub 账号。

## 最新版本

**v1.0.3** · 2026-12-21

### 下载

- [macOS（Apple Silicon） v1.0.3](https://github.com/tianwening/saymint-releases/releases/download/v1.0.3/SayMint-1.0.3-arm64.dmg)
- [macOS（Intel） v1.0.3](https://github.com/tianwening/saymint-releases/releases/download/v1.0.3/SayMint-1.0.3-x64.dmg)
- [Windows（安装程序） v1.0.3](https://github.com/tianwening/saymint-releases/releases/download/v1.0.3/SayMint-1.0.3-x64-setup.exe)
- [Windows（MSI） v1.0.3](https://github.com/tianwening/saymint-releases/releases/download/v1.0.3/SayMint-1.0.3-x64.msi)
- [Android（arm64） v1.0.3](https://github.com/tianwening/saymint-releases/releases/download/v1.0.3/SayMint-1.0.3-android.apk)
- [SHA-256 校验值](https://github.com/tianwening/saymint-releases/releases/download/v1.0.3/SHA256SUMS.txt)

### Homebrew 安装（macOS）

```bash
brew tap tianwening/saymint
brew trust tianwening/saymint
brew install --cask saymint
```

Homebrew 会按电脑芯片自动选择 Apple 芯片版或 Intel 版安装包。安装包为自签名且未经 Apple 公证，首次打开如提示「无法验证开发者」，请在「系统设置 → 隐私与安全性」中点「仍要打开」。

### 本次更新

本次更新平台 macOS、Windows、Android

- 官网「更新记录」现在逐条列出每个版本的实际更新内容，不再只显示「macOS、Windows 更新」。最新到近 5 个版本都能看到条目。
- 每个版本上方标注本次更新的平台，例如「更新平台：macOS、Windows」。
- 英文页保留原来的平台说明，不展示中文条目。
- macOS 用户可以用 Homebrew 安装 SayMint：`brew tap tianwening/saymint && brew install --cask saymint`。
- 官网 macOS 安装步骤和常见问题里都写明 Homebrew 安装方式，并说明会按芯片自动选择安装包。
- 公开仓库 `tianwening/saymint-releases` 的 README 增加 Homebrew 安装小节，以后每次发版由发布脚本自动写入。
- macOS 上 DeepSeek Harness 等 Electron 壳应用现在可以正常听写上屏，悬浮窗也会贴近输入框。
- 官网「更新记录」改为可折叠卡片：每条版本默认只显示版本号、日期和更新平台，点击展开查看该版本完整更新条目。最新版本默认展开，其余折叠。
- macOS 安装步骤里的 Homebrew 命令改为终端风格代码块，带复制按钮，一键复制安装命令。

### 各平台下载
- [macOS（Apple Silicon） v1.0.3](https://github.com/tianwening/saymint-releases/releases/download/v1.0.3/SayMint-1.0.3-arm64.dmg)
- [macOS（Intel） v1.0.3](https://github.com/tianwening/saymint-releases/releases/download/v1.0.3/SayMint-1.0.3-x64.dmg)
- [Windows（安装程序） v1.0.3](https://github.com/tianwening/saymint-releases/releases/download/v1.0.3/SayMint-1.0.3-x64-setup.exe)
- [Windows（MSI） v1.0.3](https://github.com/tianwening/saymint-releases/releases/download/v1.0.3/SayMint-1.0.3-x64.msi)
- [Android（arm64） v1.0.3](https://github.com/tianwening/saymint-releases/releases/download/v1.0.3/SayMint-1.0.3-android.apk)

macOS 安装包未公证，Windows 安装包未签名；首次安装时系统可能提示确认。

## 历史版本

- [v1.0.2](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.2) · 2026-12-21
- [v1.0.1](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.1) · 2026-12-21
- [v1.0.0](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.0) · 2026-12-20
- [v1.14.22](https://github.com/tianwening/saymint-releases/releases/tag/v1.14.22) · 2026-12-19
- [v1.14.21](https://github.com/tianwening/saymint-releases/releases/tag/v1.14.21) · 2026-12-17
- [v1.14.19](https://github.com/tianwening/saymint-releases/releases/tag/v1.14.19) · 2026-12-17
- [asr-models](https://github.com/tianwening/saymint-releases/releases/tag/asr-models) · 2026-12-17
