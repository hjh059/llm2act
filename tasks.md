# Agent驱动的智能机器人控制系统 - 开发任务

## 阶段一：基础框架搭建

### Task 1: 项目结构与配置系统
- 初始化项目目录结构（src/agent, src/tools, src/perception, src/motion, src/simulation, src/loop）
- 实现配置加载系统（YAML配置文件 + Pydantic配置模型）
- 实现 VLMConfig、LLMConfig、SimConfig、ToolConfig 数据模型
- 实现日志系统基础框架
- 实现配置热更新机制（不重启服务重载配置）
- **对应需求**：REQ-NFR-001, REQ-NFR-002, REQ-NFR-007
- **对应设计**：配置模型章节

### Task 2: 数据模型定义
- 实现基础类型：Pose3D（含四元数+欧拉角+坐标系）, Image（含相机内参+深度图+时间戳）, BoundingBox
- 实现世界状态：WorldState（聚合机器人、物体、图像、场景描述）
- 实现机器人状态：RobotState
- 实现物体状态：ObjectState
- 实现任务相关：StructuredTask, SubTask, ToolCall, ToolResult
- 实现决策日志：DecisionLog
- 实现执行结果：TaskResult
- **对应需求**：全系统数据基础
- **对应设计**：4.2 模型实现

### Task 3: 工具封装框架
- 实现 ToolDefinition（工具定义：名称、描述、输入/输出Schema、前置条件、handler）
- 实现 ToolRegistry（工具注册中心：register, unregister, list_tools, call, validate）
- 实现 ToolResult（工具执行结果）
- 实现工具配置加载（从YAML加载工具定义）
- 实现参数校验逻辑（基于JSON Schema）
- **对应需求**：REQ-TOOL-001, REQ-TOOL-002, REQ-TOOL-003

---

## 阶段二：仿真环境集成

### Task 4: MuJoCo环境管理
- 实现 MuJoCoEnvironment 类（加载模型、初始化、step）
- 实现 reset() 环境重置
- 实现 get_robot_state() 机器人状态查询
- 实现 get_object_states() 物体状态查询
- 实现 render() 场景渲染（RGB图像）
- 实现 SimConfig 仿真参数配置接口
- 创建MVP场景MuJoCo XML模型（桌面+机械臂+常见物体）
- **对应需求**：REQ-SIM-001

### Task 5: 仿真状态管理
- 实现 save_state() / load_state() 状态保存与恢复
- 实现 EnvironmentProvider 抽象基类（为Sim2Real预留接口）
- MuJoCoEnvironment 继承 EnvironmentProvider
- **对应需求**：REQ-SIM-002

### Task 6: 仿真可视化
- 实现实时3D可视化窗口（MuJoCo viewer集成）
- 实现可视化录制功能
- 实现Agent决策标注（目标物体高亮、路径显示）
- **对应需求**：REQ-SIM-003

---

## 阶段三：感知系统

### Task 7: VLM推理封装
- 实现 VLMProvider 抽象基类
- 实现 OpenAI兼容API后端（支持GPT-4V等）
- 实现本地模型后端（预留接口）
- 实现 VLMConfig 配置与超时/重试策略
- **对应需求**：REQ-NFR-001

### Task 8a: 深度处理与相机标定
- 实现 CameraIntrinsics 数据模型与相机标定工具
- 实现 DepthProcessor（2D边界框反投影为3D坐标）
- 实现点云生成接口（可选）
- **对应需求**：REQ-PERC-002
- **对应设计**：1.3.3 感知系统（DepthProcessor）

### Task 8b: 感知工具实现
- 实现 detect_objects 工具（VLM检测场景物体，输出2D边界框）
- 实现 locate_object 工具（VLM 2D定位 + DepthProcessor反投影为3D）
- 实现 describe_scene 工具（VLM场景描述）
- 实现 verify_result 工具（VLM视觉验证）
- 将感知工具注册到 ToolRegistry
- **对应需求**：REQ-PERC-001, REQ-PERC-002, REQ-PERC-003
- **对应设计**：1.3.3 感知系统

