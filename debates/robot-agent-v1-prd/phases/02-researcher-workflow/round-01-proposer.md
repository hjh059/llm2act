## Analysis

V1.0 的工作流必须从“执行一个机器人任务”改为“管理一组可复现实验”。Phase 1 已确定产品是机器人能力评估平台，核心产出是 H1-H5 的量化结论，而不是单次自然语言任务是否成功。

现有 `spec.md` / `design.md` 的可复用资产是链路拆分能力：LLM 指令理解、任务分解、工具规划、VLM 定位、MuJoCo ground truth、运动原语、结果验证、DecisionLogger。V1.0 工作流应把这些模块包装成 benchmark runner，而不是优先做交互式 CLI 或 demo UI。

实验执行顺序必须固定为 H3→H1→H2→H4+H5，因为 H3 的感知误差会影响在线任务解释，H1/H2 的离线结果能先隔离 LLM 能力，H4 的闭环运行同时产生 H5 所需失败样本。

800 API calls 是硬约束，所以工作流必须内建预算检查、dry-run 估算、run ledger 和超额阻断。H4+H5 共享运行不是优化项，而是预算成立的前提。

所有成功率、字段准确率、首次可执行率、失败归因覆盖率都必须输出 Wilson 95% CI，因为 Phase 1 把 V1.0 定位为 pilot study，不能只给点估计。

配置必须外部化并版本化，因为目标用户是研究者，主要循环是“改场景、prompt、策略、模型配置后再跑对照”。硬编码会破坏复现和对比。

## Proposal

1. 典型端到端对比实验工作流

建议定义一个固定的 researcher loop：`select hypothesis → freeze trial set → define variants → validate budget → run batch → inspect diagnostics → edit configs → re-run as child experiment → compare runs`。

第一步是选择实验目标：研究者从 H3/H1/H2/H4+H5 中选择一个或多个 hypothesis，系统自动加载对应任务梯度、指标、baseline 和阈值。例：H2 自动生成 `schema_constrained` vs `free_prompt` 两个条件；H4 自动生成 `llm_replan` / `fixed_retry` / `stop_on_fail` 三个条件。

第二步是冻结 trial set：同一批 `scene_id + instruction_id + seed + perturbation` 必须被所有 variants 共用。对比实验默认使用 paired trials，避免“不同场景造成的差异”被误读成策略差异。

第三步是运行 preflight：校验 YAML schema、MuJoCo scene 可加载、prompt 变量完整、工具策略合法、模型配置可用、预计 API calls 不超过剩余预算。preflight 必须输出 `estimated_calls_by_hypothesis` 和 `blocked_if_exceeds_800=true`。

第四步是 batch run：runner 按 Phase 1 顺序执行，H3/H1/H2 优先跑离线或半在线评估，H4 在线闭环运行，H5 只消费 H4 的 execution traces 和 failure tags。每个 trial 产生结构化日志、截图/渲染引用、工具调用记录、模型输入输出、cost 和主失败标签。

第五步是 post-run report：系统自动生成 run summary、hypothesis verdict、Wilson CI、variant comparison、failure taxonomy breakdown、top bottlenecks 和 trial drilldown 索引。研究者不应先翻原始日志，而应先看到“哪个环节离阈值最远”。

第六步是修改参数并 re-run：研究者只改配置文件，例如 prompt variant、scene difficulty、tool strategy 或 model config。新 run 必须记录 `parent_run_id`，并与父 run 自动比较，而不是覆盖旧结果。

2. 实验配置组织与管理

建议引入“experiment bundle”目录，而不是散落 CLI 参数。推荐结构：

```text
experiments/
  h2_tool_planning_schema_v1/
    manifest.yaml
    scenes.yaml
    instructions.yaml
    variants.yaml
    models.yaml
    prompts/
      parse_task_v1.md
      plan_tools_schema_v1.md
      plan_tools_free_v1.md
    expected/
      gold_tasks.yaml
      gold_tool_sequences.yaml
```

`manifest.yaml` 是入口文件，声明 hypothesis、trial matrix、variant matrix、budget limit、metrics profile、failure taxonomy version 和输出目录。CLI 只接收 `--config manifest.yaml`、`--dry-run`、`--max-calls`、`--resume`、`--only-variant` 这类运行控制参数，不承载科学变量。

`scenes.yaml` 管理 MuJoCo 场景参数：模型路径、相机、物体集合、物体初始 pose、遮挡等级、同类干扰数量、扰动策略、随机 seed。H3 必须包含 MuJoCo ground truth 和 VLM 观测条件，保证 2D/3D 定位误差可计算。

`instructions.yaml` 管理自然语言任务和 gold labels：简单/复杂等级、目标对象、动作、目标位置、歧义标记、期望结构化字段。H1/H2 依赖这个文件做字段准确率和工具序列对比。

`variants.yaml` 管理对照条件：prompt variant、tool strategy、perception source、replanning mode、schema mode、retry policy。H4 的三个条件必须在这里显式定义，避免“无重规划 baseline”语义漂移。

`models.yaml` 管理 LLM/VLM provider：model name、temperature、max tokens、timeout、retry、API endpoint alias。每次 run 必须记录实际返回的 model identifier、时间戳和 config hash，因为 API 模型可能在 7-8 周内变化。

版本追踪建议使用三层 ID：`experiment_id` 表示研究问题，`config_version` 表示实验设计版本，`run_id` 表示一次执行实例。每个 run 记录 `git_sha + manifest_hash + prompt_hash + scene_hash + model_config_hash + taxonomy_version + parent_run_id`。

