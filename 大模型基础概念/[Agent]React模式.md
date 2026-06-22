# 什么是 ReAct（Reasoning + Acting）

## 定义

ReAct（Reasoning + Acting）是一种 Agent 设计模式。

核心思想：

```text
Thought（思考）
    ↓
Action（行动）
    ↓
Observation（观察）
    ↓
Thought ...
```

Agent 不直接生成最终答案，而是通过不断：

* 思考下一步做什么
* 调用工具执行
* 观察结果反馈

逐步完成任务。

---

# 为什么需要 ReAct

传统 LLM：

```text
用户问题
    ↓
LLM
    ↓
最终答案
```

ReAct：

```text
用户问题
    ↓
Thought
    ↓
Action
    ↓
Observation
    ↓
Thought
    ↓
Final Answer
```

适用于：

* RAG
* 数据分析
* SQL查询
* MCP调用
* 自动化任务

---

# ReAct 工作流程

## Thought

分析当前情况：

```text
已知什么？

缺少什么？

下一步做什么？
```

---

## Action

执行动作：

```text
调用工具

执行SQL

检索知识库

搜索网页
```

---

## Observation

获取结果：

```text
工具返回结果

作为下一轮输入
```

---

# Claude Code 案例

场景：

测试新开发的 Retriever。

## Main Agent

```python
def main_agent(query):

    # Thought
    task = "测试Retriever"

    # Action
    result = test_agent(query)

    # Observation
    if result["score"] > 0.8:
        return "测试通过"

    return "需要优化"
```

---

## Test Agent

```python
def test_agent(query):

    docs = retriever.search(query)

    return {
        "score": evaluate(docs)
    }
```

---

流程：

```text
Main Agent
    ↓
Test Agent
    ↓
Observation
    ↓
Main Agent
```

---

# LangGraph 案例

场景：

查询销售额 Top10 商品。

```python
from langgraph.graph import StateGraph

graph = StateGraph(State)

graph.add_node("agent", agent_node)
graph.add_node("sql_tool", sql_tool)

graph.add_edge("agent", "sql_tool")
graph.add_edge("sql_tool", "agent")
```

---

Agent 节点：

```python
def agent_node(state):

    if not state.get("sql"):

        return {
            "sql":
            "SELECT * FROM orders"
        }

    return {
        "answer":
        "分析完成"
    }
```

---

SQL Tool：

```python
def sql_tool(state):

    rows = execute_sql(
        state["sql"]
    )

    return {
        "rows": rows
    }
```

---

执行流程：

```text
User
 ↓
Agent(Thought)
 ↓
SQL Tool(Action)
 ↓
Result(Observation)
 ↓
Agent(Thought)
 ↓
Answer
```

---

# RAG 场景案例

```python
query = "最近表现最好的商品"

# Thought
query = rewrite(query)

# Action
docs = retriever.search(query)

# Observation
if not docs:
    query = "销售额最高商品"
    docs = retriever.search(query)

# Final
answer(docs)
```

---

# 一句话总结

> ReAct = Thought → Action → Observation

让 Agent 不再一次性猜答案，而是通过持续思考、执行和反馈逐步完成任务。
