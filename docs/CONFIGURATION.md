# FreeMedia v2.0.0 配置与使用手册

FreeMedia 是一款专为 **115 网盘** 打造的全链路媒体自动化工具与内置媒体库服务端（支持网盘 + PT 订阅入库整理一条龙、媒体信息提前清洗映射、演员中文化、洗版替换与跨库复核、115 小号负载均衡、分享直链池与免秒传播放）。本文档说明环境变量、初次上线步骤、各模块核心用法与反向代理注意事项。

---

## 1. 环境变量完整参考

| 变量名 | 必填 | 默认值 | 说明 |
| :--- | :---: | :--- | :--- |
| `POSTGRES_PASSWORD` | 否 | `freemedia_db_pass` | PostgreSQL 数据库密码（建议公网/生产改为强密码，仅建议字母和数字） |
| `FREEMEDIA_ENCRYPTION_KEY` | 否 | 自动生成 | 留空时自动生成 32 字节随机强密钥并保存至 `/app/data/.encryption_key`；手动指定须为 43 位 URL-safe Base64 |
| `FM_DATA_DIR` | 否 | `/app/data` | 持久化配置目录（存放自动生成的 `.encryption_key`） |
| `TZ` | 否 | `Asia/Shanghai` | 容器时区 |
| `ADMIN_PORT` | 否 | `15066` | 宿主机映射管理台端口 |
| `MLIB_PORT` | 否 | `18200` | 宿主机映射内置媒体库 / Emby 兼容层端口 |
| `FM_ADMIN_PUBLIC_URL` | 否 | `http://127.0.0.1:15066` | 管理台对外可访问地址（供内置库侧栏「任务队列」等链接跳转） |
| `FREEMEDIA_ADMIN_USER` | 否 | `admin` | 空库首次启动创建的管理员用户名（已有管理员时忽略） |
| `FREEMEDIA_ADMIN_PASSWORD` | 否 | `password` | 空库首次启动创建的管理员密码（登录后请尽快修改） |
| `FREEMEDIA_JWT_SECRET` | 否 | 同加密密钥 | JWT 令牌签名密钥 |
| `FREEMEDIA_JWT_EXPIRE_HOURS` | 否 | `168` | 登录令牌有效期（小时，默认 7 天） |
| `FREEMEDIA_LOG_LEVEL` | 否 | `INFO` | 运行日志级别（`DEBUG` / `INFO` / `WARNING` / `ERROR`） |
| `MAIN_115_COOKIES` | 否 | — | 可选默认 115 Cookie（推荐直接在后台扫码添加账号与终端，无需填环境变量） |

### 进阶运行参数（一般保持默认即可）

| 变量名 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `FM2_TASK_RUNNER_ENABLED` | `true` | 是否启动后台任务执行器 |
| `FM2_AUTO_LOOPS_ENABLED` | `true` | 是否启动后台自动循环（定时调度 / 监控 / 通知轮询 / 自动补缺） |
| `FM2_SCHEDULER_ENABLED` | `true` | 是否启动定时调度器 |
| `FM2_SCHEDULER_DRY_RUN` | `false` | 调度器干跑模式（设为 `true` 时仅记录日志不提交任务） |
| `FM2_TASK_POLL_SECONDS` | `2` | 任务执行器轮询间隔（秒） |
| `FM2_SCHEDULER_POLL_SECONDS` | `1` | 调度器巡检间隔（秒） |
| `FREEMEDIA_LOCAL_WATCH_ENABLED` | `true` | 是否启用本地整理目录实时监听 |
| `FREEMEDIA_MLIB_WATCH_ENABLED` | `true` | 是否启用内置媒体库目录变更监听 |
| `FREEMEDIA_DAILY_SYNC_ENABLED` | `true` | 是否启用每日 STRM 自动同步 |
| `FREEMEDIA_LIFE_MONITOR_ENABLED` | `true` | 是否启用 115 生活事件监听 |
| `FREEMEDIA_WECHAT_CLAWBOT_ENABLED` | `true` | 是否启用微信 ClawBot 消息通知 |

