# 安装

本章介绍如何在一台新机器上安装 CR4MTS，并完成第一次启动。安装完成后，master 会同时提供 Web 控制台、API、调度和可选的本地编码 worker；需要更多算力时再按 [部署](02-deploy.md) 添加远程 agent。

## 1. 环境要求

### 必需的组件

- **Cloudreve 4**：可访问的站点地址（例如 `http://127.0.0.1:7880` 或 `https://cloudreve.example.com`）。CR4MTS 通过 Cloudreve 登录态或账号密码验证用户身份，使用 Cloudreve 文件接口读写素材与输出。
- **FFmpeg 与 ffprobe**：同一目录下同时提供 `ffmpeg` 和 `ffprobe`。建议使用包含 `libx264`、AAC 编码器与常用解复用器/解码器的完整构建。
  - 合成字幕、固定文字需要字体支持，Linux 建议安装 `fonts-noto-cjk`。
  - 硬件编码（NVENC / QSV / AMF；VAAPI 仅保留配置位，不会自动启用）取决于机器硬件、驱动和 FFmpeg 编译选项；不可用时自动回退到 CPU 编码。各编码格式的显卡要求、驱动与 FFmpeg 版本对照以及预编译 FFmpeg 下载地址，见 [GPU 加速与硬件编码](14-gpu-acceleration.md)。
- **可写目录**：用于数据库（SQLite 时）、`work/` 临时文件、`logs/` 日志和预览缓存。

### 可选组件

- **PostgreSQL**：多 master 集群、或希望使用独立数据库服务时使用；单机安装默认使用 SQLite，无需额外数据库。
- **Node.js 22+ 与 Rust 工具链**：仅从源码构建时需要；发布二进制默认已内嵌前端控制台与本手册，不需要 Node 运行时。
- **nginx / 反向代理**：生产环境建议用 nginx 终止 HTTPS 并把控制台与 Cloudreve 部署在同一域名下。

### 目录规划

Linux / Docker 的标准安装根目录：

```text
/opt/cloudreve-plugins/cr4mts/
  bin/mts
  conf/mts.toml
  conf/mts.toml.example
  conf/cli_help.txt
  logs/
  work/
```

Windows 发布包结构相同：

```text
<安装目录>/
  mts.exe
  conf/mts.toml
  conf/mts.toml.example
  conf/cli_help.txt
  logs/
  work/
```

> 配置中的相对路径按**安装根目录**解析，而不是按你执行命令时的当前目录解析。

## 2. 获取与安装

### 方式 A：发布包（推荐）

