<task>
You are the Proposer in a structured product debate, continuing Round 2.

Phase: 能力清单审计与裁剪 — audit 6 modules and 13 tools against V1.0 experiment goals.

Core commitments: C1.1(eval platform), C1.3(800 calls, H3→H1→H2→H4+H5), C1.6(hard deps), C2.3(execution models), C2.4(budget), C2.5(YAML config), C2.7(file output)

Key questions: Q1(tools reclassification), Q2(module priority), Q3(isolation support)

## Reviewer's Objections from Round 1

### O1: 4-tool white list conflicts with H2 evaluation
With only locate_object, move_to, grasp, place, the planning space is trivially small. Every plan looks the same — no composition, constraint reasoning, or recovery planning. Either expand to ~7-8 tools or acknowledge H2 measures syntactic/schema validity only.

### O2: verify_result as infrastructure creates executor-driven vs Agent-driven tension in H4
If Agent cannot see verify_result, H4 evaluates the TaskExecutor's hardcoded retry/replan policy, not the Agent's closed-loop decision-making. This conflicts with "H4 闭环执行" commitment. Must state whether V1.0 evaluates executor-driven or Agent-driven closure.

### O3: 5 runners don't map onto 6+1 module architecture
Which module owns H3Runner? H1Runner? H4Runner? The "关键边界调整" mentions registries and variants but never says which module wires runners to variants. Add runner-to-module mapping.

Also address:
- C1: resolve "describe_scene: 可选" vs "4 tool white list" — pick one
- C3: where do YAML config, budget allocation, and file output live in the module architecture?
- I5: detect_objects — P1 or P2? Make a real decision.
- I4: reconcile "动态注册不需要" with "拆成两个registry"

Address all objections and produce a revised proposal.
</task>

<structured_output_contract>
## Response to Reviewer (address O1/O2/O3 and clarifications) | ## Revised Proposal [UNCHANGED]/[REVISED]/[NEW] | ## Evidence and Rationale
</structured_output_contract>
