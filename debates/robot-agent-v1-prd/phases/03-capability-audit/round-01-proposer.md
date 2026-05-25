## Analysis

我的立场：V1.0 的能力清单不能再按“机器人闭环 demo 是否完整”来裁，而应按“能否支撑 H3→H1→H2→H4+H5 的隔离实验、预算约束和归因报告”来裁。

这会带来一个关键变化：原 `design.md` 里的 13 个 MVP 工具不应全部暴露给 Agent。V1.0 应拆成两层：

- **Agent 可见工具**：用于评估 H2 工具规划和 H4 闭环执行。
- **实验基础设施工具**：用于渲染、重置、取 GT、打分、日志、复现实验，不进入 Agent 工具列表。
- **可延后工具**：对 demo 有帮助，但对 pilot study 的可证伪结论不是硬依赖。

最终 V1.0 的真实核心不是“13 工具全量闭环”，而是：

`BenchmarkRunner + YAML experiment bundle + ToolRegistry schema + LLM/VLM Provider + MuJoCo deterministic scenes + minimal motion primitives + DecisionLogger + scorer/attributor`

## Proposal (numbered by question)

1. **Q1：13 个工具的重新分类**

| 工具 | V1.0 分类 | Agent 可见 | 结论 |
|---|---:|---:|---|
| `locate_object` | P0 硬依赖 | 是 | H3 评估 VLM 定位，H4 执行前也需要目标位姿。应支持 `vlm` / `gt_oracle` 两种后端用于消融。 |
| `move_to` | P0 硬依赖 | 是 | H2/H4 的最小运动工具之一。只需目标 pose 执行，不需要高级路径规划暴露给 Agent。 |
| `grasp` | P0 硬依赖 | 是 | pick-place 任务不可缺。实现应稳定、简单、可归因。 |
| `place` | P0 硬依赖 | 是 | 与 `grasp` 成对构成最小任务闭环。 |
| `verify_result` | P0 硬依赖，但属基础设施 | 默认否 | H4 闭环和 H5 归因需要验证信号，但不应让 Agent 自己决定是否验证；应由 TaskExecutor 按 variant 调用，可切换 VLM/GT/none。 |
| `render_image` | P0 基础设施 | 否 | H3/H4 的 VLM 输入来源。Agent 不应规划“渲染图像”。 |
| `reset_env` | P0 基础设施 | 否 | batch trial 可复现的硬依赖。 |
| `get_robot_state` | P0 基础设施 | 否 | 运动执行、日志、失败归因需要。Agent 可拿到摘要状态，但不直接调用该工具。 |
| `get_object_state` | P0 基础设施 | 否 | H3 GT 对照、H5 归因、成功判定需要。不能暴露给 Agent，否则污染 VLM/LLM 能力评估。 |
| `describe_scene` | P1 / 可降级 | 可选 | H1 可用冻结的 `state_context` fixture；H4 简单任务可直接依赖 `locate_object`。作为 VLM 场景理解实验可保留，但不是 P0。 |
| `detect_objects` | P1/P2 | 可选 | 若 H3 要测开放式检测则需要；若只测目标定位，`locate_object` 已覆盖 V1.0 主路径。 |
| `save_state` | P1 基础设施 | 否 | 有助于 replay/debug，但 Phase 2 已确定不做 resume；若 deterministic reset 足够，可延后。 |
| `load_state` | P1 基础设施 | 否 | 同 `save_state`，不进入 V1.0 最小闭环。 |

建议 V1.0 的 **Agent 工具白名单** 先收敛为：

`locate_object`, `move_to`, `grasp`, `place`

`verify_result` 作为 executor-controlled hook，不放进默认 H2 工具规划空间。否则 H2 会混入“是否验证”的流程策略问题，影响对工具选择能力的隔离判断。

2. **Q2：6 个模块的优先级调整**