### Task 9: VLM感知交叉验证
- 实现VLM定位结果与MuJoCo精确坐标的交叉验证逻辑
- 记录VLM感知精度指标（位置偏差等）
- **对应需求**：REQ-PERC-002（交叉验证部分）

---

## 阶段四：运动控制系统

### Task 10a: 基础运动学与轨迹规划（MVP保底）
- 实现 MotionPlanner（plan_trajectory_ik：逆运动学 + 关节空间直线插值）
- 实现 plan_grasp / plan_place
- 实现基于MuJoCo接触检测的碰撞检测
- **对应需求**：REQ-MOTION-001
- **对应设计**：1.3.4 运动控制系统

### Task 10b: 高级采样规划（V1.1）
- 集成RRT/PRM采样规划算法（OMPL或mujoco_mpc）
- 实现 plan_trajectory_rrt 作为增强方案
- 实现备选路径尝试逻辑
- **对应需求**：REQ-MOTION-001
- **对应设计**：1.3.4 运动控制系统

### Task 11: 运动执行器与安全监控
- 实现 MotionExecutor（execute, execute_with_force_guard, get_current_state, emergency_stop）
- 实现MuJoCo中的轨迹执行（关节空间控制）
- 实现 SafetyMonitor（关节力矩/末端力/碰撞检测）
- 实现异常检测（碰撞、超时、力矩超限）与紧急停止
- **对应需求**：REQ-MOTION-002, REQ-MOTION-004
- **对应设计**：1.3.4 运动控制系统

### Task 12: 运动工具实现
- 实现 move_to 工具（移动到目标位姿）
- 实现 grasp 工具（抓取物体）
- 实现 place 工具（放置物体）
- 实现 get_robot_state 工具（查询机器人状态）
- 将运动工具注册到 ToolRegistry
- **对应需求**：REQ-MOTION-003

---

## 阶段五：Agent决策引擎

### Task 13: LLM推理封装
- 实现 LLMProvider 抽象基类
- 实现 OpenAI兼容API后端（支持备用模型切换）
- 实现本地模型后端（预留接口）
- 实现 LLMConfig 配置与超时/重试策略
- 实现结构化输出解析（JSON mode / function calling）
- **对应需求**：REQ-NFR-001, REQ-NFR-004
- **对应设计**：LLMProvider章节

### Task 14: Prompt模板管理与指令理解
- 实现 PromptTemplate 管理系统（版本化、参数化注入）
- 实现自然语言指令理解（LLM prompt设计 + 结构化输出）
- 实现任务分解（LLM prompt设计 + 子任务序列生成）
- 实现模糊指令处理（返回错误提示要求重述）
- **对应需求**：REQ-AGENT-001, REQ-AGENT-002
- **对应设计**：1.3.1 Agent决策引擎

### Task 15: 工具调用规划
- 实现工具选择与参数生成（LLM function calling / tool use）
- 实现工具描述注入（将 list_tools() 结果格式化注入prompt）
- 实现上下文参数传递（前序工具输出自动传递）
- 实现工具不可用时的替代方案选择
- **对应需求**：REQ-AGENT-003

### Task 16: 纠错与重规划
- 实现API调用重试机制（网络/API故障时最多3次）
- 实现物理执行失败后重新感知 + LLM重规划
- 实现重规划后仍失败的最终上报
- **对应需求**：REQ-AGENT-004
- **对应设计**：1.3.1 Agent决策引擎

---

## 阶段六：闭环反馈系统

### Task 17: 感知-推理-行动主循环
- 实现 TaskExecutor（主循环：感知→推理→执行→验证→状态更新）
- 实现子任务逐步执行与状态流转
- 实现VLM验证与纠错触发
- 支持异步VLM验证以缩短单步耗时
- **对应需求**：REQ-LOOP-001, REQ-LOOP-004
- **对应设计**：1.3.6 闭环反馈系统

### Task 18: 执行状态监控
- 实现 ExecutionMonitor（子任务状态记录）
- 实现超时检测（单步30秒、任务5分钟）
- 实现执行进度查询
- **对应需求**：REQ-LOOP-002

