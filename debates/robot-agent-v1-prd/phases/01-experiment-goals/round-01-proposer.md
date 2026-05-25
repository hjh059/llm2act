## Analysis

现有 `spec.md` 和 `design.md` 的主线是“构建一个能闭环执行自然语言机器人任务的 demo 系统”：Agent 决策、VLM 感知、工具框架、运动控制、MuJoCo、闭环反馈全部覆盖。这个范围对工程完整性有利，但对“探索 LLM+机器人能力边界”这个目标不够聚焦，因为成功标准仍偏向单个端到端任务是否跑通，例如“把桌上的红色杯子放到厨房”。这类 demo 成功不能直接说明能力边界，失败也难以判断是 LLM、VLM、运动控制、仿真建模还是 prompt 设计的问题。

V1.0 的目标应从“机器人控制 demo 系统”收敛为“机器人能力评估平台的最小可用版本”。理由是：当前用户是研究者本人，使用方式是 batch validation，核心输出是量化结论，而不是稳定交互体验或真实部署。因此，产品边界应由实验假设反推，而不是由已有 6 大需求域、18 条功能需求自然展开。

现有设计中最有价值的部分不是完整模块数量，而是已经具备可拆分实验链路的雏形：自然语言指令理解、任务分解、工具选择、参数生成、VLM 2D 定位、深度反投影、运动执行、结果验证、重规划。这些正好可以被拆成中间指标，避免黑盒式“成功/失败”评价。

当前最大风险是把 V1.0 做成 6-8 周的全功能系统后，最后只能得到“某些任务成功率是多少”的粗粒度结论。更优方案是先定义 3-5 个可证伪假设，再只实现支撑这些假设的数据采集、对照实验和最小闭环。

## Proposal

1. V1.0 绑定资源约束

我的建议是先采用以下实验资源上限：

- API 预算：[Assumption: V1.0 可接受 300-800 次 LLM/VLM 调用，或等价成本上限由用户确认]
- 时间预算：4 周完成可运行实验平台，1 周跑实验与分析，1 周写报告和补实验
- 计算资源：单 GPU 节点仅用于本地渲染、MuJoCo、日志分析；LLM/VLM 默认走 API
- 实验规模：首轮不超过 20 个任务模板、3 个难度等级、每条件 10-20 次重复
- 场景规模：桌面机械臂、3-6 个物体、固定相机或少量离散相机视角

这个约束不是为了降低目标，而是为了让每个结论都有足够重复次数和对照组。如果 API 或时间预算不足，应减少任务种类，而不是减少每条件重复次数。

2. MuJoCo-only 证据能与不能支持的结论

可以支持的结论：

- 在受控仿真场景中，LLM 对任务分解、工具选择、参数生成的结构化能力边界
- VLM 在渲染图像上的识别、2D 定位、3D 反投影误差分布
- 闭环重规划在仿真扰动下是否提高成功率
- 不同感知条件、指令复杂度、场景复杂度对任务成功率的影响

不能支持的结论：

- 真实机器人部署可靠性
- 真实传感器噪声、光照、相机畸变、抓取摩擦、执行器误差下的表现
- Sim2Real 可迁移性已经成立
- 开放世界泛化能力

每个结论必须带 caveat：结论仅适用于当前 MuJoCo 场景、物体集合、相机配置、运动原语和模型版本；真实世界结果需要独立验证。

3. V1.0 产品形态

V1.0 应定义为“robot capability evaluation platform”，不是“robot control demo system”。

产品核心不是用户输入一句话看机器人动，而是批量运行实验条件、自动记录中间过程、计算指标、输出能力报告。CLI 可以保留，但应服务于批处理，例如 `run_benchmark --suite pick_place_v1 --condition vlm_gt_ablation`，而不是交互 demo。

4. 3-5 个可证伪假设

建议 V1.0 固定 5 个假设：

H1：LLM 能在受控机器人任务中稳定生成正确结构化任务表示。  
链路段：自然语言指令理解。  
自变量：指令复杂度，包括单步、多步、带空间关系、带属性约束、含歧义。  
因变量：字段准确率、歧义拒识率、结构化 JSON 合法率。  
判定阈值：简单指令字段准确率 >= 90%；复杂指令 >= 75%；歧义指令应拒识或请求澄清的比例 >= 80%。

