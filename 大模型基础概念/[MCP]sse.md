## MCP协议SSE模式交互流程及参数解释

### **1. SSE连接建立**
```
C → S: GET /sse HTTP/1.1
        Host: mcp-server.example.com
        Accept: text/event-stream

S → C: HTTP/1.1 200 OK
        Content-Type: text/event-stream
        Cache-Control: no-cache
        Connection: keep-alive

        event: endpoint
        data: /messages?sessionId=abc123

S → C: event: open
        data: {"type": "connection", "status": "established"}
```

### **2. 初始化握手（通过SSE通道）**
```
C → S: POST /messages?sessionId=abc123 HTTP/1.1
        Content-Type: application/json
        
        {
          "method": "initialize",           // 方法名：初始化
          "params": {                       // 参数对象
            "protocolVersion": "2024-11-05", // 协议版本：双方通信协议版本号
            "capabilities": {                // 客户端能力声明
              "sse": {                       // SSE特定能力
                "reconnect": true,            // 支持断线重连
                "heartbeat": 60               // 心跳间隔（秒）
              }
            },
            "clientInfo": {                  // 客户端信息
              "name": "WebClient",            // 客户端名称
              "version": "1.0.0"              // 客户端版本
            }
          },
          "jsonrpc": "2.0",                  // RPC协议版本
          "id": 0                            // 请求ID：用于匹配请求响应
        }

S → C: event: message
        data: {
          "jsonrpc": "2.0",
          "id": 0,                           // 对应请求ID
          "result": {
            "protocolVersion": "2024-11-05", // 确认协议版本
            "capabilities": {                 // 服务器能力声明
              "sse": {                       // SSE特定能力
                "heartbeat": 60,              // 服务端心跳间隔
                "maxMessageSize": 1048576      // 最大消息大小（1MB）
              },
              "tools": {"listChanged": true}, // 工具能力：支持列表变更通知
              "resources": {"subscribe": true} // 资源能力：支持订阅
            },
            "serverInfo": {                   // 服务器信息
              "name": "weather-sse-server",    // 服务器名称
              "version": "2.0.0"               // 服务器版本
            }
          }
        }

C → S: POST /messages?sessionId=abc123 HTTP/1.1
        {
          "method": "notifications/initialized", // 通知方法：初始化完成
          "jsonrpc": "2.0"                       // 通知类消息无id
        }
```

### **3. 能力发现（SSE流式响应）**
```
C → S: POST /messages?sessionId=abc123 HTTP/1.1
        {
          "method": "tools/list",  // 方法名：获取工具列表
          "jsonrpc": "2.0",
          "id": 1                   // 请求ID
        }

S → C: event: message
        data: {
          "id": 1,
          "result": {
            "tools": [
              {
                "name": "get_alerts",        // 工具名称
                "description": "Get weather alerts for a US state",
                "inputSchema": {
                  "type": "object",
                  "properties": {
                    "state": {
                      "type": "string",
                      "title": "State",
                      "maxLength": 2           // 新增：参数约束
                    }
                  },
                  "required": ["state"]
                }
              },
              {
                "name": "stream_forecast",   // 新增：流式天气预报工具
                "description": "Stream weather forecast updates",
                "inputSchema": {
                  "type": "object",
                  "properties": {
                    "location": {
                      "type": "string",
                      "title": "Location"
                    },
                    "interval": {
                      "type": "number",
                      "title": "Update Interval (seconds)",
                      "default": 5
                    }
                  },
                  "required": ["location"]
                }
              }
            ]
          }
        }

C → S: POST /messages?sessionId=abc123 HTTP/1.1
        {
          "method": "resources/subscribe",  // 方法名：订阅资源变更
          "params": {
            "uri": "weather://forecast/updates"  // 资源URI
          },
          "jsonrpc": "2.0",
          "id": 2
        }

S → C: event: message
        data: {
          "id": 2,
          "result": {
            "subscribed": true,              // 订阅成功标志
            "subscriptionId": "sub_123456"   // 订阅ID
          }
        }
```

### **4. 工具调用与流式响应**
```
C → S: POST /messages?sessionId=abc123 HTTP/1.1
        {
          "method": "tools/call",                    // 方法名：调用工具
          "params": {
            "name": "stream_forecast",                // 工具名称：流式预报
            "arguments": {                            // 工具参数
              "location": "New York",                  // 位置参数
              "interval": 10                           // 更新间隔10秒
            },
            "stream": true                             // SSE模式新增：启用流式响应
          },
          "jsonrpc": "2.0",
          "id": 3                                      // 请求ID
        }

S → C: event: message
        data: {
          "jsonrpc": "2.0",
          "id": 3,
          "result": {
            "streamId": "stream_789",                  // 流式会话ID
            "status": "streaming"                       // 状态：流式传输中
          }
        }

S → C: event: stream_data
        data: {
          "streamId": "stream_789",
          "sequence": 1,
          "content": [{
            "type": "text",
            "text": "📍 New York Weather Update - 14:30:00\nTemperature: 68°F\nCondition: Partly cloudy\nHumidity: 65%"
          }],
          "timestamp": "2024-01-15T14:30:00Z"
        }

S → C: event: stream_data
        data: {
          "streamId": "stream_789",
          "sequence": 2,
          "content": [{
            "type": "text",
            "text": "📍 New York Weather Update - 14:30:10\nTemperature: 67°F\nCondition: Partly cloudy\nHumidity: 66%"
          }],
          "timestamp": "2024-01-15T14:30:10Z"
        }

S → C: event: stream_data
        data: {
          "streamId": "stream_789",
          "sequence": 3,
          "content": [{
            "type": "text",
            "text": "⚠️ Weather Alert: Light rain expected in 15 minutes"
          }],
          "timestamp": "2024-01-15T14:30:20Z"
        }

S → C: event: stream_complete
        data: {
          "streamId": "stream_789",
          "totalSequences": 3,
          "completionReason": "user_requested"        // 完成原因
        }
```

