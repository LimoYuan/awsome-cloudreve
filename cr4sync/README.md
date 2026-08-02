# cr4sync

Cloudreve v4 迁移插件 —— 将第三方网盘/对象存储数据**单向迁移**到自部署的 Cloudreve 实例。

📖 **在线文档**: [https://cr4sync-doc.c8.ee](https://cr4sync-doc.c8.ee)

<img src="screenshots/preview.webp" alt="preview" width="100%">

<div align="center">
  <img src="screenshots/overview.png" width="32%" alt="overview">
  <img src="screenshots/drivers.png" width="32%" alt="drivers">
  <img src="screenshots/migrate-info.png" width="32%" alt="migrate-info">
</div>

> 更多截图见 [screenshots/](screenshots/) 目录。

## 能力

**CLI 模式**: 纯命令行, 适合管理员/站长在自己的 NAS/服务器上跑大规模迁移——真流式管线 (不落盘) + 断点续传 + 端到端一致性校验。

**Server 模式** (`cr4sync serve`): 把迁移能力以 HTTP API 形式暴露给多个 cloudreve 普通用户——Web UI 操作, 鉴权透传 cloudreve (同源用户免登录, 独立部署自带账密/2FA/扫码), 行级隔离, SSE 进度推送。

## 安装
**请加群 [Cloudreve4_flutter](https://t.me/+5WmnI6TkICgwZTc1) 获取二进制或者deb安装包**

## 支持的源端 driver

| Driver | 说明 |
|---|---|
| 百度网盘 | OAuth (oob 授权码), 内置公开应用 (可换独享) |
| OneDrive | OAuth, 自备 Azure 应用(未测试, 占位, 暂无完善计划) |
| 阿里云盘 | 中转模式 (推荐, 免申请第三方开发者应用) / 直连 OAuth |
| S3 兼容存储 | AWS S3 / MinIO 等, 静态凭证 |
| 阿里云 OSS | 静态凭证 |
| 腾讯云 COS | 静态凭证 |
| PikPak | 账密登录 (非 OAuth), 支持代理 |
| WebDAV | 通用网盘兜底, Basic/Digest/Anonymous |
| Cloudreve | 源端 cloudreve 实例作为迁移源 |

## 安装

### 1. deb 包安装 (推荐, 自动管理 systemd 服务)

```bash
# 下载 deb 包后
sudo apt install ./cr4sync_x.x.x_amd64.deb

# 完成后二进制在 /opt/cr4sync/cr4sync, 软链接 /usr/local/bin/crs
# 编辑配置
sudo vim /opt/cr4sync/cr4sync.toml
# 启动服务
sudo systemctl enable --now cr4sync
```

### 2. 预编译二进制

从 GitHub Releases 下载对应平台的 `cr4sync` 二进制, 赋予执行权限即可:

```bash
chmod +x cr4sync
./cr4sync --help
# CLI 模式下建议配置软链接, 比如
sudo ln -sf /path/cr4sync /usr/local/bin/crs
```

## `CLI` 快速开始

```bash
# 1. 登录 cloudreve (迁移时需要)
crs login --mail you@example.com --passwd '••••••'
crs login --qr                    # 或扫码登录

# 2. 初始化配置 (首次)
crs config init

# 3. 编辑 cr4sync.toml 配置源端 driver + storage 实例
#    完整配置文件参考: https://cr4sync-doc.c8.ee/config/example

# 4. 源端 driver 登录 (以百度为例)
crs login --baidu

# 5. 跑迁移
crs mgr -s main-baidu
```

## 常用命令

| 命令 | 说明 |
|---|---|
| `crs login` | 账密/2FA/扫码/百度 OAuth/阿里云盘/PikPak/Cloudreve 登录 |
| `crs mgr -s <name>` | 跑迁移 (按 `[[storage]]` 实例) |
| `crs serve` | 启动 HTTP API 服务 (Web UI) |
| `crs ls [target]` | 列目录, 支持 `cloudreve://` / `baidu://` / `<storage>://` |
| `crs config init` | 初始化配置文件 |

## 配置文件示例

```toml
# cr4sync serve 监听 (仅 serve 子命令需要)
[serve]
# address = "127.0.0.1"
# port = 5731

# Cloudreve 目标端连接 (CLI 与 serve 都依赖)
[serve.cr4]
server_url = "https://demo.cloudreve.org"

# 一个 [[storage]] 段 = 一个迁移实例
[[storage]]
name        = "main-baidu"
driver      = "baidu"
root_path   = "/我的资源"
target_path = "cloudreve://my/baidu-backup"
parallelism = 1
rate_limit  = 3
```

更多配置选项见在线文档: [完整配置示例](https://cr4sync-doc.c8.ee/config/example)

## Server 模式 (Web UI)

### 1. 最小启动配置文件示例:
```toml
[serve]
address = "0.0.0.0"  # 未指定缺省回环地址, 自行按需更改, 比如 0.0.0.0
# port    = 5731   # 未指定缺省 5731, 可以自行指定端口

[serve.cr4]
# 必填, 你的 Cloudreve 后端地址, 必须填写域名, 需校验 license
# 与cr同内网机器可将域名在 /etc/hosts 中添加映射到 cloudreve 机器的内网ip
# 与cr同机器可将域名在 /etc/hosts 中添加映射到 127.0.0.1 (以实际为准, 容器运行cr场景下自行调整)
server_url = "https://cloudreve.example.com"  
# server_port     = 443
# server_api_path = "/api/v4"

[log]
# server_log_path = "./logs/server.log"

[license]
# 缺省路径, 得到license文件将其重命名为 license.lic 放到二进制同路径的 credential 目录下
# 也可以手动指定路径
# path = "./credential/license.lic"  
```

### 2. systemd 运行

配置文件调整好后, 如果deb安装, 可启动服务 `sudo systemctl enable --now cr4sync` 然后访问 `http://公网ip:5731/extensions/cr4sync` 进入 Web UI (内嵌前端 SPA)

### 3. 终端直接运行

```bash
crs serve                # 默认 127.0.0.1:5731
crs serve --port 8080    # 支持命令行参数自定义端口(此时配置文件中指定的端口不生效)
```

访问 `http://公网ip:8080/extensions/cr4sync` 进入 Web UI (内嵌前端 SPA)

两种部署形态, [详情参考](https://cr4sync-doc.c8.ee/server/deploy):
- **同源扩展** (推荐): 与 cloudreve 同域名, nginx 反代, 已登录cloudreve的浏览器, 用户复用 cloudreve 登录态, 无需登录.
- **独立部署**: 独立端口, 自带账密/2FA/扫码登录。

## License

cr4sync 需要 license 授权 (`migrate` / `sync` / `serve` 子命令)

1. serve 默认从 `./credential/license.lic` 读取 license 文件, deb+systemd 应放到 `/opt/cr4sync/credential/license.lic`

2. cli 读取路径受 `cli_base_data_dir` 配置项管控, 如果为 user , 则从 `$HOME/.cr4sync/credential/license.lic` 查找, 如果注释, 则以 crs/cr4sync 执行目录为基点查找: `./credential/license.lic`

3. 如果同时使用 `serve` 和 `cli` 建议配置文件 `[license].path = /xxxx/license.lic` 统一路径

## 反馈

- telegram group: [Cloudreve4_flutter](https://t.me/+5WmnI6TkICgwZTc1)
