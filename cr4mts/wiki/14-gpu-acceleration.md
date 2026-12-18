# GPU 加速与硬件编码

本章说明 CR4MTS 的 GPU 硬件加速原理、FFmpeg 构建与显卡驱动版本的对应关系，以及每种输出编码对显卡硬件和驱动的要求。适用于部署者、管理员和需要调优自定义转码模板的用户。

> 能否使用硬件编码取决于输出编码、显卡硬件、驱动版本和 FFmpeg 构建四层是否同时满足。NVIDIA 显卡支持 H.264、H.265，RTX 40 系及以上支持 AV1，所有 NVIDIA 显卡都不支持 VP8/VP9 硬件编码；Intel QSV 支持 VP9（Ice Lake/Arc 等）与 AV1（Arc / Core Ultra 等）；AMD AMF 支持 H.264/H.265 与 AV1（RX 7000 系及以上）。没有可用硬件加速时会自动回退到 CPU 软件编码。

## 1. 四层依赖关系

硬件编码要同时满足以下四层，任何一层不满足都会回退 CPU：

1. **显卡硬件**：GPU 必须集成对应编码格式的硬件编码单元（见第 2–4 节的显卡/编码矩阵）。
2. **显卡驱动**：驱动必须达到 FFmpeg 构建所需的 API 版本（尤其 NVIDIA 有严格的 NVENC API 版本检查）。驱动太旧或 FFmpeg 构建太新都会初始化失败。
3. **FFmpeg 构建**：FFmpeg 必须编译进对应编码器，并加载对应厂商的库：
   - NVIDIA：`--enable-nvenc --enable-ffnvcodec`（需要 `nv-codec-headers`），编码器 `h264_nvenc` / `hevc_nvenc` / `av1_nvenc`；
   - Intel：`--enable-libvpl`（oneVPL，旧构建是 `--enable-libmfx`），编码器 `h264_qsv` / `hevc_qsv` / `vp9_qsv` / `av1_qsv`；
   - AMD：`--enable-amf`，编码器 `h264_amf` / `hevc_amf` / `av1_amf`（Windows 为主）。
4. **MTS 选择策略与运行时探测**：`[engine].hw_encoder`/`--hw-encoder`/`MTS_HW_ENCODER` 选择硬件家族（`auto`/`nvenc`/`qsv`/`amf`/`cpu`）；自定义转码模板还有「优先使用 GPU 硬件编码」开关（默认开启）。MTS 不会只看 FFmpeg 编码器列表，而是用当前节点的真实 FFmpeg 做一次小画面试编码（probe），失败即判为不可用并回退软件编码。样片验证固定使用软件编码，不依赖 GPU。

## 2. NVIDIA NVENC

### 2.1 驱动版本与 FFmpeg/NVENC API 对照

NVENC 对驱动有硬性 API 版本要求：FFmpeg 构建所带的 `nv-codec-headers` 决定了它要求的最低驱动版本；驱动低于要求时会直接报错（不会自动降级 API）。

| NVIDIA 驱动版本系列（Windows/Linux 数字基本一致） | 支持的最高 NVENC API | 建议的 FFmpeg 构建 |
| --- | --- | --- |
| `610.00` 及以上 | 13.1 | 使用 NVENC API 13.1 的新构建（如 FFmpeg 8.1 / 9.x 构建） |
| `570.00` – `609.xx`（例如 581.57） | 13.0 | 使用 NVENC API 13.0 的构建（如验证环境使用的 FFmpeg 7.1.1，或 FFmpeg 7.1.x / 8.0 构建） |
| `551.76` – `569.xx` | 12.2 | 使用 NVENC API <= 12.2 的构建（FFmpeg 7.0 / 7.1 构建） |
| `531.61` – `551.75` | 12.1 | 使用 NVENC API <= 12.1 的构建（FFmpeg 6.x 构建） |
| `522.25` – `531.60` | 12.0 | 使用 NVENC API <= 12.0 的构建（FFmpeg 6.x 构建） |
| 低于 `522.25` | 更旧 | 升级显卡驱动，或使用 CPU 软件编码 |

