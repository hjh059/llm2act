# Phase 3 Consensus: 能力清单审计与裁剪

> 达成轮次：2

## Agreed Positions

### A. 工具重分类（7 Agent + 3 Infra + 3 Deferred）

**Agent 可见工具（P0，7个）**：describe_scene, locate_object, get_robot_state, move_to, grasp, place, verify_result
- H2 评估三类有效性：schema validity、world/precondition validity、composition validity
- verify_result 拆为两个语义面：Agent-visible（Agent 决策）和 Infra TrialScorer（系统打分/H5 归因）

**基础设施工具（P0，不暴露给 Agent）**：render_image, reset_env, get_object_state
- get_object_state 仅用于 H3 GT 对照、H5 归因和成功判定

**延后工具**：detect_objects(P1), save_state(P2), load_state(P2)

### B. 模块体系（原 6 模块 → 调整为 7 模块）

| 模块 | 优先级 | V1.0 范围 |
|------|--------|----------|
| Experiment/Evaluation Harness | P0 NEW | YAML bundle、runner 编排、variants、预算 ledger、Wilson CI、taxonomy、文件输出 |
| Tool Framework | P0 收窄 | 静态 AgentToolCatalog + InfraServiceRegistry（preflight 构建），schema 校验 |
| Agent Decision Engine | P0 收窄 | H1 parser、H2 planner、H4 replanner；不做开放式自主 Agent |
| Perception System | P0/P1 | P0: describe/locate/verify；P1: detect_objects；不做 active vision |
| Simulation Integration | P0 | MuJoCo-only fixtures、reset、render、GT、artifacts；不含 Sim2Real |
| Motion Control | P0 收窄 | 稳定 IK+插值+grasp/place，timeout/collision 信号；不含高级规划 |
| Batch Execution & Trace | P0 重命名 | 原 Closed-Loop Feedback → TaskExecutor + policy variants + trace schema + DecisionLogger |

### C. 隔离实验架构
- Runner 归属：Experiment/Evaluation Harness 编排，各模块提供能力
- H3/H1/H2 为隔离离线 runner（冻结 fixtures）
- H4 为唯一在线闭环 runner，H5 消费 H4 traces（0 API calls）
- H2 默认使用 gold structured tasks；H4 可选 oracle/perception variants
- 阶段间输出用于诊断和 cascade analysis，不作为证明前提

## Open Items

### O3.1: Harness 边界与 fixture contracts
Harness 当前汇集所有 runner ownership——有 god-module 风险。Phase 4 应明确各 runner 的 fixture contract 以及 Harness 的 orchestration-only 边界。

### O3.2: H4 llm_replan 的自主性边界
"no open-ended autonomy" 与 llm_replan 语义存在张力。Phase 4 应定义 Agent 在哪个自由度内 replan。

### O3.3: 指标模块归属
metrics writer 当前无明确模块归属。由 Phase 4 承接。
