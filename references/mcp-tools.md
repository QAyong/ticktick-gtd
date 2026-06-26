# 滴答清单 MCP 工具参考

> 本文件内置 MCP 工具完整定义。Agent 加载 skill 时同步读取，无需再查询 MCP 服务端工具列表。

## 连接

- MCP 服务名：`dida365`
- 协议：Streamable HTTP
- URL：`https://mcp.dida365.com`
- 认证：Bearer Token（已配置环境变量 `DIDA365_API_TOKEN`）

---

## 工具列表

### 1. 查询类

#### `get_all_projects`
获取所有清单列表（含 ID、名称、颜色、类型等）。

**无需参数。**

**GTD 映射**：获取六大分区对应的清单 ID，用于后续任务分派。

---

#### `get_project_info`
查看特定清单及其中的所有任务。

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `project_id` | string | ✅ | 清单 ID |

**GTD 映射**：查看任一清单的内容，主要用于回顾（第四步）。

---

#### `query_tasks`
高级任务查询，支持多维度筛选。

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `start_date` | string | ❌ | 开始日期，格式 YYYY-MM-DD |
| `end_date` | string | ❌ | 结束日期 |
| `project_id` | string | ❌ | 指定清单 ID |
| `priority` | integer | ❌ | 优先级过滤（0=无, 1=低, 3=中, 5=高） |
| `keyword` | string | ❌ | 搜索关键词 |
| `status` | integer | ❌ | 状态（0=未完成, 2=已完成） |

**GTD 映射**：回顾时按日期/优先级/清单查询，找出需要处理的任务。

---

### 2. 任务操作

#### `create_tasks`
创建新任务（支持智能时间识别）。

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `title` | string | ✅ | 任务标题 |
| `content` | string | ❌ | 任务备注/描述 |
| `project_id` | string | ❌ | 目标清单 ID（默认收集箱） |
| `due_date` | string | ❌ | 截止日期 |
| `start_date` | string | ❌ | 开始日期 |
| `priority` | integer | ❌ | 优先级（0/1/3/5） |
| `tags` | array | ❌ | 标签列表 |

**GTD 映射**：
- 捕获阶段：`project_id` 不填，默认进收集箱
- 组织阶段：明确指定 `project_id`
- 执行清单任务：`priority` 按重要性设定

---

#### `update_tasks`
修改任务属性。

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `task_id` | string | ✅ | 任务 ID |
| `title` | string | ❌ | 新标题 |
| `content` | string | ❌ | 新备注 |
| `priority` | integer | ❌ | 优先级 |
| `due_date` | string | ❌ | 截止日期 |
| `start_date` | string | ❌ | 开始日期 |
| `project_id` | string | ❌ | 移动到其他清单 |

**GTD 映射**：
- 明晰阶段：补充任务背景（更新 content）
- 组织阶段：移动到对应清单（更新 project_id）
- 拆解结果写入备注

---

#### `complete_tasks`
将任务标记为完成。

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `task_id` | string | ✅ | 任务 ID |

---

#### `delete_tasks`
删除任务。

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `task_ids` | array | ✅ | 任务 ID 列表，支持批量 |

**GTD 映射**：明晰五问题中"不可行动且不再需要"时使用，对应回收箱功能。

---

#### `create_subtasks`
为任务添加子任务。

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `parent_task_id` | string | ✅ | 父任务 ID |
| `subtasks` | array | ✅ | 子任务列表，每项含 `title`、`content`、`priority` 等 |

**GTD 映射**：项目清单拆解（SMART 原则）的核心工具。

---

### 3. 清单管理

#### `create_project`
创建新清单。

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `name` | string | ✅ | 清单名称 |
| `color` | string | ❌ | 颜色标识 |

---

### 4. 认证

#### `ticktick_status`
检查当前连接和授权状态。

**无需参数。** 返回：连接状态、Token 有效性、用户信息。

---

## GTD 工作流 → MCP 工具映射

| GTD 步骤 | 操作 | MCP 工具 |
|----------|------|----------|
| 捕获 | 新想法进收集箱 | `create_tasks`（不填 project_id） |
| 明晰 | 查询收集箱任务 | `get_project_info`（收集箱 ID） |
| 明晰 | 补全任务背景 | `update_tasks`（更新 content） |
| 组织 | 移动到对应清单 | `update_tasks`（更新 project_id） |
| 组织 | 项目拆解 | `create_subtasks` + `update_tasks` |
| 组织 | 不可行动需删除 | `delete_tasks` |
| 回顾 | 按条件查任务 | `query_tasks` |
| 回顾 | 查特定清单 | `get_project_info` |
| 执行 | 完成任务 | `complete_tasks` |
| 全局 | 列出所有清单 | `get_all_projects` |

---

## GTD 清单 → project_id 映射

通过 `get_all_projects` 获取最新映射。典型项目名称包含 emoji 标识：

| GTD 分区 | 清单名称关键词 | 典型 project_id 前缀 |
|----------|--------------|---------------------|
| 收集箱 | `收集箱` (Isinbox=1) | `inbox` |
| 执行清单 | `✍🏻执行清单` | `4c9b42e6` |
| 项目清单 | `🧰项目清单` | `bd5f4891` |
| 等待清单 | `⌚等待清单` | `c689425a` |
| 可能清单 | `🤷🏻可能清单` | `82df4dce` |
| 参考资料 | `📚参考资料` | `a0734d44` |