H2：LLM 工具规划能力在 schema 约束下优于无约束 prompt，并能生成可执行工具链。  
链路段：任务分解、工具选择、参数生成。  
自变量：schema/function calling 有无、工具数量、任务步数。  
因变量：工具序列准确率、参数合法率、首轮可执行率、修复后可执行率。  
判定阈值：schema 条件下首轮可执行率 >= 80%，一次修复后 >= 90%；相比无 schema 至少提升 15 个百分点。

H3：VLM+深度反投影在低复杂桌面场景中可达到抓取级定位精度，但会随遮挡和同类干扰显著下降。  
链路段：VLM 识别、2D 定位、3D 反投影。  
自变量：物体类别、遮挡比例、同类物数量、相机视角。  
因变量：识别准确率、2D IoU、3D 位置误差、是否落入抓取容差。  
判定阈值：无遮挡单物体 3D median error <= 3 cm，P90 <= 6 cm；中等遮挡下若 P90 > 10 cm，则判定 VLM 定位不是可靠主路径，需要 GT 或多视角补偿。

H4：闭环验证与重规划能显著提升扰动场景的任务成功率。  
链路段：执行反馈、结果验证、重新规划。  
自变量：是否启用 VLM 验证、是否启用 LLM 重规划、扰动类型。  
因变量：最终成功率、额外调用次数、恢复成功率、重复错误率。  
判定阈值：有重规划条件相比无重规划成功率提升 >= 20 个百分点；重复同类失败率 <= 30%；平均额外 API 调用 <= 3 次。

H5：端到端失败主要可被分解归因到感知、规划、执行或验证中的某一段，而不是只能得到黑盒失败。  
链路段：全链路可观测性。  
自变量：感知输入为 VLM vs MuJoCo GT，规划为 LLM vs oracle/rule，验证为 VLM vs GT。  
因变量：端到端成功率差异、失败归因覆盖率、不可归因比例。  
判定阈值：>= 90% 的失败样本能归入一级失败类别；不可归因比例 <= 10%。

5. 中间指标设计

LLM 指标：

- 指令理解：目标物、动作、目标位置、约束条件、歧义标记准确率
- 任务分解：子任务集合 F1、顺序正确率、依赖关系正确率
- 工具选择：每步工具名准确率、冗余工具调用率、漏调用率
- 参数生成：JSON 合法率、schema 合法率、坐标/对象 ID 引用正确率
- 重规划：是否使用新信息、是否避免重复失败、恢复成功率

VLM 指标：

- 物体识别：类别准确率、目标召回率、同类区分准确率
- 2D 定位：bounding box IoU、中心点像素误差
- 3D 反投影：相对 MuJoCo GT 的欧氏距离误差、轴向误差
- 任务影响：定位误差是否导致抓取失败、放置偏差、验证误判

端到端指标：

- 任务成功率
- 每任务 API 调用数
- 平均耗时
- 工具调用失败率
- 首次成功率 vs 重规划后成功率
- 失败归因分布

6. Baseline 与 ablation

H1 baseline：规则解析器、固定模板解析、人工标注 gold task。  
H2 baseline：无 schema prompt、规则 planner、oracle tool sequence。  
H3 baseline：MuJoCo GT 坐标、GT 2D bbox + depth、VLM bbox + depth。  
H4 baseline：无重规划、固定重试相同动作、oracle failure signal。  
H5 baseline：全 GT 感知、GT planner、VLM-only 感知、LLM-only planner 的组合消融。

这些 baseline 的目的不是证明 LLM/VLM 一定更强，而是把失败位置拆开。例如 VLM 失败但 GT 坐标成功，说明运动链路可用；GT planner 成功但 LLM planner 失败，说明瓶颈在规划。

7. Benchmark 能力梯度

任务集应覆盖 4 类梯度：

- 物体变量：单一物体、多物体、多同类物体、相似颜色/形状物体
- 场景变量：无遮挡、轻遮挡、中遮挡、目标不在初始视野
- 指令变量：直接指令、属性约束、空间关系、多步任务、歧义任务
- 执行变量：无扰动、物体位置轻微偏移、抓取失败、放置偏差

建议最小任务族：

- locate：定位指定物体
- pick：抓取指定物体
- place：放置到指定区域
- pick-and-place：组合任务
- recover：故意注入失败后要求恢复

