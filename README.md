# SayMint

SayMint 官方安装包与版本更新记录。源码保持私有，本仓库仅托管公开发布产物；应用内更新无需 GitHub 账号。

## 最新版本

**v1.0.8** · 2026-12-22

### 下载

- [macOS（Apple Silicon） v1.0.8](https://github.com/tianwening/saymint-releases/releases/download/v1.0.8/SayMint-1.0.8-arm64.dmg)
- [macOS（Intel） v1.0.8](https://github.com/tianwening/saymint-releases/releases/download/v1.0.8/SayMint-1.0.8-x64.dmg)
- [Windows（安装程序） v1.0.8](https://github.com/tianwening/saymint-releases/releases/download/v1.0.8/SayMint-1.0.8-x64-setup.exe)
- [Windows（MSI） v1.0.8](https://github.com/tianwening/saymint-releases/releases/download/v1.0.8/SayMint-1.0.8-x64.msi)
- [Android（arm64） v1.0.8](https://github.com/tianwening/saymint-releases/releases/download/v1.0.8/SayMint-1.0.8-android.apk)
- [SHA-256 校验值](https://github.com/tianwening/saymint-releases/releases/download/v1.0.8/SHA256SUMS.txt)

### Homebrew 安装（macOS）

```bash
brew tap tianwening/saymint
brew trust tianwening/saymint
brew install --cask saymint
```

Homebrew 会按电脑芯片自动选择 Apple 芯片版或 Intel 版安装包。安装包为自签名且未经 Apple 公证，首次打开如提示「无法验证开发者」，请在「系统设置 → 隐私与安全性」中点「仍要打开」。

### 本次更新

本次更新平台 macOS、Windows、Android

- 发布节奏加了硬上限：每 30 天最多 8 次正式发布，超限时不启动任何构建，直接把改动攒到下一次发版。
- 严重 bug 需要临时加发时，在发布工作流里勾选「紧急发版」即可放行（脚本层面 `--force` 或 `SAYMINT_RELEASE_FORCE=1`），日志会写明本次是加发。
- macOS 与 Android 的包固定在本机打，托管 runner 不再构建这两个平台；托管全平台 `Release` 工作流已下线，推送 `main` 不再触发任何构建，`[release]` 提交标记也不再有构建入口。
- Windows 优先由 GitHub Actions 托管 runner 打包；托管额度不可用时改走 Windows 电脑的自托管 runner。
- 新增 `docs/release-workflow.md` 作为发布流程唯一入口，写清打包分工、路径选择、节奏上限与日常发版步骤。
- 录音浮窗与候选框只加载自己用得上的少量文案，浮窗首屏 JS 体积减少约 48%，打开更快。
- 设置页、首页、会议、词典等页面的中英文案保持原样，键名与译文一字未改。
- macOS 正式版改用同一张自签名证书签名，更新后辅助功能与麦克风权限不再丢失
- 从早期 ad-hoc 版本升级到这一版的用户需要重新授权一次（系统按应用身份记录权限，换身份即换记录）
- 证书私钥只保存在本机受控目录与仓库 Secrets，不随安装包分发；出包前找不到签名身份就直接报错，不再静默退回 ad-hoc 签名
- 修复 macOS 上在 MiniMax Code 等 Electron 应用里听写时，语音输入悬浮窗有时出现在屏幕顶部居中、而不是贴近输入框的问题。
- 不再限制发布次数：想去哪个版本就发哪个版本，不再有「每 30 天最多 8 次」的硬上限，也不用勾「紧急发版」加发。
- 发布节奏回到人工判断：仍建议把多个功能和修复累积到一起再发一版，严重 bug 可以单独发一版。
- 打包分工不变：macOS 与 Android 只在本机打包，Windows 优先托管 runner，额度紧张时走 `Release Self-hosted`。
- 设置页「后台保活」改成可点就走的清单：无障碍服务、忽略电池优化、开机自动恢复无障碍、允许自启动、打开应用信息，每项都有状态和按钮。
- 电视上不再提示「锁定最近任务」——电视没有这个开关，改成说明靠系统无障碍服务和常驻前台服务保活。
- 新增开机自启：电视重启或应用更新后自动拉起常驻前台服务；有授权时自动把被系统关掉的无障碍服务写回。
- 已授权自动恢复时，清单里多一个「立即恢复」按钮，点一下就能补回无障碍服务。

### 各平台下载
- [macOS（Apple Silicon） v1.0.8](https://github.com/tianwening/saymint-releases/releases/download/v1.0.8/SayMint-1.0.8-arm64.dmg)
- [macOS（Intel） v1.0.8](https://github.com/tianwening/saymint-releases/releases/download/v1.0.8/SayMint-1.0.8-x64.dmg)
- [Windows（安装程序） v1.0.8](https://github.com/tianwening/saymint-releases/releases/download/v1.0.8/SayMint-1.0.8-x64-setup.exe)
- [Windows（MSI） v1.0.8](https://github.com/tianwening/saymint-releases/releases/download/v1.0.8/SayMint-1.0.8-x64.msi)
- [Android（arm64） v1.0.8](https://github.com/tianwening/saymint-releases/releases/download/v1.0.8/SayMint-1.0.8-android.apk)

macOS 安装包未公证，Windows 安装包未签名；首次安装时系统可能提示确认。

## 历史版本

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
