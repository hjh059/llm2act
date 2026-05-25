# llm2act - 实现方案

> **当前阶段说明（2026-05）**：项目处于**原型验证阶段**，首要目标是最小闭环跑通（见 `tasks.md`）。
> - **原型阶段实现**：MuJoCo 场景管理、IK 运动控制、LLM/VLM Provider 最小封装、硬编码全链路
> - **原型后参考**：ToolRegistry 完整设计、EnvironmentProvider 抽象、RRT/PRM 规划器、SafetyMonitor、DecisionLogger 完整 schema 等——这些是原型跑通后的迭代方向
> - **架构决策参考**：1.3.1（Agent 决策引擎）和 1.3.6（闭环反馈系统）的完整闭环设计长期有效，但原型阶段走逐步替换路径
>
> 本文档为长期架构参考。当前开发计划以 `tasks.md` 为准。

## 1. 实现模型

### 1.1 上下文视图

系统与外部实体的交互关系：

```
┌─────────────────────────────────────────────────────────┐
│                    外部环境                               │
│                                                          │
│  ┌──────────┐    ┌──────────┐    ┌──────────────────┐   │
│  │  用户     │    │ LLM/VLM  │    │  MuJoCo仿真环境   │   │
│  │ (文本指令)│    │  API服务  │    │  (物理仿真/渲染)  │   │
│  └────┬─────┘    └────┬─────┘    └────────┬─────────┘   │
│       │               │                   │              │
└───────┼───────────────┼───────────────────┼──────────────┘
        │               │                   │
        ▼               ▼                   ▼
┌─────────────────────────────────────────────────────────┐
│              llm2act                │
│                                                         │
│  ┌─────────────┐  ┌─────────────┐  ┌───────────────┐    │
│  │ Agent决策引擎│  │  工具封装框架│  │  闭环反馈系统  │    │
│  └─────────────┘  └─────────────┘  └───────────────┘    │
│  ┌─────────────┐  ┌─────────────┐                       │
│  │  感知系统    │  │ 运动控制系统 │                       │
│  └─────────────┘  └─────────────┘                       │
│  ┌─────────────┐                                        │
│  │ 仿真环境集成 │                                        │
│  └─────────────┘                                        │
└─────────────────────────────────────────────────────────┘
```

### 1.2 服务/组件总体架构

```
┌──────────────────────────────────────────────────────────────────┐
│                         用户交互层                                │
│  CLI / Web界面 → 输入自然语言指令，输出执行结果+决策日志            │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│                      Agent决策引擎                                │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐                  │
│  │ 指令理解    │→ │ 任务分解    │→│ 工具规划    │                  │
│  │ (LLM)      │  │ (LLM)      │  │ (LLM)      │                  │
│  └────────────┘  └────────────┘  └────────────┘                  │
│                          │                                       │
│                    ┌─────▼──────┐                                │
│                    │  纠错重规划 │ ←── 执行反馈                    │
│                    │  (LLM)     │                                │
│                    └────────────┘                                │
└──────────────────────────┬───────────────────────────────────────┘
                           │ 工具调用
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│                      工具封装框架 (ToolRegistry)                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐          │
│  │感知工具   │ │运动工具   │ │仿真工具   │ │验证工具   │          │
│  │detect    │ │move_to   │ │reset_env │ │verify    │          │
│  │locate   │ │grasp     │ │get_state │ │check     │          │
│  │describe │ │place     │ │save/load │ │validate  │          │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘          │
└──────────┬───────────┬───────────┬──────────────────────────────┘
           │           │           │
           ▼           ▼           ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────────────────────┐
│   感知系统    │ │  运动控制系统  │ │     仿真环境集成              │
│              │ │              │ │                              │
│ VLM视觉理解  │ │ 轨迹规划器    │ │  MuJoCo环境管理              │
│ 物体定位     │ │ 运动执行器    │ │  状态查询/保存/恢复           │
│ 结果验证     │ │ 抓取/放置     │ │  渲染/可视化                 │
│              │ │              │ │  交叉验证                    │
└──────────────┘ └──────────────┘ └──────────────────────────────┘
```

### 1.3 实现设计文档

