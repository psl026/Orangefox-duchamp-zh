# OrangeFox duchamp 中文版 云构建

## 用法
1. 在 GitHub 新建仓库（Public 或 Private 都行）
2. 把本目录所有文件上传（保持 `.github/workflows/build.yml` 的目录结构）
3. 进仓库 → Actions → 左侧 "Build OrangeFox duchamp zh_CN" → Run workflow
4. 等 1–2 小时，构建完成后在该次运行页面底部下载 artifact `OrangeFox-duchamp-zh`
5. 得到 recovery.img，用 fastboot 刷入 vendor_boot 对应槽位

## 说明
- 使用 OrangeFox 官方 `twrp-default.xml` manifest（fox_16.0）+ duchamp 设备树（orangefox-14.1）
- 编译时把 `zh_CN.xml` 和思源黑体 SC 子集放进 `bootable/recovery/twres/`
- 产物是正规编译的镜像，AVB/布局由构建系统处理，不会像外部改包那样循环

## 可能遇到的问题
- lunch 名称不对：控制台里跑 `source build/envsetup.sh && lunch` 查看可用项
- 磁盘不足：workflow 已含 free-disk-space 步骤
- 设备树与 fox_16.0 不兼容：换设备树分支，或把 manifest 换成作者用的版本
