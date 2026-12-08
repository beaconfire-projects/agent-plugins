# recruitorbit

连接 RecruitOrbit 客资系统的 MCP 服务（`https://api-recruitorbit.beaconfireinc.com/mcp`），并提供 `leads` Skill：

- **Recruiter**：查看分配给自己的客资，包括有联系方式的 Direct 客资（有邮箱）和没有联系方式的 LinkedIn 客资（在自己的 LinkedIn Project 里）；看概况、按类型 / 方向 / 等级列出、看单个客资详情和简历下载链接；在对话里确认后拒绝客资或设为稍后跟进。
- **Admin**：查看和调整每个方向（DE、AI、Backend）的分配比例（例如 AI 2:2:1:1），先展示调整前后，明确确认后才保存。

只有生产环境。

## 安装

```text
/plugin marketplace add https://github.com/beaconfire-projects/agent-plugins
/plugin install recruitorbit@beaconfireinc
```

安装后在 `/mcp` 里对 `recruitorbit` 选择 **Authenticate**，用公司账号在 Authsome 登录。不需要手动添加连接器，也不需要任何密钥。

## 权限

- 查客资：Authsome 账号要有 `recruiter` 角色，并且登录邮箱在 RecruitOrbit 里登记为 Recruiter（分配设置页）。只能看到自己的客资。
- 调比例：Authsome 账号要有 `admin` 角色。
- 角色变更后要重新登录（在 `/mcp` 里重新 Authenticate）才生效。

## 工具

| 工具 | 说明 |
| --- | --- |
| `get_my_profile` | 当前 Recruiter 和待处理客资概况（按类型、等级、方向，最近的截止时间） |
| `list_my_leads` | 我的客资列表，可按 `leadType`（`DIRECT` 有邮箱 / `LINKEDIN` 无邮箱）、`direction`、`grade` 筛选，`scope=all` 包含已关闭的 |
| `get_lead` | 单个客资详情：联系方式、教育、最近职位、技能、LinkedIn Project、简历文件名 |
| `get_lead_resume` | 简历的临时下载链接 |
| `list_reason_options` | 拒绝和稍后跟进的原因代码、允许的跟进月数 |
| `reject_lead` | 拒绝一个客资，此人不再分配给任何人 |
| `follow_up_lead` | 关闭客资并在 1 / 3 / 6 / 12 个月后重新可分配 |
| `get_distribution_policy` | （admin）各方向成员和权重 |
| `set_distribution_weights` | （admin）修改一个方向里成员的权重，修改后该方向的计数从当前重新开始 |

## 版本

v0.1.0：首个版本，接入 RecruitOrbit 客资 MCP（Recruiter 查自己的客资、拒绝和稍后跟进；Admin 查看和调整方向比例）。
