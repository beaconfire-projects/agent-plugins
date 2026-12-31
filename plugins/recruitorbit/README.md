# recruitorbit

通过 Beaconfireinc MCP 网关（`beaconfire`，`https://api-mcp-gateway.beaconfireinc.com/mcp`）使用 RecruitOrbit 客资系统，并提供 `recruiting` Skill：

- **Recruiter**：查看分配给自己的客资，包括有联系方式的 Direct 客资（有邮箱）和没有联系方式的 LinkedIn 客资（在自己的 LinkedIn Project 里）；看概况、按类型 / 方向 / 等级列出、看单个客资详情和简历下载链接；在对话里确认后拒绝客资或设为稍后跟进。
- **报表（两种角色都能用）**：已上 ATS 的客资名单（教育、工作经历、手机号是否为造的号、ATS ID、上传时间），LinkedIn 客资报表（所在 Project、联系状态、是否回复、最后一条消息、收到的 LinkedIn 简历），单个客资的 LinkedIn 聊天记录。recruiter 只看到自己的，管理员看到全部。
- **页面**：让 Claude 做一个可以分享的名单页面（claude.ai Artifact）。页面不保存任何客资数据，谁打开就用谁自己的 RecruitOrbit 登录实时查询，支持筛选、搜索、分页、查看简历和聊天记录、导出 CSV。
- **Admin**：只读查看任意 recruiter 的客资（按 recruiter、类型、方向、等级、分配时间列出，看单个客资详情，含联系方式），看每个 recruiter 手上的客资数量；查看和调整每个方向（DE、AI、Backend）的分配比例（例如 AI 2:2:1:1），先展示调整前后，明确确认后才保存。

- **开学员账号**：对话里确认后，给学生开 drill 账号（Pre-course org 的 trainee 账号，等同教师端 Trainee Management 页的 **Add Student** 弹窗：姓名、邮箱、密码，默认邮件发送登录信息）。这一步调用的是 Drill System 的 `drill_add_student` 工具，同一个网关提供，不需要另装插件。

所有时间都是美东时间（America/New_York）：返回的时间带纽约时区偏移，日期筛选按美东自然日算，起止两天都包含在内。所有列表都支持分页（每页最多 100 条）和搜索（姓名、邮箱、手机、学校、专业、公司等）。

只有生产环境。

## 安装

```text
/plugin marketplace add https://github.com/beaconfire-projects/agent-plugins
/plugin install recruitorbit@beaconfireinc
```

安装后在 `/mcp` 里对 `beaconfire` 选择 **Authenticate**，用公司账号在 Authsome 登录。不需要手动添加连接器，也不需要任何密钥。

## 权限

- 查客资：Authsome 账号要有 `recruiter` 角色，并且登录邮箱在 RecruitOrbit 里登记为 Recruiter（分配设置页）。只能看到自己的客资。
- 管理员查客资、调比例：Authsome 账号要有 `admin` 角色。管理员通常不是 recruiter，用「我的客资」类工具查不到，要用下面的管理员查询工具。
- 角色变更后要重新登录（在 `/mcp` 里重新 Authenticate）才生效。

## 工具

| 工具 | 说明 |
| --- | --- |
| `get_my_profile` | 当前 Recruiter 和待处理客资概况（按类型、等级、方向，最近的截止时间） |
| `list_my_leads` | 我的客资列表，可按 `leadType`（`DIRECT` 有邮箱 / `LINKEDIN` 无邮箱）、`direction`、`grade`、`graduation`（毕业时间窗口）、分配日期筛选，`q` 搜索，`scope=all` 包含已关闭的 |
| `get_lead` | 单个客资详情：联系方式、教育、最近职位、技能、LinkedIn Project、简历文件名 |
| `get_lead_resume` | 简历的临时下载链接（管理员可取任意客资的） |
| `list_reason_options` | 拒绝和稍后跟进的原因代码、允许的跟进月数 |
| `list_lead_feedback` | （两种角色，只读）已经 Reject 或后续联系的人，包括直接在 ATS 创建的人：可按动作、原因、来源（浏览器插件 / Claude）、人员类型、方向、等级、反馈日期筛选，`q` 搜索，并返回每个原因的人数（`byReason`）。recruiter 只看到自己的，管理员看到全部或某个 recruiter 的 |
| `reject_lead` | 拒绝一个客资，此人不再分配给任何人 |
| `follow_up_lead` | 关闭客资并在 1 / 3 / 6 / 12 个月后重新可分配 |
| `list_leads` | （admin，只读）所有或某个 recruiter（ID、邮箱或名字）的客资，可按类型、方向、等级、毕业时间窗口、分配时间筛选，每行带 recruiter 和联系方式，并返回当前筛选条件下每个 recruiter 的数量（`byRecruiter`） |
| `get_any_lead` | （admin，只读）任意一个客资的详情和所属 recruiter |
| `lead_summary` | （admin，只读）每个 recruiter 手上的客资数量（按类型、方向），可加时间范围看期间分配了多少 |
| `ats_leads_report` | （两种角色，只读）已上 ATS 的客资名单，含完整背景、造的号标记、ATS ID 和上传时间 |
| `linkedin_leads_report` | （两种角色，只读）LinkedIn 客资报表：Project、联系状态、聊天条数、是否回复、最后一条消息、LinkedIn 简历 |
| `get_lead_conversation` | （两种角色，只读）一个客资的 LinkedIn 聊天记录，分页 |
| `get_distribution_policy` | （admin）各方向成员的权重（简历渠道 `directWeight`、LinkedIn 渠道 `linkedinWeight`）、两个渠道各自的计数起点、每人两个每日上限和今天已分配数 |
| `set_distribution_weights` | （admin）按渠道修改一个方向里成员的权重（`directWeight` / `linkedinWeight`，只传 `weight` 则两个渠道都改）；只有改动的渠道从当前重新计数，另一个渠道不受影响 |
| `set_distribution_caps` | （admin）修改一个 recruiter 的每日上限：简历渠道 `directDailyCap`、LinkedIn 渠道 `linkedinDailyCap`（`null` 表示不限） |
| `list_lead_pool` | （admin，只读）客资列表（不管有没有分配），可按国籍、最高学历、目标学校、技术栈命中词个数、是否可圈选 / 已圈定，以及方向、等级、状态、入池日期等筛选；每行带国籍、学历、命中的目标学校和技术词、谁在什么时候圈定的 |
| `get_lead_selection` / `preview_lead_selection` | （admin，只读）人工圈选的开关、人数和预计分配时间；圈定前预览会圈多少人、大概什么时候分配 |
| `set_lead_manual_selection` | （admin）打开或关闭人工圈选 |
| `select_leads` / `unselect_leads` | （admin）圈定 / 取消圈定，可传 `candidateIds`，或筛选条件加人数 |
| `list_target_schools` / `save_target_school` / `delete_target_school` | （admin）查看、添加、修改、删除目标学校（含别名和排除词） |
| `list_stack_words` | （admin，只读）每个方向统计哪些技术词 |
| `list_offer_pipeline` | （admin，只读）ATS Offer Pipeline 页面的记录（每条记录一行，含姓名、邮箱），每条带三个状态：是否入职（`onboarded`，ONBOARDED 或 PENDING_ONBOARDING）、是否加入 drill（`inDrill`，另有 `drillStatus`、`drillAccountBound`）、是否加入 Slack（`slackActivated`，`null` 表示未知，目前还没有数据）。另返回 ATS 的 Orientation 状态（`orientationStatus`：`NONE` / `SHOW` / `NO_SHOW`）。可按 `status`、`orientationStatus`、`atsRecruiterId`、`batch`（Batch id，或 Batch 名字的一部分，不分大小写）、`onboarded`、`inDrill` 筛选，分页。数据来自数据仓库，只有生产环境 |

