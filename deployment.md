---
title: 部署运维、环境变量与 FAQ
section: 部署与排障
prev_title: 安全架构与最佳实践
prev_url: ./security.html
---

# 部署运维、环境变量与常见问题 FAQ

本页覆盖 Poster 开源服务端（[Level6me/poster](https://github.com/Level6me/poster)，Apache-2.0 协议）的一键自动安装、Docker Compose 生产部署、本地 Python 运行、HTTPS 反向代理调优（含 SSE 零缓冲）、SQLite WAL 热备恢复、完整环境变量参考表以及高频故障排查。

---

## 0. 一键安装与极简部署（推荐 · 仅需填写域名）

已发布至 PyPI（[`poster-server`](https://pypi.org/project/poster-server/)），部署时**仅需传入你的服务端域名 `POSTER_DOMAIN`**，Passkey 无密码认证、常见可信反代网段、Web Push VAPID 与官方零知识 APNs 中继均自动启用，无需手动填写额外密钥或 Apple `.p8` 证书：

```bash
# 方式 A：uv / uvx 一行运行（推荐）
uv tool install poster-server
POSTER_DOMAIN=poster.example.com poster   # 启动服务
poster invite                             # 生成一次性 Passkey 邀请码
uv tool upgrade poster-server             # 升级到最新版本

# 免安装直接体验
POSTER_DOMAIN=poster.example.com uvx poster-server

# 方式 B：一键常驻托管脚本（支持 docker / systemd / uv / pm2，更新自动 SQLite 热备）
curl -fsSL https://raw.githubusercontent.com/Level6me/poster/main/deploy.sh | bash -s -- install --domain poster.example.com

# 已安装后常用运维命令
poster update     # 自动热备数据库 + 拉取升级 + 健康校验
poster status
poster logs
poster backup
poster uninstall
```

---

## 1. Docker Compose 生产部署

Poster 容器默认开启高标准安全加固：
- 非 root 运行（`uid=1000 / gid=1000`）
- 只读根文件系统（`read_only: true`）与 `64m` 内存 `/tmp`
- 禁用全部 Linux Capabilities（`cap_drop: [ALL]`）与提权（`no-new-privileges:true`）
- 内存上限 `512m`、进程上限 `128`，每 30 秒自动探测 `/health`

### 步骤 1：准备数据目录权限

> **必须执行**：容器进程以 `uid=1000` 运行，宿主机 `./data` 必须归属 `1000:1000`，否则容器启动自检会直接退出。

```bash
mkdir -p ./data
sudo chown -R 1000:1000 ./data
# 若启用原生 iOS APNs，放入 .p8 私钥并收敛权限
chmod 400 ./data/apns_auth_key.p8
```

### 步骤 2：配置 `.env`

```dotenv
# 宿主机绑定地址（前置反代场景保持 127.0.0.1）
POSTER_BIND_HOST=127.0.0.1
POSTER_BIND_PORT=8095

# 管理员密码（对外监听时强烈建议配置高强度随机密码）
POSTER_ADMIN_PASSWORD=请替换为高强度随机密码

# 反向代理必填：可信代理 IP 或 CIDR
POSTER_TRUSTED_PROXIES=127.0.0.1,172.16.0.0/12

# 原生 iOS APNs 配置（可选）
POSTER_APNS_KEY_PATH=/data/apns_auth_key.p8
POSTER_APNS_KEY_ID=你的10位KeyID
POSTER_APNS_TEAM_ID=你的10位TeamID
POSTER_APNS_BUNDLE_ID=com.example.poster.ios
POSTER_APNS_USE_SANDBOX=0
POSTER_APNS_CRITICAL_ALERTS=0

# 媒体存储与自动清理策略（可选）
POSTER_MEDIA_MAX_MB=1024
POSTER_MEDIA_TTL_SECONDS=0
POSTER_MEDIA_BURN_AFTER_READ_SECONDS=0
```

### 步骤 3：启动与健康验收

```bash
docker compose up -d --build
docker compose logs -f poster
curl -s http://127.0.0.1:8095/health
```

---

## 2. 本地 Python 运行（开发 / 裸机）

```bash
python3.13 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

export POSTER_HOST=127.0.0.1
export POSTER_PORT=8095
export POSTER_DB_PATH=./data/poster.db
export POSTER_ADMIN_PASSWORD=your_strong_password

python3 -m poster
```

> 当 `POSTER_HOST` 非本机回环地址且未配置 `POSTER_ADMIN_PASSWORD` 时，除非显式设置 `POSTER_ALLOW_PUBLIC=1`，服务端将主动拒绝启动。

---

## 3. HTTPS 反向代理配置（含 SSE 零缓冲调优）

iOS 正式客户端强制 HTTPS，配置反代时务必注意两点：
1. 透传 `X-Forwarded-For` 与 `X-Forwarded-Proto`，并在 `.env` 配置 `POSTER_TRUSTED_PROXIES`；
2. 对 SSE 长连接端点 `/api/app/stream` 关闭代理缓冲并拉长读超时。

### Nginx / OpenResty 示例

```nginx
server {
    listen 443 ssl http2;
    server_name poster.example.com;

    ssl_certificate     /path/to/fullchain.pem;
    ssl_certificate_key /path/to/privkey.pem;
    client_max_body_size 12m;

    location = /api/app/stream {
        proxy_pass http://127.0.0.1:8095;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 3600s;
        add_header X-Accel-Buffering no;
    }

    location / {
        proxy_pass http://127.0.0.1:8095;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Caddy 示例

```caddyfile
poster.example.com {
    reverse_proxy 127.0.0.1:8095 {
        flush_interval -1
    }
}
```

---

## 4. 数据在线热备与恢复

### 在线一致性热备（SQLite WAL）

```bash
sqlite3 ./data/poster.db ".backup './backup-poster-$(date +%Y%m%d).db'"
tar -czf "./backup-media-$(date +%Y%m%d).tar.gz" -C ./data media
```

### 恢复流程

```bash
docker compose down
cp ./backup-poster-YYYYMMDD.db ./data/poster.db
rm -f ./data/poster.db-wal ./data/poster.db-shm
tar -xzf ./backup-media-YYYYMMDD.tar.gz -C ./data
sudo chown -R 1000:1000 ./data
docker compose up -d
```

---

## 5. 环境变量全量参考

### 5.1 基础监听、日志与存储

| 变量名 | 默认值 | 说明 |
| --- | --- | --- |
| `POSTER_DOMAIN` | 空 | **唯一推荐配置项**：服务端访问域名（如 `poster.example.com`），自动启用 Passkey 无密码登录、可信反代网段与官方 APNs 中继 |
| `POSTER_APNS_RELAY_URL` | `https://poster-apns.012343210.xyz/v1/apns` | 默认内置官方零知识 APNs 中继，无需 `.p8` 证书即可推送至官方 iOS App；设为 `off` 关闭，配置本地 `.p8` 时自动直连 Apple |
| `POSTER_HOST` | `0.0.0.0` | HTTP 服务监听地址 |
| `POSTER_PORT` | `8095` | HTTP 服务监听端口 |
| `POSTER_BIND_HOST` | `127.0.0.1` | Docker Compose 宿主机映射地址 |
| `POSTER_BIND_PORT` | `8095` | Docker Compose 宿主机映射端口 |
| `POSTER_DB_PATH` | `./data/poster.db` | SQLite 数据库路径，同级目录自动存放 `media/` |
| `POSTER_DEFAULT_PUSH_KEY` | 自动生成 `pst_...` | 首次建库时创建的默认推送密钥 |
| `POSTER_PUSH_RATE_LIMIT` | `240` | 单个有效推送密钥每 60 秒最大写入次数 |
| `POSTER_MEDIA_RATE_LIMIT` | `600` | 已认证密钥/会话每 60 秒最大媒体上传次数（超限返回 `429` + `Retry-After`） |
| `POSTER_LOG_LEVEL` | `INFO` | 日志级别（`DEBUG` / `INFO` / `WARNING` / `ERROR`） |
| `TZ` | `Asia/Shanghai` | 服务时区，决定频道免打扰时段判定基准 |

### 5.2 鉴权与网络安全

| 变量名 | 默认值 | 安全级别 | 说明 |
| --- | --- | --- | --- |
| `POSTER_ADMIN_PASSWORD` | 空 | **生产推荐** | 管理员密码；非本机监听时未配置则拒绝启动（除非显式开启公开模式） |
| `POSTER_TRUSTED_PROXIES` | 空 | **反代必填** | 逗号分隔的可信反代 IP / CIDR，控制 `X-Forwarded-*` 信任边界 |
| `POSTER_ALLOW_PUBLIC` | 空 | 谨慎开启 | 设为 `1` 允许无管理密码对外监听 |
| `POSTER_ALLOW_PUBLIC_WRITES` | 空 | **默认关闭** | 公开模式下匿名写接口默认 403，仅设为 `1` 放行 |
| `POSTER_ALLOW_PRIVATE_WEBHOOKS` | 空 | **危险开关** | 跳过出站 DNS 私网拦截，**生产严禁开启** |
| `POSTER_ALLOW_LEGACY_SESSION_TOKENS` | 空 | 默认关闭 | 仅临时兼容旧版两段式会话令牌 |

### 5.3 原生 iOS APNs 配置

| 变量名 | 默认值 | 说明 |
| --- | --- | --- |
| `POSTER_APNS_KEY_ID` | 空 | Apple Developer 10 位 Auth Key ID |
| `POSTER_APNS_TEAM_ID` | 空 | Apple Developer 10 位 Team ID |
| `POSTER_APNS_BUNDLE_ID` | 空 | iOS 主 App Bundle ID |
| `POSTER_APNS_KEY_PATH` | `/data/apns_auth_key.p8` | `.p8` EC P-256 私钥路径（建议 `chmod 400`） |
| `POSTER_APNS_KEY_P8` | 空 | 内联 `.p8` PEM 文本（支持 `\n` 转义），优先于路径 |
| `POSTER_APNS_USE_SANDBOX` | `0` | 默认 APNs 环境（`1` 沙盒 / `0` 生产，设备注册时优先采用设备自报环境） |
| `POSTER_APNS_CRITICAL_ALERTS` | `0` | 具备 Apple Critical Alerts 权限时设为 `1`，否则降级 `time-sensitive` |

### 5.4 媒体存储与清理策略

| 变量名 | 默认值 | 说明 |
| --- | --- | --- |
| `POSTER_MEDIA_MAX_MB` | `1024` | `media/` 最大磁盘占用（MB），超限按最旧访问自动淘汰；`0` 不限 |
| `POSTER_MEDIA_TTL_SECONDS` | `0` | 媒体最长留存秒数，超期自动清理；`0` 不限 |
| `POSTER_MEDIA_BURN_AFTER_READ_SECONDS` | `0` | 阅后即焚：首次读取后延迟 N 秒删除服务端源文件 |

---

## 6. 常见故障排查（FAQ）

### Q1：Docker 启动立刻退出，提示 `/data is not writable by uid 1000`
宿主机 `./data` 属主不是 `1000:1000`。执行 `sudo chown -R 1000:1000 ./data` 后重启即可。

### Q2：客户端一直显示「重连中」或收不到实时刷新
Nginx/OpenResty 默认启用 `proxy_buffering on` 与 60 秒读超时，会攒缓冲并频繁断开 SSE。请按上文为 `location = /api/app/stream` 关闭 `proxy_buffering` 并设置 `proxy_read_timeout 3600s;`。

### Q3：iOS 推送收不到或日志报 `BadDeviceToken`
1. 核对设备注册环境（Xcode Debug 为 Sandbox，TestFlight / App Store 为 Production）；
2. 核对 `POSTER_APNS_BUNDLE_ID` 与 iOS 实际 Bundle ID 完全一致；
3. 核对 `.p8` 私钥属主为 `1000:1000` 且权限为 `400`。

### Q4：传入的 `blocks` 里某些块或 HTML 标签没有显示
1. 检查是否把 `gallery` 或 `markdown` 写在了顶层（这两者无顶层简写，必须放入 `blocks` 数组）；
2. 检查 `bilingual` 译文/原文是否皆空，或 `progress.percent` 是否误传了布尔值；
3. 检查是否使用了被安全白名单拦截的 `<script>` / `<iframe>` / `<svg>` 或 `position`/`url(` 等 CSS；
4. 直接查询完整详情 `GET /api/app/messages/<id>`（勿加 `lite=1`）核对入库归一化结果。

### Q5：如何确认当前服务端的精确协议契约？
直接请求 `GET https://你的域名/api/v1/schema`（免鉴权），即可拿到当前运行版本实时导出的完整 `poster.push.v1` JSON 契约。
