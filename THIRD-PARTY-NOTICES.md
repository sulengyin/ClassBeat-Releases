# 第三方组件声明

ClassBeat 桌面版使用下列开源组件构建。各组件的版权归其各自作者所有，并按其原始许可条款分发。本文件为概要声明；如与组件随附的许可文本不一致，以组件原始许可文本为准。

| 组件 | 用途 | 典型许可 |
|---|---|---|
| Tauri（含 tauri-plugin-updater 等官方插件） | 桌面应用外壳与更新 | Apache-2.0 / MIT |
| WebView2（Windows 系统组件） | Windows 界面渲染 | Microsoft 许可条款 |
| WKWebView / WebKit（macOS 系统组件） | macOS 界面渲染 | Apple 系统组件条款 |
| Rust 标准库及依赖 crate（serde、tokio、reqwest、axum 等） | 本机服务与更新校验 | Apache-2.0 / MIT |
| Node.js 运行时组件（仅构建与打包阶段） | 构建、测试、安装包制作 | MIT 等 |
| NSIS | Windows 安装与卸载程序 | zlib/libpng 许可 |
| Playwright（仅测试阶段） | 界面自动化验收 | Apache-2.0 |
| pinyin-pro（构建/页面依赖） | 中文拼音处理 | MIT |

说明：

- 软件不包含 GPL/AGPL 等要求公开衍生作品源码的组件；如后续版本引入新组件，将在本文件中更新。
- 部分字体、图标与音效由 ClassBeat 制作组自制或使用允许再分发的开放素材，不包含未获授权的商业素材。
- 系统组件（如 WebView2、WebKit）由操作系统提供，其许可与更新由系统厂商管理。

如对某组件的许可或归属有疑问，请通过本仓库 Issues 联系。