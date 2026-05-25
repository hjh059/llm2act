[FALLBACK PROPOSER: Claude sub-agent used — Codex CLI unavailable due to API auth failure (region not supported). Documented for audit.]

## Response to Reviewer

All 7 objections accepted. Summary:
- **Obj 1**: Full 17-tag failure taxonomy defined with trigger conditions, subsystem owners, and examples
- **Obj 2**: Every threshold now justified (gripper geometry for 3cm/6cm, error compounding for 75%, power analysis for 30pp, infrastructure target for 90%)
- **Obj 3**: Budget reconciled — H4+H5 share runs, H1-H3 offline, total 800 calls with explicit allocation table
- **Obj 4**: H4 baseline redefined as 3 operational conditions: LLM replan vs fixed retry vs stop-on-fail
- **Obj 5**: Power table computed. V1.0 designated as pilot study. H4 target revised from 20pp to 30pp. All results report Wilson 95% CI.
- **Obj 6**: Greenfield audit — no existing code. Timeline revised to 5-6 weeks build + 1+1 = 7-8 weeks total.
- **Obj 7**: Completion criteria separated into Phase A (infrastructure, 4-5w) + Phase B (experiment, 1w) + Phase C (analysis, 1w). V1.0 complete when A+B done.

## Revised Proposal

### Key changes from Round 1:
- **[REVISED]** Budget: 800 call hard cap with per-hypothesis allocation
- **[REVISED]** Timeline: 7-8 weeks (was 6)
- **[NEW]** Full 17-tag failure taxonomy (see below)
- **[REVISED]** H4 threshold: 30pp (was 20pp)
- **[REVISED]** H4 baseline: 3 conditions (was 1 undefined)
- **[REVISED]** H1/H2: Claims bounded as "pilot study" — effect sizes reported with CIs
- **[REVISED]** D12 completion criteria: 3-phase separation

### Failure Taxonomy (17 tags, fully defined):

| Tag | Subsystem | Definition | Trigger Condition |
|-----|-----------|------------|-------------------|
| LLM-PARSE | LLM | Output not valid JSON / schema violation | Schema validation fails |
| LLM-FIELD | LLM | Wrong field value in structured task | Gold field comparison fails |
| LLM-AMBIGUITY | LLM | Ambiguity not detected | Ambiguity marker not triggered |
| LLM-DECOMP | LLM | Wrong subtask sequence or missing steps | Gold sequence mismatch |
| LLM-TOOL-SEL | LLM | Wrong tool selected | Gold tool selection mismatch |
| LLM-PARAM | LLM | Invalid or non-existent parameters | Schema/referential check fails |
| VLM-DETECT | VLM | Object not detected when visible | GT confirms object, VLM returns empty |
| VLM-LOCAL-2D | VLM | Bbox IoU <0.5 | 2D IoU computation |
| VLM-LOCAL-3D | VLM | 3D position error >10cm | Deprojected position vs GT |
| VLM-VERIFY-FP | VLM | False positive verification | GT fail, VLM calls success |
| VLM-VERIFY-FN | VLM | False negative verification | GT success, VLM calls fail |
| MOTION-IK | Motion | No valid IK solution | IK solver returns error |
| MOTION-EXEC | Motion | Trajectory interrupted | Collision/timeout/singularity |
| MOTION-GRASP | Motion | Object not secured | Object pose unchanged after grip |
| MOTION-PLACE | Motion | Placement at wrong position | Distance to target >5cm |
| INFRA-TIMEOUT | Infra | Step/task time limit exceeded | ExecutionMonitor timeout |
| UNKNOWN | Unknown | No matching tag | Cannot assign any primary tag |

Each failure assigned exactly one primary tag. Upstream precedence rule. UNKNOWN forces acknowledgment of taxonomy gaps.
