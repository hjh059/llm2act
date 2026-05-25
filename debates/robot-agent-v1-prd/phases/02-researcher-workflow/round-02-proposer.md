## Response to Reviewer

### Objection 1: 800-call budget contradicts iterative re-run loop

**Accept.** Round 1 的 “edit configs → re-run as child experiment → compare runs” 不应作为 V1.0 主工作流。V1.0 是 **single-pass registered batch execution**，不是 prompt/策略迭代优化平台。

修订：研究者在正式运行前冻结 trial set、variants、budget 和模型配置；正式运行只跑一次。诊断后的配置修改属于 Phase C 或 V1.1，不计入 V1.0 完成路径。`parent_run_id` 只用于无效运行修复或后续版本追踪，不鼓励在 800 calls 内反复调参。

### Objection 2: No API call allocation model

**Accept.** 必须把预算变成公式和默认分配。

V1.0 默认预算模型：

| 模块 | trial / condition | variants / conditions | calls / trial | capped calls |
|---|---:|---:|---:|---:|
| H3 VLM 定位 | 30 per difficulty | 3 difficulties | 1 VLM | 90 |
| H1 指令理解 | 60 simple + 60 complex | 1 | 1 LLM | 120 |
| H2 工具规划 | 80 paired tasks | 2 variants | 1 LLM | 160 |
| H4+H5 闭环/归因 | 20 paired tasks | 3 conditions | see below | 320 |
| API retry reserve | - | - | - | 70 |
| model health/preflight probes | - | - | - | 10 |
| hard reserve | - | - | - | 30 |
| **Total** | - | - | - | **800** |

H4 capped calls:

| H4 condition | Per-trial cap |
|---|---:|
| `stop_on_fail` | initial VLM locate 1 + LLM plan 1 + VLM verify 1 = 3 |
| `fixed_retry` | base 3 + one extra VLM verify = 4 |
| `llm_replan` | base 3 + up to 2 replans × (VLM re-perceive 1 + LLM replan 1 + VLM verify 1) = 9 |

So H4+H5 cap = `20×3 + 20×4 + 20×9 = 320` calls. H5 consumes H4 traces and adds **0 API calls**.

Preflight uses:

```text
estimated_calls = Σ(trials × variants × calls_per_trial_cap) + reserved_retries + probes
block if estimated_calls > 800
```

Runtime ledger also blocks a new trial if `spent_calls + next_trial_cap > 800`.

### Objection 3: Offline/semi-online vs online distinction underspecified

**Accept.** “Semi-online” is too vague. Replace with explicit execution models:

| Hypothesis | Execution model | API behavior | Simulation behavior |
|---|---|---|---|
| H3 | offline perception evaluation | 1 VLM call per frozen rendered image | MuJoCo only renders and provides GT; no stepping |
| H1 | state-conditioned offline LLM evaluation | 1 LLM call per instruction | uses frozen scene snapshot/object list; no tool execution |
| H2 | offline planning evaluation | 1 LLM call per task per variant | uses frozen ToolRegistry + scene facts; validation is local |
| H4 | online closed-loop execution | VLM/LLM interleaved with execution, capped replans | TaskExecutor steps MuJoCo and records traces |
| H5 | offline post-hoc attribution | 0 API calls | consumes H4 logs and artifacts |

This keeps H1 honest: it is not pure text-only offline; it is **state-conditioned offline**. It depends on simulation state, but the state is frozen before the LLM call and does not evolve during the trial.

### Objection 4: Post-run report output medium unspecified

**Accept.** V1.0 does **not** require Web UI.

Post-run output medium is file-based:

```text
runs/<date>-<experiment_id>-<run_id>/
  summary.md
  metrics.json
  metrics.csv
  trials.jsonl
  failures.csv
  cost.json
  artifacts/
    screenshots/
    bbox_overlays/
    replays/
```

CLI only prints run status, budget usage, verdict summary, and the path to `summary.md`. Heatmaps are Markdown/CSV tables. Bbox overlays are generated PNG artifacts linked from `summary.md` and `trials.jsonl`. No dashboard, no web server.

### Objection 5: Failure taxonomy assumed without derivation

**Accept.** The workflow must ground failure attribution in Phase 1’s 17-tag taxonomy, not imply a new taxonomy.

