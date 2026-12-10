# 构建说明（可复现）

## 需要的东西

- 原版 APK（从已安装设备 `pm path ru.iiec.cxxdroid` 拉出，或官方渠道同版本包）
- JDK 17、apktool 2.7（解码用）
- **Android build-tools 34 的 aapt2 / zipalign**：Google 只发 x86_64 版，arm64 机器上用
  `qemu-user-static` + `libc6:amd64 libc++1:amd64` 跑
- 设备自己的 `framework-res.apk`（`/system/framework/framework-res.apk`），用来解析
  Android 16 的资源表；老版本 aapt2 / Debian 自带 aapt 都读不了

## 步骤

```sh
apktool d -s -f -o base original.apk        # -s：不动 dex

# 1) 把 release/translations/values-zh-rCN/strings.xml 放进 base/res/values-zh-rCN/
# 2) 重命名所有以 $ 开头的资源文件（apktool 拆 aapt:attr 时会生成 $avd_*、$emoji_* 等），
#    同步改 public.xml 和所有 @drawable/$xxx 引用：
#    $foo -> inner_foo
# 3) 给多占位符字符串补 formatted="false"
# 4) 编译 + 链接（用设备 framework-res.apk 当 -I）
aapt2 compile --dir base/res -o compiled.zip
aapt2 link -o out.apk -I framework-res.apk --manifest base/AndroidManifest.xml \
  --min-sdk-version 24 --target-sdk-version 35 \
  --version-code 1076 --version-name 6.0_arm64 flats/*.flat
# 5) 用原包重组：保留 classes*.dex、lib/、assets/，替换 res/ 和 resources.arsc
# 6) 对齐 + 签名
zipalign -p -f 4 unsigned.apk aligned.apk
apksigner sign --ks cxxdroid-zh.jks --out Cxxdroid-6.0_arm64-zh.apk aligned.apk
```

## 为什么这么做（踩过的坑）

- **资源 ID 必须和原版完全一致**，否则 dex 里的 `R.id` 跑偏直接崩。`res/values/public.xml`
  里固定了 5185 个 ID，重新 link 后要逐条比对（`aapt2 dump resources` 两边 diff）。
  本项目结果：5185 个资源 ID 全部一致。
- `$` 开头的资源名会被 aapt2 拒绝（`invalid entry name`），只能改名并同步所有引用；
  改名后 ID 由 `public.xml` 保证，不会变。
- 一条字符串里有两个 `%s` 却没 `formatted="false"` 会编译失败。apktool 解码时会丢掉这个属性。
- 反斜杠是转义符：`"\\t ..."` 这种原样写回即可，**不要**再转义一遍，否则工具栏符号
  会显示成 `\\\"\\\\\\\\t`。
- 布局里 `<view class="com.google.android.material.appbar.AppBarLayout$ScrollingViewBehavior">`
  这种 `$` 是**类名分隔符**，批量替换 `$` 会把它改成
  `AppBarLayoutinner_ScrollingViewBehavior`，启动直接 `ClassNotFoundException` 崩溃。
- 用 aapt2 重编资源时不要带上原始 `res/` 里 apktool 生成的两份同名文件（`$x` 与 `inner_x`），
  否则资源表会多出 215 条、ID 全乱。

## 出新版（升级）

1. 解新的 base APK，同步 `strings.xml`（新增字符串补翻译）
2. **versionCode 必须大于上一版**（官方 1076，我们的包从 1077 起递增）才能覆盖安装
3. 用**同一个** `cxxdroid-zh.jks` 签名，否则用户又得卸载重装
4. 密钥丢了就等于不能升级，务必单独备份

## 已验证环境

- 打包：Ubuntu 24.04 (proot, arm64)，JDK 17.0.21，apktool 2.7.0，
  build-tools 34.0.0 (aapt2 2.19-10229193) 经 qemu-x86_64 运行
- 目标设备：Android 16，arm64，4096 页，targetSdk 35
- 验证：安装后侧栏、设置四栏、编辑器工具栏均为中文，无崩溃
