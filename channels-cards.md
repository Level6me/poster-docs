---
title: 三级频道与实时数据卡片
section: 协议与内容规范
prev_title: 消息规范与 106 种内容块
prev_url: ./blocks-reference.html
next_title: 推送与 HTTP API 全量手册
next_url: ./api-reference.html
---

# 三级频道与实时数据卡片

Poster 原生支持**三级父子频道目录自动归类**与**可原地静默刷新的实时数据卡片（Live Cards）**，适用于把大量项目通知按业务域井井有条地组织起来，并将高频变化的状态看板与 iOS 灵动岛联动。

---

## 1. 三级频道层级与自动归类

Poster 的频道表通过 `parent_id` 维护最多**三级层级（一级分类 → 二级分类 → 三级分类）**，并在首次收到推送时自动创建不存在的频道。

### 1.1 两种声明方式

#### 方式 1：斜杠路径写法（推荐）
在 `channel` 中直接用 `/` 分隔父子频道，同时传入父子显示名称、图标与语义色：

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "ops/prod",
    "parent_channel_name": "运维监控",
    "parent_channel_icon": "🛠️",
    "parent_channel_color": "indigo",
    "channel_name": "生产集群",
    "channel_icon": "https://cdn.example.com/icons/k8s.png",
    "channel_color": "danger",
    "title": "节点内存告警",
    "body": "node-03 内存使用率达到 92%，请及时排查。",
    "level": "timeSensitive"
  }'
```

#### 方式 2：独立 `subchannel` 字段（同样兼容极简 URL）

```bash
curl -G "https://poster.example.com/p/pst_your_push_key/CI构建完成/main分支测试通过" \
  --data-urlencode "channel=dev" \
  --data-urlencode "subchannel=ci" \
  --data-urlencode "channel_icon=🚀"
