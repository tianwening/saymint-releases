# SayMint

SayMint 官方安装包与版本更新记录。源码保持私有，本仓库仅托管公开发布产物；应用内更新无需 GitHub 账号。

## 最新版本

**v1.0.19** · 2027-01-01

### 下载

- [macOS（Apple Silicon） v1.0.19](https://github.com/tianwening/saymint-releases/releases/download/v1.0.19/SayMint-1.0.19-arm64.dmg)
- [macOS（Intel） v1.0.19](https://github.com/tianwening/saymint-releases/releases/download/v1.0.19/SayMint-1.0.19-x64.dmg)
- [Windows（安装程序） v1.0.19](https://github.com/tianwening/saymint-releases/releases/download/v1.0.19/SayMint-1.0.19-x64-setup.exe)
- [Windows（MSI） v1.0.19](https://github.com/tianwening/saymint-releases/releases/download/v1.0.19/SayMint-1.0.19-x64.msi)
- [Android（arm64） v1.0.19](https://github.com/tianwening/saymint-releases/releases/download/v1.0.19/SayMint-1.0.19-android.apk)
- [SHA-256 校验值](https://github.com/tianwening/saymint-releases/releases/download/v1.0.19/SHA256SUMS.txt)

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

- 桌面端不再把底层错误的英文原文（如 `error sending request for url (...)`、`No space left on device (os error 28)`、`runtime missing capability: ...`）直接显示给用户；模型/运行时下载、应用更新、声纹与说话人、会议、历史、词典、设置保存等界面的错误都换成可操作的中英文提示。
- AI 润色、连接测试和纪要生成的失败不再带出请求地址、方法、耗时与响应内容；鉴权失败、限流、服务不可用、超时和解析失败各有明确提示。
- 麦克风 / 系统音频采集与提示音失败也会按错误码给出可操作说明，不再出现 `audio.config_error: ...`、`wasapi.init_failed: ...`、`sck.start_failed: ...` 等内部标识。
- 会议回听播放失败不再拼接浏览器原始异常，改为固定的中英文提示。
- 离线共享组件与 R2T2 独立组件的报错同样补齐中英文，不再出现半句英文半句中文的混合提示。
- 修复 macOS 中文输入法下听写文字被回撤或丢失：输入法处于组字（中文）状态时， 「边说边上屏」改用剪贴板粘贴写入，不再把识别结果当成输入法的按键输入。
- 设置 → 按键 新增「输入法兼容」：自动（默认，检测到输入法会接管时改用粘贴）、 始终粘贴、从不。
- 修复 Qwen3-ASR 0.6B 离线模型识别时报 `failed to create offline recognizer for .../localasr/localqwen3`、完全无法识别的问题。根因是本机的离线共享组件（`saymint-sherpa-helper`）版本过旧，不认识 Qwen3-ASR 的权重结构；已发布新版本运行时，更新后即可正常整句识别。
- 共享组件版本过旧时，「识别与润色」页会直接提示需要更新，不再等到录音结束才报一句看不懂的英文错误。
- 离线模型加载失败时，提示改成可操作的中英文文案（如帮助信息、去哪重新下载、是否要更新共享组件），不再把带本机绝对路径的英文内部错误直接显示给用户。

### 各平台下载
- [macOS（Apple Silicon） v1.0.19](https://github.com/tianwening/saymint-releases/releases/download/v1.0.19/SayMint-1.0.19-arm64.dmg)
- [macOS（Intel） v1.0.19](https://github.com/tianwening/saymint-releases/releases/download/v1.0.19/SayMint-1.0.19-x64.dmg)
- [Windows（安装程序） v1.0.19](https://github.com/tianwening/saymint-releases/releases/download/v1.0.19/SayMint-1.0.19-x64-setup.exe)
- [Windows（MSI） v1.0.19](https://github.com/tianwening/saymint-releases/releases/download/v1.0.19/SayMint-1.0.19-x64.msi)
- [Android（arm64） v1.0.19](https://github.com/tianwening/saymint-releases/releases/download/v1.0.19/SayMint-1.0.19-android.apk)

macOS 安装包未公证，Windows 安装包未签名；首次安装时系统可能提示确认。

## 历史版本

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
- [v1.14.19](https://github.com/tianwening/saymint-releases/releases/tag/v1.14.19) · 2026-12-17
- [asr-models](https://github.com/tianwening/saymint-releases/releases/tag/asr-models) · 2026-12-17
