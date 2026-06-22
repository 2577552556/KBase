## MCP交互流程及参数解释

### **1. 初始化握手**
```
C → S: {
  "method": "initialize",           // 方法名：初始化
  "params": {                       // 参数对象
    "protocolVersion": "2024-11-05", // 协议版本：双方通信协议版本号
    "capabilities": {},              // 客户端能力：声明支持的功能（空表示无特殊能力）
    "clientInfo": {                  // 客户端信息
      "name": "Cline",               // 客户端名称
      "version": "3.12.37"           // 客户端版本
    }
  },
  "jsonrpc": "2.0",                  // RPC协议版本
  "id": 0                            // 请求ID：用于匹配请求响应
}

S → C: {
  "id": 0,                           // 对应请求ID
  "result": {
    "protocolVersion": "2024-11-05", // 确认协议版本
    "capabilities": {                 // 服务器能力声明
      "experimental": {},              // 实验性功能
      "prompts": {"listChanged": false}, // 提示词能力：是否支持列表变更通知
      "resources": {                    // 资源能力
        "subscribe": false,              // 是否支持订阅资源变更
        "listChanged": false              // 是否支持资源列表变更通知
      },
      "tools": {"listChanged": false}   // 工具能力：是否支持工具列表变更通知
    },
    "serverInfo": {                   // 服务器信息
      "name": "weather",               // 服务器名称
      "version": "1.6.0"               // 服务器版本
    }
  }
}

C → S: {
  "method": "notifications/initialized", // 通知方法：初始化完成
  "jsonrpc": "2.0"                       // 通知类消息无id
}
```

### **2. 能力发现**
```
C → S: {
  "method": "tools/list",  // 方法名：获取工具列表
  "jsonrpc": "2.0",
  "id": 1                   // 请求ID
}

S → C: {
  "id": 1,
  "result": {
    "tools": [
      {
        "name": "get_alerts",        // 工具名称：用于调用时指定
        "description": "Get weather alerts for a US state", // 工具描述
        "inputSchema": {              // 输入参数schema（JSON Schema格式）
          "type": "object",            // 参数类型：对象
          "properties": {              // 属性定义
            "state": {                  // 参数名：state
              "type": "string",          // 参数类型：字符串
              "title": "State"           // 参数标题
            }
          },
          "required": ["state"],        // 必填参数列表
          "title": "get_alertsArguments" // schema标题
        }
      },
      {
        "name": "get_forecast",       // 工具名称
        "description": "Get weather forecast for a location",
        "inputSchema": {
          "type": "object",
          "properties": {
            "latitude": {               // 参数名：latitude
              "type": "number",          // 参数类型：数字
              "title": "Latitude"
            },
            "longitude": {              // 参数名：longitude
              "type": "number",
              "title": "Longitude"
            }
          },
          "required": ["latitude", "longitude"],
          "title": "get_forecastArguments"
        }
      }
    ]
  }
}

C → S: {
  "method": "resources/list",  // 方法名：获取资源列表
  "jsonrpc": "2.0",
  "id": 2
}
S → C: {
  "id": 2,
  "result": {
    "resources": []  // 资源列表（空表示无可用资源）
  }
}

C → S: {
  "method": "resources/templates/list", // 方法名：获取资源模板列表
  "jsonrpc": "2.0",
  "id": 3
}
S → C: {
  "id": 3,
  "result": {
    "resourceTemplates": []  // 资源模板列表（空表示无模板）
  }
}
```


### **3. 工具调用阶段**
```
C → S: {
  "method": "tools/call",                    // 方法名：调用工具
  "params": {
    "name": "get_forecast",                   // 工具名称：指定要调用的工具
    "arguments": {                             // 工具参数：根据inputSchema传入
      "latitude": 40.7128,                      // 纬度：纽约市纬度
      "longitude": -74.006                       // 经度：纽约市经度
    }
  },
  "jsonrpc": "2.0",
  "id": 4                                      // 请求ID
}

S → C: {
  "jsonrpc": "2.0",
  "id": 4,                                     // 对应请求ID
  "result": {
    "content": [                                // 响应内容数组
      {
        "type": "text",                          // 内容类型：文本
        "text": "\n\nTonight:\nTemperature: 47°F\nWind: 2 to 8 mph W\nForecast: Mostly clear, with a low around 47. West wind 2 to 8 mph.\n\n---\n\nFriday:\nTemperature: 63°F\nWind: 1 to 20 mph S\nForecast: Mostly sunny. High near 63, with temperatures falling to around 61 in the afternoon. South wind 1 to 20 mph.\n\n---\n\nFriday Night:\nTemperature: 57°F\nWind: 13 to 18 mph S\nForecast: Mostly cloudy. Low around 57, with temperatures rising to around 59 overnight. South wind 13 to 18 mph.\n\n---\n\nSaturday:\nTemperature: 78°F\nWind: 14 to 18 mph SW\nForecast: Mostly cloudy, with a high near 78. Southwest wind 14 to 18 mph.\n\n---\n\nSaturday Night:\nTemperature: 58°F\nWind: 14 to 17 mph W\nForecast: A slight chance of rain showers between 8pm and 2am. Mostly cloudy. Low around 58, with temperatures rising to around 62 overnight. West wind 14 to 17 mph. Chance of precipitation is 20%.\n"
      }
    ],
    "isError": false                           // 错误标志：false表示调用成功
  }
}
```

## 完整流程总结

| 阶段 | 方向 | 方法 | 作用 |
|------|------|------|------|
| 初始化 | C→S | initialize | 发起握手，声明客户端信息 |
| 初始化 | S→C | (响应) | 确认协议，声明服务器能力 |
| 初始化 | C→S | notifications/initialized | 通知客户端初始化完成 |
| 发现 | C→S | tools/list | 获取服务器提供的工具列表 |
| 发现 | S→C | (响应) | 返回工具定义（get_alerts/get_forecast） |
| 发现 | C→S | resources/list | 获取静态资源列表 |
| 发现 | S→C | (响应) | 返回空资源列表 |
| 发现 | C→S | resources/templates/list | 获取资源模板列表 |
| 发现 | S→C | (响应) | 返回空模板列表 |
| 调用 | C→S | tools/call | 调用get_forecast工具 |
| 调用 | S→C | (响应) | 返回天气预报数据 |

## 关键参数详解

### **tools/call 参数**
- **name**: 要调用的工具名称（必须与tools/list返回的name一致）
- **arguments**: 工具参数对象（必须符合对应工具的inputSchema定义）

### **tools/call 响应参数**
- **content**: 响应内容数组（支持多段内容）
  - **type**: 内容类型（text/image/resource等）
  - **text**: 文本内容（当type="text"时）
- **isError**: 调用是否出错（false=成功，true=失败）