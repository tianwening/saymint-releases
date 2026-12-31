# SayMint

SayMint 官方安装包与版本更新记录。源码保持私有，本仓库仅托管公开发布产物；应用内更新无需 GitHub 账号。

## 最新版本

**v1.0.15** · 2026-12-31

### 下载

- [macOS（Apple Silicon） v1.0.15](https://github.com/tianwening/saymint-releases/releases/download/v1.0.15/SayMint-1.0.15-arm64.dmg)
- [macOS（Intel） v1.0.15](https://github.com/tianwening/saymint-releases/releases/download/v1.0.15/SayMint-1.0.15-x64.dmg)
- [Windows（安装程序） v1.0.15](https://github.com/tianwening/saymint-releases/releases/download/v1.0.15/SayMint-1.0.15-x64-setup.exe)
- [Windows（MSI） v1.0.15](https://github.com/tianwening/saymint-releases/releases/download/v1.0.15/SayMint-1.0.15-x64.msi)
- [Android（arm64） v1.0.15](https://github.com/tianwening/saymint-releases/releases/download/v1.0.15/SayMint-1.0.15-android.apk)
- [SHA-256 校验值](https://github.com/tianwening/saymint-releases/releases/download/v1.0.15/SHA256SUMS.txt)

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

- 完全本地模式会保留用户已保存的云端渠道与模型配置，方便退出后恢复；开启期间阻断在线识别、AI 润色、会议纪要、历史重新润色、模型列表测试与云端重试，运行时使用本机渠道，不会上传音频。
- 在线会议识别失败时只报告错误，不再自动回退到其它识别渠道；听写、会议和历史重试不会在未明确选择时隐式启动另一个引擎。
- 桌面前端补齐声纹录入入口、更新状态显示；识别页和旧历史会明确标识已移除的旧本机渠道。
- 内置提示音改为本地合成，自定义提示音继续读取本地文件；支持录音时压低并恢复系统音量；会议中的听写复用会议麦克风而不额外占用一路采集。
- 随应用提供完整的中英文界面与第三方组件、语音模型许可声明。
- 桌面「设置 → 隐私」增加「查看本机语音声明」，可离线阅读随应用提供的本机语音组件/模型许可证、来源、归属与 X-ASR 重新打包说明；入口、加载/失败和关闭文案中英文齐全。
- 此入口只读取编译时资源，不联网，不访问用户录音、文字或凭据，不触发模型下载。
- Android 覆盖安装后会迁移旧版 `settings` 中的渠道、多渠道选择、边说边上屏、海信电视远场收音、悬浮球开关与位置、触发按键和 `pickSend` 设置。
- 旧版本机/离线渠道退役后不会静默回退云端；单渠道或多渠道中只要包含已退役或未知渠道，启动录音前都会要求明确重新选择在线渠道。
- 恢复多渠道候选的 `pickSend` 行为：点击候选上屏后按设置自动发送，长按候选只上屏不发送；发送前仍会核对原输入框，找不到发送按钮时依次尝试发送动作与回车。
- 保留海信电视远场收音、遥控器 `5120` 启停及对应的兼容修复。
- Android 手机与海信电视共用一套识别流程：豆包、微信、千问、百度、讯飞五个在线渠道直接可用；豆包、百度、讯飞支持可选的 Keystore 加密配置覆写，并可在设置中恢复内置默认。
- 保留海信电视远场收音、遥控器语音键 `5120` 启停与候选选择、深浅色浮窗、悬浮球、AI 润色（默认关闭、Keystore 加密与脱敏）、手动候选发送、后台保活与开机自恢复。
- 补齐中英文界面文案；已退役的离线渠道不会被静默替换到云端，连接提前结束且未定稿时交由用户确认，不自动上屏或润色。
- 修复语音识别等待时「识别中…」三颗圆点同时起跳的问题，改为从左到右依次弹起形成波浪。
- 同步修复润色中星辰光点的交替闪烁延迟。
- 完善五个在线识别渠道的连接稳定性：百度补齐双连接与完成确认，豆包完善设备注册缓存与失败轮换，Qwen 完善认证与连接时序，微信输入法完善会话加密，讯飞保持独立签名与帧解析；桌面端与 Android 共用同一套宿主实现。
- 桌面端多渠道候选框改为独立状态管理，听写、会议、历史重试与更新流程保持一致的渠道和录音状态。
- 修复 Android 应用内更新：从公开发布页读取版本信息，校验版本递增、包名、下载地址、包体大小与 SHA-256，并修正更新提示中的旧版本号。
- 托盘恢复波形图标和快捷键提示，可切换识别渠道、开关 AI 润色、开始或结束会议录制、暂停或恢复监听、切换语言、打开设置和退出。macOS 开发版保留 `DEV` 标记。
- 「多渠道（说完挑选）」在普通听写时显示候选框。选择未就绪的离线模型会打开语音识别页，确认下载前仍使用原渠道。
- 桌面端恢复原版首次引导（欢迎、权限、麦克风、快捷键试说）、侧栏导航、首页、会议记录、个人词典、AI 润色、快捷键与输入、音频、隐私、通用等页面的布局与样式。
- 恢复原版渠道 Logo 与波形 / 电平组件：识别页重新显示五个在线渠道与本地模型的真实品牌图标，候选预览、快捷键试说和首页不再使用自创字母图标与简化卡片。
- 桌面端（macOS / Windows）提供三个可选离线模型：X-ASR（约 266 MB，共享运行时，支持数字格式整理与语义标点增强）、R2T2 0.6B（约 649 MiB，流式出字，使用独立运行时）和 Qwen3-ASR 0.6B（约 828 MiB，松手后整句离线识别）。
- R2T2 在 macOS 优先使用 Metal，Windows 按 CUDA → Vulkan → CPU 回退；模型与运行时按需下载并自动校验签名。
- 已退役的微信离线、豆包离线及其他旧本机渠道配置会迁移到 X-ASR，绝不自动改为云端；完全本地模式会保留已保存的云端偏好，但运行时仅使用本机渠道。
- 随包保留 X-ASR、Qwen3-ASR、R2T2 与 `audio.cpp` 的来源、许可和归属声明。

### 各平台下载
- [macOS（Apple Silicon） v1.0.15](https://github.com/tianwening/saymint-releases/releases/download/v1.0.15/SayMint-1.0.15-arm64.dmg)
- [macOS（Intel） v1.0.15](https://github.com/tianwening/saymint-releases/releases/download/v1.0.15/SayMint-1.0.15-x64.dmg)
- [Windows（安装程序） v1.0.15](https://github.com/tianwening/saymint-releases/releases/download/v1.0.15/SayMint-1.0.15-x64-setup.exe)
- [Windows（MSI） v1.0.15](https://github.com/tianwening/saymint-releases/releases/download/v1.0.15/SayMint-1.0.15-x64.msi)
- [Android（arm64） v1.0.15](https://github.com/tianwening/saymint-releases/releases/download/v1.0.15/SayMint-1.0.15-android.apk)

macOS 安装包未公证，Windows 安装包未签名；首次安装时系统可能提示确认。

## 历史版本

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
- [v1.14.19](https://github.com/tianwening/saymint-releases/releases/tag/v1.14.19) · 2026-12-17
- [asr-models](https://github.com/tianwening/saymint-releases/releases/tag/asr-models) · 2026-12-17
