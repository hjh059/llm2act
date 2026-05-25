## Response to Reviewer (address O1/O2/O3 and clarifications)

**O1 accepted.** The 4-tool Agent whitelist is revised to a 7-tool P0 planning catalog:

`describe_scene`, `locate_object`, `get_robot_state`, `move_to`, `grasp`, `place`, `verify_result`

So H2 no longer只测 schema/syntax。H2 应测三类有效性：schema validity、world/precondition validity、composition validity，例如是否先观察/定位再移动，是否在 grasp/place 后验证，是否避免调用 GT-only 工具，是否在状态不确定时插入合理感知步骤。

**O2 accepted and clarified.** V1.0 H4 evaluates **Agent-driven closure in the `llm_replan` condition**. `stop_on_fail` and `fixed_retry` are executor-driven baselines only.

`verify_result` 拆成两个语义面：

- Agent-visible `verify_result`：Agent 可主动调用，用于决定是否 replan。
- Infra `TrialScorer`/success judge：系统固定调用，用于打分、日志、H5 归因，不进入 Agent 工具空间。

因此 executor 不在 `llm_replan` 条件里替 Agent 插入 retry/replan；它只执行 Agent 计划、记录 trace、做最终 scoring。

**O3 accepted.** Runner 统一归属于新增的 **Experiment/Evaluation Harness**，由它读取 YAML bundle、预算、variants，并把各 runner 绑定到具体模块：

| Runner | Owner | Delegates to |
|---|---|---|
| H3Runner | Experiment/Evaluation Harness | Simulation render/GT + Perception locate + Metrics |
| H1Runner | Experiment/Evaluation Harness | Agent Decision Engine parser + frozen fixtures |
| H2Runner | Experiment/Evaluation Harness | Agent planner + Tool Framework validator |
| H4Runner | Experiment/Evaluation Harness | Batch Execution/TaskExecutor + Tool/Perception/Motion/Simulation |
| H5Attributor | Experiment/Evaluation Harness | DecisionLogger traces + taxonomy + metrics writer |

Clarifications:

- C1: `describe_scene` is now **P0 Agent-visible**, not optional.
- C3: YAML config、budget allocation、file output all live in **Experiment/Evaluation Harness**.
- I5: `detect_objects` is **P1**, not P2, but excluded from default 800-call registered batch.
- I4: “two registries” means two static catalogs, not runtime dynamic registration: `AgentToolCatalog` and `InfraServiceRegistry` are built once during preflight.
- H5 “0 API calls” means no LLM/VLM calls; it still needs deterministic/local attribution logic.

## Revised Proposal [REVISED]

Q1 revised tool classification:

| Tool | V1.0 class | Agent visible | Decision |
|---|---:|---:|---|
| `describe_scene` | P0 | yes | Scene-level perception for non-trivial H2/H4 composition. |
| `locate_object` | P0 | yes | H3 target localization and H4 grounding. |
| `get_robot_state` | P0 | yes | Robot proprioception only; no object GT leakage. |
| `move_to` | P0 | yes | Minimal motion primitive. |
| `grasp` | P0 | yes | Pick-place core primitive. |
| `place` | P0 | yes | Pick-place core primitive. |
| `verify_result` | P0 | yes | Agent-driven closure signal in H4; also plan step in H2. |
| `render_image` | P0 infra | no | VLM input artifact. |
| `reset_env` | P0 infra | no | Batch reproducibility. |
| `get_object_state` | P0 infra | no | GT scoring, H3 error, H5 attribution only. |
| `detect_objects` | P1 | optional extension | Useful for open-set perception, not default V1.0. |
| `save_state` | P2 | no | Deferred; deterministic reset is sufficient for V1.0. |
| `load_state` | P2 | no | Deferred with `save_state`. |

Q2 revised module priorities:

| Module | Priority | Revised scope |
|---|---:|---|
| Experiment/Evaluation Harness | P0 new | YAML bundle, runner orchestration, variants, budget ledger, output writer, Wilson CI, taxonomy. |
| Tool Framework | P0 narrowed | Static `AgentToolCatalog` + `InfraServiceRegistry`, schema validation, no dynamic plugin system. |
| Agent Decision Engine | P0 narrowed | H1 parser, H2 planner, H4 replanner; no open-ended autonomous agent. |
| Perception System | P0/P1 | P0: `describe_scene`, `locate_object`, `verify_result`; P1: `detect_objects`; no active vision/multiview/tracking. |
| Simulation Integration | P0 | MuJoCo-only fixtures, reset, render, GT, artifacts; Sim2Real excluded from V1.0. |
| Motion Control | P0 narrowed | Stable IK/interpolation/grasp/place primitives, timeout/collision signals; no advanced planner. |
| Batch Execution & Trace | P0 renamed | Replaces vague Closed-Loop Feedback: TaskExecutor, policy variants, trace schema, DecisionLogger. |

Q3 revised isolation model:

H3/H1/H2 are isolated offline runners over frozen fixtures. H4 is the only online closed-loop runner. H5 consumes H4 traces and adds no API calls.

Stage outputs are not blindly chained as inputs. For isolation, H2 uses gold structured tasks by default, and H4 can use oracle/perception variants. Cross-stage outputs are saved for diagnosis and optional cascade analysis, not required to prove each isolated hypothesis.

## Evidence and Rationale

This revision preserves the agreed commitments: V1.0 remains an evaluation platform, keeps the 800-call cap, uses H3→H1→H2→H4+H5 order, and keeps YAML/file outputs as P0 architecture rather than side concerns.

The main correction is making the Agent tool surface large enough for H2/H4 signal while keeping GT and scoring tools out of the Agent path. That gives H2 meaningful planning/composition tests and lets H4’s `llm_replan` condition measure Agent-driven closure instead of executor policy.