```

### 1.2 频道层级聚合与图标保护规则

1. **自动统计上卷**：查询频道列表时，父频道的 `unread`、`total`、`live_cards` 自动聚合自身及全部后代子频道，同时保留直属计数（`direct_unread`、`direct_total`、`direct_live_cards`）。
2. **下钻查询与批量已读**：按父频道筛选消息流、线程流、执行一键已读或按范围清空时，服务端自动覆盖其下所有多级子频道。
3. **默认名称/图标自动回填与锁定保护**：
   - 推送时携带的 `channel_name` / `channel_icon` / `parent_channel_name` / `parent_channel_icon` 会在新建频道或频道仍处于默认占位状态时自动回填；
   - 若用户已在 iOS 客户端手动编辑并锁定图标（`icon_locked = 1`），后续推送默认不覆写，除非本次请求显式传入 `"channel_icon_force": true`。
4. **免打扰继承**：子频道未单独配置 `quiet_start` / `quiet_end` 时，自动继承所属父频道的免打扰时段。
5. **级联删除**：删除一个父频道会级联删除其下所有多级子频道及名下全部消息、实时卡与历史记录。

---

## 2. 实时数据卡片（`live_card`）全生命周期

与普通消息不同，实时数据卡片以 **`card_key`** 为唯一主键（同信箱内 `UNIQUE(owner_key_id, card_key)`），持续原地刷新而不产生多条重复消息，默认不计入未读数。

### 2.1 两种卡片模式（`card_mode`）

| `card_mode` | 适用场景 | 客户端徽标 | 自动流转规则 |
| --- | --- | --- | --- |
| **`persistent`** *(默认)* | 常驻监控看板（油价、股价、服务器负载、天气） | 绿色「实时」 | 持续展示；若配置 `stale_after` 且超时未更新，自动派生 `stale`（已过期）提示 |
| **`process`** | 有明确终点的过程任务（CI 构建、镜像同步、批量导入、天气预警倒计时） | 蓝色「进度」 | 进度达 `100%` 或到达 `ends_at` 自动流转为 `completed`，并按 `hide_after` 自动收纳进「已结束」折叠区 |

### 2.2 卡片状态与自动隐藏控制

| 字段 | 说明 |
| --- | --- |
| `card_state` | `live`（进行中）/ `paused`（已暂停）/ `completed`（已完成）/ `failed`（失败） |
| `state_label` | 自定义短状态文案（≤ 24 字，如 `已休市`、`已签收`、`发布完成`） |
| `stale_after` | 秒数；超过该时间无新推送时自动显示「数据陈旧」状态 |
| `ends_at` / `ends_in` | 进度卡计划结束时间（Unix 时间戳、ISO-8601 或相对秒数 `ends_in`） |
| `hide_after` | 进度卡结束后的自动隐藏延迟秒数（默认 `0` 立即收纳，`-1` 永不自动隐藏） |
| `complete_ttl` | 进入终态后自动从数据库彻底清理的秒数 |

> **恢复活跃**：对已结束/已隐藏的卡片再次 `PATCH` 为 `"card_state": "live"`（或将 `ends_at` 延后至未来），卡片会立刻恢复显示并清除旧的结束时间。

### 2.3 刷新频率规范（推送端主导 · 最低 1 秒间隔）

- **刷新节奏由推送端自行控制**：不同业务的实时卡可按实际需求决定推送频率（如行情/构建进度 `1~5 秒`、服务监控 `10~60 秒`、油价/天气按小时更新），客户端不额外限制业务节拍。
- **协议最低刷新间隔为 `1 秒`（1 次/秒/卡）**：低于 `1 秒` 的高频连续 `PATCH` 会按 `1 秒` 周期自动合并最新帧，防止移动端过度重绘与耗电；关键状态切换（如 `live → completed / failed`）与新增卡片不受延迟影响、即时生效。

### 2.4 按块局部增量更新（`patch_blocks`）与 Bento 列表外露

结合 **Blocks v2（19 种原生仪表盘块）**，实时卡不再局限于单一指标瓷砖，列表页直接以 Bento 嵌套子卡原生渲染最多 6 个可视化块（自动跳过 `display: "detail"`），点开详情抽屉展示完整分区。

在 1Hz 高频监控场景下，无需每次 `PATCH` 重传整张卡片的 `blocks` 数组，只需提交 **`patch_blocks`** 按 `block.id` 定向更新：

- **图表滑动窗口追加**：`{"id": "net-eth0", "append": {"up": 6.7, "down": 5.5}, "latest": {"up": "6.7 K/s", "down": "5.5 K/s"}}`（自动保留最近 120 点）
- **终端日志追加**：`{"id": "deploy-log", "append_lines": [{"ts": "11:32:01", "level": "info", "text": "healthy"}]}`（自动保留最近 30 行）
- **心跳格追加**：`{"id": "api-up", "append_point": "ok", "uptime": "99.98%", "latency": "28 ms"}`（自动保留最近 60 格）
- **原地替换字段 / 移除块**：支持直接覆盖同 `id` 块的任意字段（含 `row` 内部子块），或传 `{"id": "...", "remove": true}` 动态移除。

---

## 3. 实战场景完整示例

### 场景 A：行情 / 油价常驻实时看板（自动绘制趋势折线 + 阈值弹窗）

```bash
# 1. 首次创建置顶实时卡（PUT 固定 kind=live_card, mode=upsert）
curl -X PUT "https://poster.example.com/api/v1/cards/oil-monitor" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "market/oil",
    "parent_channel_name": "行情监测",
    "channel_name": "今日油价",
    "title": "汽油价格看板",
    "pinned": true,
    "stale_after": 86400,
    "metrics": [
      {"key": "92", "label": "92#汽油", "value": "7.45", "unit": "元/升", "tone": "accent"},
      {"key": "95", "label": "95#汽油", "value": "7.94", "unit": "元/升", "tone": "danger"}
    ]
  }'

