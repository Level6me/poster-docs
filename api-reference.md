# Poster 推送与辅助 API 参考

> 返回目录：[首页](./) ｜ [完整接入指南](./push-guide.html) ｜ [内容块深度参考](./blocks-reference.html)

---

## 1. 推送写入与实时卡片端点

鉴权方式：`Authorization: Bearer <POSTER_KEY>` 或 `X-Poster-Key: <POSTER_KEY>`（`/p/<key>/...` 路径直接携带）。

| 方法与路径 | 说明 |
| --- | --- |
| `POST /api/v1/push` | 标准 JSON 推送入口（支持 `Idempotency-Key` 幂等头） |
| `GET / POST /p/<key>/<body>` | 极简 1 段路径推送 |
| `GET / POST /p/<key>/<title>/<body>` | 极简 2 段路径推送 |
| `GET / POST /p/<key>/<title>/<subtitle>/<body>` | 极简 3 段路径推送 |
| `PUT /api/v1/cards/<card_key>` | 创建或覆盖实时数据卡片（固定 `kind=live_card`, `mode=upsert`） |
| `PATCH /api/v1/cards/<card_key>` | 原地增量刷新实时卡片（默认 `notify=false` 静默更新） |
| `DELETE /api/v1/cards/<card_key>` | 撤回并删除实时卡片 |
| `DELETE /api/v1/messages/<id_or_card_key>` | 按消息 ID 或 `card_key` 撤回并删除普通消息 |

---

## 2. 媒体上传与契约探针端点

| 方法与路径 | 鉴权 | 说明 |
| --- | --- | --- |
| `POST /api/v1/media` | 需要 Push Key | 上传图片（PNG/JPEG/WebP/GIF，≤ 5MB），支持 `multipart/form-data`、原始二进制流与 JSON Base64；按 SHA-256 去重返回 `/media/<sha256>.<ext>` |
| `GET /media/<id>` | Capability URL | 读取已上传媒体（`Cache-Control: private, no-store`） |
| `GET /api/v1/schema` | 免鉴权 | 返回机器可读的 `poster.push.v1` 完整 JSON 契约 |
| `GET /health` | 免鉴权 | 健康检查，返回 `{"status":"ok","version":...,"schema_version":1}` |

---

## 3. 常用查询辅助端点（按需供接入脚本使用）

| 方法与路径 | 鉴权 | 说明 |
| --- | --- | --- |
| `GET /api/app/channels` | `X-Poster-Key` | 查询当前信箱的频道列表、父子层级（`parent_id`）及未读统计 |
| `GET /api/app/cards` | `X-Poster-Key` | 查询当前全部实时数据卡片 |

---

## 4. 常见响应与排查

### 成功响应示例（`POST /api/v1/push`）

```json
{
  "ok": true,
  "id": 1024,
  "card_key": "ops-deploy-42",
  "channel": "ops/deploy",
  "kind": "message"
}
```

### 常见错误码

| HTTP 状态码 | 常见原因 | 排查方式 |
| --- | --- | --- |
| `400 Bad Request` | JSON 语法错误、内容为空或上传媒体超过 5MB / 非法格式 | 检查请求体编码是否为 UTF-8 合法 JSON |
| `401 Unauthorized` | 未传或传错 `POSTER_KEY` | 核对 `Authorization: Bearer <POSTER_KEY>` 请求头 |
| `403 Forbidden` | 当前密钥配置了 `channel_scope` 且目标频道不在允许范围内 | 检查该子密钥的频道范围或更换对应密钥 |
| `413 Payload Too Large` | 请求体超过服务端大小上限 | 将大图先通过 `POST /api/v1/media` 上传后再引用 `/media/...` |
| `429 Too Many Requests` | 触发服务端频率限制 | 对高频状态更新改用 `PATCH /api/v1/cards/<key>` 并合并节流 |

### 内容块未显示排查三步法

1. 检查是否把 `gallery` 或 `markdown` 写在了顶层（这两者必须放入 `blocks` 数组）；
2. 检查 `blocks` 中 `type` 是否在 7 种标准类型内，以及必填字段（如 `metrics.items`、`progress.percent`、`timeline.items`）是否非空；
3. 检查图片/动作 URL 是否为合法 `http(s)` 或 `/media/...`（`webhook` 动作禁止内网地址）。
