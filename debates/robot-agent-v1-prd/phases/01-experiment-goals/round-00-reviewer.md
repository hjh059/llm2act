## Missing Dimensions

### 1. Experimental Rigor and Statistical Validity
The framework defines metrics and baselines thoroughly, but never asks: how many trials per condition are needed for the conclusions to be statistically meaningful? LLM/VLM outputs are stochastic.

### 2. Cost and Resource Constraints
Running hundreds of trials with API-based LLM/VLM calls has non-trivial cost. Discussing experiment design in a resource vacuum produces an infeasible plan.

### 3. Human Evaluation Needs
Several proposed metrics require subjective judgment: "task decomposition accuracy," "plan reasonableness." These are not automatically measurable.

### 4. Experiment Sequencing and Learnings Transfer
The 3-5 hypotheses likely have dependencies. VLM localization error must be understood before interpreting closed-loop task failures.

### 5. Stopping Criteria and Decision Rules
What constitutes "done" with V1.0 experiments? Without stopping rules, the experiment phase has no bounded end.

### 6. Claims Bounding and External Validity
What claims can and cannot be made from simulation-only results? A VLM achieving 2cm error in MuJoCo may fail entirely on real hardware.

## Missing Questions
1. Minimum trials per condition for statistical significance
2. Cost/timeline constraints as binding numbers
3. Hypothesis sequencing dependency graph
4. Human evaluation protocol and rubric
5. Done criteria for V1.0 experimental phase
6. Claims bounding for simulation-only evidence
7. Model versioning strategy (API deprecation)
8. Negative results handling plan

## Questions to Remove or Merge
- Q1 + Q12: Merge into single question about "evaluation platform vs demo"
- Q10 + Q11: Merge into single scope stratification question
- Q5 + Q6: Merge into single "disaggregated metrics across all modules" question
- Q2: Reframe as refinement of Host's Q1, not separate question

## Order Adjustments
Move constraints BEFORE hypotheses. Revised: Constraints → Goal → Hypotheses → Tasks → Scope → Logging

## Overall Assessment
**Framework needs minor additions**: Thorough on technical dimensions but missing experimental methodology and feasibility dimensions.