---

## 2. 首次部署推荐配置顺序

1. **登录并修改管理员密码**：访问 `http://服务器IP:15066/admin/`，使用初始账号密码登录，在用户管理中修改强密码。
2. **绑定 115 网盘账号**：进入「网盘管理」，扫码登录主号并按需添加多终端（减少风控）。
3. **配置基础参数**（系统设置）：
   - 填写 TMDB API Key（刮削与识别必需）及网络代理（如访问 TMDB 需要）。
   - 如需翻译简介/演职员表或豆瓣评分补全，填入对应服务配置。
   - 填写外链地址 `proxy_base_url`（供播放直链重定向与回调使用）。
4. **配置目录挂载与整理规则**（媒体整理）：
   - 确保 `docker-compose.yml` 中的本地下载目录 / STRM 目录已挂载进容器。
   - 新建整理规则（支持 115 / CloudDrive2 / 本地目录），选择运行方式（周期扫描 / 实时监控 / 手动整理）。
   - 在「命名规则」中使用可视化拖拽编辑器定制电影与剧集命名，配合「自定义词表替换」与后端真实引擎实时预览。
   - 在「洗版规则」中选择「按优先级排序」或「按权重打分」，使用内置「规则试算」确认胜负口径。
5. **配置 STRM 同步**（STRM 管理）：
   - 新建映射与同步档案（推荐 `export` 导出树模式处理大目录）。
   - 按需开启「清理失效 STRM / 空目录 / 媒体信息」（系统内置多重防风控熔断保护）。
6. **创建内置媒体库**（管理台左下角点击「内置媒体库 ↗」进入 `:18200` 后台）：
   - 新建媒体库并指向 STRM 目录或本地视频目录（支持拖拽调整媒体库顺序）。
   - 触发首次扫描后，在「刮削与元数据 → 资料缺口」手动点击「开始扫描」查看缺口报告（结果持久化保存）。
   - 确认「自动补缺」与「计划任务」周期配置。
7. **接入第三方播放器（可选）**：
   - 任何支持 Emby 协议的客户端填写 `http://服务器IP:18200`（或 HTTPS 反代地址）即可登录播放。

---

## 3. 核心功能要点说明

### 115 小号负载均衡、分享直链池与免秒传播放
- **L1 → L4 阶梯播放链路**：系统按 **L1 小号已有免秒传 → L2 分享直链池免秒传 → L3 小号秒传播放 → L4 主号直连** 自动调度，在仪表盘可实时查看各层级命中数量与平均耗时。
- **负载均衡与风控保护**：可在后台添加多组 115 小号与多终端，系统定时探测健康状态，触发风控自动冷却并切换可用终端。

### 媒体信息提前清洗映射 & 演员中文化
- 在「媒体整理 → 默认音轨与字幕」中配置轨道标签清洗与默认轨规则，整理入库阶段提前生成标准 `mediainfo` 并写入默认音轨/字幕标记，避免播放端选错音轨或字幕。
- 刮削服务支持演职员姓名中文化、角色 AI 翻译与演员头像自动补全（内网 AI 地址自动绕过代理）。

### 洗版替换与跨库复核
- 在「洗版规则」中配置「按优先级排序」或「按权重打分」，使用内置「规则试算」确认胜负口径。
- 同库出现更优版本时自动洗版替换；跨库/不同目录洗版则进入「洗版复核」，以默认展开的质量对比卡片展示新旧版本差异，由管理员一键决定替换或保留。

### 可视化命名规则与词表替换
- 左侧面板提供分组变量（基础信息 / 媒体识别 / 季集信息 / 规范标签 / 原始标签）以及快捷分隔符按钮（`路径 /`、`点号 .`、`短横 -`、`空格 ␣`）。
- 推荐优先使用 **规范标签**（`source_std`、`fps_tag`、`effect_std`、`video_codec_std`、`audio_codec_std`），空变量会自动跳过并清理多余的 `.` / `-`。
- 若需要把英文标题中的空格、冒号或逗号统一替换为 `.`，直接配置在「自定义词表替换」里，无需在模板里写复杂的 Jinja2 过滤器。

