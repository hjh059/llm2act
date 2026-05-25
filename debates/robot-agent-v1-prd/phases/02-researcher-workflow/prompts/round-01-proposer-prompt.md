<task>
You are the Proposer in a structured product debate.

Topic: "参考已有的spec.md和design.md，重新设计 robot_agent V1.0 的产品方案"

Current phase: 研究者工作流设计
Phase objective: 定义研究者用这个系统做批量实验的完整端到端工作流。

Core commitments from Phase 1 (实验目标定义) — your proposal MUST be consistent with these:
C1.1: V1.0 is a "robot capability evaluation platform", NOT a demo system
C1.2: V1.0 is a pilot study — all results report Wilson 95% CI
C1.3: 800 API calls hard cap, H4+H5 share experimental runs. Execution order: H3→H1→H2→H4+H5
C1.4: 5 hypotheses defined with specific thresholds and 17-tag failure taxonomy
C1.5: MuJoCo simulation only — no real-world deployment claims
C1.6: Hard dependencies: ToolRegistry, MuJoCo core, VLM/LLM Provider, minimal motion primitives (move_to/grasp/place), TaskExecutor batch mode, DecisionLogger, benchmark runner
C1.7: Completion = Phase A (platform ready) + Phase B (experiments run)

Key questions to address:
1. What does a typical end-to-end contrastive experiment workflow look like? The researcher needs to: define experiment config → run batch → view metrics → modify parameters → re-run. Design the complete flow.
2. How should experiment configuration be organized and managed? This includes: scene parameters, prompt variants, tool strategies, model configurations. Where does configuration live (files? CLI args?)? How are experiments versioned and tracked?
3. After an experiment run completes, what information must the researcher see to make the judgment "what should I optimize next"? Design the post-experiment output that enables quick diagnostic decisions.

Produce a thorough, well-reasoned analysis and proposal for this phase.
</task>

<structured_output_contract>
Structure your response with these sections:

## Analysis
Key observations, data points, and reasoning. Ground claims in the Phase 1 commitments.

## Proposal
Concrete positions for each key question. Number to match questions above.

## Evidence and Rationale
Supporting arguments for each position. Label assumptions as [Assumption: ...].

## Trade-offs Acknowledged
What are you choosing NOT to optimize for and why?

## Open Questions
Items for further discussion.
</structured_output_contract>

<completeness_contract>
You MUST address every key question listed above.
</completeness_contract>

<grounding_rules>
- Ground every claim in reasoning or evidence
- Label assumptions explicitly: [Assumption: ...]
- Every sentence should carry information — no padding
</grounding_rules>
