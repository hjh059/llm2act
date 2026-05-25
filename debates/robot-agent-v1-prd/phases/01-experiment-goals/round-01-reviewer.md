## Strengths
1. Correctly identifies the core strategic problem: existing spec/design oriented toward "demo system" would produce coarse conclusions
2. Dependency graph between hypotheses (H3→H1→H2→H4→H5) is correct and actionable
3. Disaggregated metrics properly separated across LLM-side, VLM-side, end-to-end
4. Scope cutting is specific and justified with hard/simplified/deferred classification
5. MuJoCo-only caveats are clear and complete

## Structural Objections

### Objection 1: Failure taxonomy is the keystone of H5 but does not exist
The 17 failure classification tags are the foundation for H5 and completion criterion, yet not a single tag is defined. H5 is unfalsifiable without a published taxonomy.

### Objection 2: Every decision threshold asserted without justification
H1: simple >= 90%, complex >= 75%; H3: 3D median <= 3cm, P90 <= 6cm; H4: >= 20pp improvement; H5: >= 90% attributable. No derivation from physical constraints, prior literature, or pilot data.

### Objection 3: API budget (~800 calls) contradicts experimental design
Conservative estimate: H1(~120) + H2(~150) + H3(~60) + H4(~300) + H5(~300) ≈ 930 calls, exceeding the upper bound of 800. Pre-retry, pre-pilot, pre-debugging.

### Objection 4: H4's "no replanning" baseline is operationally undefined
What happens when perturbation invalidates the plan? Blind execute, stop and fail, or fixed retry? The comparison may be meaningless.

### Objection 5: No statistical power analysis despite specifying effect sizes
With 10 trials per condition, 95% Wilson CI is ~±30pp — cannot detect a 20pp effect. Experiment is underpowered for its own hypotheses.

### Objection 6: Existing implementation status not assessed
The proposal treats V1.0 as greenfield. Are components (ToolRegistry, LLMProvider, MuJoCo interface) already partially implemented? 4-week timeline unverifiable.

### Objection 7: Completion criteria conflate infrastructure readiness with research outcomes
"报告能明确回答LLM/VLM强弱位置" is a research finding, not a completion criterion. Mixing the two makes it impossible to decide when to stop building.

## Key Question Coverage Summary
- A2 (MuJoCo evidence limits): COVERED
- A3 (Product form): COVERED
- B5 (Intermediate metrics): COVERED
- C9 (Dependency graph): COVERED
- All others: PARTIAL

## Overall Assessment
**Needs major revision** — 7 structural objections. Budget/design mismatch forces rescaling. Missing failure taxonomy requires new work. Thresholds need justification.
