# Cloudreve4 RSD

**Cloudreve V4 的原生 Windows 桌面客户端。** 使用 Rust 与 GPUI 构建，提供原生传输队列、文件同步、媒体预览，以及可选的 Cloudreve 服务端迁移插件集成。

[变更记录](CHANGELOG.md) · [许可证](LICENSE)

![文件浏览](screenshots/files.png)

Cloudreve4 RSD 直接连接你自建的 Cloudreve V4 服务器。服务器始终是数据的唯一来源，本项目不托管账号、不收集遥测，也不在文件传输链路中插入中转服务。

这不是 Cloudreve Web UI 的 WebView 套壳。界面由 GPUI 原生绘制；WebView 仅用于隔离的验证码 / Passkey 辅助进程，OAuth 登录使用系统浏览器。

## 功能

- **文件**：分页浏览、面包屑、排序、虚拟列表、搜索、上传、新建文件夹、重命名、移动、复制、删除、直链、压缩包列表、最近文件、回收站。
- **预览**：图片、文本 / 代码高亮、Markdown、PDF（PDFium）、音频、视频（mpv）、HLS；不会把普通 `.ts` 文件误判为视频。
- **传输**：Range 断点续传下载、分片上传、暂停 / 恢复 / 重试、SQLite 任务持久化、并发与全局限速。
- **同步**：完整镜像、水合镜像（Windows Cloud Files 占位符）、仅上传、仅下载；冲突策略、排除规则、重置与诊断。
- **账号**：多站点 / 多账号、密码 / 验证码 / 两步验证、Passkey / Windows Hello、OAuth、扫码登录；每个账号独立 session、偏好、缓存与日志。
- **桌面**：托盘、关闭到托盘、开机自启、全局快捷键、完成通知、单实例、按账号保存窗口状态。
- **外观**：浅色 / 深色 / 跟随系统、六套配色、减少动效、界面密度、简体中文 / English。
- **数据迁移（可选）**：通过 Cloudreve 同源的 `cr4sync` 插件接入数据源、Storage、目录浏览、迁移任务、逐文件实时进度、权限和代理管理。

## 截图

| 文件 | 设置 |
| --- | --- |
| ![文件](screenshots/files.png) | ![设置](screenshots/settings.png) |

![迁移工作区](screenshots/migration.png)

更多截图请参考 `screenshots` 文件夹

## 环境要求

### 运行

- Windows 10 22H2 / Windows 11 x64
- Microsoft Edge WebView2 Runtime
- Microsoft Visual C++ 2015–2022 Redistributable x64
- Cloudreve V4.16+

### 构建

- Rust **stable**（Edition 2024，1.99+）
- Visual Studio 2022 Build Tools，包含 **使用 C++ 的桌面开发** 与 Windows SDK

## 从源码构建

```powershell
cargo build --release -p cloudreve4-rsd -p cloudreve4-captcha -p cloudreve4-plugin-webview --locked
```

构建脚本会把 `assets/runtime/pdfium.dll` 复制到目标目录，用于 PDF 预览；缺失时其余功能仍可用，仅 PDF 预览不可用。

`libmpv-2.dll` 是可选的运行时组件。由于 libmpv 使用 GPL 许可，仓库、发布包和安装包**均不附带**它。缺失时应用仍可正常启动，视频/音频预览会显示提示、目标目录和“打开所在文件夹”按钮。需要播放时，请下载 Windows x64 版 libmpv，把 `libmpv-2.dll` 放在 `cloudreve4-rsd.exe` 旁边，或用 `RSD_LIBMPV_PATH` 指向它。

### 安装包

```powershell
powershell -ExecutionPolicy Bypass -File installer\build-installer.ps1
```

安装包为 per-machine 安装，会检测 WebView2 与 VC++ 运行库，仅在缺失时安装 VC++ Runtime，不会强制重启。

### 演示模式

## 数据目录

默认位置：

```text
%APPDATA%\Cloudreve4RSD\
```

设置 `RSD_DATA_DIR` 环境变量, 可以使用其他目录。每个账号拥有独立的 `ui-prefs.json`、`tasks.db`、`native-sync.json`、缓存和日志。Windows 下账号 token 使用 DPAPI 保护；若加密失败，会回退为明文并记录警告。项目不收集遥测。

## 迁移插件

迁移页面是**远程插件**集成：迁移引擎与第三方网盘凭据都留在 Cloudreve 服务器，桌面端不会把凭据复制到本机。

插件与 Cloudreve 同源部署时，在 `设置 → 插件 → Cr4sync` 中启用即可。默认 API 基址为当前站点源 + `/api/v4/cr4sync/`，桌面端复用当前 Cloudreve access token。插件缺失或路径非默认时，迁移页会给出可操作的配置说明，而不是原始网络错误。

插件至少提供 health/meta、sources、Storage、目录浏览、任务、逐文件状态和 SSE 流。插件缺失或路径错误时，客户端会显示配置提示。

## 媒体处理插件

## 支持平台

| 平台 | 状态 | 说明 |
| --- | --- | --- |
| Windows 10 22H2 / 11 x64 | **支持** | 主要发布目标 |
| Windows ARM64 | 未发布 | 交叉编译未验证 |
| Linux x64 | 未发布 | `crates/sync-linux` 存在，但桌面版仅面向 Windows |
| macOS | 未发布 | 本仓库没有 macOS 桌面目标 |

