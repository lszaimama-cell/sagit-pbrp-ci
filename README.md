# sagit PBRP CI（Android 16/17 / Linux 4.19）

用 GitHub Actions 给小米 6（sagit）编 PitchBlack Recovery Project（PBRP 4.0，基于
TWRP 3.7.1_12 / android-12.1），复用 [sagit-twrp-ci](https://github.com/lszaimama-cell/sagit-twrp-ci)
的设备树、4.19.325 内核、Android 16/17 动态 fstab 和解密补丁。

## 和 TWRP 版的区别

- 启动页保留 PBRP 自己的 `splash.xml` 布局和字体，只把 logo 图片
  (`splashlogo.png` / `splashteamwin.png`) 换成 sagit-twrp-ci 里的那张家猫图
- 主题强调色改成和 TWRP 版一致的 `#72A1BF`：顶部标题栏、tabs、分隔线/光标、高亮等
- 补全 `zh_CN.xml` 缺失的 220 条中文翻译，并修正 18 条遗留英文
- 版本串 `PB_BUILD` / `TW_VERSION_STR` 改成 `4.0-Rosemary`，首页显示 `PBRP-4.0-Rosemary`
- 其余与 TWRP 版一致：4.19.325 内核、Android 16/17 动态 fstab、FBE 解密补丁、
  `TW_DEFAULT_LANGUAGE := zh_CN`、电池节点 `/sys/class/power_supply/battery`

## 补丁

从 `sagit-twrp-ci/patches` 原样应用：

- `0001-vold-fix-default-password-and-spblob-padding.patch`
- `0004-vold-copy-keystore-wal-files.patch`
- `0005-vold-reinstall-fscrypt-keys-idempotently.patch`
- `0009-vold-cache-systemwide-keys.patch`
- `0003-recovery-reload-fscrypt-keys-on-data-mount.patch`
- `0008-recovery-speed-up-data-size.patch`

PBRP 专用补丁（`pbrp-patches/`）：

- `0001-partitionmanager-reinit-fscrypt-keys.patch`：`Decrypt_Device()` 挂载 /data 后重新
  `Decrypt_DE()`
- `0002-twrp-dynamic-fstab-a16-a17.patch`：Android 16/17 动态 fstab；A16 时同时把
  `/etc/recovery.fstab` 换成 A16 版本（vold 的 `fs_mgr::ReadDefaultFstab()` 读这个文件）
- `0003-theme-accent-72A1BF.patch`：PBRP 主题 `#72A1BF` 强调色（标题栏、tabs、highlight 等）
- `0004-variables-version-rosemary.patch`：版本 `4.0-Rosemary`
- `0005-zh_CN-translations.patch`：补全简体中文翻译

## 构建

Actions → `Build PBRP for sagit (Android 16/17 / Linux 4.19)` → Run workflow。
产物 artifact：`pbrp-sagit-android16-17-4.19/recovery.img`。

## 已知风险

- 尚未在真机测试 PBRP 版本；TWRP 版的 PIN 解密已实测
- 非官方 PBRP 构建，仅供测试
