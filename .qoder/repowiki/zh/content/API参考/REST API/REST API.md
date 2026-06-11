# REST API

<cite>
**本文档引用的文件**
- [server.py](file://atguigu_ai/api/server.py)
- [rest_channel.py](file://atguigu_ai/channels/rest_channel.py)
- [base_channel.py](file://atguigu_ai/channels/base_channel.py)
- [agent.py](file://atguigu_ai/agent/agent.py)
- [constants.py](file://atguigu_ai/shared/constants.py)
- [config.py](file://atguigu_ai/shared/config.py)
- [exceptions.py](file://atguigu_ai/shared/exceptions.py)
- [__init__.py](file://atguigu_ai/__init__.py)
- [endpoints.yml](file://ecs_demo/endpoints.yml)
- [config.yml](file://ecs_demo/config.yml)
- [setup.py](file://setup.py)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件为“LLM客服系统”的REST API完整文档，覆盖以下端点：
- GET /health
- POST /api/messages
- GET /api/sessions/{session_id}
- POST /api/sessions/{session_id}/reset
- GET /api/domain
- GET /api/flows
- GET /api/tracker/{session_id}/full

同时说明：
- HTTP方法、URL模式、请求参数、响应格式与状态码
- 请求/响应示例（成功与错误）
- 认证机制与CORS配置
- 数据模型定义（Pydantic模型）
- 最佳实践与常见错误处理

## 项目结构
该系统采用FastAPI作为Web服务层，Agent为核心业务编排器，通道（Channels）负责消息输入输出抽象。API路由集中在API服务器模块中，WebSocket用于实时消息流。

```mermaid
graph TB
subgraph "Web服务层"
FastAPI["FastAPI应用<br/>路由注册"]
CORS["CORS中间件"]
end
subgraph "业务层"
Agent["Agent<br/>消息处理/策略/Flow"]
Tracker["Tracker<br/>会话状态"]
Domain["Domain<br/>领域定义"]
Flows["Flows<br/>流程定义"]
end
subgraph "通道层"
REST["REST通道<br/>/api/messages"]
WS["WebSocket通道<br/>/api/stream"]
end
FastAPI --> Agent
FastAPI --> CORS
REST --> Agent
WS --> Agent
Agent --> Tracker
Agent --> Domain
Agent --> Flows
```

图表来源
- [server.py:98-121](file://atguigu_ai/api/server.py#L98-L121)
- [agent.py:130-200](file://atguigu_ai/agent/agent.py#L130-L200)
- [rest_channel.py:53-131](file://atguigu_ai/channels/rest_channel.py#L53-L131)

章节来源
- [server.py:98-121](file://atguigu_ai/api/server.py#L98-L121)
- [agent.py:130-200](file://atguigu_ai/agent/agent.py#L130-L200)

## 核心组件
- FastAPI应用与路由：提供REST端点与WebSocket端点，内置CORS支持。
- Agent：负责消息处理、策略执行、Flow管理、Tracker读写。
- 通道抽象：InputChannel/OutputChannel，REST通道与WebSocket通道分别实现。
- Pydantic模型：MessageRequest、MessageResponse、SessionInfo、HealthResponse。

章节来源
- [server.py:37-67](file://atguigu_ai/api/server.py#L37-L67)
- [base_channel.py:17-61](file://atguigu_ai/channels/base_channel.py#L17-L61)
- [rest_channel.py:53-131](file://atguigu_ai/channels/rest_channel.py#L53-L131)

## 架构总览
下图展示API请求从客户端到Agent再到各子系统的调用序列。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant API as "FastAPI路由"
participant Agent as "Agent"
participant Tracker as "Tracker"
participant Domain as "Domain"
participant Flows as "Flows"
Client->>API : "POST /api/messages"
API->>Agent : "handle_message(text, sender_id, metadata)"
Agent->>Tracker : "读取/更新会话状态"
Agent->>Domain : "校验/匹配意图"
Agent->>Flows : "执行Flow步骤"
Agent-->>API : "MessageResponse列表"
API-->>Client : "200 + JSON响应"
```

图表来源
- [server.py:145-195](file://atguigu_ai/api/server.py#L145-L195)
- [agent.py:130-200](file://atguigu_ai/agent/agent.py#L130-L200)

## 详细组件分析

### 端点：GET /health
- 方法：GET
- URL：/health
- 功能：健康检查，返回服务状态、版本与Agent就绪状态
- 响应模型：HealthResponse
- 状态码：
  - 200：服务正常
  - 503：Agent未就绪（内部错误）

响应示例（成功）
{
  "status": "ok",
  "version": "0.1.0",
  "agent_ready": true
}

章节来源
- [server.py:135-143](file://atguigu_ai/api/server.py#L135-L143)
- [__init__.py](file://atguigu_ai/__init__.py#L21)

### 端点：POST /api/messages
- 方法：POST
- URL：/api/messages
- 请求体：MessageRequest
  - 字段：
    - sender: 字符串，默认"user"
    - message: 字符串（必填）
    - metadata: 字典（可选）
- 响应：List[MessageResponse]
  - 字段：
    - recipient_id: 字符串
    - text: 字符串（可选）
    - buttons: 按钮数组（可选）
    - image: 图片URL（可选）
    - custom: 自定义数据（可选）
- 状态码：
  - 200：成功
  - 400：请求参数缺失或无效
  - 500：内部错误
  - 503：Agent未就绪

请求示例
{
  "sender": "user123",
  "message": "如何查询订单状态？",
  "metadata": {
    "channel": "web",
    "userId": "user123"
  }
}

响应示例（成功）
[
  {
    "recipient_id": "user123",
    "text": "请提供您的订单号，我将为您查询。",
    "buttons": [],
    "image": null,
    "custom": null
  }
]

章节来源
- [server.py:145-195](file://atguigu_ai/api/server.py#L145-L195)
- [base_channel.py:17-61](file://atguigu_ai/channels/base_channel.py#L17-L61)

### 端点：GET /api/sessions/{session_id}
- 方法：GET
- URL：/api/sessions/{session_id}
- 路径参数：
  - session_id: 会话ID（字符串）
- 响应模型：SessionInfo
  - 字段：
    - session_id: 字符串
    - slots: 槽位字典
    - latest_message: 最新消息（可选）
    - events_count: 对话轮次计数
- 状态码：
  - 200：成功
  - 404：会话不存在
  - 500：内部错误
  - 503：Agent未就绪

章节来源
- [server.py:197-226](file://atguigu_ai/api/server.py#L197-L226)

### 端点：POST /api/sessions/{session_id}/reset
- 方法：POST
- URL：/api/sessions/{session_id}/reset
- 路径参数：
  - session_id: 会话ID（字符串）
- 响应：
  - {"status": "ok", "message": "Session {session_id} reset"}
- 状态码：
  - 200：成功
  - 500：内部错误
  - 503：Agent未就绪

章节来源
- [server.py:228-247](file://atguigu_ai/api/server.py#L228-L247)

### 端点：GET /api/domain
- 方法：GET
- URL：/api/domain
- 功能：获取Domain配置（字典形式）
- 响应：Domain配置字典
- 状态码：
  - 200：成功
  - 503：Agent未就绪

章节来源
- [server.py:249-255](file://atguigu_ai/api/server.py#L249-L255)

### 端点：GET /api/flows
- 方法：GET
- URL：/api/flows
- 功能：获取所有Flow定义（含步骤信息）
- 响应：Flow定义数组
  - 每个Flow包含：
    - id: 流程ID
    - description: 描述
    - steps: 步骤数组，每步包含：
      - id、action、next、collect、set_slots、step_type
- 状态码：
  - 200：成功
  - 503：Agent未就绪

章节来源
- [server.py:257-285](file://atguigu_ai/api/server.py#L257-L285)

### 端点：GET /api/tracker/{session_id}/full
- 方法：GET
- URL：/api/tracker/{session_id}/full
- 功能：获取完整Tracker状态（slots、events、flow_stack、flow_history、active_flow、latest_action、latest_message）
- 响应：完整Tracker状态对象
- 状态码：
  - 200：成功
  - 404：会话不存在
  - 500：内部错误
  - 503：Agent未就绪

章节来源
- [server.py:287-356](file://atguigu_ai/api/server.py#L287-L356)

### WebSocket端点：/api/stream
- 方法：WebSocket
- URL：/api/stream
- 支持消息类型：
  - connect：建立连接并绑定session_id
  - message：发送消息（text/message字段）
  - ping：心跳
- 响应：
  - connected：确认连接
  - bot_response：Bot响应消息
  - error：错误信息

章节来源
- [server.py:358-421](file://atguigu_ai/api/server.py#L358-L421)

## 依赖关系分析

```mermaid
classDiagram
class MessageRequest {
+string sender
+string message
+Dict metadata
}
class MessageResponse {
+string recipient_id
+string text
+List buttons
+string image
+Dict custom
}
class SessionInfo {
+string session_id
+Dict slots
+Dict latest_message
+int events_count
}
class HealthResponse {
+string status
+string version
+bool agent_ready
}
class AtguiguServer {
+FastAPI app
+Agent agent
+create_app()
+run(host, port)
}
class Agent {
+handle_message(...)
+get_tracker(session_id)
+reset_tracker(session_id)
+domain
+flows
}
class InputChannel
class OutputChannel
class RestOutputChannel
class RestChannel
AtguiguServer --> Agent : "持有"
AtguiguServer --> InputChannel : "注册路由"
AtguiguServer --> OutputChannel : "广播消息"
RestChannel --> InputChannel : "实现"
RestOutputChannel --> OutputChannel : "实现"
Agent --> InputChannel : "使用"
Agent --> OutputChannel : "使用"
```

图表来源
- [server.py:37-67](file://atguigu_ai/api/server.py#L37-L67)
- [server.py:69-121](file://atguigu_ai/api/server.py#L69-L121)
- [agent.py:130-200](file://atguigu_ai/agent/agent.py#L130-L200)
- [rest_channel.py:27-51](file://atguigu_ai/channels/rest_channel.py#L27-L51)
- [rest_channel.py:53-131](file://atguigu_ai/channels/rest_channel.py#L53-L131)
- [base_channel.py:63-134](file://atguigu_ai/channels/base_channel.py#L63-L134)

## 性能考虑
- 异步处理：API与Agent均采用异步设计，提升并发吞吐。
- CORS：默认允许所有源、方法与头部，生产环境建议限制允许源。
- 会话状态：Tracker支持多种存储（JSON/MySQL/Memory），可根据需求选择持久化方案。
- LLM调用：通过配置文件与端点配置管理LLM参数（温度、最大tokens、超时等），避免硬编码。

章节来源
- [server.py:108-115](file://atguigu_ai/api/server.py#L108-L115)
- [config.py:66-124](file://atguigu_ai/shared/config.py#L66-L124)
- [config.py:160-197](file://atguigu_ai/shared/config.py#L160-L197)

## 故障排查指南
- 404 会话不存在：检查session_id是否正确，或先调用会话重置端点。
- 500 内部错误：查看服务日志，确认Agent、Tracker、LLM连接状态。
- 503 Agent未就绪：确认Agent已正确初始化并注入到服务器。
- CORS跨域问题：检查CORS配置，确保前端域名在允许列表内。
- WebSocket连接失败：确认消息类型与字段（connect/session_id/message/text）正确。

章节来源
- [server.py:155-195](file://atguigu_ai/api/server.py#L155-L195)
- [server.py:210-226](file://atguigu_ai/api/server.py#L210-L226)
- [server.py:293-356](file://atguigu_ai/api/server.py#L293-L356)
- [exceptions.py:12-31](file://atguigu_ai/shared/exceptions.py#L12-L31)

## 结论
本REST API围绕FastAPI与Agent构建，提供会话管理、消息处理、Domain与Flow查询、Tracker全量状态查询等能力，并通过WebSocket提供实时消息流。通过Pydantic模型保证数据结构一致性，CORS中间件支持跨域访问。建议在生产环境中收紧CORS策略、配置持久化Tracker与合适的LLM参数，并结合日志与监控进行持续优化。

## 附录

### 认证机制
- 本项目未实现专用认证中间件，CORS默认允许无凭证访问。若需认证，请在应用层添加认证中间件或在网关层统一鉴权。

章节来源
- [server.py:108-115](file://atguigu_ai/api/server.py#L108-L115)

### CORS配置
- 允许源：默认为["*"]
- 允许方法与头部：["*"]
- 凭证：允许

章节来源
- [server.py:108-115](file://atguigu_ai/api/server.py#L108-L115)

### 数据模型定义

- MessageRequest
  - sender: 字符串，默认"user"
  - message: 字符串（必填）
  - metadata: 字典（可选）

- MessageResponse
  - recipient_id: 字符串
  - text: 字符串（可选）
  - buttons: 按钮数组（可选）
  - image: 图片URL（可选）
  - custom: 自定义数据（可选）

- SessionInfo
  - session_id: 字符串
  - slots: 槽位字典
  - latest_message: 最新消息（可选）
  - events_count: 对话轮次计数

- HealthResponse
  - status: 字符串
  - version: 字符串
  - agent_ready: 布尔值

章节来源
- [server.py:37-67](file://atguigu_ai/api/server.py#L37-L67)

### 配置文件参考
- 端点配置（endpoints.yml）：定义LLM模型、向量存储、数据库、Tracker存储、NLG等。
- Demo配置（config.yml）：定义Pipeline与策略，引用端点配置中的模型。

章节来源
- [endpoints.yml:1-29](file://ecs_demo/endpoints.yml#L1-L29)
- [config.yml:1-18](file://ecs_demo/config.yml#L1-L18)

### 安装与运行
- 使用pip安装（开发模式）：pip install -e .
- CLI命令：atguigu run（启动服务）、atguigu init（初始化项目）、atguigu train（训练模型）、atguigu inspect（交互式测试）

章节来源
- [setup.py:40-75](file://setup.py#L40-L75)