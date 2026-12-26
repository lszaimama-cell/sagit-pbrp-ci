# sagit PBRP CI（Android 16/17 / Linux 4.19）

用 GitHub Actions 给小米 6（sagit）编 PitchBlack Recovery Project（PBRP 4.0，基于
TWRP 3.7.1_12 / android-12.1），复用 [sagit-twrp-ci](https://github.com/lszaimama-cell/sagit-twrp-ci)
的设备树、4.19.325 内核、Android 16/17 动态 fstab 和解密补丁。

## 与 TWRP 版的区别

- 启动页保留 PBRP 自己的 `splash.xml` 布局、字体和 `#191919` 背景，只把 logo 图片
  (`splashlogo.png` / `splashteamwin.png`) 换成 sagit-twrp-ci 里的家猫图；
  启动页底部署名由 `Design by @AlexBesida` 改成 `Design by Rosemary`
- 双色调强调色：主色 `#72A1BF` + 副色 `#5A8FAE`
  - 主页顶部 256px 标题栏：0~100 用主色、100~256 用副色
  - 主页 6 个大按钮、重启页选项按钮（main_button_half_height_new 样式）也使用双色调副色 `#5A8FAE` 填充，无描边
  - 其它页面只保留顶部 72px 主色状态栏 + 8px 副色细线，不再盖住 power_logo / 标题栏
  - tabs、滚动条、列表高亮、按钮按下高亮、分隔线/光标/下划线都用这两个色调
- 主页底部精简：去掉「PBRP 特色功能 / 自定义 / 自定义PBRP Rec」三行文字和原来两行文字按钮，
  改为一行 8 个等距小图标（110×110，`#5A8FAE` 圆角底，无描边）：设置、电源、关于、工具、控制台、
  手电筒、自定义、终端
- 简体中文：补全 `zh_CN.xml` 缺失的 220 条翻译；分区名（System / Vendor / Boot / Cache /
  Data / Recovery / Android Secure / Dalvik / SD-EXT / Adopted Data）保持英文不翻译；
  中文字体缩放从 100 调到 90，缓解文字拥挤
- 全部小图标按钮改用大按钮同款 `#5A8FAE` 纯色背景（无描边）：底部返回/主页/控制台导航键
  （`back.png` / `home.png` / `console_button.png` / `kb_show.png` / `kb_hide.png`）、
  工具页和安装队列按钮（`main_button_tools` / `main_button_install_page` /
  `main_button_install_done`）、筛选/FAB 按钮（`install_filter_FAB` / `fab_selectfolder`）、
  手电按钮、排序/图案卡片按钮以及通用半高按钮
- 物理导航键（非音量键）：小米 6 指纹 Home 键上报 Linux KEY_HOME(102)，映射为
  KEY_HOMEPAGE(172) 以触发主题的 `<touch key="home"/>`；左侧菜单/最近任务键上报
  KEY_MENU(139)，按下时打开 PBRP 的侧滑控制台；右侧返回键保持 KEY_BACK(158) 原有行为。
  音量上/下键不再做焦点环导航（已撤回上一版 0006 补丁）
- 版本串 `PB_BUILD` / `TW_VERSION_STR` 为 `4.0-Rosemary`，主页显示 `PBRP-4.0-Rosemary`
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

- `0001-partitionmanager-reinit-fscrypt-keys.patch`：`Decrypt_Device()` 挂载 /data 后重新 `Decrypt_DE()`
- `0002-twrp-dynamic-fstab-a16-a17.patch`：Android 16/17 动态 fstab；A16 时同时替换
  `/etc/recovery.fstab`（vold 的 `fs_mgr::ReadDefaultFstab()` 读这个文件）
- `0003-theme-dual-tone.patch`：双色调主题（含大按钮背景）、主页 8 图标栏、其它页面顶部 72+8 色带
- `0004-variables-version-rosemary.patch`：版本 `4.0-Rosemary`
- `0005-zh_CN-translations.patch`：补全简体中文（分区名保持英文、字体缩放 90）
- `0006-physical-key-navigation.patch`：物理导航键修复（`hardwarekeyboard.cpp`：KEY_HOME→KEY_HOMEPAGE，KEY_MENU 打开控制台）

## 构建

Actions → `Build PBRP for sagit (Android 16/17 / Linux 4.19)` → Run workflow。
产物 artifact：`pbrp-sagit-android16-17-4.19/recovery.img`。

## 已知限制

- 物理导航键进入文件列表/滑块等需要触摸；文件列表页的 Home/Back 行为由主题各页面定义
- 尚未在真机测试 PBRP 版本；TWRP 版的 PIN 解密已实测
- 非官方 PBRP 构建，仅供测试
