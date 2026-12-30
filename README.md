# ClassBeat · 班级节律屏 —— 官方发行仓库

![ClassBeat](assets/brand.png)

本仓库是 **ClassBeat 班级节律屏** 桌面版的官方下载与更新记录仓库，只存放公开发布的安装包、更新包、校验清单和公开说明，不包含软件源代码。

## 下载

前往 [Releases](../../releases) 页面选择版本：

| 系统 | 首次安装包 | 自动更新包 |
|---|---|---|
| Windows x64 | `ClassBeat_<版本>_x64-setup.exe`（NSIS） | 随 Release 提供的 `.sig` 与校验清单 |
| macOS Apple 芯片（arm64） | `ClassBeat_<版本>_aarch64.dmg` | `ClassBeat_<版本>_aarch64.app.tar.gz` + `.sig` |
| macOS Intel（x86_64） | 仅在明确提供对应构建时支持 | 对应 `.app.tar.gz` + `.sig` |

每个正式版本附带 `SHA256SUMS` 与签名构建清单（`latest.json`），用于核对文件完整性与签名。

## 系统提示说明

- Windows 安装包未购买 Authenticode 代码签名证书，首次运行时系统可能提示“未知发布者”或“Windows 已保护你的电脑”。请核对文件名与 SHA256 后选择“仍要运行”。**请勿关闭系统全局安全防护。**
- macOS 版使用 ad hoc 签名，未做 Developer ID 签名和公证。首次打开如被拦截，请在“系统设置 → 隐私与安全性”中仅允许本次打开，**不要关闭整个“门禁”功能**。
- 更新包始终带有独立的 Tauri 包签名和更新策略签名，客户端会在安装前校验签名与摘要。

## 更新与兼容

- 支持 7 天试用、基础模式、1/3/5 台永久版用户更新；更新不占新席位、不重置试用、不要求订阅。
- 更新服务不可用时，本地课堂和有效授权继续正常工作。
- 旧版本（公开仓库 v0.6.2 及之前）的更新入口在 `sulengyin/ClassBeat`，后续版本通过独立更新策略服务分发；若无法自动发现，可从本仓库手动下载一次过渡版完成迁移。

## 公开文档

- [更新记录](CHANGELOG.md)
- [软件许可](LICENSE.md) · [商业许可条款](COMMERCIAL-LICENSE.md)
- [第三方声明](THIRD-PARTY-NOTICES.md)
- [隐私政策](PRIVACY.md)

---

ClassBeat 制作组 · 仅通过本仓库发布正式桌面版