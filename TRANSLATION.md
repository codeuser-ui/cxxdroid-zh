# 翻译说明

## 范围

- 源文件：`res/values/strings.xml`（869 条，其中 728 条为应用自有英文）
- 目标：`res/values-zh-rCN/strings.xml`，共 855 条（728 条新译 + 126 条原有库内中文 + `app_name`）
- 跟随系统语言生效：系统为中文（zh-CN / zh-Hans）时自动加载

## 术语表

| 英文 | 译法 |
| --- | --- |
| project | 项目 |
| file / folder | 文件 / 文件夹 |
| editor | 编辑器 |
| run | 运行 |
| build / compile | 编译 |
| terminal | 终端 |
| settings | 设置 |
| library | 库 |
| package | 软件包 |
| sample | 示例 |
| share | 分享 |
| autocomplete | 自动补全 |
| code analysis | 代码分析 |
| premium | 高级版 |
| storage access | 存储访问 |

按钮和菜单项尽量 2–4 个汉字，跟系统界面的说法保持一致。

## 保留英文

`C`、`C++`、`Clang`、`GCC`、`LLVM`、`Cling`、`Python`、`SDL2`、`Java`、`APK`、
`URL`、`JSON`、`XML`、`UTF-8`、`Android`、`Google Play`、`Pastebin`、`Vim`、
`Nano`、`Git`，以及所有编译参数、路径、版本号、许可证标识。

## 占位符与转义

- `%s`、`%1$s`、`%d`、`%1$d` 必须原样保留，顺序不能变
- 一条字符串里有多个非位置化 `%s` 时必须带 `formatted="false"`
- 反斜杠是资源转义符，原样保留，不要再加倍
- 字符串首尾有空格、或以 `@` / `?` 开头时要整条加双引号

## 校对与贡献

改 `translations/values-zh-rCN/strings.xml`（构建时拷到 `base/res/values-zh-rCN/`），
或直接提 issue 说明某个界面文案不对（附截图最快）。重新打包见 [BUILD.md](BUILD.md)。
