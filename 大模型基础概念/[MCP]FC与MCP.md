![1773976818449](image/[MCP]FC与MCP/1773976818449.png)
# 大模型工具调用技术解析：FC、MCP 与提示词模板

## 摘要

本文系统分析大模型工具调用的三个核心层次：Function Calling（FC）作为模型 API 的内置功能，Model Context Protocol（MCP）作为应用层协议，以及提示词模板作为底层实现机制。以 Qwen3.5-122B-A10B 模型的 `tokenizer_config.json` 配置为例，详细解析 tokenizer 词表扩展、Jinja2 模板逻辑、工具调用格式注入等技术细节。

---

## 一、FC 与 MCP：概念与定位

### 1.1 Function Calling（FC）

**定义**：FC 是大模型 API 原生支持的功能，允许模型输出结构化的函数调用指令。

**实现方**：模型 API 服务端（如 OpenAI、Qwen 的推理服务）。

**体现位置**：
- 请求：`tools` 字段声明可用工具
- 响应：`tool_calls` 字段返回调用指令

**请求示例**：
```json
{
  "model": "qwen3.5",
  "messages": [{"role": "user", "content": "北京天气"}],
  "tools": [{
    "type": "function",
    "function": {
      "name": "get_weather",
      "parameters": {"city": {"type": "string"}}
    }
  }]
}
```

**响应示例**：
```json
{
  "tool_calls": [{
    "function": {
      "name": "get_weather",
      "arguments": "{\"city\":\"北京\"}"
    }
  }]
}
```

### 1.2 Model Context Protocol（MCP）

**定义**：MCP 是一种开放的应用层通信协议，用于标准化 AI 应用与外部工具之间的交互。

**实现方**：开发者编码实现，包括 MCP Client 和 MCP Server。

**体现位置**：
- 工具发现：`mcp_client.list_tools()` 动态获取工具列表
- 工具调用：`mcp_client.call_tool(tool_name, arguments)` 统一执行

**与 FC 的协作关系**：
```
MCP Server → mcp_client.list_tools() → 工具定义 → FC (tools字段) → 模型
模型响应 → tool_calls → mcp_client.call_tool() → MCP Server
```

MCP 负责工具的**发现与执行**，FC 负责模型的**理解与决策**。两者解耦，MCP 为 FC 提供标准化的工具接入层。

---

## 二、Tokenizer 与 Token ID

### 2.1 Token ID 定义

**Token ID** 是分词器在词表中为每个 token 分配的唯一整数索引。模型输入为 token ID 序列，输出也为 token ID 序列，通过解码还原为文本。

### 2.2 词表扩展

在 `tokenizer_config.json` 中，`added_tokens_decoder` 字段定义基础词表之外新增的特殊 token。以 Qwen3.5-122B-A10B 为例：

| Token ID | Token | `special` | 用途 |
|----------|-------|-----------|------|
| 248045 | `<|im_start|>` | true | 消息开始标记 |
| 248046 | `<|im_end|>` | true | 消息结束标记（EOS） |
| 248058 | `<tool_call>` | false | 工具调用开始 |
| 248059 | `</tool_call>` | false | 工具调用结束 |
| 248066 | `<tool_response>` | false | 工具响应开始 |
| 248067 | `</tool_response>` | false | 工具响应结束 |
| 248068 | `<think>` | false | 思考链开始 |
| 248069 | `</think>` | false | 思考链结束 |
| 248053 | `<|vision_start|>` | true | 视觉内容开始 |
| 248056 | `<|image_pad|>` | true | 图像占位符 |
| 248057 | `<|video_pad|>` | true | 视频占位符 |

**关键配置**：
- `bos_token`: null（无起始标记）
- `eos_token`: `<|im_end|>`
- `pad_token`: `<|endoftext|>`
- `tokenizer_class`: Qwen2Tokenizer

`special: true` 表示该 token 在分词时作为原子单元，不可进一步切分。

---

## 三、Chat Template：提示词拼接机制

`chat_template` 是一个 **Jinja2 模板**，在运行时将消息数组转换为模型输入的文本格式。

### 3.1 基础消息格式（ChatML）

模板生成的格式遵循 ChatML 规范：
```
<|im_start|>system
系统消息内容<|im_end|>
<|im_start|>user
用户消息内容<|im_end|>
<|im_start|>assistant
助手回复内容<|im_end|>
```

### 3.2 工具调用注入逻辑

当请求中包含 `tools` 参数时，模板执行以下逻辑：

1. **注入系统消息**（自动生成，覆盖用户提供的 system 消息）：
```
<|im_start|>system
# Tools

You have access to the following functions:

<tools>
{tool_definitions_json}
</tools>

If you choose to call a function ONLY reply in the following format:

<tool_call>
<function=example_function_name>
<parameter=param1>
value1
</parameter>
<parameter=param2>
value2
</parameter>
</function>
</tool_call>
<|im_end|>
```

2. **工具定义序列化**：`tools` 数组中的每个工具通过 Jinja2 的 `tojson` 过滤器转换为 JSON 字符串，嵌入 `<tools>` 标签。

3. **用户原 system 消息**：若存在，追加到自动生成的系统消息之后，以 `\n\n` 分隔。

### 3.3 模型输出格式

模板要求模型按以下 XML 结构输出工具调用：
```
<tool_call>
<function=get_weather>
<parameter=city>
北京
</parameter>
</function>
</tool_call>
```