### **5. 资源变更通知（SSE推送）**
```
S → C: event: resource_changed
        data: {
          "method": "notifications/resources/changed",
          "params": {
            "uri": "weather://forecast/updates",      // 变更的资源URI
            "subscriptionId": "sub_123456",            // 订阅ID
            "changeType": "updated",                   // 变更类型：新增/更新/删除
            "content": {
              "type": "text",
              "text": "⚠️ Severe Thunderstorm Warning issued for New York area"
            }
          }
        }

C → S: POST /messages?sessionId=abc123 HTTP/1.1
        {
          "method": "resources/read",                  // 读取更新后的资源
          "params": {
            "uri": "weather://forecast/updates"
          },
          "jsonrpc": "2.0",
          "id": 4
        }

S → C: event: message
        data: {
          "id": 4,
          "result": {
            "contents": [{
              "uri": "weather://forecast/updates",
              "mimeType": "text/plain",
              "text": "⚠️ SEVERE THUNDERSTORM WARNING\nArea: New York City\nEffective: Until 15:30 EST\nHazards: 60mph winds, quarter-size hail"
            }]
          }
        }
```

### **6. 心跳保活与断线重连**
```
S → C: event: heartbeat
        data: {
          "timestamp": "2024-01-15T14:31:00Z",
          "lastSequence": 3,
          "sessionStatus": "active"
        }

C → S: event: pong
        data: {
          "timestamp": "2024-01-15T14:31:00Z"
        }

// 断线重连场景
C → S: GET /sse?sessionId=abc123&lastSequence=3 HTTP/1.1
        Accept: text/event-stream

S → C: HTTP/1.1 200 OK
        Content-Type: text/event-stream

        event: reconnect
        data: {
          "sessionId": "abc123",
          "resumeFrom": 3,                            // 从sequence 3恢复
          "missedMessages": [                          // 重传错过的消息
            {"sequence": 4, "data": {...}},
            {"sequence": 5, "data": {...}}
          ]
        }
```

## SSE模式关键特性对比

| 特性 | 标准MCP | SSE模式 | 说明 |
|------|---------|---------|------|
| **通信模型** | 请求-响应 | 请求-响应 + 服务端推送 | SSE支持主动推送 |
| **连接方式** | 双向RPC | HTTP POST + SSE流 | 分离请求通道和推送通道 |
| **流式响应** | 单次返回 | 多事件流式传输 | 支持大数据量分块传输 |
| **心跳机制** | 无 | 支持heartbeat/pong | 保持长连接活跃 |
| **断线重连** | 需重新握手 | 支持会话恢复 | 通过lastSequence恢复状态 |
| **资源订阅** | 轮询查询 | 实时推送通知 | 减少不必要的轮询请求 |
| **并发流** | 单次调用 | 多流并行 | 一个连接可管理多个流式会话 |

## SSE模式特有参数详解

### **连接建立参数**
- **endpoint事件**: 返回消息POST端点URL，包含sessionId用于会话标识
- **lastSequence**: 重连时指定最后收到的序列号，用于消息恢复
- **heartbeat**: 保活心跳，保持SSE连接不被中间代理关闭

### **流式调用参数**
- **stream标志**: tools/call中的布尔参数，启用流式响应模式
- **streamId**: 流式会话标识，用于关联多个数据事件
- **sequence**: 消息序列号，保证顺序和完整性检测
- **stream_complete**: 流结束事件，包含完成原因和统计信息

### **资源订阅参数**
- **subscribe方法**: 注册对特定资源的变更监听
- **subscriptionId**: 订阅标识，用于取消订阅或标识推送来源
- **resource_changed事件**: 服务器主动推送的资源变更通知

### **断线重连参数**
- **resumeFrom**: 重连时指定恢复的序列号位置
- **missedMessages**: 服务端缓存的重传消息列表
- **sessionId**: 会话持久化标识，用于跨连接恢复状态

## SSE模式适用场景

1. **实时数据推送**: 股票行情、天气预报、系统监控等需要持续更新的场景
2. **长时运行任务**: AI推理、数据处理等需要分阶段返回结果的场景
3. **大文件传输**: 通过分块流式传输避免内存溢出和超时问题
4. **弱网络环境**: 利用断线重连机制在网络不稳定时保持会话连续性
5. **事件驱动架构**: 资源变更通知、告警推送等需要主动通知的场景