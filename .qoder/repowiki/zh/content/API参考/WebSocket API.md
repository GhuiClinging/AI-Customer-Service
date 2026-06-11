# WebSocket API

<cite>
**本文档引用的文件**
- [socketio_channel.py](file://atguigu_ai/channels/socketio_channel.py)
- [server.py](file://atguigu_ai/api/server.py)
- [base_channel.py](file://atguigu_ai/channels/base_channel.py)
- [constants.py](file://atguigu_ai/shared/constants.py)
- [inspect.html](file://atguigu_ai/api/templates/inspect.html)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概览](#架构概览)
5. [详细组件分析](#详细组件分析)
6. [消息格式规范](#消息格式规范)
7. [连接管理机制](#连接管理机制)
8. [实时消息流](#实时消息流)
9. [客户端示例](#客户端示例)
10. [安全考虑](#安全考虑)
11. [性能优化](#性能优化)
12. [故障排除指南](#故障排除指南)
13. [结论](#结论)

## 简介

本文件详细说明了基于FastAPI的WebSocket实时通信API，该API提供了实时消息传输、会话管理和错误处理功能。系统支持多种消息类型，包括连接建立、消息发送和心跳检测，并提供了完整的客户端连接示例和最佳实践指导。

## 项目结构

WebSocket API主要分布在以下模块中：

```mermaid
graph TB
subgraph "WebSocket API架构"
A[FastAPI应用] --> B[WebSocket端点]
A --> C[REST API端点]
B --> D[消息处理器]
C --> E[消息广播器]
D --> F[Agent处理]
E --> G[会话管理]
F --> H[响应生成器]
G --> I[连接池管理]
end
subgraph "通道层"
J[SocketIO通道] --> K[SocketIO输出通道]
L[基础通道] --> M[用户消息]
L --> N[机器人响应]
end
A -.-> J
A -.-> L
```

**图表来源**
- [server.py:358-422](file://atguigu_ai/api/server.py#L358-L422)
- [socketio_channel.py:62-208](file://atguigu_ai/channels/socketio_channel.py#L62-L208)

**章节来源**
- [server.py:98-121](file://atguigu_ai/api/server.py#L98-L121)
- [socketio_channel.py:105-208](file://atguigu_ai/channels/socketio_channel.py#L105-L208)

## 核心组件

### WebSocket服务器核心类

系统的核心是`AtguiguServer`类，它负责管理WebSocket连接、处理消息和广播响应：

```mermaid
classDiagram
class AtguiguServer {
+dict _ws_connections
+Agent agent
+FastAPI app
+__init__(agent, cors_origins, enable_inspect)
+_create_app() FastAPI
+_register_routes(app) void
+websocket_endpoint(websocket) void
+_add_ws_connection(session_id, ws) void
+_remove_ws_connection(session_id, ws) void
+_broadcast_to_session(session_id, message) void
+set_agent(agent) void
+run(host, port) void
}
class WebSocketEndpoint {
+connect_handler(sid, environ) bool
+disconnect_handler(sid) void
+session_request(sid, data) void
+handle_message(sid, data) void
+create_sio_server() AsyncServer
+register_handlers(sio, on_new_message) void
}
AtguiguServer --> WebSocketEndpoint : "管理"
```

**图表来源**
- [server.py:69-497](file://atguigu_ai/api/server.py#L69-L497)
- [socketio_channel.py:62-208](file://atguigu_ai/channels/socketio_channel.py#L62-L208)

### 消息处理模型

系统使用Pydantic模型来确保消息格式的正确性：

```mermaid
classDiagram
class UserMessage {
+str text
+str sender_id
+str input_channel
+str message_id
+float timestamp
+dict metadata
}
class MessageRequest {
+str sender
+str message
+dict metadata
}
class MessageResponse {
+str recipient_id
+str text
+list buttons
+str image
+dict custom
}
class SessionInfo {
+str session_id
+dict slots
+dict latest_message
+int events_count
}
UserMessage --> MessageRequest : "转换"
MessageResponse --> SessionInfo : "包含"
```

**图表来源**
- [base_channel.py:17-61](file://atguigu_ai/channels/base_channel.py#L17-L61)
- [server.py:37-67](file://atguigu_ai/api/server.py#L37-L67)

**章节来源**
- [server.py:69-497](file://atguigu_ai/api/server.py#L69-L497)
- [base_channel.py:17-211](file://atguigu_ai/channels/base_channel.py#L17-L211)

## 架构概览

WebSocket API采用分层架构设计，确保了良好的可扩展性和维护性：

```mermaid
sequenceDiagram
participant Client as 客户端
participant Server as WebSocket服务器
participant Agent as Agent处理器
participant Channel as 通道层
Client->>Server : 建立WebSocket连接
Server->>Client : 返回连接确认
Client->>Server : 发送消息
Server->>Agent : 处理消息
Agent->>Channel : 生成响应
Channel->>Server : 返回响应
Server->>Client : 发送bot_response
Client->>Server : 发送ping
Server->>Client : 返回pong
Note over Client,Server : 实时双向通信
```

**图表来源**
- [server.py:358-422](file://atguigu_ai/api/server.py#L358-L422)
- [socketio_channel.py:128-180](file://atguigu_ai/channels/socketio_channel.py#L128-L180)

## 详细组件分析

### WebSocket端点实现

WebSocket端点位于`/api/stream`路径，支持三种消息类型：

#### 连接建立流程

```mermaid
flowchart TD
Start([客户端连接]) --> ReceiveConnect["接收connect消息"]
ReceiveConnect --> ExtractSession["提取session_id"]
ExtractSession --> AddConnection["添加到连接池"]
AddConnection --> SendConnected["发送connected确认"]
SendConnected --> Ready([准备就绪])
Ready --> ReceiveMessage["接收message消息"]
ReceiveMessage --> ProcessMessage["处理消息"]
ProcessMessage --> SendResponse["发送bot_response"]
SendResponse --> Ready
Ready --> ReceivePing["接收ping消息"]
ReceivePing --> SendPong["发送pong确认"]
SendPong --> Ready
```

**图表来源**
- [server.py:375-413](file://atguigu_ai/api/server.py#L375-L413)

#### SocketIO通道实现

SocketIO通道提供了另一种实时通信方式，支持会话管理和房间管理：

```mermaid
classDiagram
class SocketIOChannel {
+str user_message_evt
+str bot_message_evt
+bool session_persistence
+str socketio_path
+AsyncServer sio
+__init__(user_message_evt, bot_message_evt, session_persistence, socketio_path)
+create_sio_server() AsyncServer
+register_handlers(sio, on_new_message) void
+create_app(on_new_message) ASGIApp
}
class SocketIOOutputChannel {
+AsyncServer sio
+str bot_message_evt
+__init__(sio, bot_message_evt)
+send_response(recipient_id, message) void
}
SocketIOChannel --> SocketIOOutputChannel : "创建"
```

**图表来源**
- [socketio_channel.py:62-208](file://atguigu_ai/channels/socketio_channel.py#L62-L208)

**章节来源**
- [socketio_channel.py:62-208](file://atguigu_ai/channels/socketio_channel.py#L62-L208)
- [server.py:358-422](file://atguigu_ai/api/server.py#L358-L422)

## 消息格式规范

### 支持的消息类型

系统支持以下三种消息类型：

#### connect消息格式

| 字段 | 类型 | 必需 | 描述 | 示例 |
|------|------|------|------|------|
| type | string | 是 | 消息类型，固定为"connect" | "connect" |
| session_id | string | 否 | 会话标识符，默认为"defaul" | "user_123" |
| metadata | object | 否 | 元数据对象 | {"source": "web"} |

#### message消息格式

| 字段 | 类型 | 必需 | 描述 | 示例 |
|------|------|------|------|------|
| type | string | 是 | 消息类型，固定为"message" | "message" |
| message | string | 是 | 用户发送的消息内容 | "你好" |
| text | string | 否 | 兼容字段，与message相同 | "你好" |
| sender_id | string | 否 | 发送者ID，默认使用会话ID | "user_123" |
| metadata | object | 否 | 元数据对象 | {"timestamp": 1640995200} |

#### ping消息格式

| 字段 | 类型 | 必需 | 描述 | 示例 |
|------|------|------|------|------|
| type | string | 是 | 消息类型，固定为"ping" | "ping" |

### 服务器响应格式

#### connected响应

```json
{
  "type": "connected",
  "session_id": "user_123"
}
```

#### bot_response响应

```json
{
  "type": "bot_response",
  "data": [
    {
      "text": "你好，有什么可以帮助你的吗？",
      "buttons": [
        {"text": "查询订单", "payload": "/order_status"},
        {"text": "联系客服", "payload": "/support"}
      ],
      "custom": {
        "intent": "greeting",
        "confidence": 0.95
      }
    }
  ]
}
```

#### error响应

```json
{
  "type": "error",
  "message": "Agent not ready"
}
```

**章节来源**
- [server.py:375-413](file://atguigu_ai/api/server.py#L375-L413)

## 连接管理机制

### 会话ID管理

系统使用字典结构管理WebSocket连接：

```mermaid
graph LR
subgraph "连接池结构"
A[_ws_connections: dict] --> B[session_id: str]
B --> C[WebSocket列表: List[WebSocket]]
C --> D[WebSocket实例1]
C --> E[WebSocket实例2]
C --> F[WebSocket实例N]
end
subgraph "操作流程"
G[添加连接] --> H[_add_ws_connection]
H --> I[检查session_id存在]
I --> |不存在| J[创建新列表]
I --> |存在| K[追加到现有列表]
L[移除连接] --> M[_remove_ws_connection]
M --> N[检查session_id]
N --> O[从列表移除]
O --> P[清理空列表]
end
```

**图表来源**
- [server.py:92-94](file://atguigu_ai/api/server.py#L92-L94)
- [server.py:430-442](file://atguigu_ai/api/server.py#L430-L442)

### 多连接处理

系统支持同一会话的多个并发连接：

1. **连接池管理**：每个会话ID对应一个WebSocket连接列表
2. **广播机制**：向会话内的所有连接发送消息
3. **连接清理**：自动移除断开的连接
4. **会话隔离**：确保不同会话间的连接相互独立

**章节来源**
- [server.py:444-462](file://atguigu_ai/api/server.py#L444-L462)

## 实时消息流

### 消息处理流程

```mermaid
sequenceDiagram
participant Client as 客户端
participant WS as WebSocket服务器
participant Agent as Agent处理器
participant DB as 数据存储
Client->>WS : message类型消息
WS->>WS : 解析JSON数据
WS->>Agent : 调用handle_message
Agent->>DB : 查询相关信息
DB-->>Agent : 返回数据
Agent->>Agent : 处理业务逻辑
Agent->>WS : 返回响应对象
WS->>Client : 发送bot_response
WS->>Client : 广播到会话其他连接
Note over Client,WS : 实时双向通信
```

**图表来源**
- [server.py:383-410](file://atguigu_ai/api/server.py#L383-L410)

### 错误处理机制

系统实现了多层次的错误处理：

```mermaid
flowchart TD
Start([消息接收]) --> ParseJSON["解析JSON"]
ParseJSON --> TypeCheck{"检查消息类型"}
TypeCheck --> |connect| HandleConnect["处理连接"]
TypeCheck --> |message| HandleMessage["处理消息"]
TypeCheck --> |ping| HandlePing["处理心跳"]
TypeCheck --> |其他| HandleError["返回错误"]
HandleMessage --> AgentCheck{"Agent是否就绪"}
AgentCheck --> |否| SendAgentError["发送Agent未就绪错误"]
AgentCheck --> |是| ProcessAgent["调用Agent处理"]
ProcessAgent --> AgentSuccess{"处理成功"}
AgentSuccess --> |是| SendResponse["发送响应"]
AgentSuccess --> |否| SendProcessingError["发送处理错误"]
HandleConnect --> AddToPool["添加到连接池"]
AddToPool --> SendConnected["发送连接确认"]
HandlePing --> SendPong["发送心跳确认"]
SendAgentError --> End([结束])
SendProcessingError --> End
SendResponse --> End
SendConnected --> End
SendPong --> End
HandleError --> End
```

**图表来源**
- [server.py:375-421](file://atguigu_ai/api/server.py#L375-L421)

**章节来源**
- [server.py:383-421](file://atguigu_ai/api/server.py#L383-L421)

## 客户端示例

### JavaScript客户端实现

以下是一个完整的JavaScript客户端示例：

```javascript
// WebSocket客户端连接
class WebSocketClient {
    constructor(baseUrl = 'ws://localhost:5005') {
        this.baseUrl = baseUrl;
        this.ws = null;
        this.sessionId = null;
        this.reconnectAttempts = 0;
        this.maxReconnectAttempts = 5;
    }
    
    connect(sessionId = 'default') {
        this.sessionId = sessionId;
        const url = `${this.baseUrl}/api/stream`;
        this.ws = new WebSocket(url);
        
        this.ws.onopen = () => {
            console.log('WebSocket连接已建立');
            this.reconnectAttempts = 0;
            this.sendConnectMessage(sessionId);
        };
        
        this.ws.onmessage = (event) => {
            const message = JSON.parse(event.data);
            this.handleMessage(message);
        };
        
        this.ws.onclose = () => {
            console.log('WebSocket连接已关闭');
            this.handleReconnect();
        };
        
        this.ws.onerror = (error) => {
            console.error('WebSocket错误:', error);
        };
    }
    
    sendConnectMessage(sessionId) {
        const connectMessage = {
            type: 'connect',
            session_id: sessionId
        };
        this.ws.send(JSON.stringify(connectMessage));
    }
    
    sendMessage(text, senderId = null) {
        const message = {
            type: 'message',
            message: text,
            sender_id: senderId || this.sessionId
        };
        this.ws.send(JSON.stringify(message));
    }
    
    sendPing() {
        const pingMessage = { type: 'ping' };
        this.ws.send(JSON.stringify(pingMessage));
    }
    
    handleMessage(message) {
        switch (message.type) {
            case 'connected':
                this.handleConnected(message);
                break;
            case 'bot_response':
                this.handleBotResponse(message.data);
                break;
            case 'error':
                this.handleError(message.message);
                break;
            case 'pong':
                this.handlePong();
                break;
        }
    }
    
    handleConnected(message) {
        console.log('连接确认:', message.session_id);
    }
    
    handleBotResponse(messages) {
        messages.forEach(msg => {
            console.log('机器人响应:', msg.text);
            this.displayMessage(msg);
        });
    }
    
    handleError(errorMessage) {
        console.error('服务器错误:', errorMessage);
    }
    
    handlePong() {
        console.log('收到心跳确认');
    }
    
    handleReconnect() {
        if (this.reconnectAttempts < this.maxReconnectAttempts) {
            this.reconnectAttempts++;
            const delay = Math.pow(2, this.reconnectAttempts) * 1000;
            console.log(`第${this.reconnectAttempts}次重连，延迟${delay}ms`);
            
            setTimeout(() => {
                this.connect(this.sessionId);
            }, delay);
        }
    }
    
    displayMessage(message) {
        // 在UI中显示消息
        const chatBox = document.getElementById('chat-box');
        const messageElement = document.createElement('div');
        messageElement.className = 'message bot';
        messageElement.textContent = message.text;
        chatBox.appendChild(messageElement);
        chatBox.scrollTop = chatBox.scrollHeight;
    }
}

// 使用示例
const client = new WebSocketClient('ws://localhost:5005');
client.connect('user_123');

// 发送消息
setTimeout(() => {
    client.sendMessage('你好，有什么可以帮助你的吗？');
}, 1000);

// 发送心跳
setInterval(() => {
    client.sendPing();
}, 30000);
```

### Python客户端实现

```python
import asyncio
import websockets
import json
import uuid

class WebSocketClient:
    def __init__(self, uri='ws://localhost:5005/api/stream'):
        self.uri = uri
        self.session_id = None
        self.websocket = None
        
    async def connect(self, session_id='default'):
        """建立WebSocket连接"""
        self.websocket = await websockets.connect(self.uri)
        self.session_id = session_id
        
        # 发送连接消息
        connect_message = {
            'type': 'connect',
            'session_id': session_id
        }
        await self.websocket.send(json.dumps(connect_message))
        
        print(f"已连接到 {self.uri}")
        
        # 启动消息接收循环
        await self.receive_messages()
        
    async def receive_messages(self):
        """接收服务器消息"""
        try:
            async for message in self.websocket:
                data = json.loads(message)
                await self.handle_message(data)
        except websockets.exceptions.ConnectionClosed:
            print("连接已关闭")
            await self.handle_reconnect()
            
    async def handle_message(self, message):
        """处理接收到的消息"""
        if message['type'] == 'connected':
            await self.handle_connected(message)
        elif message['type'] == 'bot_response':
            await self.handle_bot_response(message['data'])
        elif message['type'] == 'error':
            await self.handle_error(message['message'])
        elif message['type'] == 'pong':
            await self.handle_pong()
            
    async def handle_connected(self, message):
        """处理连接确认"""
        print(f"连接已确认，会话ID: {message['session_id']}")
        
    async def handle_bot_response(self, messages):
        """处理机器人响应"""
        for msg in messages:
            print(f"机器人: {msg['text']}")
            await self.display_message(msg)
            
    async def handle_error(self, error_message):
        """处理错误消息"""
        print(f"服务器错误: {error_message}")
        
    async def handle_pong(self):
        """处理心跳确认"""
        print("收到心跳确认")
        
    async def send_message(self, text, sender_id=None):
        """发送用户消息"""
        message = {
            'type': 'message',
            'message': text,
            'sender_id': sender_id or self.session_id
        }
        await self.websocket.send(json.dumps(message))
        
    async def send_ping(self):
        """发送心跳消息"""
        ping_message = {'type': 'ping'}
        await self.websocket.send(json.dumps(ping_message))
        
    async def handle_reconnect(self):
        """处理重连逻辑"""
        print("尝试重连...")
        # 实现指数退避重连策略
        await asyncio.sleep(2)
        await self.connect(self.session_id)
        
    async def display_message(self, message):
        """在UI中显示消息"""
        # 实现消息显示逻辑
        pass
        
    async def close(self):
        """关闭连接"""
        if self.websocket:
            await self.websocket.close()

# 使用示例
async def main():
    client = WebSocketClient()
    await client.connect('user_123')
    
    # 发送消息
    await asyncio.sleep(1)
    await client.send_message('你好，有什么可以帮助你的吗？')
    
    # 发送心跳
    while True:
        await asyncio.sleep(30)
        await client.send_ping()

# 运行客户端
# asyncio.run(main())
```

**章节来源**
- [inspect.html:352-377](file://atguigu_ai/api/templates/inspect.html#L352-L377)

## 安全考虑

### CORS配置

系统默认允许所有来源的跨域请求，生产环境中应限制到特定域名：

```python
# 生产环境建议的CORS配置
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://yourdomain.com"],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE", "OPTIONS"],
    allow_headers=["*"],
    expose_headers=["*"]
)
```

### 认证和授权

当前实现未包含认证机制，建议在生产环境中添加：

```python
# JWT令牌验证示例
def verify_token(token: str) -> bool:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=['HS256'])
        return True
    except jwt.ExpiredSignatureError:
        return False
    except jwt.InvalidTokenError:
        return False

# 在WebSocket连接时验证
async def websocket_endpoint(websocket: WebSocket):
    # 从查询参数获取token
    token = websocket.query_params.get('token')
    if not verify_token(token):
        await websocket.close(code=1002)  # 协议错误
        return
```

### 输入验证

系统对所有传入消息进行严格验证：

```mermaid
flowchart TD
ReceiveMessage["接收消息"] --> ValidateType["验证type字段"]
ValidateType --> |有效| ValidateRequired["验证必需字段"]
ValidateType --> |无效| RejectMessage["拒绝消息"]
ValidateRequired --> |message类型| ValidateMessage["验证message字段"]
ValidateRequired --> |connect类型| ValidateSession["验证session_id字段"]
ValidateRequired --> |ping类型| AcceptMessage["接受消息"]
ValidateMessage --> |有效| ProcessMessage["处理消息"]
ValidateMessage --> |无效| RejectMessage
ValidateSession --> |有效| ProcessConnect["处理连接"]
ValidateSession --> |无效| RejectMessage
ProcessMessage --> SendResponse["发送响应"]
ProcessConnect --> SendConnected["发送连接确认"]
RejectMessage --> SendError["发送错误"]
```

**图表来源**
- [server.py:375-410](file://atguigu_ai/api/server.py#L375-L410)

## 性能优化

### 连接池优化

```python
# 使用弱引用避免内存泄漏
import weakref

class OptimizedWebSocketServer:
    def __init__(self):
        self._ws_connections = weakref.WeakValueDictionary()
        
    def _add_ws_connection(self, session_id: str, ws: WebSocket) -> None:
        if session_id not in self._ws_connections:
            self._ws_connections[session_id] = []
        self._ws_connections[session_id].append(ws)
        
    def _broadcast_to_session(self, session_id: str, message: Dict[str, Any]) -> None:
        connections = self._ws_connections.get(session_id, [])
        # 使用异步批量发送
        tasks = [conn.send_json(message) for conn in connections]
        asyncio.gather(*tasks, return_exceptions=True)
```

### 心跳机制

```python
# 实现智能心跳检测
class HeartbeatManager:
    def __init__(self, timeout: int = 60):
        self.timeout = timeout
        self.last_heartbeat = {}
        
    async def send_heartbeat(self, websocket: WebSocket, session_id: str):
        while True:
            await asyncio.sleep(self.timeout / 2)
            try:
                await websocket.send_json({'type': 'ping'})
                # 检查是否有响应
                if time.time() - self.last_heartbeat.get(session_id, 0) > self.timeout:
                    await websocket.close()
            except:
                await websocket.close()
                break
                
    def update_heartbeat(self, session_id: str):
        self.last_heartbeat[session_id] = time.time()
```

### 内存管理

```python
# 实现连接超时清理
class ConnectionManager:
    def __init__(self, max_idle_time: int = 300):
        self.max_idle_time = max_idle_time
        self.connection_info = {}
        
    def cleanup_expired_connections(self):
        current_time = time.time()
        expired_sessions = [
            sid for sid, info in self.connection_info.items()
            if current_time - info['last_activity'] > self.max_idle_time
        ]
        
        for sid in expired_sessions:
            self.remove_session(sid)
```

## 故障排除指南

### 常见问题诊断

#### 连接失败

**症状**：客户端无法连接到WebSocket服务器

**可能原因**：
1. 服务器未启动或端口被占用
2. CORS配置不正确
3. 网络防火墙阻止连接

**解决方案**：
```bash
# 检查服务器状态
curl -I http://localhost:5005/

# 检查端口占用
netstat -tulpn | grep 5005

# 测试CORS配置
curl -H "Origin: http://localhost:3000" \
     -H "Access-Control-Request-Method: GET" \
     -H "Access-Control-Request-Headers: Content-Type" \
     -X OPTIONS \
     http://localhost:5005/api/stream
```

#### 消息丢失

**症状**：客户端发送的消息没有得到响应

**可能原因**：
1. Agent未正确初始化
2. 会话ID不匹配
3. 连接池清理导致连接失效

**解决方案**：
```python
# 实现消息确认机制
class MessageTracker:
    def __init__(self):
        self.pending_messages = {}
        self.message_counter = 0
        
    def send_with_ack(self, websocket, message_data):
        self.message_counter += 1
        message_id = f"msg_{self.message_counter}"
        
        message = {
            'type': 'message',
            'message_id': message_id,
            'message': message_data
        }
        
        self.pending_messages[message_id] = {
            'timestamp': time.time(),
            'callback': self.handle_ack
        }
        
        websocket.send_json(message)
        
    def handle_ack(self, message_id):
        if message_id in self.pending_messages:
            del self.pending_messages[message_id]
```

#### 性能问题

**症状**：大量连接导致服务器响应缓慢

**诊断方法**：
```python
# 监控连接数量
def monitor_connections():
    total_connections = sum(len(conns) for conns in _ws_connections.values())
    print(f"总连接数: {total_connections}")
    
    for session_id, connections in _ws_connections.items():
        if len(connections) > 1:
            print(f"会话 {session_id} 有 {len(connections)} 个连接")

# 实现连接限制
class ConnectionLimiter:
    def __init__(self, max_connections_per_session: int = 10):
        self.max_connections_per_session = max_connections_per_session
        
    def can_accept_connection(self, session_id: str) -> bool:
        current_count = len(_ws_connections.get(session_id, []))
        return current_count < self.max_connections_per_session
```

**章节来源**
- [server.py:415-421](file://atguigu_ai/api/server.py#L415-L421)

## 结论

WebSocket实时通信API提供了完整的实时消息传输解决方案，具有以下特点：

### 主要优势

1. **实时性**：支持双向实时通信，毫秒级响应延迟
2. **可靠性**：内置错误处理和重连机制
3. **可扩展性**：支持多会话并发处理
4. **易用性**：简洁的消息格式和标准的WebSocket协议

### 技术特性

- 支持三种核心消息类型：connect、message、ping
- 完整的会话管理机制
- 多连接处理能力
- 标准化的错误处理
- 可配置的心跳检测

### 最佳实践

1. **生产环境部署**：配置适当的CORS、认证和安全措施
2. **性能监控**：实施连接池监控和资源使用统计
3. **错误处理**：实现完善的异常捕获和恢复机制
4. **客户端设计**：采用指数退避重连策略
5. **消息确认**：实现消息确认和重发机制

该API为构建实时聊天应用、在线客服系统和其他需要实时通信的场景提供了坚实的技术基础。