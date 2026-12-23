# Awesome Token Efficiency

Token效率论文、作者实现与评测资源，覆盖提示和证据压缩、输出推理预算、KV缓存、视觉表示与计算、草稿验证解码。按压缩对象、模型接口、质量损失和完整计算成本组织比较；预处理、训练、辅助模型与多查询复用分别计量。

[研究地图](docs/research-map.md) · [发展脉络](docs/development.md) · [数据与指标](docs/benchmarks.md) · [专题比较](docs/comparisons.md) · [论文详解](docs/paper-notes.md) · [时间线](docs/timeline.md) · [作者实现](docs/implementation.md) · [版本与资源](docs/resources.md) · [网页](awesome.html) · [JSON](data/papers.json) · [CSV](data/papers.csv)

[![把前缀保护与难度感知长度约束连接起来](assets/figures/pace-fig-02.png)](assets/figures/pace-fig-02.png)

**把前缀保护与难度感知长度约束连接起来。** PACE先用冻结策略生成受保护的推理前缀，并逐步缩短保护长度；再按组内成功率估计难度，调节长度惩罚，将正确性与生成费用接入策略更新。

图2 · Ruixiang Feng et al. · [Paper](https://aclanthology.org/2026.findings-acl.1545/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**研究资源：** [数据与指标](#数据与指标) · [作者代码与实现](#代码与数据) · [图源与许可](docs/figure-credits.md)

## News

- **2026-12-23**：新增[SpeCo](https://arxiv.org/abs/2612.23918)与verl训练入口，分列异步采样等待和完整训练步耗时，补齐KVzip的NeurIPS 2025主会记录。

- **2026-12-11**：补齐LLMLingua三方法、CompressKV、K-Token Merging、AttnCompress、StepPruner及视频/推理方法的固定修订接口，区分源码、文档与占位程序，保留代码/数据/依赖许可边界。[实现接口](docs/implementation.md)。

- **2026-12-11**：新增157篇逐篇数据/预算协议及具名发布、切片、聚合与自定义协议登记；区分NQ全文/DPR、LongBench任务/长度组、视频/QA单位，以及GPQA与LongVideoBench访问条件。[数据发布与协议](docs/data-release-access.md)。

- **2026-12-11**：扩展全局规律与局部例外竞争、预算可行与KKT最优条件、视觉选择器与全图缩放对照，并区分完整生成和触发子集的费用。[输入与证据](docs/input-rag-comparison.md) · [推理预算](docs/reasoning-budget-comparison.md) · [视觉协议](docs/visual-token-comparison.md)。

- **2026-12-11**：扩展缓存比较，区分熵与majorization、头预算守恒、CDF边界分支、扩散prompt归一化和答案/推导保留；补齐证据表示与局部重算协议。[缓存机制](docs/kv-cache-comparison.md) · [证据与复用](docs/context-and-cache-reuse.md)。

- **2026-12-11**：新增跨代理解码KV复用、双潜在记忆、检索向量转换及四项视频缓存/扩散协议；按训练、构建、在线检索与解码分账。[跨模态缓存比较](docs/cache-and-latent-protocols.md)。

- **2026-12-11**：补充失败驱动上下文规则、批内推测解码、工具调用门控、单token程序表示及视频记忆/缓存对照，联报辅助推理、检索、构建与完整解码。[预算与复用协议](docs/budget-and-reuse-protocols.md)。

- **2026-12-11**：加入相似度区间证据选择、过程奖励搜索控制和符号推理消息；新增对照区分受约束成功率、缓存证书条件、临时token恢复与硬件模拟速度。[缓存](docs/kv-cache-comparison.md) · [视觉](docs/visual-token-comparison.md)。

- **2026-12-11**：加入SmartChunk的逐题chunk规划、SARA的原文/单向量混合、CORE-RAG的答案奖励压缩，以及AdaCache、ProphetKV、LazyAttention的缓存复用与局部重算比较；联报预算分母、TTFT、完整解码和文档更新条件。[方法比较](docs/input-rag-comparison.md) · [缓存与视觉](docs/kv-visual-comparison.md)。

- **2026-12-08**：收录132篇论文、62个作者实现入口，整理表示压缩、动态预算、缓存和多模态效率的协议与负结果。

## Contents

- [Data releases and protocols](docs/data-release-access.md)
- [Research Insights](#research-insights)
- [经典与前期代表](#经典与前期代表)
- [输入与提示压缩](#输入与提示压缩)
- [检索证据与软表征](#检索证据与软表征)
- [输出推理与预算控制](#输出推理与预算控制)
- [KV缓存与注意力](#kv缓存与注意力)
- [图像视频表示与计算](#图像视频表示与计算)
- [草稿与验证解码](#草稿与验证解码)

## Research Insights

### 1. 预算分配：按任务难度和容量选择工作点

- **固定总量与逐题消费。** [DAST](https://arxiv.org/abs/2502.11493)：DAST在固定软token总量内重分配，ACC-RAG选择读取多长的已训练前缀。前者以相同容量的均匀分配为对照，后者以相同平均费用的固定前缀为对照，同时记录困难题尾部、选择器开销和平均质量。

- **训练答案访问与部署预算。** [PACE](https://aclanthology.org/2026.findings-acl.1545/)：PACE训练时用金标准答案计算组内通过率，部署时移除前缀策略。可在留出问题上把在线预算预测与固定预算、明确标注的oracle配对比较；7B的68.9→69.5准确率及7431→3293 token保持为同一工作点，与1.5B的增益分别呈现。

[![按难度同时观察准确率与生成长度](assets/figures/pace-fig-05.png)](assets/figures/pace-fig-05.png)

**按难度同时观察准确率与生成长度。** PACE在MATH500难度分组上并列原模型、PACE与No Control的准确率和平均长度。保持模型与评测集一致，分组阅读质量和长度，有助于选择适合任务难度的工作点。

图5 · Ruixiang Feng et al. · [Paper](https://aclanthology.org/2026.findings-acl.1545/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 2. 表示复用：把离线准备对应到部署收益

- **文档更新与负载摊销。** [Soft Compression · New Knowledge](https://arxiv.org/abs/2612.00825)：Refinement使Mistral在Fresh金标准段落上的质量由0.588升至0.648，原文读取为0.872。配对测试金标准段落与真实检索段落，再核算离线重构更新和重复查询费用，可分别定位记忆保真、检索质量以及回收更新开销所需的工作负载。


[![把训练语料合成与在线压缩分开计量](assets/figures/brief-pro-fig-02.png)](assets/figures/brief-pro-fig-02.png)

**把训练语料合成与在线压缩分开计量。** BRIEF-Pro依次扩展上下文、整理紧凑摘要，再按摘要句数生成可控压缩指令。训练中的oracle与干扰文档、外部扩展和摘要监督可分别登记，在线部署再核算压缩器和读者费用。

图2 · Jia-Chen Gu et al. · [Paper](https://aclanthology.org/2026.findings-acl.696/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **离线选择标签与设备推理。** [EvoComp](https://arxiv.org/abs/2604.17087v1)：EvoComp用金标准回答为每个训练样本评估528个搜索候选，部署的选择器直接读取图像与问题。99.3%质量对应第2层后192 token，手机2倍速度对应64 token；分别保留配置，并把选择器、编译形状和设备精度纳入部署记录。


[![用离线蒸馏标签训练逐token压缩器](assets/figures/llmlingua2-fig-01.png)](assets/figures/llmlingua2-fig-01.png)

**用离线蒸馏标签训练逐token压缩器。** LLMLingua-2将LLM蒸馏的压缩文本映射到保留标签，再训练逐token分类器；右侧保留压缩指令和下游回答路径。标注费用、分类器推理与最终回答质量可分别比较。

图1 · Zhuoshi Pan et al. · [Paper](https://aclanthology.org/2024.findings-acl.57/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 3. 完整费用：联合核算压缩器和辅助模块

- **计算量与端到端时间。** [EXIT](https://aclanthology.org/2025.findings-acl.253/)：EXIT表2含压缩的计算量为38.40 TFLOPs，原文为13.04，时延则为0.88与0.95秒。应联合记录压缩器、读取器、硬件和批量。EHPC的0.88秒压缩与1.11秒读取也应合并成1.99秒，作为该交互设置的完整度量。


[![把句子筛选与读者输入连接起来](assets/figures/exit-fig-02.png)](assets/figures/exit-fig-02.png)

**把句子筛选与读者输入连接起来。** EXIT先分解检索文档，用查询与段落条件为句子评分，再按阈值保留句子并恢复原顺序。完整费用可分别核算分句、压缩器评分和读者推理，并在同一Top-k下联读EM与时间。

图2 · Taeho Hwang et al. · [Paper](https://aclanthology.org/2025.findings-acl.253/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **在线记忆与actor输入。** [Online Memory Budget Study](https://aclanthology.org/2026.emnlp-main.1657/)：在线增强既付诱导/检索费用，也扩大actor输入。该Web设置下Gemini普通代理44.78%/73.6k token，对AWM39.34%/99.3k；先联算总token并扫步数，再判断记忆贡献，步数仅近似预算对齐。


[![把交互步数扫描对应到实际token消费](assets/figures/online-memory-budget-fig-02.png)](assets/figures/online-memory-budget-fig-02.png)

**把交互步数扫描对应到实际token消费。** 该预算研究在Reddit子任务、Gemini 3 Flash条件下并列成功率与每任务总token随步数的变化，橙色区域标出AWM预算。先核算模块和actor总消费，再选择比较步数，可定位在线增强与额外交互的成本关系。

图2 · Sina Hajimiri et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1657/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 4. 服务性能：在实际批量下比较缓存与解码

- **缓存吞吐与单题时延。** [TriAttention](https://arxiv.org/abs/2604.04921v1)：TriAttention的3072条目AIME工作点保持40.8，吞吐在各方法最大批量下由222.8升至563.5 token/秒。KVzip的0.39→0.17毫秒度量逐层注意力。补充固定批量的整题计时，才能确定单请求交互收益。


[![用图传播协调重要性与语义多样性](assets/figures/graphkv-fig-03.png)](assets/figures/graphkv-fig-03.png)

**用图传播协调重要性与语义多样性。** GraphKV从初始重要性分数选择源节点，以键余弦相似度构建边，再传播衰减信号并重新选择KV。固定缓存预算、预填充和解码批量，可以比较传播开销、证据保留与整题时间。

图3 · Xuelin Li et al. · [Paper](https://aclanthology.org/2025.emnlp-main.1112/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **推测解码与任务goodput。** [AgentSpec (Decoding)](https://aclanthology.org/2026.emnlp-main.585/)：AgentSpec在所测大批量下Qwen3-8B goodput提升1.07–1.31倍，其他方法可退化；生成吞吐与终局任务成功分列，计入块/历史索引。单请求草稿收益和batch256 goodput回答不同部署问题。


[![把结构化草稿与批内预算分配连接起来](assets/figures/agentspec-decoding-fig-04.png)](assets/figures/agentspec-decoding-fig-04.png)

**把结构化草稿与批内预算分配连接起来。** AgentSpec左侧保留语义块、解析缓存与历史解码草稿，右侧按请求冗余为批验证分配token。部署比较可同时记录批量、草稿接受、索引维护和goodput，并单列终局任务成功。

图4 · Xin Wang et al. · [Paper](https://aclanthology.org/2026.emnlp-main.585/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 5. 质量与多模态：保留等效区间和预算分母

- **压缩质量与等效检验。** [Shorthand for Thought](https://arxiv.org/abs/2604.26355v7)：Shorthand平均减少8.1%输出token，±2个百分点的TOST得到3项等效、11项不确定和1项退化。词表变化后应联报token计数、解码文字长度和实际时延，并按模型与任务保留不确定性，再选择部署压缩率。

- **空间、时间与逐层视觉预算。** [STTM](https://openaccess.thecvf.com/content/ICCV2025/html/Hyun_Multi-Granular_Spatio-Temporal_Token_Merging_for_Training-Free_Acceleration_of_Video_LLMs_ICCV_2025_paper.html)：STTM名义30%对应实际平均27.6%，逐视频为3.3–51.2%。CoViST Pro逐层平均64与Fixed输入64的预算分母不同。保留帧数、内容/换行token与逐层数量，并单测OCR、短时事件和时间顺序。


[![按模型、层与状态类型观察视觉信息变化](assets/figures/entropyprune-fig-02.png)](assets/figures/entropyprune-fig-02.png)

**按模型、层与状态类型观察视觉信息变化。** EntropyPrune四个完整面板展示两种7B视觉模型在八数据集上的逐层矩阵熵，分别保留query和key状态。层索引、状态类型和数据集共同定义剪枝位置的比较条件，实际保留token与任务结果另行对照。

图2 · Yahong Wang et al. · [Paper](https://aclanthology.org/2026.findings-emnlp.385/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **视频记忆的构建、选择与解码。** [EAKV](https://proceedings.mlr.press/v306/hu26ab.html)：EAKV总时间15.54→7.17秒同时TTFT3.12→3.28秒。MemoryCard先加入事件和语音证据再按问题检索；固定回答器分别核算构建/更新复用、所选上下文及解码，扩帧与缓存量另列。


[![在可比视觉预算下联读卡片分辨率与准确率](assets/figures/memorycard-fig-04.png)](assets/figures/memorycard-fig-04.png)

**在可比视觉预算下联读卡片分辨率与准确率。** MemoryCard图4左轴以卡片数统计High、Mid、Low分辨率分组的堆叠柱，右轴折线为Qwen3-VL的Video-MME准确率百分比。R1–R6对应附录表12配置；保持视觉预算条件，可比较分辨率分配、卡片检索和解码质量。

图4 · Qing Yang et al. · [Paper](https://aclanthology.org/2026.emnlp-main.553/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## 数据与指标

[任务与指标](docs/benchmarks.md) · [数据与访问条件](docs/data-release-access.md) · [逐篇协议 CSV](data/study-protocols.csv) · [发布登记 JSON](data/release-access.json) · [JSON](data/papers.json) · [CSV](data/papers.csv)

结合任务、压缩对象、模型接口、划分、指标与预算阅读各项比较；原始输入、保留比例、生成长度、缓存及全流程耗时分别计量。

[![让压缩评测保留样本分组与分母](assets/figures/vtc-bench-fig-02.png)](assets/figures/vtc-bench-fig-02.png)

**让压缩评测保留样本分组与分母。** VTC-Bench先保留原Qwen2-VL模型能够答对的样本，再根据降采样结果划分简单组与困难组，并汇总压缩方法的分组表现。原始全量、筛后子集与分组数量分别记录，便于解释压缩后的质量变化。

图2 · Chenfei Liao et al. · [Paper](https://aclanthology.org/2026.acl-long.195/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## 代码与数据

[实现接口](docs/implementation.md) · [版本与资源](docs/resources.md) · [作者资源 JSON](data/author-resources.json)

## Papers

论文与预印本按内容混排；类内按预印本首挂或明确标注的公开记录、发表月份倒序，经典按时间正序。只有年份的条目不推算月份。会议月份、论文集出版日期与正文版本在详解中分列。

### 经典与前期代表

- **[2023-10 · 公开记录][LLMLingua] LLMLingua: Compressing Prompts for Accelerated Inference of Large Language Models** [EMNLP 2023 · Main] [Paper](https://aclanthology.org/2023.emnlp-main.825/) · [PDF](https://arxiv.org/pdf/2310.05736v2) · [Code](https://github.com/microsoft/LLMLingua)
  通过分层预算、迭代token删除与小模型指令对齐，压缩示例和上下文，同时保留高压缩时的任务损失。

- **[2023-10 · 公开记录][LongLLMLingua] LongLLMLingua: Accelerating and Enhancing LLMs in Long Context Scenarios via Prompt Compression** [ACL 2024 · Main] [Paper](https://aclanthology.org/2024.acl-long.91/) · [PDF](https://arxiv.org/pdf/2310.06839v2) · [Code](https://github.com/microsoft/LLMLingua)
  用问题相关困惑度、文档重排、动态预算和子序列恢复，处理长上下文中的噪声与位置偏差。

- **[2024-03 · 公开记录][LLMLingua-2] LLMLingua-2: Data Distillation for Efficient and Faithful Task-Agnostic Prompt Compression** [ACL 2024 · Findings] [Paper](https://aclanthology.org/2024.findings-acl.57/) · [PDF](https://arxiv.org/pdf/2403.12968v2) · [Code](https://github.com/microsoft/LLMLingua)
  把GPT-4删词结果蒸馏成双向编码器的keep/drop分类，换取问题无关的并行文本压缩。

- **[2024-04 · 公开记录][SnapKV] SnapKV: LLM Knows What You are Looking for Before Generation** [NeurIPS 2024 · Main Conference] [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/28ab418242603e0f7323e54185d19bde-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2404.14469v2) · [Code](https://github.com/FasterDecoding/SnapKV)
  利用prefill尾部观察窗口的逐头注意力，池化选出prompt KV，减少后续decode访问。

- **[2024-12 · 公开记录][TALE] Token-Budget-Aware LLM Reasoning** [Findings · ACL 2025] [Paper](https://aclanthology.org/2025.findings-acl.1274/) · [PDF](https://aclanthology.org/2025.findings-acl.1274.pdf) · [Code](https://github.com/ControllableModel/TALE)
  区分在线估计预算并提示的TALE-EP，与离线搜索短而正确样本后进行SFT/DPO的TALE-PT。

### 输入与提示压缩

- **[2026-11 · 发表][Compression + Retrieval] Efficient Many-Shot In-Context Learning with Task-Level Compression and Instance-Level Retrieval** [AACL-IJCNLP 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-aacl.179/) · [PDF](https://aclanthology.org/2026.findings-aacl.179.pdf)
  用压缩的完整示例池传递任务规律，再补少数原文检索示例，分析全局规则与稀有例外的干扰。

- **[2026-10 · 首挂][ASTC] In-Model Context Compression with Agentic Soft Tokens for Long-Horizon LLM Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.41291) · [PDF](https://arxiv.org/pdf/2610.41291v2)
  利用混合GDN-attention模型的原生状态选择可合并片段，在模型内部生成可复用软token并保留精确硬信息。

- **[2026-10 · 发表][Linguistic Rules] Every Time I Hire a Linguist, Inference Costs Go Down: On Linguistic Rules as Effective Prompt Compressors** [EMNLP 2026 · Main] [Paper](https://aclanthology.org/2026.emnlp-main.511/) · [PDF](https://aclanthology.org/2026.emnlp-main.511.pdf)
  以离线LLM演化搜索组合词法、句法、语义和篇章规则，线上仅CPU运行spaCy压缩英文自然语言。

- **[2026-09 · 首挂][Beyond Token Savings] Beyond Token Savings: A Systematic Study of Context Compression in LLM Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.32961) · [PDF](https://arxiv.org/pdf/2609.32961v1)
  以三模型、两类Agent任务系统拆解压缩内容、触发时机和删除深度对成功率与整条执行成本的影响。

- **[2026-09 · 首挂][AttnCompress] AttnCompress: Dynamic Attention-Guided Trajectory Compression for Software Engineering Agents** [ACM PACMSE 2026 · ISSTA] [Paper](https://doi.org/10.1145/3832149) · [PDF](https://arxiv.org/pdf/2609.08318v1) · [Code](https://github.com/ZZR0/AttnCompress)
  用小代理模型同一前向提取行PPL与末query-token注意力，分块选择并周期重评历史恢复曾丢证据。

- **[2026-08 · 首挂][CompressAgent] Control Under Compression: Reliability Frontiers for Tool-Using Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2608.01056) · [PDF](https://arxiv.org/pdf/2608.01056v1)
  压缩静态Agent控制说明而保持工具执行环境不变，以最终环境状态测协议与约束是否仍可执行。

- **[2026-07 · 公开记录][Activation Aggregation] Prompt Compression via Activation Aggregation** [arXiv 2026] [Paper](https://arxiv.org/abs/2607.08399) · [PDF](https://arxiv.org/pdf/2607.08399v1)
  把短指令的中层激活加权为单个向量，注入早层残差流，检验任务信息的可压缩性。

- **[2026-07 · 发表][Memory Utilization RL] Bridging the Memorization-Utilization Gap: Near-Lossless Context Compression via Reinforcement Learning** [ACL 2026 · Main] [Paper](https://aclanthology.org/2026.acl-long.682/) · [PDF](https://aclanthology.org/2026.acl-long.682.pdf)
  把独立16token块平均池化成记忆向量，经过预训练、SFT和答案奖励RL训练其实际可用性。

- **[2026-07] StreamMeCo: Long-Term Agent Memory Compression for Efficient Streaming Video Understanding** [Findings ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.647/) · [PDF](https://aclanthology.org/2026.findings-acl.647.pdf) · [Code](https://github.com/Celina-love-sweet/StreamMeCo)
  分别压缩孤立和连接文字记忆节点，再以时间衰减重新分配检索名额。

- **[2026-06 · 公开记录][LCLM] End-to-End Context Compression at Scale** [arXiv 2026] [Paper](https://arxiv.org/abs/2606.09659) · [PDF](https://arxiv.org/pdf/2606.09659v2) · [Code](https://github.com/LeonLixyz/LCLM)
  通过大规模分阶段端到端训练，让小编码器将局部文本块变成读取器可直接消费的潜在上下文。

- **[2026-04 · 首挂][K-Token Merging] Compressing Sequences in the Latent Embedding Space: K-Token Merging for Large Language Models** [EMNLP 2026 · Main] [Paper](https://aclanthology.org/2026.emnlp-main.19/) · [PDF](https://aclanthology.org/2026.emnlp-main.19.pdf) · [Code](https://github.com/shsjxzh/K-Token-Merging)
  以小MLP把每K个连续输入embedding合并为一向量，联合LoRA适应读取，输出仍用原词表。

- **[2026-04 · 公开记录][Compression in the Wild] Prompt Compression in the Wild: Measuring Latency, Rate Adherence, and Quality for Faster LLM Inference** [arXiv 2026] [Paper](https://arxiv.org/abs/2604.02985) · [PDF](https://arxiv.org/pdf/2604.02985v1)
  在三种硬件和多种服务框架上分解LLMLingua压缩开销、实际预算与任务质量，检验token减少能否兑现时延收益。

- **[2026-03 · 首挂][Z-tokens] Large Language Model as Token Compressor and Decompressor** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.25340) · [PDF](https://arxiv.org/pdf/2603.25340v2)
  在同一冻结骨干切换三个LoRA，把自然语言编码为可变长离散Z符号，可直接答题或在Z空间生成后还原。

- **[2025-10-01] ACON: Optimizing Context Compression for Long-horizon LLM Agents** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/kang26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/kang26b/kang26b.pdf) · [Code](https://github.com/microsoft/acon)
  分别为历史和最新观察设置压缩阈值；对比原上下文成功而压缩后失败的轨迹，优化自然语言压缩规则。先 UT 恢复任务效用，再可选 CO 压缩冗余；另可蒸馏小压缩器，执行代理保持固定。

- **[2025-05 · 公开记录][GMSA] GMSA: Enhancing Context Compression via Group Merging and Layer Semantic Alignment** [ACL 2026 · Main] [Paper](https://aclanthology.org/2026.acl-long.1324/) · [PDF](https://arxiv.org/pdf/2505.12215v2)
  平均合并连续token的编码表示，再以可训练语义对齐层连接软token与任务微调读取器。

- **[2025-02 · 公开记录][DAST] DAST: Context-Aware Compression in LLMs via Dynamic Allocation of Soft Tokens** [arXiv 2025] [Paper](https://arxiv.org/abs/2502.11493) · [PDF](https://arxiv.org/pdf/2502.11493v1)
  将局部困惑度与全局注意力结合，在固定总软 token 预算下向不同上下文块动态分配容量。

- **[2025-01 · 公开记录][EHPC] Efficient Prompt Compression with Evaluator Heads for Long-Context Transformer Inference** [NeurIPS 2025 · Main Conference] [Paper](https://arxiv.org/abs/2501.12959) · [PDF](https://proceedings.nips.cc/paper_files/paper/2025/file/e356ed5f27885c79c7cb597bb1107c94-Paper-Conference.pdf)
  用合成证据探针定位 evaluator heads，再在早期预填充中打分并按原顺序保留重要 token。

### 检索证据与软表征

- **[2026-12 · 公开记录][Soft Compression · New Knowledge] How Does Soft Context Compression Adapt to New Knowledge? Test-Time Refinement on Top of Supervised Training** [arXiv 2026] [Paper](https://arxiv.org/abs/2612.00825) · [PDF](https://arxiv.org/pdf/2612.00825v1) · [Code](https://github.com/Yuchi017/soft-compression-new-knowledge) · [Data](https://github.com/Yuchi017/soft-compression-new-knowledge/tree/main/data)
  用知识替换、真实更新、新事件和新领域检验软压缩损失，并在索引时以重建梯度细化存储向量。

- **[2026-11 · 首挂][OpticalRAG] OpticalRAG: Pixel-Space Compression for Token-Efficient Retrieval-Augmented Generation** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.13675) · [PDF](https://arxiv.org/pdf/2611.13675v2) · [Code](https://github.com/brighterr/OpticalRAG)
  离线将文本排成图像并索引视觉patch，在线以文本query检索，再蒸馏为16个注入冻结LLM的软prefix。

- **[2026-11 · 公开记录][EffComp] EffComp: Efficient Prompt Compression via Hybrid Reinforcement &amp; Supervised Learning** [AACL-IJCNLP 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-aacl.49/) · [PDF](https://arxiv.org/pdf/2611.02766v1)
  在跨文档句子抽取器上结合监督预训练、GRPO及优质rollout回放，联合学习QA表现与压缩率。

- **[2026-11 · 发表][EnComp] EnComp: Lightweight Encoder-Only Context Compression for Retrieval-Augmented Question Answering** [AACL-IJCNLP 2026 · Main] [Paper](https://aclanthology.org/2026.aacl-long.39/) · [PDF](https://aclanthology.org/2026.aacl-long.39.pdf)
  以小encoder一次编码query—passage，预测句子删除引起的自模型可答性差，再阈值抽取证据。

- **[2026-10 · 发表][RRK] Efficient Listwise Reranking with Compressed Document Representations** [EMNLP 2026 · Main] [Paper](https://aclanthology.org/2026.emnlp-main.1336/) · [PDF](https://aclanthology.org/2026.emnlp-main.1336.pdf)
  离线把文档压成8个soft位置，再用一次listwise forward给候选文档排序。

- **[2026-09-29][CORE-RAG] Less Is More: Elevating RAG via Performance-Driven Context Compression** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/cui26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cui26i/cui26i.pdf) · [Code](https://github.com/ziqiangcui/CORE-RAG-ICML26)
  CORE-RAG以冻结读者的最终答案质量，学习面向问题的文本压缩器。

- **[2026-09 · 首挂][AnySearch] One Policy, Any Budget: Internalizing Budget-Aware Search via Reinforcement Learning** [EMNLP 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-emnlp.1857/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1857.pdf) · [Code](https://github.com/xwsun01/AnySearch)
  以先有预算脚手架再撤除的两阶段RL，把外部搜索次数分配内化为单个可变预算策略。

- **[2026-07 · 公开记录][IterCOMP] IterCOMP: Reasoning-aware Adaptive Prompt Compression for Multi-hop Question Answering** [ACL 2026 · Main] [Paper](https://aclanthology.org/2026.acl-long.1559/) · [PDF](https://arxiv.org/pdf/2608.13588v1)
  以混合句子检索和逐轮可回答性检查，按推理需求累积多跳证据并自适应停止。

- **[2026-07 · 发表][RepoDistill] RepoDistill: Distilling Repository Knowledge through Compression-Aware Budget Allocation and Policy Optimization** [ACL 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-acl.217/) · [PDF](https://aclanthology.org/2026.findings-acl.217.pdf)
  先GraphRAG定位代码依赖，再多轮分配各函数保留比例、用PPL/MMR选块压缩给回答模型。

- **[2026-07] Dual Latent Memory for Visual Multi-agent System** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/yu26bf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yu26bf/yu26bf.pdf)
  将视觉编码器多粒度感知与分块推理隐状态存入双潜在记忆，经学习压缩、键值匹配和容量合并/删除。滑窗熵触发后由门控选择感知或思考记忆，精炼为8个潜在输入。

- **[2026-07] ConvX: A Lightweight Converter to Bridge Indexed Dense Representations and Large Language Models for Retrieval-Augmented Generation** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.1823/) · [PDF](https://aclanthology.org/2026.findings-acl.1823.pdf) · [Code](https://github.com/NLPlab-skku/ConvX)
  将SFR向量拆成M块，经含多头自注意力的三层转换器映射到读取器槽位；槽位词表分布最大池化恢复词汇，结合均值隐藏态MSE与KL。冻结转换器后LoRA重构/续写，再用原文RAG自蒸馏。

- **[2026-06 · 首挂][MADARA] To Isolate or to Score? Model-Adaptive Assessment for Cost-Efficient Multi-Agent RAG** [arXiv 2026] [Paper](https://arxiv.org/abs/2606.25191) · [PDF](https://arxiv.org/pdf/2606.25191v1)
  先诊断模型—任务的多文档能力与评分行为，再选择隔离回答、分数归一、CoT评分或阈值过滤。

- **[2026][SmartChunk] SmartChunk Retrieval: Query-Aware Chunk Compression with Planning for Efficient Document RAG** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5c1ff00b27ba052039bb41531236baac-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/5c1ff00b27ba052039bb41531236baac-Paper-Conference.pdf)
  由query与文档元数据预测chunk粒度范围，以压缩编码器直接生成高层嵌入，减少反复摘要。

- **[2025-10-01] TokMem: One-Token Procedural Memory for Large Language Models** [ICLR 2026 Poster] [Paper](https://iclr.cc/virtual/2026/poster/10009482) · [PDF](https://arxiv.org/pdf/2510.00444) · [Code](https://github.com/MANGA-UOFA/TokMem)
  扩词表并训练输入/输出共享的程序embedding，以模型自身路由和串接；新增embedding范数校准缓解旧token被压制。SNI原子/合成APIGen组合评测；默认组合方案先在额外工具上LoRA适配，再冻结适配骨干训练新token。

- **[2025-10 · 首挂][BRIEF-Pro] BRIEF-Pro: Universal Context Compression with Short-to-Long Synthesis for Fast and Accurate Multi-Hop Reasoning** [ACL 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-acl.696/) · [PDF](https://aclanthology.org/2026.findings-acl.696.pdf) · [Code](https://github.com/JasonForJoy/BRIEF)
  从短QA的oracle/distractor文档同源扩写长上下文，以gold答案似然剪head/tail构造目标，训练可按句数输出的3B摘要器。

- **[2025-09-26] Beyond RAG vs. Long-Context: Learning Distraction-Aware Retrieval for Efficient Knowledge Grounding** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c7201deff8d507a8fe2e86d34094e154-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/c7201deff8d507a8fe2e86d34094e154-Paper-Conference.pdf) · [Code](https://github.com/ku-dmlab/LDAR)
  只读取query—passage相似度分布，学习一个连续分位区间，在信息覆盖与联合干扰间选择证据量。

- **[2025-07-08][SARA] SARA: Selective and Adaptive Retrieval-augmented Generation with Context Compression** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.661/) · [PDF](https://aclanthology.org/2026.acl-long.661.pdf) · [Code](https://github.com/Ahren09/SARA)
  把少量原文与单token压缩向量混合输入，并按嵌入新颖性或条件自信息重选证据。

- **[2025-07 · 公开记录][ACC-RAG] Enhancing RAG Efficiency with Adaptive Context Compression** [arXiv 2025] [Paper](https://arxiv.org/abs/2507.22931) · [PDF](https://arxiv.org/pdf/2507.22931v3)
  离线生成按粒度组织的压缩表示，再用选择器判断当前问题是否已有足够上下文。

- **[2025-03 · 公开记录][OSCAR] OSCAR: Online Soft Compression for RAG** [ICLR 2026 · Conference] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/064aae662bdd38d031e33596b215d50c-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/064aae662bdd38d031e33596b215d50c-Paper-Conference.pdf) · [Code](https://github.com/naver/pisco)
  以小型或浅层压缩器按问题在线生成软表示，并可共享一次前向同时进行文档重排。

- **[2025-02 · 公开记录][CodePromptZip] CODEPROMPTZIP: Code-specific Prompt Compression for Retrieval-Augmented Generation in Coding Tasks with LMs** [ACL 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-acl.1384/) · [PDF](https://arxiv.org/pdf/2502.14925v2)
  按代码语法类别与下游任务构建删除优先级，以CodeT5和复制机制压缩检索代码示例。

- **[2025-01 · 公开记录][PISCO] PISCO: Pretty Simple Compression for Retrieval-Augmented Generation** [Findings · ACL 2025] [Paper](https://aclanthology.org/2025.findings-acl.800/) · [PDF](https://aclanthology.org/2025.findings-acl.800.pdf) · [Code](https://github.com/naver/pisco)
  用原文读取器生成的回答做序列级蒸馏，同时适配压缩器和读取器，将文档转为可预计算软向量。


[![用教师蒸馏连接文档压缩与回答](assets/figures/pisco-fig-02.png)](assets/figures/pisco-fig-02.png)

**用教师蒸馏连接文档压缩与回答。** PISCO完整保留教师、压缩学生和回答学生的训练路径，图中以两个文档展示压缩记忆接口。训练后文档集合可预先压缩；比较部署收益时可单列教师监督、压缩建库、检索与回答费用。

图2 · Maxime LOUIS et al. · [Paper](https://aclanthology.org/2025.findings-acl.800/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2024-12 · 公开记录][EXIT] EXIT: Context-Aware Extractive Compression for Enhancing Retrieval-Augmented Generation** [Findings · ACL 2025] [Paper](https://aclanthology.org/2025.findings-acl.253/) · [PDF](https://aclanthology.org/2025.findings-acl.253.pdf) · [Code](https://github.com/ThisIsHwang/EXIT)
  将候选句与所属整段文档共同输入分类器，并行预测Yes/No后按原顺序重组证据。

### 输出推理与预算控制

- **[2026-11 · 发表][CONCISON] Not All Tokens Are Equally Important: Auditing and Compressing Redundancy in LLM Reasoning** [AACL-IJCNLP 2026 · Main] [Paper](https://aclanthology.org/2026.aacl-long.268/) · [PDF](https://aclanthology.org/2026.aacl-long.268.pdf)
  用tokenizer感知缩写、去话语冗余和箭头推导三条提示规则，一次生成较短推理。

- **[2026-10 · 首挂][TB-MAD / Read or Think] Think More or Read More? A Token-Budget Theory of Reasoning with Shared Context** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.23246) · [PDF](https://arxiv.org/pdf/2610.23246v1)
  以每个Agent共享的读写窗口建模“读同伴”挤占思考空间，用单Agent标定选择群体规模。

- **[2026-10 · 发表][LAPO] From Discovery to Internalization: Length-Adaptive Policy Optimization for Efficient Reasoning** [EMNLP 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-emnlp.1797/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1797.pdf)
  先以正确解长度分布探索合理区间，再把样本中位长度置于think内部作为训练期自述计划。

- **[2026-10 · 发表][CoT Compression Conditions] When Compression Helps and When It Hurts: Condition-Aware Analysis of Chain-of-Thought Distillation** [EMNLP 2026 · Main] [Paper](https://aclanthology.org/2026.emnlp-main.1543/) · [PDF](https://aclanthology.org/2026.emnlp-main.1543.pdf) · [Project](https://github.com/EIT-NLP/CoT-Distillation-Compression)
  把CoT蒸馏的评分信号、删除粒度、改写强度和训练/部署长度拆开，测量何种压缩可真正转成少输出。

- **[2026-10 · 发表][Entropy-Guided] Demystifying Entropy Conflict: Why Reasoning Compression Stalls in Large Reasoning Models** [EMNLP 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-emnlp.837/) · [PDF](https://aclanthology.org/2026.findings-emnlp.837.pdf)
  先用只奖励短正确轨迹的阶段压缩，再提高采样探索恢复能力，研究长度与正确性目标的冲突。

- **[2026-10] ToolGate: Token-Efficient Pre-Call Control for Tool-Augmented Vision-Language Agents** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.384/) · [PDF](https://aclanthology.org/2026.emnlp-main.384.pdf) · [Code](https://github.com/iamlilAJ/toolgate)
  对拟执行工具调用先作execute/skip门控：冻结文本嵌入+结构特征的L2 logistic regression；监督标签为调用前错、调用后对且最终成功。它是监督学习的外部控制器，作为RL工具策略的成本对照。

- **[2026-09 · 公开记录][TokenProbe] On the Token Value Inequality in Efficient Reasoning** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.33970) · [PDF](https://arxiv.org/pdf/2609.33970v1) · [Project](https://runjia.tech/tokenprobe/)
  以轨迹内标准化log概率寻找高密度窗口，区别诊断相关性与选择性GRPO优化的效果。

- **[2026-09 · 公开记录][ConfSFT] Learning to Stop without Learning to Stop: Self-Supervised Confidence Training Improves Reasoning Efficiency** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.31619v1) · [PDF](https://arxiv.org/pdf/2609.31619v1)
  只监督中间推理状态的自生成置信度标签，测试时正常生成，不额外触发置信度早停。

- **[2026-08 · 公开记录][MIST] Every Token Leaves a Ripple in the Stream of Thought: Eliciting Model-Internal Token Saliency for Chain-of-Thought Compression** [arXiv 2026] [Paper](https://arxiv.org/abs/2608.31066v3) · [PDF](https://arxiv.org/pdf/2608.31066v3)
  用残差流中token的必要性与充分性一阶代理打分，剪出训练链后适配模型生成更短推理。

- **[2026-08 · 公开记录][VIG] VIG: Visual Information Gain as a Reward Signal for Multimodal Chain-of-Thought Compression** [EMNLP 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-emnlp.219/) · [PDF](https://aclanthology.org/2026.findings-emnlp.219.pdf) · [Code](https://github.com/chaser682/vig)
  把有图/去图两次前向的预测熵差作为GRPO奖励，压缩多模态输出推理而非视觉输入token。

- **[2026-07 · 发表][DREAM · Dual Phase] A Reward-Guided Dual-Phase Framework for Adaptive Inference-Time Reasoning** [ACL 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-acl.511/) · [PDF](https://aclanthology.org/2026.findings-acl.511.pdf)
  把每步规划与执行分开采样评分，以双阈值早停或追加样本在两阶段间分配搜索计算。

- **[2026-07 · 发表][Reasoning for Summarization] Understanding LLM Reasoning for Abstractive Summarization** [ACL 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-acl.859/) · [PDF](https://aclanthology.org/2026.findings-acl.859.pdf)
  系统检验摘要任务的显式多步策略与内部思考预算，发现多思考常未提升保真压缩。

- **[2026-07 · 发表][SAT] SAT: Balancing Reasoning Accuracy and Efficiency with Stepwise Adaptive Thinking** [ACL 2026 · Main] [Paper](https://aclanthology.org/2026.acl-long.2009/) · [PDF](https://aclanthology.org/2026.acl-long.2009.pdf) · [Code](https://github.com/byxw13/SAT_Code)
  以小型Pilot预测当前步骤的正确性代理，驱动NORMAL/FAST/SLOW/SKIP状态机控制推理详略。

- **[2026-07 · 发表][Interlat] Enabling Agents to Communicate Entirely in Latent Space** [ACL 2026 · Main] [Paper](https://aclanthology.org/2026.acl-long.1248/) · [PDF](https://aclanthology.org/2026.acl-long.1248.pdf) · [Code](https://github.com/XiaoDu-flying/Interlat)
  训练代理用连续hidden-state消息通信，再让发送模型直接生成固定短latent序列，减少通信生成步骤。

- **[2026-07 · 发表][STACK] Think Less, Know More: State-Aware Reasoning Compression with Knowledge Guidance for Efficient Reasoning** [ACL 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-acl.1128/) · [PDF](https://aclanthology.org/2026.findings-acl.1128.pdf)
  以步骤熵选择知识引导或自提示压缩，构造在线长短训练对并用动态margin DPO学习简短推理。

- **[2026-07 · 发表][LC-R1] Optimizing Length Compression in Large Reasoning Models** [ACL 2026 · Main] [Paper](https://aclanthology.org/2026.acl-long.146/) · [PDF](https://aclanthology.org/2026.acl-long.146.pdf)
  借真值定位首次正确答案前缀，删去后续检查，再对压缩轨迹与结束think token施加GRPO奖励。

- **[2026-07 · 发表][UCoT] Can Reasoning Path still be Effective as Input? Bridging Post-Reasoning to Chain-of-Thought Compression** [ACL 2026 · Main] [Paper](https://aclanthology.org/2026.acl-long.1810/) · [PDF](https://aclanthology.org/2026.acl-long.1810.pdf) · [Code](https://github.com/czx-li/UCoT)
  让1.5B模型由问题一次前向预测soft CoT，再训练7/8B回答器利用该前缀生成较短推理。

- **[2026-07 · 发表][Post-think Targets] When Internalization Fails: Finding Better Targets for Reasoning Compression** [ACL 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-acl.734/) · [PDF](https://aclanthology.org/2026.findings-acl.734.pdf)
  比较截断、分阶段内化和短目标蒸馏，发现压短think可能只把计算迁到post-think。

- **[2026-07] When LLMs Develop Languages: Symbolic Communication for Efficient Multi-Agent Reasoning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/pei26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pei26a/pei26a.pdf)
  冻结LLM提出/批评/变异LSF词典、语法及约束，按正确且省token轨迹迭代；在线router可多轮组合并聚合。

- **[2026-06-12] Are Online Skill and Memory Modules Always Worth Their Tokens? A Budget-Constrained Study of Web Agents** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1657/) · [PDF](https://aclanthology.org/2026.emnlp-main.1657.pdf) · [Code](https://github.com/ServiceNow/budget-constrained-web-agents)
  在在线Web任务中汇总actor与诱导/检索/验证的全部LLM token，将10步增强模块与15步及树裁剪vanilla比较；另测相同裁剪、更高步数及三运行任务级Any/All稳定性。

- **[2026-06 · 首挂][CAVEWOMAN] CAVEWOMAN: How Large Language Models Behave Under Linguistic Input and Output Compression** [EMNLP 2026 · Main] [Paper](https://aclanthology.org/2026.emnlp-main.1235/) · [PDF](https://aclanthology.org/2026.emnlp-main.1235.pdf) · [Code](https://github.com/danielle34/cavewoman)
  在同题同模型上分别压问题与压回答，联合核算费用、答案准确和对原回答的语义一致性。

- **[2026-06 · 公开记录][ADaPT] ADaPT: Token-Level Decoupling for Efficient Large Reasoning Models** [ACL 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-acl.165/) · [PDF](https://aclanthology.org/2026.findings-acl.165.pdf) · [Code](https://github.com/SpongeBob-0715/ADaPT_Token_Level_Decoupling)
  把效率奖励限制到首个推理模式token，用双模式rollout学习何时快答与何时长思考。

- **[2026-05 · 首挂][HAB] Thinking Economically: A Hierarchical Framework for Adaptive-Complexity Reasoning in LLMs** [ACL 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-acl.1965/) · [PDF](https://aclanthology.org/2026.findings-acl.1965.pdf)
  先学问题级推理深度类别，再以步骤PPL排序、扰动质量斜率和训练期梯度剪枝学习细粒度保留。

- **[2026-05 · 首挂][RACER] Reasoning Is Not Free: Robust Adaptive Cost-Efficient Routing for LLM-as-a-Judge** [ICML 2026 · Main] [Paper](https://proceedings.mlr.press/v306/zhang26iv.html) · [PDF](https://github.com/mlresearch/v306/raw/refs/heads/main/assets/zhang26iv/zhang26iv.pdf) · [Code](https://github.com/onepounchman/RACER)
  以正确判断和生成成本训练think/no-think judge路由，在分布变化时分别对reward和cost作鲁棒重加权。

- **[2026-04-19] AutoSearch: Adaptive Search Depth for Efficient Agentic RAG via Reinforcement Learning** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.1399/) · [PDF](https://aclanthology.org/2026.findings-acl.1399.pdf) · [Code](https://github.com/bofusun/AutoSearch)
  用训练时的中间自答与参考答案匹配，学习减少足够搜索之后的冗余检索。

- **[2026-04 · 公开记录][Shorthand for Thought] Shorthand for Thought: Compressing LLM Reasoning via Entropy-Guided Supertokens** [COLM 2026] [Paper](https://arxiv.org/abs/2604.26355v7) · [PDF](https://arxiv.org/pdf/2604.26355v7) · [Code](https://github.com/writer/shorthand-for-thought)
  用过滤后的跨词BPE合并高频推理短语，扩展250个supertokens，再以SFT学习采用新词表。

- **[2026-04 · 公开记录][Decide Early / Explain Later] LLMs Decide Early and Explain Later: You Can Stop Them Early** [EMNLP 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-emnlp.2412/) · [PDF](https://aclanthology.org/2026.findings-emnlp.2412.pdf) · [Code](https://github.com/advin4603/LLMs-Decide-Early-And-Explain-Later)
  以强制结束思考后的答案轨迹定位稳定时刻，再训练线性门控预测何时可提前输出。

- **[2026-04 · 首挂][TRS] Thinking with Reasoning Skills: Fewer Tokens, More Accuracy** [ACL 2026 · Industry] [Paper](https://aclanthology.org/2026.acl-industry.154/) · [PDF](https://aclanthology.org/2026.acl-industry.154.pdf) · [Code](https://github.com/stallone0000/Reasoning-Skill)
  离线从成功/失败轨迹提取可检索的程序性skill，线上注入少量提示以减少重新探索。

- **[2026-04 · 公开记录][CRISP] CRISP: Compressing Redundancy in Chain-of-Thought via Intrinsic Saliency Pruning** [ACL 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-acl.1961/) · [PDF](https://aclanthology.org/2026.findings-acl.1961.pdf) · [Code](https://github.com/yslanprime/CRISP)
  把结束思考位置的注意力作为离线步骤显著性，搜索删改融合后的训练轨迹，再SFT生成紧凑推理。

- **[2026-04 · 公开记录][CROP] CROP: Token-Efficient Reasoning in Large Language Models via Regularized Prompt Optimization** [AACL-IJCNLP 2026 · Main] [Paper](https://aclanthology.org/2026.aacl-long.45/) · [PDF](https://aclanthology.org/2026.aacl-long.45.pdf)
  离线聚合准确率与简洁性文本反馈，优化静态系统提示以减少在线输出推理token。

- **[2026-04 · 公开记录][DTSR] When Is Thinking Enough? Early Exit via Sufficiency Assessment for Efficient Reasoning** [ACL 2026 · Main] [Paper](https://aclanthology.org/2026.acl-long.1080/) · [PDF](https://aclanthology.org/2026.acl-long.1080.pdf)
  在反思词触发点调用同一模型检查当前思考是否足够，跳过过密检查后决定停止或继续。


[![在反思信号处判断当前思考是否充分](assets/figures/dtsr-fig-01.png)](assets/figures/dtsr-fig-01.png)

**在反思信号处判断当前思考是否充分。** DTSR在反思信号出现时评估已有思考，按充分性决定结束或继续，并用k-token间隔控制后续检查频率。可联报检查次数、生成长度、准确率与完整时间，比较不同阈值和检查间隔。

图1 · Yang Xiang et al. · [Paper](https://aclanthology.org/2026.acl-long.1080/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-03 · 公开记录][CIB] Reasoning as Compression: Unifying Budget Forcing via the Conditional Information Bottleneck** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.08462v3) · [PDF](https://arxiv.org/pdf/2603.08462v3)
  将推理压缩写为条件信息瓶颈目标，以正确性奖励与冻结语言模型先验的累计surprisal控制长度。

- **[2026-03 · 发表][Confidence Leaps] Confidence Leaps in LLM Reasoning: Early Stopping and Cross-Model Transfer** [EACL 2026 · Short] [Paper](https://aclanthology.org/2026.eacl-short.43/) · [PDF](https://aclanthology.org/2026.eacl-short.43.pdf) · [Code](https://github.com/tikhonovpavel/confidence-leaps-in-llm)
  在多个选择题答案的概率突升时提前停止CoT，研究可跨模型转移的关键推理段。

- **[2026-02 · 公开记录][Art of Efficient Reasoning] The Art of Efficient Reasoning: Data, Reward, and Optimization** [EMNLP 2026 · Main] [Paper](https://aclanthology.org/2026.emnlp-main.819/) · [PDF](https://aclanthology.org/2026.emnlp-main.819.pdf) · [Project](https://wutaiqiang.github.io/project/Art)
  以统一GRPO实验拆解长度适应、推理恢复、训练难度、负样本处理和rollout预算。

- **[2026-02 · 公开记录][PACE] PACE: Prefix-Protected and Difficulty-Aware Compression for Efficient Reasoning** [Findings · ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.1545/) · [PDF](https://aclanthology.org/2026.findings-acl.1545.pdf) · [Code](https://github.com/JackWenx/PACE)
  在GRPO中逐渐撤去受保护的推理前缀，并按训练rollout组的正确率调节长度惩罚。

- **[2026-02 · 首挂][ARLCP] Stop Unnecessary Reflection: Training LRMs for Efficient Reasoning with Adaptive Reflection and Length Coordinated Penalty** [ICLR 2026 · Main] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/08fe50bf209c57eecf0804f9f9ed639f-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/08fe50bf209c57eecf0804f9f9ed639f-Paper-Conference.pdf) · [Code](https://github.com/ZeweiYu1/ARLCP)
  用回答正确性乘动态反思/长度惩罚进行RLOO训练，让推理模型减少冗长反思与总输出。

- **[2026-02 · 首挂][Efficiency Decomposition] Beyond Accuracy: Decomposing the Reasoning Efficiency of LLMs** [arXiv 2026] [Paper](https://arxiv.org/abs/2602.09805) · [PDF](https://arxiv.org/pdf/2602.09805v2)
  把正确答案/总生成token精确拆成完成率、完成后正确率与长度，另以声明的外部工作量分析冗长来源。

- **[2026-02 · 公开记录][NEAT] NEAT: Neuron-Based Early Exit for Large Reasoning Models** [ACL 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-acl.1231/) · [PDF](https://aclanthology.org/2026.findings-acl.1231.pdf) · [Code](https://github.com/KpKqwq/Early_Exist_Circuit)
  校准少量终止相关神经元，在线以激活匹配在继续、抑制反思和提前结束之间分级控制。


[![把退出神经元校准与推理干预分开](assets/figures/neat-fig-02.png)](assets/figures/neat-fig-02.png)

**把退出神经元校准与推理干预分开。** NEAT左侧通过终止时刻归因与时间模式筛选退出相关神经元，右侧监测激活并决定继续、抑制反思或结束。校准样本、阈值、监测数量和实际推理时间可分别登记。

图2 · Kang Liu et al. · [Paper](https://aclanthology.org/2026.findings-acl.1231/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-01 · 首挂][V-Skip · CoT] Chain-of-Thought Compression Should Not Be Blind: V-Skip for Efficient Multimodal Reasoning via Dual-Path Anchoring** [ACL 2026 · Main] [Paper](https://aclanthology.org/2026.acl-long.887/) · [PDF](https://aclanthology.org/2026.acl-long.887.pdf) · [Project](https://dongxu-zhang.github.io/v-skip.github.io/)
  离线联合语言surprisal与跨模态attention保留推理token，再LoRA蒸馏为直接生成短多模态CoT。

- **[2025-10-09] HiPRAG: Hierarchical Process Rewards for Efficient Agentic Retrieval Augmented Generation** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/85255cf8f2d2318cc7cffd0b1bc66625-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/85255cf8f2d2318cc7cffd0b1bc66625-Paper-Conference.pdf) · [Code](https://github.com/qualidea1217/HiPRAG)
  把轨迹拆成可解析的搜索/非搜索步骤，以分层过程奖励同时约束过搜和欠搜。

- **[2025-10 · 首挂][LT Signals] Tracing the Traces: Latent Temporal Signals for Efficient and Accurate Reasoning** [ICLR 2026 · Main] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/03e81b3bdb6c0a61093defd319d12203-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/03e81b3bdb6c0a61093defd319d12203-Paper-Conference.pdf) · [Code](https://github.com/martinagvilas/LT-signals)
  用分段hidden-state轨迹的净位移、累计位移和方向一致性，选择完整答案或提前保留一条采样路径。

- **[2025-10 · 公开记录][Step Pruner] Beyond Token Length: Step Pruner for Efficient and Accurate Reasoning in Large Language Models** [ACL 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-acl.94/) · [PDF](https://aclanthology.org/2026.findings-acl.94.pdf) · [Code](https://github.com/Guncuke/StepPruner)
  用组内最少正确段落数作为奖励参照，以GRPO减少步骤冗余，并监测训练时合并段落的作弊。

- **[2025-08 · 公开记录][CWSC] Confidence-Weighted Token Set Cover for Early Hypothesis Pruning in Self-Consistency** [ACL 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-acl.2046/) · [PDF](https://aclanthology.org/2026.findings-acl.2046.pdf)
  以置信度加权的token集合覆盖，逐轮剪除并行self-consistency中的重复候选路径。

- **[2025-06 · 公开记录][TLDR] Too Long, Do Re-weighting for Efficient LLM Reasoning Compression** [ACL 2026 · Main] [Paper](https://aclanthology.org/2026.acl-long.1856/) · [PDF](https://aclanthology.org/2026.acl-long.1856.pdf) · [Code](https://github.com/zzli2022/TLDR)
  根据开发集长度与准确率反馈，动态调整简单短轨迹与困难长轨迹的SFT采样权重。

- **[2025-05 · 首挂][Plan-and-Budget] Plan and Budget: Effective and Efficient Test-Time Scaling on Reasoning Large Language Models** [ICLR 2026 · Main] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae8d4084f418bb51575c2ca6c658a05b-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/ae8d4084f418bb51575c2ca6c658a05b-Paper-Conference.pdf) · [Code](https://github.com/junhongmit/P-and-B)
  以小planner分解问题与估难度，再按内容权重和位置衰减给各子问题提示局部预算。

- **[2025-05 · 首挂][SelfBudgeter] SelfBudgeter: Adaptive Token Allocation for Efficient LLM Reasoning** [ACL 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-acl.1063/) · [PDF](https://aclanthology.org/2026.findings-acl.1063.pdf)
  冷启动学先报预算再答题，以正确性、预算惩罚和长度遵从奖励训练逐题自适应输出。

### KV缓存与注意力

- **[2026-11 · 首挂][VerKV] Verify Before You Fetch: Reliable KV Cache Compression for LLM Inference** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.11319) · [PDF](https://arxiv.org/pdf/2611.11319v1) · [Code](https://github.com/epsilon-prime/verifiedKV)
  GPU保留随机枢纽与key草图，CPU保留完整KV；先验证误差，再按查询补取所需条目。

- **[2026-10 · 发表][DynaKV] One Size Does Not Fit All: Token-Wise Adaptive Compression for KV Cache** [EMNLP 2026 · Main] [Paper](https://aclanthology.org/2026.emnlp-main.524/) · [PDF](https://aclanthology.org/2026.emnlp-main.524.pdf)
  按token与层动态保留不同数量的KV谱域前缀维度，以ragged连续存储和重建kernel兑现缓存压缩。

- **[2026-10 · 发表][AnchorKV] AnchorKV: Training-Free KV Cache Compression via Joint Coverage Diversity and Semantic Importance Scoring** [EMNLP 2026 · Main] [Paper](https://aclanthology.org/2026.emnlp-main.2428/) · [PDF](https://aclanthology.org/2026.emnlp-main.2428.pdf)
  prefill后保结构token、分块配额，再用偏离局部anchor的多样性乘causalattention重要度选择KV。

- **[2026-10 · 发表][A³ · KV Fusion] A3: Attention-Aware Accurate KV Cache Fusion for Fast Large Language Model Serving** [EMNLP 2026 · Main] [Paper](https://aclanthology.org/2026.emnlp-main.113/) · [PDF](https://aclanthology.org/2026.emnlp-main.113.pdf)
  缓存独立文档块，在恢复全局RoPE位置后只重算问题相关token，以部分attention修复代替整篇prefill。

- **[2026-10 · 发表][ConsistKV] ConsistKV: Layer Adaptive KV Cache Compression via Cross Layer Consensus** [EMNLP 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-emnlp.1793/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1793.pdf)
  把邻层token共识与当前层独有信号结合，再按层间分歧和注意力熵调整缓存预算。

- **[2026-10 · 发表][LKV] LKV: End-to-End Learning of Head-wise Budgets and Token Selection for LLM KV Cache Eviction** [EMNLP 2026 · Main] [Paper](https://aclanthology.org/2026.emnlp-main.1183/) · [PDF](https://aclanthology.org/2026.emnlp-main.1183.pdf) · [Code](https://github.com/enszhou/LKV)
  用可微预算与逐头KV打分网络学习query-agnostic淘汰，并蒸馏冻结Full Cache模型的输出。

- **[2026-10 · 发表][KV Faithfulness] Does Accuracy Equal Evidence? Reasoning Faithfulness under KV Cache Compression** [EMNLP 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-emnlp.350/) · [PDF](https://aclanthology.org/2026.findings-emnlp.350.pdf) · [Code](https://github.com/famous-blue-raincoat/Safe_KV_Compress)
  固定完整推理轨迹后只压其KV，分别测答案、可审计推导和抗错误提示，诊断准确率掩盖的证据损失。

- **[2026-09-29][ProphetKV] ProphetKV: User-Query-Driven Selective Recomputation for Efficient KV Cache Reuse in Retrieval-Augmented Generation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wang26y.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26y/wang26y.pdf)
  ProphetKV以跨层query到上下文注意力，为独立文档KV缓存的局部重算挑选token。

- **[2026-09-29] EAKV: An Entropy-Driven Adaptive KV Compression Framework for Long Video Understanding** [ICML 2026 · Main] [Paper](https://proceedings.mlr.press/v306/hu26ab.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/hu26ab/hu26ab.pdf)
  RoPE前计算各层各头注意力熵，将30%预算均分作安全底座、其余按标准化熵softmax分配；快升慢衰稳定重要度，保留top-K并合并残差为锚点。

- **[2026-09-29] Decouple and Cache: KV Cache Construction for Streaming Video Understanding** [ICML 2026 · Main] [Paper](https://proceedings.mlr.press/v306/pang26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pang26a/pang26a.pdf) · [Code](https://github.com/pangzhan27/DSCache)
  近期输入特征与较早累积KV分离；问题到达时由近期片段和sink构建即时KV再接入历史，减少旧上下文污染。RoPE前缓存支持位置搬移。

- **[2026-09 · 发表][EntroKV] EntroKV: Entropy-Guided Dynamic Budget Allocation for KV-Cache Compression** [ICML 2026 · Main] [Paper](https://proceedings.mlr.press/v306/gao26a.html) · [PDF](https://github.com/mlresearch/v306/raw/refs/heads/main/assets/gao26a/gao26a.pdf) · [Code](https://github.com/Taylor-Gavel/EntroKV)
  以归一化注意力熵调节各KV头预算，可套用SnapKV、PyramidKV与D2O等已有打分器。

- **[2026-09 · 公开记录][MetaKV] MetaKV: Adaptive KV Cache Compression for Constrained LLM Inference** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.07966v1) · [PDF](https://arxiv.org/pdf/2609.07966v1) · [Code](https://github.com/MichaelWang0505/MetaKV)
  在正确性、实际时延与峰值KV预算之间按prompt选择量化、驱逐、稀疏访问或不压缩配置。

- **[2026-07 · 首挂][HiKV] HiKV: Hierarchical Importance-Aware KV Cache With Hardware Acceleration for LLM Decoding** [IEEE TCSI 2026 · Journal] [Paper](https://doi.org/10.1109/TCSI.2026.3716602) · [PDF](https://arxiv.org/pdf/2607.22389v1)
  以token级保留和元素级读取两层重要性压缩，协同设计可重构排序器减少外存流量。

- **[2026-07 · 公开记录][KV compression risk] The risk of KV cache compression** [arXiv 2026] [Paper](https://arxiv.org/abs/2607.01520v2) · [PDF](https://arxiv.org/pdf/2607.01520v2) · [Code](https://github.com/lukashaverbeck/kv-risk)
  把KV压缩写成单头attention的稀疏加权近似，区分已知未来query分布与完全未知时的minimax风险。

- **[2026-07 · 发表][REAL] REAL: REtrieval-reAsoning and Logic-constructed Attention Behaviors for Long-Context KV Cache Compression** [ACL 2026 · Main] [Paper](https://aclanthology.org/2026.acl-long.1811/) · [PDF](https://aclanthology.org/2026.acl-long.1811.pdf) · [Code](https://github.com/yonseicasl/REAL)
  以手工needle区分检索推理、偏置和干扰注意力，按各头INF分数分配缓存，再用querywindow选token。

- **[2026-07 · 发表][FastKV] FastKV: Decoupling of Context Reduction and KV Cache Compression for Prefill-Decoding Acceleration** [ACL 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-acl.1610/) · [PDF](https://aclanthology.org/2026.findings-acl.1610.pdf) · [Code](https://github.com/dongwonjo/FastKV)
  先让浅层处理完整上下文，再单层选择少量hidden向深层传播；每层KV保留预算独立设置。

- **[2026-07 · 发表][HalluKV] Anchoring the Cache: Mitigating Contextual Hallucination in KV-Compressed Long-Context Summarization** [ACL 2026 · Main] [Paper](https://aclanthology.org/2026.acl-long.1542/) · [PDF](https://aclanthology.org/2026.acl-long.1542.pdf)
  在压缩prefill缓存上，删除部分retrieval heads的已生成token缓存，促使摘要持续回看源文。

- **[2026-07 · 发表][ContrastKV] ContrastKV: Robust KV Cache Eviction via Contrastive Signal Fusion for Multi-Query Generalization** [ACL 2026 · Main] [Paper](https://aclanthology.org/2026.acl-long.417/) · [PDF](https://aclanthology.org/2026.acl-long.417.pdf)
  用知识库重构与随机噪声两个代理查询的注意力差异，构造可复用的query-agnostic缓存。

- **[2026-07 · 发表][MaskKV] Mask Tokens as Prophet: Fine-Grained Cache Eviction for Efficient dLLM Inference** [ACL 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-acl.170/) · [PDF](https://aclanthology.org/2026.findings-acl.170.pdf)
  为扩散语言模型用mask查询选择prompt缓存，并联合层预算、头预算与系统缓存优化。

- **[2026-07] RelayCaching: Accelerating LLM Collaboration via Decoding KV Cache Reuse** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/geng26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/geng26a/geng26a.pdf) · [Code](https://github.com/YingshengGeng/RelayCaching)
  跨兼容模型代理复用解码KV：搬移RoPE前缓存，离线相似度定位关键层区间，合并值方向偏移、累计注意力影响和末尾token后局部重算。相对均值阈值随输入改变保留量。

- **[2026-07] HERMES: KV Cache as Hierarchical Memory for Efficient Streaming Video Understanding** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.381/) · [PDF](https://aclanthology.org/2026.acl-long.381.pdf)
  浅层偏近期、深层偏语义、中层混合保留KV；跨层平滑重要度并汇总淘汰token，流式延迟更新RoPE。

- **[2026-06-03][LazyAttention] LazyAttention: Efficient Retrieval-Augmented Generation with Deferred Positional Encoding** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/xia26f.html) · [PDF](https://arxiv.org/pdf/2606.04302) · [Code](https://github.com/illinoisdata/lazy-attention)
  LazyAttention把位置调整延迟到attention kernel，让同一份文档KV在不同逻辑偏移复用。

- **[2026-06 · 公开记录][CompressKV] CompressKV: Semantic-Retrieval-Guided KV-Cache Compression for Resource-Efficient Long-Context LLM Inference** [arXiv 2026] [Paper](https://arxiv.org/abs/2606.24467v1) · [PDF](https://arxiv.org/pdf/2606.24467v1) · [Code](https://github.com/TUDa-HWAI/CompressKV)
  按答案跨度注意力识别语义检索头，用其选token，再按离线重建误差分配层预算。

- **[2026-04 · 公开记录][TriAttention] TriAttention: Efficient Long Reasoning with Trigonometric KV Compression** [arXiv 2026] [Paper](https://arxiv.org/abs/2604.04921v1) · [PDF](https://arxiv.org/pdf/2604.04921v1) · [Code](https://github.com/WeianMao/triattention)
  用pre-RoPE查询中心预测未来距离偏好，结合频带范数与集中度给KV打分，避免仅依赖最近的查询窗口。

- **[2026-03 · 首挂][LookaheadKV] LookaheadKV: Fast and Accurate KV Cache Eviction by Glimpsing into the Future without Generation** [ICLR 2026 · Main] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/746222c1871d3fa7a94bdacabc34e26c-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/746222c1871d3fa7a94bdacabc34e26c-Paper-Conference.pdf) · [Code](https://github.com/SamsungLabs/LookaheadKV)
  学习32个软lookahead token与仅作用于这些位置的LoRA，预测生成响应的attention重要度以替代在线草稿。

- **[2026-03 · 发表][CacheNotes] CacheNotes: Task-Aware Key-Value Cache Compression for Reasoning-Intensive Knowledge Tasks** [EACL 2026 · Main] [Paper](https://aclanthology.org/2026.eacl-long.309/) · [PDF](https://aclanthology.org/2026.eacl-long.309.pdf) · [Code](https://github.com/giulio98/cachenotes)
  离线生成任务导向cheat sheet，再用其query对原corpus KV打分压缩，线上只复用原文KV。

- **[2026][AdaCache] AdaCache: Adaptive Caching and Context Augmentation for Efficient LLM Serving** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0c0d84e06a860e20ccd2907bff2b6339-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/0c0d84e06a860e20ccd2907bff2b6339-Paper-Conference.pdf)
  结合硬前缀、软前缀与独立KV缓存，以不同重算比例和置信门控渐进加入已检索chunk。

- **[2025-08 · 公开记录][GraphKV] GraphKV: Breaking the Static Selection Paradigm with Graph-Based KV Cache Eviction** [EMNLP 2025 · Main] [Paper](https://aclanthology.org/2025.emnlp-main.1112/) · [PDF](https://aclanthology.org/2025.emnlp-main.1112.pdf)
  在既有KV重要性分数上构建稀疏相似图，传播衰减信号以减少高分token之间的重复。

- **[2025-05 · 公开记录][KVzip] KVzip: Query-Agnostic KV Cache Compression with Context Reconstruction** [NeurIPS 2025 · Main Conference] [Paper](https://arxiv.org/abs/2505.23416v2) · [PDF](https://arxiv.org/pdf/2505.23416v2) · [Code](https://github.com/snu-mllab/KVzip) · [Venue](https://proceedings.neurips.cc/paper_files/paper/2025/hash/f4eaa4b8f2d08edb3f0af990d56134ea-Abstract-Conference.html)
  通过teacher-forced原文重建测量缓存重要性，构造可供同一上下文多个新问题复用的压缩KV。

### 图像视频表示与计算

- **[2026-11 · 首挂][SOC] Omni-modal Compression can be Surprisingly Simple** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.39519) · [PDF](https://arxiv.org/pdf/2611.39519v1) · [Code](https://github.com/jerryliang24/Simple-Omni-Compression)
  以均匀时间配额和encoder显著性/特征多样性作为强简单基线，再在中层用问题attention精炼多模态上下文。

- **[2026-11 · 首挂][SemGeo] Semantic-Guided Geometric Decoding for Token-Efficient Visual Grounding** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.22577) · [PDF](https://arxiv.org/pdf/2611.22577v1)
  把每物体四坐标的串行输出换为一个粗网格proposal，再用小几何decoder并行恢复精确边框。

- **[2026-10 · 首挂][Foveated Compression] Foveated Compression: Selective High-Resolution Preservation for Token-Efficient VLMs** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.07729) · [PDF](https://arxiv.org/pdf/2610.07729v2) · [Code](https://github.com/Donghyun99/Foveated-Compression)
  在固定视觉输入预算中保一个高分辨率区域，并用强降采样与穷举区域oracle诊断选择器的真实差距。

- **[2026-10 · 发表][CondenseVLM] From Saliency Ranking to Evidence Preservation: Visual Token Condensation for Efficient Multimodal Reasoning** [EMNLP 2026 · Main] [Paper](https://aclanthology.org/2026.emnlp-main.771/) · [PDF](https://aclanthology.org/2026.emnlp-main.771.pdf)
  以证据覆盖、上下文锚点和空间约束合并取代单个视觉token显著性排序。

- **[2026-10] MemoryCard: Topic-Aware Multi-Modal Clue Compression for Long-Video Question Answering** [EMNLP 2026 · Main] [Paper](https://aclanthology.org/2026.emnlp-main.553/) · [PDF](https://aclanthology.org/2026.emnlp-main.553.pdf) · [Code](https://github.com/NEUIR/MemoryCard)
  将事件片段、语义gist、代表帧、转写和时间跨度渲染为统一记忆卡片，再按问题检索。

- **[2026-09-29] VidLaDA: Bidirectional Diffusion Large Language Models for Efficient Video Understanding** [ICML 2026 · Main] [Paper](https://proceedings.mlr.press/v306/he26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/he26c/he26c.pdf) · [Code](https://github.com/ShareLab-SII/VidLaDA)
  LLaDA双向扩散读取完整视频；MARS按模态和深度改变KV刷新频率，文本与深层更常刷新。首步全注意力，视觉刷新结合局部帧与全局锚点。

- **[2026-09 · 公开记录][CoViST] CoViST: Visual Token Compression via Composable States** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.33397v1) · [PDF](https://arxiv.org/pdf/2609.33397v1)
  把代表特征、原位置、有效贡献权重与选择记录组成可继续压缩的状态，并显式进入attention。

- **[2026-09 · 公开记录][CoverPruner] Who Speaks for the Pruned? Visual Token Pruning as Coverage Optimization** [EMNLP 2026 · Main] [Paper](https://aclanthology.org/2026.emnlp-main.349/) · [PDF](https://arxiv.org/pdf/2609.03158v1)
  把token选择改成覆盖被删证据的集合优化，以首层问题注意力作需求权重，保留原始代表而不合并。

- **[2026-08 · 公开记录][AVTP] Adaptive Visual Token Pruning for Efficient Multi-Image Understanding in Large Visual Language Models** [Findings · EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.122/) · [PDF](https://arxiv.org/pdf/2608.26806v2) · [Code](https://github.com/zry13/AVTP)
  以跨层隐藏状态变化代替在线完整attention打分，预先选择架构适合的剪枝层，并在多图间调节保留量。

- **[2026-07 · 发表][LaT] Look and Think: Efficient Multimodal Reasoning via Modality-Decoupled Compression** [ACL 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-acl.1241/) · [PDF](https://aclanthology.org/2026.findings-acl.1241.pdf)
  训练模型声明looking或thinking步骤，思考时暂移视觉KV，并压缩旧步骤、保留最近互补模态的细节。

- **[2026-06 · 首挂][Visual-Skip · Attention] Look Less, Reason More: Block-wise Attention Skipping for Efficient Multimodal LLMs** [arXiv 2026] [Paper](https://arxiv.org/abs/2606.08511) · [PDF](https://arxiv.org/pdf/2606.08511v1)
  不删视觉token，而在任务校准认为冗余的层跳过视觉query注意力，保留文本读取视觉K/V和全部FFN。

- **[2026-06 · 发表][IF-Prune] IF-Prune: Information-Flow Guided Token Pruning for Efficient Vision-Language Models** [CVPR 2026 · Main] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_IF-Prune_Information-Flow_Guided_Token_Pruning_for_Efficient_Vision-Language_Models_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Sun_IF-Prune_Information-Flow_Guided_Token_Pruning_for_Efficient_Vision-Language_Models_CVPR_2026_paper.pdf)
  训练小VLM的token级高斯后验与共享先验，以KL打分单次prefill指导同架构大VLM剪视觉输入。

- **[2026-04 · 首挂][Geo3DPruner] Geometry-Guided 3D Visual Token Pruning for Video-Language Models** [CVPR 2026 · Main] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Geometry-Guided_3D_Visual_Token_Pruning_for_Video-Language_Models_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Geometry-Guided_3D_Visual_Token_Pruning_for_Video-Language_Models_CVPR_2026_paper.pdf) · [Code](https://github.com/homothetic/Geo3DPruner)
  利用额外3D几何encoder把跨视角token归到voxel，先体素内选代表，再迭代选择空间多样体素。

- **[2026-04 · 公开记录][EvoComp] EvoComp: Learning Visual Token Compression for Multimodal Large Language Models via Semantic-Guided Evolutionary Labeling** [arXiv 2026] [Paper](https://arxiv.org/abs/2604.17087v1) · [PDF](https://arxiv.org/pdf/2604.17087v1)
  用答案损失引导进化搜索建立token标签，再训练小型视觉—文本选择器，在冻结MLLM上裁剪输入。

- **[2026-04 · 公开记录][DSTP] Why and When Visual Token Pruning Fails? A Study on Relevant Visual Information Shift in MLLMs Decoding** [arXiv 2026] [Paper](https://arxiv.org/abs/2604.12358v2) · [PDF](https://arxiv.org/pdf/2604.12358v2) · [Project](https://ptkjw1997.github.io/DSTP-page/)
  检测decode阶段视觉注意力转移，在短暂窗口内恢复先前未激活的视觉token以支持多步推理。

- **[2026-04 · 首挂][HAWK] HAWK: Head Importance-Aware Visual Token Pruning in Multimodal Models** [CVPR 2026 · Main] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhu_HAWK_Head_Importance-Aware_Visual_Token_Pruning_in_Multimodal_Models_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhu_HAWK_Head_Importance-Aware_Visual_Token_Pruning_in_Multimodal_Models_CVPR_2026_paper.pdf)
  将离线head消融的静态权重，与不加RoPE的在线text—vision相关分数相乘，按分数保留视觉token。

- **[2026-03 · 首挂][ForestPrune] ForestPrune: High-ratio Visual Token Compression for Video Multimodal Large Language Models Via Spatial-Temporal Forest Modeling** [CVPR 2026 · Findings] [Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Ju_ForestPrune_High-ratio_Visual_Token_Compression_for_Video_Multimodal_Large_Language_CVPRF_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026F/papers/Ju_ForestPrune_High-ratio_Visual_Token_Compression_for_Video_Multimodal_Large_Language_CVPRF_2026_paper.pdf) · [Code](https://github.com/luminousllsa/ForestPrune)
  对跨帧候选token建语义、位置和时间约束的森林，按树深/根干叶角色启发式删token。

- **[2026-03 · 首挂][Unified ST Compression] Unified Spatiotemporal Token Compression for Video-LLMs at Ultra-Low Retention** [CVPR 2026 · Main] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Du_Unified_Spatiotemporal_Token_Compression_for_Video-LLMs_at_Ultra-Low_Retention_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Du_Unified_Spatiotemporal_Token_Compression_for_Video-LLMs_at_Ultra-Low_Retention_CVPR_2026_paper.pdf)
  跨时空把高attention且低相似token留入主池，残余DPC-KNN聚类回收，再在LLM内按问题attention/相似度合并。

- **[2026-02 · 首挂][Stateful Hybrid] Stateful Token Reduction for Long-Video Hybrid VLMs** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.00198) · [PDF](https://arxiv.org/pdf/2603.00198v2)
  针对Mamba—Attention混合长视频模型，晚期渐进减token并剔除SSM位置衰减对相关性排序的干扰。

- **[2026-02 · 首挂][DUET-VLM] DUET-VLM: Dual stage Unified Efficient Token reduction for VLM Training and Inference** [CVPR 2026 · Main] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Singh_DUET-VLM_Dual_stage_Unified_Efficient_Token_reduction_for_VLM_Training_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Singh_DUET-VLM_Dual_stage_Unified_Efficient_Token_reduction_for_VLM_Training_CVPR_2026_paper.pdf) · [Code](https://github.com/AMD-AGI/DUET-VLM)
  在VisionZip式显著token外，对残余token作小邻域聚合，再用PyramidDrop式层内text引导逐阶段减少视觉序列。

- **[2026-02 · 公开记录][EntropyPrune] EntropyPrune: Matrix Entropy Guided Visual Token Pruning for Multimodal Large Language Models** [EMNLP 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-emnlp.385/) · [PDF](https://aclanthology.org/2026.findings-emnlp.385.pdf) · [Code](https://github.com/YahongWang1/EntropyPrune)
  先以层间矩阵熵下降定位剪枝层，再以token跨头表示的谱熵保留视觉信息较丰富的token。

- **[2026] Scaling the Long Video Understanding of Multimodal Large Language Models via Visual Memory Mechanism** [CVPR 2026 · Main] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Scaling_the_Long_Video_Understanding_of_Multimodal_Large_Language_Models_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_Scaling_the_Long_Video_Understanding_of_Multimodal_Large_Language_Models_CVPR_2026_paper.pdf) · [Code](https://github.com/city1517/FlexMem)
  双上下文/局部KV库迭代压缩并按需召回历史片段。MemIndex用三层、每层五个视觉索引特征拟合编码相关性，快速选择8帧片段。

- **[2025-12 · 首挂][Information Horizon] When Token Pruning is Worse than Random: Understanding Visual Token Information in VLLMs** [CVPR 2026 · Main] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_When_Token_Pruning_is_Worse_than_Random_Understanding_Visual_Token_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_When_Token_Pruning_is_Worse_than_Random_Understanding_Visual_Token_CVPR_2026_paper.pdf) · [Code](https://github.com/YahongWang1/Information-Horizon)
  以单视觉token对首个gold答案token概率的增量作诊断，揭示深层精细选择常接近随机，并组合浅层选择与深层随机剪枝。

- **[2025-10 · 首挂][VTC-Bench] Are We Using the Right Benchmark: An Evaluation Framework for Visual Token Compression Methods** [ACL 2026 · Main] [Paper](https://aclanthology.org/2026.acl-long.195/) · [PDF](https://aclanthology.org/2026.acl-long.195.pdf) · [Code](https://github.com/Chenfei-Liao/VTC-Bench)
  用原图可答但同预算降采样失败的样本构建视觉压缩敏感子集，补充全数据集平均分。

- **[2025-09 · 首挂][ZOO-Prune] ZOO-Prune: Training-Free Token Pruning via Zeroth-Order Gradient Estimation in Vision-Language Models** [CVPR 2026 · Main] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Kim_ZOO-Prune_Training-Free_Token_Pruning_via_Zeroth-Order_Gradient_Estimation_in_Vision-Language_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Kim_ZOO-Prune_Training-Free_Token_Pruning_via_Zeroth-Order_Gradient_Estimation_in_Vision-Language_CVPR_2026_paper.pdf) · [Project](https://aim-skku.github.io/ZOO-Prune)
  用projector局部随机扰动响应而非反向传播估token敏感度，再乘多样性greedy选视觉token。

- **[2025-07 · 首挂][TransPrune] TransPrune: Token Transition Pruning for Efficient Large Vision-Language Model** [CVPR 2026 · Main] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_TransPrune_Token_Transition_Pruning_for_Efficient_Large_Vision-Language_Model_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_TransPrune_Token_Transition_Pruning_for_Efficient_Large_Vision-Language_Model_CVPR_2026_paper.pdf) · [Code](https://github.com/liaolea/TransPrune)
  以视觉token跨模块幅度和方向变化的累积量结合指令attention进行LLM内部渐进剪枝。

- **[2025-07 · 公开记录][STTM] Multi-Granular Spatio-Temporal Token Merging for Training-Free Acceleration of Video LLMs** [ICCV 2025] [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Hyun_Multi-Granular_Spatio-Temporal_Token_Merging_for_Training-Free_Acceleration_of_Video_LLMs_ICCV_2025_paper.html) · [PDF](https://arxiv.org/pdf/2507.07990v1) · [Code](https://github.com/HYUNJS/STTM)
  先用四叉树选择空间粒度，再把跨帧重叠且相似的区域并向早帧，以一次合并减少视频prefill。

- **[2025 · 年份][TEVA] Token-Efficient VLM: High-Resolution Image Understanding via Dynamic Region Proposal** [ICCV 2025 · Main] [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Jiang_Token-Efficient_VLM_High-Resolution_Image_Understanding_via_Dynamic_Region_Proposal_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Jiang_Token-Efficient_VLM_High-Resolution_Image_Understanding_via_Dynamic_Region_Proposal_ICCV_2025_paper.pdf)
  在视觉编码前按query提出并检测相关区域，以固定总patch预算混合低分辨率全局和高分辨率局部。

- **[2024-12 · 公开记录][Dynamic-VLM] Dynamic-VLM: Simple Dynamic Visual Token Compression for VideoLLM** [ICCV 2025] [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_Dynamic-VLM_Simple_Dynamic_Visual_Token_Compression_for_VideoLLM_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Wang_Dynamic-VLM_Simple_Dynamic_Visual_Token_Compression_for_VideoLLM_ICCV_2025_paper.pdf)
  在总视觉预算下调整每帧token数与帧数，并以大规模合成视频QA训练适应可变压缩。

### 草稿与验证解码

- **[2026-12 · 首挂][SpeCo] SpeCo: Unifying Draft Model Training for Speculative Decoding** [arXiv 2026] [Paper](https://arxiv.org/abs/2612.23918) · [PDF](https://arxiv.org/pdf/2612.23918v1) · [Code](https://github.com/verl-project/verl-SpeCo)
  复用强化学习采样结果和策略模型的中间特征，在线更新草稿模型。根据接受长度等指标暂停或恢复训练，减少策略变化带来的草稿失配。

- **[2026-10 · 发表][DART · Decoding] DART: Low-Latency Parallel Drafting with Continuity-Aware Tree Pruning for Speculative Decoding** [EMNLP 2026 · Main] [Paper](https://aclanthology.org/2026.emnlp-main.492/) · [PDF](https://aclanthology.org/2026.emnlp-main.492.pdf)
  用目标多层隐状态和单层mask预测并行产生草稿logits，再以N-gram连贯性裁剪验证树。

- **[2026-10] AgentSpec: Speculative Decoding for Batch Inference of LLM Agents** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.585/) · [PDF](https://aclanthology.org/2026.emnlp-main.585.pdf)
  代理应用传入agent/query身份与语义块界符；服务端用增量PDA跟踪当前块，只从同块同查询历史检索草稿，并按重复模式支持度分配批内推测token，再交目标模型验证。不是改变工具权限的同名规则系统。

- **[2026-09 · 首挂][ALR + IRA] Recovering Off-Policy Supervision for Speculative Decoding** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.38795) · [PDF](https://arxiv.org/pdf/2609.38795v2) · [Code](https://github.com/js-lee-AI/ALR-IRA)
  固定离策略训练语料不重写，利用target短greedy rollout重标草稿slot，并复用rollout中间状态训练次级anchor。

- **[2026-07 · 发表][SPIDE] SPIDE: Serial and Parallel Intertwined Speculative Decoding** [ACL 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-acl.1040/) · [PDF](https://aclanthology.org/2026.findings-acl.1040.pdf)
  以在线置信度预测接受长度，在串行草拟与验证同时继续草拟的并行模式间切换。

- **[2026-01 · 首挂][ConfSpec] ConfSpec: Efficient Step-Level Speculative Reasoning via Confidence-Gated Verification** [ACL 2026 · Main] [Paper](https://aclanthology.org/2026.acl-long.1221/) · [PDF](https://aclanthology.org/2026.acl-long.1221.pdf)
  草稿模型先判断候选与目标步骤的语义等价，高置信直接采纳，低置信升级目标判别。

- **[2025-09 · 首挂][Speculative Verification] Speculative Verification: Exploiting Information Gain for Speculative Decoding** [ACL 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-acl.1809/) · [PDF](https://aclanthology.org/2026.findings-acl.1809.pdf)
  增加小型companion预测草稿接受率，以接受信息与验证耗时剖面动态选择验证长度和批量分配。

- **[2025-07 · 发表][EDD + PCT] Faster Speculative Decoding via Effective Draft Decoder with Pruned Candidate Tree** [ACL 2025 · Main] [Paper](https://aclanthology.org/2025.acl-long.486/) · [PDF](https://aclanthology.org/2025.acl-long.486.pdf) · [Code](https://github.com/boom-R123/Faster_SD)
  单层draft decoder借target hidden作soft prompt，以预计接受收益剪候选树，减少串行验证调用。

- **[2025-05 · 首挂][SpecExtend] SpecExtend: A Drop-in Enhancement for Speculative Decoding of Long Sequences** [ACL 2026 · Findings] [Paper](https://aclanthology.org/2026.findings-acl.2153/) · [PDF](https://aclanthology.org/2026.findings-acl.2153.pdf) · [Code](https://github.com/jycha98/SpecExtend)
  不重训草稿，利用目标注意力跨模型检索重要上下文块，缩小草稿KV并优化长序列验证。

- **[2025-02 · 首挂][LongSpec] LongSpec: Long-Context Lossless Speculative Decoding with Efficient Drafting and Verification** [ACL 2026 · Main] [Paper](https://aclanthology.org/2026.acl-long.83/) · [PDF](https://aclanthology.org/2026.acl-long.83.pdf) · [Code](https://github.com/sail-sg/LongSpec)
  训练常量额外KV的草稿层共享目标缓存，结合位置训练与混合树注意力加速长输入和长推理解码。

## Contributing

欢迎补充论文、作者实现及内容更正，格式见[CONTRIBUTING](CONTRIBUTING.md)。
[![联合设计草稿缓存、位置覆盖与树验证](assets/figures/longspec-fig-02.png)](assets/figures/longspec-fig-02.png)

**联合设计草稿缓存、位置覆盖与树验证。** LongSpec将局部自注意力、对目标模型KV的交叉注意力、Anchor-Offset位置索引与Hybrid Tree Attention组合起来。分别核算草稿缓存、训练位置覆盖和验证开销，可以比较长上下文下的完整解码费用。

图2 · Penghui Yang et al. · [Paper](https://aclanthology.org/2026.acl-long.83/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

