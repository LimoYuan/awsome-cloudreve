# 回调与 Webhook

回调让 CR4MTS 在任务或系统状态变化时主动向你的服务发送 HTTP 通知。回调按租户全局配置，不按任务单独配置。

## 1. 配置全局回调

进入「系统 → 回调」页面：

1. 点击「设置」打开全局回调设置；
2. 填写 **全局回调地址**（例如 `https://hooks.example.com/cr4mts/callback`），留空表示该租户不接收回调；
3. 填写 **签名密钥**（至少 16 个字符；留空不修改已有密钥；设置后签名校验更安全）；
4. 勾选要订阅的**触发事件**（按类别列出）；
5. 点击「保存全局回调」。

保存前需要管理员在「租户」页为当前租户配置回调主机白名单；如果白名单为空，保存会失败并提示联系管理员。

角色与事件范围：

- 普通租户只能订阅「任务」类事件；回调工作流的 `workflow.file_detected` 不是可勾选事件，只要配置了全局回调地址就会通过同一全局回调地址投递，用于驱动业务方触发；
- 管理员（Cloudreve 管理员权限位，或单机 `local_admin` 模式下的本地管理员）可以订阅「Master 服务」「节点」「任务」「租户」全部类别；普通租户不能配置管理员类别事件；
- 单机本地模式下登录用户视为管理员，所有类别可选。

## 2. 订阅事件

| 类别 | 事件 | 说明 |
| --- | --- | --- |
| Master 服务（管理员） | `master.started` | Master 进程启动并开始提供服务 |
| 节点（管理员） | `node.registered` | 新节点（master worker 或远程 agent）首次注册 |
| 节点（管理员） | `node.offline` | 节点心跳超时被标记离线 |
| 节点（管理员） | `node.isolated` / `node.resumed` | 管理员隔离 / 恢复节点 |
| 任务 | `task.created` | 任务创建并进入队列 |
| 任务 | `task.claimed` | 任务被 worker 或 agent 领取 |
| 任务 | `task.succeeded` | 任务成功完成 |
| 任务 | `task.failed` | 任务失败 |
| 任务 | `task.canceled` | 任务被取消 |
| 任务 | `task.retried` | 任务被重新排队 |
| 租户（管理员） | `tenant.registered` | Cloudreve 用户第一次进入 MTS |
| 租户（管理员） | `tenant.login` | 租户登录 MTS |
| 租户（管理员） | `tenant.banned` / `tenant.unbanned` / `tenant.deleted` | 租户封禁、解封、删除 |

只有勾选的事件才会投递。订阅保存后只影响后续产生的事件。

回调工作流事件是一个例外：`workflow.file_detected` 不在上面的可勾选事件列表中，只要租户配置了全局回调地址，回调工作流监听到文件上传完成就会直接向该地址投递该事件（`category` 为 `workflow`）。它的 JSON 使用独立结构（包含 `trigger_path`、`auth_header`、`trigger_token`、`trigger_expires_at`、`input_path` 等，见 [工作流](05-workflows.md)），不是普通事件包的 `data` 包装；请求头仍带 `X-MTS-Event`、`X-MTS-Category: workflow`、`X-MTS-Tenant` 等，并同样经过主机白名单/SSRF 校验、签名与失败重试。

## 3. 请求格式与校验

回调使用 `POST` 发送 JSON 请求体：

```json
{
  "id": "evt_6e0b...",
  "category": "task",
  "event": "task.succeeded",
  "occurred_at": 1796213405,
  "tenant": {
    "id": "tenant_id",
    "display_name": "用户名称",
    "site": "https://cloudreve.example.com"
  },
  "task_id": "tsk_...",
  "data": {
    "task": {
      "id": "tsk_...",
      "state": "SUCCEEDED",
      "input_uri": "cloudreve://my/in/demo.mkv",
      "output_uri": "cloudreve://my/out/demo.mp4",
      "error": null,
      "duration_seconds": 120,
      "output_bytes": 12345678
    },
    "detail": null
  }
}
```

不同类别会返回对应的数据：
- 任务事件包含完整任务快照（状态、模板、输入/输出、进度结果、错误、执行节点、尝试次数、时长、字节数等）；
- 节点事件包含节点快照（主机、版本、角色、并发、能力、状态与时间戳）；
- 租户事件包含租户信息以及操作者（如有）。

请求头：

