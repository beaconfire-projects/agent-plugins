# training

通过 Beaconfireinc MCP 网关（`beaconfire`，`https://api-mcp-gateway.beaconfireinc.com/mcp`）使用 Drill System 的工具（查询和写入工具名都是 `drill_*`），用于 Trainer / One-on-One 的日常操作，可在聊天里直接用，也可作为 Artifacts 页面的工具层。

## 分工（重要）

- **查询一律走 drill 的只读工具**（`drill_list_batches`、`drill_list_trainees`、`drill_get_attendance_grid`、`drill_get_week_scores` 等）。数据来自数据仓库，约有 1 分钟延迟；返回内容按登录人的 Training 权限过滤。
- **写入走 drill 的写工具**。写工具**不会**自己去查数据仓库：需要的信息（Batch 的开始 / 结束日期、Zoom meeting id、`person_id`、自己的 `master.person.id`）由调用方先用查询工具查到，再作为参数传入。
- 写完后要核对结果，用查询工具读回（可能要等约 1 分钟），或直接以写工具返回的内容为准。

## 安装

```text
/plugin marketplace add https://github.com/beaconfire-projects/agent-plugins
/plugin install training@beaconfireinc
```

安装后在 MCP 面板中对 `beaconfire` 选择 **Authenticate** 完成 Authsome 登录。Token 由 Claude Code 管理，绝不能提交到仓库。查询和写入都按 Authsome `training` 权限空间里组织角色的授权判断，不再需要 `dw.*` 权限码。

## Skills

| Skill | 用途 |
| --- | --- |
| `batch-management` | 创建 / 修改 Batch 和 Batch 分类 |
| `trainee-summary` | 学员档案：标签、评论、所在地、头像、绑定教学账号、退出状态 |
| `attendance` | 签到（手动 / Zoom 自动）、Zoom 名字、签到备注 |
| `close-batch` | 关班(`drill_close_batch`):预览、二次确认后把 Batch 的 ACTIVE 学员交给 Marketing 转成 Candidate;只有 Trainer Manager / Admin,每个 Batch 只能关一次 |
| `one-on-one` | 每周 1-1：分配 Trainer 和 DM(DM 支持自动均分)、评分、Decision、排名 |

每个 Skill 的结构和 `marketing-system` 一致：`SKILL.md`（流程路由表 + 通用规则 + 查询规则），`references/` 下是写流程的详细步骤，`references/query/` 下是**只读查询**（`drill_list_*` / `drill_get_*`），`references/tool-boundary.md` 是核对过的工具清单（写工具 36 个（含 `drill_close_batch`）、读工具 17 个）。

## 用在 Artifacts 页面

页面和聊天共用同一套工具：页面先调查询工具渲染数据，用户操作后调对应的 `drill_*` 写工具，参数取自已渲染的查询结果行（`batch_id`、`person_id`、`start_date`、`zoom_meeting_id`……）。写工具返回错误码时（`NOT_FOUND`、`FORBIDDEN`、`INVALID_ARGUMENT`、`CONFLICT`）原样显示给用户，不要自行重试；超时的写入先用查询工具读回确认再决定是否重试。

## 版本

v0.8.1：重新改为只连接 MCP 网关 `beaconfire`；查询仍用 `drill_list_*` / `drill_get_*`，并恢复评论长度、头像大小、当前住址修改方式等说明。更新插件后需要对 `beaconfire` 重新 Authenticate。

v0.8.0：查询改用 drill 的 `drill_list_*` / `drill_get_*`，读写都按 Training 权限判断；不再连接 `data-warehouse` 服务。
v0.7.0：改为只连接一个 MCP 网关 `beaconfire`（原来的 `training` 和 `data-warehouse` 两个服务合并），工具名不变；文档去掉 `dw:` 写法，并按网关的工具参数修正评论长度、头像大小和当前所在地的修改方式。升级后需要对 `beaconfire` 重新 Authenticate。
v0.4.0：新增 `close-batch` Skill(`drill_close_batch`)。培训后进度的查询和写入在 `marketing-system` 插件的 `candidate-progress` Skill。
v0.2.1：trainee-summary 加入只读工具 `drill_list_trainee_tag_options`（打标签时的建议标签）。
v0.2.0：每个 Skill 增加 `references/query/`（DW 只读查询的参数、口径和注意事项）、查询规则和核对过的工具清单，读写边界和 `marketing-system` 保持一致。
v0.1.0：首个版本，四个 Skills（batch-management、trainee-summary、attendance、one-on-one）。