V1.0 uses the Phase 1 taxonomy: LLM 6, VLM 5, Motion 4, Infra 1, Unknown 1. Each failed trial receives exactly one primary tag using chain-order precedence. H5’s metric is:

```text
attribution_coverage = failures_with_non_UNKNOWN_primary_tag / total_failures
target >= 90%
```

If `UNKNOWN > 10%`, H5 verdict is `not_supported` and the report points to logging/taxonomy gaps, not model capability.

## Revised Proposal

### [REVISED] Q1: End-to-End Researcher Workflow

V1.0 researcher workflow is:

1. Define experiment bundle: select H3→H1→H2→H4+H5 suite, fixed trial sets, variants, model config, taxonomy version, and budget cap.
2. Run preflight: validate YAML schemas, MuJoCo scene load, prompt variables, ToolRegistry availability, model health, and capped API budget.
3. Freeze run: write `manifest_hash`, `prompt_hash`, `scene_hash`, `model_config_hash`, `git_sha`, and `taxonomy_version`.
4. Execute batch once in fixed order:
   `H3 offline perception → H1 state-conditioned offline LLM → H2 offline planning → H4 online closed-loop → H5 post-hoc attribution`.
5. Write append-only logs and artifacts for every trial.
6. Generate `summary.md`, metrics files, failure tables, and drilldown indexes.
7. Mark V1.0 complete when Phase A platform is ready and Phase B registered batch finishes with complete logs. Hypotheses may be supported, not supported, or inconclusive.

### [REVISED] Q2: Config Management

Experiment bundle remains YAML/file-based, but versioning is now provenance, not an iteration system.

```text
experiments/<experiment_id>/
  manifest.yaml        # suite, order, budget, outputs
  scenes.yaml          # MuJoCo model, camera, objects, seeds, GT
  instructions.yaml    # natural language tasks and gold labels
  variants.yaml        # H2 schema/free, H4 replan/fixed/stop
  models.yaml          # LLM/VLM provider, model version, timeout, retry cap
  metrics.yaml         # thresholds and Wilson CI settings
  taxonomy.yaml        # Phase 1 17-tag taxonomy version
  prompts/
```

CLI accepts only run controls:

```text
run_benchmark --config manifest.yaml --dry-run --max-calls 800 --resume
```

Scientific variables live in YAML, not CLI flags.

### [REVISED] Q3: Post-Run Diagnostics

`summary.md` must answer:

1. Does each hypothesis pass its threshold?
2. What is the uncertainty? Use Wilson 95% CI for proportion metrics.
3. Which subsystem is the bottleneck?
4. Which representative trials should the researcher inspect?
5. Did the run stay within the 800-call cap?

Required diagnostic sections:

- hypothesis verdict table
- budget ledger and actual calls by hypothesis
- H2/H4 variant comparison
- failure taxonomy breakdown using the 17 tags
- bottleneck ranking
- trial drilldown index with links to screenshots, bbox overlays, tool calls, LLM/VLM outputs, GT comparisons, and primary failure tag

### [UNCHANGED] Product Positioning

V1.0 remains a robot capability evaluation platform, not a demo system. MuJoCo-only evidence cannot claim real-world reliability or Sim2Real transfer. Hard dependencies remain ToolRegistry, MuJoCo, LLM/VLM Provider, minimal motion primitives, TaskExecutor batch mode, DecisionLogger, and benchmark runner.

### [NEW] Budget Admission Rule

A run is admissible only if:

```text
planned_cap_calls + retry_reserve + health_probe_calls + hard_reserve <= 800
```

A trial is admissible only if:

```text
spent_calls + trial_worst_case_cap <= 800
```

This prevents a path-dependent H4 run from consuming the budget needed to finish later paired conditions.

## Evidence and Rationale

`spec.md` and `design.md` already define the reusable technical spine: MuJoCo state/rendering, VLM perception, LLM task decomposition, ToolRegistry, motion primitives, closed-loop TaskExecutor, and structured DecisionLogger. The revised workflow wraps those capabilities into a benchmark runner.

The 800-call cap forces V1.0 to be a registered pilot batch, not an iterative optimizer. The proposed allocation gives H1/H2 enough offline samples, keeps H4 at 20 paired tasks per condition, and makes H5 free by deriving attribution from H4 traces.

The file-based report avoids Web UI scope creep while still supporting real diagnosis through Markdown, JSON/CSV, screenshots, overlays, and trial-level logs.