### Task 19: 决策过程可观测与数据持久化
- 实现 DecisionLogger（记录每步决策：输入、推理、工具、参数）
- 实现决策日志JSON持久化与按任务ID查询
- 实现实时决策信息输出（控制台/日志）
- 实现日志轮转策略
- **对应需求**：REQ-LOOP-003, REQ-NFR-006
- **对应设计**：1.3.6 闭环反馈系统

---

## 阶段七：用户交互与集成测试

### Task 20: 用户交互界面
- 实现CLI命令行界面（输入指令、显示结果、查看日志）
- 实现任务执行入口 execute_task()
- **对应需求**：用户交互层

### Task 21: 仿真工具注册
- 实现 reset_env 工具
- 实现 get_object_state 工具
- 实现 save_state / load_state 工具
- 实现 render_image 工具
- 将仿真工具注册到 ToolRegistry
- **对应需求**：REQ-SIM-001, REQ-SIM-002

### Task 22: 单元测试与模块测试
- 测试工具框架单元测试（参数校验、注册/注销）
- 测试MuJoCo环境单元测试（状态保存/恢复一致性）
- 测试VLM/LLM Provider mock测试（不依赖真实API）
- 测试运动学测试（FK/IK正确性验证）
- **对应需求**：全系统验证
- **对应设计**：各组件接口设计

### Task 23: 端到端集成测试
- 测试场景1：简单抓取放置（"抓起桌上的杯子"）
- 测试场景2：移动放置（"把红色杯子放到左边"）
- 测试场景3：纠错场景（故意制造失败验证重规划）
- 测试VLM感知精度（交叉验证）
- 测试状态保存/恢复
- 测试配置热更新
- **对应需求**：全系统验证
- **对应设计**：端到端流程

---

## 任务依赖关系

```
Task 1 (项目结构) ──→ Task 2 (数据模型) ──→ Task 3 (工具框架)
                                              │
                    ┌─────────────────────────┤
                    ▼                         ▼
              Task 4,5,6 (仿真)         Task 7 (VLM封装)
                    │                         │
                    ▼                         ▼
              Task 10a,11 (运动保底)    Task 8a (深度处理)
                    │                         │
                    │                    Task 8b (感知工具)
                    │                         │
                    └──────────┬──────────────┘
                               ▼
                         Task 9 (交叉验证)
                               │
                               ▼
                    Task 10b (RRT规划, V1.1)
                               │
                               ▼
                    Task 12 (运动工具注册)
                               │
                               ▼
              Task 13 (LLM封装) → Task 14 (Prompt管理)
                               │
                               ▼
                    Task 15 (工具规划) ←── Task 3, 8b, 12
                               │
                               ▼
                    Task 16 (纠错重规划)
                               │
                               ▼
                    Task 17,18,19 (闭环反馈)
                               │
                               ▼
                    Task 20,21 (交互与仿真工具)
                               │
                               ▼
                    Task 22,23 (单元测试+集成测试)
```

## 任务时间估算参考

| 阶段 | 任务 | 预估工期 | 说明 |
|------|------|----------|------|
| 阶段一 | Task 1-3 | 3-5天 | 基础框架搭建 |
| 阶段二 | Task 4-6 | 5-7天 | MuJoCo环境集成 |
| 阶段三 | Task 7-9 | 5-7天 | VLM API调试耗时 |
| 阶段四 | Task 10a-12 | 7-10天 | IK+轨迹规划最耗时 |
| 阶段五 | Task 13-16 | 7-10天 | Prompt工程迭代 |
| 阶段六 | Task 17-19 | 5-7天 | 闭环反馈系统 |
| 阶段七 | Task 20-23 | 5-7天 | 交互与测试 |
| **MVP总计** | **约25个任务** | **约6-8周** | 含Buffer |

## 关键风险与缓解

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| VLM 3D定位精度不足 | Agent决策基于错误位置 | MVP允许VLM+MuJoCo混合模式 |
| LLM工具调用格式不稳定 | JSON解析失败 | 增加Schema校验+fallback prompt |
| MuJoCo IK求解失败 | 运动工具无法执行 | 多初始值尝试+简化姿态约束 |
| API延迟导致超时 | 单步30秒超时频繁 | 异步VLM调用+流式响应 |
| Prompt工程耗时超预期 | Agent决策质量不达标 | 预留2周Prompt迭代时间 |
