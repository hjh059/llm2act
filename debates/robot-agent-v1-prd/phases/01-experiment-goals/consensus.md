# Phase 1 Consensus: 实验目标定义

> 达成轮次：2（含探查轮共3轮）
> 包含 1 个探查轮 + 2 个标准轮

## Agreed Positions

### A. 产品定位
- **V1.0 产品形态**：robot capability evaluation platform（机器人能力评估平台），非 robot control demo system
- **核心产出**：量化结论（LLM/VLM 在机器人控制各环节的能力强弱），非端到端 demo
- **交互模式**：batch runner 优先于交互 CLI

### B. 资源约束与时间
- **API 预算**：800 次调用硬上限，H4+H5 共享运行
- **时间**：5-6 周平台搭建 + 1 周实验 + 1 周报告 = 7-8 周总
- **计算**：单 GPU 节点，MuJoCo 本地渲染，LLM/VLM 走 API
- **场景**：桌面机械臂、3-6 物体、固定相机

### C. 五个实验假设
- **H1 (指令理解)**：LLM 能稳定生成正确结构化任务表示。阈值：简单指令字段准确率≥90%，复杂≥75%
- **H2 (工具规划)**：LLM 工具规划在有 schema 约束下优于无约束。阈值：首次可执行率≥80%，较无 schema 提升≥15pp
- **H3 (VLM 定位)**：低复杂场景中 VLM+深度反投影可达到抓取级精度。阈值：无遮挡 3D 中位误差≤3cm，P90≤6cm；中等遮挡下 P90>10cm 则判定 VLM 不可靠
- **H4 (重规划)**：LLM 重规划显著优于固定重试。阈值：≥30pp 提升（较固定重试）；基础条件 3 个：LLM replan / fixed retry / stop-on-fail
- **H5 (失败归因)**：端到端失败可被分解归因。阈值：≥90% 失败可归入主标签

### D. 实验设计
- **任务梯度**：locate → pick → place → pick-and-place → recover
- **执行顺序**：H3→H1→H2→H4+H5（共享运行）
- **V1.0 定位**：pilot study（非 confirmatory trial），所有结果报告 Wilson 95% CI
- **统计约束**：n=15 时可检测≥37pp，n=20 时可检测≥32pp；H4 目标 30pp

### E. 范围裁剪
- **硬依赖**：ToolRegistry、MuJoCo 核心接口、VLM/LLM Provider、最小运动原语（move_to/grasp/place）、TaskExecutor 批处理、DecisionLogger、benchmark runner
- **简化**：SafetyMonitor（仅碰撞/超时）、save/load state、CLI（仅 batch runner）
- **推迟**：Sim2Real、RRT/PRM 高级规划、Web UI、配置热更新、多模型自动选择

### F. 产出物
- **17 标签失败分类法**已定义（LLM侧 6、VLM侧 5、Motion侧 4、Infra 1、Unknown 1）
- **日志 schema**：run_id、trial_id、model_config、scene_config、instruction、llm_outputs、vlm_outputs、tool_calls、execution_trace、validation、outcome、cost
- **完成标准**：Phase A（平台就绪）+ Phase B（实验跑完）即 V1.0 完成

## Open Items (Unresolved)

### O1: H5 身份歧义
H5（失败归因≥90%）目前同时兼具"能力假设"和"运营目标"两个身份，且与 D12 Phase B 完成条件重叠。后续阶段应明确：
- 将 H5 重新归类为**运营/基础设施目标**（与 H1-H4 能力假设区分）
- 或阐明其独立的可证伪含义

### O2: 中间指标结构（B5 细节）
Phase 1 定义了指标类别（LLM侧/VLM侧/端到端），但未定义各指标的具体计算方式和数据结构。该细节由 Phase 4（指标体系与可观测性设计）承接。

### O3: 分类法优先规则算法
chain-order precedence rule（链顺序优先）的具体算法未被规格化。该细节由 Phase 4 承接。

### O4: 模型版本固定策略
7-8 周跨度中 API 模型可能升级。需在 Phase 4 中确定版本固定/记录策略。
