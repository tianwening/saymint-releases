# SayMint

SayMint 官方安装包与版本更新记录。源码保持私有，本仓库仅托管公开发布产物；应用内更新无需 GitHub 账号。

## 最新版本

**v1.0.1** · 2026-12-21

### 下载

- [macOS（Apple Silicon） v1.0.1](https://github.com/tianwening/saymint-releases/releases/download/v1.0.1/SayMint-1.0.1-arm64.dmg)
- [macOS（Intel） v1.0.1](https://github.com/tianwening/saymint-releases/releases/download/v1.0.1/SayMint-1.0.1-x64.dmg)
- [Windows（安装程序） v1.0.1](https://github.com/tianwening/saymint-releases/releases/download/v1.0.1/SayMint-1.0.1-x64-setup.exe)
- [Windows（MSI） v1.0.1](https://github.com/tianwening/saymint-releases/releases/download/v1.0.1/SayMint-1.0.1-x64.msi)
- [Android（arm64） v1.0.1](https://github.com/tianwening/saymint-releases/releases/download/v1.0.1/SayMint-1.0.1-android.apk)
- [SHA-256 校验值](https://github.com/tianwening/saymint-releases/releases/download/v1.0.1/SHA256SUMS.txt)

### 本次更新

本次更新平台 macOS、Windows、Android

- 候选窗长定稿改为两层布局：渠道与耗时移到正文上方，选中行用浅主题色、左侧标记和序号；短句与录音中保持单行紧凑。
- 录音浮窗错误拆成原因和恢复提示，波形跟随主题色；报错横幅与录音卡同宽，长提示换行不截断，图标改为小圆形对齐标题行；麦克风断开或无音频帧时提示重新连接或切换麦克风。
- 输入历史突出复制，失败且可选渠道时突出在线重试，删除靠右；在线重试前显示录音将发给所选渠道，离线不显示上传提示。
- 历史按 300 条上限游标分页，词典搜索改为本地过滤并保留慢响应代数保护，会议回听按段查询音频文件。
- Paraformer 重放去重修复英文长句整段重复与词尾误删，固定 24 条与 100 条合成基准复跑，热词对照使用固定六条测试词典。
- 设置窗口按页面加载，首次打开和切换标签时只取当前页资源，并显示加载中或失败重试状态。
- 历史、个人词典和会议长列表分批显示，记录较多时按需加载，避免一次渲染全部内容。
- 录音浮窗与候选框减少电平刷新、重复文字和常驻轮询，主题及界面语言仍会即时同步。
- Paraformer 本地识别补回合成样本中的短句和 7.3 秒长句尾字，32 秒以上连续语音仍可能漏尾字。
- 修复重新运行首次引导的加载入口、AI 解锁后的设置同步，以及 Paraformer 重放造成的短句重复和长文本收尾耗时。
- 桌面端安装包体积上限由 20 MiB 放宽到 25 MiB，Android 仍保持 10 MiB。
- 上传前的自动拦截、构建脚本自检与 `Scripts/check-package-size.py` 同步使用新上限。
- Android 保留在线识别与按需下载的微信离线，移除 Zipformer、Paraformer 和 Nemotron 入口。
- Mac 提供 Apple Silicon 和 Intel 独立安装包，桌面离线渠道保持可用。
- Mac 应用内更新按运行架构选择签名包，旧通用版继续通过原清单更新。
- 官网分别展示各平台的最新版本和下载入口。只更新某个平台时，其他平台仍可下载原来的安装包。
- 会议纪要预览支持表格、任务列表和代码块。链接和图片只显示文字，预览不会加载外部图片，复制时保留 Markdown 原文。
- 从早期 1.14.x 桌面测试版迁移到 1.0.0 时，请先备份数据，再手动安装一次。
- 官网提供英文版。可从页头或页脚切换，安装步骤、演示和更新记录一并本地化。
- 官网外观默认跟随系统。若系统设置了日夜自动切换，网页会随之变化。页脚也可以手动选择浅色或深色。
- 英文首屏缩短了标题和按钮文案。窄屏上的演示控件随内容排版，安装入口改用更直接的文案。
- macOS 上修复 Chrome 网页搜索弹窗高亮候选结果时，听写文字只复制到剪贴板的问题。
- macOS 流式听写中途看图时，可在识别结束后 10 秒内点回原输入框的听写文字末尾。确认位置后自动续写，完整结果也已复制。
- macOS 上在 Codex 中听写时，若开始时系统暂时没有返回焦点，文字准备好后会再检查一次原窗口。仍无法确认输入框时会提示文字已复制，可按 ⌘V 粘贴。
- 修复开启隐私暂停后首页数据概览出现纵向滚动、底部统计管理入口显示不全的问题。

### 各平台下载
- [macOS（Apple Silicon） v1.0.1](https://github.com/tianwening/saymint-releases/releases/download/v1.0.1/SayMint-1.0.1-arm64.dmg)
- [macOS（Intel） v1.0.1](https://github.com/tianwening/saymint-releases/releases/download/v1.0.1/SayMint-1.0.1-x64.dmg)
- [Windows（安装程序） v1.0.1](https://github.com/tianwening/saymint-releases/releases/download/v1.0.1/SayMint-1.0.1-x64-setup.exe)
- [Windows（MSI） v1.0.1](https://github.com/tianwening/saymint-releases/releases/download/v1.0.1/SayMint-1.0.1-x64.msi)
- [Android（arm64） v1.0.1](https://github.com/tianwening/saymint-releases/releases/download/v1.0.1/SayMint-1.0.1-android.apk)

macOS 安装包未公证，Windows 安装包未签名；首次安装时系统可能提示确认。

## 历史版本

- [v1.0.0](https://github.com/tianwening/saymint-releases/releases/tag/v1.0.0) · 2026-12-20
- [v1.14.22](https://github.com/tianwening/saymint-releases/releases/tag/v1.14.22) · 2026-12-19
- [v1.14.21](https://github.com/tianwening/saymint-releases/releases/tag/v1.14.21) · 2026-12-17
- [v1.14.19](https://github.com/tianwening/saymint-releases/releases/tag/v1.14.19) · 2026-12-17
- [asr-models](https://github.com/tianwening/saymint-releases/releases/tag/asr-models) · 2026-12-17