说明：

- 边界版本来自 NVIDIA Video Codec SDK / FFmpeg `nv-codec-headers` 的 API 与最低驱动对应关系；不同第三方 FFmpeg 构建可能使用不同版本的 `nv-codec-headers`，**下载后务必用下文的 verbose 命令确认实际要求的 NVENC API 版本**。
- 驱动版本（`nvidia-smi` 显示的版本号）决定 API 可用性；GPU 型号决定编码格式支持（见 2.2）。
- 实测记录：验证环境使用的 **FFmpeg 7.1.1**（gyan essentials build；放在本地 `runtime/ffmpeg` 目录，发布包并不自带）使用 **NVENC API 13.0**，在 GTX 1060 6GB + 驱动 **581.57** 上正常工作；而要求 NVENC API 13.1 的 **FFmpeg 9.1 构建**在同一台机器上会失败：
  ```text
  Driver does not support the required nvenc API version. Required: 13.1 Found: 13.0
  ```
  这属于正常现象——请换用与驱动匹配的 FFmpeg 构建（例如 7.1.1），或升级到 610+ 驱动后再用 13.1 构建。

### 2.2 NVIDIA 显卡与编码格式支持

| GPU 架构 / 代表型号 | H.264 | H.265 / HEVC（8-bit） | AV1 | VP8 / VP9 |
| --- | --- | --- | --- | --- |
| Kepler / Maxwell 1 代（GTX 600/700/900 等较旧卡） | 支持（旧卡可能受限于旧驱动，不建议依赖） | Maxwell 1 代不支持；Maxwell 2 代（GM206，如 GTX 950/960）起支持 | 不支持 | 不支持编码（VP9 仅部分型号解码） |
| Pascal（GTX 10 系列，如 GTX 1050/1060/1070/1080） | 支持 | 支持（8-bit yuv420p） | 不支持 | 仅支持 VP9 解码，不支持编码 |
| Turing / Ampere（GTX 16 系列、RTX 20 / RTX 30 系列） | 支持 | 支持 | 仅 RTX 30 支持 AV1 解码，不支持 AV1 编码 | 仅解码，不支持编码 |
| Ada Lovelace / Blackwell（RTX 40 / RTX 50 系列） | 支持 | 支持 | 支持（`av1_nvenc`，如 RTX 4060/4070/4080/4090、RTX 50 系列） | 仅解码，不支持编码 |

重点：

- **AV1 必须同时满足「硬件支持 + 驱动满足构建要求」**：只有 RTX 40 系及以上（Ada/Blackwell）才有 AV1 硬件编码器；RTX 20/30 和 GTX 10 系即使 FFmpeg 里列出了 `av1_nvenc`，实际试编码也会失败（例如 GTX 1060 上 `av1_nvenc` 报 `Invalid argument`/无法初始化），MTS 会自动回退 CPU `libaom-av1`。下载的 FFmpeg 也必须包含 `av1_nvenc`。
- **NVIDIA 没有任何 VP8/VP9 硬件编码器**（只有 VP9 解码）。WebM VP9 模板在 NVIDIA 节点上必然走 CPU `libvpx-vp9`；如果要 GPU，请改用 MP4/MKV 的 H.264/H.265，或在 RTX 40+ 上使用 AV1。VP9 CPU 模板请把预设选为 `ultrafast`/`superfast`/`veryfast`（使用 libvpx realtime 模式，比 `good` 模式快约 7 倍）。
- 消费级 GeForce 驱动通常限制同时进行的 NVENC 会话数；MTS 通过节点容量/GPU 会话配置和 `gpu_sessions` 控制并发，实际可用会话数以显卡驱动为准。

## 3. Intel Quick Sync Video（QSV）

### 3.1 硬件与编码格式支持

