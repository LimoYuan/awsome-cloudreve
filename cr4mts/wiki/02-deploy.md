# 部署

本章面向生产部署与日常运维，覆盖单机部署、多 master 集群、远程 agent、Cloudreve 同源集成、HTTPS 反向代理、systemd/Docker、升级与备份。若只是本机试跑，请先看 [安装](01-install.md)。

## 1. 选择部署形态

### 单机模式（推荐起步）

- 一个 `mts serve` 进程，数据库使用 SQLite 文件，内嵌 worker 默认 2 个。
- 适合个人、小团队或单台服务器部署；数据目录需要纳入备份。
- 控制台、API、调度、转码都在同一进程/机器上完成。

### 集群模式（多 master + 远程 agent）

```text
                        HTTPS
  浏览器 / Cloudreve ────────► nginx :443
                                  │
                    ┌─────────────┴─────────────┐
                    ▼                           ▼
              master A :8787              master B :8787
                    │                           │
                    └──────────► PostgreSQL ◄───┘
                                      ▲
                            ┌─────────┴─────────┐
                        agent 01              agent 02
                        ffmpeg workers        ffmpeg workers
```

- 多台 master 共享同一个 PostgreSQL 数据库，可同时处理 API、调度和预览请求；任务领取自动互斥，不会重复执行。
- master 可以只做控制面（`--workers 0`），远程 agent 专门负责转码，方便把计算放到有 GPU 的机器上。
- 适用于需要高可用、并发、GPU 远程节点或跨机器扩展的部署。

## 2. PostgreSQL 与数据库

单机 SQLite 无需额外准备数据库。使用 PostgreSQL 时，应用不会自动创建数据库和角色，请先用管理员账号创建：

```sql
CREATE ROLE mts LOGIN PASSWORD '请替换为强密码';
CREATE DATABASE cr4mts OWNER mts;
```

初始化/升级结构：

```bash
# /etc/mts/migrate.toml 示例
deployment = "cluster"

[database]
driver = "postgres"
url = "postgres://mts:密码@10.0.0.10:5432/cr4mts"
mode = "single"

mts migrate --config /etc/mts/migrate.toml
```

### 读写分离（可选）

在 `[database]` 中设置：

```toml
mode = "split"
url = "postgres://mts:密码@10.0.0.10:5432/cr4mts"       # 写库（主库）
read_url = "postgres://mts:密码@10.0.0.20:5432/cr4mts"  # 只读副本
read_fallback_to_write = true
```

路由策略：

- 写入，以及创建任务、登录会话、权限/配额判断、任务状态与领取/完成、清理、回调配置等**需要立即看到最新结果的请求**始终走主库，因此副本延迟不会导致刚创建的任务查不到或重复执行。
- 列表、报表、统计等读取可以使用只读副本；副本延迟只会影响列表展示的刷新时间。
- 副本不可用时：`read_fallback_to_write = true` 会立即回退到主库，并在后台每 5 秒探测恢复；设为 `false`（或命令行 `--no-read-fallback`）则读请求直接失败。
- 只读连接池采用延迟连接（5 秒连接超时），副本暂时不可达不会阻塞 master 启动。

### PostgreSQL 传输加密

当前驱动不内置 PostgreSQL TLS。请将 PostgreSQL 放在私有网络内，或使用 stunnel / pgBouncer 等本地 TLS 代理：

- 参考 `deploy/stunnel/mts-pg.conf` 与 `deploy/systemd/mts-pg-tls.service`。
- master 连接本机回环监听端口（例如 `127.0.0.1:15432`），由 stunnel 验证数据库证书。
- 不要把 5432 端口直接暴露到公网。

## 3. Cloudreve 同源集成与 nginx

推荐让 Cloudreve 控制台与 CR4MTS 使用同一个域名和 HTTPS，这样浏览器可以复用 Cloudreve 的登录态。

- CR4MTS 控制台路径：`/extensions/cr4mts/`
- CR4MTS API 路径：`/api/v4/cr4mts/`
- 参考配置：`deploy/nginx/cloudreve-extension.conf`（同源集成）与 `deploy/nginx/mts.conf`（含多 master 预览粘性路由）。

nginx 配置要点：

1. **API 关闭缓冲**：`/api/v4/cr4mts/` 需要禁用 `proxy_buffering`（任务事件使用 SSE 实时推送），并适当放大读写超时。
2. **Cloudreve Service Worker 放行**：Cloudreve 的 `/sw.js` 会把非 API 导航拦截到 Cloudreve 自己页面。按 `deploy/nginx/cloudreve-extension.conf` 中的 `sub_filter`，把 `/extensions/cr4mts/` 加入其放行列表；如果同时使用其他扩展，用逗号合并多个路径。
3. **不要缓存 API**：`/api/v4/cr4mts/` 不配置代理缓存。
4. **HTTPS 与 Cookie**：HTTPS 部署在 `mts.toml` 设置：

   ```toml
   [master]
   cookie_secure = true
   cookie_samesite = "Lax"   # 跨站嵌入时可用 "None"，但必须同时开启 cookie_secure
   ```

   跨域调用 API（前后端不同源）时设置 `cors_origins = ["https://console.example.com"]`，不要使用通配符。
