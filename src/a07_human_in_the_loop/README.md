# Human in the Loop：高风险工具执行前先问人

## 架构总览

```
演进流程（t01 → t05，每个文件在上一个基础上加一件事）：

  t01 人工审批最小机制（不接 LLM，先跑通链路）
  ─────────────────────────────────────────────
  execute_tool(tool_name, arguments) 统一入口
       │
       ▼
   1. 查注册表 ──── 查不到直接返回错误
       ▼
   2. 风险检查 ──── HIGH_RISK_TOOLS 命中就拦截
       ▼
   3. 人工审批 ──── ApprovalRequest 工单留痕
       │             工具名 + 参数摆到人面前，yes/no 裁决
       ▼
   4. 执行 ──────── 批准（或低风险）才真正调用函数

  t02 审批策略模块
  ─────────────────────────────────────────────
  策略（哪些工具要审）和交互（怎么问人）收拢成
  requires_approval / request_approval 两个函数；
  新增高风险工具只改 APPROVAL_REQUIRED_TOOLS 清单

  t03 + t04 工具与 Schema 分离
  ─────────────────────────────────────────────
  t04_tool_registry 的 TOOLS ── 给 LLM 看的 Schema
  （名字 / 描述 / 参数结构）
  t03_tools 的 TOOL_FUNCTIONS ── 真正干活的函数
       ★ 两份清单靠工具名对上

  t05 Human in the Loop Agent（本目录核心）
  ─────────────────────────────────────────────
  Agent Loop（同 a02 的循环）：调 LLM（带 TOOLS）
       │
       ▼
   没有 tool_calls？ ── 是 ──► 返回最终答案
       │ 否
       ▼
   逐个 tool_call 交给 execute_tool（★ Agent 不自己执行）
       │
       ▼
   1. 查表 ─────────── 未知工具返回 JSON 错误
       ▼
   2. 风险检查 ─────── 命中 APPROVAL_REQUIRED_TOOLS 就拦截
       ▼
   3. 人工审批 ─────── 拒绝则不执行，拒绝信息当工具结果
       │                交回 LLM（它知道自己被拦了）
       ▼
   4. 执行 ─────────── 批准 / 低风险才真正调用函数
       │
       ▼
   结果包成 tool 消息回传，LLM 继续循环到给出最终答案
```

## 文件清单

| 文件 | 角色 | 关键点 |
|---|---|---|
| `t01_human_approval.py` | 审批最小机制 | 不接 LLM，可单独运行；高风险执行前拦截，ApprovalRequest 工单 pending → approved / rejected 留痕 |
| `t02_approval.py` | 审批策略模块 | 要审什么（清单）和怎么问人（交互）收拢成两个函数，Agent 不关心实现 |
| `t03_tools.py` | 业务工具集 | 查询（只读）/ 删除 / 转账三个纯函数，不含 Schema 和审批逻辑 |
| `t04_tool_registry.py` | Schema 注册表 | 发给 LLM 的 Tool Calling 定义；handler 在 t03，靠工具名对上 |
| `t05_agent.py` | Human in the Loop Agent | 统一入口 execute_tool：查表 → 风险检查 → 审批 → 执行；拒绝信息包成 JSON 交回 LLM |

t02-t04 被 t05 导入、不单独运行；跑 t05 需要 `DEEPSEEK_API_KEY`，交互式输入指令，`exit` 退出。

## 一条主线

a05 造过统一入口 dispatch（健壮性兜底），这里同样收一个统一入口 execute_tool，再往里插一道**人的关卡**：高风险动作（删数据、转账）不再 LLM 说了算——执行前把工具名和参数摆到人面前，批准才做，拒绝就把拒绝信息当工具结果交回 LLM，它知道自己被拦了，可以转向用户解释或换方案。

> 关键认知：**Human in the Loop 不是在 Agent Loop 里散落 if，而是给统一执行入口加一道风险关卡**——策略是配置（新增高风险工具只改清单），交互是模块（换实现不动 Agent），Agent 本身只多了一步"先问后做"。
