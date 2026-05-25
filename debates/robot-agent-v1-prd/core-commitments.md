# 核心承诺

> 每次阶段完成后从中提取的核心立场，作为后续阶段的回溯锚点。

## C1: 实验目标定义

C1.1 V1.0 产品形态为"机器人能力评估平台"，非"机器人控制 demo 系统"
C1.2 V1.0 定位为 pilot study，所有实验结果用 Wilson 95% CI 报告
C1.3 API 预算硬上限 800 次调用，H4+H5 共享实验运行
C1.4 5 个实验假设执行顺序：H3→H1→H2→H4+H5
C1.5 V1.0 仅基于 MuJoCo 仿真，结论不声称真实世界可靠性或 Sim2Real 可迁移性
C1.6 范围：硬依赖含 ToolRegistry、MuJoCo、VLM/LLM Provider、最小运动原语、TaskExecutor、DecisionLogger、benchmark runner
C1.7 使用 17 标签失败分类法，chain-order 优先规则，每失败一个主标签
C1.8 完成标准：Phase A（平台就绪）+ Phase B（实验跑完），Phase C（分析）可跨版本延续

## C2: 研究者工作流设计

C2.1 V1.0 为 single-pass registered batch execution，非迭代优化循环
C2.2 预算准入规则：planned + retries(70) + probes(10) + reserve(30) ≤ 800；per-trial 准入：spent + worst_case ≤ 800
C2.3 执行模型：H3 离线感知 / H1 状态条件离线 / H2 离线规划 / H4 在线闭环 / H5 后验归因（0 API calls）
C2.4 默认预算分配：H3=90, H1=120, H2=160, H4+H5=320, retries=70, probes=10, reserve=30
C2.5 配置以 YAML experiment bundle 管理，版本追踪包含 manifest/prompt/scene/model hash + git_sha + taxonomy_version
C2.6 CLI 入口：run_benchmark --config manifest.yaml --dry-run --max-calls 800，不支持 --resume
C2.7 输出为纯文件（summary.md + CSV/JSON + artifacts/），无 Web UI
C2.8 诊断维度包含：hypothesis verdict + Wilson 95% CI + variant comparison + failure taxonomy breakdown + bottleneck ranking + trial drilldown

## C3: 能力清单审计与裁剪

C3.1 Agent 可见工具白名单（7个）：describe_scene, locate_object, get_robot_state, move_to, grasp, place, verify_result
C3.2 基础设施工具（3个，不暴露Agent）：render_image, reset_env, get_object_state
C3.3 延后工具（3个）：detect_objects(P1), save_state(P2), load_state(P2)
C3.4 verify_result 拆分为 Agent-visible（Agent 决策用）和 Infra TrialScorer（系统打分/H5归因用）
C3.5 模块体系调整为 7 模块：新增 Experiment/Evaluation Harness（YAML bundle、runner编排、budget ledger、Wilson CI、taxonomy、文件输出）
C3.6 Agent Decision Engine 收窄为 H1 parser + H2 planner + H4 replanner，不做开放式自主 Agent
C3.7 Motion Control 仅保留稳定IK+插值+grasp/place + timeout/collision，不含高级规划
C3.8 Batch Execution & Trace（原 Closed-Loop Feedback）：TaskExecutor + policy variants + trace schema + DecisionLogger