5. **不要暴露 master 8787**：只让反向代理或内网访问 master 端口。

健康检查：

```bash
curl -fsS https://<域名>/api/v4/cr4mts/healthz   # 进程存活
curl -fsS https://<域名>/api/v4/cr4mts/readyz    # 数据库与结构就绪（适合负载均衡检查）
```

## 4. Master 进程部署

### systemd

仓库提供：

- `deploy/systemd/mts-master.service`
- `deploy/systemd/mts-agent.service`
- `deploy/env/master.env.example`
- `deploy/env/agent.env.example`

安装方式：

```bash
install -m 0644 deploy/systemd/mts-master.service /etc/systemd/system/
install -m 0600 deploy/env/master.env.example /etc/mts/master.env
# 编辑 /etc/mts/master.env，填入 Cloudreve 地址、数据库、节点 ID 与密钥
systemctl daemon-reload
systemctl enable --now mts-master
```

提供的 `mts-master.service` 通过 `StateDirectory` / `LogsDirectory` 自动创建 `/var/lib/mts` 与 `/var/log/mts`，工作目录为 `/var/lib/mts/work`，并传入 `--local-admin false` 以在多 master 集群中保持 Cloudreve 权限位判定；如果二进制或 Web 目录路径不同，请同步修改单元里的 `ExecStart`。

master 环境示例：

```ini
CLOUDREVE_BASE=https://cloudreve.example.com
DATABASE_URL=postgres://mts:密码@10.0.0.10:5432/cr4mts
MTS_NODE_ID=master-a
MTS_MASTER_KEY=<base64 32 字节随机数>
MTS_AGENT_KEY=<长随机串>
MTS_CALLBACK_SECRET=<回调签名密钥>
MTS_COOKIE_SECURE=1
```

每个 master 需要：

- **唯一的 `MTS_NODE_ID`**（例如 `master-a`、`master-b`）；
- **相同的 `MTS_MASTER_KEY`、`MTS_AGENT_KEY`**；
- 唯一的 `[master].instance_id` / `--instance-id`（例如 `master-a`），用于多 master 的预览粘性路由；
- 配置 `[master].master_urls`（或 `MTS_MASTER_URLS`）列出全部 master/负载均衡地址，供跨节点预览转发与 agent 故障切换使用。

如果 master 只做控制面，不参与本机转码：

```bash
mts serve --config mts.toml --workers 0
```

### 多 master 的预览路由

剪辑合成预览的会话与分片缓存保存在处理请求的那台 master 本机。多 master 下：

1. nginx 按 `mts_preview_affinity` cookie 做粘性路由到创建会话的 master（参考 `deploy/nginx/mts.conf`）；
2. 如果请求落到其他 master，且配置了 `[master].master_urls`，该 master 会把预览的读取/删除请求转发给持有会话的节点；
3. 所有节点都没有该会话时返回 404。预览会话不跨节点共享存储。

## 5. 远程 Agent 部署

Agent 负责实际下载、转码、合成和上传。每个 agent 需要：

- 稳定且唯一的节点 ID（`MTS_NODE_ID` / `config [agent].id`）；
- 与 master 相同的 `MTS_AGENT_KEY`（或 `MTS_AGENT_KEYS` 中对应节点的 key）；
- 可用的 FFmpeg / ffprobe（`MTS_FFMPEG_PATH` 或 `runtime/ffmpeg/bin`）；
- 可写的工作目录和日志目录；
- 能访问 master API 与 Cloudreve 的网络。

启动示例：

```bash
MTS_NODE_ID=worker-gpu-01 \
MTS_AGENT_KEY='<共享密钥>' \
MTS_FFMPEG_PATH=/opt/mts/runtime/ffmpeg/bin/ffmpeg \
  mts agent --config /etc/mts/agent.toml \
    --master https://mts.example.com \
    --max-height 2160
```

多端点故障切换：

```bash
mts agent --master-urls https://m1.example.com,https://m2.example.com
```

agent 遇到传输错误或 502/503/504 会切换到下一个端点；领取任务和上报完成均做了幂等保护，响应丢失后重试不会重复领取任务或重复写入结果。

并发与高度：

