# SayMint

SayMint 官方安装包与版本更新记录。源码保持私有，本仓库仅托管公开发布产物；应用内更新无需 GitHub 账号。

## 最新版本

**v1.0.14** · 2026-12-29

### 下载

- [macOS（Apple Silicon） v1.0.14](https://github.com/tianwening/saymint-releases/releases/download/v1.0.14/SayMint-1.0.14-arm64.dmg)
- [macOS（Intel） v1.0.14](https://github.com/tianwening/saymint-releases/releases/download/v1.0.14/SayMint-1.0.14-x64.dmg)
- [Windows（安装程序） v1.0.14](https://github.com/tianwening/saymint-releases/releases/download/v1.0.14/SayMint-1.0.14-x64-setup.exe)
- [Windows（MSI） v1.0.14](https://github.com/tianwening/saymint-releases/releases/download/v1.0.14/SayMint-1.0.14-x64.msi)
- [Android（arm64） v1.0.14](https://github.com/tianwening/saymint-releases/releases/download/v1.0.14/SayMint-1.0.14-android.apk)
- [SHA-256 校验值](https://github.com/tianwening/saymint-releases/releases/download/v1.0.14/SHA256SUMS.txt)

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

- X-ASR 离线模型新增版本更新通道：发布新模型后，已安装旧模型的用户在「识别渠道」页会看到更新提示（新版本号、更新说明与更新包体积），只有点击「更新模型」确认后才开始下载；不确认就继续用现有模型。
- 更新下载显示进度，完成后自动校验并解包；在当前没有听写、会议、说话人分析等任务时自动切换到新模型并重启离线推理进程，无需重启 App。失败不影响当前已装模型，可重试更新。
- 以后发布新模型只需运行模型发布脚本上传带版本的分片和带签名的 `model-manifest.json`，不必再发主程序或运行时。
- 桌面端主程序不再内置 `sherpa-onnx` / `ONNX Runtime` 推理引擎，并启用 release `opt-level = "z"`，安装包体积显著下降（arm64 主二进制未压缩由 33.94 MiB 降至 9.26 MiB，gzip 后由 14.62 MiB 降至 5.51 MiB）。
- X-ASR 本地识别、数字格式整理、语义标点增强、本人声纹与会议说话人区分改为共用按需下载的独立子进程运行时 `saymint-sherpa-helper`（含上述能力，平台压缩包约 8–10 MiB，按平台按需下载）。
- 纯在线与微信离线用户默认不下载运行时，也不会在启动时静默拉取；仅已安装运行时的用户在启动后后台异步检查兼容更新。
- 已下载的旧模型与声纹文件目录保持不变；升级后检测到旧版模型、声纹或离线开关但缺少运行时时，会自动下载并安装共享运行时，完成后无需重启即可继续识别。
- 纯在线与微信离线用户仍不会在启动时下载运行时；只有在检测到旧离线资产/设置，或用户主动选择/开启依赖运行时的离线功能时才会触发下载。
- 优化「离线推理运行时」说明文案，去掉“不进入主安装包”等打包实现术语，改为说明共享能力与自动准备。
- 设置页把共享运行时收为「本地识别」引擎下方的轻量状态行，正常时只显示「离线共享组件已就绪 · 版本号」；仅缺失、下载、更新、失败或旧版迁移时才展开操作卡，避免与功能开关同级而像是另一个功能。
- 明确「数字格式整理」仅作用于 X-ASR 输出；Qwen 等在线渠道返回的数字写法由对应服务决定，主程序不会二次改写，避免把在线模型自身的格式波动误判为 ITN 行为。
- 改善首次说话的流式延迟：预热时先加载流式模型并尽快返回，整句精修模型改为后台并行加载；读取设置后立即启动预热，并优先加载 X-ASR 流式模型，再预热声纹与标点模型，避免它们抢占首次加载。
- 首次使用 X-ASR、本人声纹、语义标点或会议说话人区分后，离线推理 helper 会常驻到应用退出；后续使用这些能力不再等待重新启动进程或加载模型。选中 X-ASR、开启本人声纹门控或开启离线语义标点时也会提前预热，纯在线与微信离线用户仍不会启动它。
- 桌面端升级体验改为后台自动检查、下载并验证更新签名，确认本机空闲后自动安装并重启；听写、录音、声纹录入、说话人分析或设置窗口打开时自动等待，也可在设置页手动检查。
- 共享运行时包的后续更新同样自动完成：后台检查到兼容的新运行时版本后下载、校验签名与自检，等听写、录音或会议空闲时再切换 `active.json`，无需用户手动点击或重启主程序。
- 「数字格式整理」改用现成的 WeText 中文逆文本规整（`wetext-rs 0.1.2` + 0.1.2 中文 ITN FST），由共享运行时在打开开关后按需加载权重；小数、百分比、温度、日期、时间、金额、电话与常见单位按现成规范整理，未打开开关时既不下载额外模型也不解析权重，主安装包体积不变。
- 保留必要的误转保护：连续中文数字串（如 `一二三四五`）、`三三两两`、`一五一十`、`万一`、`十分重要`、`一块儿去`、`一度以为`、`三度尝试`、`三角形的一角` 保持原样；只把明确的数值片段交给 ITN，避免现成规则把日常用语改坏。旧运行时尚未包含 ITN 能力时自动回退到原有保守规则，不会报错或阻断识别。

### 各平台下载
- [macOS（Apple Silicon） v1.0.14](https://github.com/tianwening/saymint-releases/releases/download/v1.0.14/SayMint-1.0.14-arm64.dmg)
- [macOS（Intel） v1.0.14](https://github.com/tianwening/saymint-releases/releases/download/v1.0.14/SayMint-1.0.14-x64.dmg)
- [Windows（安装程序） v1.0.14](https://github.com/tianwening/saymint-releases/releases/download/v1.0.14/SayMint-1.0.14-x64-setup.exe)
- [Windows（MSI） v1.0.14](https://github.com/tianwening/saymint-releases/releases/download/v1.0.14/SayMint-1.0.14-x64.msi)
- [Android（arm64） v1.0.14](https://github.com/tianwening/saymint-releases/releases/download/v1.0.14/SayMint-1.0.14-android.apk)

macOS 安装包未公证，Windows 安装包未签名；首次安装时系统可能提示确认。

## 历史版本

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