### 资料缺口生命周期与自动补缺
- **未完结剧集**：每 48 小时自动优先跟进补全。
- **陈年旧剧 / 本年已完结剧 / 电影**：正常补全 1 次后自动归档（仍可在「已归档」分桶查看与手动恢复）。
- **刚完结新剧**：跟进满 3 次后自动归档。
- **超长 / 杂乱剧**：点击「忽略」或批量忽略，不再计入待处理缺口，也不再被自动补缺重复处理。

### 榜单合集与短剧插件
- 在内置媒体库个人空间「智能合集」中勾选 3 梯队 14 份固定经典高分榜，Web 首页与第三方播放器会统一收纳在「榜单合集」下，不会挤占首页媒体库列表。
- 个人空间「插件管理」支持添加订阅源与用户隔离的短剧插件，内置沙箱执行与代理缓存。

### 任务中心与运行日志
- **任务中心**默认隐藏正常完成的系统定时任务，仅保留「手动触发 + 异常失败 + 正在执行/排队中」；系统定时任务运行时临时显示进度，完成后自动隐去，需要回看时打开「显示系统定时任务」开关即可。支持按当前筛选范围「一键清空」已结束记录。
- **运行日志**（管理台右上角）自动按 10 个业务域分类，默认开启「隐藏空闲」过滤常规心跳，并整理常见日志为易读中文摘要；点击任意日志行可展开完整原始日志与一键复制。

### 用户门户与邀请码
- 管理台「用户门户」用于配置内置媒体库登录/注册页的站点名、Logo、公告、开放注册开关、邀请码必填开关以及批量生成/管理邀请码。

---

## 4. 反向代理建议（Nginx 示例）

为管理台（`15066`）和内置媒体库（`18200`）配置独立域名时，请注意开启 **WebSocket 透传**（实时任务进度/日志流必需）及关闭播放流缓冲：

```nginx
# 管理台示例（反代 15066）
location / {
    proxy_pass http://127.0.0.1:15066;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    # WebSocket（任务中心与运行日志实时流）
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 3600s;
}

# 内置媒体库 & Emby 兼容层示例（反代 18200）
location / {
    proxy_pass http://127.0.0.1:18200;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    # 播放与转码流建议关闭缓冲
    proxy_buffering off;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}
```

配置完成后，请同步把 `.env` 中的 `FM_ADMIN_PUBLIC_URL` 更新为管理台 HTTPS 域名，并按需在管理台「系统设置」中更新外链地址。

---

## 5. 硬件转码（Intel QSV / VAAPI）

1. 确认宿主机存在核显设备：`ls -l /dev/dri`（通常有 `card0` 和 `renderD128`）。
2. 查看设备组 GID：`getent group video render`。
3. 在 `docker-compose.yml` 中取消 `devices` 与 `group_add` 的注释并填入实际 GID。
4. 执行 `docker compose up -d` 重建容器，进入内置媒体库后台「转码设置」选择硬件加速即可（异常时自动回退软件转码）。

---

## 6. 目录与数据备份建议

| 宿主机目录 | 容器路径 | 是否建议备份 |
| :--- | :--- | :---: |
| `./data/postgres` | `/var/lib/postgresql/data` | **必须**（推荐 `pg_dump -Fc`） |
| `./data/config` | `/app/data` | **必须**（含自动生成的 `.encryption_key`） |
| `./.env` | — | 如已自定义则**必须** |
| `./data/mlib-images` | `/app/mlib-images` | 按需（封面/头像缓存，可重建） |
| `./data/hls-cache` | `/app/hls-cache` | 无需（临时转码缓存） |
| `./data/logs` | `/app/logs` | 按需 |
