# SayMint

SayMint 官方安装包与版本更新记录。源码保持私有，本仓库仅托管公开发布产物；应用内更新无需 GitHub 账号。

## 最新版本

**v1.0.12** · 2026-12-24

### 下载

- [macOS（Apple Silicon） v1.0.12](https://github.com/tianwening/saymint-releases/releases/download/v1.0.12/SayMint-1.0.12-arm64.dmg)
- [macOS（Intel） v1.0.12](https://github.com/tianwening/saymint-releases/releases/download/v1.0.12/SayMint-1.0.12-x64.dmg)
- [Windows（安装程序） v1.0.12](https://github.com/tianwening/saymint-releases/releases/download/v1.0.12/SayMint-1.0.12-x64-setup.exe)
- [Windows（MSI） v1.0.12](https://github.com/tianwening/saymint-releases/releases/download/v1.0.12/SayMint-1.0.12-x64.msi)
- [Android（arm64） v1.0.12](https://github.com/tianwening/saymint-releases/releases/download/v1.0.12/SayMint-1.0.12-android.apk)
- [SHA-256 校验值](https://github.com/tianwening/saymint-releases/releases/download/v1.0.12/SHA256SUMS.txt)

### Homebrew 安装（macOS）

```bash
brew tap tianwening/saymint
brew trust tianwening/saymint
brew install --cask saymint
```

Homebrew 会按电脑芯片自动选择 Apple 芯片版或 Intel 版安装包。安装包为自签名且未经 Apple 公证，首次打开如提示「无法验证开发者」，请在「系统设置 → 隐私与安全性」中点「仍要打开」。

### 本次更新

本次更新平台 macOS、Windows、Android

- 用 `brew install --cask saymint` 安装的用户，之后每次发布都会自动拿到最新版本，不用再等手动同步。
- 桌面端引入 Tailwind CSS v4（`@tailwindcss/vite`）与 shadcn-svelte 基础组件层（`bits-ui`、`clsx`、`tailwind-merge`、`tailwind-variants`），保持现有浅色 / 深色 / 7 种强调色视觉规范不变。
- 桌面端全部 23 个含样式的 `.svelte` 文件（含 `Meeting.svelte`）均已移除 `<style>` 块并迁移为 Tailwind CSS v4 utility class；仅保留运行时动态值的内联 `style:`/`style=`（进度条宽度、电平、图表柱高/刻度、`--offset`、`animation-delay`、动态 `background-image` URL）。
- 业务页面完成核心控件组件化迁移：`Switch`（18 处）、`Select`（16 处）、`Input`（25 处，保留 2 处 `type="range"` 滑块）、`Textarea`（8 处）与常规 `Button`（127 处）。
- `app/src/lib/style.css` 清空整个 `@layer components` 区块（171 行 → 120 行），仅保留 `@import "tailwindcss"`、`@theme inline`、亮/暗与强调色变量、`@layer base` 重置及 `@keyframes` 动画。
- `AGENTS.md` 新增「桌面端 UI 组件与样式规范」，约定后续界面统一使用 `app/src/lib/components/ui/` 组件并保持 `style.css` 最精简。
- **桌面端音频设置新增「本人声纹与隔离」**：可独立按需下载约 38 MB 的本地声纹模型（不绑定会议分割模型，不增加安装包体积），提供中英文朗读文本辅助录入 15 秒本人声纹，并与会议共用同一份本机特征文件。
- **新增「只识别我的声音」开关（默认关闭）**：开启后，普通听写会在本机通过声纹相似度过滤明显的他人语音，不影响会议录制与多人说话人区分。
- **声纹模型下载带进度条**：下载约 38 MB 本地声纹模型时，按钮实时显示百分比，下方展示进度条与「已下载 X.X / Y.Y MB (Z%)」。
- **明确模型体积与使用说明**：设置页提示开启前需要下载的模型大小，并说明「只识别我的声音」仅对普通听写生效、尽量保留本人声音、不影响会议多人识别。
- **新增文案全部中英文补齐**：声纹相关界面文案统一收进 `i18n-settings.ts` 双语词表，中英文界面同步可读。
- 修复 macOS 下在 Zed 里说话，识别结果只留在剪贴板、输入框里没出现文字（提示「未能确认输入框，文字已复制到剪贴板」）的问题。
- 新增 macOS 无障碍盲区应用名单（当前为 Zed）：这些应用不向系统暴露任何输入框信息，系统层面无法判断焦点是不是编辑区，现在按可编辑处理，识别结果直接粘贴上屏。
- 前台已经切到别的应用时不乱粘贴，仍按原逻辑只写剪贴板；安全输入（密码框等）下依然不投递文字。
- Zed 这类应用里现在也能走 AI 润色：润色只改文本、不依赖输入框，润色完成后一次性粘贴上屏。
- 「快捷键与输入」设置页新增「始终按可编辑处理的应用」白名单：支持从运行中的应用选择或手动输入标识（macOS 填 Bundle ID，Windows 填进程名不带 `.exe`），后续遇到类似自绘软件无需再等发版。

### 各平台下载
- [macOS（Apple Silicon） v1.0.12](https://github.com/tianwening/saymint-releases/releases/download/v1.0.12/SayMint-1.0.12-arm64.dmg)
- [macOS（Intel） v1.0.12](https://github.com/tianwening/saymint-releases/releases/download/v1.0.12/SayMint-1.0.12-x64.dmg)
- [Windows（安装程序） v1.0.12](https://github.com/tianwening/saymint-releases/releases/download/v1.0.12/SayMint-1.0.12-x64-setup.exe)
- [Windows（MSI） v1.0.12](https://github.com/tianwening/saymint-releases/releases/download/v1.0.12/SayMint-1.0.12-x64.msi)
- [Android（arm64） v1.0.12](https://github.com/tianwening/saymint-releases/releases/download/v1.0.12/SayMint-1.0.12-android.apk)

macOS 安装包未公证，Windows 安装包未签名；首次安装时系统可能提示确认。

## 历史版本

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
- [v1.14.19](https://github.com/tianwening/saymint-releases/releases/tag/v1.14.19) · 2026-12-17
- [asr-models](https://github.com/tianwening/saymint-releases/releases/tag/asr-models) · 2026-12-17
