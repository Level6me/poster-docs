---
title: Wiki 总览与 AI 接入
section: 快速上手
next_title: 推送接入指南与代码模板
next_url: ./push-guide.html
---

# Poster 技术 Wiki 总览

**Poster** 是一套轻量、自托管的个人推送通知与实时数据卡片系统，围绕原生 **iOS 客户端** 与自有推送协议 **`poster.push.v1`** 构建。单进程 Python + SQLite WAL 架构，零 Redis / MQ 重依赖，支持毫秒级 APNs / SSE 实时触达、iOS 灵动岛后台进度更新、三级频道自动归类与独立密钥多信箱隔离。

---

## 一行提示词让 AI 自动接入任何项目

如果你希望让任意 AI 编程助手（Claude Code、Cursor、Codex、Antigravity、ChatGPT 等）自动把你的业务项目接入 Poster 推送，直接发送下面一行提示词即可（替换方括号中的场景描述）：

```text
请先完整阅读 https://level6me.github.io/poster-docs/push-guide.html ，按需查阅同站点其他 Wiki 分页，然后按规范把本项目的【构建通知 / 服务告警 / 定时汇总】接入 Poster 推送。
```

> **提示**：本站所有文档均为静态预渲染 HTML 与纯 Markdown 源文件，任意 AI 网页抓取工具均可直接完整读取，无前端 JS 渲染空白问题。

---

## Wiki 全量分页导航

### 一、快速上手
1. **[Wiki 总览与 AI 接入](./wiki.html)**（本页）：系统定位、AI 一行接入提示词与全站文档地图。
2. **[推送接入指南与代码模板](./push-guide.html)**：推送形态选型决策、环境变量与安全红线、5 秒发第一条推送、Python / Node.js / Go / Shell / GitHub Actions 零依赖完整模板与 AI 验收清单。

### 二、协议与内容规范
3. **[消息规范与 7 种内容块](./blocks-reference.html)**：`poster.push.v1` 完整技术参考——数据模型分层、全部顶层字段与别名、4 种推送级别（`level`）、9 种语义色（`tone`）、7 种标准结构化内容块（`metrics` / `progress` / `bilingual` / `timeline` / `markdown` / `gallery` / `html`）逐块深度规格与完整 `curl` 示例、3 种交互动作（`actions`）、HTML 双层安全白名单与 7 块全量混排示例。
4. **[三级频道与实时数据卡片](./channels-cards.html)**：一级/二级/三级频道层级自动创建与元数据回填（`parent_channel_*`、`channel_*`）、实时卡片生命周期（`card_mode` / `card_state` / `stale_after` / `ends_in` / `hide_after`）、`PUT / PATCH / DELETE` 增量刷新、`history` 趋势折线与 iOS 灵动岛联动。
5. **[推送与 HTTP API 全量手册](./api-reference.html)**：全部推送写入端点、极简短链 `/p/<key>/...`、`Idempotency-Key` 幂等去重、媒体上传与读取、契约探针、客户端应用接口 `/api/app/*` 及响应/错误码排查表。

### 三、系统架构与安全
6. **[核心架构与数据模型](./architecture.html)**：服务端代码分层、独立密钥多信箱隔离机制、SQLite WAL + FTS5 `trigram` 全文索引、完整数据表结构与多级分类统计上卷规则。
7. **[实时推送、APNs 与 SSE](./realtime.html)**：原生 iOS APNs HTTP/2 连接与 ES256 JWT 自动轮换、4KB 载荷自动裁剪策略、NSE 富媒体附件预缓存、灵动岛 ActivityKit 后台更新、静默撤回与角标同步、SSE `Last-Event-ID` 断线补偿及频道免打扰时段。
8. **[安全架构与最佳实践](./security.html)**：四层鉴权边界、设备证明（`device_id` + `device_secret`）防劫持、会话吊销与全局踢下线、可信反向代理配置、出站 Webhook 双阶段 SSRF + DNS Pinning 防护、富文本与 HTML 消毒及媒体阅后即焚。

### 四、部署与排障
9. **[部署运维、环境变量与 FAQ](./deployment.html)**：Docker Compose 安全加固部署、本地 Python 运行、Nginx / Caddy HTTPS 反向代理（含 SSE 零缓冲调优）、SQLite WAL 在线热备恢复、全量环境变量参考表与高频故障排查 FAQ。