## 版本与发布

Cargo workspace 版本是唯一事实来源，UI、安装包和构建元数据都从 `Cargo.toml` 读取。当前版本为 **1.0.0-beta.1**，发布 tag 为 `v1.0.0-beta.1`。

发布流程：

1. 更新 `Cargo.toml` 与 `CHANGELOG.md`。
2. 运行上述质量门禁。
3. 提交并创建 annotated tag：`git tag -a v1.0.0-beta.1 -m "Cloudreve4 RSD v1.0.0-beta.1"`。
4. 推送 tag，由 release workflow 构建并发布。

## 已知限制

- **目前仅支持 Windows。** Linux 同步代码尚未进入发布，也没有在真实 Cloudreve 环境中验证。
- **安装包未签名。** Windows SmartScreen 可能提示风险；请对照 Release 页面提供的 SHA-256。
- **暂不支持自动更新。** 升级需要手动下载新的便携包或安装包。
- **迁移依赖插件。** 未部署 `cr4sync` 的站点会显示配置提示，其余功能不受影响。
- **HLS / 编解码依赖服务端与 mpv。** 直链被用户组禁用时只能回退到签名下载地址；视频编解码能力取决于本地 `libmpv-2.dll` 与系统 GPU。
- **完整同步有冷启动窗口。** 初始全量同步期间不要修改本地同步根目录；进入持续监听后才会记录新的本地变化。
- **用户内容不翻译。** English 模式下 UI、标签、空状态和设置会翻译；文件名、文件夹名、分享标题、用户组和服务端返回的消息保持原文。
- **非 OSI 开源许可证。** 源码基于 PolyForm Noncommercial 1.0.0 提供，商业使用需要单独授权。

## 已知行为

- 0 字节文件不会同步。
- 点开头的文件 / 文件夹不会同步。
- 水合镜像占位符在客户端退出后消失，下次启动时重建。
- 远程删除只会删除仍与同步映射一致的本地文件；有修改、冲突或被排除规则覆盖的文件会保留并报告。开启隔离区后，远端删除的本地副本会先移入隔离区，可在同步页恢复，过期后自动清理。
- 本地删除不会同步到服务端；下次扫描会重新下载远程文件。
- `RSD_INSECURE_TLS=1` 仅用于本地自签名测试服务器，不建议用于正式环境。

## 故障排查

| 现象 | 检查 |
| --- | --- |
| 提示当前站点不支持 cr4sync 插件 | 部署插件，或在 `设置 → 插件 → Cr4sync` 填写正确的 Plugin Server / API Path 后重新启用 |
| PDF 空白 | 确认 `pdfium.dll` 与 exe 同目录，或设置 `RSD_PDFIUM_PATH` |
| 视频无画面 / 无声音 | 确认 `libmpv-2.dll` 存在且 mpv 支持该编码 |
| 提示缺少 libmpv-2.dll | 把 x64 的 `libmpv-2.dll` 放到 `cloudreve4-rsd.exe` 旁边；预览提示框里有“打开所在文件夹” |
| HLS 返回 `40007` | 服务端拒绝了直链，客户端会回退到签名下载地址；若仍失败请检查用户组下载策略 |
| 验证码 / Passkey 窗口打不开 | 确认 `cloudreve4-captcha.exe` 与主程序同目录；安装包会包含该 helper |
| 登录后显示 Disconnected | 检查代理与 TLS；`RSD_INSECURE_TLS=1` 仅用于本地自签名测试 |
| 同步无法开始 | 完整同步需要预演并二次确认，这是有意的安全设计 |
| SmartScreen 拦截安装包 | 构建未签名，请核对 SHA-256 后再运行 |

日志位于 `%APPDATA%\Cloudreve4RSD\data\<server>\<account>\logs\`。反馈问题时请附上相关 `rsd.log.*` 或 `sync.log.*`。

## 安全

- 不要提交真实服务器地址、token、cookie、账号文件或日志。
- 安全问题请通过 GitHub 私有 security advisory 报告，不要公开 issue。
- `RSD_INSECURE_TLS=1` 会关闭证书校验，严禁用于生产服务器。
- 迁移插件只在服务器侧接收 Cloudreve token；桌面端不会把第三方网盘凭据发给插件。

## 贡献

1. 从 `main` 创建主题分支。
2. 保持改动聚焦，行为变更补充测试。
3. 提交前运行 `cargo fmt --all`、Clippy（`-D warnings`）和工作区测试。
4. UI 改动请在 PR 中附截图或录屏。

## 许可证

Cloudreve4 RSD 基于 [PolyForm Noncommercial License 1.0.0](LICENSE) 提供源码。允许非商业使用、修改和分发；商业使用需要单独授权。

Cloudreve、Cloudreve V4 及相关标识归其各自权利人所有。本项目与 Cloudreve 官方无隶属关系。

PDFium、WebView2 等第三方组件遵循各自许可证，见 [`installer/THIRD-PARTY-NOTICES.txt`](installer/THIRD-PARTY-NOTICES.txt)。libmpv 需要用户自行获取，发布包不附带。
