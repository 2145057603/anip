# AniPulse

[下载最新版本](https://github.com/2145057603/anip/releases/latest)

本仓库发布 Android 安装包、SHA-256 校验值和更新说明。推送版本标签后由 GitHub Actions 校验并发布。
## AniPulse 0.12

新增「设置 → 图库网络」，可查看 VPN 和系统 HTTP 代理状态，并测试 ArtStation 与 Wallhaven 的作品列表和缩略图。

使用 Clash VPN 时先留空端口，点击「保存并测试」。如果连接失败，可填写手机上 Clash 的 HTTP 或混合端口。手动代理仅用于这两个图库。

### 安装包

- AniPulse-Phone.apk 为应用内更新使用的 ARM 通用包，约 24.38 MB。
- AniPulse-Phone64.apk 适用于 ARM64 手机。
- AniPulse-Phone32.apk 适用于 32 位 ARM 手机。
- AniPulse-MuMu.apk 适用于 x86_64 模拟器。

已在 MuMu 验证两个图库的连接，手机 VPN 模式仍待真机验证。

