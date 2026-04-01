# Linear Issue + 飞书需求群创建工作流 Skill

一个 Claude Code Skill，用于在 **Linear** 创建结构化需求 issue，并自动在**飞书**拉起需求沟通群、发送置顶消息。

## 功能

- **Linear 主 issue**：自动创建，写入 PRD 链接，assignee 指定给 PM
- **Label 管理**：自动检测，不存在则新建
- **4 个子 issue**：前端/后端/UI/测试，各自分配 assignee
- **Estimate 估点**：根据 PRD 复杂度自动估点
- **飞书建群**：拉 PM + 所有负责人，群名【需求群】任务名
- **置顶消息**：发送需求沟通消息并置顶

## 前置要求

### Linear
- 接入 Linear MCP：`claude mcp add --transport sse linear-server https://mcp.linear.app/sse`
- 完成 Linear OAuth 授权

### 飞书
- 安装 `lark-cli` 并完成应用配置
- bot 开通权限：`im:chat:create`、`im:message:send_as_bot`、`im:message.pins:write_only`
- bot 可见范围设置为全员
- `lark-cli auth login --scope "contact:user:search"`

## 安装

```bash
git clone https://github.com/KnightMafiaLau/linear-issue-feishu-workflow-skill.git
cp -r linear-issue-feishu-workflow-skill ~/.claude/skills/create-issue-with-group
```

重启 Claude Code 后生效。

## 使用方法

直接对 Claude 说：

> 帮我建一个 issue，名字【商业化】后台管理系统，PRD 链接是 xxx，前端哲玮，后端啸林，UI 书溢，测试博修

## 工作流

```
用户输入 → [并行] 搜飞书联系人 + 查 Linear label + 查用户列表
         → 处理 Label（无则新建）
         → 创建主 issue（PRD + assignee + estimate）
         → [并行] 创建 4 个子 issue
         → 飞书建需求群 → 发置顶消息
```

## 错误处理

| 错误 | 解决方案 |
|---|---|
| Linear rate limit | 顺序重试 |
| 飞书 bot 找不到用户 (232043) | bot 可见范围改为全员 |
| 飞书权限不足 | `lark-cli auth login --scope <scope>` |

## License

MIT