#### 1.3.1 Agent决策引擎

**职责**：接收自然语言指令，通过LLM/VLM推理完成理解、分解、规划、纠错。

**核心流程**：

```
输入: 自然语言指令
  │
  ▼
初始化: 获取场景图像 → VLM理解场景 → 场景描述
  │
  ▼
[主循环] while task_not_done:
  │
  ├── [1] 感知 (VLM)
  │     ├── 获取当前场景图像
  │     ├── VLM理解场景 → 场景描述
  │     └── VLM定位目标物体 → 物体2D位置 → DepthProcessor → 3D位置
  │
  ├── [2] 推理 (LLM)
  │     ├── LLM理解指令 → 结构化任务
  │     ├── LLM分解任务 → 子任务序列
  │     └── LLM规划工具调用 → 工具调用序列
  │
  ├── [3] 执行
  │     ├── 执行当前工具调用
  │     ├── SafetyMonitor监控执行过程
  │     └── 记录执行结果
  │
  ├── [4] 验证
  │     ├── VLM验证执行结果（异步可选）
  │     ├── 验证失败 → 反馈LLM重新规划（重新感知后）
  │     └── 验证成功 → 继续下一步
  │
  └── [5] 状态更新
        ├── 更新子任务状态
        ├── 检查超时
        └── 判断任务是否完成
  │
  ▼
输出: 执行结果 + 决策日志
```

**LLM/VLM调用策略**：

| 阶段 | 模型 | 输入 | 输出 |
|------|------|------|------|
| 场景理解 | VLM | 图像 + "描述场景" | 场景文本描述 |
| 物体定位 | VLM + DepthProcessor | 图像 + 深度图 + "定位{物体}" | 物体3D坐标 |
| 指令理解 | LLM | 指令文本 + 场景描述 | 结构化任务 |
| 任务分解 | LLM | 任务 + 可用工具列表 | 子任务序列 |
| 工具规划 | LLM | 子任务 + 工具描述 | 工具调用+参数 |
| 结果验证 | VLM | 图像 + "验证{预期}" | 通过/失败 |
| 纠错重规划 | LLM | 失败信息 + 历史 | 新工具调用序列 |

**Prompt设计要点**：
- 工具列表以JSON Schema形式注入LLM prompt，使LLM输出结构化工具调用
- 场景描述作为上下文注入，使LLM决策基于当前环境事实
- 纠错时注入失败历史，避免重复相同错误

#### 1.3.2 工具封装框架

**职责**：定义标准工具接口，管理工具注册/发现，执行工具调用。

**核心类设计**：

```
ToolRegistry（工具注册中心）
├── 工具存储：Dict[str, ToolDefinition]
├── register(tool: ToolDefinition) → 注册工具
├── unregister(name: str) → 注销工具
├── list_tools() → List[ToolDescription] → 获取可用工具列表
├── call(name: str, params: dict) → ToolResult → 执行工具调用
└── validate(name: str, params: dict) → bool → 参数校验

ToolDefinition（工具定义）
├── name: str → 工具名称
├── description: str → 功能描述（供LLM理解）
├── input_schema: JSONSchema → 输入参数Schema
├── output_schema: JSONSchema → 输出参数Schema
├── preconditions: List[str] → 前置条件
└── handler: Callable → 实际执行函数

ToolResult（工具执行结果）
├── success: bool → 是否成功
├── output: dict → 输出数据
├── error: str → 错误信息（失败时）
└── metadata: dict → 元数据（耗时等）
```

**MVP工具清单**：