| 平台 / GPU 架构 | H.264 | H.265 / HEVC（8-bit） | VP9 | AV1 |
| --- | --- | --- | --- | --- |
| 较旧的 Gen 9–10 核显（Skylake–Comet Lake） | 旧 Media SDK / VAAPI 路径为主，oneVPL 不保证 | 部分支持，oneVPL 不保证 | 不保证 | 不支持 |
| Tiger Lake / Rocket Lake / Alder Lake / Raptor Lake（Gen 12 系列核显） | 支持 | 支持 | 支持（Ice Lake Gen 11 起引入 VP9 编码，Gen 12 更完整） | AV1 仅解码，**不支持 AV1 编码** |
| Arc A 系列（Alchemist，DG2，如 A380/A750/A770） | 支持 | 支持 | 支持 | 支持（`av1_qsv`） |
| Arc B 系列（Battlemage，如 B580） | 支持 | 支持 | 支持 | 支持 |
| Meteor Lake / Core Ultra（Gen 12.7 及更新核显） | 支持 | 支持 | 支持 | 支持（`av1_qsv`） |

- 带 “F” 后缀的 Intel CPU 没有核显，QSV 不可用；需要 Arc 独立显卡或改用 CPU 回退。
- Intel 常见误区：Tiger Lake / Alder Lake / Raptor Lake 的核显可以解码 AV1，但**不能编码 AV1**；AV1 硬件编码需要 Arc A/B 系列或 Meteor Lake/Core Ultra（Gen 12.7）及更新平台。

### 3.2 驱动与 FFmpeg 构建要求

- **Windows**：安装最新版 Intel Graphics Driver（核显）或 Arc 显卡驱动；驱动自带 oneVPL 运行时。FFmpeg 必须用 `--enable-libvpl` 构建（FFmpeg 6.0+ 推荐 oneVPL；旧 `--enable-libmfx` 仅用于旧平台），并包含 `h264_qsv` / `hevc_qsv` / `vp9_qsv` / `av1_qsv` 中需要的编码器。
- **Linux**：需要足够新的内核与 Intel 媒体驱动（`intel-media-driver`、`libvpl`/`vpl-gpu-rt` 等，以发行版为准）、可访问的 `/dev/dri/renderD*`，运行用户需在 `render`/`video` 组内；FFmpeg 同样要带 `--enable-libvpl`。
- 启用方式：`[engine].hw_encoder = "qsv"`（或 `--hw-encoder qsv` / `MTS_HW_ENCODER=qsv`）；`auto` 会依次探测 NVENC → QSV → AMF，前一个不可用时尝试下一个。
- 当前验证环境没有 Intel 物理硬件，QSV 路径在「运行时」页面标记为**未实测**，但已实现完整探测与失败回退，可用后会自动生效。

## 4. AMD AMF / VAAPI

### 4.1 硬件与编码格式支持

| GPU 架构 / 代表型号 | H.264 | H.265 / HEVC（8-bit） | AV1 | VP8 / VP9 |
| --- | --- | --- | --- | --- |
| Polaris / Vega（Radeon RX 400/500、Vega 系列） | 支持 | 支持 | 不支持 | 不支持编码 |
| RDNA / RDNA 2（RX 5000 / RX 6000 系列） | 支持 | 支持 | 仅 RX 6000 解码 AV1，不支持编码 | 不支持编码 |
| RDNA 3 / RDNA 4（RX 7000 / RX 9000 系列，如 RX 7600/7700/7800/7900） | 支持 | 支持 | 支持（`av1_amf`） | 不支持编码（FFmpeg AMF 无 VP8/VP9 编码器） |

### 4.2 驱动与 FFmpeg 构建要求

- Windows 安装较新的 **AMD Software: Adrenalin Edition** 驱动；驱动包含 AMF 运行时。FFmpeg 必须用 `--enable-amf` 构建，并包含 `h264_amf` / `hevc_amf` / `av1_amf`。
- 启用方式：`[engine].hw_encoder = "amf"`（或命令行/环境变量）；`auto` 在 NVENC/QSV 都不可用时会尝试 AMF；MTS 会做一次真实 AMF 试编码，失败自动回退软件编码。
- Linux 的 AMF 支持取决于 FFmpeg 构建与驱动；当前 MTS 的 `vaapi` 模式仅保留配置/探测位，**不会自动选择 VAAPI 编码**，因此 Linux 上建议优先尝试 `amf`（若 FFmpeg 支持），否则使用 CPU 软件编码。
- 当前验证环境没有 AMD 物理硬件，AMF 路径在「运行时」页面标记为**未实测**。

