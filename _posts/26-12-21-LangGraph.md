LangGraph
核心：自定义工作流，提高稳定性
Node节点：工作流中的关键工作代码，主要任务是加工处理State中的数据，用函数来定义
State状态：整个工作流中流转的数据
Edge边：也可以理解为线，就是把各个节点连接起来的路径，是控制工作流走向的关键

图输入的是state，输出的是加工后的state
state用类定义，node用函数定义

Normal Edge
Conditional Edge

把一个节点定义为一个路由节点：
Command 指令封装，update更新state、goto下个节点名称

## 构建Agent
### 模型调用
1. 初始化模型：init_chat_model
2. 创建State
3. 创建Node
4. 添加Edge，连接Node，形成Graph
### 消息历史
列表存储：messages: list[str]
列表追加新数据，实现多轮对话消息的存储
MessageState
基于reducer实现历史消息拼接
### 会话记忆
checkpointer---让state可以永久保存下来，每一轮对话的时候state的召回
图编译的时候
graph = builder.compile(checkpointer=InMemorySaver())
thread_id

config

### 工具调用
LangGraph的Agent工作流里如何实现工具调用
ReAct模式：Reasoning分析思考 + Action执行
节点：调用LLM、调用工具
ToolCalling

**模型节点**：负责调用模型
- 封装Agent的工具信息，调用模型
- 拿到模型响应结果，要更新到state的message中

**工具节点**：获取AIMessage中的tool_calling信息
- 根据工具名寻找并调用工具
- 把工具执行结果封装成ToolMessage，更新到state的messages中

**条件边**：判断AIMessage是否包含tool_calling信息
- 有，走工具节点
- 否，走END节点


有tool_calling：走工具节点

## 常见工作流介绍

1. 顺序执行 Prompt Chaining
2. 并行执行 Parallization
3. 路由 Routing
4. Orchestrator-Worker + Send API ：编排器，有几个工作节点是不确定的，是由编排器动态拆分的
5. Evaluator-Optimizer 评估-优化循环：生成器+评估器
6. 子图嵌套 Subgraphs
