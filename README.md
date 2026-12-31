<div align="center">

# FreeMedia

**115 网盘全链路工具 · 网盘 + PT 订阅入库整理洗版一条龙 · 自研内置媒体库服务端（v2.0.0）**

![Version](https://img.shields.io/badge/version-v2.0.0-0071e3?style=flat-square)
![Docker](https://img.shields.io/badge/docker-zhufree32%2Ffreemedia-2496ED?style=flat-square&logo=docker&logoColor=white)
![Stack](https://img.shields.io/badge/backend-Go%20%7C%20PostgreSQL%2016-00ADD8?style=flat-square)
![License](https://img.shields.io/badge/license-Closed%20Source-64748b?style=flat-square)
[![Telegram](https://img.shields.io/badge/Telegram-交流群组-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/fmdeia)

专为 **115 网盘** 打造的一站式自动化媒体平台：打通 **网盘 + PT 双通道**，从 **订阅追更 → 转存/下载 → 整理洗版与跨库复核 → 媒体信息提前清洗映射 & 演员中文化 → STRM 同步 → 内置媒体库直链播放** 全流程闭环。<br/>
原生支持 **115 小号负载均衡、分享直链池、小号播放免秒传**，并自带 **Emby 协议兼容媒体库服务端**，单容器开箱即用，无需外部 Emby。

[快速部署](#-快速部署) · [核心亮点](#-核心特色与功能) · [配置手册](./docs/CONFIGURATION.md) · [常见问题](#-常见问题) · [Telegram 交流群](https://t.me/fmdeia) · [问题反馈](https://github.com/zhufree32/FreeMedia/issues)

</div>

---

> **说明**：本项目以预构建 Docker 镜像形式发布，**不开放源代码**，仅面向个人非商业自托管使用。本仓库仅用于存放功能介绍、部署编排、配置文档与问题反馈。

## ✨ 核心特色与功能

### 1. 115 小号负载均衡、分享直链池与免秒传播放
- **L1 → L4 阶梯播放路由**：优先命中 **小号已有免秒传（L1）** → **分享直链池免秒传（L2）** → **秒传至小号播放（L3）** → **主号直连兜底（L4）**，播放直链秒开，大幅降低主号与小号的秒传及流量风控压力。
- **115 小号池负载均衡**：支持多用户绑定独立小号、主号多终端自动健康探测、风控自动冷却与故障终端无缝切换。
- **分享直链池**：自动沉淀并复用分享资源直链，让多账号无需重复秒传即可直接起播，并在仪表盘实时呈现 L1–L4 今日命中链路与平均耗时。

### 2. 网盘 + PT 订阅入库整理一条龙（媒体信息提前清洗 + 演员中文化）
- **网盘 + PT 双通道聚合追更**：打通 115 分享资源池、TG 频道监控/机器人、PT 站点搜索与下载推送（海报卡片视图 + 促销筛选预览），按订阅季精准匹配、缺集选择性转存、自动入库并联动整理与刮削。
- **媒体信息提前清洗映射**：入库整理阶段即可提前提取媒体 `mediainfo`（分辨率 / 动态范围 / 音视频编码 / 帧率 / 轨道信息），并支持自定义 **默认音轨与字幕标签清洗映射**，播放器打开即可精准识别与默认选中正确音轨/字幕。
- **刮削与演员中文化**：集成 TMDB / 豆瓣 / AI 翻译，自动生成完整 NFO、海报、剧照、`clearlogo.png`、**演员姓名与角色中文化** 及演员头像补全，配合持久化「资料缺口」生命周期管理（未完结持续跟进、已完结自动归档、超长杂乱剧一键忽略）与每小时自动补缺联动。

### 3. 智能整理、洗版替换与跨库复核
- **多源整理与可视化命名编辑器**：支持 115 网盘、CloudDrive2 与本地目录（移动 / 复制 / 硬链接）；内置可拖拽可视化命名编辑器（快捷分隔符 `/`、`.`、`-`、空格 + 规范技术变量 + 空值自动清理 + 自定义词表替换 + 后端真实引擎实时预览）。
- **洗版规则与同库自动替换**：支持「按优先级排序」与「按权重打分」两种画质胜负口径（含内置试算对比工具），同库检测到更优版本自动完成洗版替换。
- **跨库待复核**：当新旧版本位于不同媒体库目录时，自动进入待复核队列；提供默认展开的版本对比卡片与高亮画质胶囊，一键决定替换或保留，避免误删。

### 4. 自研内置媒体库服务端（原生 Emby 协议兼容 · `:18200`）
- **内置影院级媒体库服务端**：自带完整网页端前台（首页 / 多维筛选 / 字母索引 / 剧集详情 / 在线播放 / 个人空间），无需额外部署外部 Emby 服务端。
- **原生 Emby 协议兼容**：可直接接入 Yamby、Infuse、AfuseKt、SenPlayer、CapyPlayer、Hills 等播放器，支持实时播放会话监控、多版本选择、续播与季/集快捷标记、片头片尾跳过及管理员菜单操作（扫描 / 刷新 / 编辑元数据 / 删除）。
- **HLS 硬件转码与字幕烧录**：内置 `jellyfin-ffmpeg` 与中文字体，支持 Intel QSV / VAAPI 硬件加速（异常自动软件回退）、HDR 处理及字幕烧录。
- **经典高分「榜单合集」与短剧插件库**：内置 3 梯队 14 份固定权威高分片单（Web 与播放器统一收纳于「榜单合集」）；内置 Node.js 沙箱支持用户隔离的短剧/虚拟库插件及 CENC 解密缓存代理。

### 5. STRM 防误删同步与清爽运维体验
- **STRM 同步与防风控整目录清理**：支持导出树（`export`）与遍历（`walk`）双模式；网盘整文件夹失效时安全清理本地残余目录，内置多重防风控熔断护栏（扫描失败或大面积缺失自动中止清理）；支持 115 生活事件与本地目录实时监控。
- **多用户权限与通知**：支持用户组策略、媒体库可见权限、播放设备限制、邀请码批量生成及自助注册；集成 Telegram Bot 与微信 ClawBot 扫码消息推送。
- **精简任务中心与可读化日志**：任务中心默认只展示「手动触发 + 异常失败 + 执行中/排队中」，自动隐藏正常完成的后台定时任务，支持一键清空已结束记录；运行日志自动按 10 个业务域分类、整理为易读中文摘要，默认隐藏空闲心跳。

---

## 🎬 配套 Windows 桌面轻播放器（FreeMedia Player）

针对电脑浏览器直接播放 4K / HDR / 杜比视界 / 无损音轨容易触发转码、占用 NAS 上行的问题，项目配套提供轻量 **Windows 绿色免安装播放窗**（内置开源官方 `libmpv` 硬解内核 + 透明浮层界面）：

- **下载发布包**：[GitHub Releases — FreeMedia Player v1.0.2 (win-x64)](https://github.com/zhufree32/FreeMedia/releases/tag/player-v1.0.2)
- **核心体验**：
  - **网页点播无感唤起**：平时后台 **0 驻留、0 内存**；在媒体库网页点播放自动弹出专用播放窗，不再像外部播放器那样手动切应用或丢进度。
  - **原生硬解直出**：支持 4K、HDR、杜比视界 Profile 5（`gpu-next`）、DTS-HD / TrueHD 与 ASS/PGS 特效字幕，302 直连免转码不占 NAS 资源。
  - **深度双向联动**：断点续播、多版本无缝切换（保持当前播放秒数）、同季选集抽屉、3 档片头/片尾跳过（关闭 / 跳过按钮 / 自动跳过含 3 秒可取消倒计时）、**自动挂载服务端外挂字幕（`.ass`/`.ssa`/`.srt`/`.vtt`/`.sup`）**、音轨/字幕清洗后名称显示、进度条缓冲段与实时加载网速（MB/s）。
  - **原生弹幕支持**：兼容管理员默认与个人自定义的 `logvar/danmu-api` 弹幕源，支持 60fps 透明弹幕、手动搜片换源、时间偏移微调与外观设置。
- **3 步上手**：
  1. 下载 `FreeMediaPlayer-v1.0.2-win-x64.zip` 并**完整解压**到固定文件夹（如 `D:\FreeMediaPlayer\`）。
  2. 双击运行一次 `FreeMediaPlayer.exe`（自动完成网页联动注册，无需管理员权限，**重启电脑依然有效**；若杀软拦截可放行或按提示一键导入 `.reg`）。
  3. 登录内置媒体库网页 → 「个人空间 → 个人偏好」开启 **「优先使用 FreeMedia 轻播放窗」**，之后点播放即可自动唤起（`https://` 访问时首次勾选「始终允许」即可永久免弹窗）。

> **说明**：发布包仅含 3 个纯净文件（`FreeMediaPlayer.exe`、`libmpv-2.dll`、`WebView2Loader.dll`），其中 `libmpv-2.dll` 采用开源 `shinchiro/mpv-winbuild-cmake` 官方构建（`20261210`）。Windows 10/11 默认已自带 WebView2 Runtime。

---

## 🏗 架构概览

```text
┌────────────────────────────────────────────────────────────────┐
│                     FreeMedia 容器 (:v2.0.0)                    │
│                                                                │
│   :15066  管理控制台 Web UI  ──┐                               │
│                               ├── Go 后端 + 任务调度 + 转码沙箱  ├── PostgreSQL 16
│   :18200  内置媒体库 Web UI  ──┤   (内置 jellyfin-ffmpeg/Node) │
│           & Emby 协议兼容层    ┘                               │
└────────────────────────────────────────────────────────────────┘
          ▲                                     │
          │                                     ▼
   浏览器 / Emby 客户端                  115 网盘 / CD2 / 本地存储
 (Yamby/Infuse/AfuseKt/...)               TMDB / 豆瓣 / TG / PT
```

| 端口 | 用途 | 访问示例 |
| :--- | :--- | :--- |
| `15066` | FM 自动化管理台（Web UI + API + 健康检查） | `http://服务器IP:15066/admin/` |
| `18200` | 自研内置媒体库（Web 影院前台 + Emby 兼容协议） | `http://服务器IP:18200/` |

---

## 🚀 快速部署

### 环境要求
- Docker 20.10+ 与 Docker Compose v2
- 建议内存 ≥ 2 GB，磁盘预留 ≥ 5 GB（含数据库、海报与 HLS 转码缓存）

### 第一步：下载编排文件并启动

```bash
mkdir -p freemedia && cd freemedia
curl -fsSLO https://raw.githubusercontent.com/zhufree32/FreeMedia/main/docker-compose.yml
docker compose up -d
docker compose ps
```

看到 `freemedia-db` 与 `freemedia-fm` 均显示 `healthy` 后即可直接访问：
- **管理控制台**：`http://你的服务器IP:15066/admin/`
- **内置媒体库**：`http://你的服务器IP:18200/`

### 第二步：使用默认账号登录

- **默认账号**：`admin`
- **默认密码**：`password`

> ⚠️ **安全提醒**：如计划公网访问，请在首次登录后**立即修改默认密码**；也可以在启动前参考 [`.env.example`](./.env.example) 通过 `FREEMEDIA_ADMIN_USER` / `FREEMEDIA_ADMIN_PASSWORD` / `POSTGRES_PASSWORD` 自定义。

> 🔐 **加密密钥自动管理**：系统首次启动会自动生成独立的 32 字节随机加密密钥并保存在 `./data/config/.encryption_key`（用于加密存储 115 Cookie、API Key 与 TG 会话），无需手动生成。**更新或迁移时请务必保留 `./data/config` 目录**。

---

## 🔄 更新与备份

### 更新镜像

```bash
docker compose pull
docker compose up -d
```

> 数据库结构升级由程序启动时自动幂等执行，无需手动跑迁移脚本。

### 备份数据库

```bash
docker exec freemedia-db pg_dump -U freemedia -Fc freemedia > freemedia_$(date +%Y%m%d).dump
```

建议同时备份 `./data/config/.encryption_key`（如手动配置了 `.env`，则一并备份 `.env`）。

---

## 📺 客户端兼容性（Emby 协议）

连接地址填 `http://你的服务器IP:18200`（或你的 HTTPS 反代域名），使用内置媒体库账号登录：

| 客户端 | 播放 | 选集/多版本 | 续播/已看 | 说明 |
| :--- | :---: | :---: | :---: | :--- |
| Web 浏览器（内置前台） | ✅ | ✅ | ✅ | 无需安装客户端，直接访问 `:18200` |
| Yamby | ✅ | ✅ | ✅ | 支持管理员菜单操作 |
| AfuseKt | ✅ | ✅ | ✅ | 支持多季聚合与外网反代播放 |
| SenPlayer | ✅ | ✅ | ✅ | 支持外网反代与直连/转码 |
| CapyPlayer / Hills | ✅ | ✅ | ✅ | 正常选集播放 |

---

## 🖼 界面预览

### FM 管理台仪表盘
![管理台仪表盘](./docs/images/dashboard.jpg)

### 内置媒体库 · 短剧插件虚拟库
![短剧插件虚拟库](./docs/images/dramas.jpg)

<details>
<summary><b>点击展开：内置媒体库 · 经典高分「榜单合集」（长图）</b></summary>

![榜单合集](./docs/images/collections.jpg)
</details>

---

## ❓ 常见问题

<details>
<summary><b>1. 需要手动生成 `FREEMEDIA_ENCRYPTION_KEY` 吗？</b></summary>

不需要。留空时程序会在首次启动自动生成 32 字节随机强密钥并持久化保存至 `./data/config/.encryption_key`（只要不删除 `./data/config` 目录，更新或重建容器均自动复用）。只有当你手动传入自定义值时，才需要保证它是 32 字节 URL-safe Base64（43 个字符）。
</details>

<details>
<summary><b>2. 默认登录账号密码是多少？</b></summary>

空库首次启动默认账号密码为 **`admin` / `password`**（可通过 `FREEMEDIA_ADMIN_USER` / `FREEMEDIA_ADMIN_PASSWORD` 环境变量覆盖）。登录后请尽快在后台修改密码。
</details>

<details>
<summary><b>3. 如何开启 Intel 核显硬件转码？</b></summary>

取消 `docker-compose.yml` 中 `devices: ["/dev/dri:/dev/dri"]` 与 `group_add` 的注释，并用宿主机 `getent group video render` 核对 GID 后重启容器，再在内置媒体库后台「转码设置」中开启硬件加速。
</details>

<details>
<summary><b>4. 升级或重启后浏览器界面没变化？</b></summary>

请按 **`Ctrl + Shift + R`**（macOS `Cmd + Shift + R`）强制刷新页面以清除旧静态资源缓存。
</details>

<details>
<summary><b>5. 详细功能配置去哪看？</b></summary>

请参阅 [配置与使用手册（docs/CONFIGURATION.md）](./docs/CONFIGURATION.md)，涵盖 115 扫码、STRM 映射、整理规则、刮削与资料缺口、TG/PT/订阅、反向代理完整说明。
</details>

---

## 💬 交流与反馈

- **Telegram 交流群**：[https://t.me/fmdeia](https://t.me/fmdeia)
- **问题与建议反馈**：[GitHub Issues](https://github.com/zhufree32/FreeMedia/issues)

---

## 📄 许可与免责声明

本项目源代码闭源不公开，详见 [LICENSE](./LICENSE)。  
FreeMedia 仅作为个人媒体库整理与播放管理工具提供，**不提供、不内置、不存储任何受版权保护的影视资源**。使用过程中请遵守当地法律法规及第三方平台服务条款。
