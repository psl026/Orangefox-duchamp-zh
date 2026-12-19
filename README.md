# OrangeFox R12.0 duchamp 官方中文版

Redmi K70E / POCO X6 Pro (duchamp) 的 OrangeFox Recovery，
用 OrangeFox 官方源码 + 社区设备树云编译，开启官方中文。

## 下载

Releases 页面。

## 刷入

前提：解锁 BL，系统在 B 槽

    fastboot flash vendor_boot_b recovery.img
    fastboot reboot recovery

进 rec：Settings → Regional → Language → 简体中文

## 注意

- 只刷 vendor_boot，别碰 lk
- 刷前备份原版橙狐镜像；刷坏就刷回去
- 系统更新会覆盖 vendor_boot

## 构建方式

GitHub Actions 自动构建，流程见 `.github/workflows/build.yml`。
核心改动只有一行：把设备树 `BoardConfig.mk` 里的
`TW_EXTRA_LANGUAGES := false` 改成 `true`。

## 来源与许可

- OrangeFox Recovery (GPLv2): https://gitlab.com/OrangeFox/bootable/Recovery (fox_16.0)
- OrangeFox Manifest: https://gitlab.com/OrangeFox/Manifest (fox_16.0)
- Device tree: https://github.com/Dip184/android_device_xiaomi_duchamp (orangefox-14.1)

镜像可由此仓库的 workflow 完整复现。
