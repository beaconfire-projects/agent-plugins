# Beaconfireinc Agent Plugins

Beaconfireinc 内部 Claude Code 插件市场，当前提供三个插件：

- `marketing-system`：经 Beaconfireinc MCP 网关使用 Marketing System 和 Data Warehouse 工具，包含 `marketing`、`staffing`、`customer`、`interview-question-search`、`candidate-matching` 等 Skills。详见 [`plugins/marketing-system/README.md`](plugins/marketing-system/README.md)。
- `training`：经 Beaconfireinc MCP 网关使用 Drill System 写入工具和只读 Data Warehouse 工具，包含 `batch-management`、`trainee-summary`、`attendance`、`one-on-one` 等 Skills，查询走只读工具、写入走 `drill_*`。详见 [`plugins/training/README.md`](plugins/training/README.md)。
- `recruitorbit`：通过 Beaconfire MCP 网关连接 RecruitOrbit 客资系统，包含 `recruiting` Skill（Recruiter 查和搜索自己的客资、拒绝和稍后跟进；已上 ATS 名单和 LinkedIn 客资报表，可生成实时查询的分享页面；Admin 查看任意客资、调整方向比例）。详见 [`plugins/recruitorbit/README.md`](plugins/recruitorbit/README.md)。

`mgt`、`crm-copilot`、`crm-copilot-dev`、`crm-reminder-dev`、`marketing-data-warehouse`、`marketing-data-warehouse-dev` 已下线并从仓库删除（Data Warehouse 的能力已并入 `marketing-system`，客户管理由 `marketing-system` 的 `customer` Skill 接管）。

- GitHub：<https://github.com/beaconfire-projects/agent-plugins>
- Marketplace：`beaconfireinc`

> 本仓库及插件面向内部使用，请勿提交到公开插件市场，也不要在仓库中保存密钥、Token 或员工凭据。

## 前置条件

- 已安装并登录 [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- 能够访问公司的 OAuth / IdP 服务，账号已被分配系统登记的角色

## 使用方式

### 方式一：从 GitHub 添加 Marketplace

```text
/plugin marketplace add https://github.com/beaconfire-projects/agent-plugins
/plugin install marketing-system@beaconfireinc
```

安装后重启 Claude Code，或按提示重新加载插件。

### 方式二：从本地仓库加载

```bash
git clone https://github.com/beaconfire-projects/agent-plugins.git
cd agent-plugins
claude --plugin-dir ./plugins/marketing-system
```

### 完成 OAuth 认证

`marketing-system` 和 `training` 连接同一个网关服务 `beaconfire`（`https://api-mcp-gateway.beaconfireinc.com/mcp`）。安装后在 Claude Code 的 MCP 面板中对它选择 **Authenticate**，并在浏览器中完成公司 OAuth 授权。OAuth Token 由 Claude Code 管理，绝不能提交到仓库。

MCP 配置位于 `plugins/marketing-system/.mcp.json`。如需切换环境，先确认目标环境和 OAuth 配置再修改，不要提交任何敏感信息。

## 故障排查

- **找不到 Marketplace**：确认仓库地址或本地路径可访问，并检查是否拥有私有仓库权限。
- **找不到插件**：确认已执行 `/plugin install marketing-system@beaconfireinc`，并重新加载 Claude Code。
- **认证失败**：确认账号已获授权，并在 `/mcp` 里对 `beaconfire` 完成认证。