该输出在 API 响应中被解析为 `tool_calls` 字段。

### 3.4 思考链（Chain-of-Thought）

模板支持 `<think>` 标签包裹推理过程：
```
<|im_start|>assistant
<think>
推理过程文本
</think>

最终回复内容<|im_end|>
```

- 若 `message.reasoning_content` 字段存在，优先使用
- 否则从 content 中解析 `</think>` 分隔符
- `enable_thinking=false` 时输出空 `<think>\n\n</think>`

### 3.5 工具响应格式

`role="tool"` 的消息被包装为：
```
<|im_start|>user
<tool_response>
工具执行结果
</tool_response>
<|im_end|>
```

连续多个 tool 消息会合并到单个 `<|im_start|>user` 块中。

### 3.6 多模态内容处理

`render_content` 宏处理多模态输入：

```jinja
{%- if 'image' in item or 'image_url' in item %}
    {{- '<|vision_start|><|image_pad|><|vision_end|>' }}
{%- elif 'video' in item %}
    {{- '<|vision_start|><|video_pad|><|vision_end|>' }}
{%- endif %}
```

- 图像/视频被替换为固定占位符 token
- `add_vision_id` 参数控制是否添加计数标识（如 "Picture 1: "）
- 系统消息中禁止包含视觉内容，否则抛出异常

---

## 四、模板关键宏与逻辑

### 4.1 render_content 宏

| 参数 | 类型 | 说明 |
|------|------|------|
| `content` | string/iterable | 消息内容，支持字符串或多模态数组 |
| `do_vision_count` | boolean | 是否更新视觉内容计数器 |
| `is_system_content` | boolean | 是否为系统消息（用于禁止视觉内容） |

处理逻辑：
- 字符串：直接输出
- 迭代器：遍历 items，识别 `image`/`video`/`text` 类型
- 视觉内容：替换为 `<|vision_start|>{pad}<|vision_end|>`

### 4.2 多步工具检测

通过逆向遍历消息数组检测多步工具调用：
```jinja
{%- for message in messages[::-1] %}
    {%- if ns.multi_step_tool and message.role == "user" %}
        {%- if not(content.startswith('<tool_response>') and content.endswith('</tool_response>')) %}
            {%- set ns.multi_step_tool = false %}
            {%- set ns.last_query_index = index %}
        {%- endif %}
    {%- endif %}
{%- endfor %}
```

`last_query_index` 用于区分 assistant 消息中哪些需要添加 `<think>` 标签。

### 4.3 角色约束

| 约束 | 模板实现 |
|------|----------|
| System 消息必须在首位 | `{%- if not loop.first %} raise_exception {%- endif %}` |
| Tool 消息合并 | 连续 tool 消息不输出 `<|im_end|>`，仅在最后一个后输出 |
| 系统消息无视觉内容 | `is_system_content=true` 时检测并抛异常 |

---

## 五、FC、MCP 与模板的协作流程

```
┌─────────────────────────────────────────────────────────────────┐
│                        应用层                                    │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  MCP Client                                              │    │
│  │  tools = mcp_client.list_tools()  # 工具发现             │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────┐
│                        API 请求层                                │
│  POST /v1/chat/completions                                      │
│  {                                                              │
│    "messages": [...],                                           │
│    "tools": tools  # 来自 MCP 的工具定义                         │
│  }                                                              │
└─────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────┐
│                      服务端处理层                                │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  tokenizer.apply_chat_template()                        │    │
│  │  - 解析 tools 参数                                        │    │
│  │  - 执行 Jinja2 模板                                       │    │
│  │  - 注入工具描述到 system 消息                              │    │
│  │  - 生成完整提示词文本                                      │    │
│  └─────────────────────────────────────────────────────────┘    │
│                              │                                   │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  模型推理                                                │    │
│  │  输入: token ID 序列                                      │    │
│  │  输出: token ID 序列                                      │    │
│  └─────────────────────────────────────────────────────────┘    │
│                              │                                   │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  响应解析                                                │    │
│  │  - 检测 <tool_call> 标签                                  │    │
│  │  - 转换为 tool_calls 结构                                 │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────┐
│                        应用层                                    │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  MCP Client                                              │    │
│  │  result = mcp_client.call_tool(                          │    │
│  │      tool_call.name,                                     │    │
│  │      json.loads(tool_call.arguments)                     │    │
│  │  )  # 工具执行                                            │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

---

## 六、技术要点总结

| 层次 | 组件 | 职责 | 体现位置 |
|------|------|------|----------|
| **协议层** | MCP | 标准化工具发现与执行 | 应用代码中的 `list_tools()` / `call_tool()` |
| **API 层** | FC | 模型理解工具并输出调用指令 | 请求的 `tools` 字段，响应的 `tool_calls` 字段 |
| **模板层** | Chat Template | 将工具定义转换为模型可理解的文本 | `tokenizer_config.json` 中的 Jinja2 模板 |
| **词表层** | Token ID | 将特殊标记映射为整数索引 | `added_tokens_decoder` 中的 token-ID 映射 |

**核心关系**：
1. MCP 与 FC 是解耦的协作关系，MCP 提供标准化的工具接入，FC 提供模型的工具调用能力
2. FC 的 `tools` 参数通过 Chat Template 转换为模型输入文本，模型输出通过解析特殊 token 还原为 `tool_calls`
3. 特殊 token（如 `<tool_call>`）具有固定的 Token ID，模型学习在相应位置输出这些 ID 以触发工具调用功能