| 模块 | 优先级变化 | 裁剪建议 |
|---|---:|---|
| Simulation Integration | 提高到 P0 核心 | 不只是“仿真接入”，而是实验基座：固定 scene seed、GT state、RGB/depth render、reset、trial artifacts。Sim2Real 抽象降级。 |
| Tool Framework | 提高但收窄 | 保留 schema、validation、catalog、adapter binding；动态注册/注销、复杂链式并行不是 V1.0 必需。 |
| Closed-Loop Feedback | 提高并重命名 | 应升级为 `BenchmarkRunner + Batch TaskExecutor + DecisionLogger + MetricsEmitter`。交互式闭环不是重点，批量执行和日志完整性是重点。 |
| Perception System | 提高 H3 相关部分，裁掉泛化部分 | P0 是 VLM bbox/定位、depth 反投影、VLM/GT verification 对照；开放域检测、自动换视角、完整 scene narration 降级。 |
| Agent Decision Engine | 降低“自主性”，保留实验探针 | 不做开放式 Agent。拆成 H1 parser、H2 planner、H4 replanner 三个可单测能力点。澄清对话、自由任务分解、长期上下文延后。 |
| Motion Control | 降低复杂度 | 只保留最小稳定原语：IK + 插值 + grasp/place success signal + timeout/collision。RRT、PRM、力控、安全监控完整体系延后。 |

还应新增一个一等模块：**Experiment/Evaluation Harness**。它在原 6 模块里没有明确位置，但对 V1.0 是 P0：负责 YAML bundle、预算准入、trial 编排、Wilson CI、failure taxonomy、summary 文件输出。

3. **Q3：当前模块拆分是否支持隔离实验**

结论：**模块名称大体可复用，但当前运行时分解不支持严格隔离实验，需要重切接口。**

当前 `TaskExecutor.execute(task)` 的闭环设计把 VLM 感知、LLM 分解、工具规划、运动执行、VLM 验证、LLM 重规划串在一起。这适合 demo，不适合 H3/H1/H2/H4+H5 分段验证。V1.0 应改成以下实验接口：

```text
SceneFixture
  -> H3Runner: image/depth + target -> VLM locate -> compare GT

InstructionFixture + FrozenStateContext
  -> H1Runner: instruction + state -> StructuredTask -> compare gold

StructuredTask + ToolCatalog
  -> H2Runner: tool plan -> schema/ref/world validity check

ToolPlan + ExecutorVariant + PerceptionVariant + VerifierVariant
  -> H4Runner: execute closed loop -> ExecutionTrace

ExecutionTrace + GT + failure taxonomy
  -> H5Attributor: post-hoc attribution, 0 API calls
```

关键边界调整：

- `ToolRegistry` 分成 **Agent tool catalog** 和 **infra service registry**。
- H1/H2 默认使用冻结输入，不依赖实时 MuJoCo loop。
- H4 才进入在线闭环，并且 variant 明确区分 `stop_on_fail`、`fixed_retry`、`llm_replan`。
- H5 只消费 H4 trace，不再调用 LLM/VLM。
- 每一段都必须能使用 oracle 替代上游输出，否则无法判断失败来自上游还是本段。

## Evidence and Rationale

现有文档本身已经给出裁剪依据：

- V1.0 已被阶段承诺定义为“评估平台，不是 demo”，且有 800 API call 硬上限：[core-commitments.md](/root/ros_project/src/robot_agent/debates/robot-agent-v1-prd/core-commitments.md:7)。
- Phase 2 已确定 single-pass batch workflow、固定执行顺序和文件输出：[consensus.md](/root/ros_project/src/robot_agent/debates/robot-agent-v1-prd/phases/02-researcher-workflow/consensus.md:8)。
- 原 13 工具清单混合了 Agent 工具和系统工具：[design.md](/root/ros_project/src/robot_agent/design.md:173)。
- 原感知需求已说明 MuJoCo 精确状态用于交叉验证 VLM，而不是 Agent 主路径：[spec.md](/root/ros_project/src/robot_agent/spec.md:68)。
- 原运动设计已把 IK + 插值定义为 MVP 保底、RRT 放到 V1.1：[design.md](/root/ros_project/src/robot_agent/design.md:240)。
- 原闭环 TaskExecutor 是 demo 式一体化主循环，正是需要拆开的地方：[design.md](/root/ros_project/src/robot_agent/design.md:314)。

## Trade-offs Acknowledged

- 裁掉 `detect_objects` / `describe_scene` 会降低任务开放性，但换来更清晰的 H3/H1/H2 隔离。
- 不把 `verify_result` 暴露给 Agent，会让 H2 工具规划空间更小，但能把“规划能力”和“闭环策略”分开测。
- 降低运动控制复杂度可能低估真实任务成功率，但能减少 MOTION 类噪声，保护 LLM/VLM 归因质量。
- 延后 `save_state/load_state` 会牺牲部分 debug 便利；前提是 scene seed + reset 能保证 trial 可复现。
- 新增 Experiment/Evaluation Harness 会改变原 6 模块结构，但这是 V1.0 从 demo 转为 evaluation platform 的必要代价。