每个任务必须固定可控变量，否则无法解释结果。例如比较遮挡影响时，应固定物体类别、相机、指令文本和运动原语。

8. 最小试验次数与随机性处理

建议每个实验条件至少 10 次，关键结论条件 20 次。原因是 LLM/VLM 输出有随机性，即使 temperature 设为 0，API 后端、视觉渲染、prompt 上下文也可能带来非完全确定输出。行业实验习惯上，比例类指标通常报告 95% 置信区间；样本很小时，成功率的置信区间会很宽，结论不稳定。

处理方式：

- 固定模型版本、prompt 版本、temperature、seed、MuJoCo 初始状态
- 每次运行保存完整输入输出
- 对成功率报告 Wilson/binomial 95% CI
- 对连续误差报告 median、P75、P90，而不是只报告 mean
- 对同一任务的不同条件使用 paired comparison，减少场景差异影响

9. 假设依赖图与执行顺序

正确顺序：

1. H3 VLM 定位离线评估  
先确认感知误差分布，否则端到端失败无法解释。

2. H1 指令理解离线评估  
不需要机器人执行，成本低，可以快速确定指令范围。

3. H2 工具规划离线/半在线评估  
使用 mock tools 或 oracle state 验证工具链合法性。

4. H4 闭环重规划在线评估  
需要前面感知、规划、执行日志都可用。

5. H5 端到端归因评估  
最后运行组合 ablation，形成能力边界结论。

依赖关系是：H5 依赖 H1-H4 的日志与对照组；H4 依赖基础执行链路；H2 依赖工具定义稳定；H3 独立但会影响所有在线任务。

10. V1.0 范围裁剪

硬依赖：

- ToolRegistry、ToolDefinition、schema 校验
- MuJoCo reset/render/get_state/get_object_state
- VLMProvider、locate_object、DepthProcessor、VLM vs GT 交叉验证
- LLMProvider、结构化输出、prompt 版本管理
- move_to/grasp/place 的最小运动原语
- TaskExecutor 的批处理主循环
- DecisionLogger 和结构化实验日志
- Benchmark runner、condition config、metric computation

可简化：

- 工具动态注销、复杂工具发现
- 实时 3D 可视化和路径标注
- save/load state 只需支持实验复现，不必做完整回放产品
- SafetyMonitor 先保留碰撞/超时，不做完整力控
- CLI 只做 batch runner 和 report export
- Prompt 管理只需版本号和模板文件，不做复杂管理系统

应推迟：

- Sim2Real 抽象完整实现
- RRT/PRM 高级规划
- 本地 LLM/VLM 后端
- 配置热更新
- Web UI
- 多模型自动选择
- 日志轮转
- 多机器人、人机协作、在线学习、导航建图

11. 系统必须记录的数据

最低日志 schema：

- run_id、trial_id、condition_id、task_id、seed
- model_config：LLM/VLM 模型、temperature、prompt_version
- scene_config：物体列表、GT pose、相机参数、遮挡等级、扰动类型
- instruction：原始文本、gold structured task
- llm_outputs：结构化任务、子任务、工具序列、参数、原始响应
- vlm_outputs：scene description、bbox、confidence、2D/3D 坐标
- tool_calls：工具名、输入、输出、耗时、错误码
- execution_trace：机器人状态、轨迹结果、碰撞/超时、抓取状态
- validation：VLM 验证结果、GT 验证结果、是否一致
- outcome：success/failure、failure_stage、failure_reason
- cost：API 调用次数、token、耗时

失败分类 taxonomy：

- instruction_parse_error
- task_decomposition_error
- tool_selection_error
- parameter_generation_error
- perception_detection_error
- perception_localization_error
- depth_projection_error
- motion_planning_error
- motion_execution_error
- grasp_failure
- placement_failure
- validation_false_positive
- validation_false_negative
- replanning_failure
- timeout
- infrastructure_error
- unclassified

指标计算应从日志离线生成，不应依赖人工回看视频。视频和截图只作为审计材料。

12. V1.0 实验完成标准

V1.0 可宣布实验完成的条件：

