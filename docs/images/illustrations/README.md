# 海洋插画集

35 个可复用 SVG，用于 DBHub 文档与市场宣传。`catalog.json` 是映射与预览的唯一真源。

## 选择插画

- 文档插画应在其指定任务中跨页面一致使用。
- 当相邻文案能清楚表达含义时，使用编辑类隐喻。
- 品牌插画可在装饰性构图中自由使用；它们不需要技术含义。
- 保持标题和链接文字的直白。插画用于支撑文字，而不是替代文字。
- 隐喻描述的是主题，而不是产品能力。避免用插图暗示自动调优、告警或安全保证。
- 现有首页构图可以装饰性地使用插画；这些映射不要求改动它们。

## 风格

- 画布：`264 × 176`，透明背景。
- 描边：`2.2px`、`#323236`，圆头端点与连接。原始海星使用其 logo 路径，等效描边为 2.1px。
- 平滑曲线、最少的内部细节、一致的光学比例。不使用排线或灰色强调描边。
- 使用时宽度约 176–264px，保持画布比例。它们是插画，不是小型导航图标。
- 深色模式：`filter: invert(1)`。
- 装饰性图片使用 `alt=""`；独立且承载信息的图片需要无障碍描述。

## 文档插画

具体任务的首选搭配。只要该主题出现，就保持相同的搭配。

| 插画 | 用途 | 含义 |
| --- | --- | --- |
| [帆船（Sailboat）](sailboat.svg) | [快速开始](https://dbhub.ai/quickstart) | 用第一个连接开启旅程。 |
| [锚（Anchor）](anchor.svg) | [安装](https://dbhub.ai/installation) | 建立一个起点。 |
| [舵轮（Ship's wheel）](wheel.svg) | [配置](https://dbhub.ai/config/toml) | 控制 DBHub 如何运行。 |
| [章鱼（Octopus）](octopus.svg) | [MCP 工具](https://dbhub.ai/tools/overview) | 一个服务器提供多种能力。 |
| [潜水镜（Diving goggles）](diving-mask.svg) | [Schema 探索](https://dbhub.ai/tools/search-objects) | 仔细观察表、列和索引。 |
| [洋流（Current）](current.svg) | [SQL 执行](https://dbhub.ai/tools/execute-sql) | 请求流向其结果。 |
| [漂流瓶（Message in a bottle）](bottle.svg) | [自定义工具](https://dbhub.ai/tools/custom-tools) | 封装可复用的 SQL 操作。 |
| [珊瑚（Coral）](coral.svg) | [多个 source](https://dbhub.ai/config/toml#configuration-structure) | 一个进程分出多个数据库连接。 |
| [港口（Harbor）](harbor.svg) | [Workbench](https://dbhub.ai/workbench/overview) | 运行和检查数据库工具的地方。 |
| [舷窗（Porthole）](porthole.svg) | [结果检查](https://dbhub.ai/workbench/tool-execution) | 观察工具输出的窗口。 |
| [海图（Sea chart）](chart.svg) | [请求追踪](https://dbhub.ai/workbench/request-trace) | 跟踪请求的路径。 |
| [压力表（Pressure gauge）](pressure-gauge.svg) | [健康检查](https://dbhub.ai/tools/health-check) | 读取连接的当前状态。 |
| [救生圈（Lifebuoy）](lifebuoy.svg) | [只读护栏](https://dbhub.ai/config/read-only-mode) | 数据库访问周围的保护。 |
| [浮标（Buoy）](buoy.svg) | [查询限制](https://dbhub.ai/config/toml#tool-options) | 标记行数限制和超时等边界。 |
| [宝箱（Treasure chest）](chest.svg) | [凭据](https://dbhub.ai/config/toml#environment-variable-interpolation) | 连接数据库所用的敏感信息。 |
| [潜艇（Submarine）](submarine.svg) | [SSH 隧道](https://dbhub.ai/config/toml#ssh-tunnel-options) | 通过间接路线访问数据库。 |
| [珍珠贝（Pearl shell）](pearl.svg) | [精选数据访问](https://dbhub.ai/mcpb) | 把选定的数据提供给团队。 |

## 编辑类隐喻

当周围文案能建立联系时使用。这些不是固定的功能符号。

| 插画 | 用途 | 含义 |
| --- | --- | --- |
| [冰山（Iceberg）](iceberg.svg) | [隐藏开销](https://dbhub.ai/blog/database-mcp-server-token-benchmark-2026) | 可见的一角与下方更大的上下文成本形成对比。 |
| [鹦鹉螺（Nautilus）](nautilus.svg) | 观察表层之下 | 查询计划或调查数据问题的辅助图。 |
| [声呐（Sonar）](sonar.svg) | 发现 | 找到并不立即可见的东西。 |
| [鱼群（Shoal）](shoal.svg) | 协作 | 适用于连接池或 source 分组，且文案明确提到时。 |
| [船钟（Ship's bell）](ships-bell.svg) | 公告 | 吸引对发布说明或重要通知的注意。 |
| [系缆桩（Dock cleat）](dock-cleat.svg) | 保持连接 | 让连接保持在原位。 |
| [灯塔（Lighthouse）](lighthouse.svg) | 指引 | 帮助读者在指南或排障文章中辨明方向。 |
| [小丑鱼（Clownfish）](clownfish.svg) | [演示体验](https://dbhub.ai/quickstart) | 用于示例数据和首次运行示例的友好常驻角色。 |

## 品牌插画

用于增加温度、变化和海洋主题构图。没有固定的技术含义。

| 插画 | 用途 | 含义 |
| --- | --- | --- |
| [海星（Seastar）](seastar.svg) | 主要品牌母题 | 最初的 DBHub 剪影；品牌主导构图的默认选择。 |
| [海马（Seahorse）](seahorse.svg) | 辅助海洋生物 | 带卷曲尾巴的高挑剪影。 |
| [螃蟹（Crab）](crab.svg) | 辅助海洋生物 | 带表现力蟹钳的宽大剪影。 |
| [水母（Jellyfish）](jellyfish.svg) | 辅助海洋生物 | 柔和曲线与拖曳触手。 |
| [海龟（Sea turtle）](sea-turtle.svg) | 辅助海洋生物 | 平静圆润的形态与独特的龟壳。 |
| [鱼（Fish）](fish.svg) | 辅助海洋生物 | 海星的简单水平伙伴。 |
| [蝠鲼（Manta ray）](manta-ray.svg) | 辅助海洋生物 | 流动的宽大剪影。 |
| [鲸鱼（Whale）](whale.svg) | 辅助海洋生物 | 巨大的圆润剪影。 |
| [脚蹼（Diving fins）](diving-fins.svg) | 辅助潜水装备 | 水下探索场景的装备。 |
| [海草（Seaweed）](seaweed.svg) | 辅助场景 | 有机的边框与背景细节。 |

## 预览

在仓库根目录运行 `python3 scripts/preview-illustrations.py`，可重新生成本指南和 `/tmp/dbhub-sea-preview/index.html`。
