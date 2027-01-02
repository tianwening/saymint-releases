# SayMint

SayMint 官方安装包与版本更新记录。源码保持私有，本仓库仅托管公开发布产物；应用内更新无需 GitHub 账号。

## 最新版本

**v1.0.26** · 2027-01-02

### 下载

- [macOS（Apple Silicon） v1.0.26](https://github.com/tianwening/saymint-releases/releases/download/v1.0.26/SayMint-1.0.26-arm64.dmg)
- [macOS（Intel） v1.0.26](https://github.com/tianwening/saymint-releases/releases/download/v1.0.26/SayMint-1.0.26-x64.dmg)
- [Windows（安装程序） v1.0.26](https://github.com/tianwening/saymint-releases/releases/download/v1.0.26/SayMint-1.0.26-x64-setup.exe)
- [Windows（MSI） v1.0.26](https://github.com/tianwening/saymint-releases/releases/download/v1.0.26/SayMint-1.0.26-x64.msi)
- [Android（arm64） v1.0.26](https://github.com/tianwening/saymint-releases/releases/download/v1.0.26/SayMint-1.0.26-android.apk)
- [SHA-256 校验值](https://github.com/tianwening/saymint-releases/releases/download/v1.0.26/SHA256SUMS.txt)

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

- 公开下载页减少两份用于构建校验的中间清单。
- 修复边说边出字时文字变长后，悬浮窗顶栏（渠道图标、波形点、状态文字和计时）被窗口上沿裁掉、与下方应用文字重叠的问题；文字最多显示 4 行最新内容，顶栏始终完整可见。
- 修复 macOS 下使用中文输入法开启「边说边上屏」听写时，识别渠道回改前文仍频繁弹出「输入位置已变化，完整文字已复制」、甚至清空输入框草稿的问题（讯飞、豆包、千问、百度、微信及离线渠道共用）。
- 提高流式替换稳定性：macOS 优先选中待替换的旧草稿范围并单次粘贴覆盖，不再连发异步退格键与 `Cmd+V` 抢跑；选区不可写时先等退格确认完成再粘贴。
- 粘贴确认超时后短时复核文字是否已落位，避免慢一帧即判为焦点中断。

### 各平台下载
- [macOS（Apple Silicon） v1.0.26](https://github.com/tianwening/saymint-releases/releases/download/v1.0.26/SayMint-1.0.26-arm64.dmg)
- [macOS（Intel） v1.0.26](https://github.com/tianwening/saymint-releases/releases/download/v1.0.26/SayMint-1.0.26-x64.dmg)
- [Windows（安装程序） v1.0.26](https://github.com/tianwening/saymint-releases/releases/download/v1.0.26/SayMint-1.0.26-x64-setup.exe)
- [Windows（MSI） v1.0.26](https://github.com/tianwening/saymint-releases/releases/download/v1.0.26/SayMint-1.0.26-x64.msi)
- [Android（arm64） v1.0.26](https://github.com/tianwening/saymint-releases/releases/download/v1.0.26/SayMint-1.0.26-android.apk)

macOS 安装包未公证，Windows 安装包未签名；首次安装时系统可能提示确认。

## 历史版本

- [v1.0.25](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.25) · 2027-01-02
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