- `--max-height` / `[agent].max_height`：agent 只领取不超过该高度的任务。
- `--max-tasks` / `[engine].max_tasks`：节点向调度器声明的任务并发上限（默认 2）；当前 `mts agent` 进程按单任务循环领取和执行，同一时刻只处理 1 个任务，这个值用于能力上报和调度容量计算。
- `--gpu-sessions` / `[engine].gpu_sessions`：硬件编码会话上限（默认 1）；硬件编码节点的有效并发取两者较小值，纯 CPU 节点只看任务上限。
- 硬件编码器选择：`--hw-encoder auto|nvenc|qsv|amf|vaapi|cpu`（默认 `auto`，依次探测 NVENC → QSV → AMF，探测失败回退 `libx264`；`vaapi` 仅保留配置位，不会自动启用）。各编码格式对显卡硬件、驱动与 FFmpeg 构建的要求见 [GPU 加速与硬件编码](14-gpu-acceleration.md)。

在控制台「节点」页可以看到 agent 是否在线、能力、并发和隔离状态；管理员可以临时隔离节点停止领取新任务，或恢复节点。

## 6. Docker 部署

官方镜像发布在 `ghcr.io/limoyuan/cloudreve-mts`（tag 与 Release 一致，另有 `latest`）；本地构建对应 `deploy/Dockerfile` / `deploy/Dockerfile.cn`。镜像默认配置为 `deploy/mts.docker.toml`：

- 监听 `0.0.0.0:8787`；
- SQLite 数据库位于 `work/`；
- 日志位于 `logs/`；
- 以非 root UID 10001 运行；
- 自带 `curl` 健康检查 `http://127.0.0.1:8787/api/v4/cr4mts/healthz`；
- `conf/` 下同时包含默认 `mts.toml`、`mts.toml.example` 与 `cli_help.txt` 供容器内参考。

运行 agent 容器：覆盖 entrypoint 为 `mts agent`，挂载配置与环境变量：

```bash
docker run -d --name cr4mts-agent --network=host \
  -e MTS_AGENT_KEY='<共享密钥>' \
  -v /srv/cr4mts/agent.toml:/opt/cloudreve-plugins/cr4mts/conf/mts.toml:ro \
  -v /srv/cr4mts/agent-logs:/opt/cloudreve-plugins/cr4mts/logs \
  -v /srv/cr4mts/agent-work:/opt/cloudreve-plugins/cr4mts/work \
  --entrypoint /opt/cloudreve-plugins/cr4mts/bin/mts \
  cr4mts:test agent --config /opt/cloudreve-plugins/cr4mts/conf/mts.toml
```

使用 PostgreSQL 时，将配置挂载到 `/opt/cloudreve-plugins/cr4mts/conf/mts.toml`，并在 `[database].url` 中填写连接串；也可以用 `--database-url` 覆盖。

## 7. 备份、升级与滚动发布

### 需要备份的内容

- 数据库：SQLite 文件（`work/mts.db`）或 PostgreSQL 数据库；
- 配置文件与环境文件（含密钥）；
- `logs/`（按需保留）；
- `work/` 下尚未完成的任务临时文件（通常无需长期保留；预览缓存可重建）。

**不需要备份**：已完成的 Cloudreve 文件由 Cloudreve 自己保存；CR4MTS 不会删除 Cloudreve 账号或文件。

### 升级步骤

1. 先备份数据库。
2. 构建新版本二进制与前端；若使用外部 `--web-dir`，同时更新静态文件。
3. 多 master 滚动升级：从 nginx 摘除或停止一台 master → 替换 → 启动并等待 `/readyz` 正常 → 继续下一台。
4. 逐个滚动升级 agent；任务租约过期后未完成的任务会自动重新排队（最多 3 次尝试）。
5. 数据库迁移是增量式的；升级前仍建议备份 PostgreSQL。

Linux 命令示意：

```bash
systemctl stop mts-master
install -m 0755 target/release/mts /opt/cloudreve-plugins/cr4mts/bin/mts
systemctl start mts-master
curl -fsS http://127.0.0.1:8787/api/v4/cr4mts/readyz
```

## 8. 安全清单（部署时逐项确认）

- 密码、`MTS_MASTER_KEY`、`MTS_AGENT_KEY`、回调密钥只通过环境文件提供，权限设为 `0600`，不要提交到版本库或写进普通配置文件。
- 使用 HTTPS 终止 TLS，绝不把 master 的 8787 端口直接暴露公网；`cookie_secure = true`。
- 所有 master 共享相同的 `MTS_MASTER_KEY`；每台机器的主机密钥与节点 ID 唯一。
- agent 与 master、agent 与 Cloudreve 之间的网络使用内网或 TLS；agent 获得的令牌可以访问租户文件。
- 回调默认按租户白名单放行主机；保持 `allow_private` 关闭，除非明确需要内网回调；云元数据地址始终被拒绝。
- `/metrics`、`/readyz` 与控制台建议在反向代理上限制访问来源。
- 定期查看日志、审计和回调失败记录；保留期限可配置（任务事件/回调默认 30 天，审计默认 180 天）。
- 更多说明见 [安全、限制与许可](13-security.md) 与仓库 `SECURITY.md`。
