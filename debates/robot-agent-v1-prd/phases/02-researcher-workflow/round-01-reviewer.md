## Strengths
1. 6-step researcher loop is the right abstraction
2. Config separation (scenes/instructions/variants/models) and hash-chain versioning well-designed
3. Parent-run tracking via parent_run_id clean
4. Diagnostic dimensions (verdict, variant comparison, failure heatmap, bottleneck ranking, trial drilldown) correctly prioritized

## Structural Objections
1. 800-call budget contradicts "iterative re-run" — V1.0 is single-pass, not multi-pass optimization loop
2. No API call allocation model — researcher cannot design experiment without calls-per-trial × trials × variants math
3. "Offline/semi-online" vs "online" distinction underspecified — H1 involves sequential API calls, not truly offline
4. Post-run report assumes UI infrastructure with no specified output medium (CLI vs dashboard)
5. Failure taxonomy assumed without derivation from Phase 1

## Clarification Needed
1. Preflight API estimation mechanism unclear (path-dependent call counts)
2. Researcher vs system decision points not specified in 6-step loop
3. H4+H5 shared run mechanics: does H5 require its own API calls?
4. "metrics profile" content undefined
5. Error recovery strategy for mid-batch failures

## Minor Issues
1. Versioning over-engineered for pilot with 800 calls
2. Next-experiment suggestion rules not defined
3. Trial matrix generation process implicit

## Key Question Coverage
- Q1: PARTIAL — loop correct but abstract, missing allocation model and execution model
- Q2: COVERED — config structure and versioning well-defined
- Q3: PARTIAL — diagnostic dimensions correct but output medium unspecified

## Overall Assessment
Foundational structure correct but critical execution details missing. Acknowledges aspirational "re-run and compare" that 800-call budget cannot support. Missing quantitative trial allocation model.