## 5. CR4MTS 如何选择 GPU 与回退

### 5.1 内置模板、剪辑合成与预览

- 内置 MP4/HLS 模板与剪辑合成/预览使用节点运行时选择的硬件家族（`hw_encoder`）：NVIDIA 使用 `h264_nvenc`，Intel 使用 `h264_qsv`，AMD 使用 `h264_amf`；硬件初始化或编码失败会自动回退 `libx264`。预览切片始终使用软件解码和 CPU 滤镜，仅编码阶段优先硬件。
- NVENC 路径下部分场景会使用 CUDA 解码/缩放（内置转码开启 `gpu_decode`），剪辑合成与预览保持系统内存解码以避免滤镜兼容问题。

### 5.2 自定义转码模板

- 自定义转码模板的「优先使用 GPU 硬件编码（不支持或失败时自动回退 CPU）」默认开启（配置字段 `hardware_acceleration`，默认 `true`；旧模板和旧任务快照缺少该字段时按开启处理）。
- 取消勾选后始终使用 CPU 软件编码；修改该开关会改变模板配置，自定义模板需重新做样片验证（验证本身始终使用软件编码，不要求节点有 GPU）。
- 执行节点按「运行时硬件家族 × 模板输出编码」选择候选编码器，并先用真实 FFmpeg 做一次试编码确认：

| 模板输出编码 | NVIDIA NVENC | Intel QSV | AMD AMF |
| --- | --- | --- | --- |
| H.264 | `h264_nvenc` | `h264_qsv` | `h264_amf` |
| H.265 / HEVC | `hevc_nvenc` | `hevc_qsv` | `hevc_amf` |
| AV1 | `av1_nvenc`（仅 RTX 40 系及以上，且需探测通过） | `av1_qsv`（仅 Arc / Meteor Lake+） | `av1_amf`（仅 RX 7000 系及以上） |
| VP9 | 不支持 → CPU `libvpx-vp9` | `vp9_qsv`（Ice Lake/Gen 12+/Arc） | 不支持 → CPU `libvpx-vp9` |
| VP8 | 不支持 → CPU `libvpx` | 不支持 → CPU `libvpx` | 不支持 → CPU `libvpx` |

- 硬件编码参数映射：模板的「编码预设」会映射为 NVENC `p1`–`p7`、QSV `veryfast`…`veryslow`、AMF `speed`/`balanced`/`quality`；码率、GOP、帧率、高度和容器优化项对硬件路径同样生效；音频仍由软件编码（AAC/Opus/MP3/FLAC/PCM）。
- 如果硬件编码在执行中失败（输入格式/尺寸不支持、驱动异常等），MTS 会删除半成品并用同一模板的软件编码参数重试；若软件也失败则任务失败并显示软件编码错误。

### 5.3 CPU 回退编码与速度建议

| 编码 | 软件编码器 | 速度提示 |
| --- | --- | --- |
| H.264 | `libx264` | 速度较快；有 NVIDIA/Intel/AMD 硬件时优先 GPU |
| H.265 | `libx265` | 较慢；建议使用 GPU（NVENC/QSV/AMF 均支持） |
| AV1 | `libaom-av1` | CPU 很慢；只有 RTX 40+、Arc A/B/Core Ultra+、RX 7000+ 才建议使用 AV1 硬件编码 |
| VP8 | `libvpx` | 仅 CPU；预设 `ultrafast`/`superfast`/`veryfast` 使用 realtime 模式 |
| VP9 | `libvpx-vp9` | NVIDIA/AMD 节点只能 CPU；快速预设（`ultrafast`/`superfast`/`veryfast`）使用 libvpx `realtime` 模式，实测 1080p 约 0.4x → 2.8x；`faster` 及以下使用 `good` 模式（更慢、压缩率更高） |
| GIF | FFmpeg `palettegen` + `paletteuse` + `gif` | 始终使用 CPU 调色板编码，没有 GPU 硬件加速路径；GIF 模板也不提供硬件加速选项 |

