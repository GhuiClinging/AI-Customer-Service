# API参考

<cite>
**本文引用的文件**
- [atguigu_ai/api/server.py](file://atguigu_ai/api/server.py)
- [atguigu_ai/channels/base_channel.py](file://atguigu_ai/channels/base_channel.py)
- [atguigu_ai/channels/rest_channel.py](file://atguigu_ai/channels/rest_channel.py)
- [atguigu_ai/channels/socketio_channel.py](file://atguigu_ai/channels/socketio_channel.py)
- [atguigu_ai/api/templates/inspect.html](file://atguigu_ai/api/templates/inspect.html)
- [atguigu_ai/shared/constants.py](file://atguigu_ai/shared/constants.py)
- [atguigu_ai/shared/exceptions.py](file://atguigu_ai/shared/exceptions.py)
- [atguigu_ai/__init__.py](file://atguigu_ai/__init__.py)
- [setup.py](file://setup.py)
- [ecs_demo/endpoints.yml](file://ecs_demo/endpoints.yml)
- [ecs_demo/config.yml](file://ecs_demo/config.yml)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与优化](#性能与优化)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件为“LLM客服系统”的完整API参考文档，覆盖：
- REST API端点：HTTP方法、URL模式、请求/响应结构、认证与错误码
- WebSocket协议：连接、消息格式、事件类型与实时交互模式
- 数据模型：字段说明、数据类型与验证规则
- 错误码与错误处理策略
- 使用示例与代码片段路径
- 版本控制与向后兼容性
- 限流、安全与性能优化建议
- API测试工具与调试方法

## 项目结构
该系统采用模块化设计，核心由API层、通道层、对话代理与共享常量/异常组成；同时提供调试页面与示例配置。

```mermaid
graph TB
subgraph "API层"
S["FastAPI 应用<br/>/api/* 端点"]
WS["WebSocket /api/stream"]
INS["调试页面 /inspect"]
end
subgraph "通道层"
REST["REST 通道<br/>/webhooks/rest/*"]
SIO["SocketIO 通道<br/>ASGI + /socket.io"]
end
subgraph "核心"
AG["Agent 对话代理"]
TR["Tracker 会话跟踪"]
DO["Domain 域配置"]
end
subgraph "共享"
CT["常量 constants"]
EX["异常 exceptions"]
end
S --> AG
WS --> AG
REST --> AG
SIO --> AG
AG --> TR
AG --> DO
S --> CT
S --> EX
REST --> CT
SIO --> CT
```

图表来源
- [atguigu_ai/api/server.py:98-121](file://atguigu_ai/api/server.py#L98-L121)
- [atguigu_ai/channels/rest_channel.py:70-131](file://atguigu_ai/channels/rest_channel.py#L70-L131)
- [atguigu_ai/channels/socketio_channel.py:181-200](file://atguigu_ai/channels/socketio_channel.py#L181-L200)
- [atguigu_ai/shared/constants.py:18-25](file://atguigu_ai/shared/constants.py#L18-L25)

章节来源
- [atguigu_ai/api/server.py:98-121](file://atguigu_ai/api/server.py#L98-L121)
- [atguigu_ai/channels/rest_channel.py:70-131](file://atguigu_ai/channels/rest_channel.py#L70-L131)
- [atguigu_ai/channels/socketio_channel.py:181-200](file://atguigu_ai/channels/socketio_channel.py#L181-L200)
- [atguigu_ai/shared/constants.py:18-25](file://atguigu_ai/shared/constants.py#L18-L25)

## 核心组件
- FastAPI服务器与路由：提供REST端点与WebSocket流
- 通道抽象：定义输入/输出通道接口与消息载体
- REST通道：HTTP端点接收消息并返回响应
- SocketIO通道：ASGI + Socket.IO实现实时双向通信
- 调试页面：内建Inspect页面，支持WebSocket流与状态可视化
- 常量与异常：统一的默认配置、通道类型、错误分类

章节来源
- [atguigu_ai/api/server.py:69-121](file://atguigu_ai/api/server.py#L69-L121)
- [atguigu_ai/channels/base_channel.py:17-61](file://atguigu_ai/channels/base_channel.py#L17-L61)
- [atguigu_ai/channels/rest_channel.py:53-131](file://atguigu_ai/channels/rest_channel.py#L53-L131)
- [atguigu_ai/channels/socketio_channel.py:62-200](file://atguigu_ai/channels/socketio_channel.py#L62-L200)
- [atguigu_ai/api/templates/inspect.html:351-472](file://atguigu_ai/api/templates/inspect.html#L351-L472)

## 架构总览
系统通过FastAPI暴露REST与WebSocket接口，消息经通道层进入Agent，Agent结合Domain与Tracker进行对话理解与状态管理，最终通过输出通道回传给客户端。

```mermaid
sequenceDiagram
participant C as "客户端"
participant API as "FastAPI /api/*"
participant AG as "Agent"
participant TR as "Tracker"
participant DO as "Domain"
C->>API : "POST /api/messages"
API->>AG : "handle_message(text, sender_id, metadata)"
AG->>TR : "更新槽位/事件"
AG->>DO : "读取域配置"
AG-->>API : "MessageResponse 列表"
API-->>C : "JSON 响应"
API-->>C : "WebSocket 广播 bot_response"
```

图表来源
- [atguigu_ai/api/server.py:145-195](file://atguigu_ai/api/server.py#L145-L195)
- [atguigu_ai/api/server.py:358-421](file://atguigu_ai/api/server.py#L358-L421)

## 详细组件分析

### REST API端点

- 健康检查
  - 方法与路径：GET /
  - 返回：健康状态、版本、Agent就绪状态
  - 示例路径：[健康检查端点:125-143](file://atguigu_ai/api/server.py#L125-L143)

- 健康检查（显式）
  - 方法与路径：GET /health
  - 返回：同上
  - 示例路径：[健康检查端点:135-143](file://atguigu_ai/api/server.py#L135-L143)

- 发送消息
  - 方法与路径：POST /api/messages
  - 请求体：MessageRequest
    - 字段：sender（默认"user"）、message（必填）、metadata（可选）
  - 响应：MessageResponse 列表
    - 字段：recipient_id（接收者ID）、text、buttons、image、custom
  - 成功后：通过WebSocket广播 bot_response
  - 示例路径：[发送消息端点:145-195](file://atguigu_ai/api/server.py#L145-L195)

- 获取会话
  - 方法与路径：GET /api/sessions/{session_id}
  - 响应：SessionInfo
    - 字段：session_id、slots、latest_message、events_count
  - 示例路径：[获取会话端点:197-226](file://atguigu_ai/api/server.py#L197-L226)

- 重置会话
  - 方法与路径：POST /api/sessions/{session_id}/reset
  - 响应：{"status":"ok","message":"Session {session_id} reset"}
  - 示例路径：[重置会话端点:228-247](file://atguigu_ai/api/server.py#L228-L247)

- 获取Domain
  - 方法与路径：GET /api/domain
  - 响应：Domain字典
  - 示例路径：[获取Domain端点:249-255](file://atguigu_ai/api/server.py#L249-L255)

- 获取Flow定义
  - 方法与路径：GET /api/flows
  - 响应：Flow列表（包含id、description、steps）
  - 示例路径：[获取Flow端点:257-285](file://atguigu_ai/api/server.py#L257-L285)

- 获取完整Tracker状态
  - 方法与路径：GET /api/tracker/{session_id}/full
  - 响应：包含slots、events、flow_stack、flow_history、active_flow、latest_action、latest_message
  - 示例路径：[获取完整Tracker端点:287-356](file://atguigu_ai/api/server.py#L287-L356)

- REST Webhook（兼容通道）
  - 方法与路径：POST /webhooks/rest/webhook
  - 请求体：{"sender"(可选，默认"default")、"message"或"text"(必填)、"metadata"(可选)}
  - 响应：消息列表（JSON）
  - 示例路径：[REST Webhook端点:92-129](file://atguigu_ai/channels/rest_channel.py#L92-L129)

章节来源
- [atguigu_ai/api/server.py:125-195](file://atguigu_ai/api/server.py#L125-L195)
- [atguigu_ai/api/server.py:197-247](file://atguigu_ai/api/server.py#L197-L247)
- [atguigu_ai/api/server.py:249-356](file://atguigu_ai/api/server.py#L249-L356)
- [atguigu_ai/channels/rest_channel.py:92-129](file://atguigu_ai/channels/rest_channel.py#L92-L129)

### WebSocket协议

- 端点：GET /api/stream
- 连接建立：客户端发送 {"type":"connect","session_id":"..."}
- 支持的消息类型：
  - connect：建立会话连接
  - message：发送消息（{"message"|"text": "...","sender_id": "..."}）
  - ping：心跳
- 服务器事件：
  - connected：{"type":"connected","session_id":"..."}
  - bot_response：{"type":"bot_response","data": MessageResponse 列表}
  - error：{"type":"error","message":"..."}
- 心跳：收到ping后返回pong
- 实时交互：服务器在收到消息后，将Bot响应通过WebSocket广播至同一会话的所有连接

```mermaid
sequenceDiagram
participant Client as "客户端"
participant WS as "WebSocket /api/stream"
participant AG as "Agent"
Client->>WS : "connect {session_id}"
WS-->>Client : "connected"
Client->>WS : "message {text}"
WS->>AG : "handle_message(text, sender_id)"
AG-->>WS : "MessageResponse 列表"
WS-->>Client : "bot_response {data : [...]}"
Client->>WS : "ping"
WS-->>Client : "pong"
```

图表来源
- [atguigu_ai/api/server.py:358-421](file://atguigu_ai/api/server.py#L358-L421)
- [atguigu_ai/api/templates/inspect.html:351-377](file://atguigu_ai/api/templates/inspect.html#L351-L377)

章节来源
- [atguigu_ai/api/server.py:358-421](file://atguigu_ai/api/server.py#L358-L421)
- [atguigu_ai/api/templates/inspect.html:351-472](file://atguigu_ai/api/templates/inspect.html#L351-L472)

### 数据模型

- MessageRequest
  - 字段：sender（字符串，默认"user"）、message（字符串，必填）、metadata（字典，可选）
  - 示例路径：[请求模型定义:38-42](file://atguigu_ai/api/server.py#L38-L42)

- MessageResponse
  - 字段：recipient_id（字符串）、text（字符串，可选）、buttons（数组，可选）、image（字符串，可选）、custom（字典，可选）
  - 示例路径：[响应模型定义:45-51](file://atguigu_ai/api/server.py#L45-L51)

- SessionInfo
  - 字段：session_id（字符串）、slots（字典）、latest_message（字典，可选）、events_count（整数）
  - 示例路径：[会话模型定义:54-59](file://atguigu_ai/api/server.py#L54-L59)

- HealthResponse
  - 字段：status（字符串）、version（字符串）、agent_ready（布尔）
  - 示例路径：[健康检查模型定义:62-66](file://atguigu_ai/api/server.py#L62-L66)

- UserMessage（通道层）
  - 字段：text（字符串）、sender_id（字符串，默认"default"）、input_channel（字符串）、message_id（UUID，自动生成）、timestamp（时间戳，自动生成）、metadata（字典）
  - 示例路径：[用户消息模型:17-41](file://atguigu_ai/channels/base_channel.py#L17-L41)

- BotResponse（通道层）
  - 字段：text（字符串，默认""）、recipient_id（字符串）、buttons（数组，默认[]）、image（字符串，可选）、attachment（字符串，可选）、custom（字典，可选）
  - 示例路径：[机器人响应模型:43-61](file://atguigu_ai/channels/base_channel.py#L43-L61)

章节来源
- [atguigu_ai/api/server.py:38-66](file://atguigu_ai/api/server.py#L38-L66)
- [atguigu_ai/channels/base_channel.py:17-61](file://atguigu_ai/channels/base_channel.py#L17-L61)

### 错误码与错误处理策略

- HTTP状态码
  - 200：成功
  - 400：请求参数缺失或无效（如REST webhook缺少消息文本）
  - 404：会话不存在
  - 500：内部错误
  - 503：Agent未就绪

- 错误响应
  - REST端点：JSON对象包含错误信息
  - WebSocket端点：{"type":"error","message":"..."}
  - 健康检查端点：返回健康状态与Agent就绪标志

- 异常体系（自定义）
  - 基类：AtguiguException
  - 子类：配置、模型、LLM、Tracker存储、对话理解、Action、通道、图引擎、检索、数据验证等异常
  - 用途：统一捕获与处理，便于扩展与维护

章节来源
- [atguigu_ai/api/server.py:155-195](file://atguigu_ai/api/server.py#L155-L195)
- [atguigu_ai/api/server.py:210-226](file://atguigu_ai/api/server.py#L210-L226)
- [atguigu_ai/api/server.py:358-421](file://atguigu_ai/api/server.py#L358-L421)
- [atguigu_ai/shared/exceptions.py:12-367](file://atguigu_ai/shared/exceptions.py#L12-L367)

### 使用示例与代码片段路径

- REST发送消息
  - 请求：POST /api/messages
  - 请求体：{"sender":"user","message":"你好","metadata":{"来自":"网页"}}
  - 响应：[响应示例:174-191](file://atguigu_ai/api/server.py#L174-L191)

- 获取会话状态
  - 请求：GET /api/sessions/{session_id}
  - 响应：[响应示例:215-220](file://atguigu_ai/api/server.py#L215-L220)

- 重置会话
  - 请求：POST /api/sessions/{session_id}/reset
  - 响应：{"status":"ok","message":"Session {session_id} reset"}

- WebSocket交互
  - 连接：{"type":"connect","session_id":"123"}
  - 发送消息：{"type":"message","message":"你好"}
  - 心跳：{"type":"ping"}
  - 服务器返回：{"type":"bot_response","data":[...]}

- 调试页面
  - 访问：GET /inspect
  - 功能：WebSocket流、状态刷新、Flow图可视化、Slots/Events/Tracker查看

章节来源
- [atguigu_ai/api/server.py:145-195](file://atguigu_ai/api/server.py#L145-L195)
- [atguigu_ai/api/server.py:197-247](file://atguigu_ai/api/server.py#L197-L247)
- [atguigu_ai/api/server.py:358-421](file://atguigu_ai/api/server.py#L358-L421)
- [atguigu_ai/api/templates/inspect.html:351-472](file://atguigu_ai/api/templates/inspect.html#L351-L472)

### 版本控制与向后兼容性

- 版本号来源：atguigu_ai/__version__
  - 示例路径：[版本号定义](file://atguigu_ai/__init__.py#L21)
- FastAPI应用版本：API文档中声明的版本
  - 示例路径：[应用版本:100-106](file://atguigu_ai/api/server.py#L100-L106)
- setup.py中版本读取逻辑
  - 示例路径：[版本读取:128-146](file://setup.py#L128-L146)
- 向后兼容性
  - 当前版本为0.1.0，建议在后续迭代中遵循语义化版本，避免破坏性变更
  - 建议通过API前缀版本化（如/v1）或在Header中携带版本标识

章节来源
- [atguigu_ai/__init__.py](file://atguigu_ai/__init__.py#L21)
- [atguigu_ai/api/server.py:100-106](file://atguigu_ai/api/server.py#L100-L106)
- [setup.py:128-146](file://setup.py#L128-L146)

### 认证与安全

- CORS：默认允许所有源（开发环境），生产环境建议明确配置
  - 示例路径：[CORS配置:108-115](file://atguigu_ai/api/server.py#L108-L115)
- 通道类型：REST与SocketIO通道名称常量
  - 示例路径：[通道常量:184-188](file://atguigu_ai/shared/constants.py#L184-L188)
- 安全建议
  - 生产部署时限制CORS源
  - 在网关层增加速率限制与IP白名单
  - 对敏感元数据进行脱敏处理
  - WebSocket连接建议配合鉴权令牌

章节来源
- [atguigu_ai/api/server.py:108-115](file://atguigu_ai/api/server.py#L108-L115)
- [atguigu_ai/shared/constants.py:184-188](file://atguigu_ai/shared/constants.py#L184-L188)

## 依赖关系分析

```mermaid
graph LR
A["FastAPI 应用"] --> B["Agent"]
A --> C["REST 通道"]
A --> D["SocketIO 通道"]
B --> E["Tracker"]
B --> F["Domain"]
A --> G["常量/异常"]
C --> G
D --> G
```

图表来源
- [atguigu_ai/api/server.py:69-121](file://atguigu_ai/api/server.py#L69-L121)
- [atguigu_ai/channels/rest_channel.py:53-131](file://atguigu_ai/channels/rest_channel.py#L53-L131)
- [atguigu_ai/channels/socketio_channel.py:62-200](file://atguigu_ai/channels/socketio_channel.py#L62-L200)

章节来源
- [atguigu_ai/api/server.py:69-121](file://atguigu_ai/api/server.py#L69-L121)
- [atguigu_ai/channels/rest_channel.py:53-131](file://atguigu_ai/channels/rest_channel.py#L53-L131)
- [atguigu_ai/channels/socketio_channel.py:62-200](file://atguigu_ai/channels/socketio_channel.py#L62-L200)

## 性能与优化

- 连接池与并发
  - 使用uvicorn多进程/多线程部署，合理设置workers与threads
  - WebSocket连接按会话聚合，避免重复广播
- 缓存与预热
  - 对频繁访问的Domain与Flow定义进行缓存
  - 预热常用LLM模型与向量检索
- 超时与重试
  - LLM调用设置合理超时与指数退避
  - 对外部依赖（数据库、向量库）增加超时与熔断
- 日志与监控
  - 记录关键指标（QPS、P95延迟、错误率）
  - 对慢查询与异常进行告警

[本节为通用建议，不直接分析具体文件]

## 故障排查指南

- 常见问题
  - Agent未就绪：503错误，检查Agent初始化与配置
  - 会话不存在：404错误，确认session_id正确
  - REST webhook缺少消息文本：400错误，检查请求体
  - WebSocket连接断开：检查客户端心跳与网络稳定性
- 调试工具
  - 内置调试页面：/inspect，支持WebSocket流、状态刷新、Flow图可视化
  - 示例路径：[调试页面:351-472](file://atguigu_ai/api/templates/inspect.html#L351-L472)
- 日志
  - FastAPI日志级别：info
  - 异常栈：捕获并记录详细错误信息

章节来源
- [atguigu_ai/api/server.py:155-195](file://atguigu_ai/api/server.py#L155-L195)
- [atguigu_ai/api/server.py:210-226](file://atguigu_ai/api/server.py#L210-L226)
- [atguigu_ai/api/templates/inspect.html:351-472](file://atguigu_ai/api/templates/inspect.html#L351-L472)

## 结论
本API参考文档梳理了REST与WebSocket接口、数据模型、错误处理、版本控制与安全建议，并提供了调试与测试方法。建议在生产环境中加强CORS限制、速率限制与监控告警，确保系统稳定与可运维性。

[本节为总结，不直接分析具体文件]

## 附录

### API端点一览

- GET /
  - 返回：健康状态、版本、Agent就绪
  - 示例路径：[端点定义:125-143](file://atguigu_ai/api/server.py#L125-L143)

- GET /health
  - 返回：同上
  - 示例路径：[端点定义:135-143](file://atguigu_ai/api/server.py#L135-L143)

- POST /api/messages
  - 请求：MessageRequest
  - 响应：MessageResponse 列表
  - 示例路径：[端点定义:145-195](file://atguigu_ai/api/server.py#L145-L195)

- GET /api/sessions/{session_id}
  - 响应：SessionInfo
  - 示例路径：[端点定义:197-226](file://atguigu_ai/api/server.py#L197-L226)

- POST /api/sessions/{session_id}/reset
  - 响应：{"status":"ok","message":"Session {session_id} reset"}
  - 示例路径：[端点定义:228-247](file://atguigu_ai/api/server.py#L228-L247)

- GET /api/domain
  - 响应：Domain字典
  - 示例路径：[端点定义:249-255](file://atguigu_ai/api/server.py#L249-L255)

- GET /api/flows
  - 响应：Flow列表
  - 示例路径：[端点定义:257-285](file://atguigu_ai/api/server.py#L257-L285)

- GET /api/tracker/{session_id}/full
  - 响应：完整Tracker状态
  - 示例路径：[端点定义:287-356](file://atguigu_ai/api/server.py#L287-L356)

- POST /webhooks/rest/webhook
  - 请求：{"sender"(可选)、"message"或"text"(必填)、"metadata"(可选)}
  - 响应：消息列表
  - 示例路径：[端点定义:92-129](file://atguigu_ai/channels/rest_channel.py#L92-L129)

- GET /inspect
  - 页面：WebSocket流、状态刷新、Flow图可视化
  - 示例路径：[调试页面:424-428](file://atguigu_ai/api/templates/inspect.html#L424-L428)

### WebSocket消息类型与事件

- 客户端发送
  - connect：{"type":"connect","session_id":"..."}
  - message：{"type":"message","message":"...","sender_id":"..."}
  - ping：{"type":"ping"}
- 服务器发送
  - connected：{"type":"connected","session_id":"..."}
  - bot_response：{"type":"bot_response","data":[...]}
  - error：{"type":"error","message":"..."}

章节来源
- [atguigu_ai/api/server.py:358-421](file://atguigu_ai/api/server.py#L358-L421)
- [atguigu_ai/api/templates/inspect.html:351-472](file://atguigu_ai/api/templates/inspect.html#L351-L472)

### 配置参考

- 示例端点配置（LLM、向量存储、数据库、Tracker、NLG）
  - 示例路径：[端点配置:1-29](file://ecs_demo/endpoints.yml#L1-L29)
- 示例Pipeline与策略配置
  - 示例路径：[配置文件:1-18](file://ecs_demo/config.yml#L1-L18)

章节来源
- [ecs_demo/endpoints.yml:1-29](file://ecs_demo/endpoints.yml#L1-L29)
- [ecs_demo/config.yml:1-18](file://ecs_demo/config.yml#L1-L18)