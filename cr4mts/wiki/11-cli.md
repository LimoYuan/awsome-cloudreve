# 命令行 CLI

`mts` 是单二进制程序，集成了 master、agent、数据库迁移、诊断、令牌工具和基准测试。内置 `mts --help` 为英文；仓库根目录的 `cli_help.txt` 提供中英文完整选项说明，`mts.toml.example` 提供中英文配置示例。Linux 压缩包、Debian 包、Windows zip 与 Docker 镜像也在 `conf/` 目录附带 `cli_help.txt` 和 `mts.toml.example`（桌面本地代理包除外）。

## 1. 通用约定

```text
mts <command> [options]
mts help [command]
mts --help
mts --version
```

- 配置查找顺序：`--config PATH` > `MTS_CONFIG` > `<安装根目录>/conf/mts.toml` > 当前目录 `./mts.toml`；
- 配置优先级：**命令行参数 > 环境变量 > `mts.toml` > 内置默认值**；
- 敏感项只能通过环境变量提供：`MTS_MASTER_KEY`、`MTS_AGENT_KEY`/`MTS_AGENT_KEYS`、`MTS_CALLBACK_SECRET`/`MTS_CALLBACK_SECRET_PREVIOUS`；
- 配置文件中的相对路径按安装根目录解析；
- 命令成功返回退出码 0，参数、配置、数据库、运行时或命令执行失败返回非 0。

## 2. 常用命令

### `mts serve`（别名 `mts master`）

启动控制面：HTTP API、控制台（内嵌静态资源）、任务调度、预览渲染、数据库迁移、后台清理，以及可选的本机编码 worker。

```bash
MTS_MASTER_KEY='<base64>' mts serve --config /opt/cloudreve-plugins/cr4mts/conf/mts.toml
mts serve --config mts.toml --workers 1
mts serve --config mts.toml --workers 0 --database-url postgres://...
mts serve --config mts.toml --preview-concurrency 2 --instance-id master-1
```

常用参数：

| 参数 | 说明 |
| --- | --- |
| `--config PATH` | 配置文件路径 |
| `--listen ADDR` | HTTP 监听地址，默认 `127.0.0.1:8787` |
| `--base URL` | Cloudreve 基础地址，覆盖 `master.base_url` |
| `--db PATH` | SQLite 数据库路径，默认 `work/mts.db` |
| `--database-url URL` | PostgreSQL 写库连接串（优先于 SQLite） |
| `--database-read-url URL` | PostgreSQL 只读副本（`mode = "split"` 时） |
| `--no-read-fallback` | 只读副本失败时不回退写库 |
| `--workers N` | 本机 worker 数量；`0` 表示纯控制面 |
| `--max-height N` | 本机 worker 最大输出高度 |
| `--web-dir DIR` | 使用外部前端目录覆盖内嵌前端（一般不需要） |
| `--log-dir DIR` / `--log-level LEVEL` / `--log-target TARGET=LEVEL` | 日志目录、级别与按目标级别 |
| `--ffmpeg PATH` / `--hw-encoder MODE` | FFmpeg 路径与编码器模式（`auto|nvenc|qsv|amf|vaapi|cpu`） |
| `--max-tasks N` / `--gpu-sessions N` | 节点任务并发上限与硬件编码会话上限 |
| `--node-id ID` | 节点 ID（集群中每台 master 必须唯一） |
| `--fs-root DIR` | 本机文件选择器允许的根目录 |
| `--local-admin BOOL` | 单机本地管理员快捷模式 |
| `--preview-*` | 预览并发、会话/队列上限、TTL、缓存上限 |
| `--instance-id ID` | 多 master 预览粘性路由实例 ID |
| `--work-retention-hours N` 等 | 各类保留策略，见 [日志、审计与运行时](10-logs-audit-runtime.md) |

### `mts agent`

启动远程工作节点，向 master 注册并领取任务执行转码/合成。

```bash
MTS_AGENT_KEY='<共享密钥>' mts agent --config /etc/mts/agent.toml
mts agent --config mts.toml --master https://mts.example.com --id gpu-01
mts agent --config mts.toml --master-urls https://m1.example.com,https://m2.example.com
mts agent --config mts.toml --hw-encoder nvenc --gpu-sessions 2 --fs-root /srv/media
```

常用参数：

