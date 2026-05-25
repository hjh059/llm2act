# Phase 3 回溯验证

## 对齐性
- 7 Agent 工具白名单与 C1.1（eval platform）、C1.6（hard deps）一致
- verify_result 拆分（Agent-visible + Infra TrialScorer）与 C2.3（H4 在线闭环）一致
- 新增 Experiment/Evaluation Harness 与 C2.5（YAML bundle）、C2.7（file output）对齐

## 范围
- 未引入超出 C1.6 硬依赖的新能力需求
- 所有 P2 延后项（save/load state）均有前序承诺支撑

## 优先级
- Agent 工具数从 4→7 调整与 C2.4（H2=160 calls budget）兼容——更多工具但 planning 仍离线

结论：无硬违规。可以推进。