## 6. 运行时页面与自检命令

「运行 → 运行时」页面会显示当前节点的：

- FFmpeg 路径与版本；
- GPU 名称、驱动版本、厂商（NVIDIA/Intel/AMD/unknown）与驱动兼容性提示；
- 当前选中的 `encoder`（`h264_nvenc` / `h264_qsv` / `h264_amf` / `libx264`）；
- 已编译的硬件编码器与验证状态（NVENC 已实测；QSV/AMF/VAAPI 无物理硬件时显示「未实测」）；
- 若当前为 `libx264`，说明当前节点没有可用硬件编码器或 FFmpeg/驱动不匹配。

手动确认：

```bash
# 1. 查看显卡与驱动版本
nvidia-smi --query-gpu=name,driver_version --format=csv,noheader

# 2. 查看 FFmpeg 编译进了哪些硬件编码器
ffmpeg -hide_banner -encoders | findstr /i "nvenc qsv amf vaapi"   # Windows
ffmpeg -hide_banner -encoders | grep -E "nvenc|qsv|amf|vaapi"       # Linux

# 3. 看 FFmpeg 构建实际使用的 NVENC API 版本（成功时打印 Loaded Nvenc version）
ffmpeg -hide_banner -v verbose -f lavfi -i color=c=black:s=320x180:r=25 \
  -frames:v 10 -c:v h264_nvenc -f null -
# 期望看到类似：Loaded Nvenc version 13.0
```

MTS 端确认：

```bash
mts doctor --config mts.toml       # 输出中查看 encoder
# 或在控制台「运行 → 运行时」页面查看 encoder 与驱动兼容性提示
```

常见问题：

| 现象 | 原因与处理 |
| --- | --- |
| `Driver does not support the required nvenc API version. Required: 13.1 Found: 13.0` | FFmpeg 构建要求的 NVENC API 高于驱动；改用与驱动匹配的构建（如驱动 570–609 使用 FFmpeg 7.1.1 / API 13.0），或升级驱动到 610+ |
| FFmpeg 编码器列表里有 `av1_nvenc`，但任务仍走 CPU | 显卡不支持 AV1 编码（如 GTX 10/RTX 20/RTX 30）或 `av1_nvenc` 未编译进构建；只有 RTX 40+ 可用，MTS 会探测失败并回退 CPU |
| `h264_nvenc` 探测失败、运行时显示 `encoder=libx264` | 驱动未安装/过旧、非 NVIDIA 显卡，或 FFmpeg 未带 `--enable-nvenc --enable-ffnvcodec`；安装对应驱动和构建后重启节点 |
| WebM VP9 任务一直占用 CPU | NVIDIA/AMD 没有 VP9 硬件编码器，属于正常硬件限制；选 `veryfast`/`ultrafast` 预设加速 CPU，或改用 H.264/H.265/AV1 |
| 模板保存后没有立即用 GPU | 需确认执行节点（master 内置 worker 或远程 agent）的 `[engine].hw_encoder`/`--hw-encoder` 为 `auto` 或对应厂商；agent 与 master 的 FFmpeg 配置需分别检查；修改配置后重启对应进程 |

## 7. 推荐的 FFmpeg 预编译 Release 下载

FFmpeg 官方源码站不直接提供所有平台的安装包；Windows/Linux 预编译包通常在 GitHub Release 或官方列出的构建站发布。以下为常用的 GitHub 预编译地址（点击跳转）：

