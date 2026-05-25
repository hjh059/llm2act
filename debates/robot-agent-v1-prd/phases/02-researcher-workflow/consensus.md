# Phase 2 Consensus: 研究者工作流设计

> 达成轮次：2

## Agreed Positions

### A. 工作流
- V1.0 为 **single-pass registered batch execution**，非迭代优化循环
- 7步流程：定义 experiment bundle → preflight → 冻结 run → 按序执行 batch → 写日志 → 生成诊断产物 → 标记完成
- 执行顺序固定：H3(离线感知) → H1(状态条件离线LLM) → H2(离线规划) → H4(在线闭环) → H5(后验归因)
- **预算准入规则**：planned + retries + probes + reserve ≤ 800；每 trial admitted 仅当 spent + worst_case_cap ≤ 800

### B. API 预算分配
| 模块 | 调用上限 | 每trial调用 |
|------|---------|-----------|
| H3 VLM定位 | 90 | 1 VLM |
| H1 指令理解 | 120 | 1 LLM |
| H2 工具规划 | 160 | 1 LLM |
| H4+H5 闭环/归因 | 320 | stop_on_fail:3, fixed_retry:4, llm_replan:9 |
| API重试 | 70 | - |
| 健康探测 | 10 | - |
| 硬预留 | 30 | - |

- H5 消费 H4 traces，**零额外 API 调用**
- H4 每 trial 步数及调用数：需在 Phase 4 中明确定义（见 Open Item O2）

### C. 配置管理
- Experiment bundle 结构：manifest.yaml + scenes.yaml + instructions.yaml + variants.yaml + models.yaml + metrics.yaml + taxonomy.yaml + prompts/
- 版本追踪：manifest_hash + prompt_hash + scene_hash + model_config_hash + git_sha + taxonomy_version
- CLI 入口：`run_benchmark --config manifest.yaml --dry-run --max-calls 800`（不支持 --resume，单次运行不做断点续跑）

### D. 输出诊断
- 输出介质：纯文件（summary.md + metrics.json/csv + trials.jsonl + failures.csv + cost.json + artifacts/）
- summary.md 回答：假设是否通过、不确定性（Wilson 95% CI）、瓶颈子系统、代表性失败样本、预算使用
- 诊断维度：verdict table + budget ledger + variant comparison + failure taxonomy breakdown + bottleneck ranking + trial drilldown index

## Open Items

### O2.1: H4 闭环交互步数与调用数对应关系
Phase 2 预算模型假设 H4 stop_on_fail 每 trial 3 calls。若实际多步闭环（5步则 5×3=15 calls），H4 预算需重算。由 Phase 4 根据最终任务粒度确定。

### O2.2: H5 归因算法
Phase 2 仅规定了 H5 的输入（H4 traces）和输出（≥90% attribution），未定义归因算法（规则匹配？启发式分类？）。由 Phase 4（指标体系）承接。

### O2.3: 中程预算耗尽处理
若运行中 API 故障致重试预算耗尽，是 abort 整个 run 还是仅停止当前 trial？由 Phase 4 确定。

### O2.4: H3→H1→H2 数据依赖语义
Phase 2 明确了执行顺序但未定义阶段间数据接口。由 Phase 3（能力清单审计）承接。