| 请求头 | 说明 |
| --- | --- |
| `Content-Type` | `application/json` |
| `X-MTS-Event` | 事件名，如 `task.succeeded` |
| `X-MTS-Category` | 类别：`master`、`node`、`task`、`tenant` 或 `workflow`（回调工作流事件） |
| `X-MTS-Tenant` | 租户 ID |
| `X-MTS-Delivery` | 本次投递的标识，可用于日志和去重 |
| `X-MTS-Timestamp` | 发送时的 Unix 时间戳（秒） |
| `X-MTS-Task` | 任务事件时的任务 ID |
| `X-MTS-Key-Id` | 配置了密钥标识时发送，便于轮换识别 |
| `X-MTS-Signature` | 配置密钥后的 HMAC-SHA256 签名 |

### 签名校验

当配置了租户回调密钥（或全局 `MTS_CALLBACK_SECRET`）时，签名格式：

```text
X-MTS-Signature: sha256=<hex>
hex = HEX( HMAC_SHA256( secret, "<X-MTS-Timestamp>.<原始请求体>" ) )
```

校验步骤：

1. 读取原始请求体字符串（不要重新序列化 JSON）；
2. 取 `X-MTS-Timestamp` 请求头，与请求体用 `.` 连接；
3. 用共享密钥计算 HMAC-SHA256，与 `X-MTS-Signature` 中 `sha256=` 后面的十六进制值做常量时间比较；
4. 建议校验时间戳在合理时间窗内（例如 ±5 分钟），并按 `id` 或 `X-MTS-Delivery` 去重。

租户级密钥优先于全局环境密钥。只有未配置租户级密钥、使用全局 `MTS_CALLBACK_SECRET` 签名时，系统才会在配置了 `MTS_CALLBACK_SECRET_PREVIOUS` 的情况下同时发送 `X-MTS-Signature-Previous`（用旧密钥对同一内容签名），接收方可择一校验通过；使用租户级密钥时不会发送该旧签名头。

## 4. 投递状态与重试

「回调」页面的「投递记录」列出最近回调（按任务/事件聚合，显示事件、状态、尝试次数、最后错误、时间等）：

- 状态：待投递 / 投递中 / 已送达 / 已放弃（死信）；
- 接收端返回 2xx 视为成功；
- 网络错误、超时、非 2xx（包括 4xx/5xx）都视为失败并重试；每次投递最多尝试 8 次，前 7 次失败后按 2s、4s、8s、16s、32s、64s、128s 指数退避，第 8 次仍失败转为「已放弃」；失败原因（如主机白名单或 SSRF 拒绝、连接失败、HTTP 状态）会记录在最后错误中；
- 可以点击「重试」手动重新投递一条已送达或已放弃的事件——注意：接收方可能已经收到过上一次投递，需自行做幂等/去重。

投递记录保留天数由 `retention.callback_days` 控制（默认 30 天，0 表示不自动清理）；任务事件默认保留 30 天。

## 5. 地址白名单与网络安全

为避免 SSRF（服务端请求伪造），回调地址受严格限制：

- 每个租户有独立的主机白名单，在「租户」页编辑；
- 支持精确主机名（`hooks.example.com`）与通配子域（`*.example.com`）；
- 白名单为空时该租户**禁止**配置/投递回调；
- 默认禁止访问 loopback（127.0.0.1/::1）、私网（10/8、172.16/12、192.168/16）、CGNAT、IPv6 ULA 等地址；
- 仅当管理员为该租户显式开启「允许回调内网 / 保留地址」时，才允许解析到内网/本机地址（用于可信内网集成）；
- 云元数据地址（如 169.254.169.254、169.254.170.2、100.100.100.200、fd00:ec2::254）、link-local、未指定、组播、广播地址**始终拒绝**，即使开启内网允许；
- 投递解析 DNS 后直接连接校验过的地址，不跟随 3xx 重定向，避免 DNS rebinding 与跳转绕过；
- 请保持白名单最小化，不要对公网开放不必要的内部地址。

## 6. 常见问题

- **保存回调提示无权限或主机不允许**：让管理员在「租户」页添加回调域名白名单；如果目标是内网地址，管理员确认后再开启「允许回调内网」。
- **收不到回调**：确认事件已勾选（回调工作流的 `workflow.file_detected` 不需要勾选，只要全局回调地址存在就会投递）、地址已保存且状态为「已送达/待投递」；查看投递记录的最后错误；检查接收端是否返回 2xx 以及防火墙是否放行。
- **签名校验失败**：确认使用原始请求体字符串、时间戳请求头与正确的密钥；租户密钥和环境密钥不要混淆；轮换密钥时兼容旧签名头。
