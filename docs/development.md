[返回论文目录](../README.md)

# 从前序方法到新知识评测

## 2024年底：检索后证据选择

[EXIT](https://aclanthology.org/2025.findings-acl.253.pdf#page=7)于2024-12首次公开、2025年发表于ACL Findings。它把完整文档背景放回句子相关性分类，以并行Yes/No评分代替自回归摘要。研究对象从“尽量删短”细化为“是否保存了当前问题需要的证据、压缩器本身是否足够快”。

## 2025年初：重要性判断与表示容量分化

[EHPC](https://proceedings.nips.cc/paper_files/paper/2025/file/e356ed5f27885c79c7cb597bb1107c94-Paper-Conference.pdf#page=8)通过内部评估头筛选文本token；[DAST](https://arxiv.org/html/2502.11493v1#S3)把局部/全局信息转化为软token的块间容量；[PISCO](https://aclanthology.org/2025.findings-acl.800.pdf#page=5)用任务相关蒸馏联合适配压缩与读取。它们不是同一压缩器的不同名字：自然语言输出、内部向量与访问模型内部的要求各不相同。

## 2025年中：从一次压缩到自适应消费

[ACC-RAG](https://arxiv.org/html/2507.22931v3#S4)将表示前缀按粒度训练，并让选择器判定当前上下文是否足够。它说明预算可被决策，但理想前缀选择与真实停止策略仍存在差距。主表质量—首token时间的取舍应保留，不能只摘录摘要的加速结论。

## 2026年底：压缩器能否保留新事实

[Soft Compression · New Knowledge](https://arxiv.org/html/2612.00825v1#S3)把熟悉Wikipedia QA之外的新知识引入比较，发现部分向量压缩器会丢失回答需要的实体；索引时的重建细化可恢复一部分。它进一步把在线延迟、离线费用和知识保真区分开来。这是本组新增证据所支持的研究变化，不是对2026全部压缩研究的完整概括。

## 2026年：推理预算细分到训练目标和表达方式

[PACE](https://aclanthology.org/2026.findings-acl.1545.pdf#page=5)控制前缀与题目难度，[CIB](https://arxiv.org/html/2603.08462v3#S5)改变长度成本的语义定义，[MIST](https://arxiv.org/html/2608.31066v3#S4)改变哪些轨迹token进入监督，[ConfSFT](https://arxiv.org/html/2609.31619v1#S5)只训练中间状态的自信度，[Shorthand for Thought](https://arxiv.org/html/2604.26355v7#S5)改变反复出现的推理短语怎样被分词。这些机制分别改变策略、监督和表达接口；不能用一个最高token节省概括其研究增量。

[OSCAR](https://proceedings.iclr.cc/paper_files/paper/2026/file/064aae662bdd38d031e33596b215d50c-Paper-Conference.pdf#page=5)于2025年首次公开、2026年正式发表于ICLR，将问题相关的小型软压缩器放入在线RAG，并与重排共享表示。它是输入侧预算研究的另一服务设计，不能把其正式发表年误写为首次公开年。

## 2024年底至2025年：视觉容量与缓存复用

[Dynamic-VLM](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_Dynamic-VLM_Simple_Dynamic_Visual_Token_Compression_for_VideoLLM_ICCV_2025_paper.html)把总视觉预算拆为帧数与每帧细节，但同时包含合成QA与训练扩展；[STTM](https://arxiv.org/html/2507.07990v1#S3)在冻结模型中利用局部时空冗余。[KVzip](https://arxiv.org/html/2505.23416v2#S3)转向同一上下文的新问题复用，[GraphKV](https://aclanthology.org/2025.emnlp-main.1112/)则在原有分数上校正重复选择。这些前序工作构成比较背景，未充作2026年度研究数量。

## 2026年：从选择集合到未来访问、状态与监督

[TriAttention](https://arxiv.org/html/2604.04921v1#S4)用查询中心估计未来访问，[EvoComp](https://arxiv.org/html/2604.17087v1#S3)把任务损失搜索转成可在线运行的选择器，[CoViST](https://arxiv.org/html/2609.33397v1#S3)把位置与贡献状态显式带入attention。它们提示后续研究不只应问删多少，也要问保留下来的对象是否仍具有适当语义、位置和可复用性。这是本组样本支持的机制联系，不是对全年趋势的全量统计。

## 2026年中至秋：从固定集合到误差、约束与变化需求

[CompressKV](https://arxiv.org/html/2606.24467v1#S3)把语义检索头选择与跨层误差预算组合；[风险论文v2](https://arxiv.org/html/2607.01520v2#S4)明确未来query分布知识对minimax风险的影响；[MetaKV](https://arxiv.org/html/2609.07966v1#S3)把是否答对且满足真实资源约束作为配置选择目标。这些工作分别改变选择信号、理论刻画和系统决策层，不能只按“更大压缩比”描述进展。

视觉侧，[DSTP](https://arxiv.org/html/2604.12358v2#S4)暴露静态prefill选择与decode需求变化的冲突；[AVTP](https://aclanthology.org/2026.findings-emnlp.122/)说明跨架构选层和FA2兼容是多图部署条件；[CoverPruner](https://aclanthology.org/2026.emnlp-main.349/)把选择改为被删token的覆盖目标，但仍保留小目标与动态需求边界。这里是本组正文支持的机制联系，不是全年度完整趋势普查。

## 2023—2024：从条件困惑度走向可训练选择器

[LLMLingua](https://arxiv.org/html/2310.05736v2)将示例预算、迭代token删除与压缩器对齐放在同一框架；[LongLLMLingua](https://arxiv.org/html/2310.06839v2)紧接着把问题相关性、文档顺序与答案恢复纳入长输入压缩。两者不是同一曲线上单纯增加倍率：后者的NQ重排增益表明，减少位置噪声也是质量来源。

[LLMLingua-2](https://arxiv.org/html/2403.12968v2)把在线小语言模型困惑度过程替换成离线GPT-4标签蒸馏的双向分类器，推进问题无关和低压缩开销接口；它在LongBench与问题感知方法仍有质量差异。同年的[SnapKV](https://arxiv.org/html/2404.14469v2)则转向prefill后的prompt KV：通过尾部注意力选代表，节约后续decode访问，却保留完整prefill与增长的生成KV。两条路线改变不同计算阶段，不可只凭token数合并。

## 2026：任务结构、推理控制与大规模潜在接口分化

[CodePromptZip](https://arxiv.org/html/2502.14925v2)在Java检索示例上学习语法类别的任务优先级；[IterCOMP](https://arxiv.org/html/2608.13588v1)按多跳可回答性迭代积累；[EffComp](https://arxiv.org/html/2611.02766v1)把句子选择的SFT、GRPO及正例回放组合起来。这些结果支持压缩策略需要任务与证据结构，但不证明更复杂控制器总是更划算。

软表征的另一条变化来自[GMSA](https://arxiv.org/html/2505.12215v2)的组均值/语义对齐与[LCLM](https://arxiv.org/html/2606.09659v2)的大规模分阶段端到端训练。后者的架构搜索表明，adapter选择随训练尺度与倍率变化；“均值损失信息，所以必然更差”或“注意力对齐普遍必需”都超过现有证据。[Activation Aggregation](https://arxiv.org/html/2607.08399v1)把问题缩到单patch可携带多少任务信息，域外损失与长文缺口同样重要。

与输入路线并行，[CROP](https://aclanthology.org/2026.aacl-long.45.pdf#page=4)将优化移到离线系统提示，以短输出减少decode负担；[Compression in the Wild](https://arxiv.org/html/2604.02985v1)则对成熟输入压缩器进行部署压力测试，揭示外围实现与优化框架会改变速度收益。综合判断：研究焦点正在从最大压缩倍率转向接口、任务完整性、训练成本和真实服务边界的共同约束，尚不是所有方向都已统一证明获益。

## 2026输出压缩：从统一长度惩罚走向决策位置

[ADaPT](https://aclanthology.org/2026.findings-acl.165.pdf)把效率压力集中到模式选择首token，[Step Pruner](https://aclanthology.org/2026.findings-acl.94.pdf)以组内正确步骤数作奖励，[TokenProbe](https://arxiv.org/pdf/2609.33970v1)针对窗口/正确rollout选择性塑形。它们共同细化“奖励施加在哪里”，却不是同一算法：ADaPT路由快慢模式，Step Pruner优化段落数量，TokenProbe区分可预测性窗口；均保留原始质量—长度取舍。

在线控制形成另一支：[Decide Early / Explain Later](https://aclanthology.org/2026.findings-emnlp.2412.pdf)以受干预答案轨迹训练停止probe；[NEAT](https://aclanthology.org/2026.findings-acl.1231.pdf)把终止激活压缩到小规模神经元校准；[DTSR](https://aclanthology.org/2026.acl-long.1080.pdf)以反思词和间隔节制额外充分性检查。三者改变标签、内部接口和额外调用的分配，不能仅用“免训练/早停”一个名字归并。

多模态中[EntropyPrune](https://aclanthology.org/2026.findings-emnlp.385.pdf)压视觉输入表示，[VIG](https://aclanthology.org/2026.findings-emnlp.219.pdf)训练减少输出CoT，两者作用阶段不同。前者通过谱熵定位层和token，后者以有图/去图熵差奖励信息密度。VIG附录承认经验熵差可为负，也明确依赖不等于正确性/必要性；这些界限使其更适合作为训练代理，而非无条件视觉信息定理。

[Art of Efficient Reasoning](https://aclanthology.org/2026.emnlp-main.819.pdf)的多预算与条件长度分析，以及[TLDR](https://aclanthology.org/2026.acl-long.1856.pdf)的训练数据权重变化，将研究焦点带回训练成本、难度和选模约束。跨论文综合判断：更有效率的推理不仅要少写，还要明确在何阶段付了代价、保留了哪些纠错机会，以及结论在怎样的预算与质量约束下成立。

## 长序列解码：从草稿缓存到验证与调度

2025首次公开、2026正式发表的LongSpec和SpecExtend分别代表专训草稿/共享target KV与免新训练/动态裁剪draft KV。它们都保留target验证，因此主要目标是让草拟与验证更快，而非删短思考文本。SPIDE把重点移向串并行切换，SV增加接受概率信息与验证长度调度，DART进一步减少自回归草拟依赖；ConfSpec转向步骤语义判别，需要接受近似质量和不同保证。它们之间是机制分化，不是同平台速度榜的连续纪录。[LongSpec](https://aclanthology.org/2026.acl-long.83.pdf)；[SpecExtend](https://aclanthology.org/2026.findings-acl.2153.pdf)；[SPIDE](https://aclanthology.org/2026.findings-acl.1040.pdf)；[Speculative Verification](https://aclanthology.org/2026.findings-acl.1809.pdf)；[DART · Decoding](https://aclanthology.org/2026.emnlp-main.492.pdf)；[ConfSpec](https://aclanthology.org/2026.acl-long.1221.pdf)。

## 2026：执行轨迹和保证条件成为评测对象

Beyond Token Savings把Agent压缩从单prompt比例扩到成功率、任务替换、调用与缓存输入估计；ASTC尝试以原生状态及硬信息保护减少外部摘要。HiKV把选择器带入硬件访存和排序设计，VerKV明确区分精确证书与部署草图误差。与此同时，Efficiency Decomposition拆开完成与正确，Read/Think在共享窗口中追踪通信的机会成本。由这些工作可归纳的进展是更细地定义资源和保证对象；这属于跨论文综合，不是一个新实验已证明的普适法则。[Beyond Token Savings](https://arxiv.org/pdf/2609.32961v1)；[ASTC](https://arxiv.org/pdf/2610.41291v2)；[HiKV](https://arxiv.org/pdf/2607.22389v1)；[VerKV](https://arxiv.org/pdf/2611.11319v1)；[Efficiency Decomposition](https://arxiv.org/pdf/2602.09805v2)；[TB-MAD / Read or Think](https://arxiv.org/pdf/2610.23246v1)。

## 从高分辨率取样到多模态推理证据

ICCV2025 TEVA在视觉编码前选择局部细节并以SO数据适配动态patch；2026 CondenseVLM以覆盖与局部合并在冻结模型上压输入，V-Skip则离线压输出CoT再蒸馏。它们形成“看哪里/怎样表示/说多少”的不同轴。VTC-Bench进一步将全局可答题与降采样失败题分开，表明平均高保留不等于细节能力完全保留。该发展联系是机制综合，不是相同模型上的年度速度纪录。[TEVA](https://openaccess.thecvf.com/content/ICCV2025/papers/Jiang_Token-Efficient_VLM_High-Resolution_Image_Understanding_via_Dynamic_Region_Proposal_ICCV_2025_paper.pdf)；[CondenseVLM](https://aclanthology.org/2026.emnlp-main.771.pdf)；[V-Skip · CoT](https://aclanthology.org/2026.acl-long.887.pdf)；[VTC-Bench](https://aclanthology.org/2026.acl-long.195.pdf)。

## 从长度控制到预算与执行接口

SelfBudgeter显式先报token预算，HAB同时分问题与步骤层级，LAPO以成功轨迹经验长度作为训练自述计划。AnySearch把预算单位换成外部搜索call；CompressAgent和AttnCompress分别评估控制说明与动态历史被压缩后的执行。由这些研究可看到的进展是预算对象、验证信息和样本总体逐渐被明确，不能把所有“自适应”合成一个方法优劣序。[SelfBudgeter](https://aclanthology.org/2026.findings-acl.1063.pdf)；[HAB](https://aclanthology.org/2026.findings-acl.1965.pdf)；[LAPO](https://aclanthology.org/2026.findings-emnlp.1797.pdf)；[AnySearch](https://aclanthology.org/2026.findings-emnlp.1857.pdf)；[CompressAgent](https://arxiv.org/pdf/2608.01056v1)；[AttnCompress](https://arxiv.org/pdf/2609.08318v1)。

## 从删token推进到计算位置与信息访问

这一阶段的机制覆盖了LLM输入前的粗细混合、层内渐进剪枝、视觉query跳过、循环state承载、KV维度压缩，以及输出几何串行化的替换。TransPrune和ZOO虽2025预印本首发，正式CVPR2026身份独立记录；Foveated目前保预印本并注明作者声称workshop，不能与NeurIPS主会混列。这条发展线是计算位置的扩展，不能简化为按年份越来越快。[TransPrune](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_TransPrune_Token_Transition_Pruning_for_Efficient_Large_Vision-Language_Model_CVPR_2026_paper.pdf)；[ZOO-Prune](https://openaccess.thecvf.com/content/CVPR2026/papers/Kim_ZOO-Prune_Training-Free_Token_Pruning_via_Zeroth-Order_Gradient_Estimation_in_Vision-Language_CVPR_2026_paper.pdf)；[Foveated Compression](https://arxiv.org/pdf/2610.07729v2)；[Stateful Hybrid](https://arxiv.org/pdf/2603.00198v2)；[SemGeo](https://arxiv.org/pdf/2611.22577v1)。

同时，强降采样、可部署选择与oracle差距，以及cache节约却墙钟变慢的结果，使“更少token”逐步变成带信息价格和执行后果的受限优化问题。ALR+IRA进一步把草稿训练的target rollout算入成本。该综合来自不同设置，表达研究问题的联系，不构成跨论文速度排名。[Foveated Compression](https://arxiv.org/pdf/2610.07729v2)；[AnchorKV](https://aclanthology.org/2026.emnlp-main.2428.pdf)；[ALR + IRA](https://arxiv.org/pdf/2609.38795v2)。

## 从压缩器设计走向信息访问与执行协议

EnComp与BRIEF-Pro展示两种训练摊销：小encoder把训练反事实压进一次评分，自回归摘要器把oracle/gold-likelihood剪枝蒸馏成可读总结；OpticalRAG和Z-tokens则改变信息载体及reader接口。MADARA进一步提示，某些收益可能来自单文档隔离而非更精细评分。发展关系在于信息如何进入推理和监督，而非所有方法沿同一压缩率方向替换。[EnComp](https://aclanthology.org/2026.aacl-long.39.pdf)；[BRIEF-Pro](https://aclanthology.org/2026.findings-acl.696.pdf)；[OpticalRAG](https://arxiv.org/pdf/2611.13675v2)；[Z-tokens](https://arxiv.org/pdf/2603.25340v2)；[MADARA](https://arxiv.org/pdf/2606.25191v1)。

缓存方向同时分开了浅层完整prefill、未来重要度估计、头预算与跨查询复用。FastKV、LookaheadKV、REAL和A³各自处理其中一部分；需要校准、训练或离线cache的选择，都是信息价格的一部分。预算方向的经验前沿和定理核对则表明，取得更高效分数与满足应用质量约束仍是两步。这些是跨论文机制综合，不构成时间或性能的统一排名。[FastKV](https://aclanthology.org/2026.findings-acl.1610.pdf)；[LookaheadKV](https://proceedings.iclr.cc/paper_files/paper/2026/file/746222c1871d3fa7a94bdacabc34e26c-Paper-Conference.pdf)；[REAL](https://aclanthology.org/2026.acl-long.1811.pdf)；[A³ · KV Fusion](https://aclanthology.org/2026.emnlp-main.113.pdf)；[Plan-and-Budget](https://proceedings.iclr.cc/paper_files/paper/2026/file/ae8d4084f418bb51575c2ca6c658a05b-Paper-Conference.pdf)；[RACER](https://github.com/mlresearch/v306/raw/refs/heads/main/assets/zhang26iv/zhang26iv.pdf)。

## 压缩研究开始检验重要度信号本身

Information Horizon比较深层精细selector与random，Linguistic Rules比较CPU规则与神经评分，HAWK区分head贡献，LT观察hidden轨迹是否能预测成功。这些研究把问题从“设计更复杂的分数”推进到“在哪一层、对什么任务、用什么可获得信号值得做选择”。随机对照的结果依层深和任务，不是所有精细选择都无用。[Information Horizon · 正文方法与主要实验](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_When_Token_Pruning_is_Worse_than_Random_Understanding_Visual_Token_CVPR_2026_paper.pdf)；[Linguistic Rules · 正文方法与主要实验](https://aclanthology.org/2026.emnlp-main.511.pdf)；[HAWK · 正文方法与主要实验](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhu_HAWK_Head_Importance-Aware_Visual_Token_Pruning_in_Multimodal_Models_CVPR_2026_paper.pdf)；[LT Signals · 正文方法与主要实验](https://proceedings.iclr.cc/paper_files/paper/2026/file/03e81b3bdb6c0a61093defd319d12203-Paper-Conference.pdf)。

同时，DUET/Unified ST展示外部表示和内部计算的组合，Geo3D/ForestPrune引入跨视角或跨帧结构。训练压缩与经验复用也进入更严格的反证阶段：CoT蒸馏测实际student长度，TRS报告更贵的任务，摘要研究测试更多思考仍无稳定收益。技术演进由这些受控差异支持，不构成跨硬件、跨任务的统一排行榜。[DUET-VLM · 正文方法与主要实验](https://openaccess.thecvf.com/content/CVPR2026/papers/Singh_DUET-VLM_Dual_stage_Unified_Efficient_Token_reduction_for_VLM_Training_CVPR_2026_paper.pdf)；[Unified ST Compression · 正文方法与主要实验](https://openaccess.thecvf.com/content/CVPR2026/papers/Du_Unified_Spatiotemporal_Token_Compression_for_Video-LLMs_at_Ultra-Low_Retention_CVPR_2026_paper.pdf)；[Geo3DPruner · 正文方法与主要实验](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Geometry-Guided_3D_Visual_Token_Pruning_for_Video-Language_Models_CVPR_2026_paper.pdf)；[ForestPrune · 正文方法与主要实验](https://openaccess.thecvf.com/content/CVPR2026F/papers/Ju_ForestPrune_High-ratio_Visual_Token_Compression_for_Video_Multimodal_Large_Language_CVPRF_2026_paper.pdf)；[CoT Compression Conditions · 正文方法与主要实验](https://aclanthology.org/2026.emnlp-main.1543.pdf)；[TRS · 正文方法与主要实验](https://aclanthology.org/2026.acl-industry.154.pdf)；[Reasoning for Summarization · 正文方法与主要实验](https://aclanthology.org/2026.findings-acl.859.pdf)。

## 预算分配与信号获取进入同一个优化问题

从固定淘汰分数到EntroKV分配预算、ConsistKV利用层间差异、LKV学习静态head与内容选择，再到ContrastKV预构建复用，变化是把“额度”和“留谁”逐步分开。HalluKV还按生成内容的角色调整回看源文，MaskKV说明扩散模型缓存有独立时序与系统条件。这些工作构成结构与成本的细化，不能视为按年份普遍性能递增的排行榜。[EntroKV · 方法与主要实验](https://github.com/mlresearch/v306/raw/refs/heads/main/assets/gao26a/gao26a.pdf)；[ConsistKV · 方法与主要实验](https://aclanthology.org/2026.findings-emnlp.1793.pdf)；[LKV · 方法与主要实验](https://aclanthology.org/2026.emnlp-main.1183.pdf)；[ContrastKV · 方法与主要实验](https://aclanthology.org/2026.acl-long.417.pdf)；[HalluKV · 方法与主要实验](https://aclanthology.org/2026.acl-long.1542.pdf)；[MaskKV · 方法与主要实验](https://aclanthology.org/2026.findings-acl.170.pdf)。

输出端也形成训练评分、线上Pilot、额外probe、单次prompt与latent消息的分工。SAT把轻评估器带到线上，Leaps用概率增量早停，CONCISON靠表示约束一次生成，Interlat训练连续通信。共同趋势是降低文字步骤数，但额外信号、输入前缀、向量字节及困难题损失决定实际收益。[SAT · 方法与主要实验](https://aclanthology.org/2026.acl-long.2009.pdf)；[Confidence Leaps · 方法与主要实验](https://aclanthology.org/2026.eacl-short.43.pdf)；[CONCISON · 方法与主要实验](https://aclanthology.org/2026.aacl-long.268.pdf)；[Interlat · 方法与主要实验](https://aclanthology.org/2026.acl-long.1248.pdf)。

## 从压缩表示到训练使用方式与评测证据

EDD+PCT代表改变串行执行的早期路径；soft context发展到Memory Utilization RL后，把训练目标从“记住”推进到“会使用”；UCoT/Interlat则探索把推理先验与通信直接放到连续空间。CacheNotes和ManyICL把任务先验、全局memory与局部原文证据的分工变成可测问题。[EDD + PCT · 正文机制与实验](https://aclanthology.org/2025.acl-long.486.pdf)；[Memory Utilization RL · 正文机制与实验](https://aclanthology.org/2026.acl-long.682.pdf)；[UCoT · 正文机制与实验](https://aclanthology.org/2026.acl-long.1810.pdf)；[Interlat · 正文机制与实验](https://aclanthology.org/2026.acl-long.1248.pdf)；[CacheNotes · 正文机制与实验](https://aclanthology.org/2026.eacl-long.309.pdf)；[Compression + Retrieval · 正文机制与实验](https://aclanthology.org/2026.findings-aacl.179.pdf)。

与此同时，Post-think Targets、CAVEWOMAN和KV Faithfulness提醒评测必须追踪计算迁移、语义参照与答案背后的证据；LaT还展示视觉访问和文本思考能够通过训练重新安排。这些工作扩展研究边界，却不构成“越新越无损越快”的统一时间线。不同来源的失败条件与正结果需要共同保留。[Post-think Targets · 正文机制与实验](https://aclanthology.org/2026.findings-acl.734.pdf)；[CAVEWOMAN · 正文机制与实验](https://aclanthology.org/2026.emnlp-main.1235.pdf)；[KV Faithfulness · 正文机制与实验](https://aclanthology.org/2026.findings-emnlp.350.pdf)；[LaT · 正文机制与实验](https://aclanthology.org/2026.findings-acl.1241.pdf)。
