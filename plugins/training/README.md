# training

连接 Beaconfireinc Drill System 的**写入** MCP 服务（`https://training-system.beaconfireinc.com/mcp`，工具名 `drill_*`）和只读的 Data Warehouse MCP 服务（`https://api-data-warehouse-system.beaconfireinc.com/mcp`），用于 Trainer / One-on-One 的日常操作，可在聊天里直接用，也可作为 Artifacts 页面的工具层。

## 分工（重要）

- **查询一律走 Data Warehouse（DW）的只读工具**（`list_batches`、`list_trainees`、`get_attendance_grid`、`get_week_scores` 等）。DW 的数据约有 1 分钟延迟。
- **写入一律走 `drill_*` 工具**。drill 的写工具**不会**自己去查 DW：需要的信息（Batch 的开始 / 结束日期、Zoom meeting id、`person_id`、自己的 `master.person.id`）由调用方先用 DW 查到，再作为参数传给写工具。
- 写完后要核对结果，用 DW 读回（可能要等约 1 分钟），或直接以写工具返回的内容为准。

## 安装

```text
/plugin marketplace add https://github.com/beaconfire-projects/agent-plugins
/plugin install training@beaconfireinc
```

安装后在 MCP 面板中分别对 `training` 和 `data-warehouse` 选择 **Authenticate** 完成 Authsome 登录。Token 由 Claude Code 管理，绝不能提交到仓库。DW 的 `dw.*::read` 权限码需要在 Authsome 里授予。

## Skills

| Skill | 用途 |
| --- | --- |
| `batch-management` | 创建 / 修改 Batch 和 Batch 分类 |
| `trainee-summary` | 学员档案：标签、评论、所在地、头像、绑定教学账号、退出状态 |
| `attendance` | 签到（手动 / Zoom 自动）、Zoom 名字、签到备注 |
| `close-batch` | 关班(`drill_close_batch`):预览、二次确认后把 Batch 的 ACTIVE 学员交给 Marketing 转成 Candidate;只有 Trainer Manager / Admin,每个 Batch 只能关一次 |
| `one-on-one` | 每周 1-1：分配 Trainer 和 DM(DM 支持自动均分)、评分、Decision、排名 |

每个 Skill 的结构和 `marketing-system` 一致：`SKILL.md`（流程路由表 + 通用规则 + DW 查询规则），`references/` 下是写流程的详细步骤，`references/query/` 下是**只读查询**（DW 工具，文档里写作 `dw:<名称>`），`references/tool-boundary.md` 是核对过的工具清单（写工具 31 个、读工具 17 个）。

## 用在 Artifacts 页面

页面和聊天共用同一套工具：页面先调 DW 查询工具渲染数据，用户操作后调对应的 `drill_*` 写工具，参数取自已渲染的 DW 行（`batch_id`、`person_id`、`start_date`、`zoom_meeting_id`……）。写工具返回错误码时（`NOT_FOUND`、`FORBIDDEN`、`INVALID_ARGUMENT`、`CONFLICT`）原样显示给用户，不要自行重试；超时的写入先用 DW 读回确认再决定是否重试。

## 版本

v0.4.0：新增 `close-batch` Skill(`drill_close_batch`)。培训后进度的查询和写入在 `marketing-system` 插件的 `candidate-progress` Skill。
v0.2.1：trainee-summary 加入只读工具 `drill_list_trainee_tag_options`（打标签时的建议标签）。
v0.2.0：每个 Skill 增加 `references/query/`（DW 只读查询的参数、口径和注意事项）、查询规则和核对过的工具清单，读写边界和 `marketing-system` 保持一致。
v0.1.0：首个版本，四个 Skills（batch-management、trainee-summary、attendance、one-on-one）。