# 2. 定时静默刷新（默认 notify=false 不打扰锁屏，自动追加 history 折线采样点）
curl -X PATCH "https://poster.example.com/api/v1/cards/oil-monitor" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "metrics": {"95": {"value": "7.88", "delta": "-0.06", "tone": "success"}},
    "timeline_append": {"title": "例行调价", "text": "95# 汽油下调至 7.88 元/升", "tone": "success"}
  }'

# 3. 突破预警阈值时，显式传 notify=true + level=timeSensitive 触发锁屏提醒
curl -X PATCH "https://poster.example.com/api/v1/cards/oil-monitor" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "notify": true,
    "level": "timeSensitive",
    "summary": "95# 汽油跌破 7.80 元预警线",
    "metrics": {"95": {"value": "7.76", "delta": "-0.12", "tone": "success"}}
  }'
```

### 场景 B：过程任务进度卡 + Surface v2 桌面/锁屏小组件联动

```bash
# 1. 启动过程任务并经 surface.live_activity="start" 远程直接拉起灵动岛与实时活动
curl -X PUT "https://poster.example.com/api/v1/cards/deploy-prod-42" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "ops/ci",
    "title": "生产集群发布 #42",
    "card_mode": "process",
    "ends_in": 600,
    "hide_after": 300,
    "pinned": true,
    "summary": "正在构建容器镜像",
    "progress": {"label": "发布流水线", "percent": 25, "status": "1/4 构建镜像", "tone": "accent"},
    "surface": {
      "live_activity": "start",
      "template": "progress",
      "icon": "shippingbox.fill",
      "compact_trailing": "25%"
    }
  }'

# 2. 后台推进进度（同步原地刷新 iOS 灵动岛、锁屏实时活动与桌面小组件，完成后 30s 自动解散）
curl -X PATCH "https://poster.example.com/api/v1/cards/deploy-prod-42" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "card_state": "completed",
    "summary": "全部节点滚动升级完成",
    "progress": {"percent": 100, "status": "4/4 已完成", "tone": "success"},
    "state_label": "上线成功",
    "surface": {"live_activity": "end", "dismiss_after": 30},
    "notify": true
  }'

# 3. 如需手动撤回卡片
curl -X DELETE "https://poster.example.com/api/v1/cards/deploy-prod-42" \
  -H "Authorization: Bearer pst_your_push_key"
```

### 场景 C：Blocks v2 多分区监控实时看板（Bento + 1Hz 按块局部追加）

```bash
# 1. 创建含三环负载 + 分段环 + 双折线网卡 + 详情页磁盘表的 Bento 实时看板
curl -X PUT "https://poster.example.com/api/v1/cards/server-node-01" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "ops/servers",
    "title": "node-01.example.com",
    "subtitle": "2C 1.1G · Linux",
    "pinned": true,
    "blocks": [
      {"type": "section", "title": "CPU", "icon": "cpu", "tone": "accent", "badge": "2 C"},
      {
        "type": "rings",
        "id": "ring-cpu",
        "style": "segmented",
        "center_text": "16%",
        "rings": [
          {"label": "系统", "value": 7.4, "max": 100, "tone": "warning"},
          {"label": "用户", "value": 5.7, "max": 100, "tone": "danger"},
          {"label": "I/O", "value": 2.8, "max": 100, "tone": "success"}
        ],
        "stats": [
          {"label": "系统", "value": "7.4%", "tone": "warning"},
          {"label": "用户", "value": "5.7%", "tone": "danger"},
          {"label": "I/O", "value": "2.8%", "tone": "success"},
          {"label": "空闲", "value": "83.8%", "tone": "neutral"}
        ]
      },
      {"type": "section", "title": "磁盘分区", "icon": "internaldrive", "tone": "warning", "display": "detail"},
      {
        "type": "table",
        "id": "disk-tbl",
        "display": "detail",
        "columns": [{"label": "名称"}, {"label": "已用", "align": "trailing"}, {"label": "大小", "align": "trailing"}, {"label": "已用%", "align": "trailing"}],
        "rows": [[{"text": "/dev/sda2", "mono": true}, {"text": "9 G", "mono": true}, {"text": "21 G", "mono": true}, {"text": "44%", "percent": 44, "tone": "success"}]]
      },
      {"type": "section", "title": "网卡 eth0", "icon": "network", "tone": "indigo"},
      {
        "type": "chart",
        "id": "net-eth0",
        "kind": "area",
        "height": 100,
        "unit": "KB/s",
        "y_min": 0,
        "series": [
          {"key": "up", "label": "UP ↑", "tone": "success", "latest": "6.7 K/s", "values": [0.2, 0.4, 6.2, 3.1, 6.7]},
          {"key": "down", "label": "DOWN ↓", "tone": "accent", "latest": "5.5 K/s", "values": [0.1, 0.3, 2.8, 2.1, 5.5]}
        ]
      }
    ]
  }'