运行产物写入 `runs/<date>-<experiment_id>-<run_id>/`，包含 `summary.md`、`metrics.json`、`metrics.csv`、`trials.jsonl`、`failures.csv`、`cost.json`、`artifacts/`。原始日志 append-only，rerun 只能生成新目录。

3. 实验完成后的诊断输出

post-run 首页必须回答三个问题：是否支持假设、差距在哪里、下一步优先优化什么。建议报告顶部固定显示 hypothesis verdict：`supported / not_supported / inconclusive`，并列出核心指标、阈值、Wilson 95% CI 和样本量。

报告必须有 variant comparison 表。H2 示例字段：`schema_constrained 首次可执行率`、`free_prompt 首次可执行率`、`difference_pp`、`Wilson CI`、`LLM-PARSE/LLM-PARAM 占比`。H4 示例字段：`llm_replan`、`fixed_retry`、`stop_on_fail` 的成功率、恢复成功率、平均额外 API calls、重复失败率。

报告必须有 failure attribution heatmap：17 标签按 LLM/VLM/Motion/Infra/Unknown 分组，显示数量、占比、涉及 variants、涉及 scene difficulty。H5 的核心视图是“≥90% 失败是否能归入主标签”，UNKNOWN 超过 10% 时应把优化建议指向日志/分类体系，而不是模型能力。

报告必须有 bottleneck ranking。排序规则建议为：先看是否阻断假设判定，再看离阈值差距，再看失败占比，再看是否可通过配置调整验证。例：H3 中 `VLM-LOCAL-3D P90 >10cm` 优先级高于少量 `MOTION-PLACE`，因为感知误差会污染后续 H4 解释。

报告必须支持 trial drilldown：每个失败 trial 展示 instruction、scene snapshot、LLM output、VLM bbox、3D estimate vs GT、tool calls、motion result、validation result、primary failure tag、chain-order attribution reason。研究者需要能从汇总表直接跳到代表性失败样本。

报告必须输出 next-experiment suggestions，但建议是规则化诊断，不是自动调参。例：`LLM-PARSE/LLM-FIELD 高 → 优先改结构化输出 prompt 或 schema`；`VLM-LOCAL-2D 高 → 优先改视觉 prompt/相机视角`；`MOTION-IK/MOTION-EXEC 高 → 先稳定运动原语，否则在线结论不可解释`；`INFRA-TIMEOUT 高 → 先修 runner/timeout 配置`。

## Evidence and Rationale

Phase 1 明确 V1.0 是 evaluation platform，因此 batch runner、配置版本和报告产物比交互 CLI 更核心。现有设计中的 TaskExecutor 和 DecisionLogger 可以保留，但入口应从 `execute_task(task)` 升级为 `run_benchmark(manifest)`。

Phase 1 明确 H3→H1→H2→H4+H5，所以 workflow 不能让研究者任意先跑端到端任务。先跑 H3 能知道 VLM 定位是否达到抓取级精度；否则 H4 失败无法判断是重规划弱还是感知输入错误。

Phase 1 明确 800 API calls 硬上限，所以 preflight 预算估算和 run ledger 是 P0 产品能力。没有预算阻断，研究者可能在调 prompt 时提前耗尽实验配额，导致 H4+H5 无法完成。

Phase 1 明确 Wilson 95% CI，所以报告必须把 CI 与点估计同等展示。pilot study 的可信表达是“估计值 + 不确定性”，不是单一成功率。

现有 `spec.md` 已要求 YAML/Pydantic 配置、MuJoCo 状态、LLM/VLM 配置和 JSON 日志；本提案把这些能力收敛到实验复现，而不是扩大成热更新、多后端自动选择或 Web UI。

[Assumption: 研究者愿意使用 Git 管理 experiment bundle。] 这个假设符合 intent brief 中“配置和 prompt 通过 YAML 等外部文件管理”的使用模式。

[Assumption: V1.0 的主要运行环境是单机本地文件系统。] 因此本阶段建议本地 run registry，而不是引入 MLflow/W&B 之类外部实验平台。

[Assumption: Phase 4 会细化指标计算公式。] 本阶段只规定研究者需要看到哪些诊断输出，不抢先冻结所有 metric implementation。

## Trade-offs Acknowledged

不优先做 Web dashboard。HTML/可视化有价值，但 V1.0 的关键是可复现实验和诊断产物，`summary.md + csv/json + artifacts` 已能支撑研究者决策。

不优先做交互式单任务 demo。单任务 demo 会把注意力拉回“能不能跑通”，而 Phase 1 要回答的是各链路能力边界。

不支持大量 CLI 覆盖科学变量。CLI override 方便但容易制造不可复现实验；科学变量应写入版本化配置文件。

不追求自动调参。V1.0 应输出“下一步该优化哪里”的证据，而不是自动修改 prompt、策略或模型配置。

不把 H5 当普通能力假设处理。H5 更像失败归因基础设施质量目标；本阶段建议在工作流中把它绑定到 H4 共享运行，避免额外消耗 API calls。

## Open Questions

H5 最终应被命名为“第五个实验假设”还是“运营/归因质量门槛”？这会影响报告中的 verdict 分类。

run registry 使用纯文件索引、SQLite，还是接入现有实验追踪工具？V1.0 建议纯文件或 SQLite，但团队协作时可能需要更强查询能力。

模型版本固定策略还需确定：如果 provider 不提供固定 snapshot，至少要记录实际返回 model id、日期和响应元数据。

Phase 4 需要规格化 chain-order precedence rule，否则 17 标签主失败归因可能因标注者不同而变化。