- 5 个假设都有至少一个主实验和一个 baseline/ablation
- 每个关键条件至少 10 次 trial，核心结论条件达到 20 次 trial
- 所有 trial 有完整结构化日志，失败归因覆盖率 >= 90%
- 指标脚本能自动生成表格：成功率、CI、误差分布、失败分类、调用成本
- 至少包含 3 个能力梯度：指令复杂度、场景复杂度、扰动/重规划
- 报告能明确回答：LLM 强在哪里、弱在哪里；VLM 强在哪里、弱在哪里；闭环是否值得；当前系统瓶颈是什么
- 没有未解释的大比例失败；若存在，必须作为“未知失败模式”单独报告，而不是混入总失败率

## Evidence and Rationale

1. 资源约束必须先定，因为实验规模由重复次数、条件数量和 API 调用共同决定。若不设上限，需求会自然膨胀到现有 `tasks.md` 的 6-8 周完整系统，而不是最小实验平台。[Assumption: 用户希望优化 V1.0，而不是扩展到完整 V1.x 路线图]

2. MuJoCo 能提供 GT 坐标和可控扰动，这是评估 VLM/LLM 中间链路的优势；但 MuJoCo 渲染、接触、摩擦和真实传感器不同，因此不能推出真实部署可靠性。

3. 目标用户是研究者本人，且成功标准是量化结论，所以产品形态应优先支持 batch validation、日志、指标、对照实验。demo 系统重视“看起来能跑通”，评估平台重视“失败能解释”。

4. 5 个假设分别绑定控制链段，避免一个端到端成功率掩盖所有问题。阈值是工程判定线，不是真理；它们的作用是让假设可证伪。

5. 中间指标来自现有设计中的自然分层：LLM 阶段有理解、分解、规划、纠错；VLM 阶段有识别、2D 定位、3D 反投影、验证。逐层记录才能定位能力边界。

6. Baseline/ablation 是因果归因的最低要求。没有 GT 感知和 oracle planner 对照，端到端失败无法区分是感知错、规划错还是执行错。

7. 能力梯度要控制变量，因为“复杂场景失败”本身不构成结论；只有在遮挡、同类干扰、指令复杂度等变量被独立改变时，才能判断哪类因素导致退化。

8. 10-20 次 trial 是 V1.0 的最低可用规模。少于 10 次只能做 smoke test；20 次可以给比例类指标一个初步置信区间。95% CI 是实验报告中常见统计约定。

9. 先做离线感知和离线规划，成本低且能减少在线闭环调试噪声。最后做 H5，因为归因评估依赖前面所有日志字段和对照链路。

10. 范围裁剪直接来自假设依赖。比如配置热更新、Web UI、Sim2Real 抽象不影响 H1-H5 的可证伪性，因此不应进入 V1.0 主路径。

11. 日志 schema 必须覆盖输入、模型输出、工具调用、GT、执行和结果。否则报告只能复述现象，不能计算指标或复现实验。

12. 完成标准应以“可写出可信报告”为准，而不是“所有模块开发完成”。V1.0 的产物是能力边界结论，代码只是实验装置。

## Trade-offs Acknowledged

不优化真实机器人部署。V1.0 只产生仿真内结论，因为真实硬件会引入传感器、标定、控制器和安全变量，稀释 LLM/VLM 能力边界问题。

不优化开放域泛化。物体、场景和指令都应受控，因为第一阶段目标是识别边界，而不是证明系统能处理任意环境。

不优化交互体验。CLI/Web、实时可视化、漂亮回放都低于 batch runner、日志和指标脚本的优先级。

不优化高级运动规划。RRT/PRM 可以提升任务成功率，但会把失败原因从 LLM/VLM 转移到复杂规划器调参。V1.0 使用简单稳定的运动原语更利于归因。

不追求任务数量最大化。宁可少任务、多重复、有对照，也不要大量一次性 demo。能力边界结论依赖统计稳定性，而不是任务展示数量。

## Open Questions

1. V1.0 的实际 API 成本上限是多少？这会直接决定每条件 trial 数和是否能跑多模型对比。

2. 是否允许使用 MuJoCo GT 作为部分实验条件下的 oracle 输入？如果目标是能力归因，建议允许。

3. 运动控制是否已有可用基础实现？如果没有，V1.0 应进一步降低在线任务难度，先保证 locate/pick/place 的最小闭环。

4. V1.0 是否只评估一个 LLM/VLM 组合，还是要比较多个模型？多模型比较会显著增加实验规模。

5. 最终报告更关注“LLM 规划能力”还是“VLM 感知能力”？如果只能优先一个，产品范围和 benchmark 权重应随之调整。