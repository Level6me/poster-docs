# Poster 推送接入文档

> **Poster** 是一套轻量、自托管的个人推送通知与实时数据卡片系统，支持标准结构化推送协议 `poster.push.v1` 与极简短链 `/p/<key>/...`。

---

## 一行提示词让 AI 接入任何项目

将下面这行提示词发给你的 AI 助手（可在末尾补充你的具体推送要求）：

```text
请先完整阅读 https://level6me.github.io/poster-docs/push-guide.html 及同站 Wiki 文档，按规范结合本项目需求接入 Poster 推送与实时卡片。
```

---

## 文档目录

| 文档 | 页面链接 | 说明 |
| --- | --- | --- |
| **Poster 官网首页** | [首页](./) | 产品特性、交互式推送效果预览与一键复制 AI 提示词 |
| **完整接入指南（推荐首选）** | [push-guide.html](./push-guide.html) | 选型决策、短链/JSON/实时卡、频道层级、内容块模板、Python/Node/Go/Shell 零依赖代码、安全与验收规范 |
| **结构化内容块深度参考（含 Blocks v2）** | [blocks-reference.html](./blocks-reference.html) | 7 种基础块 + **19 种 Blocks v2 仪表盘可视化块**、`patch_blocks` 增量补丁、3 种 `actions` 全字段规格与 HTML 安全白名单 |
| **推送与辅助 API 参考** | [api-reference.html](./api-reference.html) | 全部写入、更新、撤回、媒体上传、契约探针接口与错误排查指南 |
