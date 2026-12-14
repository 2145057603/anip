# AniPulse

[下载最新版本](https://github.com/2145057603/anip/releases/latest)

本仓库发布 Android 安装包、SHA-256 校验值和更新说明。推送版本标签后由 GitHub Actions 校验并发布。
## AniPulse 0.11

- 首页新增 ArtStation、Wallhaven 和摄影频道，支持混合推荐、连续加载和失败重试。
- 优化频道导航，移除首页本地样图，保留离线标签库。
- 精简安装包并保留原图画质。

### 选择安装包

- AniPulse-Phone64.apk 适用于 ARM64 手机，约 15.65 MB。
- AniPulse-Phone32.apk 适用于 32 位 ARM 手机，约 15.17 MB。
- AniPulse-Phone.apk 兼容以上两种架构，约 24.35 MB。应用内更新使用此包。
- AniPulse-MuMu.apk 适用于 x86_64 模拟器，约 15.89 MB。ArtStation 和 Wallhaven 优先使用模拟器本地 7897 端口的 HTTP 代理。

在线图库可用性取决于网络。手机包已校验签名，尚未在实体手机上验证。


