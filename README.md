# SayMint

SayMint 官方安装包与版本更新记录。源码保持私有，本仓库仅托管公开发布产物；应用内更新无需 GitHub 账号。

## 最新版本

**v1.0.11** · 2026-12-24

### 下载

- [macOS（Apple Silicon） v1.0.11](https://github.com/tianwening/saymint-releases/releases/download/v1.0.11/SayMint-1.0.11-arm64.dmg)
- [macOS（Intel） v1.0.11](https://github.com/tianwening/saymint-releases/releases/download/v1.0.11/SayMint-1.0.11-x64.dmg)
- [Windows（安装程序） v1.0.11](https://github.com/tianwening/saymint-releases/releases/download/v1.0.11/SayMint-1.0.11-x64-setup.exe)
- [Windows（MSI） v1.0.11](https://github.com/tianwening/saymint-releases/releases/download/v1.0.11/SayMint-1.0.11-x64.msi)
- [Android（arm64） v1.0.11](https://github.com/tianwening/saymint-releases/releases/download/v1.0.11/SayMint-1.0.11-android.apk)
- [SHA-256 校验值](https://github.com/tianwening/saymint-releases/releases/download/v1.0.11/SHA256SUMS.txt)

### Homebrew 安装（macOS）

```bash
brew tap tianwening/saymint
brew trust tianwening/saymint
brew install --cask saymint
```

Homebrew 会按电脑芯片自动选择 Apple 芯片版或 Intel 版安装包。安装包为自签名且未经 Apple 公证，首次打开如提示「无法验证开发者」，请在「系统设置 → 隐私与安全性」中点「仍要打开」。

### 本次更新

本次更新平台 macOS、Windows、Android

- 修复 Windows 下把右 Alt（含右 Ctrl 等扩展修饰键）设为说话或点按快捷键时，短按或取消重放被错误注入成左 Alt，导致 Alt 状态卡住、误触菜单或与其他软件快捷键冲突的问题。
- 修复 Windows 下微信等 Qt 自绘输入框无法识别为文本输入目标（说话结果只进剪贴板、不上屏），以及悬浮窗跟随定位飘到会话标题栏附近的问题。
- 修复 Windows 下 Zed 等完全不提供无障碍接口的自绘编辑器识别不到输入框、说话结果只进剪贴板的问题。
- 修复在完全拿不到插入符/输入框坐标的应用（如 Zed 等无无障碍接口的自绘应用）里，语音悬浮窗位置不稳定的问题：改为通用兜底，统一固定在所在屏幕底部居中。
- 修复 macOS 上发布作业因 Python 解释器探测测试失败而无法出包的问题：发版流水线恢复可用。
- 桩测试只把测试自己控制的目录放进 PATH，并补一个只含 `bash`/`sh` 的目录，

### 各平台下载
- [macOS（Apple Silicon） v1.0.11](https://github.com/tianwening/saymint-releases/releases/download/v1.0.11/SayMint-1.0.11-arm64.dmg)
- [macOS（Intel） v1.0.11](https://github.com/tianwening/saymint-releases/releases/download/v1.0.11/SayMint-1.0.11-x64.dmg)
- [Windows（安装程序） v1.0.11](https://github.com/tianwening/saymint-releases/releases/download/v1.0.11/SayMint-1.0.11-x64-setup.exe)
- [Windows（MSI） v1.0.11](https://github.com/tianwening/saymint-releases/releases/download/v1.0.11/SayMint-1.0.11-x64.msi)
- [Android（arm64） v1.0.11](https://github.com/tianwening/saymint-releases/releases/download/v1.0.11/SayMint-1.0.11-android.apk)

macOS 安装包未公证，Windows 安装包未签名；首次安装时系统可能提示确认。

## 历史版本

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
- [v1.14.19](https://github.com/tianwening/saymint-releases/releases/tag/v1.14.19) · 2026-12-17
- [asr-models](https://github.com/tianwening/saymint-releases/releases/tag/asr-models) · 2026-12-17