发布产物统一发布在 [`LimoYuan/awsome-cloudreve` Releases](https://github.com/LimoYuan/awsome-cloudreve/releases)，包括 Linux 压缩包、Debian 包、Windows zip 以及单独的桌面本地代理包；每个正式 Release 的更新说明来自对应版本的 `CHANGELOG.md`，并附带 `CHANGELOG.md` 资源。Linux 压缩包、Debian 包与 Windows zip 都会在 `conf/` 目录附带一份可直接使用的 `mts.toml`、一份完整的 `mts.toml.example` 配置示例和一份中英文 `cli_help.txt`（Debian 包路径为 `/opt/cloudreve-plugins/cr4mts/conf/`），部署时可直接对照示例修改配置、查阅 CLI 参数。桌面本地代理包（文件名含 `-local-windows-x86_64.zip`）由桌面宿主生成配置，仅包含 `mts.exe` 与 `plugin.json`，不含这些示例文件与 FFmpeg。

使用对应平台的发布压缩包或 Debian 包，解压/安装后确认 `bin/mts`（Windows 为 `mts.exe`）、`conf/`、`logs/` 与 `work/` 布局。Windows 发布包由仓库的 `deploy/package-windows.ps1` 生成，包含 `mts.exe`、`conf/mts.toml`、`conf/mts.toml.example`、`conf/cli_help.txt`、`logs/` 与 `work/`。

Debian 打包命令（开发者）：

```bash
cargo build --release -p mts-cli
VERSION=0.65.0 deploy/build-deb.sh
```

安装后会得到 `/opt/cloudreve-plugins/cr4mts` 下的程序、配置与 systemd 服务 `cr4mts.service`。也可以从 [`LimoYuan/awsome-cloudreve` Releases](https://github.com/LimoYuan/awsome-cloudreve/releases) 下载 `cr4mts_<版本>_<架构>.deb`，用 `sudo apt install ./cr4mts_<版本>_<架构>.deb` 安装；安装后编辑 `/opt/cloudreve-plugins/cr4mts/conf/mts.toml`，需要对照时查看同目录的 `mts.toml.example` 与 `cli_help.txt`，在 `/opt/cloudreve-plugins/cr4mts/conf/mts.env` 写入密钥，再执行 `systemctl enable --now cr4mts`。

### 方式 B：Docker 镜像

官方镜像发布在 `ghcr.io/limoyuan/cloudreve-mts`，tag 与 Release 版本一致（例如 `v0.65.0-beta`），并提供 `latest`：

```bash
docker pull ghcr.io/limoyuan/cloudreve-mts:v0.65.0-beta
docker run -d --name cr4mts --network=host \
  -e MTS_MASTER_KEY='<32 字节随机数的 base64>' \
  -e MTS_AGENT_KEY='<远程 agent 使用的共享密钥>' \
  ghcr.io/limoyuan/cloudreve-mts:v0.65.0-beta
```

仓库也提供 `deploy/Dockerfile` 和 `deploy/Dockerfile.cn` 用于本机从源码构建镜像。镜像内已经安装 FFmpeg 与中文字体，前端控制台和本手册已编译进可执行文件；`/opt/cloudreve-plugins/cr4mts/conf/` 下同时提供默认 `mts.toml`、`mts.toml.example` 与 `cli_help.txt`。

```bash
docker build --progress=plain -t cr4mts:test -f deploy/Dockerfile .
```

启动 master 的最小示例：

```bash
mkdir -p /srv/cr4mts/logs /srv/cr4mts/work
docker run -d --name cr4mts --network=host \
  -e MTS_MASTER_KEY='<32 字节随机数的 base64>' \
  -e MTS_AGENT_KEY='<远程 agent 使用的共享密钥>' \
  -v /srv/cr4mts/mts.toml:/opt/cloudreve-plugins/cr4mts/conf/mts.toml:ro \
  -v /srv/cr4mts/logs:/opt/cloudreve-plugins/cr4mts/logs \
  -v /srv/cr4mts/work:/opt/cloudreve-plugins/cr4mts/work \
  cr4mts:test
```

容器默认以非 root UID 10001 运行，配置监听 `0.0.0.0:8787`（容器内），使用 SQLite 数据库与 `/opt/cloudreve-plugins/cr4mts/work|logs` 数据目录。若挂载自己的 `mts.toml`，请把 `master.listen` 改为容器内可达地址（通常 `0.0.0.0:8787`），并把 `master.base_url` 指向 Cloudreve。

### 方式 C：从源码构建

需要 Rust stable 和 Node.js 22+：

```bash
# 1) 构建前端控制台（同时生成本手册的静态页面）
cd web
npm ci
npm run build
cd ..

# 2) 构建 mts 可执行文件
cargo build --release -p mts-cli
# 产物: target/release/mts（Windows 为 target/release/mts.exe）
```

前端构建产物位于 `web/dist`，编译 Rust 时会嵌入 `mts` 可执行文件；运行时不需要保留 `web/` 目录。如果只更新了前端静态文件，可以用 `--web-dir` 指向新的 `web/dist` 目录覆盖内嵌版本。

## 3. 准备 FFmpeg

CR4MTS 不会在任务运行时自动联网下载 FFmpeg。请提前准备并选择一种路径放置：

1. 放在安装根目录的 `runtime/ffmpeg/bin/ffmpeg`（`ffprobe` 放在同一目录）；或
2. 在 `mts.toml` 中设置 `[master].ffmpeg` / `[agent].ffmpeg`；或
3. 通过环境变量 `MTS_FFMPEG_PATH` 指定；或
4. 确保 `ffmpeg` 在系统 `PATH` 中（开发环境）。

优先级为：命令行 `--ffmpeg` > `MTS_FFMPEG_PATH` > 配置文件 > `runtime/ffmpeg/bin` > `PATH`。

安装后建议检查：

```bash
ffmpeg -version
ffprobe -version
```

如果运行机器没有 FFmpeg：

- 纯控制面 master 仍可启动，但**剪辑合成解析、预览、素材探测和内嵌 worker 转码会失败**；可设置 `--workers 0` 并使用带 FFmpeg 的远程 agent 执行转码。
- `mts doctor` 会报告 FFmpeg 路径与能力，便于在启动前发现缺失。

## 4. 初始配置

复制配置模板：

```bash
mkdir -p /opt/cloudreve-plugins/cr4mts/conf
cp mts.toml.example /opt/cloudreve-plugins/cr4mts/conf/mts.toml
```

一份最小可用的单机配置示例（未写的项使用默认值）：

```toml
deployment = "single"

[database]
driver = "sqlite"
path = "work/mts.db"

[master]
listen = "127.0.0.1:8787"
base_url = "http://127.0.0.1:7880"
worker = true

[logging]
level = "info"
dir = "logs"
```

说明：

- `master.base_url` 是 Cloudreve 的基础地址，不带 `/api` 路径。
- `master.listen` 默认只监听本机；生产环境让 nginx 反向代理到它，不要把 8787 端口直接暴露公网。
- `worker = true` 会在 master 进程内启动本地 worker（默认 2 个）；设为 `false` 或用 `--workers 0` 让 master 只做控制面。
- 非敏感设置尽量写在 `mts.toml` 或命令行参数里；环境变量只是可选覆盖层。

### 必须通过环境变量提供的密钥

以下敏感信息**只放在环境变量或权限为 `0600` 的环境文件中**，不要写进 `mts.toml`：

| 环境变量 | 用途 |
| --- | --- |
| `MTS_MASTER_KEY` | master 加密任务令牌、租户会话和回调密钥的主密钥。必须是 **32 字节随机数据的 base64**，启动 `mts serve` 时必填。 |
| `MTS_AGENT_KEY` | 远程 agent 连接 master 的共享密钥（至少一个足够长的随机串）。 |
| `MTS_AGENT_KEYS` | 可选的按节点密钥列表，格式 `node:key,node:key`，优先于共享密钥。 |
| `MTS_CALLBACK_SECRET` | 可选：没有租户级回调密钥时的全局回调 HMAC 密钥。 |
| `MTS_CALLBACK_SECRET_PREVIOUS` | 可选：轮换回调密钥期间保留的旧密钥。 |

生成示例（Linux）：

```bash
openssl rand -base64 32          # 填入 MTS_MASTER_KEY
openssl rand -hex 32             # 填入 MTS_AGENT_KEY
```

> 所有 master 必须使用相同的 `MTS_MASTER_KEY` 与 `MTS_AGENT_KEY`；每台 master 与 agent 的节点 ID 必须唯一。请妥善备份 `MTS_MASTER_KEY`，丢失后已加密保存的令牌和会话将无法解密。

更多配置项见仓库 `mts.toml.example` 与 `docs/configuration.md`。

## 5. 初始化与启动

在安装根目录或指定配置路径执行：

```bash
mts migrate --config /opt/cloudreve-plugins/cr4mts/conf/mts.toml
mts doctor  --config /opt/cloudreve-plugins/cr4mts/conf/mts.toml
```

`mts migrate` 会创建/升级数据库结构；`mts doctor` 会检查配置、数据库与 FFmpeg 运行时是否正常。

启动 master：

```bash
MTS_MASTER_KEY='<base64-key>' \
  mts serve --config /opt/cloudreve-plugins/cr4mts/conf/mts.toml
```

后台运行请使用 systemd（Linux）或 Windows 服务包装；systemd 单元和示例环境文件见 [部署](02-deploy.md)。

## 6. 验证安装

1. 检查健康接口：

   ```bash
   curl -fsS http://127.0.0.1:8787/api/v4/cr4mts/healthz
   curl -fsS http://127.0.0.1:8787/api/v4/cr4mts/readyz
   ```

   `healthz` 表示进程存活；`readyz` 表示数据库可达且结构完整。

2. 打开控制台地址：

   ```text
   http://127.0.0.1:8787/extensions/cr4mts/
   ```

   如果由 nginx 挂在 Cloudreve 同域名下，通常访问 `https://<Cloudreve 域名>/extensions/cr4mts/`。

3. 使用 Cloudreve 同源登录态或 Cloudreve 账号密码登录（详见 [登录与控制台](03-console.md)）。

4. 检查「节点」页面能看到 master（以及远程 agent）；「运行时」页面能看到 FFmpeg、编码器与部署形态。

5. 在「任务」页面提交一条短视频任务，确认状态从排队进入执行并最终成功；在「概览」页可以看到吞吐与最近完成记录。

## 7. 下一步

- 生产环境与 HTTPS / Cloudreve 同源集成：见 [部署](02-deploy.md)。
- 添加远程 worker：使用 `mts agent`，见 [部署](02-deploy.md) 的 agent 章节与 [命令行 CLI](11-cli.md)。
- 配置管理员授权和回调：见 [权限、配额与租户](08-access-tenants.md) 与 [回调与 Webhook](09-callbacks.md)。
