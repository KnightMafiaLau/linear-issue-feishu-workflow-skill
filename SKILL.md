---
name: create-issue-with-group
version: 1.0.0
description: "创建 Linear issue 并同步建飞书需求群。自动完成：建主issue+4子issue、打label、设assignee、估点，并在飞书拉需求群、发置顶消息。当用户说「帮我创建issue」「建个issue」时使用。"
metadata:
  requires:
    bins: ["lark-cli"]
---

# create-issue-with-group

需求 issue 创建全流程 skill：Linear 建 issue + 飞书建需求群，一气呵成。

---

## 前置信息收集

开始前，确认以下信息（可一次性问用户）：

| 信息 | 说明 |
|---|---|
| **Issue 名称** | 格式 `【分类】任务名`，如【商业化】后台管理系统 |
| **PRD 链接** | 飞书文档链接，无则填 `-` |
| **Linear Team** | 默认 `Product`，需要时询问 |
| **各角色负责人** | 前端开发、后端开发、UI设计、测试验收各自是谁 |

---

## 完整执行流程（6 步）

### 步骤 1 — 并行准备

同时执行：
- 用 `lark-cli contact +search-user --query <name>` 搜索**所有负责人**的飞书 open_id
- 用 Linear MCP `list_issue_labels` 检查【】内分类名的 label 是否存在
- 用 Linear MCP `list_users` 获取 Linear 用户列表（用于匹配 assignee）

### 步骤 2 — 处理 Linear Label

```
如果 label 不存在：
  → create_issue_label(name=分类名, teamId=..., color="#6366f1")
如果已存在：
  → 直接使用
```

### 步骤 3 — 创建主 issue

```
save_issue(
  title   = "【分类】任务名",
  team    = "Product",
  labels  = [分类名],
  description = "**PRD 文档**：{PRD链接}",
  assignee = "me",
  estimate = {按复杂度估点}
)
```

保存返回的 `url`（后续发飞书消息用）。

### 步骤 4 — 创建 4 个子 issue

并行创建（注意 rate limit，失败则顺序重试）：

| 子 issue 标题 | Assignee |
|---|---|
| 【前端开发】任务名 | 前端负责人 |
| 【后端开发】任务名 | 后端负责人 |
| 【UI设计】任务名 | UI负责人 |
| 【测试验收】任务名 | 测试负责人 |

每个子 issue 均需：
- `parentId` = 主 issue ID
- `labels` = [分类名]
- `estimate` = 按各角色工作量估点

**Estimate 参考：**
- UI设计：1-3pt
- 前端开发：2-5pt
- 后端开发：2-5pt
- 测试验收：1-3pt

### 步骤 5 — 飞书建需求群

```bash
lark-cli im +chat-create \
  --name "【需求群】任务名" \
  --users "{PM open_id},{前端open_id},{后端open_id},{UI open_id},{测试open_id}" \
  --owner "{PM open_id}" \
  --as bot
```

- 成员去重（同一人承担多角色时只加一次）
- 保存返回的 `chat_id`

### 步骤 6 — 发消息并置顶

**发消息：**
```bash
lark-cli im +messages-send \
  --chat-id "{chat_id}" \
  --text "本群用于{任务名}需求沟通，linear链接为：「{主issue URL}」" \
  --as bot
```

**置顶：**
```bash
lark-cli im pins create \
  --data '{"message_id":"{message_id}"}' \
  --as bot
```

---

## 错误处理

| 错误 | 解决方案 |
|---|---|
| Linear rate limit | 等待后顺序重试，不要并行 |
| 飞书 bot 找不到用户（232043） | 去开发者后台扩大 bot 可见范围为全员 |
| 飞书缺少权限 | 按报错提示执行 `lark-cli auth login --scope <scope>` |
| Linear label 创建失败 | 单独重试，label 创建成功再建 issue |

---

## 完成后输出汇总

```
✅ Issue 创建完成

Linear Issues：
- 【分类】任务名（主）PRD-xxx  5pt  → PM
- 【前端开发】任务名  PRD-xxx  3pt  → 前端负责人
- 【后端开发】任务名  PRD-xxx  3pt  → 后端负责人
- 【UI设计】任务名   PRD-xxx  2pt  → UI负责人
- 【测试验收】任务名  PRD-xxx  2pt  → 测试负责人

飞书需求群：【需求群】任务名
- 成员：PM、前端、后端、UI、测试
- 置顶消息：已设置 ✅
```
