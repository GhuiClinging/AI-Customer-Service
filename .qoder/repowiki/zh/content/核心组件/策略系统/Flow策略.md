# Flow策略

<cite>
**本文引用的文件**
- [flow_policy.py](file://atguigu_ai/policies/flow_policy.py)
- [flow.py](file://atguigu_ai/dialogue_understanding/flow/flow.py)
- [flow_executor.py](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py)
- [flow_loader.py](file://atguigu_ai/dialogue_understanding/flow/flow_loader.py)
- [base_policy.py](file://atguigu_ai/policies/base_policy.py)
- [policy_ensemble.py](file://atguigu_ai/policies/policy_ensemble.py)
- [tracker.py](file://atguigu_ai/core/tracker.py)
- [flow_order.yml](file://ecs_demo/data/flows/flow_order.yml)
- [flow_logistics.yml](file://ecs_demo/data/flows/flow_logistics.yml)
- [flow_postsale.yml](file://ecs_demo/data/flows/flow_postsale.yml)
- [config.yml](file://ecs_demo/config.yml)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件系统化阐述Flow策略的设计与实现，重点解释其工作原理、决策逻辑、状态转换规则，以及与对话系统其他模块的协作方式。Flow策略基于Flow定义驱动对话流程，负责在对话栈存在活动Flow时，依据步骤类型与槽位状态生成下一步动作预测，并在流程完成后进行必要的槽位清理与状态回退。

## 项目结构
围绕Flow策略的关键代码分布在以下模块：
- 策略层：Flow策略与策略基类、策略集成器
- Flow定义与执行：Flow数据结构、Flow执行器、Flow加载器
- 对话状态：对话追踪器与对话栈帧
- 示例与配置：电商Demo中的Flow定义与策略配置

```mermaid
graph TB
subgraph "策略层"
FP["Flow策略<br/>flow_policy.py"]
BP["策略基类<br/>base_policy.py"]
PE["策略集成器<br/>policy_ensemble.py"]
end
subgraph "Flow定义与执行"
F["Flow数据结构<br/>flow.py"]
FE["Flow执行器<br/>flow_executor.py"]
FL["Flow加载器<br/>flow_loader.py"]
end
subgraph "对话状态"
TR["对话追踪器<br/>tracker.py"]
end
subgraph "示例与配置"
FO["订单Flow示例<br/>flow_order.yml"]
FLG["物流Flow示例<br/>flow_logistics.yml"]
FPS["售后Flow示例<br/>flow_postsale.yml"]
CFG["策略配置<br/>config.yml"]
end
FP --> FE
FP --> F
FP --> TR
PE --> FP
FE --> F
FL --> F
FO --> FL
FLG --> FL
FPS --> FL
CFG --> PE
```

图表来源
- [flow_policy.py:38-68](file://atguigu_ai/policies/flow_policy.py#L38-L68)
- [flow_executor.py:43-68](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L43-L68)
- [flow.py:175-320](file://atguigu_ai/dialogue_understanding/flow/flow.py#L175-L320)
- [flow_loader.py:21-100](file://atguigu_ai/dialogue_understanding/flow/flow_loader.py#L21-L100)
- [policy_ensemble.py:37-67](file://atguigu_ai/policies/policy_ensemble.py#L37-L67)
- [tracker.py:132-200](file://atguigu_ai/core/tracker.py#L132-L200)
- [flow_order.yml:1-130](file://ecs_demo/data/flows/flow_order.yml#L1-L130)
- [flow_logistics.yml:1-29](file://ecs_demo/data/flows/flow_logistics.yml#L1-L29)
- [flow_postsale.yml:1-28](file://ecs_demo/data/flows/flow_postsale.yml#L1-L28)
- [config.yml:12-17](file://ecs_demo/config.yml#L12-L17)

章节来源
- [flow_policy.py:38-68](file://atguigu_ai/policies/flow_policy.py#L38-L68)
- [flow_executor.py:43-68](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L43-L68)
- [flow.py:175-320](file://atguigu_ai/dialogue_understanding/flow/flow.py#L175-L320)
- [flow_loader.py:21-100](file://atguigu_ai/dialogue_understanding/flow/flow_loader.py#L21-L100)
- [policy_ensemble.py:37-67](file://atguigu_ai/policies/policy_ensemble.py#L37-L67)
- [tracker.py:132-200](file://atguigu_ai/core/tracker.py#L132-L200)
- [flow_order.yml:1-130](file://ecs_demo/data/flows/flow_order.yml#L1-L130)
- [flow_logistics.yml:1-29](file://ecs_demo/data/flows/flow_logistics.yml#L1-L29)
- [flow_postsale.yml:1-28](file://ecs_demo/data/flows/flow_postsale.yml#L1-L28)
- [config.yml:12-17](file://ecs_demo/config.yml#L12-L17)

## 核心组件
- Flow策略（FlowPolicy）：基于Flow定义执行对话流程，优先级最高，仅在存在活动Flow时进行预测。
- Flow执行器（FlowExecutor）：负责解析当前步骤、执行步骤类型逻辑、推进流程、生成执行结果。
- Flow数据结构（Flow/FlowStep/FlowsList）：定义步骤类型、步骤属性、Flow集合管理。
- Flow加载器（FlowLoader）：从YAML文件加载Flow定义，支持单文件与目录批量加载。
- 策略基类（Policy）与策略集成器（PolicyEnsemble）：提供统一的策略接口、优先级排序与预测选择逻辑。
- 对话追踪器（DialogueStateTracker）：维护槽位、对话历史与对话栈，提供active_flow等状态查询。

章节来源
- [flow_policy.py:26-36](file://atguigu_ai/policies/flow_policy.py#L26-L36)
- [flow_executor.py:24-41](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L24-L41)
- [flow.py:15-24](file://atguigu_ai/dialogue_understanding/flow/flow.py#L15-L24)
- [flow_loader.py:21-100](file://atguigu_ai/dialogue_understanding/flow/flow_loader.py#L21-L100)
- [base_policy.py:20-30](file://atguigu_ai/policies/base_policy.py#L20-L30)
- [policy_ensemble.py:25-35](file://atguigu_ai/policies/policy_ensemble.py#L25-L35)
- [tracker.py:132-200](file://atguigu_ai/core/tracker.py#L132-L200)

## 架构总览
Flow策略在策略集成器中以最高优先级运行，当对话追踪器存在活动Flow时，Flow策略委托Flow执行器逐步骤执行，根据步骤类型与槽位状态决定下一步动作或流程结束，并在必要时触发Flow完成事件与槽位清理。

```mermaid
sequenceDiagram
participant Agent as "Agent"
participant Ensemble as "策略集成器"
participant FlowPolicy as "Flow策略"
participant Executor as "Flow执行器"
participant Tracker as "对话追踪器"
participant Flow as "Flow定义"
Agent->>Ensemble : 请求预测
Ensemble->>FlowPolicy : 调用predict(tracker, domain, flows)
FlowPolicy->>Tracker : 查询active_flow
alt 存在活动Flow
FlowPolicy->>Executor : execute_next_step(tracker)
Executor->>Flow : 获取当前步骤
Executor->>Executor : 根据步骤类型执行
Executor-->>FlowPolicy : 返回ExecutionResult
FlowPolicy->>Tracker : 更新对话状态/槽位
FlowPolicy-->>Ensemble : 返回PolicyPrediction
else 无活动Flow
FlowPolicy-->>Ensemble : 放弃预测
end
```

图表来源
- [policy_ensemble.py:92-164](file://atguigu_ai/policies/policy_ensemble.py#L92-L164)
- [flow_policy.py:80-251](file://atguigu_ai/policies/flow_policy.py#L80-L251)
- [flow_executor.py:69-129](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L69-L129)
- [tracker.py:196-200](file://atguigu_ai/core/tracker.py#L196-L200)

## 详细组件分析

### Flow策略（FlowPolicy）
- 配置项
  - priority：默认100，最高优先级，确保在存在活动Flow时优先执行。
  - max_steps_per_turn：每轮最大执行步数，防止死循环。
- 决策逻辑
  - 仅当存在活动Flow时进行预测；否则放弃预测。
  - 循环执行Flow步骤，优先处理“收集槽位”场景，随后处理“执行动作”，最后处理流程完成与下一步推进。
  - 对“最终动作”设置完成标志，下一轮触发Flow完成事件并清理作用域槽位。
- 元数据与事件
  - collect步骤返回slot_to_collect与next_step_id等元数据，支持降级动作与后续步骤推进。
  - action步骤返回next_step_id与flow_completed标记，便于后续状态更新。
- 槽位管理
  - Flow结束时重置作用域内槽位（受persisted_slots与reset_after_flow_ends控制）。
  - 预设下一次collect步骤的slot_to_collect，使后续理解节点能感知当前正在收集的槽位。

```mermaid
flowchart TD
Start(["进入predict"]) --> CheckActive["检查是否存在活动Flow"]
CheckActive --> |否| Abstain["放弃预测"]
CheckActive --> |是| Loop["循环执行步骤最多max_steps_per_turn"]
Loop --> ExecNext["执行下一步骤"]
ExecNext --> IsCollect{"是否为collect步骤？"}
IsCollect --> |是| Collect["返回收集槽位动作与元数据"]
IsCollect --> |否| IsAction{"是否有动作？"}
IsAction --> |是| DoAction["执行动作并判断是否最终动作"]
DoAction --> Final{"最终动作？"}
Final --> |是| MarkCompleting["标记流程即将完成"]
Final --> |否| Advance["推进到next_step_id"]
IsAction --> |否| IsCompleted{"Flow是否已完成？"}
IsCompleted --> |是| EndFlow["结束Flow并触发完成事件"]
IsCompleted --> |否| NextStep{"是否有next_step_id？"}
NextStep --> |是| Advance
NextStep --> |否| Wait["等待用户输入"]
Collect --> End
DoAction --> End
Advance --> End
EndFlow --> End
Wait --> End
Abstain --> End
```

图表来源
- [flow_policy.py:80-251](file://atguigu_ai/policies/flow_policy.py#L80-L251)
- [flow_executor.py:69-129](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L69-L129)

章节来源
- [flow_policy.py:26-36](file://atguigu_ai/policies/flow_policy.py#L26-L36)
- [flow_policy.py:70-78](file://atguigu_ai/policies/flow_policy.py#L70-L78)
- [flow_policy.py:80-251](file://atguigu_ai/policies/flow_policy.py#L80-L251)
- [flow_policy.py:253-278](file://atguigu_ai/policies/flow_policy.py#L253-L278)
- [flow_policy.py:280-316](file://atguigu_ai/policies/flow_policy.py#L280-L316)
- [flow_policy.py:318-378](file://atguigu_ai/policies/flow_policy.py#L318-L378)

### Flow执行器（FlowExecutor）
- 步骤类型与执行
  - ACTION：直接返回动作与下一步。
  - COLLECT：根据槽位是否已填充与ask_before_filling策略决定是否询问用户；支持显式指定动作与降级动作。
  - SET_SLOT：批量设置槽位并生成slot_set事件。
  - CONDITION：评估条件表达式，选择then/else分支。
  - LINK/CALL：切换或调用子Flow，支持返回标记。
  - END：流程结束。
- 状态推进
  - 通过advance_flow更新对话栈帧的step_id。
  - _resolve_next_step支持字符串与条件列表两种next格式。
- 条件表达式
  - 支持slots.前缀、相等/不等比较与槽位真值检查。
- 嵌套动作
  - 条件列表中可包含嵌套步骤，执行器可提取首个动作并返回。

```mermaid
classDiagram
class FlowExecutor {
+execute_next_step(tracker) ExecutionResult
+advance_flow(tracker, next_step_id) void
+set_flows(flows) void
-_get_current_step_id(tracker, flow) str
-_execute_action_step(step, tracker, flow) ExecutionResult
-_execute_collect_step(step, tracker, flow) ExecutionResult
-_execute_set_slot_step(step, tracker, flow) ExecutionResult
-_execute_condition_step(step, tracker, flow) ExecutionResult
-_execute_link_step(step, tracker, flow) ExecutionResult
-_execute_call_step(step, tracker, flow) ExecutionResult
-_evaluate_condition(condition, tracker) bool
-_resolve_next_step(next_value, tracker) str
-_get_nested_action(next_value, tracker) Dict
}
class ExecutionResult {
+action : str
+slot_to_collect : str
+events : List
+flow_completed : bool
+next_step_id : str
+metadata : Dict
}
FlowExecutor --> ExecutionResult : "返回"
```

图表来源
- [flow_executor.py:43-537](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L43-L537)

章节来源
- [flow_executor.py:69-129](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L69-L129)
- [flow_executor.py:159-174](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L159-L174)
- [flow_executor.py:176-267](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L176-L267)
- [flow_executor.py:269-294](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L269-L294)
- [flow_executor.py:296-316](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L296-L316)
- [flow_executor.py:318-339](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L318-L339)
- [flow_executor.py:341-360](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L341-L360)
- [flow_executor.py:362-417](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L362-L417)
- [flow_executor.py:419-469](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L419-L469)
- [flow_executor.py:471-512](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L471-L512)
- [flow_executor.py:514-529](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L514-L529)

### Flow数据结构（Flow/FlowStep/FlowsList）
- 步骤类型（StepType）：ACTION、COLLECT、LINK、SET_SLOT、CONDITION、END、CALL。
- FlowStep关键字段
  - id、step_type、action、collect、ask_before_filling、reset_after_flow_ends、next、condition、then、else_、slots、flow_id、description、metadata。
- Flow关键字段
  - id、description、steps、name、slot_initial_values、persisted_slots、metadata。
- FlowsList
  - 管理Flow集合，提供索引、增删、查找等能力。

```mermaid
classDiagram
class FlowStep {
+id : str
+step_type : StepType
+action : str
+collect : str
+ask_before_filling : bool
+reset_after_flow_ends : bool
+next : str
+condition : str
+then : str
+else_ : str
+slots : Dict
+flow_id : str
+description : str
+metadata : Dict
+is_end() bool
}
class Flow {
+id : str
+description : str
+steps : FlowStep[]
+name : str
+slot_initial_values : Dict
+persisted_slots : str[]
+metadata : Dict
+get_step(id) FlowStep
+get_first_step() FlowStep
+get_next_step(current_id) FlowStep
+get_collect_steps() FlowStep[]
+get_slots_to_collect() str[]
}
class FlowsList {
+flows : Flow[]
+flow_ids : str[]
+get_flow(id) Flow
+add_flow(flow) void
+remove_flow(id) Flow
+has_flow(id) bool
}
Flow --> FlowStep : "包含"
FlowsList --> Flow : "管理"
```

图表来源
- [flow.py:26-135](file://atguigu_ai/dialogue_understanding/flow/flow.py#L26-L135)
- [flow.py:175-320](file://atguigu_ai/dialogue_understanding/flow/flow.py#L175-L320)
- [flow.py:322-393](file://atguigu_ai/dialogue_understanding/flow/flow.py#L322-L393)

章节来源
- [flow.py:15-24](file://atguigu_ai/dialogue_understanding/flow/flow.py#L15-L24)
- [flow.py:26-135](file://atguigu_ai/dialogue_understanding/flow/flow.py#L26-L135)
- [flow.py:175-320](file://atguigu_ai/dialogue_understanding/flow/flow.py#L175-L320)
- [flow.py:322-393](file://atguigu_ai/dialogue_understanding/flow/flow.py#L322-L393)

### Flow加载器（FlowLoader）
- 支持从单文件或目录批量加载Flow定义。
- 支持flows键或直接对象两种YAML格式。
- 将解析后的数据转换为FlowsList。

```mermaid
flowchart TD
Load["load(path)"] --> PathType{"路径类型？"}
PathType --> |文件| FromFile["_load_from_file"]
PathType --> |目录| FromDir["_load_from_directory"]
FromFile --> Parse["_parse_flows_data"]
FromDir --> Merge["合并FlowsList"]
Parse --> Build["构建FlowsList"]
Merge --> Build
Build --> End["返回FlowsList"]
```

图表来源
- [flow_loader.py:35-100](file://atguigu_ai/dialogue_understanding/flow/flow_loader.py#L35-L100)
- [flow_loader.py:102-138](file://atguigu_ai/dialogue_understanding/flow/flow_loader.py#L102-L138)

章节来源
- [flow_loader.py:21-100](file://atguigu_ai/dialogue_understanding/flow/flow_loader.py#L21-L100)
- [flow_loader.py:102-138](file://atguigu_ai/dialogue_understanding/flow/flow_loader.py#L102-L138)

### 策略基类与策略集成器
- 策略基类（Policy）提供统一接口、优先级与预测封装。
- 策略集成器（PolicyEnsemble）按优先级顺序尝试各策略，选择置信度最高且满足阈值的预测，若全部放弃则返回默认动作。

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant Ensemble as "策略集成器"
participant P1 as "策略1(高优先级)"
participant Pn as "策略n(低优先级)"
Caller->>Ensemble : predict(tracker, domain, flows)
Ensemble->>P1 : predict(...)
alt P1给出有效预测
P1-->>Ensemble : Prediction
Ensemble-->>Caller : 返回最佳预测
else P1放弃
Ensemble->>Pn : predict(...)
alt Pn给出有效预测
Pn-->>Ensemble : Prediction
Ensemble-->>Caller : 返回最佳预测
else 全部放弃
Ensemble-->>Caller : 返回默认动作
end
end
```

图表来源
- [base_policy.py:60-115](file://atguigu_ai/policies/base_policy.py#L60-L115)
- [policy_ensemble.py:92-164](file://atguigu_ai/policies/policy_ensemble.py#L92-L164)

章节来源
- [base_policy.py:20-30](file://atguigu_ai/policies/base_policy.py#L20-L30)
- [base_policy.py:60-115](file://atguigu_ai/policies/base_policy.py#L60-L115)
- [policy_ensemble.py:37-67](file://atguigu_ai/policies/policy_ensemble.py#L37-L67)
- [policy_ensemble.py:92-164](file://atguigu_ai/policies/policy_ensemble.py#L92-L164)

### 对话追踪器（DialogueStateTracker）
- 提供active_flow属性，用于Flow策略判断是否处于活动Flow中。
- 管理对话栈、槽位、历史消息等，Flow策略通过对话栈帧读写当前步骤与槽位收集状态。

章节来源
- [tracker.py:196-200](file://atguigu_ai/core/tracker.py#L196-L200)

## 依赖关系分析
- Flow策略依赖Flow执行器与Flow集合，通过对话追踪器获取当前Flow与步骤状态。
- 策略集成器负责调度策略，Flow策略以最高优先级参与选择。
- Flow加载器为Flow策略提供FlowsList，支持从YAML文件加载Flow定义。

```mermaid
graph LR
FP["Flow策略"] --> FE["Flow执行器"]
FP --> FL["FlowsList"]
FP --> TR["对话追踪器"]
PE["策略集成器"] --> FP
FL --> F["Flow定义"]
FL --> FLDR["Flow加载器"]
```

图表来源
- [flow_policy.py:14-17](file://atguigu_ai/policies/flow_policy.py#L14-L17)
- [flow_executor.py:14-19](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L14-L19)
- [flow_loader.py:14-16](file://atguigu_ai/dialogue_understanding/flow/flow_loader.py#L14-L16)
- [policy_ensemble.py:48-63](file://atguigu_ai/policies/policy_ensemble.py#L48-L63)

章节来源
- [flow_policy.py:14-17](file://atguigu_ai/policies/flow_policy.py#L14-L17)
- [flow_executor.py:14-19](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L14-L19)
- [flow_loader.py:14-16](file://atguigu_ai/dialogue_understanding/flow/flow_loader.py#L14-L16)
- [policy_ensemble.py:48-63](file://atguigu_ai/policies/policy_ensemble.py#L48-L63)

## 性能考量
- 步骤上限：max_steps_per_turn限制每轮执行步数，避免长时间循环。
- 条件解析：条件表达式简单直接，避免复杂计算开销。
- 槽位访问：通过对话追踪器快速读取/设置槽位，减少额外开销。
- 集成器选择：按优先级短路选择，提高响应速度。

## 故障排查指南
- 无活动Flow导致放弃预测
  - 现象：Flow策略返回放弃预测。
  - 排查：确认对话追踪器active_flow是否正确设置。
  - 参考：[flow_policy.py:70-78](file://atguigu_ai/policies/flow_policy.py#L70-L78)，[tracker.py:196-200](file://atguigu_ai/core/tracker.py#L196-L200)
- 死循环或超时
  - 现象：predict长时间不返回或返回ACTION_LISTEN。
  - 排查：检查Flow步骤是否形成循环；调整max_steps_per_turn；确认next指向正确。
  - 参考：[flow_policy.py:237-242](file://atguigu_ai/policies/flow_policy.py#L237-L242)，[flow_executor.py:419-469](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L419-L469)
- 槽位未按预期重置
  - 现象：Flow结束后槽位值未清空。
  - 排查：检查Flow的persisted_slots与reset_after_flow_ends配置。
  - 参考：[flow_policy.py:318-378](file://atguigu_ai/policies/flow_policy.py#L318-L378)
- 收集槽位未触发询问
  - 现象：collect步骤未返回slot_to_collect。
  - 排查：确认槽位值是否已填充；检查ask_before_filling与对话栈帧slot_to_collect状态。
  - 参考：[flow_executor.py:176-267](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L176-L267)
- 条件分支不生效
  - 现象：条件表达式未按预期选择分支。
  - 排查：确认条件格式（相等/不等/真值）与槽位命名；检查slots.前缀处理。
  - 参考：[flow_executor.py:362-417](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L362-L417)

章节来源
- [flow_policy.py:70-78](file://atguigu_ai/policies/flow_policy.py#L70-L78)
- [flow_policy.py:237-242](file://atguigu_ai/policies/flow_policy.py#L237-L242)
- [flow_policy.py:318-378](file://atguigu_ai/policies/flow_policy.py#L318-L378)
- [flow_executor.py:176-267](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L176-L267)
- [flow_executor.py:362-417](file://atguigu_ai/dialogue_understanding/flow/flow_executor.py#L362-L417)
- [tracker.py:196-200](file://atguigu_ai/core/tracker.py#L196-L200)

## 结论
Flow策略通过明确的步骤类型与状态转换规则，将业务流程固化为可执行的Flow定义，结合对话追踪器与策略集成器，实现了高可靠、可扩展的对话流程控制。其高优先级设计确保在存在活动Flow时优先执行，配合完善的槽位管理与错误处理，能够稳定支撑复杂的业务场景。

## 附录

### 配置选项与优先级
- Flow策略配置
  - priority：默认100，最高优先级。
  - max_steps_per_turn：默认50，防止死循环。
- 策略集成器配置
  - fallback_action：默认ACTION_LISTEN。
  - min_confidence：最小置信度阈值。
- 策略注册
  - 在配置文件中声明策略名称，系统按顺序创建并排序。

章节来源
- [flow_policy.py:26-36](file://atguigu_ai/policies/flow_policy.py#L26-L36)
- [base_policy.py:20-30](file://atguigu_ai/policies/base_policy.py#L20-L30)
- [policy_ensemble.py:25-35](file://atguigu_ai/policies/policy_ensemble.py#L25-L35)
- [config.yml:12-17](file://ecs_demo/config.yml#L12-L17)

### Flow定义文件格式要点
- 支持flows键或直接对象两种顶层格式。
- 步骤支持id、action、collect、set_slots、condition、link/call、end等字段。
- 条件分支next可为字符串或条件列表，支持then/else与嵌套步骤。

章节来源
- [flow_loader.py:102-138](file://atguigu_ai/dialogue_understanding/flow/flow_loader.py#L102-L138)
- [flow.py:26-135](file://atguigu_ai/dialogue_understanding/flow/flow.py#L26-L135)

### 使用示例（基于电商Demo）
- 订单查询详情：通过set_slots与collect组合，按条件分支推进。
- 修改收货信息：多级collect与条件判断，支持修改内容选择与地址分段收集。
- 取消订单：前置条件校验与二次确认。
- 物流查询：查询已发货订单的物流信息。
- 售后申请：从订单收集到原因再到申请动作。

章节来源
- [flow_order.yml:20-130](file://ecs_demo/data/flows/flow_order.yml#L20-L130)
- [flow_logistics.yml:8-29](file://ecs_demo/data/flows/flow_logistics.yml#L8-L29)
- [flow_postsale.yml:7-28](file://ecs_demo/data/flows/flow_postsale.yml#L7-L28)