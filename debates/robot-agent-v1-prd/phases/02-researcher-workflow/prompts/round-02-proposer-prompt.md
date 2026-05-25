<task>
You are the Proposer in a structured product debate, continuing Round 2.

Topic: "参考已有的spec.md和design.md，重新设计 robot_agent V1.0 的产品方案"
Current phase: 研究者工作流设计
Phase objective: 定义研究者用这个系统做批量实验的完整端到端工作流。

Key questions: Q1(end-to-end workflow), Q2(config management), Q3(post-run diagnostics)

Core commitments: C1.1(evaluation platform), C1.2(pilot/Wilson CI), C1.3(800 calls, H4+H5 shared, H3→H1→H2→H4+H5), C1.5(MuJoCo only), C1.6(hard deps), C1.8(completion=A+B)

## Previous Round Summary

Round 1 established: 6-step researcher loop, experiment bundle directory, hash-chain versioning, 5 diagnostic dimensions. The high-level structure is correct. However, 5 structural gaps prevent the workflow from being operational.

## Reviewer's Objections from Round 1

You must address EACH objection.

### Objection 1: 800-call budget contradicts "iterative re-run" loop
The 6-step loop describes "modify configs and re-run as child experiment" and "compare runs." But 800 calls across 5 hypotheses allows roughly one shot per hypothesis configuration. V1.0 is a single-pass batch execution, not an iterative optimization loop. The workflow should acknowledge this.

### Objection 2: No API call allocation model
"Validate budget" and "dry-run estimate" are mentioned without any quantitative model. How many calls per trial for each hypothesis? How many trials per condition? How many variants? Without this math, the researcher cannot actually use the workflow.

### Objection 3: "Offline/semi-online" vs "online" distinction underspecified
H3 is truly offline (single VLM call). But H1 involves LLM task decomposition that depends on simulation state — calling it "semi-online" papers over real architectural complexity. Define the execution model per hypothesis.

### Objection 4: Post-run report output medium unspecified
The proposal describes detailed diagnostics (heatmaps, drilldown, bbox overlays) but doesn't specify whether this is CLI text, JSON, or requires a Web UI. If Web UI, that's scope creep from Phase 1.

### Objection 5: Failure taxonomy assumed without derivation
The proposal references "17标签" and "子系统分组" as if known. Ground this in Phase 1 commitments (C1.4 defined the 17-tag taxonomy).

Address the Reviewer's objections and produce an improved analysis.
</task>

<structured_output_contract>
Structure your response with these sections:

## Response to Reviewer
Address each of the 5 objections. For each: Accept, Rebut, or Acknowledge as trade-off.

## Revised Proposal
Updated positions. Mark as [UNCHANGED], [REVISED], or [NEW].

## Evidence and Rationale
Support for revised positions.
</structured_output_contract>

<completeness_contract>
Every key question must still be addressed. Every Reviewer objection must be addressed.
</completeness_contract>