| 参数 | 说明 |
| --- | --- |
| `--master URL` | 单个 master 地址 |
| `--master-urls URLS` | 逗号分隔的多个 master/LB 地址，传输错误或 502/503/504 自动切换 |
| `--key KEY` | agent 密钥（推荐用 `MTS_AGENT_KEY` 或 `key_env`） |
| `--id ID` / `--hostname NAME` | 节点 ID 与显示主机名 |
| `--work DIR` / `--log-dir DIR` | 工作目录与日志目录 |
| `--max-height N` | 可领取任务的最大输出高度 |
| `--ffmpeg PATH` / `--hw-encoder MODE` | FFmpeg 与编码器 |
| `--max-tasks N` / `--gpu-sessions N` | 节点声明的任务并发上限与硬件编码 GPU 会话上限；当前 `mts agent` 按单任务循环执行，同一时刻只处理 1 个任务 |
| `--fs-root DIR` | 允许本机素材的根目录 |

密钥优先级：`--key` > `MTS_AGENT_KEY` > `[agent].key_env` > `[agent].key`。
FFmpeg 优先级：`--ffmpeg` > `MTS_FFMPEG_PATH` > `[agent].ffmpeg` > `runtime/ffmpeg/bin` > `PATH`。

> 当前 `mts agent` 以单任务循环领取并执行（同一时刻一个任务）；`--max-tasks` 用于节点能力上报和调度容量声明，实际并发还受单进程循环限制。

### `mts migrate`

应用数据库结构迁移，可安全重复执行：

```bash
mts migrate --config /opt/cloudreve-plugins/cr4mts/conf/mts.toml
```

### `mts doctor`

检查配置、数据库与 FFmpeg 运行时，用于安装后验证或排障：

```bash
mts doctor --config /opt/cloudreve-plugins/cr4mts/conf/mts.toml
```

`mts doctor` 只接受 `--config`（或按全局配置查找顺序定位配置），检查配置、数据库连通性与 FFmpeg 运行时，输出 JSON 摘要（`config`、`deployment`、`database_ok`、`ffmpeg`、`encoder`、`ok` 等字段）；任一项失败时以非零状态退出。该命令不需要 `MTS_MASTER_KEY`。

### `mts run`

不经过 master，直接在本机执行一次转码（适合调试 FFmpeg 或离线处理）：

```bash
mts run --base http://127.0.0.1:7880 --token "$TOKEN" \
  --input "cloudreve://my/video.mkv" --output "cloudreve://my/out/video.mp4" \
  --height 720 --seconds 10
```

### `mts token`

获取、刷新或校验 Cloudreve 访问令牌。密码只从环境变量或标准输入读取，不放在命令行参数中：

```bash
# 密码通过环境变量或标准输入提供，支持可选的 2FA 会话与刷新/校验
MTS_CLOUDREVE_PASSWORD='<密码>' mts token --base https://cloudreve.example.com --email user@example.com
mts token --refresh --access-only ...
```

> 不要把真实密码或令牌写入 shell 历史、脚本或仓库；该命令用于测试和运维辅助。

### `mts bench`

运行合成 FFmpeg 基准测试，并可保存基线与对比回归：

```bash
mts bench
mts bench --save baseline.json
mts bench --compare baseline.json --max-regression-percent 10
```

基准使用合成素材（test src + sine 音频），不依赖 Cloudreve；对比超过允许的回归百分比时以非零状态退出，适合发布前性能检查。

### `mts naming`

预览输出命名结果（变量替换、合法字符与长度处理）：

```bash
mts naming --input "32 4K.mkv" --height 1080
```

### `mts version` / `mts help`

打印版本号或查看命令帮助：

```bash
mts version
mts help serve
mts help agent
```

## 3. 配置与环境变量

完整配置说明见仓库 `docs/configuration.md` 和 `mts.toml.example`。记住以下原则：

- 非敏感设置放在 `mts.toml` 或 CLI，环境变量只是可选覆盖；
- 密钥只放在环境变量或权限为 `0600` 的环境文件中；
- 所有 master 共享同一 `MTS_MASTER_KEY` 和 `MTS_AGENT_KEY`，节点 ID 唯一；
- 配置修改后重启对应进程生效（租户配额、模板与工作流限制在控制台/API 修改后实时生效，无需重启）；
- 多节点部署建议用 `MTS_AGENT_KEYS` 为每个 agent 配置独立密钥（如 `worker-01:key-one,worker-02:key-two`），可在不共享同一密钥的情况下轮换单个节点。
