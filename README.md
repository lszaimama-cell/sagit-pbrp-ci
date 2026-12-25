# sagit PBRP CI（Android 16/17 / Linux 4.19）

用 GitHub Actions 给小米 6（sagit）编 PitchBlack Recovery Project（PBRP 4.0，基于
TWRP 3.7.1_12 / android-12.1），复用 [sagit-twrp-ci](https://github.com/lszaimama-cell/sagit-twrp-ci)
的设备树、4.19.325 内核、Android 16/17 动态 fstab、启动 LOGO 与主题色。

## 和 TWRP 版的关系

- 设备树：`xiaomi-msm8998-devs/twrp_device_xiaomi_sagit`（android-12.1），构建时把
  product 从 `twrp_sagit` 改成 PBRP 要求的 `pb_sagit`（PBRP 的 Android.mk 用 `subst pb_,` 取机型名）
- 内核：与 TWRP 版相同的 4.19.325 `Image.gz-dtb`（从 `sagit-twrp-ci` 仓库/Release 获取）
- fstab：与 TWRP 版相同，Android 17 = FBE v2 + `/metadata`，Android 16 = FBE v1（`ice`）
- 启动 LOGO：复用 `sagit-twrp-ci/splash/splashlogo.png` 和 `splash.xml`；因为 PBRP 主题没有
  `RobotoCondensed-Regular.ttf`，构建时把 TWRP 的字体和 `splashteamwin.png` 一起拷进 PBRP 主题
- 主题色：把 PBRP `gui/theme/portrait_hdpi/ui.xml` 的强调色从 `#0090CA` 改成 `#72A1BF`
  （accent_color / accent_color_semitransparent / highlight / ctrlhighlight）
- 版本串：`variables.h` 的 `TW_VERSION_STR` 追加 `-Rosemary`，首页显示 `PBRP-3.7.1_12-Rosemary`，
  splash 文本显示 `Recovery Project 3.7.1_12-Rosemary`

## 补丁

从 `sagit-twrp-ci/patches` 原样应用（PBRP 的 vold 源码与 TWRP 完全一致，recovery 的
`partition.cpp` 也一致）：

- `0001-vold-fix-default-password-and-spblob-padding.patch`
- `0004-vold-copy-keystore-wal-files.patch`
- `0005-vold-reinstall-fscrypt-keys-idempotently.patch`
- `0009-vold-cache-systemwide-keys.patch`
- `0003-recovery-reload-fscrypt-keys-on-data-mount.patch`
- `0008-recovery-speed-up-data-size.patch`

PBRP 源码与 TWRP 有差异，下面几处重新基于 PBRP 源码打了补丁（`pbrp-patches/`）：

- `0001-partitionmanager-reinit-fscrypt-keys.patch`：`Decrypt_Device()` 里 `Mount_By_Path("/data", true)`
  之后重新 `android::keystore::Decrypt_DE()`（对应 TWRP 的 0002）
- `0002-twrp-dynamic-fstab-a16-a17.patch`：PBRP 的 `twrp.cpp` 里加 Android 16/17 检测，
  切换 `/etc/twrp-a16.fstab`；**另外在 A16 时把 `/etc/recovery.fstab` 也换成 `recovery-a16.fstab`**，
  因为 TWRP/PBRP 的 vold 走 `fs_mgr::ReadDefaultFstab()` 读的是 `/etc/recovery.fstab`，
  不换的话 A16 仍会按 `:v2` 去解密 `fileencryption=ice` 的 data
- `0003-theme-accent-72A1BF.patch`：PBRP 主题强调色 `#0090CA` → `#72A1BF`
- `0004-variables-version-rosemary.patch`：版本串追加 `-Rosemary`

## 构建

Actions → `Build PBRP for sagit (Android 16/17 / Linux 4.19)` → Run workflow。
构建约 50～60 分钟，产物 artifact：`pbrp-sagit-android16-17-4.19/recovery.img`。

## 已知风险

- 尚未在真机测试 PBRP 版本；TWRP 版本已实测 PIN 解密、充电、第一屏
- PBRP 的 `vendor/pb/config/common.mk` 里 `MAINTAINER` 依赖官方设备列表，非官方构建为空；
  版本串里已带 `-Rosemary`
- 非官方 PBRP，仅供测试
