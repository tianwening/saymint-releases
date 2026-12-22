# SayMint

SayMint 官方安装包与版本更新记录。源码保持私有，本仓库仅托管公开发布产物；应用内更新无需 GitHub 账号。

## 最新版本

**v1.0.7** · 2026-12-22

### 下载

- [macOS（Apple Silicon） v1.0.7](https://github.com/tianwening/saymint-releases/releases/download/v1.0.7/SayMint-1.0.7-arm64.dmg)
- [macOS（Intel） v1.0.7](https://github.com/tianwening/saymint-releases/releases/download/v1.0.7/SayMint-1.0.7-x64.dmg)
- [Windows（安装程序） v1.0.7](https://github.com/tianwening/saymint-releases/releases/download/v1.0.7/SayMint-1.0.7-x64-setup.exe)
- [Windows（MSI） v1.0.7](https://github.com/tianwening/saymint-releases/releases/download/v1.0.7/SayMint-1.0.7-x64.msi)
- [Android（arm64） v1.0.6](https://github.com/tianwening/saymint-releases/releases/download/v1.0.6/SayMint-1.0.6-android.apk)
- [SHA-256 校验值](https://github.com/tianwening/saymint-releases/releases/download/v1.0.7/SHA256SUMS.txt)

### Homebrew 安装（macOS）

```bash
brew tap tianwening/saymint
brew trust tianwening/saymint
brew install --cask saymint
```

Homebrew 会按电脑芯片自动选择 Apple 芯片版或 Intel 版安装包。安装包为自签名且未经 Apple 公证，首次打开如提示「无法验证开发者」，请在「系统设置 → 隐私与安全性」中点「仍要打开」。

### 本次更新

本次更新平台 macOS、Windows

- macOS 正式版改用同一张自签名证书签名，更新后辅助功能与麦克风权限不再丢失
- 从早期 ad-hoc 版本升级到这一版的用户需要重新授权一次（系统按应用身份记录权限，换身份即换记录）
- 证书私钥只保存在本机受控目录与仓库 Secrets，不随安装包分发；出包前找不到签名身份就直接报错，不再静默退回 ad-hoc 签名
- 修复自托管 Mac 发布前置检查意外退出，使正式出包能继续执行；`stage=check` 只验工具链，不再要求尚未导入的证书。
- 自托管与托管工作流都显式指定临时签名钥匙串，出包时按同一把钥匙串校验签名身份，不依赖钥匙串搜索列表顺序。
- 官网「安装包是否经过系统签名？」补上固定证书、更新保留权限与旧版升级需重新授权一次的说明。

### 各平台下载
- [macOS（Apple Silicon） v1.0.7](https://github.com/tianwening/saymint-releases/releases/download/v1.0.7/SayMint-1.0.7-arm64.dmg)
- [macOS（Intel） v1.0.7](https://github.com/tianwening/saymint-releases/releases/download/v1.0.7/SayMint-1.0.7-x64.dmg)
- [Windows（安装程序） v1.0.7](https://github.com/tianwening/saymint-releases/releases/download/v1.0.7/SayMint-1.0.7-x64-setup.exe)
- [Windows（MSI） v1.0.7](https://github.com/tianwening/saymint-releases/releases/download/v1.0.7/SayMint-1.0.7-x64.msi)
- [Android（arm64） v1.0.6](https://github.com/tianwening/saymint-releases/releases/download/v1.0.6/SayMint-1.0.6-android.apk)

macOS 安装包未公证，Windows 安装包未签名；首次安装时系统可能提示确认。

## 历史版本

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
