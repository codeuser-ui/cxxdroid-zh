# Cxxdroid 简体中文版（非官方汉化）

> ⚠️ **非官方项目，与作者 IIEC 无关，未经其授权。**
> 本项目只做界面文案的私人汉化，**不主张任何二进制版权**。
> 仅供个人学习自用，请支持原作者购买高级版。
> 权利人若认为本仓库侵权，请开 issue 或来邮件说明，**会立即删除仓库与 Release**。
> 自签名安装包会丢数据、无法从商店更新，风险自负。

给安卓上的 C/C++ IDE **CxxDroid**（`ru.iiec.cxxdroid`）做的简体中文界面补丁版。
只替换界面文案，不动代码、编译器和原生库。

## 下载

**[Releases → v6.0-zh.1](https://github.com/codeuser-ui/cxxdroid-zh/releases/latest)** · `Cxxdroid-6.0_arm64-zh.apk`（69 MiB，arm64）

装之前先看 [INSTALL.md](INSTALL.md)：**必须先卸载官方版，会丢项目和已装库**。

| 项目 | 值 |
| --- | --- |
| 上游版本 | 6.0_arm64（versionCode 1076） |
| 包名 | `ru.iiec.cxxdroid` |
| minSdk / targetSdk | 24 / 35 |
| APK 大小 | 72,262,150 字节（69 MiB） |
| SHA-256 | `1df1cdad2b621c6feee37c56f9d734a9a38865c893b02556d211824de9f9c6b1` |
| 签名证书 SHA-256 | `8A:49:8E:9D:5A:7C:82:9E:33:F2:38:A6:9E:59:EC:FF:0B:1B:86:A5:8C:EB:88:47:33:FC:23:B2:79:36:3C:D2` |

## 汉化了什么

- 界面文案 **728 条** 由英文译为简体中文（侧栏、设置、对话框、提示、报错、引导页、代码分析提示等）
- 保留并补齐原有 126 条库内中文（AndroidX / Material 的字符串）
- 应用名改为 **Cxxdroid 中文版**（英文环境仍显示 Cxxdroid）
- 覆盖 `values-zh-rCN`，跟随系统语言自动生效；系统为中文时无需任何设置

## 刻意没翻的部分

- 广告条（`Get AI powered IDE` 等）
- 技术名词与命令：`C`、`C++`、`Clang`、`Cling`、`Pastebin`、`libc++`、`SDL2`、编译参数
- 上游本来就显示成占位符的 `switch_widget`、`4 spaces`

详细术语和取舍见 [TRANSLATION.md](TRANSLATION.md)。

## 安装

需要先卸载官方版（签名不同），会丢失原有项目和已装库。步骤见 [INSTALL.md](INSTALL.md)。

## 已知限制

- 自签名，和官方商店签名的应用不能互相覆盖安装
- 应用商店里的更新会提示签名不一致；升级需要本项目的维护者重新出包
- 应用内购买（高级版）走 Google Play 校验，重签名后能否购买/恢复**未验证**；建议需要高级版就回官方版
- 只在 arm64 设备确认过（Android 16，targetSdk 35）；Android 7 及以上理论可用但未测

## 免责声明

本项目是非官方爱好者汉化，与 CxxDroid 作者 IIEC **没有任何关系**，不代表其认可。
二进制版权归原作者所有；请优先支持原作者购买高级版。
分发重打包 APK 的合规风险见 [NOTICE.md](NOTICE.md)，发 GitHub 前务必读一遍。

## 构建

打包流程、踩过的坑（`$` 开头资源名、`public.xml` 固定 ID、反斜杠转义）见 [BUILD.md](BUILD.md)。

> APK 体积 69 MiB，走 GitHub **Releases** 上传，不进 git（`.gitignore` 已忽略 `*.apk`）。