| 来源 | 平台/构建 | 下载地址 |
| --- | --- | --- |
| FFmpeg-Builds（原 BtbN 维护的自动构建） | Windows x64/arm64、Linux x64/arm64；static/shared；GPL/LGPL | [FFmpeg-Builds Releases](https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases)（最新自动构建：[latest](https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases/tag/latest)） |
| GyanD/codexffmpeg（gyan.dev 的 GitHub 发布） | Windows x64 的 essentials / full 构建（含常用硬件编码库） | [GyanD/codexffmpeg Releases](https://github.com/GyanD/codexffmpeg/releases) |
| FFmpeg 官方下载页 | 官方源码及各平台第三方构建索引 | [ffmpeg.org/download.html](https://ffmpeg.org/download.html) |

选择与部署建议：

- **版本不是越新越好**：下载前先确认驱动版本与目标 FFmpeg 构建的 NVENC API 是否匹配（见 2.1）；例如驱动 581.57 应使用 NVENC API 13.0 构建（如验证环境使用的 FFmpeg 7.1.1），不要直接替换成要求 API 13.1（驱动 610+）的 9.x 新构建。
- **Windows** 通常选 `win64-gpl`（或 gyan 的 essentials/full，解压即用）；**Linux** 选 `linux64-gpl`（需要静态链接选 static 版本）。下载后解压到安装目录的 `runtime/ffmpeg/bin/`（或任意目录并在配置中设置 `[master].ffmpeg` / `[agent].ffmpeg`，需保证 `ffprobe` 与 `ffmpeg` 同目录）。
- 替换后重启 master/agent，查看「运行时」页面或运行 `mts doctor` 确认 `encoder` 已按预期识别；如果页面显示回退到 `libx264`，检查第 6 节的错误原因。
- 验证环境使用的运行时为 FFmpeg 7.1.1（gyan essentials 构建），已确认包含 `h264_nvenc`、`hevc_nvenc`、`av1_nvenc`（需 RTX 40+ 硬件）、`h264_qsv`/`hevc_qsv`/`vp9_qsv`/`av1_qsv`（需 Intel 平台）、`h264_amf`/`hevc_amf`/`av1_amf`（需 AMD 平台）；没有对应硬件时这些编码器会在真实探测中失败并自动回退 CPU。
- 发布包（Linux 压缩包、Debian 包、Windows zip）不内置 FFmpeg：Debian 包通过依赖安装系统 `ffmpeg`，Docker 镜像由 Debian 软件源安装；压缩包/Windows 与远程 agent 需要自行下载并放到安装根目录的 `runtime/ffmpeg/bin/`，或用 `[master].ffmpeg` / `[agent].ffmpeg` / `MTS_FFMPEG_PATH` 指定路径。

## 8. 已验证组合与未实测说明

| 节点硬件 / 驱动 / FFmpeg | 编码器验证情况 |
| --- | --- |
| NVIDIA GTX 1060 6GB / 驱动 581.57 / FFmpeg 7.1.1（NVENC API 13.0） | 已实测：`h264_nvenc`、`hevc_nvenc` 真实编码成功；`av1_nvenc` 虽在 FFmpeg 编码器列表中，但硬件不支持，探测失败并回退 CPU；VP9/VP8 无 NVENC 编码器，走 CPU libvpx；FFmpeg 9.1（要求 API 13.1）在 581.57 驱动上失败（预期行为） |
| Intel QSV（含 `h264_qsv`/`hevc_qsv`/`vp9_qsv`/`av1_qsv`） | 未实测（当前验证环境无 Intel 物理硬件）；路径已实现真实探测与 CPU 回退，控制台标记「未实测」 |
| AMD AMF（`h264_amf`/`hevc_amf`/`av1_amf`） | 未实测（当前验证环境无 AMD 物理硬件）；路径已实现真实探测与 CPU 回退，控制台标记「未实测」 |
| VAAPI | 仅保留配置/探测位，MTS 不会自动选择 VAAPI 编码，当前回退 CPU |

如需进一步了解在自定义模板里如何设置编码、预设和硬件加速开关，请参阅 [任务与模板](04-tasks.md) 第 5.5 / 5.7 节；运行时页面字段说明见 [日志、审计与运行时](10-logs-audit-runtime.md)。
