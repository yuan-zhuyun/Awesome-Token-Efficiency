[返回论文目录](../README.md)

[数据发布、变体与协议登记](data-release-access.md)提供逐篇规模/划分/预算和官方参考发布、许可及访问边界。

# 数据、指标与成本口径

本表说明如何阅读本组结果，不对不同论文的绝对分数排序。Match通常检查规范化参考答案是否包含在生成答案中；EM、F1、多任务平均分及模型裁判各有不同含义。

| 工作与证据 | 质量任务 | 效率口径 | 比较时须保留的条件 |
| --- | --- | --- | --- |
| [DAST](https://arxiv.org/html/2502.11493v1#S3) | LongBench三类、MSC、NQ证据位置 | 软token预算/约4×—24×约束 | 约7B模型；表1部分基线引用他文，表3主要控制分配策略 |
| [EHPC](https://proceedings.nips.cc/paper_files/paper/2025/file/e356ed5f27885c79c7cb597bb1107c94-Paper-Conference.pdf#page=8) | LongBench与ZeroSCROLLS任务均值 | 压缩、后续读取和总时间分列 | 表4约2000/3000目标；表5的14354→2048、48GB显存GPU；API服务环境另有影响 |
| [PISCO](https://aclanthology.org/2025.findings-acl.800.pdf#page=5) | 5文档通用QA的Match；域外及多语言另测 | 向量压缩比和读取阶段成本 | 128-token片段→8向量；离线编码、teacher生成和训练另计；表2骨干与输入文档限制不同 |
| [EXIT](https://aclanthology.org/2025.findings-acl.253.pdf#page=7) | NQ/TQA/HQA/2Wiki，EM/F1 | 压缩+读取生成；另列TFLOPs | 8B单A100-80GB，70B四卡；不同表/图的时延设置不能拼接 |
| [ACC-RAG](https://arxiv.org/html/2507.22931v3#S4) | NQ/TriviaQA/WQ/TREC/SQuAD，Match | First Token Inference Time | 原表未明标时间单位，保留表值；不是完整回答时延；累计Match含理想选择器假设 |
| [Soft Compression · New Knowledge](https://arxiv.org/html/2612.00825v1#S3) | 新知识替换、真实更新、新事件和web；gold/top5分列 | 索引细化成本、读取时延与复用次数 | 发布模型用BERGEN，自建模型用Match；PISCO/Mistral质量与Qwen/L40S时间不能混成同一配置 |

## 对照中的三个分母

压缩率的分母可以是文档token、包含问题的全部prompt，或内部缓存条目；token数还受tokenizer影响。质量提升的分母可以是全部题目、双方都成功的子集或至少一次成功的多次采样。速度提升的分母则可能只含prefill、只含decode、压缩+生成，或者整条检索链路。比较前必须分别确定，不能用一个“效率”代替。

## 推荐的报告列

基座/参数量、数据划分、输入/输出长度、检索深度、保留比例、质量指标、batch、硬件、数值精度、内核实现、压缩时间、TTFT、TPOT、完整响应时间、峰值显存、离线训练/索引成本、复用次数。论文没报告的字段保留未知，不能由FLOPs或token数推算填满。

## 推理预算：输出指标与运行阶段

| 工作 | 质量与预算口径 | 运行费用或统计条件 |
| --- | --- | --- |
| [TALE](https://aclanthology.org/2025.findings-acl.1274.pdf#page=6) | 六任务准确率、输出token、论文当时费用分列 | EP估计调用另计；表3说明文字与Average行不同，采用表行 |
| [PACE](https://aclanthology.org/2026.findings-acl.1545.pdf#page=5) | 1.5B/7B，每题16次生成平均Pass@1 | 32×A100训练；主表长度与个别消融行存在差异，不自行统一 |
| [CIB](https://arxiv.org/html/2603.08462v3#S5) | 五数学及三个域外集，32K上限、16生成；部分报告SEM | 8×H100训练，4×H100开销表另列；外部引用基线不当同环境重跑 |
| [MIST](https://arxiv.org/html/2608.31066v3#S4) | 训练保留率0.5—0.9与实际推理压缩率分列 | 正确训练链跨scorer复用；每链双反传计入离线评分 |
| [ConfSFT](https://arxiv.org/html/2609.31619v1#S5) | 每题16次平均准确率，另报pass@8 | AIME2024验证选回合；主文600题与附录695题池/模型用量口径需分列 |
| [Shorthand for Thought](https://arxiv.org/html/2604.26355v7#S5) | 五数学集、5次运行、±2pp等效检验 | 3格等效/11格不确定/1格下降；token区间含估计SD假设 |

## 在线RAG与高batch测时

[OSCAR](https://proceedings.iclr.cc/paper_files/paper/2026/file/064aae662bdd38d031e33596b215d50c-Paper-Conference.pdf#page=5)用128-token问题、10段各128token与32-token答案标准化FLOPs；时间以batch256（24B为32）测量再折算单题成本。FLOPs倍率不能直接等同于batch1时延。压缩和重排共享的收益，需要原系统本来执行对应重排且模型成本相当。

## KV与视觉：预算和计时分母

| 论文 | 预算定义 | 时间测量 | 解释限制 |
| --- | --- | --- | --- |
| TriAttention | 生成后周期性回落到B条KV | 单A100、16K decode、最大batch吞吐 | 不是输出长度压缩，也不是batch1延迟 |
| GraphKV | 每层KV预算；基础打分加图更新 | QMSum解码 | 输出长度、构图与全链路成本未在同一表分解 |
| KVzip | 同一上下文、跨头非均匀KV保留比例 | 每层attention延迟；另列一次评分成本 | 完整评分前向仍有二次attention项 |
| STTM | 近似prefill预算、实际视觉token另报 | 无字幕、1FPS、A100的TTFT | 单视频压缩率3.3—51.2%，不是硬上限 |
| CoViST | Fixed首层数或Pro平均每层数；另加换行 | A800、batch1、FP16、SDPA，含视觉/压缩 | 相同层平均数不等同相同首层输入 |
| EvoComp | 固定K视觉token，裁剪层另列 | GPU与量化手机分开 | 手机context形状1024/256且最大频率，不能外推常规API服务 |

出处及具体质量工作点见[七篇协议对照](kv-visual-comparison.md)。

## 自适应配置、理论风险与动态视觉的新增口径

| 工作 | 质量指标 | 资源/预算定义 | 读法 |
| --- | --- | --- | --- |
| MetaKV | CSR：答对且真实时延与KV内存均不过限 | 单Blackwell、10配置、留出1232题 | CSR变化不同于准确率变化，预测不保证硬SLO |
| KV compression risk | attention MSE理论；LongBench-v2 long多选准确率另列 | 6152可见token，存储桶另计，int4/YaRN131K | 单seed/SE重叠；不证明答案等效或完整2M输入处理 |
| CompressKV | 16任务平均与QA子集分列 | 跨层平均256/1024，固定总KV | 同预算组件消融；校准费用另列 |
| CoverPruner | MME归一化聚合Acc/Rel、任务原分数 | A6000/FP16；ms/token decoder另加ms/example准备 | 不含视觉编码；目标近似保证不是答案保证 |
| DSTP | 五推理/三理解原准确率与相对比 | 初始33.3%、并集期38.1%；保留reserved | 质量4卡、效率单L40S；FLOPs固定1000与实际长度不同 |
| AVTP | 五多图集，OOM数量另报 | FA2/单A100、离线选层、最终名义50% | 主表Latency未明标单位；不同表MIRB数值差异保留 |

详细来源见[KV六篇](kv-cache-comparison.md)与[视觉七篇](visual-token-comparison.md)。

## 输入、首token与完整响应：五种费用口径

| 论文/工作点 | 作者计入的成本 | 可采用结果 | 不能据此推出 |
| --- | --- | --- | --- |
| [LongLLMLingua](https://arxiv.org/html/2310.06839v2) 表2，V10032GB | 压缩+API请求；输出长度可变 | LongBench15.6→6.1秒、约2000token约束 | 任意vLLM/商业服务均2.6×，或固定输出下的纯prefill加速 |
| [IterCOMP](https://arxiv.org/html/2608.13588v1) 表6 | 只计最终QA reader，不含迭代控制器 | reader API成本降75.5%—79.4% | 全流程账单和墙钟均同幅下降 |
| [EffComp](https://arxiv.org/html/2611.02766v1) 附录C.7表11 | 500HQA/batch1、A10040GB、Gemma2-9B；压缩+短答案reader | Jina0.04+0.82=0.86秒，对Raw1.84 | 长生成、并发服务仍下降53.3%，或训练GRPO开销已回收 |
| [LCLM](https://arxiv.org/html/2606.09659v2) §6/Fig4—5 | encoder+prefill到首token；单H200，30warmup后20取最快 | 64k LongHealth5的16×为0.21秒/66.25% | 平均完整响应0.21秒；离线端到端训练免费 |
| [CROP](https://aclanthology.org/2026.aacl-long.45.pdf#page=4) 附录D表8 | 离线文本优化与节约输出token，未计输入成本 | 作者当时价格$2.18 / $0.00006≈36333次query | 当前API报价；跨任务、cache命中或提示变更后同一回本点 |

### 为什么相同删减率可能一快一慢

[Compression in the Wild](https://arxiv.org/html/2604.02985v1) §4.1—4.2分别测原始文本压缩和target框架：单A100/batch1，Mistral7B在HF长输入可见3—4×，vLLM在≤4000输入与≤5×压缩却可能额外变慢。70B/vLLM在16k的TTFT最高约1.4×，短输入0.9—1.0×；商业API没有可靠加速。以上是其特定实现/网络设置，不是所有压缩方法的普遍不可能性。原文结论的范围不应外推到软表征、批量服务或未来内核。

综合判断：端到端净收益来自“省下的读取计算−压缩器/重排/控制器/传输开销”，并受输出长度、缓存命中和并发影响。TTFT改善不等于TPOT改善；取最快、均值、网络方差也应分列。固定质量的真实部署比较还需要相同服务实现、实际目标tokenizer和负载，现有论文没有完成这一统一实验。

### 单向量与活跃位置不是计费token

[Activation Aggregation](https://arxiv.org/html/2607.08399v1)压的是中层激活，原prompt仍需经过部分层；[LCLM](https://arxiv.org/html/2606.09659v2)在线compaction中的3.1×/7.9×指活跃decoder位置，不是显存已分配字节或生成输出删减。[SnapKV](https://arxiv.org/html/2404.14469v2)的8.2×指同batch可处理输入长度，而不是峰值显存实测比；生成KV还会增长。这三类指标分别保留，不能用一个token节省百分比替代。

### 数值质量核查：异常不自动“修正”

[GMSA](https://arxiv.org/html/2505.12215v2)正式PDF表1、Qwen4×的NaturalQA列为EM60.38/F1 58.09，Llama4×为56.87/55.49，均出现通常同一答案评分下EM高于token-F1的反常关系。对原表图像及列名，未获得解释；本页仅采用无该异常的Hotpot/2Wiki结果，不调换列、不给NQ新纪录背书。[CodePromptZip](https://arxiv.org/html/2502.14925v2)表3的0.417字段、[EffComp](https://arxiv.org/html/2611.02766v1)表12 BGE分项/合计差异也保留来源边界。异常不抹去方法研究，但降低依赖对应数值的结论强度。

## 早停与训练压缩：五个评测陷阱

| 易混淆的量 | 论文中的具体区别 | 评测读法 |
| --- | --- | --- |
| 最终答案稳定 / 最终答案正确 | [Decide Early / Explain Later](https://aclanthology.org/2026.findings-emnlp.2412.pdf)按与完整轨迹最终输出一致训练gate；原答案也可错 | 保持率与正确率分列，事后最后变化点不是免费在线信息 |
| 参数免训练 / 完全无离线成本 | [NEAT](https://aclanthology.org/2026.findings-acl.1231.pdf)不更新权重但需20条校准轨迹与神经元归因 | 单次校准、每token监测和换模型重新校准分别计费 |
| 输出短 / 真实更快 | [DTSR](https://aclanthology.org/2026.acl-long.1080.pdf)检查间隔小会重复prefill；DEER同步等待影响对照；NEAT另测同框架延迟 | 全部辅助调用与调度纳入，未报硬件/batch时保留未知 |
| 平均正确率 / best-of或投票正确率 | [Art of Efficient Reasoning](https://aclanthology.org/2026.emnlp-main.819.pdf)Mean@8与Pass@8分列；[ADaPT](https://aclanthology.org/2026.findings-acl.165.pdf)AIME avg@32、其余greedy；[CWSC](https://aclanthology.org/2026.findings-acl.2046.pdf)最终SC多数投票 | 不能把多个尝试或有oracle的Pass@k与一次答案直接排榜 |
| 省多少token / 固定预算是否可完成 | [TokenProbe](https://arxiv.org/pdf/2609.33970v1)open hard8K、API soft2K；[VIG](https://aclanthology.org/2026.findings-emnlp.219.pdf)2B大量触4096上限 | 平均长度接近不保证相同cap；报告截断率、完成率与完成条件下正确率 |

### API强模型比较：soft提示不等于hard上限

[TokenProbe](https://arxiv.org/pdf/2609.33970v1)附录S4.2明确：大部分API行只提示最多思考2048，本地方法允许8192硬生成上限。补充的Gemini-3.1-Pro 8K点可在准确率/token前沿超过本地模型。因此，其低预算表现有研究价值，但不能改写成“同预算普遍击败旗舰”。本地$0.10/M output token亦为作者serving估算，未计输入、空闲利用率、训练与全部硬件折旧，不把150×单价差称实付全流程账单差。

### 回本公式也要检查方向

[VIG](https://aclanthology.org/2026.findings-emnlp.219.pdf)正式附录G：相同500steps训练的GPU小时从35.3到41.3，多付6.0GPUh；统一协议每query约少454输出token，假定batched吞吐1000 output token/s/GPU。按这些假设，N = 6×3600×1000/454 ≈ 47577次，故作者约48K是量纲一致的估计。

进一步的公式核查：保持额外GPU小时和每题节省token不变，N随吞吐量成正比，吞吐翻倍则约需95K次，而非更快回本。原因是更快decode让每题节约的GPU秒更少。原文随后把更快serving描述为缩短回本，与该公式方向不一致；这项核查是本专题根据作者假设的推导，不是新部署实测。它也不是当前GPU/API报价；质量目标、batch利用率和输入成本变化后应重算。

### 合成指标不能遮盖质量约束

[TLDR](https://aclanthology.org/2026.acl-long.1856.pdf)主文称保持System2基线，附录B.2的checkpoint筛选却允许≥0.8×基线验证准确率；A.C.R还把负删减截为0。其Eq9 P.D.R与表中折扣行为有疑点，故优先读原始准确率与长度。[CRISP](https://aclanthology.org/2026.findings-acl.1961.pdf)TE、[Step Pruner](https://aclanthology.org/2026.findings-acl.94.pdf)AES、VIG的AvgEff亦是不同组合函数，不能横向比较数值。已达到更高accuracy/token比也不证明同准确率或同服务时延更优。

### 正式版与早期版本的工作点

[EntropyPrune](https://aclanthology.org/2026.findings-emnlp.385.pdf)正式表1采用192/576token、57.7%少FLOPs、98.8%相对质量；早期摘要68.2%/96.0%不合并。[Step Pruner](https://aclanthology.org/2026.findings-acl.94.pdf)正式版lr1e-6/β0.001，对应arXivv3则0.001/0.01；正式表1/AIME仍有53.3→50.0%质量变化。版本/单位/超参数差异需要保留，而不是先选最漂亮数字再补配置。

## 系统与Agent实验新增的五种分母

| 分母 | 原文例子 | 可作出的判断 | 不能替代什么 |
| --- | --- | --- | --- |
| 完整CPU卸载 / GPU驻留 | [VerKV · §5.4](https://arxiv.org/pdf/2611.11319v1) | 相对offload 1.6×，resident可更快 | 不能统称相对Dense同一速度 |
| target调用次数 | [SPIDE · 表1—2](https://aclanthology.org/2026.findings-acl.1040.pdf) | Cost1.26/1.40×相对SD | 不等于美元/FLOPs/GPU小时 |
| decode / prefill | [Speculative Verification · §7.4](https://aclanthology.org/2026.findings-acl.1809.pdf) | 大batch decode改善、prefill可退步 | 不等于所有输出长度端到端加速 |
| 理论对数/条件分母 | [Efficiency Decomposition · §3](https://arxiv.org/pdf/2602.09805v2) | 完成×条件正确/平均长度精确恒等式 | 不等于每题比值均值或内在思考FLOPs |
| 全部成功率 / 配对资源样本 | [Beyond Token Savings · A.5](https://arxiv.org/pdf/2609.32961v1) | 成功率包含超时；资源图排除超时 | 不把资源曲线当所有尝试的完整预算 |

DART将“轻量”重新落到整机：单层draft forward只1.5ms，但另有约2ms树裁剪；主要3-gram约43.5GB磁盘、100GB运行CPU内存。Bloom与低阶变体保留的是接受长度改善比例，未报告字段不能自行换算为成本或答案质量。ASTC的attention pairs包括辅助压缩calls，仍然不是时延；HiKV的模拟能耗、后布局面积与GPU实测计时分列。[DART · Decoding · 图5/附录B—D](https://aclanthology.org/2026.emnlp-main.492.pdf)；[ASTC · §5—6](https://arxiv.org/pdf/2610.41291v2)；[HiKV · §V](https://arxiv.org/pdf/2607.22389v1)。

### 书目日期与方法版本也影响比较

SPIDE只确认2026-07官方发表月，DART只确认2026-10，未虚构首次提交日。ConfSpec的官方三作者与arXiv两作者不同，SV的正式作者拼法、104组合也与预印本摘要有变化。日期排序对这两项采用最早可核月份，不宣称排除了更早版本；其余首次提交与正式刊会年份分开。HiKV的正式IEEE来源准，但方法阅读使用作者v1稿，模板2015不是发表年。[SPIDE](https://aclanthology.org/2026.findings-acl.1040.pdf)；[DART · Decoding](https://aclanthology.org/2026.emnlp-main.492.pdf)；[ConfSpec官方记录](https://aclanthology.org/2026.acl-long.1221/)；[HiKV IEEE](https://ieeexplore.ieee.org/document/11630672)。

## 样本总体、验证信息与预算单位

| 案例 | 原文具体协议 | 应如何解读 |
| --- | --- | --- |
| [VTC-Bench · §4.1](https://aclanthology.org/2026.acl-long.195.pdf) | 原图可答且同预算降采样失败 | 条件诊断子集，downsample0为定义；不估计完整部署总体 |
| [HAB · §4.2](https://aclanthology.org/2026.findings-acl.1965.pdf) | MATH500筛后233/77/78重新划分 | 主分数来自78测试题；teacher可答性改变样本分布 |
| [CompressAgent · §IV/V](https://arxiv.org/pdf/2608.01056v1) | 九ACC等权、hierarchical bootstrap、重试单列 | 15,525运行不是15,525个独立控制场景；CI与p按九ACC核对 |
| [AnySearch · §4/A.3](https://aclanthology.org/2026.findings-emnlp.1857.pdf) | B为call；token图是输出+返回检索 | 不与完整累计prompt、美元账或其他论文的输出预算直接互换 |

### 保持正确性不能只看“无损”或“内化”标签

CompressAgent OAC35%比GLR高19.11pp，但95%CI[-0.59,40.59]、Holm p.1563，作者并未据此证明通用优势；75%近Full也未做非劣检验。LAPO的Oracle与NoTarget诊断表和主表工作点不同，相关rho不替代正确性。[CompressAgent · 表III](https://arxiv.org/pdf/2608.01056v1)；[LAPO · 表1/4](https://aclanthology.org/2026.findings-emnlp.1797.pdf)。

### 公式、表注和运行开销分列

V-Skip主表γ按保留率、公式/算法部分却写1−γ；该冲突在γ0.5看不出，不能据此给非0.5复现阈值。实际DocVQA ANLS91.6→83.7、4.87→2.71秒是有损工作点。注意力代理没有实测为互信息，局部依赖不等于信息必要。TEVA的低预算文字144与80+81=161不同，按表保留原始量；首发未确认只记出版2025年。[V-Skip · CoT · §3.2—3.4/表1/附录B](https://aclanthology.org/2026.acl-long.887.pdf)；[TEVA · 表4/§4.3](https://openaccess.thecvf.com/content/ICCV2025/papers/Jiang_Token-Efficient_VLM_High-Resolution_Image_Understanding_via_Dynamic_Region_Proposal_ICCV_2025_paper.pdf)。

AttnCompress proxy的成本按API单价估算，即便实际本地运行；不能当已付账单。CondenseVLM表18明确包含相似/选点/重建/prefill/decode，给50输出token的A800全阶段结果；它比不明范围的摘要“几倍”更适合建立服务比较。K-Token Merging的7B显存上升也说明encoder固定开销在小batch可能盖过缓存减少。[AttnCompress · §4.2.3](https://arxiv.org/pdf/2609.08318v1)；[CondenseVLM · 表18](https://aclanthology.org/2026.emnlp-main.771.pdf)；[K-Token Merging · 表4](https://aclanthology.org/2026.emnlp-main.19.pdf)。

## 预算前沿必须允许负结果

| 比较 | 质量 | 成本 | 可成立的结论 |
| --- | --- | --- | --- |
| Foveated learnedK1 vs matched resize | 69.61 vs70.99 | visual20.99% vs19.82%，无墙钟 | learned胜random/fixed，但未胜强全图resize；oracle不是部署方法 |
| IF-Prune vs Full 8B | 高压缩各任务仍有损 | prefill238.5 vs229.1ms，decode47.6 vs55.8ms | decode快、prefill略慢；吞吐19.5 vs16.9需保生成配置 |
| Stateful Hybrid vs Full | trained平均+1.37pp、未训约持平 | E2E5.567→2.125s；LLM4.65→1.14s | 2.62×完整管线与4.1×LLM分列，不能取较大值冒称E2E |
| DynaKV vs Full | Llama47%LB29.73 vs30.44 | KV493.26 vs1024MB；吞吐29.84 vs29.65 | 主要容量收益，当前decode速度近持平 |
| Anchor Approx vs Full-cache | 某些文档QA更强于压缩baseline，PR-en仍大损 | Hotpot179.905 vs138.751s | 比Full-query Anchor快，仍慢完整cache，不称普遍提速 |
| DREAM宽8动态 vs REBASE宽16 | GSM均93.86% | 总FLOPs2.79e15 vs4.49e15 | 此工作点省算，包含reward；不等实测墙钟 |

以上均来自论文指定原设置，表内跨行不能排序。来源：[Foveated Compression · 表1](https://arxiv.org/pdf/2610.07729v2)；[IF-Prune · 表4](https://openaccess.thecvf.com/content/CVPR2026/papers/Sun_IF-Prune_Information-Flow_Guided_Token_Pruning_for_Efficient_Vision-Language_Models_CVPR_2026_paper.pdf)；[Stateful Hybrid · §4.3/表3](https://arxiv.org/pdf/2603.00198v2)；[DynaKV · 表1/5/图4](https://aclanthology.org/2026.emnlp-main.524.pdf)；[AnchorKV · 表1/3](https://aclanthology.org/2026.emnlp-main.2428.pdf)；[DREAM · Dual Phase · 表5](https://aclanthology.org/2026.findings-acl.511.pdf)。

宏平均相对分、sum-score ratio、F1@mIoU和标准accuracy分开。ZOO的95.4%是相对平均保留率，SemGeo的F1@mIoU是多个IoU阈值的F1平均，IF表5七项与表1八项不同，TransPrune的MME只用perception。即使同叫“95%性能”，也不代表相同质量约束。[ZOO-Prune · 表1—3](https://openaccess.thecvf.com/content/CVPR2026/papers/Kim_ZOO-Prune_Training-Free_Token_Pruning_via_Zeroth-Order_Gradient_Estimation_in_Vision-Language_CVPR_2026_paper.pdf)；[SemGeo · §IV-A](https://arxiv.org/pdf/2611.22577v1)；[IF-Prune · 表1/5](https://openaccess.thecvf.com/content/CVPR2026/papers/Sun_IF-Prune_Information-Flow_Guided_Token_Pruning_for_Efficient_Vision-Language_Models_CVPR_2026_paper.pdf)；[TransPrune · 表1](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_TransPrune_Token_Transition_Pruning_for_Efficient_Large_Vision-Language_Model_CVPR_2026_paper.pdf)。

原表矛盾作为不确定性保留：Stateful表1 baseline2.26s与表3/正文4.65s不同，且Qwen50%平均下降与正文“提高”不一致；IF的β递减公式配先弱后强文字、GQA表间差异。这些不确定性限制理论/效率结论，不能通过替作者改数值消失。[Stateful Hybrid · 表1/3/5](https://arxiv.org/pdf/2603.00198v2)；[IF-Prune · §4.6/表1/5](https://openaccess.thecvf.com/content/CVPR2026/papers/Sun_IF-Prune_Information-Flow_Guided_Token_Pruning_for_Efficient_Vision-Language_Models_CVPR_2026_paper.pdf)。

## 同一个“预算”数字可以代表不同分母

| 表述 | 实际操作定义 | 不能直接替代 |
| --- | --- | --- |
| BRIEF-Pro32× | 原始/摘要word数，四集均值 | tokenizer实际长度、句数严格遵从、E2E32× |
| OpticalRAG16 | document softprefix位置数 | query原输入、第一次query LM前向、离线编码/索引 |
| SOC35% | 跨层平均token留存 | 每层/入口都35%、所有阶段FLOPs同比 |
| FastKV60% | 前后层传播token量平均 | 整模型实测FLOPs或墙钟60% |
| LookaheadKV14.5× | draft方法额外eviction overhead / 本额外overhead | 相对完整prefill14.5×加速 |
| RACER cost3.9 | 相对judge生成token消费 | 加上4B embedding后的USD/latency硬cap |
| MADARA约4×calls | 相对特定含评估隔离pipeline的省调用 | 相对普通NF单call减少4× |

来源：[BRIEF-Pro · §4/表5](https://aclanthology.org/2026.findings-acl.696.pdf)；[OpticalRAG · D.8](https://arxiv.org/pdf/2611.13675v2)；[SOC · §3.1](https://arxiv.org/pdf/2611.39519v1)；[FastKV · §5.1](https://aclanthology.org/2026.findings-acl.1610.pdf)；[LookaheadKV · 表3](https://proceedings.iclr.cc/paper_files/paper/2026/file/746222c1871d3fa7a94bdacabc34e26c-Paper-Conference.pdf)；[RACER · §5/B.2](https://github.com/mlresearch/v306/raw/refs/heads/main/assets/zhang26iv/zhang26iv.pdf)；[MADARA · 表1/表18](https://arxiv.org/pdf/2606.25191v1)。

作者自定效率标量有价值，但须保raw质量和预算。Plan-and-Budget的E3=A²/T仍可在o4-MATH准确率下降时提高；OpticalRAG的CAP对低prefix给奖励，因此BAMBOO的61%能在该标量上超过75.5%的RECOMP。前者未设最低质量floor，后者仅要求不低于closedbook且选δ=.05，两者都不是所有应用自然接受的质量约束。另Optical表中closedbook Len0的CAP未按文字S≥S0式放大，基线特例未充分解释。[Plan-and-Budget · §2/表3](https://proceedings.iclr.cc/paper_files/paper/2026/file/ae8d4084f418bb51575c2ca6c658a05b-Paper-Conference.pdf)；[OpticalRAG · §6/表1](https://arxiv.org/pdf/2611.13675v2)。

成本实验还要区分固定输出与自然输出、完整流水线与子阶段。FastKV固定256生成，SOC长生成输出长度会变，Z-token完整时间含压缩但吞吐/显存只记生成阶段，EnComp只量压缩流程，A³只在已存在文档cache条件比较算法。它们各自支持不同结论，不能抽最大倍数排统一榜。[FastKV · §5.3](https://aclanthology.org/2026.findings-acl.1610.pdf)；[SOC · 附录E](https://arxiv.org/pdf/2611.39519v1)；[Z-tokens · 表12](https://arxiv.org/pdf/2603.25340v2)；[EnComp · §4.1](https://aclanthology.org/2026.aacl-long.39.pdf)；[A³ · KV Fusion · §4.3/Limitations](https://aclanthology.org/2026.emnlp-main.113.pdf)。

## 三类容易混淆的“压缩成功”

1. **训练监督压短与部署输出压短。** CoT Compression Conditions单列目标/训练实际/推理实际长度，Long-CoT下三者分离；ARLCP的跨任务平均长度变化也不是按全体题目token加权的总消费变化。[CoT Compression Conditions · 图5](https://aclanthology.org/2026.emnlp-main.1543.pdf)；[ARLCP · 表1](https://proceedings.iclr.cc/paper_files/paper/2026/file/08fe50bf209c57eecf0804f9f9ed639f-Paper-Conference.pdf)。
2. **表示充分与答案指标较高。** Information Horizon诊断依赖gold首token且文本hidden已看图；Linguistic Rules重构QA正确不等逐字重建，摘要的ROUGE/AlignScore/SummaC也可能相反。[Information Horizon · 式2—6](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_When_Token_Pruning_is_Worse_than_Random_Understanding_Visual_Token_CVPR_2026_paper.pdf)；[Linguistic Rules · §3.3](https://aclanthology.org/2026.emnlp-main.511.pdf)；[Reasoning for Summarization · 表3](https://aclanthology.org/2026.findings-acl.859.pdf)。
3. **阶段快与整个请求便宜。** Unified ST的prefill22×、TTFT2.33×与吞吐1.29×各指不同阶段；TRS费用含skill输入但不含完整离线蒸馏摊销；Geo3D没有提供完整几何encoder时延账。[Unified ST Compression · 表6](https://openaccess.thecvf.com/content/CVPR2026/papers/Du_Unified_Spatiotemporal_Token_Compression_for_Video-LLMs_at_Ultra-Low_Retention_CVPR_2026_paper.pdf)；[TRS · 附录F](https://aclanthology.org/2026.acl-industry.154.pdf)；[Geo3DPruner · §4.5](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Geometry-Guided_3D_Visual_Token_Pruning_for_Video-Language_Models_CVPR_2026_paper.pdf)。

同样要区分预算符号：HAWK式中r是保留率而实验ratio常指删减率；DUET报告跨层平均token；Unified ST A%/B%是入口与深层；ForestPrune算法b=保留率但主表compression ratio=删除率。数字相同不保证同一计算量。[HAWK · 式7/表5](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhu_HAWK_Head_Importance-Aware_Visual_Token_Pruning_in_Multimodal_Models_CVPR_2026_paper.pdf)；[DUET-VLM · §4](https://openaccess.thecvf.com/content/CVPR2026/papers/Singh_DUET-VLM_Dual_stage_Unified_Efficient_Token_reduction_for_VLM_Training_CVPR_2026_paper.pdf)；[Unified ST Compression · 表1](https://openaccess.thecvf.com/content/CVPR2026/papers/Du_Unified_Spatiotemporal_Token_Compression_for_Video-LLMs_at_Ultra-Low_Retention_CVPR_2026_paper.pdf)；[ForestPrune · §3/表1](https://openaccess.thecvf.com/content/CVPR2026F/papers/Ju_ForestPrune_High-ratio_Visual_Token_Compression_for_Video_Multimodal_Large_Language_CVPRF_2026_paper.pdf)。

LT在有标签校准后做heldout评估，比直接在测试选择阈值更清楚，但特征免训练不等选择器免训练。摘要评测八集各100而非全测试，固定seed单次也不等不确定性已量化；Linguistic Rules明确将CI跨0叫不确定，不宣称等效。这些协议限定是解读质量—预算曲线的一部分。[LT Signals · 附录C](https://proceedings.iclr.cc/paper_files/paper/2026/file/03e81b3bdb6c0a61093defd319d12203-Paper-Conference.pdf)；[Reasoning for Summarization · 附录A/I](https://aclanthology.org/2026.findings-acl.859.pdf)；[Linguistic Rules · 表21](https://aclanthology.org/2026.emnlp-main.511.pdf)。

## 新增评测口径：覆盖率、真实预算与作用阶段

| 需要同时报告 | 缺少时会误读什么 | 对应正文例子 |
| --- | --- | --- |
| 总体token加权节省、触发coverage、子集节省 | 把少数触发样本收益当全数据收益 | Confidence Leaps GPQA10.6%覆盖/31.5%触发子集 |
| 物理KV总量、保护项、整数预算与GQA | 把同β参数当相同缓存 | EntroKV主式与附录E守恒选项 |
| prefill、decode、总时分列 | 只看decode3.19×漏掉prefill变慢 | LKV 82.40→88.76s prefill |
| 全卡显存、KV字节、系统优化分解 | 把65%总体节省全归淘汰器 | MaskKV68.13→38.12→23.42GB |
| probe/示例输入/所有生成调用/训练评分 | 单trace短却全账更贵 | Leaps概率试答、SAT Pilot与UCoT辅助模型 |
| 模式开关、答案提取通道和错误缺失 | 将相同模型误当相同实际生成协议 | CONCISON附录H thinking/analysis问题 |
| 消息生成与完整交互时间、向量传输字节 | 24×通信当24×整系统或8个token ID | Interlat表3 |

来源：[Confidence Leaps · 表1](https://aclanthology.org/2026.eacl-short.43.pdf)；[EntroKV · 附录E](https://github.com/mlresearch/v306/raw/refs/heads/main/assets/gao26a/gao26a.pdf)；[LKV · 表4](https://aclanthology.org/2026.emnlp-main.1183.pdf)；[MaskKV · 表5](https://aclanthology.org/2026.findings-acl.170.pdf)；[CONCISON · 附录H](https://aclanthology.org/2026.aacl-long.268.pdf)；[Interlat · 表3](https://aclanthology.org/2026.acl-long.1248.pdf)。

准确率和faithfulness也应分别看。HalluKV的ROUGE提高不保证FineSurE幻觉下降；Mistralv.2就是反例。FineSurE由judge提供，不是人工事实真值；CONCISON小next-token JS是局部分布证据，不是语义等效检验。不同指标之间只作机制解释，不混成无损宣称。[HalluKV · 表1](https://aclanthology.org/2026.acl-long.1542.pdf)；[CONCISON · §4](https://aclanthology.org/2026.aacl-long.268.pdf)。

## 三种“保真”与四种费用分母

| 量 | 实际判断对象 | 不足以推出 |
| --- | --- | --- |
| 答案准确率 | 是否命中gold | 可见理由充分、没有猜中或被答案线索诱导 |
| CAVEWOMAN双向NLI | 是否仍蕴含模型原回答 | 原回答事实正确、所有不同表达都语义变坏 |
| KV Faithfulness扰动fidelity | 错误claim插入后答案是否稳定 | 内部因果忠实、原答案本身正确 |
| 重构ROUGE/输出n-gram | 文本重叠与引用 | 每个关键事实可逆、展开是性能提升唯一原因 |

来源：[CAVEWOMAN · §3/附录C/D/H](https://aclanthology.org/2026.emnlp-main.1235.pdf)；[KV Faithfulness · §3/附录B](https://aclanthology.org/2026.findings-emnlp.350.pdf)；[Memory Utilization RL · §6/附录A/H](https://aclanthology.org/2026.acl-long.682.pdf)。

CAVEWOMAN对neutral原回答约50%“正确但不互蕴含”，普通两次生成自身互蕴含也仅45.5%，不能把NLI缺口直接叫事实错误。其L1校准较好，L2/L3 NLI假阴性增大；199个准确率单元用抽200未解析例估计回填，显著性却基于raw逐题提取，统计对象不同。人审与judge约71.9%一致也意味着校准有实质剩余误差。[CAVEWOMAN · 附录C/D](https://aclanthology.org/2026.emnlp-main.1235.pdf)。

费用分母至少分成训练准备、首次构建、warm query增量、完整多轮系统四段。Memory Utilization RL的13.3× TTFT排除encoder，RRK .06s排除文档编码，CacheNotes .13s排除CPT构建，RepoDistill省66%只量最终reader输入。它们各自是有效局部指标，不能混成相同全链路加速排行榜。[Memory Utilization RL · 附录J/K](https://aclanthology.org/2026.acl-long.682.pdf)；[RRK · §4](https://aclanthology.org/2026.emnlp-main.1336.pdf)；[CacheNotes · RQ5](https://aclanthology.org/2026.eacl-long.309.pdf)；[RepoDistill · §4.3](https://aclanthology.org/2026.findings-acl.217.pdf)。

输出长度还应拆think、post-think、全部解码以及soft前缀；每题中位数、均值、跨任务macro平均和全题加权总token不可互换。LC-R1的-1.84%为相对准确变化，不是-1.84个百分点，CoderEval32.1→42.6则是+10.5个百分点。把指标和分母写清比单列最高压缩率更重要。[Post-think Targets · 表2](https://aclanthology.org/2026.findings-acl.734.pdf)；[LC-R1 · 式12—13/表2](https://aclanthology.org/2026.acl-long.146.pdf)；[RepoDistill · 表2](https://aclanthology.org/2026.findings-acl.217.pdf)。
