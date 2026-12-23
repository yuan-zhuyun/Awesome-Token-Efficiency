[返回论文目录](../README.md)

# 研究问题与证据地图

按方法、实验工作点与适用条件建立机制联系，比较时固定任务、模型和预算。

| 研究问题 | 已有证据与区别 | 还需要辨别什么 |
| --- | --- | --- |
| 信息密集块是否应多分容量？ | [DAST](https://arxiv.org/html/2502.11493v1#S3)用PPL与注意力分配；[ACC-RAG](https://arxiv.org/html/2507.22931v3#S4)把重要信息置于可读取前缀 | 总预算相同的选择收益，打分/校准费用以及罕见但关键证据的保留 |
| 硬抽取还是软向量？ | [EHPC](https://proceedings.nips.cc/paper_files/paper/2025/file/e356ed5f27885c79c7cb597bb1107c94-Paper-Conference.pdf#page=8)保留token，[EXIT](https://aclanthology.org/2025.findings-acl.253.pdf#page=7)保留句子，[PISCO](https://aclanthology.org/2025.findings-acl.800.pdf#page=5)保存向量 | 模型接口、可核查原文、重建与任务质量，以及迁移到新模型的成本 |
| RAG压缩会不会依赖已知事实？ | [PISCO](https://aclanthology.org/2025.findings-acl.800.pdf#page=5)报告常见QA泛化；[Soft Compression · New Knowledge](https://arxiv.org/html/2612.00825v1#S3)另测替换实体、更新和新事件 | 原文可答但压缩丢失、检索失败与模型记忆覆盖三种原因须分开 |
| 动态停止可靠吗？ | [ACC-RAG](https://arxiv.org/html/2507.22931v3#S4)实际选择器与理想累计Match分列 | 控制总预算后的提升、停止错误在困难题上是否集中以及校准分布变化 |
| 速度收益来自哪里？ | [EXIT](https://aclanthology.org/2025.findings-acl.253.pdf#page=7)显示更多FLOPs仍可因并行降低时延；[EHPC](https://proceedings.nips.cc/paper_files/paper/2025/file/e356ed5f27885c79c7cb597bb1107c94-Paper-Conference.pdf#page=8)分离两阶段费用 | 输出长度、batch、GPU利用率、压缩器大小与计费范围的交互 |
| 多查询复用是否划算？ | [PISCO](https://aclanthology.org/2025.findings-acl.800.pdf#page=5)可离线编码；[Soft Compression · New Knowledge](https://arxiv.org/html/2612.00825v1#S3)只在索引细化向量 | 查询次数、文档更新频率、缓存失效及首次索引时延；单用户与吞吐服务分别评估 |
| 有训练和免训练如何比较？ | [EHPC](https://proceedings.nips.cc/paper_files/paper/2025/file/e356ed5f27885c79c7cb597bb1107c94-Paper-Conference.pdf#page=8)无参数训练但需探针；[EXIT](https://aclanthology.org/2025.findings-acl.253.pdf#page=7)需标注训练；[Soft Compression · New Knowledge](https://arxiv.org/html/2612.00825v1#S3)冻结权重但优化向量 | 什么被更新、监督来自哪里、训练与索引费用，不能只按一个training-free标签判断 |

## 推理压缩进一步要区分的问题

| 问题 | 证据联系 | 尚需辨别的条件 |
| --- | --- | --- |
| 同样的文本是否只是换了更短分词？ | [Shorthand for Thought](https://arxiv.org/html/2604.26355v7#S5)减少词表表达步数；[MIST](https://arxiv.org/html/2608.31066v3#S4)剪监督内容 | 新词表计数、真实decoder步数、语义信息和任务质量分别看 |
| 相同准确率如何证明？ | [Shorthand for Thought](https://arxiv.org/html/2604.26355v7#S5)区分等效/不确定/下降；[ConfSFT](https://arxiv.org/html/2609.31619v1#S5)报告不显著差异 | 预设等效界、题目为统计单位、逐题配对方差与原始运行记录 |
| 是否需要推理时控制器？ | [TALE](https://aclanthology.org/2025.findings-acl.1274.pdf#page=6)的EP需估计调用；[ConfSFT](https://arxiv.org/html/2609.31619v1#S5)不需早停；[PACE](https://aclanthology.org/2026.findings-acl.1545.pdf#page=5)撤去前缀策略 | 离线学习与在线决策费用、困难题校准和预算违约 |
| 置信度和必要性是否等于真实可靠性？ | [ConfSFT](https://arxiv.org/html/2609.31619v1#S5)用自身概率标签，[MIST](https://arxiv.org/html/2608.31066v3#S4)用内部一阶代理 | 与真实正确率的校准、干预验证、高阶交互和分布外失败 |
| 同名方法是否同一工作？ | [DAST](https://arxiv.org/html/2502.11493v1#S3)是块间软token分配；PACE引用的DAST是另一推理预算方法 | 以标题/作者/标识符核对，不能仅按简称合并引用 |

## 缓存、视觉与多查询的研究问题

| 问题 | 本组证据 | 尚待验证 |
| --- | --- | --- |
| 最近访问能代表未来吗？ | [TriAttention](https://arxiv.org/html/2604.04921v1#S5)用pre-RoPE中心；[KVzip](https://arxiv.org/html/2505.23416v2#S3)用原文重建 | 长推理状态、未来新问题与校准域变化分别评估 |
| 高分但相似的token能删吗？ | [GraphKV](https://arxiv.org/html/2509.00388v1#S7)衰减重复；[STTM](https://arxiv.org/html/2507.07990v1#S4)利用时空局部性 | 数字、OCR、否定和短暂事件上相似但不等价的证据 |
| 一个压缩代表应携带什么？ | [CoViST](https://arxiv.org/html/2609.33397v1#S3)显式保存贡献与原位置 | 固定选择集合后，内容、位置、质量权重对质量与内核成本的独立作用 |
| 离线搜索能转移在线成本吗？ | [EvoComp](https://arxiv.org/html/2604.17087v1#S3)答案损失标签加选择器 | 候选评估GPU时、重训频率与真实吞吐盈亏点 |

[完整七篇分析](kv-visual-comparison.md)保留单查询、复用和不同预算的区别。

## 从压缩率到未来需求与约束成功

| 问题 | 新证据 | 可解释边界 |
| --- | --- | --- |
| 无未来query时能统一保留什么？ | [风险论文](https://arxiv.org/html/2607.01520v2#S4)给出分布可见与未知两类minimax风险；KVzip在具体分布重建复用 | 理论单头MSE、最坏情形族与真实任务准确率不可混同 |
| 更少KV是否满足服务预算？ | [MetaKV](https://arxiv.org/html/2609.07966v1#S3)把正确与资源满足联合为CSR | 硬件相关预测仍可违约，内存只指KV |
| 某时刻相关的视觉token能一直相关吗？ | [DSTP](https://arxiv.org/html/2604.12358v2#S4)检测decode视觉需求并临时恢复 | reserved存储、并集超初始预算及额外延迟分别记录 |
| 相似代表是否足以覆盖证据？ | [CoverPruner](https://arxiv.org/html/2609.03158v1#S3)选择原代表；CoViST显式状态；STTM时空合并 | OCR、计数、短事件及变化需求不由相似性直接保证 |
| 架构适配与在线自适应如何分离？ | [AVTP](https://arxiv.org/html/2608.26806v2#S3)先离线选层，再在线图间调节 | 校准/内核兼容/名义最终预算不是同一维度 |

两组独立分析现为[KV六篇](kv-cache-comparison.md)、[视觉七篇](visual-token-comparison.md)；原[跨阶段七篇](kv-visual-comparison.md)作为桥接导读，存在条目重叠，不重复计研究数量。

## 从经典输入压缩追到2026：新的辨别问题

| 问题 | 已有正文证据 | 尚需区分的条件 |
| --- | --- | --- |
| 问题无关压缩何时值得复用？ | [LLMLingua-2](https://arxiv.org/html/2403.12968v2)低成本分类器；[LongLLMLingua](https://arxiv.org/html/2310.06839v2)问题条件打分更强；[Activation Aggregation](https://arxiv.org/html/2607.08399v1)短prompt单patch域内85.35/OOD63.01 | 换query、换任务、换模型分别评测；一次构建和重复使用成本；长文不能由短指令结果外推 |
| 单层语义对齐是否必要？ | [GMSA](https://arxiv.org/html/2505.12215v2)用LSA；[LCLM](https://arxiv.org/html/2606.09659v2)小规模搜索偏向MLP，大规模注意力adapter可竞争 | 训练规模、decoder是否全参数适配、压缩率及初始化不同；现有差异不构成一方普遍错误 |
| 循环压缩是否真的更省？ | [IterCOMP](https://arxiv.org/html/2608.13588v1)改善多跳QA，但费用表只算末端reader；[EffComp](https://arxiv.org/html/2611.02766v1)并行句子选择另有压缩+reader计时 | 固定证据/最终质量与全调用总账；困难题轮数尾部；不跨不同任务均值直接排速度 |
| 输出更短与上下文更短是否同义？ | [CROP](https://aclanthology.org/2026.aacl-long.45.pdf#page=4)降低输出长度但离线搜索需摊销；[LCLM](https://arxiv.org/html/2606.09659v2)压旧推理为潜在位置，MATH92.46→90.52 | 生成token、活跃KV位置、TTFT/TPOT、最终准确率分开；两者联合能否叠加尚无对应控制实验 |
| 为什么结构任务对通用删词敏感？ | [Compression in the Wild](https://arxiv.org/html/2604.02985v1)passage计数/编号检索变差；[CodePromptZip](https://arxiv.org/html/2502.14925v2)利用语法类别训练 | 语法可解析、逻辑完整、编译通过与实际答案是不同层次；原文截断和zero-shot已足够须作为对照 |

这些比较区分接口、监督、结构和完整成本，各方法的实验条件分别保留。

## 训练期代理与推理期代理何时可以互换

| 问题 | 证据与边界 | 仍需辨别的条件 |
| --- | --- | --- |
| 稳定了就能停吗？ | [Decide Early / Explain Later](https://aclanthology.org/2026.findings-emnlp.2412.pdf)预测答案不再改变；[NEAT](https://aclanthology.org/2026.findings-acl.1231.pdf)监测终止激活；[DTSR](https://aclanthology.org/2026.acl-long.1080.pdf)重新检查充分性，三者监督不同 | 错答案稳定、延迟误停、困难题尾部，gate离线成本与真实在线全链路 |
| 减少步骤会不会被格式规避？ | [Step Pruner](https://aclanthology.org/2026.findings-acl.94.pdf)段落变长的hacking；[CRISP](https://aclanthology.org/2026.findings-acl.1961.pdf)有意重写融合，步骤少不必然等于坏 | 段落边界、逻辑依赖与答案质量分别看；训练停更新与在线停生成分开 |
| 易数据和难数据的结论为何不同？ | [TLDR](https://aclanthology.org/2026.acl-long.1856.pdf)SFT保留困难长解；[Art of Efficient Reasoning](https://aclanthology.org/2026.emnlp-main.819.pdf)easy-RL增加有效奖励密度 | 固定训练阶段、采样数、正确样本密度和开发集约束，不跨设置提普遍准则 |
| 高置信度/高视觉依赖等于必要信息吗？ | [TokenProbe](https://arxiv.org/pdf/2609.33970v1)重复错误可高logp；[VIG](https://aclanthology.org/2026.findings-emnlp.219.pdf)视觉依赖不是视觉正确，低VIG可含关键计算 | 校准后/分布外、正确与错误条件分层；训练shaping和直接删词的干预各自验证 |
| 总token少还是最长链短更重要？ | [CWSC](https://aclanthology.org/2026.findings-acl.2046.pdf)保并行；顺序AC总token更少但串行路径更长 | 并发容量、显存、真实调度和全响应wall-clock；不能只拿单一总量评效率 |

这些问题用于区分信号、质量和资源分母。

## 从表示压缩到执行预算的研究问题

| 问题 | 当前证据 | 有待控制的变量 |
| --- | --- | --- |
| 验证器到底保证哪个对象？ | [VerKV](https://arxiv.org/pdf/2611.11319v1)分母证书/草图误差；[ConfSpec](https://aclanthology.org/2026.acl-long.1221.pdf)语义判别；[LongSpec](https://aclanthology.org/2026.acl-long.83.pdf)精确目标验证 | 固定查询假设、近似草图误差、局部数值/完整输出分布/任务正确性分别核对 |
| 小草稿为何仍可能系统昂贵？ | [DART · Decoding](https://aclanthology.org/2026.emnlp-main.492.pdf)CPU索引，[Speculative Verification](https://aclanthology.org/2026.findings-acl.1809.pdf)companion与剖面 | CPU峰值、额外显存、预热、batch与干扰，不能只比较参数数或前向次数 |
| 摘要为什么可能更慢？ | [Beyond Token Savings](https://arxiv.org/pdf/2609.32961v1)摘要调用、恢复与任务替换；[ASTC](https://arxiv.org/pdf/2610.41291v2)保护消融 | 配对轨迹、完整超时计费、缓存复用、精确锚点，文本/soft接口在同Agent中比较 |
| 通信何时值得占窗口？ | [TB-MAD / Read or Think](https://arxiv.org/pdf/2610.23246v1)共享读写窗口下的群体规模与相关错误 | 总资源/单Agent窗口、peer revision增益、异质模型与通信压缩分别控制 |
| 少token为何仍不代表更有效？ | [Efficiency Decomposition](https://arxiv.org/pdf/2602.09805v2)完成/逻辑/冗长分解；[SPIDE](https://aclanthology.org/2026.findings-acl.1040.pdf)速度/调用反向 | 质量容忍、完成率、候选总量、输出长度与完整请求时间同时报告 |

这些问题由各论文的方法和限制导出，尚没有统一实验支持“所有方法组合后收益相乘”。将同一任务、相同质量容忍及匹配硬件/并发固定后，再测组合是否改变接受率、草图/保护错误与服务瓶颈，才更能辨别真正增量。

## 新增证据提出的可检验问题

| 问题 | 当前证据 | 还需辨别什么 |
| --- | --- | --- |
| 哪些“压缩效果”来自选样？ | [VTC-Bench](https://aclanthology.org/2026.acl-long.195.pdf)条件难例；[HAB](https://aclanthology.org/2026.findings-acl.1965.pdf)teacher可答过滤 | 同一固定全体、同预算难例与跨filter子集并列，不混条件准确率与全体能力 |
| 预算自适应与可控制性是否一致？ | [SelfBudgeter](https://aclanthology.org/2026.findings-acl.1063.pdf)prefill预算；[LAPO](https://aclanthology.org/2026.findings-emnlp.1797.pdf)忽略500token指令 | 无约束质量、长度预测和硬/软预算遵从分别报告 |
| 控制语义能否用文本重要性代替？ | [CompressAgent](https://arxiv.org/pdf/2608.01056v1)解析/执行错误占主导；[AttnCompress](https://arxiv.org/pdf/2609.08318v1)代理漏旧证据 | 控制说明与动态历史分别干预，结构完整/状态正确/可恢复性分列 |
| 细节来自选点还是训练数据？ | [TEVA](https://openaccess.thecvf.com/content/ICCV2025/papers/Jiang_Token-Efficient_VLM_High-Resolution_Image_Understanding_via_Dynamic_Region_Proposal_ICCV_2025_paper.pdf)SO数据及固定patch；[CondenseVLM](https://aclanthology.org/2026.emnlp-main.771.pdf)冻结feature coreset | 固定总token/训练量/输入分辨率的消融，选择器费用与边界一起计 |

这些比较条件分别检查样本、质量与资源约束。现有证据尚不能把“低显著”“可预测”“低梯度”统一定义为可删的无用信息。

## 选择器的信息价格与代理指标的边界

**研究问题：在推理前决定省哪里，究竟需要先付多少推理？** Foveated的prefill-free selector胜随机却输全图resize，post-first-token失败信号更强；Visual-Skip支付20-shot任务干预校准，IF支付小guide，ZOO只访问局部projector扰动。这组证据支持把信号获得阶段、训练标签、在线额外计算和跨题摊销独立列出。不能将后验oracle、高质量teacher信号或已执行的LM分析视作部署前免费信息。[Foveated Compression](https://arxiv.org/pdf/2610.07729v2)；[Visual-Skip · Attention](https://arxiv.org/pdf/2606.08511v1)；[IF-Prune](https://openaccess.thecvf.com/content/CVPR2026/papers/Sun_IF-Prune_Information-Flow_Guided_Token_Pruning_for_Efficient_Vision-Language_Models_CVPR_2026_paper.pdf)；[ZOO-Prune](https://openaccess.thecvf.com/content/CVPR2026/papers/Kim_ZOO-Prune_Training-Free_Token_Pruning_via_Zeroth-Order_Gradient_Estimation_in_Vision-Language_CVPR_2026_paper.pdf)。

**研究问题：怎样证明代理保留下来的确是有用信息？** AnchorKV显示coverage更高而质量更低；Stateful显示带真实递推decay的贡献量反不适合选token；ZOO局部敏感性与答案作用不是同一个函数。这些反例说明“从真实机制推导”本身不足，应以固定任务总体、可部署信号、等总成本和失败题诊断检查。[AnchorKV · 表5](https://aclanthology.org/2026.emnlp-main.2428.pdf)；[Stateful Hybrid · 表4](https://arxiv.org/pdf/2603.00198v2)；[ZOO-Prune · §3](https://openaccess.thecvf.com/content/CVPR2026/papers/Kim_ZOO-Prune_Training-Free_Token_Pruning_via_Zeroth-Order_Gradient_Estimation_in_Vision-Language_CVPR_2026_paper.pdf)。

## 从必要信息到可获得的信息

**文档选择收益来自证据识别还是消除上下文混淆？** MADARA的随机隔离对Llama足够、对另一模型不够，MuSiQue甚至失败；EnComp与BRIEF-Pro分别用可答性删除差和gold-likelihood标签学证据。比较必须固定候选文档、生成调用、训练监督与跨文档可组合性，而不是只看压后长度。[MADARA](https://arxiv.org/pdf/2606.25191v1)；[EnComp](https://aclanthology.org/2026.aacl-long.39.pdf)；[BRIEF-Pro](https://aclanthology.org/2026.findings-acl.696.pdf)。

**表示压缩是否真正绕过了读取原文的成本？** Optical先把文字变像素再编码和索引，Z-tokens先自回归编码；这些都可能把一次读取成本摊到复用，也可能增加首题开销。16prefix、有效18×码率与最终reader小内存不能单独回答盈亏平衡查询数，需要离线构建、在线query、存储和适配训练的统一账。[OpticalRAG](https://arxiv.org/pdf/2611.13675v2)；[Z-tokens](https://arxiv.org/pdf/2603.25340v2)；[A³ · KV Fusion](https://aclanthology.org/2026.emnlp-main.113.pdf)。

**预算优化的定理与部署行为是否作用同一对象？** BAM异质β归一可行却不满足其目标KKT，local模板又以word提示；RACER有经验OOD前沿，但凸policy理论与实际神经router/印刷dual式需要分开。这些例子要求同时记录目标假设、求解规则、实现和实测遵从，不能将数学符号出现当硬约束已获得保证。[Plan-and-Budget · 附录D/H](https://proceedings.iclr.cc/paper_files/paper/2026/file/ae8d4084f418bb51575c2ca6c658a05b-Paper-Conference.pdf)；[RACER · §3—5/B.3](https://github.com/mlresearch/v306/raw/refs/heads/main/assets/zhang26iv/zhang26iv.pdf)。

## 选择器是否付出了获取重要度的真实价格？

Linguistic Rules把线上LM评分换成离线有标签演化；HAWK先消融head；LT先校准阈值或训练classifier；Geo3D增加几何模型。它们共同说明，免参数训练、免在线teacher、免标签、无需新模型是四个不同属性，不能互相代换。后续比较应固定可获得信号与摊销次数，再看质量/延时。此为跨论文综合。[Linguistic Rules · 正文方法与主要实验](https://aclanthology.org/2026.emnlp-main.511.pdf)；[HAWK · 正文方法与主要实验](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhu_HAWK_Head_Importance-Aware_Visual_Token_Pruning_in_Multimodal_Models_CVPR_2026_paper.pdf)；[LT Signals · 正文方法与主要实验](https://proceedings.iclr.cc/paper_files/paper/2026/file/03e81b3bdb6c0a61093defd319d12203-Paper-Conference.pdf)；[Geo3DPruner · 正文方法与主要实验](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Geometry-Guided_3D_Visual_Token_Pruning_for_Video-Language_Models_CVPR_2026_paper.pdf)。

## 长期冗余能否压成真正可复用的短表示？

TRS把长探索变skill，CoT蒸馏把长teacher变监督，ForestPrune把跨帧相似性变树，Geo3D把多视角变voxel。前两者需检验学生习惯/检索误导，后两者需检验几何误差/场景动态和选择成本；共同机制不是“更短所以更优”，而是结构假设是否保留了下一项任务仍要用的信息。[TRS · 正文方法与主要实验](https://aclanthology.org/2026.acl-industry.154.pdf)；[CoT Compression Conditions · 正文方法与主要实验](https://aclanthology.org/2026.emnlp-main.1543.pdf)；[ForestPrune · 正文方法与主要实验](https://openaccess.thecvf.com/content/CVPR2026F/papers/Ju_ForestPrune_High-ratio_Visual_Token_Compression_for_Video_Multimodal_Large_Language_CVPRF_2026_paper.pdf)；[Geo3DPruner · 正文方法与主要实验](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Geometry-Guided_3D_Visual_Token_Pruning_for_Video-Language_Models_CVPR_2026_paper.pdf)。

## 需要哪些质量反证才能接受省资源结论？

LT保留某些模型/任务准确下降；TRS保留代码费用上升和不匹配任务负迁移；视频超低预算保留细粒度与平均分损失；摘要保留自动指标冲突和人评差异。没有最低可接受质量、完整成本和独立测试，就不能从效率标量或最高倍数推出可部署性。[LT Signals · 正文方法与主要实验](https://proceedings.iclr.cc/paper_files/paper/2026/file/03e81b3bdb6c0a61093defd319d12203-Paper-Conference.pdf)；[TRS · 正文方法与主要实验](https://aclanthology.org/2026.acl-industry.154.pdf)；[Unified ST Compression · 正文方法与主要实验](https://openaccess.thecvf.com/content/CVPR2026/papers/Du_Unified_Spatiotemporal_Token_Compression_for_Video-LLMs_at_Ultra-Low_Retention_CVPR_2026_paper.pdf)；[Reasoning for Summarization · 正文方法与主要实验](https://aclanthology.org/2026.findings-acl.859.pdf)。

## 新证据支持的研究问题：代理是否对应最终保真

| 问题 | 证据差异 | 仍需辨别的条件 |
| --- | --- | --- |
| 重要度有多种来源，能否互相替代？ | 共识、熵、双代理重构、学习K/V、LLMLingua评分分别改善部分预算 | 固定同总预算、相同选择器与未校准分布，单独换评分代理 |
| 看回源文是否足以少幻觉？ | HalluKV多数摘要点改善，也有Mistral与跨任务负点 | 同ROUGE/输出长度下的人评faithfulness，区分源文已删与attention偏移 |
| 置信度早停何时整体划算？ | Leaps触发子集明显缩短，SAT轻Pilot吞吐接近 | τ独立校准、probe总计算、低coverage、hard失败尾部 |
| 连续状态少了，真实通信是否省？ | Interlat固定短latent显著快于完整消息 | 字节/发送生成/接收/全部交互分账，质量下降和训练迁移 |

来源：[ConsistKV · 方法与主要实验](https://aclanthology.org/2026.findings-emnlp.1793.pdf)；[EntroKV · 方法与主要实验](https://github.com/mlresearch/v306/raw/refs/heads/main/assets/gao26a/gao26a.pdf)；[ContrastKV · 方法与主要实验](https://aclanthology.org/2026.acl-long.417.pdf)；[LKV · 方法与主要实验](https://aclanthology.org/2026.emnlp-main.1183.pdf)；[HalluKV · 方法与主要实验](https://aclanthology.org/2026.acl-long.1542.pdf)；[Confidence Leaps · 方法与主要实验](https://aclanthology.org/2026.eacl-short.43.pdf)；[SAT · 方法与主要实验](https://aclanthology.org/2026.acl-long.2009.pdf)；[Interlat · 方法与主要实验](https://aclanthology.org/2026.acl-long.1248.pdf)。

综合来看，代理信号可以改善效率—质量曲线，但“熵”“互信息”“hard invariant”“causal”等名称本身不提供下游保真保证。数学前提、打印算法和实际实现分开核对；当前有限公式反例用于限制理论外推，未执行统一模型实验，不能反过来称已有实验无效。

## 从“是否缩短”转向“哪一种信息必须显式保留”

| 研究问题 | 当前来源支持的观察 | 尚未被证明的外推 |
| --- | --- | --- |
| 全局规律与局部例外能否都靠memory？ | ManyICL纯压缩先丢override，加入原文能恢复也会被default干扰 | 检索召回足够即保证优先采用例外 |
| 更短think是否意味着更少计算？ | Post-think控制显示suffix补偿；LaT累计context与时间降幅不同 | 只测think/保留率即可推出总延时 |
| 可重构为何还不会用？ | 多阶段context模型经RL明显提高QA，引用展开增加 | 高ROUGE即所有问题无损、引用展开已被证因果 |
| 正确答案是否表示证据保留？ | fixed-trace KV诊断展示准确与可审计链分离 | 可见理由可代表完整内部因果机制 |
| 动态预算与分阶段训练是否全局最优？ | LC-R1/Entropy-Guided/RepoDistill改进部分frontier | 代理reward、局部方向相消或greedy选择给出全局保证 |

来源：[Compression + Retrieval · 正文机制与实验](https://aclanthology.org/2026.findings-aacl.179.pdf)；[Post-think Targets · 正文机制与实验](https://aclanthology.org/2026.findings-acl.734.pdf)；[LaT · 正文机制与实验](https://aclanthology.org/2026.findings-acl.1241.pdf)；[Memory Utilization RL · 正文机制与实验](https://aclanthology.org/2026.acl-long.682.pdf)；[KV Faithfulness · 正文机制与实验](https://aclanthology.org/2026.findings-emnlp.350.pdf)；[LC-R1 · 正文机制与实验](https://aclanthology.org/2026.acl-long.146.pdf)；[Entropy-Guided · 正文机制与实验](https://aclanthology.org/2026.findings-emnlp.837.pdf)；[RepoDistill · 正文机制与实验](https://aclanthology.org/2026.findings-acl.217.pdf)。

这些差异支持一项跨论文综合判断：压缩的价值取决于后续使用协议，而非只取决于表示有多短。适合保留任务规律的状态未必适合处理稀有例外；方便重构的向量未必可直接用于问答；容易找回答案的KV未必保留完整证据。后续使用协议决定压缩表示的适用条件。
