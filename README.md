# SayMint

SayMint 官方安装包与版本更新记录。源码保持私有，本仓库仅托管公开发布产物；应用内更新无需 GitHub 账号。

## 最新版本

**v1.0.16** · 2027-01-01

### 下载

- [macOS（Apple Silicon） v1.0.16](https://github.com/tianwening/saymint-releases/releases/download/v1.0.16/SayMint-1.0.16-arm64.dmg)
- [macOS（Intel） v1.0.16](https://github.com/tianwening/saymint-releases/releases/download/v1.0.16/SayMint-1.0.16-x64.dmg)
- [Windows（安装程序） v1.0.16](https://github.com/tianwening/saymint-releases/releases/download/v1.0.16/SayMint-1.0.16-x64-setup.exe)
- [Windows（MSI） v1.0.16](https://github.com/tianwening/saymint-releases/releases/download/v1.0.16/SayMint-1.0.16-x64.msi)
- [Android（arm64） v1.0.16](https://github.com/tianwening/saymint-releases/releases/download/v1.0.16/SayMint-1.0.16-android.apk)
- [SHA-256 校验值](https://github.com/tianwening/saymint-releases/releases/download/v1.0.16/SHA256SUMS.txt)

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

- 恢复原版全局快捷键行为：长按右 Option / Alt 或自定义组合键听写，点按右 Command / Ctrl 切换听写，会议录制、AI 润色与恢复最近输入快捷键按原版默认值工作。
- 设置页的快捷键录制恢复可用：可录制单个修饰键、修饰键 + 普通键、鼠标按键与长按组合键，按 Esc 取消；升级前保存的 `custom / 右 ⌥ + 9` 等配置继续生效。
- 设置窗口恢复原版 `900×640` 初始尺寸、`860×600` 最小尺寸、居中与 macOS 隐藏标题栏样式，不再比之前更宽。
- 单渠道听写悬浮窗恢复输入区智能跟随：优先贴近输入框/光标，放不下时自动移到侧方或当前屏幕底部，不再弹在屏幕左上角；顶部、底部和智能跟随设置均生效。
- 识别中、润色中或候选面板阶段按 Esc 都能立即取消，不再要求必须仍在录音状态。
- 悬浮窗在 Electron 壳应用（Codex、MiniMax Code、Antigravity、DeepSeek Harness 等）里重新贴住输入框，不再经常落到屏幕角落或与输入框错位。
- 输入区拿不到插入符时依次改用「前一个字符右边缘」「输入区左上角」，仍拿不到时固定到前台窗口所在屏幕底部居中；Chrome 搜索弹窗里的高亮结果也能找回真正的搜索框定位。
- Chrome、Qt 系应用（Telegram、微信桌面端）这类返回 `(0,0,1,0)` 无效插入符或空输入的界面不再把悬浮窗带到屏幕边缘。
- 修复点按快捷键结束后又立刻重新开录、看起来「结束不了」的问题：识别/润色/候选阶段再次点按不再并发新会话、也不会作废旧结果。
- 恢复 Zed 等不暴露无障碍输入框的自绘应用的支持：仍在前台时直接粘贴上屏，并沿用「始终按可编辑处理的应用」白名单；安全输入与已切走应用仍只写剪贴板。
- 浮窗不再挡住底下的输入框点击；提示条或错误信息的定时隐藏不再误伤新一次听写的浮窗。
- 修复结束听写（松手或点按）后识别引擎永远等不到音频结束、浮窗卡住且不落字的问题。
- 结束听写会等待采集线程真正关闭音频流，不再在后台长期占用麦克风；选择候选后立即结束候选状态，下一次听写可以正常开始。
- 多渠道候选里失败的识别渠道不再可选，也不会再把 `wetype.no_text` 这类错误码当正文贴进输入框；全部渠道都没有可用文字时自动收起候选窗并说明原因（录音太短、麦克风无输入或声纹过滤）。
- 修复多渠道候选「回车不上屏」：录音中已经出现文字的实时候选现在可用方向键、数字键、点击或回车提前选择；选中后立即结束本轮录音并释放麦克风，不会再出现候选窗悬着、话筒持续被占用的情况。
- 修复提前选中实时候选后文字只留在剪贴板、没有粘贴进输入框的问题：投递完成前不再先收起候选窗，避免焦点被设置窗口抢走导致粘贴被中止。
- 修复微信等应用里识别完成却既没回填、剪贴板里也找不到文字的问题：发送粘贴后会等待输入框确认文字真正写入，确认成功才恢复旧剪贴板；无法确认或粘贴失败时把完整听写文本留在剪贴板。
- 修复候选窗刚弹出时会先闪出红色警告图标的问题：首帧改为中性的「准备中…」加载态，并在 WebView 挂载后主动同步当前候选快照。
- 修复文字已经上屏后候选窗又自己弹出来显示「准备中…」空窗的问题：候选窗缩放不再重新显示已隐藏的窗口。
- 候选窗所有识别渠道统一为「标签在上、正文在下」的两行结构，长渠道名（如 X-ASR）和长句不再把输入光标单独挤到下一行。
- 识别失败时不再直接显示内部错误码：五个在线渠道的 `no_text`、服务错误码和连接超时都会转成中英文可读提示。
- 开始听写会先打开麦克风采集，再准备识别引擎与定位输入框，避免吞掉开口后的前几百毫秒；识别或候选阶段再次点按快捷键会提示等待或按 Esc，不再静默无响应。
- 修复 R2T2 0.6B 与 Qwen3-ASR 0.6B 离线模型下载失败：`asr-models` 公开清单补齐两个模型的瘦身包、分片、版本与签名，不再提示「模型清单里没有当前模型」。
- 补齐 R2T2 0.6B 独立运行时 `r2t2-runtime` 的 macOS（arm64 / x64）与 Windows（x64）发布包，并为 `runtime-manifest.json` 补上客户端验签必需的 `.sig` 文件。
- 修复 macOS 候选窗点击后把 SayMint 切到前台、导致文字只进剪贴板而不回填原输入框的问题。
- 修复 Windows 下右 Alt / 右 Ctrl 等扩展键重放成左键或卡住修饰键的问题；微信等自绘输入框可通过 UIA 正确识别，悬浮窗恢复输入框/窗口定位，Zed 等盲区应用仍保持直接粘贴。
- 修复 Windows 下密码框等安全输入未拦截、同一应用内切换输入框仍可能粘贴到旧位置的问题；盲区、词典与润色使用的应用标识统一为不带 `.exe` 的进程名。
- 修复 Windows 边说边上屏时用户手动编辑未打断续写、以及应用级个人词典规则匹配不到当前应用的问题。
- 恢复旧版 VoiceKey 共存检测：检测到旧版仍在运行时默认暂停监听，并在设置页提示暂停监听、更换快捷键或退出旧版；开发版与正式版并行且快捷键冲突时继续给出提醒。
- 修复离线运行时发布占用应用 Release 的 Latest 标记，避免桌面端与 Android 更新清单地址返回 404；当前 Latest 已恢复到稳定版 `v1.0.14`，下一版 `v1.0.16` 发布后会切回应用版本。
- 恢复「边说边上屏」：识别中间稿会按增量直接打进当前输入框，最终结果原地修正；关闭该开关或开启 AI 润色时仍改为结束时一次性粘贴。
- 恢复「胶囊显示实时文字」开关的实际控制，关闭后浮窗不再显示识别中文字。
- 在线识别引擎在多次听写之间复用同一实例，千问（Qwen）保留一条已预热的空闲连接供下一次听写使用；每轮识别结束后关闭本轮连接，下一轮用新连接 attach，避免复用上一轮连接被服务端拒绝而卡住。
- 修复流式上屏时同一输入框在多次检查后被误判为「已变化」的问题，并保留用户编辑打断后的草稿校验与剪贴板兜底。
- 修复「只识别我的声音」声纹门控等待与音频回放节拍叠加造成的松手后 2～4 秒额外延迟，并补回说完立刻点按结束时尾段音频被丢弃的问题。
- 补回 AI 润色的 `min_chars` 短句门槛：短于门槛的文字不再发起润色请求，直接使用识别结果。

### 各平台下载
- [macOS（Apple Silicon） v1.0.16](https://github.com/tianwening/saymint-releases/releases/download/v1.0.16/SayMint-1.0.16-arm64.dmg)
- [macOS（Intel） v1.0.16](https://github.com/tianwening/saymint-releases/releases/download/v1.0.16/SayMint-1.0.16-x64.dmg)
- [Windows（安装程序） v1.0.16](https://github.com/tianwening/saymint-releases/releases/download/v1.0.16/SayMint-1.0.16-x64-setup.exe)
- [Windows（MSI） v1.0.16](https://github.com/tianwening/saymint-releases/releases/download/v1.0.16/SayMint-1.0.16-x64.msi)
- [Android（arm64） v1.0.16](https://github.com/tianwening/saymint-releases/releases/download/v1.0.16/SayMint-1.0.16-android.apk)

macOS 安装包未公证，Windows 安装包未签名；首次安装时系统可能提示确认。

## 历史版本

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
- [v1.14.19](https://github.com/tianwening/saymint-releases/releases/tag/v1.14.19) · 2026-12-17
- [asr-models](https://github.com/tianwening/saymint-releases/releases/tag/asr-models) · 2026-12-17