# 2. 1Hz 极轻增量刷新：仅更新 CPU 环并给网卡曲线追加最新 1 个采样点
curl -X PATCH "https://poster.example.com/api/v1/cards/server-node-01" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "patch_blocks": [
      {"id": "ring-cpu", "center_text": "21%", "rings": [{"label": "系统", "value": 9.1, "max": 100, "tone": "warning"}, {"label": "用户", "value": 8.4, "max": 100, "tone": "danger"}, {"label": "I/O", "value": 3.5, "max": 100, "tone": "success"}]},
      {"id": "net-eth0", "append": {"up": 8.2, "down": 6.1}, "latest": {"up": "8.2 K/s", "down": "6.1 K/s"}}
    ]
  }'
```

### 实时卡列表预览「零裁切 · 整块容量装箱」与头尾规范（硬规定）

实时卡列表采用 **整块容量槽位装箱（1U ≈ 80pt），绝不拦腰裁切组件**——放得下就完整显示，放不下则整块移至详情页：

- **整卡总容量**：标准模式 **`3U`**（约 `240pt`）；自由画布模式 **`4U`**（约 `320pt`，可通过 `card_layout.max_preview_units` 设为 `1..4`）。
- **四档组件容量（106 种 Block 全覆盖）**：
  - **XL（`4U`，独占 1 个）**：`candlestick`（股票 K 线，列表态自动隐藏工具栏与统计格，发了就只完整展示这 1 个 K 线）
  - **L（`3U`，1 个或配 1 个 S）**：大图 `chart`、`radar`、`treemap`、`scatter`、`sankey`、`eval_matrix`、`training_loss`、`topology`、`gantt`、`calendar_grid`、`order_book`
  - **M（`2U`，最多 2 个）**：`hero_kpi`、`stat_grid`、`rings`、`gauge`、`donut`、`heatmap`、`table`、`node_grid`、`rank_bars`、`log_tail`、`weather`、`flight`、`allocation`、`spark_list`、`waterfall`、`bullet`、`checklist`、`diff`、`code`、`kv_grid`、`row`、`stack` 等
  - **S（`1U`，最多 4 个）**：`ticker_strip`、`badges`、`callout`、`section`、`divider`、`bar_stack`、`status_strip`、`steps`、`countdown`、`progress`、`link_card`、`otp_code`、`quote`、`banner`、`alert_banner` 等
- **头尾与徽章规范**：标题固定 `15.5pt` ≤ 2 行，副标题 `12pt` ≤ 1 行；状态徽章固定唯一 1 枚（`22pt` 高度，文案 ≤ 4 字：`实时`/`进度`/`已过期`/`已暂停`/`已完成`/`失败`）；页头频道胶囊 ≤ 1 枚（最大宽 `112pt`）；页脚单行仅保留相对时间与极简 `+N` 详情角标。
- **自动收纳规则**：`已完成（completed）`、`失败（failed）` 与 **`已过期/超时未更新（stale）`** 实时卡均默认立即自动收起至「已结束」折叠区（仅传 `hide_after: -1` 时常驻活跃列表）。
