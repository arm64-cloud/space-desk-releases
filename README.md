# Space Desk for macOS

面向 Apple Silicon Mac 的测试版下载，要求 macOS 14 或更高版本。此仓库仅存放发布说明、安装包和签名更新清单。

**测试版使用 Apple Development 签名，尚未经过 Apple 公证。** macOS 可能阻止从浏览器下载的应用首次打开。请保持系统安全设置开启。

## 选择安装包

从 [最新版本](https://github.com/arm64-cloud/space-desk-releases/releases/latest) 的 Assets 下载对应 ZIP，解压后将应用移至可写的应用程序目录。请在同一台 Mac 上只运行一种被控服务。

| 文件 | 适用场景 |
| --- | --- |
| `SpaceDesk-…-macOS-arm64.zip` | 个人版 `Space Desk.app`，可发起远控和接受协助 |
| `sda-…-macOS-arm64.zip` | 企业部署版 `sda.app`，需要独立配置和组织接入 |
| `SHA256SUMS` | 校验下载的文件 |
| `appcast.xml` 和 `sda-appcast.xml` | 两款应用各自的 Sparkle 更新清单，由应用自动读取 |

## 测试更新

首次测试请在[发布历史](https://github.com/arm64-cloud/space-desk-releases/releases)中选择 Build 68。打开后保持网络连接，应用会检查更新，在远控会话结束后安装新版并重新启动。个人版需保持主控运行，可在应用菜单中「检查更新…」。企业版可使用菜单栏的 sda 菜单。两款应用都可关闭「空闲时自动安装更新」。

切换版本前，请在菜单栏选择「完全退出 Space Desk」或「退出 sda」。个人版开启被控时，完全退出需要本机身份验证。⌘Q 仅退出个人版主控。
