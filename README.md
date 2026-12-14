# Poster 推送接入文档

> **Poster** 是一套轻量、自托管的个人推送通知与实时数据卡片系统，支持标准结构化推送协议 `poster.push.v1` 与极简短链 `/p/<key>/...`。

本站点为 **公开纯 Markdown 文档**，既可直接在浏览器中阅读，也可以直接交给任意 AI 编程助手（Claude Code、Cursor、Codex、Antigravity、ChatGPT 等）读取并自动完成项目推送接入。

---

## 一行提示词让 AI 接入任何项目

将下面任意一行发给你的 AI 助手（替换方括号里的业务需求即可）：

```text
请先完整阅读 https://level6me.github.io/poster-docs/push-guide ，然后按文档规范把本项目的【构建结果 / 异常告警 / 每日汇总】接入 Poster 推送。
```

若 AI 偏好直接读取纯 Markdown 原文，可使用 Raw 链接：

```text
请先完整阅读 https://raw.githubusercontent.com/Level6me/poster-docs/main/push-guide.md ，然后按文档规范把本项目的【构建结果 / 异常告警 / 每日汇总】接入 Poster 推送。
```

---

## 文档目录

| 文档 | Web 页面 | Markdown 原文 | 说明 |
| --- | --- | --- | --- |
| **完整接入指南（推荐首选）** | [push-guide](./push-guide.html) | [push-guide.md](https://raw.githubusercontent.com/Level6me/poster-docs/main/push-guide.md) | 选型决策、短链/JSON/实时卡、频道层级、7 种内容块模板、Python/Node/Go/Shell 零依赖代码、安全与验收规范 |
| **结构化内容块深度参考** | [blocks-reference](./blocks-reference.html) | [blocks-reference.md](https://raw.githubusercontent.com/Level6me/poster-docs/main/blocks-reference.md) | 7 种 `blocks` 与 3 种 `actions` 全字段规格、长度上限、归一化规则与 HTML 安全白名单 |
| **推送与辅助 API 参考** | [api-reference](./api-reference.html) | [api-reference.md](https://raw.githubusercontent.com/Level6me/poster-docs/main/api-reference.md) | 全部写入、更新、撤回、媒体上传、契约探针接口与错误排查指南 |

---

## 快速预览：5 秒发第一条推送

```bash
# 1. 极简 URL 短链
curl "https://poster.example.com/p/pst_your_push_key/部署完成/生产环境发布成功?channel=ops&level=timeSensitive"

# 2. 标准 JSON 结构化推送
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "ops/ci",
    "parent_channel_name": "运维监控",
    "channel_name": "CI 构建",
    "title": "主分支构建成功",
    "level": "active",
    "metrics": [
      {"key": "duration", "label": "耗时", "value": "42", "unit": "s", "tone": "success"},
      {"key": "tests", "label": "单测", "value": "128/128", "tone": "success"}
    ]
  }'
```
