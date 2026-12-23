[返回论文目录](../README.md)

# 推理预算与输出压缩：六篇论文的机制和证据

“少生成token”可以来自缩短推理、改变停止习惯、剪训练轨迹，也可以来自把同样短语写成更少词表项。以下按操作对象区分，不把不同模型与任务上的节省百分比直接排榜。

| 工作 | 实际压缩对象与监督 | 推理时多做什么 | 可以支持的结论与边界 |
| --- | --- | --- | --- |
| [TALE](https://aclanthology.org/2025.findings-acl.1274.pdf#page=6) | EP预算提示；PT离线搜索短而正确的样本后SFT/DPO | EP额外估计调用；PT正常解码 | 软预算不是硬上限；带真值的离线最优搜索不能当免费在线oracle |
| [PACE](https://aclanthology.org/2026.findings-acl.1545.pdf#page=5) | 保护前缀逐步撤去，以rollout组正确率调节GRPO长度惩罚 | 正常解码，不需要训练时的前缀策略 | 7B省55.7%与1.5B增4.1pp来自不同配置，不能拼成同一条结果 |
| [CIB](https://arxiv.org/html/2603.08462v3#S5) | 正确性奖励与语言先验累计surprisal；训练中改策略 | 先验仅训练使用，部署不调用 | 语义奖励不同于按token数罚；训练前向和静态显存仍有成本 |
| [MIST](https://arxiv.org/html/2608.31066v3#S4) | 用残差流双轴显著性选择CoT训练token，再LoRA适配 | 正常解码；监督保留率不强制输出长度 | 两次反传是离线评分费用；一阶必要/充分性不等于精确因果归因 |
| [ConfSFT](https://arxiv.org/html/2609.31619v1#S5) | 只监督中间状态的模型自信度标签，未加长度损失 | 正常生成，无置信度调用或显式早停 | 节省是训练后行为变化；概率标签不自动代表真实校准正确率 |
| [Shorthand for Thought](https://arxiv.org/html/2604.26355v7#S5) | 高频短语合并为新词表token，SFT学习采用 | 新词表正常生成 | 减少表达步数不等于删推理内容；扩词表与模型权重都需适配 |

## 预算、训练保留率与生成长度是三个变量

TALE-EP用自然语言要求预算，模型可能不服从；TALE-PT则在离线搜索中用答案正确性筛样本。MIST的γ决定监督链留下多少token，但自由解码的实际长度另测。PACE的组正确率只在有奖励的训练阶段调节惩罚。上述变量均不能直接当作线上可执行的最大长度保证。[TALE · §4—6](https://aclanthology.org/2025.findings-acl.1274.pdf#page=6)；[MIST · §4.1/附录C](https://arxiv.org/html/2608.31066v3#S4)；[PACE · §3](https://aclanthology.org/2026.findings-acl.1545.pdf#page=5)。

## 质量收益和最高节省不能跨配置拼接

PACE主表7B准确率68.9→69.5、长度7431→3293；1.5B为53.2→57.3、7392→3944。55.7%节省与4.1个百分点提升不在同一个模型行。TALE-EP平均83.75%→81.03%、461.25→148.72，说明低费用可以伴随质量损失；PT-SFT和PT-DPO也需分开。[PACE · 表1](https://aclanthology.org/2026.findings-acl.1545.pdf#page=5)；[TALE · 表3/5](https://aclanthology.org/2025.findings-acl.1274.pdf#page=6)。

## 显著性不足不等于保真等效

Shorthand v7附录I在±2pp界内检验准确率等效：15个模型—数据格只有3格通过，11格证据不足，1格明确下降（DeepSeek-R1-Distill-Llama70B/MATH500为-3.3pp）。不能将14格未证明下降写成14格证明等效。其token区间还依赖paired SD≈0.24×平均长度的估计，尚不能当作对原始逐题token方差的独立检查。[Shorthand for Thought · §5/附录A/I](https://arxiv.org/html/2604.26355v7#S5)。

ConfSFT报告总体准确率变化不显著，但Gemma的均值60.8→60.1、GPT-OSS为71.4→70.8；“不显著”同样不是零损失证明。小AIME集和多次生成的统计单位应保留，不把16次平均Pass@1误读成Pass@16。[ConfSFT · 表1/附录C](https://arxiv.org/html/2609.31619v1#S5)；[CIB · §5.1](https://arxiv.org/html/2603.08462v3#S5)。

## 训练时有额外计算，部署时未必有

CIB的冻结先验不反传，却仍增加训练时前向与显存；其开销表DLER1.5B step time由21.1到23.2秒。MIST每条链两次反传构造分数，ConfSFT需要在多个决策点试答采标签；它们不能因测试时正常生成就被描述成全流程零开销。Shorthand需新词表和权重适配，也不同于黑盒提示词方法。[CIB · 表3/附录E](https://arxiv.org/html/2603.08462v3#S5)；[MIST · 附录C](https://arxiv.org/html/2608.31066v3#S4)；[ConfSFT · §4/附录A—B](https://arxiv.org/html/2609.31619v1#S5)；[Shorthand for Thought · §4—5](https://arxiv.org/html/2604.26355v7#S5)。

## 机制代理与必要推理的边界

MIST的双轴一阶项估计内部影响，不能直接证明删去某自然语言步骤在任意任务中安全。CIB用变分界及奖励代理，不直接测得精确互信息。PACE、ConfSFT与Shorthand中的推理行为分类/转移主要是模型标注或汇总相关分析，不能直接转成已验证的在线早停规则。各论文提供了可研究的线索，但“必要步骤”仍需要受控干预和独立任务验证。

## 可检验的后续比较

用同一骨干、相同训练数据与额外生成预算比较长度奖励、语义奖励、置信度监督和词表扩展；同时保留未训练基线与同强度SFT控制。按困难度、输出长度、知识冲突和代码任务分层，报告精度—时间曲线、训练总费用及少数显著退化。比较时保留各个数据与预算条件。

## 两个不同补充：压输出与压历史

[CROP](https://aclanthology.org/2026.aacl-long.45.pdf#page=4)的离线提示优化与本页预算/奖励方法互补：Gemini2.0Flash/GSM8K的198.4→50.0输出token伴随95.3→93.4%准确率，不能写成完全无损；约3.6万次回本依赖作者当时价格，且没有输入成本。batch1崩到53.4%说明强简洁压力可能破坏必要逻辑。它优化可部署静态提示，不需要在线重复搜索，但需要离线高容量优化器。

[LCLM](https://arxiv.org/html/2606.09659v2) §7.2保留原始生成过程，随后每512个旧token压成32潜在token，最新256维持原文。MATH92.46→90.52%，平均活跃KV位置减少3.1×；这属于历史上下文compaction，不能等价为输出token减少3.1×，也不能与其他工作最高加速直接相乘。两者应按输出长度、活跃位置、总时延及准确率四轴分别看。

## 何时可以停止：在线门控与训练信号的六篇对照

本组沿用“同质量看成本、同预算看质量”的问题，补充六种具体控制位置。训练时停更新、推理时停生成、剪掉并行候选并非同一操作，以下工作点保持各自模型与协议。

| 方法与来源 | 信号在哪里形成 | 训练/部署接口及额外成本 | 质量—token锚点 |
| --- | --- | --- | --- |
| [Decide Early / Explain Later](https://aclanthology.org/2026.findings-emnlp.2412.pdf) §2—4 | 逐前缀强制回答形成事后稳定标签；线性probe预测 | 离线完整轨迹/逐前缀标签，在线读隐状态；generic包含多任务训练 | Qwen3-4B约省500token、低于2pp损失；保持最终答案不等于正确 |
| [NEAT](https://aclanthology.org/2026.findings-acl.1231.pdf) §3—4/附录A | 少量神经元的终止归因、晚期激活及在线参考匹配 | 不训练参数，但20条完整轨迹校准；需神经元/logits控制 | Qwen3-8B平均75.7→75.6%、删23%；AIME61.1→60.0，域内均值不能遮盖单项损失 |
| [DTSR](https://aclanthology.org/2026.acl-long.1080.pdf) §2—4 | 反思词触发同模型第三人称充分性评分 | 每至少64新token才检查；异步连续批处理减少等待 | Qwen3-14B平均84.4→84.8%、5761→3748；8B则81.9→81.0 |
| [ADaPT](https://aclanthology.org/2026.findings-acl.165.pdf) §3—4 | 首模式token回报融合快答/慢思考成功率 | SFT+GRPO，双forced-start采样，首token CISPO；上线概率阈值 | Qwen2.5-7B，SFT+GRPO63.3%/1540→62.7%/1031；forced-think63.7%/1569 |
| [Step Pruner](https://aclanthology.org/2026.findings-acl.94.pdf) §3—5 | 组内最少正确段落数决定超额步骤罚 | GRPO；训练期监测段落合并并停更新，不是在线终止门控 | 7B/AIME53.3%/14839→50.0%/4502；少69.7%并非零精度损失 |
| [TokenProbe](https://arxiv.org/pdf/2609.33970v1) §2—5 | 轨迹内NormLP高分窗口，正确rollout选择性优化 | 训练期KL或advantage shaping；部署无新增控制器 | Qwen3-8B61.9%/6252→KL62.7%/1476；1.5B KL仍59.6→56.1 |

### 事后已知、当前可测与最终正确要分开

Decide Early的“最后一次答案变化”需要看完轨迹，CRISP的终止位置attention同样需要完整CoT；二者分别用于离线probe标签和轨迹构造，不是免费在线oracle。NEAT把完整轨迹的模式归纳到校准神经元，再在线监测；DTSR重新调用模型判断当前证据。跨论文综合：可测的早停代理必须用独立测试质量与误停成本检验，输出不再变化不构成正确性保证。来源：[Decide Early / Explain Later](https://aclanthology.org/2026.findings-emnlp.2412.pdf) §2/4，[CRISP](https://aclanthology.org/2026.findings-acl.1961.pdf) §4，[NEAT](https://aclanthology.org/2026.findings-acl.1231.pdf) §3，[DTSR](https://aclanthology.org/2026.acl-long.1080.pdf) §2。

### 压轨迹、混合训练和保留探索的区别

[CRISP](https://aclanthology.org/2026.findings-acl.1961.pdf)主要靠REWRITE/FUSE构造紧凑监督；7B平均83.6→83.9%，但MATH50087.4→84.2。[TLDR](https://aclanthology.org/2026.acl-long.1856.pdf)的困难长轨迹用于SFT维持能力，动态权重对齐开发集；[Art of Efficient Reasoning](https://aclanthology.org/2026.emnlp-main.819.pdf)却发现easy-RL更稳定，因为有效正奖励更密集。两者训练阶段、数据角色与采样器不同，不应提炼成“难题总有害”或“难题总必需”的普遍结论。

TokenProbe报告删轨迹SFT的失败以及NormLP在重复错误中的反转；VIG也发现已压缩轨迹中的低VIG句可能承载必要计算。综合判断：一个信号适合训练时塑形，不表示同一信号适合事后删词。来源：[TokenProbe](https://arxiv.org/pdf/2609.33970v1) §5，[VIG](https://aclanthology.org/2026.findings-emnlp.219.pdf) Limitations/附录F。

### 并行路径少了，最长串行链可能没少多少

[CWSC](https://aclanthology.org/2026.findings-acl.2046.pdf)表1在Qwen2.5-Math1.5B/MATH500/N32，用SC的65.8%总token，最长串行token却94.6%；Adaptive-Consistency对应40.3%和774.4%。CWSC优先保存并行结构，AC优先减少总采样，硬件内存、调度、batch与最长路径共同决定墙钟。总token/最长串行token只是两个费用视角，本文没有实测完整服务延迟来统一比较二者。

## 读写窗口与效率分解：两个不同的预算问题

TB-MAD从每Agent有限窗口出发：读取同伴(n−1)m占用生成空间，g=W−q−c−(n−1)m。单Agent拟合准确率曲线，再以错误相关的投票近似选择人数；这不等于对所有Agent总token或总GPU资源做同预算。980个匹配窗口/人数单元中SC匹配或胜过debate93%，但42.5%的配对差不可区分；大标定预算下另一搜索法可以超过TB-MAD。理论需要饱和准确率、相关性及形状假设，不适用于任意通信协议。[TB-MAD / Read or Think · §3—5/表2](https://arxiv.org/pdf/2610.23246v1)。

Efficiency Decomposition则问：相同“正确数/生成token”为何可能对应不同失效原因？总体E0=1000×总正确/总生成，精确拆为完成率×完成后正确率/平均长度。它能把截断未完成、完成却算错和冗长分开，但不测实际硬件成本。W来自原生任务单位或参考求解器池；不同任务的子句/证明深度/步骤并非同一单位，solver长度也不是理论最少证明。十四模型跨任务效率相关中位0.644而accuracy约0.343，不能因此称每种预算的排序固定。[Efficiency Decomposition · §3—5/表2—4](https://arxiv.org/pdf/2602.09805v2)。

两者共同提示先定义预算：窗口上限、每题可见输出、所有候选总token和墙钟资源分别约束。SC可能少读同伴但仍生成许多路径，截断会改变完成率，闭源未暴露的内部思考不能默认为零。前述在线早停、RL短轨迹、草稿验证面对的目标不同，只有同时报告这些分量才可比较。

## 先报预算、步骤预算与自述计划

| 方法 | 学什么/何时获得信号 | 部署接口 | 结果与边界 |
| --- | --- | --- | --- |
| [SelfBudgeter](https://aclanthology.org/2026.findings-acl.1063.pdf) | 完整正确轨迹长度、bmax和预算遵从奖励 | 模型先报预算；用户也可prefill | 1.5B AIME22.22→21.11%、14444→4288；奖励优先正确不保证所有任务无损 |
| [HAB](https://aclanthology.org/2026.findings-acl.1965.pdf) | teacher最少正确步骤类别；PPL排名、预算扰动、训练期梯度 | router给步数范围，生成器已内化细粒度压缩 | MATH79.49→82.05%、482→327，基于筛选后78测试题，不是全500 |
| [LAPO](https://aclanthology.org/2026.findings-emnlp.1797.pdf) | rollout正确长度P30—P70/median，再在think内训练自述目标 | 默认部署无目标；倾向忽略外部短/长指令 | DeepScaleR均值62.5→64.8%、6229→3832；预算稳健与用户可控制性分开 |

### “最少”与“内化”需要操作性定义

SelfBudgeter的bmax来自原模型采到的正确响应；HAB用teacher候选中最少步骤；LAPO用成功rollout分布中位数。三者都是有限采样、模型能力与训练协议下的经验参照，不能当题目理论最小计算量。HAB按teacher可答性筛选后把MATH500重新划为233/77/78，AIME也仅15/5/12；比较不能省略这种选择和划分。[SelfBudgeter · §4.2](https://aclanthology.org/2026.findings-acl.1063.pdf)；[HAB · §3.2/4.2/4.3.1](https://aclanthology.org/2026.findings-acl.1965.pdf)；[LAPO · §3](https://aclanthology.org/2026.findings-emnlp.1797.pdf)。

LAPO的Oracle/NoTarget长度相关rho0.88支持自由输出长度接近其经验目标，但相关性和较少“Wait”关键词不证明模型内部形成了可识别预算变量，也不证明删掉的验证全无用。该工作外部500token提示后实际仍2279；SelfBudgeter却把用户prefill预算作为核心能力。两者优化的“预算”并非同一产品行为，评价应分开自由高效、可预报和约束遵从。[LAPO · 表3—4/§5.3—5.5](https://aclanthology.org/2026.findings-emnlp.1797.pdf)；[SelfBudgeter · §4.1](https://aclanthology.org/2026.findings-acl.1063.pdf)。

## 规划与执行之间的搜索预算

### 规划—执行分开后仍要为verifier记账

DREAM·DualPhase每步先搜plan再搜execution，达到高reward候选数早停，低reward则允许追加。方法段可配置两个评分器，但主实验实际共享同一32B PRM。训练标签取五rollout“至少一个最终正确”，反映有限采样可达性而非每步逻辑正确。对GSM约80%步骤早停、MATH约5%，提示难度异质性决定可重分配空间。[DREAM · Dual Phase · §4—5.2](https://aclanthology.org/2026.findings-acl.511.pdf)。

表5相同宽16，DREAM总FLOPs4.68e15比REBASE4.49e15多，质量94.62%对93.86%；只有宽8动态DREAM达到同93.86%、2.79e15，才是在此对照约少37.9%总FLOPs。不可把同宽的质量与小宽的成本组合成一个从未测过的点。该表确实计入reward FLOPs，但尚不等完整训练摊销、显存、墙钟或费用。[DREAM · Dual Phase · 表5](https://aclanthology.org/2026.findings-acl.511.pdf)。

## 草稿训练的token没有从账上消失

ALR+IRA保持固定corpus，但从每个训练anchor调用target生成短rollout来重标label和提供近期context；IRA复用primary rollout，减少相对full-depth ALR的target调用。它不是相对普通KD完全不加target计算。ALLaVA一epoch训练耗时为最佳erase的.59倍，ShareGPT却1.77倍，取决最佳对照需训几epoch。[ALR + IRA · §3/表2—4](https://arxiv.org/pdf/2609.38795v2)。

更高接受长度也不保证更快：ShareGPT greedy ALR MAT3.67/2.80×AR，组合3.83/2.77×AR；ALLaVA才是2.68→2.82×。MAT包含每轮一个targettoken，最终文本长度不因加速机制必然变短。视觉每域100prompt、cap256，MAT与主速度分别在A6000/H100测量，不能混成同卡长期推理吞吐。[ALR + IRA · §4/表1](https://arxiv.org/pdf/2609.38795v2)。

## 预算分配的可行性、最优性与遵从是三项证据

Plan-and-Budget用8B planner估子问题难度，再乘位置衰减分配预算；实际不估BAM的c、β不确定性曲线。主表将planner、think和final completion一起记账，这是比只数最终解更完整的口径，但全部输入重读、不同模型每token价格和墙钟仍未覆盖。o4-mini/MATH从93.16→91.32而711→523token，E3上升并不代表准确率无损。E3=A²/T本质上允许质量和成本替换，没有最低质量门槛。[Plan-and-Budget · §3—5/表3—4](https://proceedings.iclr.cc/paper_files/paper/2026/file/ae8d4084f418bb51575c2ca6c658a05b-Paper-Conference.pdf)。

### 异质难度下BAM归一式的KKT核对

原目标最小化Σ c_j/b_j^β_j并固定Σb=B。内点KKT要求每项边际 `c_jβ_j/b_j^(β_j+1)` 相同，即 `b_j=(c_jβ_j/λ)^(1/(β_j+1))`，通过一维数值解λ使总和为B。只有各β相同才能共同消掉λ幂，得到简单归一公式。附录D先承认异质β需数值解，却又在Eq17直接写回不含λ的归一式，不能仅由和满足预算证明最优。[Plan-and-Budget · Eq6/附录D Eq11—17](https://proceedings.iclr.cc/paper_files/paper/2026/file/ae8d4084f418bb51575c2ca6c658a05b-Paper-Conference.pdf)。

一个直接代入例子是c=(1,1)、β=(1,2)、B=10：原式分配约(4.425,5.575)，两边际为(.0511,.0115)，不相等；数值KKT约为(5.891,4.109)，共同λ约.02882。这一核对限定在论文给出的连续目标，不否定位置衰减提示的经验收益。它说明分配可行、理论最优和部署输出遵从不能互相代替。附录H的local模板还写“up to budget words”，与正文token口径不同；模型可忽略提示，不能将归一预算之和视作实测硬cap保证。[Plan-and-Budget · 附录D/H](https://proceedings.iclr.cc/paper_files/paper/2026/file/ae8d4084f418bb51575c2ca6c658a05b-Paper-Conference.pdf)。

### 路由judge也要计算获得路由信号的费用

RACER训练前对偏好对运行think与no-think judge，以gold preference匹配和生成token作监督；线上只选择一种模式，并非先跑两个再挑。但主实验还用Qwen3-Embedding-4B分别编码prompt与两个response，MLP才决定路由。对1.7B judge而言这个辅助模型不能忽略。论文cost主要指相对生成token，没有证明同幅墙钟或美元节约。[RACER · §5/附录B.1—B.3](https://github.com/mlresearch/v306/raw/refs/heads/main/assets/zhang26iv/zhang26iv.pdf)。

Table2 targetC4下，8B RACER90.0%/realizedcost3.9，对MIRT88.9%/3.4和KNN86.8%/2.6；它是给定预算内更高质量点，不是同真实cost的支配性比较。理论要求凸policy与有界cost/densityratio，主四层MLP不能直接获得凸类的精确最优结论。经验分布KL球只重权现有support，也不能自动保证所有未见域都不超预算。[RACER · 假设1—3/表2](https://github.com/mlresearch/v306/raw/refs/heads/main/assets/zhang26iv/zhang26iv.pdf)。

该稿公式还存在需要实现核查的地方：从约束式写到Lagrangian缺显式+λC，Eq7以argmax写正quadratic且表达式只含λ_t，按字面不能给出优化变量λ的有效预算更新；附录B.3说采用非负投影step，和印刷公式并非同一明确操作。主文20repeat与附录B.4十repeat也不同。这里保留推导/协议不确定性，既不替作者静默修正，也不以排印疑点否认其实测前沿。[RACER · Eq3—7/附录B.3—B.4](https://github.com/mlresearch/v306/raw/refs/heads/main/assets/zhang26iv/zhang26iv.pdf)。

## 减少采样、改变训练监督和复用经验是不同干预

| 工作 | 节省对象 | 决策信号何时可得 | 训练或校准 | 成本证据与反例 |
| --- | --- | --- | --- | --- |
| LT完整trace选择 | 少生成后续样本 | 完成当前trace后 | 正确性标签校准阈值/组合权重 | 相对MV@5平均省48%token，部分质量下降 |
| LT早路径选择 | 终止四条候选 | 五条各生成2K后 | random forest预测正确性 | R1-D/TSP省62.5%，准确27.50→26.25 |
| ARLCP | 训练后单次响应变短 | rollout完成后给RL reward | gold正确性、16rollout、8A100 | 平均缩短不等每任务/每题无损 |
| CoT Compression Conditions | teacher监督与student输出分列 | 离线剪枝/改写后 | 多种LoRA学生与重写器 | Long-CoT训练压短不按同比变短部署 |
| TRS | 重复探索 | 检索到离线skill后 | 免参数更新，有经验蒸馏 | GPT-OSS代码精度升、费用却+4.8% |
| Reasoning for Summarization | 评估思考预算是否值得 | 预算是配置，实际消耗未完整报 | 八集固定子集/多模型策略 | 大预算既未稳定提高质量，也无总费用认证 |

来源：[LT Signals · §5/附录C/H](https://proceedings.iclr.cc/paper_files/paper/2026/file/03e81b3bdb6c0a61093defd319d12203-Paper-Conference.pdf)；[ARLCP · §4—5](https://proceedings.iclr.cc/paper_files/paper/2026/file/08fe50bf209c57eecf0804f9f9ed639f-Paper-Conference.pdf)；[CoT Compression Conditions · §3—6](https://aclanthology.org/2026.emnlp-main.1543.pdf)；[TRS · §3—6/F](https://aclanthology.org/2026.acl-industry.154.pdf)；[Reasoning for Summarization · §3—5/表3](https://aclanthology.org/2026.findings-acl.859.pdf)。

### “免训练特征”与“无标签选择器”分开

LT的净变化、累计变化和方向一致性都直接由hidden states构造；完整trace阈值仍在含答案正确性的校准集上选择，Combined也使用校准标签。早选则明确训练random forest。它不需要额外teacher生成来算线上特征，但需要内部hidden访问与历史校准，不能当黑盒API即插即用。Aligned以首末状态定义，早期实验不使用尚未出现的最终状态，而是仅用Net/Cumulative的当前prefix。[LT Signals · §3/5/附录C](https://proceedings.iclr.cc/paper_files/paper/2026/file/03e81b3bdb6c0a61093defd319d12203-Paper-Conference.pdf)。

表1的“省70%”相对生成五条完整答案的总reasoning token，并非相对单条普通推理。完整trace依次少采样和五条并行各到2K后删四条的执行协议不同，墙钟、峰显存、hidden统计和classifier开销未在该token指标中认证。表2的Qwen/ST-BoN GPQA63.63相对MV63.96应降0.33pp，原印+2.54的delta不采用。[LT Signals · 表1—2](https://proceedings.iclr.cc/paper_files/paper/2026/file/03e81b3bdb6c0a61093defd319d12203-Paper-Conference.pdf)。

### 反思、符号和结构的对照不能压成单一规律

ARLCP把反思关键词次数当已生成rollout的复杂度信号，再在正确响应上计算归一惩罚。部署不需要先为新题生成16条；这是训练期采样成本。反思词多与错误相关，也受题难和输出长度影响，不能从条件统计证明关键词导致错误。删掉反思惩罚后长度更短但准确增益较小，支持的是组合reward的经验取舍。[ARLCP · 算法1/表1—2](https://proceedings.iclr.cc/paper_files/paper/2026/file/08fe50bf209c57eecf0804f9f9ed639f-Paper-Conference.pdf)。

CoT Compression Conditions将step/token剪枝和四种改写强度交叉。表3不同信号保留step的Jaccard在强删时可低到.36，不能概括所有预算均70—80%共同骨架；Math-Long四级准确24.0/24.6/21.8/23.2也不支持“每一步严格单调下降”。其更扎实的发现是：压teacher、压训练token和压student部署输出必须分别测量。Short/Long来自不同corpus，观察不自动隔离长度本身的因果作用。[CoT Compression Conditions · 表3/图3/图5](https://aclanthology.org/2026.emnlp-main.1543.pdf)。

### 经验复用与少思考都要允许负结果

TRS在GPT-OSS代码54.2→58.3%的同时completion5080→5177、估计费用104.8%；数学经验卡注入短分类任务费用还平均增加75.9%/59.2%。固定500题、同retriever的表示对照改善了控制，但2.5K结构卡与93K完整库之间同时存在覆盖变化，不能全归“卡片结构”。外部120题direct32次/TRS8次仅作描述性比较。[TRS · 表1—3/5/附录I-J](https://aclanthology.org/2026.acl-industry.154.pdf)。

摘要评测进一步显示质量指标的分歧：Gemini ArXiv预算0→1024，ROUGE .2284→.1954、AlignScore .8779→.7472，而SummaC .4831→.5317上升。可以得出“额外预算未稳定改善摘要”，不能说所有保真指标都必然下降。预算配置还不是实际消费，最终summary长度也不含SC候选、judge、迭代调用或内部think，原文没有给完整服务成本结论。[Reasoning for Summarization · 表3/表14](https://aclanthology.org/2026.findings-acl.859.pdf)。

## 决策信号的取得，决定省下的是哪一段计算

| 工作 | 何时取得短表示/停止信号 | 额外训练与调用 | 数值及解释边界 |
| --- | --- | --- | --- |
| SAT | 每个newline步骤后Pilot反馈 | PRM蒸馏30M encoder+小头，状态机标签 | MATH时间.63×约1.59×速度；难题有准确损失 |
| Confidence Leaps | 每chunk强制试答后看选项概率变化 | 额外probe；τ按准确率选择 | Qwen GPQA省31.5%仅覆盖10.6%的触发子集 |
| CONCISON | 一次生成时遵守去冗余/缩写规则 | ~300输入token，tokenizer字典；无参数训练 | GPT-OSS输出-62%，精度68.8→65.8，非无损 |
| Interlat | 训练sender直接生成8—128 latent位置 | 接收adapter和sender分阶段训练 | 24×对应消息生成，不等交互任务总时间 |

来源：；[SAT · 图9/附录F.6](https://aclanthology.org/2026.acl-long.2009.pdf)；[Confidence Leaps · §4/表1](https://aclanthology.org/2026.eacl-short.43.pdf)；[CONCISON · 表1/附录H](https://aclanthology.org/2026.aacl-long.268.pdf)；[Interlat · 表3](https://aclanthology.org/2026.acl-long.1248.pdf)。

### 停止位置不能借未来信息，收益不能只报触发子集

Confidence Leaps可在当前prefix做概率probe，所以在线不需要gold；但论文分析中的“转向正确答案”是事后有标签分组，阈值也按评估准确率最优点选择，独立留出校准未清楚交代。Qwen3 GPQA覆盖10.6%、触发时省31.5%，不等整个数据集省31.5%；总体token加权比例也不能仅用两个样本平均百分比相乘。所有prefix探测的forward和cache fork开销仍需量。[Confidence Leaps · §2—4/表1](https://aclanthology.org/2026.eacl-short.43.pdf)。

SAT通过受训步骤正确性代理控制详略，不是直接发现一条链已经正确。过难持续SLOW也可能进入SKIP；AIME25多数失败仍撞上限。小Pilot在Qwen32B五集TPS接近基线，支持该栈开销低；不能外推任意Pilot都免费，7B评估器变体反而显存1.49×、TPS .67×。[SAT · §4—5/图9/附录F.6](https://aclanthology.org/2026.acl-long.2009.pdf)。

### 代理重要性与答案信息的理论距离

CONCISON的next-token JS实验是另一种有用代理：FineWeb短prefix上的分布变化小，并不等完整推理无损；strip-continue仍容许5—8pp差，箭头替换Gemma的top1一致率约65—70%。保护数值/否定的“hard invariant”只是prompt要求，没有受约束解码强制器。GPT-OSS analysis答案漏提取约10—15%、部分Nemotron reasoning被strip，对不同提示影响相同也未独立证明。[CONCISON · §4/附录D/F/H](https://aclanthology.org/2026.aacl-long.268.pdf)。

### 潜在空间通信的表示与计时分母

Interlat真正学习短latent序列，适合与soft context/训练缩短比较；每个向量位置包含BF16×hidden维度的字节，不能等价8个离散token ID。表3的9.19→.39s是消息生成约24×，同时seen70.48→64.00、unseen65.42→57.46；训练8latent .20s对应另一训练条件与66.43/60.45。不能用Full质量配最短时间。该工作不直接支持黑盒API或任意未适配接收模型。[Interlat · §3—5/表3/Limitations](https://aclanthology.org/2026.acl-long.1248.pdf)。

## 压短监督、压短think和压短全部生成，必须分开

| 方法 | 训练时改变什么 | 部署/计账对象 | 关键证据 |
| --- | --- | --- | --- |
| LC-R1 | 借gold与3B extractor删首次正确答案后尾部，在编辑轨迹上GRPO | 正常生成；VT是事后诊断 | 7B GSM91.6→88.1，1842→450；高VT不等推理充分 |
| Entropy-Guided | 先短正确轨迹正样本训练，再探索恢复 | entropy是诊断，非线上门控 | 1.5B明显短，7B AIME/MATH仍有损；定理仅一方向相消 |
| Post-think Targets | 全链后蒸馏teacher自己写的post-think | 明确合计&lt;/think&gt;后所有生成 | R1 29.2%/6974中位token→18.5%/511，少但非保Full能力 |
| UCoT | 小模型预测soft先验+回答器利用训练 | compressor前向+soft输入+剩余生成 | GSM比TokenSkip高3.08pp仍低Full5.62pp |
| STACK | 搜索/双分布/早停构造短对+MDPO | 控制用于在线采训练对，测试全账范围不足 | 1.5B数学平均+4.8pp、-59.9%；非所有TE点最佳 |
| CAVEWOMAN | 不训参数，以语言约束压输出 | 真实API token价、neutral/CoT基线分别看 | 对逐步推理基线约1.7×，对neutral常约1.2×且有变贵点 |

来源：[LC-R1 · §3/表2/附录B/C](https://aclanthology.org/2026.acl-long.146.pdf)；[Entropy-Guided · §4/表1/附录A—E](https://aclanthology.org/2026.findings-emnlp.837.pdf)；[Post-think Targets · 表2](https://aclanthology.org/2026.findings-acl.734.pdf)；[UCoT · 表1/§4](https://aclanthology.org/2026.acl-long.1810.pdf)；[STACK · 表1—3/附录A](https://aclanthology.org/2026.findings-acl.1128.pdf)；[CAVEWOMAN · §4/附录A/H](https://aclanthology.org/2026.emnlp-main.1235.pdf)。

### 后半段计算会迁移，不能只数可见think

Post-think Targets在同teacher/题集上显示，强制较早输出&lt;/think&gt;会诱使模型在后续说明继续计算。其预算明确使用全部生成，是理解许多“思考缩短”结果的关键控制。post-think蒸馏形成较好accuracy—length frontier，却仍从Full29.2%降至18.5%，中位数511也不能代替总token均值费用。附录D的8latent COCONUT是激进段级适配失败，作者明确不据此否定长链latent推理可能性。[Post-think Targets · §3—5/表2/附录D](https://aclanthology.org/2026.findings-acl.734.pdf)。

LC-R1把首次出现正确答案作为尾部删除位置，gold和3B extractor均在训练/诊断使用；它不是无gold在线发现“已经正确”。答案在链里出现不保证推导已经充分，后续检查也未被逐项验证为因果无用。附录人审494/500正确定位支持边界定位代理，不能升级为任意推理必要性的证明。[LC-R1 · §3/附录B](https://aclanthology.org/2026.acl-long.146.pdf)。

### 分阶段优化有效，不等证明混合目标必然停滞

Entropy-Guided提供了阶段顺序、clipping阈值与reward形状的实测控制；训练集校准4096也避免用测试调阈值。但定理只说明特定λ*使某方向v上的导数为零，不意味着完整梯度消失。以∇accuracy=(2,1)、∇length=(1,0)、v=(1,0)、λ=2为例，联合梯度=(0,1)，仍可沿另一方向提高准确率而不增加长度。有限代数检查限制理论外推，未否认阶段法的实际收益。[Entropy-Guided · §3/附录A/E](https://aclanthology.org/2026.findings-emnlp.837.pdf)。

LC-R1在f(o)编辑轨迹上评估πold(f(o))，一般不等“采原链再编辑”的行为分布；UCoT的非负目标Lsem×R也允许任一因子为零，不能仅从乘积最小推出两个目标都完备。这些是打印目标与采样定义的边界，需要实现和受控实验进一步辨别，不属于本专题已运行模型后得出的程序故障结论。[LC-R1 · 式7—9](https://aclanthology.org/2026.acl-long.146.pdf)；[UCoT · 式8—9/算法2](https://aclanthology.org/2026.acl-long.1810.pdf)。

STACK的熵门控试图区分犹豫与冗余，搜索还能补知识；低熵证据却不必真实，两个步骤答案稳定也可能稳定地错。表3去early-stop的AIME57.1接近57.4、链更长，支持部分节省来自尾部控制；一致性变体57.5更高但更长。不能把最短、最好精度与最低总费用从不同点拼成同一系统。[STACK · 表3/附录B](https://aclanthology.org/2026.findings-acl.1128.pdf)。
