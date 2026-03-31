# 变更日志：Subagent 调度系统 & 文件创建工具

## 概述

本次改动解决了两个核心问题：
1. **主 Agent 无法调用预定义的 Subagents** — 现在主 Agent 可以根据任务类型将工作分配给专门的子代理
2. **缺少文件创建能力** — 新增 `create_file` 工具，支持在工作区中创建新文件

---

## 一、Subagent 调度系统改造

### 问题描述
- `nanobot/subagents/` 目录下定义了 4 个子代理角色（coder、researcher、reviewer、writer），但运行时从未被加载
- `spawn` 工具只能创建通用子代理，无法指定角色类型
- 主 Agent 的系统提示中没有子代理信息，不知道可以委派任务

### 改动文件及内容

#### 1. `nanobot/agent/tools/spawn.py` — Spawn 工具增加 `role` 参数

**改动内容：**
- `SpawnTool.description` 动态生成，包含可用角色列表
- `SpawnTool.parameters` 新增 `role` 参数（带 `enum` 约束），LLM 可以选择 `coder`、`researcher`、`reviewer`、`writer`
- `SpawnTool.execute()` 接受 `role` 参数并传递给 `SubagentManager.spawn()`

**效果：** LLM 调用 `spawn(task="...", role="coder")` 即可启动代码专家子代理。

#### 2. `nanobot/agent/subagent.py` — 子代理管理器支持角色加载和分发

**新增常量：**
- `SUBAGENTS_DIR`：指向 `nanobot/subagents/` 目录
- `_TOOL_NAME_MAP`：将 `.md` 中的工具名映射到实际工具名（如 `file_read` → `read_file`）

**新增方法：**
- `_load_role_definitions()`：启动时自动扫描 `nanobot/subagents/*.md`，解析 YAML frontmatter（名称、描述、emoji）和正文中的工具列表、角色指令
- `_parse_frontmatter()`：简易 YAML frontmatter 解析器
- `get_available_roles()`：返回可用角色名列表 `["coder", "researcher", "reviewer", "writer"]`
- `get_roles_summary()`：生成主 Agent 系统提示中的角色描述文本

**修改方法：**
- `spawn()`：新增 `role` 参数；验证角色有效性；在标签中显示角色名
- `_run_subagent()`：新增 `role` 参数；根据角色配置注册对应工具集（如 coder 只注册 `exec`、`read_file`、`write_file` 等）
- `_build_subagent_prompt()`：新增 `role` 参数；有角色时使用角色定义的完整指令作为系统提示，无角色时使用通用提示

**工具注册逻辑：**
- 角色子代理：仅注册角色 `.md` 中指定的工具 + 基础工具（`read_file`、`list_dir`）
- 通用子代理：注册全部工具（与之前行为一致）

#### 3. `nanobot/agent/context.py` — 主 Agent 系统提示包含子代理信息

**改动内容：**
- `ContextBuilder` 新增 `_subagent_roles_summary` 属性和 `set_subagent_roles_summary()` 方法
- `build_system_prompt()` 在末尾追加 `# Subagents` 章节，包含所有角色的描述
- `_get_identity()` 中的 Guidelines 新增任务委派指引，告知主 Agent 应分析任务并分配给合适的子代理

#### 4. `nanobot/agent/loop.py` — 初始化时连接子代理角色

**改动内容：**
- `AgentLoop.__init__()` 中，在注册工具后调用 `self.subagents.get_roles_summary()` 获取角色摘要，并通过 `self.context.set_subagent_roles_summary()` 注入到上下文生成器

### 调用流程

```
用户输入 "帮我写一个 Python Web 爬虫"
    ↓
主 Agent 分析任务 → 决定委派给 coder
    ↓
调用 spawn(task="编写一个 Python Web 爬虫...", role="coder")
    ↓
SubagentManager.spawn(role="coder")
    ↓
加载 coder.md 的角色指令和工具集
    ↓
创建 Code Architect 子代理执行任务
    ↓
完成后通过消息总线通知主 Agent
    ↓
主 Agent 总结结果并回复用户
```

---

## 二、新增 `create_file` 工具

### 问题描述
- 原有的 `write_file` 工具虽然可以创建文件，但语义上更倾向于"写入/覆盖"
- LLM 缺少明确的"创建新文件"意图表达，容易误覆盖已有文件

### 改动文件及内容

#### 1. `nanobot/agent/tools/filesystem.py` — 新增 `CreateFileTool` 类

**工具定义：**
- 名称：`create_file`
- 参数：`path`（文件路径）、`content`（文件内容）
- 行为：
  - 如果文件已存在 → 返回错误提示，建议使用 `write_file` 或 `edit_file`
  - 如果文件不存在 → 创建父目录并写入内容
- 继承 `_FsTool`，复用路径解析和权限检查逻辑

#### 2. `nanobot/agent/loop.py` — 主 Agent 注册 `CreateFileTool`

- 导入新增的 `CreateFileTool`
- 在 `_register_default_tools()` 中注册到工具集

#### 3. `nanobot/agent/subagent.py` — 子代理也可使用 `create_file`

- 导入 `CreateFileTool`
- 在 `_run_subagent()` 的工具池中包含 `create_file`
- `_TOOL_NAME_MAP` 中添加 `create_file` 映射

---

## 三、文件改动汇总

| 文件 | 改动类型 | 说明 |
|------|---------|------|
| `nanobot/agent/tools/spawn.py` | 修改 | 新增 `role` 参数，动态描述，角色枚举 |
| `nanobot/agent/subagent.py` | 修改 | 角色加载、分发、提示构建、工具过滤 |
| `nanobot/agent/context.py` | 修改 | 子代理角色摘要注入系统提示 |
| `nanobot/agent/loop.py` | 修改 | 注册 `CreateFileTool`，连接角色摘要 |
| `nanobot/agent/tools/filesystem.py` | 修改 | 新增 `CreateFileTool` 类 |

---

## 四、测试验证

- 所有 566 个现有测试通过（`pytest tests/ -x -q` → 566 passed）
- 模块导入验证通过
- 子代理角色加载验证：4 个角色（coder、researcher、reviewer、writer）均正确解析
