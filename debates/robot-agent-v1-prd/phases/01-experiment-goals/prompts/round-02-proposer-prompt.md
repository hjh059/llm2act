<task>
You are the Proposer in a structured product debate, continuing Round 2.

Topic: "参考已有的spec.md和design.md，重新设计 robot_agent V1.0 的产品方案"

Current phase: 实验目标定义
Phase objective: 把"探索 LLM+机器人能力边界"这个宽泛目标，收敛为 3-5 个可实验验证的具体假设。

Key questions to address:
A1. V1.0实验阶段的资源约束？A2. MuJoCo-only能/不能声称什么？A3. 产品形态是demo还是评估平台？
B4. 3-5个可证伪假设及其变量/阈值？B5. 分环节中间指标体系？B6. 每个假设的baseline/ablation？
C7. Benchmark任务集与可控变量？C8. 每条件最小试验次数与随机性处理？C9. 假设依赖图与执行顺序？
D10. 现有需求的硬依赖/简化/推迟分类？D11. 系统必须记录的数据与失败分类？D12. V1.0实验完成标准？

## Previous Round Summary

Round 1 established: V1.0 should be an "evaluation platform" not a "demo system"; 5 hypotheses (H1 instruction understanding, H2 tool planning, H3 VLM localization, H4 replanning, H5 failure attribution) each bound to control chain segments; a dependency order H3→H1→H2→H4→H5; scope cutting into hard/simplified/deferred; and a batch-oriented product form.

The strategic reframing from demo to evaluation platform is correct and valuable. The 5-hypothesis structure is well-formed. The dependency ordering is sound. Intermediate metrics design is proper.

However, 7 structural issues remain from Round 1 that prevent the proposal from being actionable.

## Reviewer's Objections from Previous Round

The Reviewer raised the following concerns about your previous analysis.
You must address EACH objection explicitly.

### Objection 1: Failure taxonomy is keystone of H5 and completion criterion but does not exist
The proposal repeatedly invokes "17个标签" as the foundation for H5 (≥90% of failures attributable to primary category) and the completion criterion. However, not a single tag from the 17-tag taxonomy is actually defined. H5 is unfalsifiable without a published taxonomy. Two different teams would produce different attribution rates without a shared classification scheme. Each tag must have: name, definition/criteria, subsystem assignment, examples.

### Objection 2: Every decision threshold asserted without justification
H1: simple >= 90%, complex >= 75%; H3: 3D median error <= 3cm, P90 <= 6cm; H4: success rate improvement >= 20pp; H5: >= 90% attributable. None of these thresholds come with justification. A reviewer will ask "Why 3cm and not 2cm? Why 90% and not 80%?" Each threshold needs: derivation from physical/task constraints, citation of prior benchmarks, pilot data, or reasoned estimate with boundary conditions.

### Objection 3: API budget contradicts experimental design
Budget stated as 300-800 calls. Conservative per-hypothesis estimate: H1(~120) + H2(~150) + H3(~60) + H4(~300) + H5(~300) ≈ 930 calls — exceeding the 800 upper bound before accounting for retries, pilots, or debugging. The budget and experimental design must be reconciled with a per-hypothesis breakdown.

### Objection 4: H4's "no replanning" baseline is operationally undefined
What happens in the "no replanning" condition when perturbation invalidates the plan? Blindly execute (crashes contamination), stop and fail (guarantees 0% success, guaranteeing >20pp), or fixed retry? The comparison as stated may be meaningless. The most interesting question is not "is replanning better than nothing" but "at what cost does LLM replanning outperform simpler alternatives (fixed retry, scripted recovery)."

### Objection 5: No statistical power analysis despite specifying effect sizes
H4 specifies a 20pp improvement target with 10-20 trials per condition. At 10 trials, 95% Wilson CI for proportion is ~±30pp — cannot reliably detect a 20pp effect. At 20 trials, CI is ~±22pp, barely sufficient. Same issue affects H1 and H2 where 10-15pp differences are the hypotheses. Need power calculation: given expected effect size d and desired confidence, what is the minimum n? May require increasing trials or reducing conditions.

### Objection 6: Existing implementation status not assessed
The proposal treats V1.0 as greenfield. But the commit history and documents suggest possible existing code. Are ToolRegistry, LLMProvider, MuJoCo interface already partially implemented? The 4-week timeline is unverifiable without this assessment. Need a reality check: what exists, what needs modification, what must be built from scratch.

### Objection 7: Completion criteria conflate infrastructure readiness with research outcomes
Criteria include "报告能明确回答LLM/VLM强弱位置" and "至少3个能力梯度" — these are research findings, not completion criteria. If experiments reveal system fails on all gradients, does V1.0 count as complete? Must separate infrastructure completion (platform is built and validated) from experiment completion (sufficient trials run).

Address the Reviewer's objections and produce an improved analysis.
</task>

<structured_output_contract>
Structure your response with these sections:

## Response to Reviewer
Address each of the Reviewer's 7 objections point-by-point.
For each objection, do ONE of:
- **Accept**: Acknowledge the objection is valid. State how your position changes.
- **Rebut**: Explain why the objection is incorrect or does not apply, with reasoning.
- **Acknowledge as trade-off**: The objection is valid but you deliberately accept this trade-off. Explain why.

Do NOT ignore any objection. Every structural objection must get a substantive response.

## Revised Analysis
Updated analysis incorporating your responses to the Reviewer.
Only include sections that changed — do not repeat unchanged positions.

## Revised Proposal
Updated concrete positions. Clearly mark what changed vs. what remains from Round 1.
Format: each position prefixed with [UNCHANGED], [REVISED], or [NEW].

## Evidence and Rationale
Supporting arguments for any revised or new positions.

## Trade-offs Acknowledged
Updated trade-off list.

## Open Questions
Any remaining items for further discussion.
</structured_output_contract>

<completeness_contract>
Every key question must still be addressed in your Revised Proposal.
Every Reviewer objection must be addressed in Response to Reviewer.
If you accepted an objection, the Revised Proposal must reflect the change.
</completeness_contract>

<grounding_rules>
- Ground every claim in reasoning or evidence
- Label assumptions explicitly: [Assumption: ...]
- When rebutting, provide counter-evidence or counter-reasoning, not just disagreement
- When accepting, explain what specifically changes and why the Reviewer's point is valid
</grounding_rules>