## 版本

v0.12.0：新增客资列表查询（国籍、最高学历、目标学校、技术栈命中词）、人工圈选（开关、预览、圈定、取消）和目标学校设置，仅 admin 和 recruiter manager 可用。需要先部署 RecruitOrbit 后端。

v0.11.0：MCP 连接改为网关 `beaconfire`，取代原来的 `recruitorbit` 服务，工具名不变；开学员账号不再需要 training 插件。更新插件后需要重新登录。

v0.10.0：新增 `list_lead_feedback`：按原因、来源、日期等查询已经 Reject 或后续联系的人，并返回每个原因的人数。需要先部署 RecruitOrbit 后端。

v0.7.1：开学员账号不再按角色限制（drill 的角色代码还没确认），登录后即可使用。

v0.9.0：有简历的人可以在 Claude 里反馈（Reject / Follow up）：`list_pending_feedback` 列出还没反馈的人（包括直接在 ATS 创建的人），`submit_lead_feedback` 一次提交最多 50 人。不写回 ATS。需要先部署 RecruitOrbit 后端。

v0.8.1：`list_offer_pipeline` 新增返回和筛选 Orientation 状态（`orientationStatus`：`NONE` / `SHOW` / `NO_SHOW`，没有值的记录算 `NONE`）。需要先部署数据仓库，再部署 RecruitOrbit 后端。

v0.7.0：Skill 新增「开学员账号」：在对话里确认后，通过已安装的 training 插件调用 `drill_add_student`，在 Pre-course org 创建学员（trainee）账号，等同教师端 Add Student 弹窗。本插件不声明 training 的 MCP 服务，没装时提示安装。需要 training-module（trainer）和 drill-system 先部署对应版本。


v0.6.0：新增 `list_offer_pipeline`（admin，只读）：查询 ATS Offer Pipeline 的人，并补充是否入职、是否加入 drill、是否加入 Slack 三个状态（Slack 暂无数据，返回 `null` 表示未知）。需要后端先部署对应版本，并在 RecruitOrbit 与数据仓库两边配好共享密钥，否则工具会返回数据仓库未配置。

v0.6.1：`list_offer_pipeline` 新增 `batch` 筛选（Batch id 精确匹配，或 Batch 名字包含，不分大小写），可以直接问某个 Batch 的人。需要数据仓库和 RecruitOrbit 后端先部署对应版本。

v0.5.0：所有客资列表和报表统一支持毕业时间窗口筛选（`within3` 距离毕业3个月内、`from4to6` 距离毕业3-6个月、`graduatedWithin12` 已经毕业1年内、`graduated13to18` 已经毕业1年-1年半等）；管理员调用 `list_leads`、`ats_leads_report`、`linkedin_leads_report` 时返回当前筛选条件下每个 recruiter 的客资数量（`byRecruiter`）。需要后端先部署对应版本。

v0.4.0：Skill 名称从 `leads` 改为 `recruiting`（`/recruiting`）。

v0.3.0：新增 `ats_leads_report`、`linkedin_leads_report`、`get_lead_conversation` 和可分享的实时名单页面；所有列表支持搜索（`q`）和分页（`hasMore`）；时间统一为美东时间，日期筛选按美东自然日。需要后端先部署对应版本。

v0.2.0：新增管理员只读查询客资（`list_leads`、`get_any_lead`、`lead_summary`）。需要后端先部署对应版本。

v0.1.0：首个版本，接入 RecruitOrbit 客资 MCP（Recruiter 查自己的客资、拒绝和稍后跟进；Admin 查看和调整方向比例）。