| 工具名 | 类别 | 功能 | 输入 | 输出 |
|--------|------|------|------|------|
| `detect_objects` | 感知 | 检测场景中所有物体 | 图像 | 物体列表+类别 |
| `locate_object` | 感知 | 定位指定物体3D位置 | 物体描述 | 3D坐标 |
| `describe_scene` | 感知 | 场景整体描述 | 图像 | 场景描述文本 |
| `move_to` | 运动 | 移动到目标位姿 | 目标位姿 | 执行结果 |
| `grasp` | 运动 | 抓取物体 | 物体位置 | 执行结果 |
| `place` | 运动 | 放置物体到目标位置 | 目标位置 | 执行结果 |
| `get_robot_state` | 仿真 | 获取机器人状态 | 无 | 关节位置+末端位姿 |
| `get_object_state` | 仿真 | 获取物体精确状态 | 物体ID | 位置+姿态 |
| `reset_env` | 仿真 | 重置仿真环境 | 无 | 无 |
| `save_state` | 仿真 | 保存当前状态 | 状态ID | 无 |
| `load_state` | 仿真 | 恢复已保存状态 | 状态ID | 无 |
| `render_image` | 仿真 | 渲染场景图像 | 相机参数 | 图像 |
| `verify_result` | 验证 | 视觉验证执行结果 | 预期描述 | 通过/失败 |

#### 1.3.3 感知系统

**职责**：通过VLM实现场景理解、物体定位、结果验证。

**感知主路径**（VLM驱动）：

```
场景图像 → VLM → 文本描述/物体坐标
```

**交叉验证**（仅仿真环境）：

```
VLM定位结果 vs MuJoCo精确坐标 → 计算偏差 → 记录VLM感知精度
```

**VLM调用封装**：

```
VLMProvider（VLM推理提供者）
├── understand_scene(image: Image) → str → 场景描述
├── locate_object_2d(image: Image, description: str) → BoundingBox → 物体2D边界框
├── verify(image: Image, expectation: str) → bool → 结果验证
└── config: VLMConfig → 模型配置（后端、超时等）

DepthProcessor（深度处理器）
├── deproject(bb: BoundingBox, depth_map, camera_intrinsics) → Pose3D → 3D世界坐标
└── get_point_cloud(depth_map, camera_intrinsics) → PointCloud

CameraIntrinsics（相机内参）
├── fx, fy: float → 焦距
├── cx, cy: float → 主点
├── width, height: int → 图像分辨率
└── distortion: List[float] → 畸变系数
```

#### 1.3.4 运动控制系统

**职责**：轨迹规划、运动执行、抓取放置。

**运动规划流程**：

```
目标位姿 → 查询当前机器人状态 → 轨迹规划器 → 无碰撞轨迹 → 执行
```

**核心组件**：

```
MotionPlanner（轨迹规划器）
├── plan_trajectory_ik(start: Pose, goal: Pose, constraints) → Trajectory
│     # MVP保底方案：逆运动学 + 关节空间直线插值
├── plan_trajectory_rrt(start: Pose, goal: Pose, constraints) → Optional[Trajectory]
│     # 增强方案：RRT采样规划（V1.1引入）
├── plan_grasp(object_pose: Pose, object_shape) → GraspPose
└── plan_place(target_pose: Pose) → PlacePose

MotionExecutor（运动执行器）
├── execute(trajectory: Trajectory) → MotionResult
├── execute_with_force_guard(trajectory, force_threshold) → MotionResult
├── get_current_state() → RobotState
└── emergency_stop() → 紧急停止

SafetyMonitor（安全监控器）
├── check_joint_torques(torques: List[float]) → bool
├── check_ee_force(force: List[float]) → bool
├── check_collision() → bool
└── trigger_emergency_stop() → None
```

**轨迹规划算法选择**：
- MVP保底：逆运动学（IK）+ 关节空间直线插值，确保基础功能可用
- MVP增强：基于MuJoCo接触检测的碰撞检测
- V1.1：RRT/PRM等采样规划器（通过OMPL或mujoco_mpc）
- 后期：学习型规划器

#### 1.3.5 仿真环境集成

**职责**：MuJoCo环境管理、状态查询、渲染、状态保存/恢复。

**核心组件**：

```
MuJoCoEnvironment（MuJoCo环境管理器）
├── load(model_path: str) → 加载场景模型
├── reset() → 重置到初始状态
├── step() → 仿真前进一步
├── get_robot_state() → RobotState → 机器人状态
├── get_object_states() → Dict[str, ObjectState] → 所有物体状态
├── render(camera_params) → Image → 渲染图像
├── save_state(id: str) → 保存状态快照
├── load_state(id: str) → 恢复状态快照
└── config: SimConfig → 仿真参数配置

SimConfig（仿真参数）
├── timestep: float → 仿真时间步长
├── render_freq: int → 渲染频率
├── solver_iterations: int → 求解器迭代次数
└── ... → 其他MuJoCo参数
```

