# SayMint

SayMint 官方安装包与版本更新记录。源码保持私有，本仓库仅托管公开发布产物；应用内更新无需 GitHub 账号。

## 最新版本

**v1.0.13** · 2026-12-28

### 下载

- [macOS（Apple Silicon） v1.0.13](https://github.com/tianwening/saymint-releases/releases/download/v1.0.13/SayMint-1.0.13-arm64.dmg)
- [macOS（Intel） v1.0.13](https://github.com/tianwening/saymint-releases/releases/download/v1.0.13/SayMint-1.0.13-x64.dmg)
- [Windows（安装程序） v1.0.13](https://github.com/tianwening/saymint-releases/releases/download/v1.0.13/SayMint-1.0.13-x64-setup.exe)
- [Windows（MSI） v1.0.13](https://github.com/tianwening/saymint-releases/releases/download/v1.0.13/SayMint-1.0.13-x64.msi)
- [Android（arm64） v1.0.13](https://github.com/tianwening/saymint-releases/releases/download/v1.0.13/SayMint-1.0.13-android.apk)
- [SHA-256 校验值](https://github.com/tianwening/saymint-releases/releases/download/v1.0.13/SHA256SUMS.txt)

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

- Windows 用户可以执行 `scoop bucket add tianwening/saymint`、`scoop install saymint` 安装 SayMint，之后用 `scoop update saymint` 升级。
- 用 Scoop 安装后，「设置 → 通用」显示「由 Scoop 管理」，应用内自动更新会跳过，避免另装一份到用户目录和 Scoop 管理的文件互相覆盖。
- 官网 Windows 安装步骤和常见问题里补了 Scoop 的中英文说明。
- 下线「Zipformer」「Paraformer」「Nemotron 3.5」三个本地离线渠道，旧配置升级时自动回退到默认渠道。
- 新增本地离线渠道「X-ASR」（macOS / Windows，按需下载约 266 MB）：中英双语、自带标点，边说边出字；松手后再对整句精修一次，识别更准。
- X-ASR 继续支持个人词典热词，同时作用于流式与离线精修两步。
- X-ASR 模型卡片改用 sherpa-onnx 标识，不再复用 SayMint 软件图标。
- 历史记录里的旧本地渠道显示为「已下线」名称，仍可照常查看、复制与回听。
- 实时预览改为整段连续解码、停顿补静音冲刷尾字并启用束搜索，中文标点空格自动收紧；修复超长录音松手后可能让离线模型崩溃的隐患。
- 常见书名（含四大名著、中外文学名著、古典典籍、热门网文，共约 1500 个，如「红楼梦」「百年孤独」「凡人修仙传」「牧神记」）识别后自动补《》；短标题和日常词只在书名语境下才补，避免误伤普通语句；个人词典也可以把《书名》写成正确写法，对任意书名生效，已带书名号时不会重复包裹。
- X-ASR 离线精修改为 int8 encoder + fp32 joiner 的混合精度；100 条回归整句全对从 74 提升到 76，错字从 81 降到 74，术语命中从 84 提升到 85。新包保留 int8 joiner 以兼容旧版本，已安装旧包仍可继续使用，不会强制重下。
- 不足 1 秒的极短语音在离线精修前裁掉首尾静音，减少「啊对」被英文模型误认成 `Ah dooy` 的情况。
- 中英混排后自动合并 `A P I`、`G R P C`、`H T T P` 等拆开的缩写，并规范 API、GitHub、Kubernetes、TypeScript 等常见技术词写法；纯英文内容不做全局大小写改写。
- 「识别渠道 → 本地识别」新增「数字格式整理」开关（默认关闭）：开启后把 X-ASR 的版本号、常见数量和单位转成阿拉伯数字；需要保留中文数字写法时可关闭。
- 隐私页的音频去向按当前可选引擎展示：5 个云端渠道，以及豆包离线（仅 Apple 芯片 Mac）、微信离线、X-ASR 3 个本机渠道；已下线的 Zipformer / Paraformer / Nemotron 3.5 / Qwen3-ASR 不再出现在列表里。
- 旧配置里下线的本地模型（含原先的 Zipformer / Paraformer / Nemotron 3.5 / Qwen3-ASR）迁移时仍留在本机：单渠道回退到微信离线，多渠道候选换成微信离线，不会静默改用云端渠道。
- X-ASR 回退官方整包时同样核对固定的 sha256 与字节数，并沿用官方整包解包时的越界路径拒绝规则。
- 「识别渠道 → 本地识别」新增「语义标点增强」，可为微信离线、豆包离线、X-ASR 分别打开或关闭，默认全关，各引擎互不影响。
- 标点模型不随安装包分发，也不随识别模型一起下载；首次打开某个引擎的开关时提示模型大小与用途，确认后单独下载约 62 MB 的 CT-Transformer INT8 模型，所有离线引擎共用这一份。
- 修复首次下载后「标点模型解包校验失败」：解压后的权重实际为 75,519,198 字节，此前常量写成 61,733,888；现在下载与重试都能正常通过校验。下载失败或取消后，引擎开关会恢复真实状态，不再停在看起来开启的绿色状态。
- 只在松手后的最终文本上执行一次，不会在流式预览阶段反复推理；会补问号、句号、逗号等标点，同时保留已有书名号、引号、感叹号、分号、冒号、逗号、顿号与常见技术写法，纯英文保持原样。
- 模型未安装、下载失败或推理失败时自动保留原始识别文本，不影响听写上屏；历史记录重新识别也会按对应离线引擎的开关应用。
- 本机渠道下线后不再静默回退云端：已下线的本机渠道（旧版纯中文与非流式本地模型）改写成仍在本机的渠道，多渠道候选里出现这类旧值时也换成本机渠道；候选被清空时按用户原本的选择留在本机。
- 会议不再固定用豆包识别：识别渠道选「全部」时，会议按多渠道候选里已就绪、用户用得最多的渠道来识别；候选全是还没下载的本地模型时直接提示，不会悄悄改成云端。
- 离线会议的补转与重切副本改按「是否本机推理」判断，不再逐个枚举渠道，本机渠道的会议不会因为新增渠道而漏掉保护。
- 识别结果只写回开始说话时的那个输入框：桌面端在用户切到别的窗口或别的应用时，把文字留在剪贴板，不再贴进切走的地方；Android 端改为无条件核对输入框，输入框已切换时复制到剪贴板而不是丢弃。
- iOS 不再把识别正文写进日志文件，日志只记渠道与字数；日志文件加了大小上限，超过后只保留最近一段。
- 智能选择（Jev）的 API Key 与密钥组不再明文写在设置文件里：两者和 AI 润色凭据共用同一把主密钥（AES-256-GCM）加密保存，旧配置里的明文 Key 在正式版启动时自动加密迁移；「智能选择」页在锁定时提示「Jev 凭据已锁定」并可直接解锁，模式和等待时长照常可改。
- 本地模型下载全部要过校验：托管瘦身包以程序内固定的 sha256 为准（分片清单只提供分片表），失败回退的官方整包也核对固定 sha256，对不上就不解包；解包时拒绝写到目录之外的越界路径；微信离线与豆包离线的资源包核对实际字节数，不完整的包不会留在磁盘上。
- 听写途中打开「隐私暂停」或关闭「记录文本」时，正在进行的这一次也不写历史，已录下的音频一并删除；此前只有下一次听写才生效。
- 录音文件随记录一起删掉：Windows 上正在写入的录音也能直接删除，取消听写或删除记录不再留下删不掉的孤儿文件；启动时会清理没有记录引用的历史录音（不碰有记录引用的与其他文件）。
- 新增「隐私与数据流说明」文档（`docs/privacy-policy.md`）：每个渠道的音频去向、会把文字发到第三方的功能、本机保存了什么与怎么删、凭据怎么存。
- 识别渠道的标识、中英文名、是否本机推理、是否默认参与多渠道、是否需要下载模型、可用平台，集中登记在渠道注册表里；新增或下线渠道只改这一张表。
- 文字投递的规则（能否上屏、能否补贴、盲区应用、AI 润色门槛）从控制器的状态机里拆到独立模块，状态机只负责调度。
- 设置侧栏新增「隐私」页：上半部分列出每个识别渠道的音频去哪（本机处理，或发给哪个云端输入法），下半部分列出会把文字或录音发给第三方的功能及发送内容。
- 「会把文字发给第三方的功能」补齐为与隐私说明一致的 5 项：AI 润色、智能选择（Jev）、会议纪要、历史重新润色、历史重试；中英文各是一句完整说明。
- 设置「隐私」页新增「完全本地模式」开关：开启后只用本机识别渠道（微信离线、X-ASR、Apple 芯片 Mac 上的豆包离线），并在页面上方显示当前实际使用的本机渠道。
- 开启后暂停 AI 润色、Jev 智能选择、会议纪要、历史重新润色，以及设置页的测试与模型列表请求；历史重试只能选择本机渠道，会议录制与补转也只走本机引擎。
- 云端渠道偏好与已配置的 API Key、模板、Jev 设置都会保留，退出本地模式后恢复使用；下载本机识别模型仍会联网获取模型文件，但不会发送录音或文字。
- 设置「隐私」页新增「第三方服务」区：列出 DeepSeek、MiniMax、OpenAI、自定义 OpenAI 兼容服务与 Jev 的用途、发送内容、官方地址和当前配置状态。
- 内置服务使用官方端点或自定义地址时会分别标注；当前目标只显示协议与主机，长地址和查询参数不会出现在隐私概览里。
- 自定义模型或 Jev 地址必须使用 HTTPS，只有 `localhost`、`127.0.0.0/8`、`::1` 等本机回环地址可使用 HTTP；地址里不能包含用户名或密码。
- 遇到不安全地址时，AI 润色、连接测试、拉取模型列表、会议纪要、历史重新润色与 Jev 自动/手动选择都会拒绝发送并给出说明；设置页同步补充 HTTPS 提示。
- 凭据处于锁定状态时，隐私页会说明下方服务状态可能暂时显示为「未配置」，解锁后恢复实际状态。

### 各平台下载
- [macOS（Apple Silicon） v1.0.13](https://github.com/tianwening/saymint-releases/releases/download/v1.0.13/SayMint-1.0.13-arm64.dmg)
- [macOS（Intel） v1.0.13](https://github.com/tianwening/saymint-releases/releases/download/v1.0.13/SayMint-1.0.13-x64.dmg)
- [Windows（安装程序） v1.0.13](https://github.com/tianwening/saymint-releases/releases/download/v1.0.13/SayMint-1.0.13-x64-setup.exe)
- [Windows（MSI） v1.0.13](https://github.com/tianwening/saymint-releases/releases/download/v1.0.13/SayMint-1.0.13-x64.msi)
- [Android（arm64） v1.0.13](https://github.com/tianwening/saymint-releases/releases/download/v1.0.13/SayMint-1.0.13-android.apk)

macOS 安装包未公证，Windows 安装包未签名；首次安装时系统可能提示确认。

## 历史版本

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
