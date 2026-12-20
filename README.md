# SayMint

SayMint 官方安装包与版本更新记录。源码保持私有，本仓库仅托管公开发布产物；应用内更新无需 GitHub 账号。

## 最新版本

**v1.0.0** · 2026-12-20

### 下载

- [macOS（Apple Silicon） v1.0.0](https://github.com/tianwening/saymint-releases/releases/download/v1.0.0/SayMint-1.0.0-arm64.dmg)
- [macOS（Intel） v1.0.0](https://github.com/tianwening/saymint-releases/releases/download/v1.0.0/SayMint-1.0.0-x64.dmg)
- [Windows（安装程序） v1.0.0](https://github.com/tianwening/saymint-releases/releases/download/v1.0.0/SayMint-1.0.0-x64-setup.exe)
- [Windows（MSI） v1.0.0](https://github.com/tianwening/saymint-releases/releases/download/v1.0.0/SayMint-1.0.0-x64.msi)
- [Android（arm64） v1.0.0](https://github.com/tianwening/saymint-releases/releases/download/v1.0.0/SayMint-1.0.0-android.apk)
- [SHA-256 校验值](https://github.com/tianwening/saymint-releases/releases/download/v1.0.0/SHA256SUMS.txt)

### 本次更新

本次更新平台 macOS、Windows、Android

- 手机和电视共用 Android arm64 APK。海信电视默认使用电视内置远场麦克风，关闭悬浮球与流式上屏，可在设置中切换；无需停用海信助手。
- 输入框聚焦后按一次遥控器语音键 `5120` 开始，再按一次结束；返回键取消，单次最长 60 秒。
- 多渠道候选使用遥控器上下键切换、确认键或回车上屏；保留用户已有自定义按键。
- 海信 `VIDAA_TV`（Android 14）开发版真机试验成功，独立转写识别出测试数字。
- 新增「Release Self-hosted」工作流，手动分三步：`check` 检查两台机器环境、`build` 只出包并上传到草稿、`publish` 校验七个产物齐全后公开并重建官网。
- Mac 端新增 `Scripts/check-release-mac.sh` 环境自检（Node、Rust 跨架构目标、Android NDK/SDK、JDK、签名工具），构建前先跑一遍，缺什么直接报错。
- Windows 端新增一键安装脚本 `Scripts/setup-saymint-windows.ps1` 与双击入口 `Scripts/SayMint-Windows.cmd`，自动装 VS BuildTools、Git、gh、Node、CMake、Rust、Python，校验安装包 SHA-256，并完成 runner 注册。
- Android 签名密钥不再落在工作区：改为用 `SAYMINT_KEYSTORE_PROPERTIES` 指向 Runner 临时目录，构建结束即随 Runner 清理。
- 上传产物时校验草稿 `sourceSha` 与当前构建提交一致，防止跨提交混装；公开前还要求 `main` 的 HEAD 与草稿记录完全一致。
- Windows runner 改为常驻：`Scripts/install-saymint-autostart.ps1` 注册「登录自动启动」计划任务并用隐藏窗口拉起 runner，写入代理到 runner `.env`，开机进桌面即后台待命，不用再开终端。
- Windows 构建补全网络与工具链适配：源码走 `api.github.com` 拉取（`github.com:443` 被墙）、git 与构建进程走 `127.0.0.1:3067` 代理、补 Git Bash 与 Node 的 PATH，规避 260 字符路径限制，WiX / NSIS 预置到 `%LOCALAPPDATA%\tauri\` 缓存。
- 重新构建时复用已验证的草稿产物（`local-ready` 校验），Mac 与 Android 包不重出；官网重建改走 Mac 自托管 runner（新增 `website-self-hosted.yml`），托管额度耗尽也能更新官网。
- 点击官网首屏的 macOS、Windows 或 Android，直接查看对应平台的安装步骤。
- 手机菜单新增「下载与安装」，横屏时可以滚动菜单。常见问题补充了 Android 听写手势和权限说明。
- Android 保留在线识别与按需下载的微信离线，移除 Zipformer、Paraformer 和 Nemotron 入口。
- Mac 提供 Apple Silicon 和 Intel 独立安装包，桌面离线渠道保持可用。
- Mac 应用内更新按运行架构选择签名包，旧通用版继续通过原清单更新。
- 官网分别展示各平台的最新版本和下载入口。只更新某个平台时，其他平台仍可下载原来的安装包。
- 会议纪要预览支持表格、任务列表和代码块。链接和图片只显示文字，预览不会加载外部图片，复制时保留 Markdown 原文。
- 从早期 1.14.x 桌面测试版迁移到 1.0.0 时，请先备份数据，再手动安装一次。

### 各平台下载
- [macOS（Apple Silicon） v1.0.0](https://github.com/tianwening/saymint-releases/releases/download/v1.0.0/SayMint-1.0.0-arm64.dmg)
- [macOS（Intel） v1.0.0](https://github.com/tianwening/saymint-releases/releases/download/v1.0.0/SayMint-1.0.0-x64.dmg)
- [Windows（安装程序） v1.0.0](https://github.com/tianwening/saymint-releases/releases/download/v1.0.0/SayMint-1.0.0-x64-setup.exe)
- [Windows（MSI） v1.0.0](https://github.com/tianwening/saymint-releases/releases/download/v1.0.0/SayMint-1.0.0-x64.msi)
- [Android（arm64） v1.0.0](https://github.com/tianwening/saymint-releases/releases/download/v1.0.0/SayMint-1.0.0-android.apk)

macOS 安装包未公证，Windows 安装包未签名；首次安装时系统可能提示确认。

## 历史版本

- [v1.14.22](https://github.com/tianwening/saymint-releases/releases/tag/v1.14.22) · 2026-12-19
- [v1.14.21](https://github.com/tianwening/saymint-releases/releases/tag/v1.14.21) · 2026-12-17
- [v1.14.19](https://github.com/tianwening/saymint-releases/releases/tag/v1.14.19) · 2026-12-17
- [asr-models](https://github.com/tianwening/saymint-releases/releases/tag/asr-models) · 2026-12-17
