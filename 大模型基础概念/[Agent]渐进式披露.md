# 什么是渐进式披露（Progressive Disclosure）
---

渐进式披露的本质：

> 在正确的时间，只暴露当前阶段最需要的信息、功能或能力。

在AI系统中体现为：

* Claude Code：先设计，后编码
* Skill系统：按需加载
* LangGraph：按需激活Agent
* MetaRAG：按需升级检索策略

目标始终是：

```text
降低复杂度

减少Token消耗

提高系统可维护性

提升最终效果
```

## 定义

渐进式披露（Progressive Disclosure）是一种设计原则：

> 只在用户需要的时候，展示当前阶段所需的信息和功能，而不是一次性暴露全部内容。

核心目标：

* 降低认知负担
* 提高操作效率
* 避免信息过载
* 提升复杂系统的可用性

---

## 为什么需要渐进式披露

错误做法：

```text
用户提出需求

↓

系统展示：

- 所有功能
- 所有配置
- 所有参数
- 所有高级选项
```

结果：

```text
信息过载
理解困难
决策成本高
```

---

正确做法：

```text
用户提出需求

↓

展示当前最需要的信息

↓

用户进一步操作

↓

逐步展示更多内容
```

结果：

```text
学习成本低
使用效率高
体验更好
```

---

# AI产品中的渐进式披露

## 传统方式

用户输入：

```text
帮我开发一个CRM系统
```

AI直接开始生成：

```text
数据库设计
接口设计
权限设计
前端设计
部署方案
...
```

问题：

```text
用户需求还不明确
AI容易产生幻觉
结果不可控
```

---

## 渐进式披露方式

第一步：

用户输入：

```text
帮我开发一个CRM系统
```

系统：

```text
请补充：

- 用户规模
- 核心功能
- 部署方式
```

---

第二步：

用户补充：

```text
100人销售团队
```

系统继续追问：

```text
是否需要：

- 客户管理
- 商机管理
- 数据分析
```

---

第三步：

需求逐步明确后：

```text
生成完整技术方案
```

优势：

```text
需求更准确
AI理解更充分
生成结果质量更高
```

---

# Claude Code中的渐进式披露

## 错误案例

用户：

```text
实现一个RAG框架
```

Claude：

```text
开始生成5000行代码
```

问题：

```text
需求未确认
架构未设计
后期大量返工
```

---

## 正确案例

### Step1：需求分析

主Agent：

```text
分析需求

不要写代码
```

输出：

```text
项目目标

功能范围

技术选型

风险分析
```

---

### Step2：架构设计

主Agent：

```text
设计项目架构

不要写代码
```

输出：

```text
模块设计

接口设计

目录设计
```

---

### Step3：逐步实现

主Agent：

```text
仅实现 Phase1
```

例如：

```text
创建项目结构

创建接口

创建模型
```

完成后停止。

---

### Step4：继续开发

用户确认：

```text
继续
```

主Agent：

```text
实现 Retriever
```

完成后再次停止。

---

## Claude Code中的Skill加载

### 错误方式

启动时加载：

```text
SkillA

SkillB

SkillC

SkillD

SkillE

...
```

结果：

```text
Context大量浪费
```

---

### 渐进式披露

启动时：

```text
Skill名称

一句描述
```

例如：

```text
SQL Expert

负责SQL优化
```

---

真正需要时：

```text
调用SQL Expert
```

才加载：

```text
完整Prompt

案例

工具

脚本
```

---

# LangGraph中的渐进式披露

## 核心思想

不要一开始启动所有Agent。

应该按需激活。

---

## 错误设计

```text
User

↓

Planner

↓

RAG Agent

↓

SQL Agent

↓

Visualization Agent

↓

Critic Agent

↓

Summary Agent
```

无论什么问题：

全部执行。

---

问题：

```text
成本高

响应慢

Token浪费
```

---

## 正确设计

### Router模式

```text
User

↓

Router Agent

↓

判断任务类型
```

---

查询知识库：

```text
User

↓

Router

↓

RAG Agent

↓

Answer
```

---

查询数据库：

```text
User

↓

Router

↓

SQL Agent

↓

DB Tool

↓

Answer
```

---

生成图表：

```text
User

↓

Router

↓

SQL Agent

↓

DB Tool

↓

Visualization Agent

↓

Chart
```

---

只有需要的Agent才会被激活。

---

# LangGraph案例

## 主Agent

职责：

```text
识别用户意图

路由任务
```

---

State

```python
class AgentState(TypedDict):

    query: str

    task_type: str

    result: dict
```

---

Router

```text
用户问题

↓

知识查询？

数据库查询？

图表分析？
```

---

条件路由

```python
def route(state):

    if state["task_type"] == "rag":
        return "rag_agent"

    if state["task_type"] == "sql":
        return "sql_agent"

    if state["task_type"] == "chart":
        return "visualization_agent"
```

---

## 测试子Agent案例

场景：

测试新的 Hybrid Retriever。

---

错误方式

直接替换线上RAG。

```text
风险极高
```

---

渐进式披露方式

主Agent：

```text
Router
```

↓

```text
RAG Agent
```

↓

```text
实验性 Hybrid Agent
```

---

流程：

```text
用户查询

↓

RAG Agent

↓

置信度判断

↓

低置信度

↓

Hybrid Agent

↓

返回结果
```

---

只有当：

```text
基础RAG效果不好
```

时：

```text
Hybrid Agent
```

才会被激活。

---

收益：

```text
减少Token消耗

降低复杂度

方便AB测试

方便新功能灰度发布
```

---

# MetaRAG中的渐进式披露

未来MetaRAG可能支持：

```text
Similarity Retrieval

Hybrid Retrieval

Parent Child Retrieval

Self-RAG

Graph RAG

Metadata Retrieval

Lineage Retrieval
```

---

不要设计成：

```python
rag.search(
    query,
    enable_self_rag=True,
    enable_graph=True,
    enable_parent_child=True,
    enable_metadata=True
)
```

---

推荐：

```python
rag.search(query)
```

内部：

```text
Query

↓

Similarity

↓

结果足够好？

↓

YES

直接返回

↓

NO

启动Hybrid

↓

仍然不足

↓

启动Self-RAG

↓

仍然不足

↓

启动GraphRAG
```

---

这就是RAG框架中的渐进式披露：

> 简单问题使用最简单方案，复杂问题逐步启用更高级能力，而不是一开始启动全部能力。