**抽象接口**（为Sim2Real预留）：

```
EnvironmentProvider(ABC)（环境提供者抽象基类）
├── get_robot_state() → RobotState
├── get_object_states() → Dict[str, ObjectState]
├── render(camera_params) → Image
├── reset() → None
├── save_state(id) → None
└── load_state(id) → None

MuJoCoEnvironment(EnvironmentProvider) → 仿真实现
RealRobotEnvironment(EnvironmentProvider) → 真实环境实现（后期）
```

#### 1.3.6 闭环反馈系统

**职责**：协调感知-推理-行动循环，监控执行状态，记录决策过程。

**主循环**：

```
TaskExecutor（任务执行器）
├── execute(task: str) → TaskResult
│   │
│   ├── [1] 感知：获取场景图像 → VLM理解
│   ├── [2] 推理：LLM分解任务 → 工具调用序列
│   ├── [3] 执行循环：
│   │     for each tool_call in sequence:
│   │       ├── 执行工具调用
│   │       ├── VLM验证结果
│   │       ├── 失败 → 重试3次 → 仍失败 → LLM重规划
│   │       └── 成功 → 继续
│   └── [4] 返回结果 + 决策日志
│
├── monitor: ExecutionMonitor → 执行状态监控
└── logger: DecisionLogger → 决策日志记录

ExecutionMonitor（执行监控）
├── subtask_states: Dict[str, SubTaskState] → 子任务状态
├── check_timeout() → 超时检测
└── get_progress() → 执行进度

DecisionLogger（决策日志）
├── log_decision(input, reasoning, tool, params) → 记录决策
├── log_result(tool, result) → 记录执行结果
└── query(filter) → 查询日志
```

---

## 2. 接口设计

### 2.1 总体设计

系统对外暴露三层接口：

```
【L1 用户接口】用户直接调用
├── CLI命令行：输入指令，查看结果
└── Web API：HTTP接口（后期）

【L2 Agent接口】Agent决策引擎调用
├── TaskExecutor.execute(task) → 执行任务
└── ToolRegistry.call(name, params) → 调用工具

【L3 底层接口】工具内部调用
├── EnvironmentProvider → 仿真/真实环境
├── VLMProvider → VLM推理
├── LLMProvider → LLM推理
└── MotionPlanner/Executor → 运动控制
```

### 2.2 接口清单

#### L1 用户接口

| 接口 | 方法 | 输入 | 输出 | 说明 |
|------|------|------|------|------|
| 执行任务 | `execute_task(task: str)` | 自然语言指令 | TaskResult | 主入口 |
| 查询日志 | `query_log(filter)` | 过滤条件 | List[DecisionLog] | 事后分析 |

#### L2 Agent接口

| 接口 | 方法 | 输入 | 输出 | 说明 |
|------|------|------|------|------|
| 列出工具 | `list_tools()` | 无 | List[ToolDescription] | Agent获取可用工具 |
| 调用工具 | `call_tool(name, params)` | 工具名+参数 | ToolResult | Agent执行工具 |
| LLM推理 | `llm_infer(prompt)` | 提示词 | str | Agent调用LLM |
| VLM推理 | `vlm_infer(image, prompt)` | 图像+提示词 | str | Agent调用VLM |

#### L3 底层接口

| 接口 | 方法 | 输入 | 输出 | 说明 |
|------|------|------|------|------|
| 获取机器人状态 | `get_robot_state()` | 无 | RobotState | 运动规划用 |
| 获取物体状态 | `get_object_states()` | 无 | Dict[str, ObjectState] | 交叉验证用 |
| 渲染图像 | `render(params)` | 相机参数 | Image | VLM输入 |
| 规划轨迹 | `plan_trajectory(start, goal)` | 起止位姿 | Trajectory | 运动规划 |
| 执行轨迹 | `execute_trajectory(traj)` | 轨迹 | MotionResult | 运动执行 |
| 重置环境 | `reset()` | 无 | 无 | 环境重置 |
| 保存状态 | `save_state(id)` | 状态ID | 无 | 状态存档 |
| 恢复状态 | `load_state(id)` | 状态ID | 无 | 状态读档 |

