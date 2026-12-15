<div align="center">

# rtp2httpd

**rtp2httpd · Home Assistant 深度集成**<br>
**A first-class Home Assistant integration for rtp2httpd IPTV gateways**

*本地优先 · 组播转 HTTP 单播 · 频道直播 · 按设备监控*

[![Home Assistant Marketplace](https://img.shields.io/badge/Home%20Assistant-Marketplace-41BDF5.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=MarcPolaris&repository=rtp2httpd&category=integration)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024.1%2B-41BDF5.svg)](https://www.home-assistant.io/)
[![Version](https://img.shields.io/github/v/release/MarcPolaris/rtp2httpd)](https://github.com/MarcPolaris/rtp2httpd/releases)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[![Open in Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=MarcPolaris&repository=rtp2httpd&category=integration)


**简体中文** | [English](README.en.md)
</div>

---

把 [rtp2httpd](https://github.com/stackia/rtp2httpd)（组播 RTP/RTSP/HLS → HTTP 单播的 IPTV
转发服务器，通常跑在 iStoreOS / OpenWrt 旁路由上）接入 Home Assistant：实时监控服务状态、
控制服务、查看接入设备，可选在面板里直接看频道直播。

> 接口基于 rtp2httpd 源码（src/status.c、src/connection.c）验证：
> `GET /status/sse`（状态）、`POST /status/api/*`（控制），默认端口 5140。

### 目录

| <div align="center">章节</div> | <div align="center">内容</div> |
| :-- | :-- |
| [功能一览](#功能一览) | 传感器、按钮、下拉、可选媒体播放器与摄像头 |
| [安装](#安装) | Marketplace 一键安装或手动安装 |
| [配置](#配置) | 连接参数与全部选项 |
| [使用示例](#使用示例) | 仪表盘卡片、自动化、语音换台 |
| [控制接口对照](#控制接口对照) | HA 实体 ↔ rtp2httpd 原生接口 |
| [故障排查](#故障排查) | 常见现象与处理办法 |
| [数据流](#数据流) | 从组播到 HA 的数据路径 |
| [验证情况](#验证情况) | 真实环境长期验证 |
| [文件结构](#文件结构) | 集成目录里每个文件的作用 |
| [品牌图标](#品牌图标) | 集成图标的显示条件 |

### 功能一览

| 类型 | 实体 | 说明 |
|---|---|---|
| sensor | `服务状态` | 运行中/离线（永远可用），属性含版本、日志级别、启动时间、worker 明细、错误原因 |
| sensor | `运行时长` | 服务运行时长，显示 `X天 X小时`（粗粒度，避免秒级跳动），属性另存秒数与精确值 |
| sensor | `最大客户端数` | rtp2httpd 配置的上限 |
| sensor | `工作进程数` | worker 数量（属性含每个 worker 的 PID/连接数/带宽） |
| sensor | `在线客户端数` | 当前正在播放的流会话数量 |
| sensor | `当前总带宽` | 所有客户端推流带宽合计（**Mbps**，属性保留 MB/s 显示） |
| sensor | `累计流量` | 服务启动以来发送总量（**GB**，属性含易读格式与原始字节） |
| sensor | `客户端 <IP>`（动态） | 每个**接入设备**一个（按 IP 聚合，不随端口变化）：状态（推流中/连接中/…；同一 IP 多条流显示「N 个流」）、频道、带宽、队列、丢包，属性 `sessions` 列出该设备全部会话 |
| sensor | `客户端 <IP> 频道`（动态） | 每个接入设备一个：正在播放的频道名；回看/HLS 显示「回看」，同一设备看多个频道时显示「N 个流」 |
| binary_sensor | `服务在线` | 一直可用，适合做掉线自动化（binary_sensor 的 on/off） |
| button | `重载配置` / `重启工作进程` / `清空日志` | 等效 SIGHUP / SIGUSR1 / 清日志 |
| button | `断开 <IP>`（动态） | 强制断开该设备的全部连接（该 IP 会被封禁 5 秒） |
| select | `日志级别` | 致命(0)~调试(4) 运行时调整，立即生效 |
| media_player | 每个频道一个（可选） | 逻辑播放器，供服务/自动化/语音调用 |
| camera | 每个频道一个（可选） | 面板内直接看直播（走 HA stream 组件） |

动态实体随客户端连入/断开自动创建/**彻底删除**（连同实体注册表条目一起清理），
设备页不会残留"不可用"的僵尸实体。

### 安装

**Marketplace（推荐）**

[![在 Marketplace 中打开](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=MarcPolaris&repository=rtp2httpd&category=integration)

Home Assistant 2026.11 起，HACS 已被内置的 **Marketplace（应用市场）** 取代。本仓库不在默认目录中，需要按链接添加：

1. **设置 → Marketplace → 右上角「从链接添加」**。
2. 粘贴 `https://github.com/MarcPolaris/rtp2httpd`。内容类型会自动识别为**集成**；如果弹窗要求选择，请手动选「集成」。
3. 打开仓库页面，点 **安装**。
4. 若 Home Assistant 提示需要重启，从「修复」里重启，再到**设置 → 设备与服务** 添加集成。

从 HACS 升级过来的用户无需任何操作——升级到 2026.11 或更新版本时，已安装内容和自定义仓库会自动迁移。

<details>
<summary>Home Assistant 2026.10 及更早（HACS）</summary>

1. HACS → 右上角 ⋮ → **自定义存储库** → 添加 `https://github.com/MarcPolaris/rtp2httpd`，类别选**集成**。
2. 搜索 **rtp2httpd** 并安装。
3. 重启 Home Assistant。

</details>

**手动安装**

把 `custom_components/rtp2httpd/` 整个目录拷贝到 HA 的 `<config>/custom_components/rtp2httpd/`，然后重启 HA。手动安装不会收到更新通知。

> 要求：Home Assistant ≥ 2024.1；`stream` 集成由依赖自动装载，无需手动配置。

#### 更新

Marketplace 会为本仓库创建一个 update 实体，新版本出现在**设置 → 更新**中并附带发布说明；更新集成后需重启 Home Assistant 生效。

#### 卸载

在 Marketplace 打开本仓库页面，右上角三点菜单 → **卸载**。若集成仍在配置中，先在 **设置 → 设备与服务**中删除该条目，或直接选「删除并卸载」。

### 配置

设置 → 设备与服务 → 添加集成 → 搜索 `rtp2httpd`：

| 字段 | 填写 |
|---|---|
| 实例名称 | 如 `rtp2httpd` |
| rtp2httpd 地址 | `192.168.2.2`（你的 iStoreOS 旁路由） |
| 端口 | `5140`（如改过则填实际端口） |
| r2h-token | 若 rtp2httpd 配置了 `r2h-token` 则必填，否则留空 |

添加后即生成状态/控制/设备类实体。如需频道直播，在「选项」里开启
`创建媒体播放器实体` / `创建摄像头实体`，并在频道列表里勾选要导入的频道。

#### 选项说明

| 选项 | 默认 | 说明 |
|---|---|---|
| 播放列表 URL | `http://<host>:<port>/playlist.m3u` | 频道来源，一般不用改 |
| 状态地址 | `http://<host>:<port>/status/sse` | 状态轮询地址（如改过 status-page-path 需调整） |
| 频道名称来源 | 空 | 一份**含 `rtp://` / `udp://` 原始组播地址**的 M3U，用于把播放中的 `/rtp/238.1.78.210:7552` 反查成频道名。填了「客户端 <IP> 频道」才显示台名，留空则只显示组播地址。**只在启动时读取一次**（映射表存内存，不落盘、无后台轮询），改完列表后重新保存选项即可重建 |
| 频道列表刷新间隔 | 3600 秒 | 频道增删后生效 |
| 状态轮询间隔 | 10 秒 | 客户端/带宽刷新频率 |
| 创建媒体播放器实体 | 关 | 每个频道一个 media_player |
| 创建摄像头实体 | 关 | 每个频道一个 camera（面板内看直播） |
| 摄像头截图 | 关 | 缩略图走 `?snapshot=1`，**需 rtp2httpd 配置 ffmpeg-path**，OpenWrt 上 CPU 开销大，建议频道多时保持关闭 |

> 「频道名称来源」和「播放列表 URL」不是一回事：`/playlist.m3u` 是 rtp2httpd
> **转换后**的列表（地址已被改写成 `/分组/频道名`），拿不到组播地址；要反查频道名
> 必须用 rtp2httpd 的 `external-m3u` 原始文件。iStoreOS 常见的做法是把原始列表放到
> web 根目录，例如 `http://192.168.2.2/iptv.m3u`。

保存选项后集成自动重载生效。

### 使用示例

**仪表盘：接入设备监控卡片**

```yaml
type: entities
entities:
  - sensor.rtp2httpd_service_status
  - sensor.rtp2httpd_client_count
  - sensor.rtp2httpd_bandwidth
  - sensor.rtp2httpd_total_bytes
  - button.rtp2httpd_reload_config
  - select.rtp2httpd_log_level
```

（实际 entity_id 以生成的为准，可在「设置 → 实体」中查看。）

**自动化：客户端断开提醒**

```yaml
trigger:
  - platform: state
    entity_id: sensor.rtp2httpd_client_count
notification:
  message: "rtp2httpd 在线客户端变为 {{ states('sensor.rtp2httpd_client_count') }} 个"
```

**自动化：定时重载配置（如外部 M3U 更新）**

```yaml
trigger:
  - platform: time_pattern
    hours: "/6"
action:
  - service: button.press
    target:
      entity_id: button.rtp2httpd_reload_config
```

**仪表盘：电视墙看直播（需先开启摄像头实体）**

```yaml
type: grid
columns: 2
square: false
cards:
  - type: picture-entity
    entity: camera.rtp2httpd_cctv_1
    name: CCTV-1
    show_name: true
    camera_view: auto   # auto 时点开直接播 HLS 流
  - type: picture-entity
    entity: camera.rtp2httpd_cctv_5
    name: CCTV-5
```

`camera_view: auto` 时卡片先显示截图缩略图，点开即播放；改成 `live`
则进面板就自动拉流（频道多时注意 CPU/带宽压力）。

**自动化：推流到电视（需先开启媒体播放器实体）**

media_player 是逻辑播放器，本身不开画面；它的作用是承载频道名和
`channel_url` 属性，供自动化/语音取用。推流要交给目标电视的播放器平台
（AndroidTV / Chromecast / DLNA / webOS / LG TV 等）：

```yaml
# 让 AndroidTV 电视播放 CCTV-1
action:
  - service: media_player.play_media
    target:
      entity_id: media_player.studio_projector   # 目标电视/投影仪实体
    data:
      media_content_id: "{{ state_attr('media_player.rtp2httpd_cctv_1', 'channel_url') }}"
      media_content_type: video/mp4
```

定时换台同理，例如「晚上 8 点自动切到 CCTV-1」：

```yaml
trigger:
  - platform: time
    at: "20:00:00"
action:
  - service: media_player.play_media
    target:
      entity_id: media_player.studio_projector
    data:
      media_content_id: "{{ state_attr('media_player.rtp2httpd_cctv_1', 'channel_url') }}"
      media_content_type: video/mp4
```

> 语音换台也可以不经 Assist 直接在自动化里触发上面的推流服务。

**语音换台（需先开启媒体播放器实体）**

暴露 `media_player.rtp2httpd_cctv_1` 等实体到 Assist，别名设为频道名，
即可语音"播放中央一台"。

### 控制接口对照

| HA 实体 | rtp2httpd API | 等效 |
|---|---|---|
| 重载配置 | `POST /status/api/reload-config` | SIGHUP |
| 重启工作进程 | `POST /status/api/restart-workers` | SIGUSR1 |
| 清空日志 | `POST /status/api/clear-logs` | — |
| 断开 <IP> | `POST /status/api/disconnect`（body `client_id=`） | 断开并封禁 IP 5s |
| 日志级别 | `PUT /status/api/log-level`（body `level=0~4`） | 运行时生效 |

> 注意：rtp2httpd 的 HTTP API **没有**"启用/禁用整个服务"的接口（那是 OpenWrt
> 服务管理，需 SSH/init.d）。集成的"开关"类实体均为运行期控制；若需要服务
> 启停开关，可另行配合 HA 的 SSH 集成或路由器计划任务。

### 故障排查

| 现象 | 处理 |
|---|---|
| 添加集成提示"无法连接" | 检查旁路由 IP/端口、HA 到 192.168.2.2 网络是否通（`ping`、`curl http://192.168.2.2:5140/status/sse`） |
| 提示"r2h-token 无效" | rtp2httpd 配置里 `r2h-token` 与 HA 填写的必须一致 |
| 服务状态为"离线"但网页正常 | `status-page-path` 被改过 → 在选项里把状态地址改成实际路径 |
| 所有数据实体"不可用"（unavailable） | 多为旧版集成的 SSE 长连接超时问题 → 更新到 1.1.0+（改用 `/status/sse?snapshot=1` 快照轮询）；若仍不可用，检查 r2h-token 是否填写正确 |
| 传感器一直显示"未知" | 1.1.2 之前的版本缺少 `SensorEntity` 基类，已修复，请更新到 1.3.0+ 并重启 HA |
| 所有频道为空 | rtp2httpd 未配置 M3U（`external-m3u` / `[services]`），`/playlist.m3u` 无内容 |
| 摄像头无画面 | 确认选项开启 camera 且 `stream` 已装载；频道 URL 需 HA 可直接访问 |
| 摄像头截图不显示 | `video-snapshot` 未开启或 `ffmpeg-path` 未配置（rtp2httpd 侧） |

### 数据流

```
安徽电信组播 RTP ──► rtp2httpd (192.168.2.2:5140)
                        │  /status/sse ──► HA 传感器/设备实体（每 10s 轮询）
                        │  /status/api/* ──► HA 按钮/选择（控制）
                        │  /playlist.m3u ──► HA 频道实体（可选，media_player/camera）
                        └─ 组播转 HTTP 单播 ──► 各播放设备
```

### 验证情况

在真实环境（HAOS 2026.10.4 + rtp2httpd 3.16.0，iStoreOS 旁路由）长期运行验证：

- 状态轮询每 10 秒成功，7 个静态传感器状态机取值正确
- 客户端实体随播放设备连入/断开自动创建与清理，无残留"不可用"
- 控制类实体（重载/重启/清日志/日志级别/断开）全部实测可用
- 解析器单测：`python tests/test_parsers.py`（M3U 与状态 SSE 解析用例）

### 文件结构

```
custom_components/rtp2httpd/
├── __init__.py        入口：协调器创建与平台装载
├── config_flow.py     首次配置与选项流程
├── const.py           常量/默认值
├── coordinator.py     频道/状态协调器
├── m3u.py             M3U 解析与 URL 工具
├── status.py          状态 SSE 解析与控制 API 封装
├── sensor.py          状态/客户端传感器（动态实体）
├── binary_sensor.py   服务在线二进制传感器
├── button.py          控制与断开按钮（动态实体）
├── select.py          日志级别选择
├── registry_utils.py  断开客户端时清理残留实体注册条目
├── media_player.py    频道媒体播放器（可选）
├── camera.py          频道直播摄像头（可选）
├── brand/             集成图标（HA 2026.3+ 自动显示）
├── manifest.json
└── strings.json / translations/zh-Hans.json
```

### 品牌图标

`brand/icon.png`（256×256）与 `brand/icon@2x.png`（512×512）为集成图标，
Home Assistant **2026.3 及以上**会自动读取并在集成卡片显示；更低版本只是不显示图标，
不影响功能。

### 免责声明

本项目是社区第三方集成，与 Home Assistant 官方及 rtp2httpd 作者无关。
使用 MIT 许可证。IPTV 源与频道的合法性由使用者自行负责。
