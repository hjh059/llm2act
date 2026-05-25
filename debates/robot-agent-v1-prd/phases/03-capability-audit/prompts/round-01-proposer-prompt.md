<task>
You are the Proposer in a structured product debate.

Topic: "参考已有的spec.md和design.md，重新设计 robot_agent V1.0 的产品方案"

Current phase: 能力清单审计与裁剪
Phase objective: 以"支撑实验"为尺子，重新审视 spec.md 中的 6 大模块和 13 个 MVP 工具，确定 V1.0 的真实依赖。

Core commitments from Phases 1-2:
- C1.1: V1.0 = evaluation platform, not demo
- C1.2: Pilot study, Wilson 95% CI
- C1.3: 800 API calls, H4+H5 shared, H3→H1→H2→H4+H5
- C1.6: Hard deps: ToolRegistry, MuJoCo, VLM/LLM Provider, minimal motion, TaskExecutor batch, DecisionLogger, benchmark runner
- C2.3: Execution models: H3 offline / H1 state-conditioned offline / H2 offline / H4 online closed-loop / H5 post-hoc attribution
- C2.4: Budget: H3=90, H1=120, H2=160, H4+H5=320
- C2.5: YAML experiment bundle config
- C2.7: File-based output, no Web UI

Existing system from spec.md/design.md — 6 modules with 13 MVP tools:
1. **Agent Decision Engine** — instruction understanding, task decomposition, tool planning, error replanning
2. **Tool Framework (ToolRegistry)** — 13 tools: detect_objects, locate_object, describe_scene, move_to, grasp, place, get_robot_state, get_object_state, reset_env, save_state, load_state, render_image, verify_result
3. **Perception System** — VLMProvider (scene understand, 2D locate, verify), DepthProcessor, CameraIntrinsics
4. **Motion Control** — MotionPlanner (IK+interpolation, RRT future), MotionExecutor, SafetyMonitor, grasp/place
5. **Simulation Integration** — MuJoCoEnvironment (load/reset/step/render/save/load), EnvironmentProvider abstraction
6. **Closed-Loop Feedback** — TaskExecutor, ExecutionMonitor, DecisionLogger

Key questions to address:
Q1. Which of the 13 tools are hard dependencies for running H1-H5 experiments, which are infrastructure (used by the system not the Agent), and which are deferrable? Re-classify against experiment needs, not original spec intent.
Q2. Which of the 6 modules should have their priority raised or lowered given Phase 1's experiment goals? Which modules are over-designed for what V1.0 actually needs?
Q3. Does the current module decomposition support isolation experiments (testing one link segment at a time) as required by the H3→H1→H2→H4+H5 execution order?

Produce a thorough, well-reasoned analysis and proposal.
</task>

<structured_output_contract>
## Analysis | ## Proposal (numbered by question) | ## Evidence and Rationale | ## Trade-offs Acknowledged
</structured_output_contract>

<completeness_contract>Address all 3 key questions.</completeness_contract>