---

## 4. 数据模型

### 4.1 设计目标

定义系统中流转的核心数据结构，确保各组件间数据格式统一。

### 4.2 模型实现

#### 基础类型

```
Pose3D:
  position: [x, y, z]              # 世界坐标系，单位：米
  orientation:
    quaternion: [qw, qx, qy, qz]   # 优先使用，避免万向节锁
    euler_rpy: [roll, pitch, yaw]  # 顺序：XYZ（RPY），单位：弧度
  frame_id: str                     # 坐标系ID，如"world", "base_link"

Image:
  rgb_data: bytes                   # 原始RGB字节数据或numpy array引用
  width: int
  height: int
  camera_info: CameraIntrinsics     # 相机内参（fx, fy, cx, cy, distortion）
  depth_data: Optional[bytes]       # 深度图数据（单位：米）
  timestamp: float                  # 仿真时间或真实时间戳
  camera_pose: Pose3D               # 相机在世界坐标系中的位姿

BoundingBox:
  u1: int                           # 左上角x像素坐标
  v1: int                           # 左上角y像素坐标
  u2: int                           # 右下角x像素坐标
  v2: int                           # 右下角y像素坐标
  confidence: float                 # 置信度

WorldState:
  timestamp: float
  robot: RobotState
  objects: Dict[str, ObjectState]
  image: Image
  scene_description: Optional[str]  # VLM生成的场景描述缓存
```

#### 机器人状态

```
RobotState:
  joint_positions: List[float]     # 关节角度 [q1..q7]
  joint_velocities: List[float]    # 关节速度
  joint_torques: List[float]       # 关节力矩
  ee_pose: Pose3D                  # 末端位姿
  ee_force: List[float]            # 末端力 [fx,fy,fz,tx,ty,tz]
  gripper_state: float             # 夹爪开合度
```

#### 物体状态

```
ObjectState:
  name: str
  category: str
  pose: Pose3D
  velocity: List[float]
  is_grasped: bool
```

#### 任务相关

```
StructuredTask:
  description: str                 # 原始指令
  target_object: str               # 目标物体
  action_type: str                 # 动作类型
  target_location: str             # 目标位置
  subtasks: List[SubTask]          # 子任务序列

SubTask:
  id: str
  description: str
  tool_call: ToolCall              # 对应的工具调用
  status: Enum[pending, running, success, failed]
  result: ToolResult

ToolCall:
  tool_name: str
  params: dict
  depends_on: List[str]            # 依赖的子任务ID

ToolResult:
  success: bool
  output: dict
  error: str
  execution_time: float
```

#### 决策日志

```
DecisionLog:
  timestamp: float
  step: int
  input_info: dict                 # Agent输入信息
  reasoning: str                   # 推理过程
  tool_selected: str               # 选择的工具
  tool_params: dict                # 工具参数
  result: ToolResult               # 执行结果
  vlm_validation: bool             # VLM验证结果
```

#### 执行结果

```
TaskResult:
  success: bool
  subtask_results: List[SubTask]
  decision_logs: List[DecisionLog]
  total_time: float
  error_summary: str
```

#### 配置模型

```
VLMConfig:
  model_name: str
  backend: str                     # "openai" / "local" / ...
  api_url: str
  timeout: float
  max_retries: int
  fallback_model: Optional[str]    # 备用模型名称

LLMConfig:
  model_name: str
  backend: str
  api_url: str
  timeout: float
  max_retries: int
  max_tokens: int
  fallback_model: Optional[str]    # 备用模型名称
  json_mode: bool                  # 是否强制JSON输出

SimConfig:
  model_path: str                  # MuJoCo XML路径
  timestep: float
  render_freq: int
  solver_iterations: int
  render_width: int
  render_height: int

ToolConfig:
  tools_config_path: str           # 工具配置YAML路径
  max_retries: int                 # 工具调用重试次数
  step_timeout: float              # 单步超时
  task_timeout: float              # 任务总超时
```
