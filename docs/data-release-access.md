[Papers](../README.md) · [Data and metrics](benchmarks.md)

# 数据发布、变体与实验协议

272项标签覆盖158篇研究，分别标明具名基准、研究切片、任务聚合和自定义协议。标签数不代表独立数据集数或已获取文件数。训练来源与标注、输入输出、规模单位、划分、指标、基线、预算及泛化条件保存在逐篇记录；缺少独立数据版本或许可的字段留空。

[完整结构化登记](../data/release-access.json) · [标签CSV](../data/release-access.csv) · [逐篇协议CSV](../data/study-protocols.csv)

## 计量与比较条件

QA行、文档、视频、时长、帧、任务配置和生成次数分开计量。AIME年度及研究过滤切片、GPQA变体、LongBench版本、NQ全文与DPR检索库分别保留。采样均值准确率与Pass@k、词/字符与模型token、归一化任务均值与混合样本均值分别比较。控制样本ID、检索语料日期、字幕、采样种子、提示模板和完整训练/在线预算；准确率—预算比较需同时给出实际输入、输出、辅助调用和缓存构建开销。来源中没有展开的划分/标注/泄漏字段按其阅读范围标为未指明，不推成已证明无泄漏。

## 官方参考发布与访问

以下参考元数据核对日为2026-12-11；观察到的当前修订不是各论文所用历史快照。原始数据、派生切片、代码和媒体权利分别适用。

### gsm8k

[官方入口](https://huggingface.co/datasets/openai/gsm8k)

数学题→分步解与数值答案。main与socratic配置的API各列7,473训练、1,319测试项，卡片正文把后者标为validation；回答格式不同。题目由承包标注者编写并交叉重解。配置规模相同不表示增加独立题目。

许可：MIT。 公开数据卡；保留main/socratic配置和实际研究切片。

当前参考修订：`740312add88f781978c0658806c59bc2815b9866`; 元数据修改时间：2026-03-23T10:18:13.000Z

### nq

[官方入口](https://huggingface.co/datasets/google-research-datasets/natural_questions)

全文页面参考发布：真实用户查询与Wikipedia文章→长短答案区间或是非标注。default列307,373训练、7,830验证；dev列7,830验证。NQ-open/DPR检索变体另需保留段落库和划分来源。

许可：CC-BY-SA-3.0。 公开参考卡；全文页面规模不代表每个NQ-open或DPR实验。

当前参考修订：`e8103d566bef4154c2c12b17c6095ec5275840cc`; 元数据修改时间：2024-03-11T16:19:34.000Z

### hotpot

[官方入口](https://hotpotqa.github.io/)

多跳问题与Wikipedia上下文→答案及支持事实。distractor提供十段，fullwiki另含检索协议。官方训练/验证/测试入口、答案/支持事实/联合EM与F1分别保留；研究子集按其实际规模。

许可：CC-BY-SA-4.0。 公开发布入口；保留署名与相同方式共享条款。

### ruler

[官方入口](https://github.com/NVIDIA/RULER)

合成长上下文评估含四类、十三种任务配置；样本量、种子、上下文长度和复杂度均可配置。十三任务不等于十三套已获取数据；生成内容及衍生来源条款另核。

许可：Apache-2.0 (repository code only)。 公开代码元数据；代码许可不覆盖所有衍生数据来源。

### longbench

[官方入口](https://huggingface.co/datasets/zai-org/LongBench)

原始LongBench列六类、21任务配置、4,750测试项：14英语、5中文、2代码任务。LongBench-E选十三配置并按0–4k/4–8k/8k+分组。长度字段使用英文词或中文字符。任务F1/ROUGE等指标分别保留。

许可：未指明。 公开卡；观察到的元数据未列具名许可，各组成发布保留各自条款。

当前参考修订：`5e628be450b7e67fb7ae6e201bd6d8f7056f7672`; 元数据修改时间：2024-12-18T08:44:33.000Z

关联入口：[Link 1](https://huggingface.co/datasets/THUDM/LongBench)

### mmlu-pro

[官方入口](https://huggingface.co/datasets/TIGER-Lab/MMLU-Pro)

十四类别多选题，最多十选项；12,032测试、70验证项。卡片记录2026-01-18选项前导空格修正。比较时保留实际评估版本和答案解析器。

许可：MIT (dataset card)。 公开卡；数据MIT与仓库代码条款分列。

当前参考修订：`b189ec765aa7ed75c8acfea42df31fdae71f97be`; 元数据修改时间：2026-05-02T06:26:05.000Z

### math500

[官方入口](https://huggingface.co/datasets/HuggingFaceH4/MATH-500)

参考重打包列500测试行，含题目、解、答案、学科、难度与unique_id；覆盖七学科、1–5难度。该发布、完整MATH与研究过滤MATH500子集的样本定义分别保留。

许可：未指明。 公开卡；观察元数据未列具名许可，不从代码或其他MATH发布推定。

当前参考修订：`6e4ed1a2a79af7d8630a6b768ec859cb5af4d3be`; 元数据修改时间：2025-12-15T11:01:40.000Z

### gpqa

[官方入口](https://huggingface.co/datasets/Idavidrein/gpqa)

研究生级多选参考发布。main、Diamond及未指明研究变体分别保留，此处不补推变体规模。当前元数据标为gated/auto。

许可：CC-BY-4.0。 文件需同意条件并分享账户信息；条件限制公开纯文本或图片样例。本次未接受条件或访问文件。

当前参考修订：`83022cefff930aea54f654c0b282e74b9eeda5c6`; 元数据修改时间：2026-09-21T22:29:06.000Z

### video-mme

[官方入口](https://video-mme.github.io/home_page.html)

900视频、254小时、2,700人工标注多选QA，含六领域、三十细分类型；HF参考列2,700测试行。视频数、时长与QA数是不同单位。字幕/音频及短中长组改变评估条件。

许可：未指明。 公开卡；观察元数据未列具名许可，原始媒体和标注访问条款分列。

当前参考修订：`ead1408f75b618502df9a1d8e0950166bf0a2a0b`; 元数据修改时间：2024-07-04T08:14:20.000Z

关联入口：[Link 1](https://huggingface.co/datasets/lmms-lab/Video-MME) · [Link 2](https://huggingface.co/datasets/lmms-eval/Video-MME)

### longvideobench

[官方入口](https://huggingface.co/datasets/longvideobench/LongVideoBench)

3,763带字幕网络视频、6,678人工标注多选题、十七类别。项目榜单分5,341测试与1,337验证QA。指代推理使用最长一小时的视频语言交错输入。

许可：CC-BY-NC-SA-4.0。 文件需同意条件并分享账户信息；卡片条款不转移所链接视频的权利，频道权利人保留版权。未接受条件或获取媒体。

关联入口：[Link 1](https://longvideobench.github.io/)

### humaneval

[官方入口](https://github.com/openai/human-eval)

函数规范→生成代码并用功能测试评分。Pass@k依赖采样和测试执行。HumanEval Plus或研究改动需保留各自协议，此处不补推任务总数。

许可：MIT (upstream repository)。 公开原始源码及许可；本次未执行生成代码或测试。

## 发布/变体/协议索引

| Label | Kind | Studies | Reference family |
|---|---|---|---|
| 100-video decomposition study | named_dataset_or_benchmark | [SOC](https://arxiv.org/abs/2611.39519) | 源论文协议 |
| 100k-document trace simulation | study_protocol_or_aggregate | [LazyAttention](https://proceedings.mlr.press/v306/xia26f.html) | 源论文协议 |
| 2WikiMultiHopQA | named_dataset_or_benchmark | [EXIT](https://aclanthology.org/2025.findings-acl.253/) · [GMSA](https://aclanthology.org/2026.acl-long.1324/) · [EffComp](https://aclanthology.org/2026.findings-aacl.49/) · [AdaCache](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0c0d84e06a860e20ccd2907bff2b6339-Abstract-Conference.html) · [SARA](https://aclanthology.org/2026.acl-long.661/) · [CORE-RAG](https://proceedings.mlr.press/v306/cui26i.html) · [LazyAttention](https://proceedings.mlr.press/v306/xia26f.html) · [HiPRAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/85255cf8f2d2318cc7cffd0b1bc66625-Abstract-Conference.html) · [AutoSearch](https://aclanthology.org/2026.findings-acl.1399/) | 源论文协议 |
| 2WikiMultiHopQA (200-item study subset) | study_variant_or_case | [BRIEF-Pro](https://aclanthology.org/2026.findings-acl.696/) | 源论文协议 |
| Agent compression shared-run protocol | study_protocol_or_aggregate | [CompressAgent](https://arxiv.org/abs/2608.01056) | 源论文协议 |
| Agent context-compression protocol | study_protocol_or_aggregate | [AttnCompress](https://doi.org/10.1145/3832149) | 源论文协议 |
| AIME (15/5/12-item filtered study sets) | study_variant_or_case | [HAB](https://aclanthology.org/2026.findings-acl.1965/) | 源论文协议 |
| AIME (30-question study set) | study_variant_or_case | [ARLCP](https://proceedings.iclr.cc/paper_files/paper/2026/hash/08fe50bf209c57eecf0804f9f9ed639f-Abstract-Conference.html) | 源论文协议 |
| AIME (year unspecified) | study_variant_or_case | [TLDR](https://aclanthology.org/2026.acl-long.1856/) · [LAPO](https://aclanthology.org/2026.findings-emnlp.1797/) · [RelayCaching](https://proceedings.mlr.press/v306/geng26a.html) | 源论文协议 |
| AIME 2021–2024 study set | study_variant_or_case | [CLSR / LSF](https://proceedings.mlr.press/v306/pei26a.html) | 源论文协议 |
| AIME 2024 | named_dataset_or_benchmark | [Shorthand for Thought](https://arxiv.org/abs/2604.26355v7) · [TriAttention](https://arxiv.org/abs/2604.04921v1) · [NEAT](https://aclanthology.org/2026.findings-acl.1231/) · [ADaPT](https://aclanthology.org/2026.findings-acl.165/) · [Step Pruner](https://aclanthology.org/2026.findings-acl.94/) · [ConfSpec](https://aclanthology.org/2026.acl-long.1221/) · [CoT Compression Conditions](https://aclanthology.org/2026.emnlp-main.1543/) · [SpeCo](https://arxiv.org/abs/2612.23918) | 源论文协议 |
| AIME 2024/2025 combined study set | study_variant_or_case | [CWSC](https://aclanthology.org/2026.findings-acl.2046/) | 源论文协议 |
| AIME 2025 | named_dataset_or_benchmark | [Shorthand for Thought](https://arxiv.org/abs/2604.26355v7) · [ConfSFT](https://arxiv.org/abs/2609.31619v1) · [TriAttention](https://arxiv.org/abs/2604.04921v1) · [Art of Efficient Reasoning](https://aclanthology.org/2026.emnlp-main.819/) · [TokenProbe](https://arxiv.org/abs/2609.33970) · [LT Signals](https://proceedings.iclr.cc/paper_files/paper/2026/hash/03e81b3bdb6c0a61093defd319d12203-Abstract-Conference.html) · [LC-R1](https://aclanthology.org/2026.acl-long.146/) | 源论文协议 |
| ALFWorld | named_dataset_or_benchmark | [Interlat](https://aclanthology.org/2026.acl-long.1248/) | 源论文协议 |
| AMC (40-question study set) | study_variant_or_case | [ARLCP](https://proceedings.iclr.cc/paper_files/paper/2026/hash/08fe50bf209c57eecf0804f9f9ed639f-Abstract-Conference.html) | 源论文协议 |
| AMC (year unspecified) | study_variant_or_case | [Art of Efficient Reasoning](https://aclanthology.org/2026.emnlp-main.819/) · [TLDR](https://aclanthology.org/2026.acl-long.1856/) · [TokenProbe](https://arxiv.org/abs/2609.33970) · [LAPO](https://aclanthology.org/2026.findings-emnlp.1797/) | 源论文协议 |
| AMC 2023 | named_dataset_or_benchmark | [CRISP](https://aclanthology.org/2026.findings-acl.1961/) · [NEAT](https://aclanthology.org/2026.findings-acl.1231/) · [ConfSpec](https://aclanthology.org/2026.acl-long.1221/) · [CoT Compression Conditions](https://aclanthology.org/2026.emnlp-main.1543/) | 源论文协议 |
| APIGen (target/auxiliary-tool study splits) | study_variant_or_case | [TokMem](https://iclr.cc/virtual/2026/poster/10009482) | 源论文协议 |
| AppWorld | named_dataset_or_benchmark | [ASTC](https://arxiv.org/abs/2610.41291) | 源论文协议 |
| AppWorld test-normal | named_dataset_or_benchmark | [ACON](https://proceedings.mlr.press/v306/kang26b.html) | 源论文协议 |
| ARC | named_dataset_or_benchmark | [ADaPT](https://aclanthology.org/2026.findings-acl.165/) | 源论文协议 |
| ARC (308-prompt study subset) | study_variant_or_case | [MetaKV](https://arxiv.org/abs/2609.07966v1) | 源论文协议 |
| ARC-Easy | named_dataset_or_benchmark | [Activation Aggregation](https://arxiv.org/abs/2607.08399) | 源论文协议 |
| Arxiv-March23 | named_dataset_or_benchmark | [LLMLingua](https://aclanthology.org/2023.emnlp-main.825/) | 源论文协议 |
| ASQA | named_dataset_or_benchmark | [PISCO](https://aclanthology.org/2025.findings-acl.800/) · [ConvX](https://aclanthology.org/2026.findings-acl.1823/) | 源论文协议 |
| Bamboogle | named_dataset_or_benchmark | [HiPRAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/85255cf8f2d2318cc7cffd0b1bc66625-Abstract-Conference.html) · [AutoSearch](https://aclanthology.org/2026.findings-acl.1399/) | 源论文协议 |
| BBH | named_dataset_or_benchmark | [MIST](https://arxiv.org/abs/2608.31066v3) · [LLMLingua](https://aclanthology.org/2023.emnlp-main.825/) · [LLMLingua-2](https://aclanthology.org/2024.findings-acl.57/) | 源论文协议 |
| BBH Object Counting | named_dataset_or_benchmark | [CROP](https://aclanthology.org/2026.aacl-long.45/) | 源论文协议 |
| BLINK | named_dataset_or_benchmark | [L²-VMAS](https://proceedings.mlr.press/v306/yu26bf.html) | 源论文协议 |
| BM25/no-reranking robustness protocol | study_protocol_or_aggregate | [OSCAR](https://proceedings.iclr.cc/paper_files/paper/2026/hash/064aae662bdd38d031e33596b215d50c-Abstract-Conference.html) | 源论文协议 |
| Budgeted search study protocol | study_protocol_or_aggregate | [AnySearch](https://aclanthology.org/2026.findings-emnlp.1857/) | 源论文协议 |
| Cache-reconstruction task protocol | study_protocol_or_aggregate | [ContrastKV](https://aclanthology.org/2026.acl-long.417/) | 源论文协议 |
| Chunk-probe enumerated-option protocol | study_protocol_or_aggregate | [Confidence Leaps](https://aclanthology.org/2026.eacl-short.43/) | 源论文协议 |
| Code-context compression protocol | study_protocol_or_aggregate | [CodePromptZip](https://aclanthology.org/2026.findings-acl.1384/) | 源论文协议 |
| CoderEval | named_dataset_or_benchmark | [RepoDistill](https://aclanthology.org/2026.findings-acl.217/) | 源论文协议 |
| Conflicts (approximately 1k study subset) | study_variant_or_case | [MADARA](https://arxiv.org/abs/2606.25191) | 源论文协议 |
| Cross-head cache-accounting protocol | study_protocol_or_aggregate | [EntroKV](https://proceedings.mlr.press/v306/gao26a.html) | 源论文协议 |
| CSQA | named_dataset_or_benchmark | [ADaPT](https://aclanthology.org/2026.findings-acl.165/) | 源论文协议 |
| CVBench | named_dataset_or_benchmark | [ToolGate](https://aclanthology.org/2026.emnlp-main.384/) | 源论文协议 |
| DeepResearch | named_dataset_or_benchmark | [AgentSpec (Decoding)](https://aclanthology.org/2026.emnlp-main.585/) | 源论文协议 |
| Diffusion cache refresh/correction protocol | study_protocol_or_aggregate | [MaskKV](https://aclanthology.org/2026.findings-acl.170/) | 源论文协议 |
| DocVQA | named_dataset_or_benchmark | [V-Skip · CoT](https://aclanthology.org/2026.acl-long.887/) | 源论文协议 |
| EgoSchema | named_dataset_or_benchmark | [Dynamic-VLM](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_Dynamic-VLM_Simple_Dynamic_Visual_Token_Compression_for_VideoLLM_ICCV_2025_paper.html) · [VidLaDA / MARS](https://proceedings.mlr.press/v306/he26c.html) | 源论文协议 |
| EgoSchema dev | named_dataset_or_benchmark | [HERMES](https://aclanthology.org/2026.acl-long.381/) | 源论文协议 |
| Eight answer-containing QA study sets | study_variant_or_case | [Memory Utilization RL](https://aclanthology.org/2026.acl-long.682/) | 源论文协议 |
| Eight general visual study tasks | study_variant_or_case | [TEVA](https://openaccess.thecvf.com/content/ICCV2025/html/Jiang_Token-Efficient_VLM_High-Resolution_Image_Understanding_via_Dynamic_Region_Proposal_ICCV_2025_paper.html) | 源论文协议 |
| Eight objective QA study sets | study_variant_or_case | [ASTC](https://arxiv.org/abs/2610.41291) · [ACON](https://proceedings.mlr.press/v306/kang26b.html) | 源论文协议 |
| Eight single-image study aggregate | study_protocol_or_aggregate | [IF-Prune](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_IF-Prune_Information-Flow_Guided_Token_Pruning_for_Efficient_Vision-Language_Models_CVPR_2026_paper.html) | 源论文协议 |
| Eight-draw reasoning study aggregate | study_protocol_or_aggregate | [LC-R1](https://aclanthology.org/2026.acl-long.146/) | 源论文协议 |
| Eight-image/two-video study aggregate | study_protocol_or_aggregate | [TransPrune](https://openaccess.thecvf.com/content/CVPR2026/html/Li_TransPrune_Token_Transition_Pruning_for_Efficient_Large_Vision-Language_Model_CVPR_2026_paper.html) | 源论文协议 |
| EMI timing subset | study_protocol_or_aggregate | [EHPC](https://arxiv.org/abs/2501.12959) | 源论文协议 |
| Enterprise 49-document/245-question study | named_dataset_or_benchmark | [CacheNotes](https://aclanthology.org/2026.eacl-long.309/) | 源论文协议 |
| External 120-question test | named_dataset_or_benchmark | [TRS](https://aclanthology.org/2026.acl-industry.154/) | 源论文协议 |
| FEVER (approximately 1k study subset) | study_variant_or_case | [MADARA](https://arxiv.org/abs/2606.25191) | 源论文协议 |
| Five math/science study aggregate | study_protocol_or_aggregate | [DTSR](https://aclanthology.org/2026.acl-long.1080/) | 源论文协议 |
| Five multi-image study aggregate | study_protocol_or_aggregate | [AVTP](https://aclanthology.org/2026.findings-emnlp.122/) | 源论文协议 |
| Five short-task study aggregate | study_protocol_or_aggregate | [DynaKV](https://aclanthology.org/2026.emnlp-main.524/) | 源论文协议 |
| Five-math study aggregate | study_protocol_or_aggregate | [PACE](https://aclanthology.org/2026.findings-acl.1545/) · [CIB](https://arxiv.org/abs/2603.08462v3) | 源论文协议 |
| Five-QA study aggregate | study_protocol_or_aggregate | [EnComp](https://aclanthology.org/2026.aacl-long.39/) | 源论文协议 |
| Five-reasoning/three-understanding study aggregate | study_protocol_or_aggregate | [DSTP](https://arxiv.org/abs/2604.12358v2) | 源论文协议 |
| Five-set reasoning study aggregate | study_protocol_or_aggregate | [SAT](https://aclanthology.org/2026.acl-long.2009/) | 源论文协议 |
| Five-video-task study aggregate | study_protocol_or_aggregate | [Unified ST Compression](https://openaccess.thecvf.com/content/CVPR2026/html/Du_Unified_Spatiotemporal_Token_Compression_for_Video-LLMs_at_Ultra-Low_Retention_CVPR_2026_paper.html) | 源论文协议 |
| Fixed-visible-context multi-agent study protocol | study_protocol_or_aggregate | [TB-MAD / Read or Think](https://arxiv.org/abs/2610.23246) | 源论文协议 |
| Four OOD study groups | study_variant_or_case | [TokenProbe](https://arxiv.org/abs/2609.33970) | 源论文协议 |
| Four/five-video-task study aggregates | study_protocol_or_aggregate | [ForestPrune](https://openaccess.thecvf.com/content/CVPR2026F/html/Ju_ForestPrune_High-ratio_Visual_Token_Compression_for_Video_Multimodal_Large_Language_CVPRF_2026_paper.html) | 源论文协议 |
| Four/five/six-task visual study aggregates | study_protocol_or_aggregate | [DUET-VLM](https://openaccess.thecvf.com/content/CVPR2026/html/Singh_DUET-VLM_Dual_stage_Unified_Efficient_Token_reduction_for_VLM_Training_CVPR_2026_paper.html) | 源论文协议 |
| Fresh (914-item study set) | study_variant_or_case | [Soft Compression · New Knowledge](https://arxiv.org/abs/2612.00825) | 源论文协议 |
| GAIA/OpenHands | named_dataset_or_benchmark | [AgentSpec (Decoding)](https://aclanthology.org/2026.emnlp-main.585/) | 源论文协议 |
| General/OCR/grounding/video study aggregate | study_protocol_or_aggregate | [CondenseVLM](https://aclanthology.org/2026.emnlp-main.771/) | 源论文协议 |
| Geometric box-generation protocol | study_protocol_or_aggregate | [SemGeo](https://arxiv.org/abs/2611.22577) | 源论文协议 |
| Geometry-enhanced visual study protocol | study_protocol_or_aggregate | [Geo3DPruner](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Geometry-Guided_3D_Visual_Token_Pruning_for_Video-Language_Models_CVPR_2026_paper.html) | 源论文协议 |
| GovReport | named_dataset_or_benchmark | [HalluKV](https://aclanthology.org/2026.acl-long.1542/) | 源论文协议 |
| GPQA (variant unspecified) | study_variant_or_case | [CIB](https://arxiv.org/abs/2603.08462v3) · [ConfSpec](https://aclanthology.org/2026.acl-long.1221/) · [CoT Compression Conditions](https://aclanthology.org/2026.emnlp-main.1543/) | gpqa |
| GPQA Diamond | named_dataset_or_benchmark | [PACE](https://aclanthology.org/2026.findings-acl.1545/) · [ConfSFT](https://arxiv.org/abs/2609.31619v1) · [NEAT](https://aclanthology.org/2026.findings-acl.1231/) · [Step Pruner](https://aclanthology.org/2026.findings-acl.94/) · [LT Signals](https://proceedings.iclr.cc/paper_files/paper/2026/hash/03e81b3bdb6c0a61093defd319d12203-Abstract-Conference.html) | gpqa |
| GPQA main | named_dataset_or_benchmark | [CLSR / LSF](https://proceedings.mlr.press/v306/pei26a.html) | gpqa |
| GQA (table-specific study results) | study_variant_or_case | [IF-Prune](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_IF-Prune_Information-Flow_Guided_Token_Pruning_for_Efficient_Vision-Language_Models_CVPR_2026_paper.html) | 源论文协议 |
| Greedy/stochastic tree-decoding protocols | study_protocol_or_aggregate | [EDD + PCT](https://aclanthology.org/2025.acl-long.486/) | 源论文协议 |
| GSM8K | named_dataset_or_benchmark | [TALE](https://aclanthology.org/2025.findings-acl.1274/) · [MIST](https://arxiv.org/abs/2608.31066v3) · [ConfSFT](https://arxiv.org/abs/2609.31619v1) · [KVzip](https://arxiv.org/abs/2505.23416v2) · [LLMLingua](https://aclanthology.org/2023.emnlp-main.825/) · [LLMLingua-2](https://aclanthology.org/2024.findings-acl.57/) · [CROP](https://aclanthology.org/2026.aacl-long.45/) · [CRISP](https://aclanthology.org/2026.findings-acl.1961/) · [TLDR](https://aclanthology.org/2026.acl-long.1856/) · [ADaPT](https://aclanthology.org/2026.findings-acl.165/) · [Step Pruner](https://aclanthology.org/2026.findings-acl.94/) · [SPIDE](https://aclanthology.org/2026.findings-acl.1040/) · [DREAM · Dual Phase](https://aclanthology.org/2026.findings-acl.511/) · [CoT Compression Conditions](https://aclanthology.org/2026.emnlp-main.1543/) · [ARLCP](https://proceedings.iclr.cc/paper_files/paper/2026/hash/08fe50bf209c57eecf0804f9f9ed639f-Abstract-Conference.html) · [CLSR / LSF](https://proceedings.mlr.press/v306/pei26a.html) · [RelayCaching](https://proceedings.mlr.press/v306/geng26a.html) | gsm8k |
| GSM8K (308-prompt study subset) | study_variant_or_case | [MetaKV](https://arxiv.org/abs/2609.07966v1) | gsm8k |
| GSM8K (filtered/full study sets) | study_variant_or_case | [HAB](https://aclanthology.org/2026.findings-acl.1965/) | gsm8k |
| GSM8K-Zero (answer-in-prompt diagnostic) | study_protocol_or_aggregate | [TALE](https://aclanthology.org/2025.findings-acl.1274/) | gsm8k |
| HellaSwag (308-prompt study subset) | study_variant_or_case | [MetaKV](https://arxiv.org/abs/2609.07966v1) | 源论文协议 |
| HELMET HotpotQA | named_dataset_or_benchmark | [LDAR](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c7201deff8d507a8fe2e86d34094e154-Abstract-Conference.html) | hotpot |
| HELMET Natural Questions | named_dataset_or_benchmark | [LDAR](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c7201deff8d507a8fe2e86d34094e154-Abstract-Conference.html) | nq |
| HotpotQA | named_dataset_or_benchmark | [PISCO](https://aclanthology.org/2025.findings-acl.800/) · [EXIT](https://aclanthology.org/2025.findings-acl.253/) · [GMSA](https://aclanthology.org/2026.acl-long.1324/) · [CROP](https://aclanthology.org/2026.aacl-long.45/) · [EffComp](https://aclanthology.org/2026.findings-aacl.49/) · [AdaCache](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0c0d84e06a860e20ccd2907bff2b6339-Abstract-Conference.html) · [SARA](https://aclanthology.org/2026.acl-long.661/) · [CORE-RAG](https://proceedings.mlr.press/v306/cui26i.html) · [LazyAttention](https://proceedings.mlr.press/v306/xia26f.html) · [HiPRAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/85255cf8f2d2318cc7cffd0b1bc66625-Abstract-Conference.html) · [AutoSearch](https://aclanthology.org/2026.findings-acl.1399/) · [CLSR / LSF](https://proceedings.mlr.press/v306/pei26a.html) · [ConvX](https://aclanthology.org/2026.findings-acl.1823/) | hotpot |
| HotpotQA (200-item study subset) | study_variant_or_case | [BRIEF-Pro](https://aclanthology.org/2026.findings-acl.696/) | hotpot |
| HRBench 4k | named_dataset_or_benchmark | [ToolGate](https://aclanthology.org/2026.emnlp-main.384/) | 源论文协议 |
| HRBench 8k | named_dataset_or_benchmark | [ToolGate](https://aclanthology.org/2026.emnlp-main.384/) | 源论文协议 |
| HumanEval | named_dataset_or_benchmark | [ConfSFT](https://arxiv.org/abs/2609.31619v1) · [SPIDE](https://aclanthology.org/2026.findings-acl.1040/) · [ConfSpec](https://aclanthology.org/2026.acl-long.1221/) · [DART · Decoding](https://aclanthology.org/2026.emnlp-main.492/) · [RelayCaching](https://proceedings.mlr.press/v306/geng26a.html) | humaneval |
| IFEval | named_dataset_or_benchmark | [PACE](https://aclanthology.org/2026.findings-acl.1545/) | 源论文协议 |
| InfiniteBench | named_dataset_or_benchmark | [HalluKV](https://aclanthology.org/2026.acl-long.1542/) | 源论文协议 |
| JudgeBench | named_dataset_or_benchmark | [RACER](https://proceedings.mlr.press/v306/zhang26iv.html) | 源论文协议 |
| LaRA (location/reasoning/comparison protocols) | study_protocol_or_aggregate | [LDAR](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c7201deff8d507a8fe2e86d34094e154-Abstract-Conference.html) | 源论文协议 |
| LaRA unanswerable transfer | named_dataset_or_benchmark | [LDAR](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c7201deff8d507a8fe2e86d34094e154-Abstract-Conference.html) | 源论文协议 |
| Latent-message generation timing protocol | study_protocol_or_aggregate | [Interlat](https://aclanthology.org/2026.acl-long.1248/) | 源论文协议 |
| LiveCodeBench (version unspecified) | study_variant_or_case | [CIB](https://arxiv.org/abs/2603.08462v3) · [ConfSFT](https://arxiv.org/abs/2609.31619v1) · [Art of Efficient Reasoning](https://aclanthology.org/2026.emnlp-main.819/) · [DTSR](https://aclanthology.org/2026.acl-long.1080/) · [DART · Decoding](https://aclanthology.org/2026.emnlp-main.492/) · [LC-R1](https://aclanthology.org/2026.acl-long.146/) | 源论文协议 |
| LiveCodeBench v6 | named_dataset_or_benchmark | [PACE](https://aclanthology.org/2026.findings-acl.1545/) | 源论文协议 |
| LOFT (five-task study subset) | study_variant_or_case | [VerKV](https://arxiv.org/abs/2611.11319) | 源论文协议 |
| LogiQA | named_dataset_or_benchmark | [CROP](https://aclanthology.org/2026.aacl-long.45/) | 源论文协议 |
| Long-context middle-truncation protocol | study_protocol_or_aggregate | [KV compression risk](https://arxiv.org/abs/2607.01520v2) | 源论文协议 |
| Long-context speculative decoding protocol | study_protocol_or_aggregate | [SpecExtend](https://aclanthology.org/2026.findings-acl.2153/) | 源论文协议 |
| LongBench | named_dataset_or_benchmark | [DAST](https://arxiv.org/abs/2502.11493) · [EHPC](https://arxiv.org/abs/2501.12959) · [GraphKV](https://aclanthology.org/2025.emnlp-main.1112/) · [LongLLMLingua](https://aclanthology.org/2024.acl-long.91/) · [LLMLingua-2](https://aclanthology.org/2024.findings-acl.57/) · [SnapKV](https://proceedings.neurips.cc/paper_files/paper/2024/hash/28ab418242603e0f7323e54185d19bde-Abstract-Conference.html) · [EffComp](https://aclanthology.org/2026.findings-aacl.49/) · [LCLM](https://arxiv.org/abs/2606.09659) · [CORE-RAG](https://proceedings.mlr.press/v306/cui26i.html) · [ProphetKV](https://proceedings.mlr.press/v306/wang26y.html) | longbench |
| LongBench (11-metric study aggregate) | study_protocol_or_aggregate | [A³ · KV Fusion](https://aclanthology.org/2026.emnlp-main.113/) | longbench |
| LongBench (15-task study aggregate) | study_protocol_or_aggregate | [ConsistKV](https://aclanthology.org/2026.findings-emnlp.1793/) | longbench |
| LongBench (16 English-task study aggregate) | study_protocol_or_aggregate | [LookaheadKV](https://proceedings.iclr.cc/paper_files/paper/2026/hash/746222c1871d3fa7a94bdacabc34e26c-Abstract-Conference.html) | longbench |
| LongBench (16-task study aggregate) | study_protocol_or_aggregate | [CompressKV](https://arxiv.org/abs/2606.24467v1) · [DynaKV](https://aclanthology.org/2026.emnlp-main.524/) · [AnchorKV](https://aclanthology.org/2026.emnlp-main.2428/) · [REAL](https://aclanthology.org/2026.acl-long.1811/) · [FastKV](https://aclanthology.org/2026.findings-acl.1610/) · [CacheNotes](https://aclanthology.org/2026.eacl-long.309/) | longbench |
| LongBench (five long-output subtasks) | study_variant_or_case | [LongSpec](https://aclanthology.org/2026.acl-long.83/) | longbench |
| LongBench (single-context timing study) | study_protocol_or_aggregate | [Compression in the Wild](https://arxiv.org/abs/2604.02985) | longbench |
| LongBench v2 (254-item below-100k study subset) | study_variant_or_case | [Memory Utilization RL](https://aclanthology.org/2026.acl-long.682/) | 源论文协议 |
| LongBench v2 (selected study tasks) | study_variant_or_case | [REAL](https://aclanthology.org/2026.acl-long.1811/) | 源论文协议 |
| LongCodeU | named_dataset_or_benchmark | [RepoDistill](https://aclanthology.org/2026.findings-acl.217/) | 源论文协议 |
| LongHealth | named_dataset_or_benchmark | [LCLM](https://arxiv.org/abs/2606.09659) | 源论文协议 |
| LongProc | named_dataset_or_benchmark | [LookaheadKV](https://proceedings.iclr.cc/paper_files/paper/2026/hash/746222c1871d3fa7a94bdacabc34e26c-Abstract-Conference.html) | 源论文协议 |
| LongSeal (254-context study set) | study_variant_or_case | [BRIEF-Pro](https://aclanthology.org/2026.findings-acl.696/) | 源论文协议 |
| LongVideoBench | named_dataset_or_benchmark | [Stateful Hybrid](https://arxiv.org/abs/2603.00198) · [MemoryCard](https://aclanthology.org/2026.emnlp-main.553/) · [EAKV](https://proceedings.mlr.press/v306/hu26ab.html) · [VidLaDA / MARS](https://proceedings.mlr.press/v306/he26c.html) · [FlexMem](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Scaling_the_Long_Video_Understanding_of_Multimodal_Large_Language_Models_CVPR_2026_paper.html) | longvideobench |
| LVBench | named_dataset_or_benchmark | [Stateful Hybrid](https://arxiv.org/abs/2603.00198) · [EAKV](https://proceedings.mlr.press/v306/hu26ab.html) · [L²-VMAS](https://proceedings.mlr.press/v306/yu26bf.html) · [VidLaDA / MARS](https://proceedings.mlr.press/v306/he26c.html) · [FlexMem](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Scaling_the_Long_Video_Understanding_of_Multimodal_Large_Language_Models_CVPR_2026_paper.html) | 源论文协议 |
| M3-Bench robot | named_dataset_or_benchmark | [StreamMeCo](https://aclanthology.org/2026.findings-acl.647/) | 源论文协议 |
| M3-Bench web | named_dataset_or_benchmark | [StreamMeCo](https://aclanthology.org/2026.findings-acl.647/) | 源论文协议 |
| MATH | named_dataset_or_benchmark | [CROP](https://aclanthology.org/2026.aacl-long.45/) · [TLDR](https://aclanthology.org/2026.acl-long.1856/) · [LAPO](https://aclanthology.org/2026.findings-emnlp.1797/) | 源论文协议 |
| Math/GPQA study aggregate | study_protocol_or_aggregate | [STACK](https://aclanthology.org/2026.findings-acl.1128/) | 源论文协议 |
| MATH500 | named_dataset_or_benchmark | [Shorthand for Thought](https://arxiv.org/abs/2604.26355v7) · [MIST](https://arxiv.org/abs/2608.31066v3) · [TriAttention](https://arxiv.org/abs/2604.04921v1) · [CWSC](https://aclanthology.org/2026.findings-acl.2046/) · [Art of Efficient Reasoning](https://aclanthology.org/2026.emnlp-main.819/) · [CRISP](https://aclanthology.org/2026.findings-acl.1961/) · [NEAT](https://aclanthology.org/2026.findings-acl.1231/) · [ADaPT](https://aclanthology.org/2026.findings-acl.165/) · [Step Pruner](https://aclanthology.org/2026.findings-acl.94/) · [TokenProbe](https://arxiv.org/abs/2609.33970) · [ConfSpec](https://aclanthology.org/2026.acl-long.1221/) · [DART · Decoding](https://aclanthology.org/2026.emnlp-main.492/) · [DREAM · Dual Phase](https://aclanthology.org/2026.findings-acl.511/) · [Plan-and-Budget](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae8d4084f418bb51575c2ca6c658a05b-Abstract-Conference.html) · [CoT Compression Conditions](https://aclanthology.org/2026.emnlp-main.1543/) · [ARLCP](https://proceedings.iclr.cc/paper_files/paper/2026/hash/08fe50bf209c57eecf0804f9f9ed639f-Abstract-Conference.html) · [CLSR / LSF](https://proceedings.mlr.press/v306/pei26a.html) | math500 |
| MATH500 (filtered/full study sets) | study_variant_or_case | [HAB](https://aclanthology.org/2026.findings-acl.1965/) | math500 |
| MathBench | named_dataset_or_benchmark | [TALE](https://aclanthology.org/2025.findings-acl.1274/) | 源论文协议 |
| Medusa combination protocol | study_protocol_or_aggregate | [SnapKV](https://proceedings.neurips.cc/paper_files/paper/2024/hash/28ab418242603e0f7323e54185d19bde-Abstract-Conference.html) | 源论文协议 |
| MeetingBank | named_dataset_or_benchmark | [LLMLingua-2](https://aclanthology.org/2024.findings-acl.57/) | 源论文协议 |
| Minerva | named_dataset_or_benchmark | [Shorthand for Thought](https://arxiv.org/abs/2604.26355v7) · [Art of Efficient Reasoning](https://aclanthology.org/2026.emnlp-main.819/) · [TLDR](https://aclanthology.org/2026.acl-long.1856/) | 源论文协议 |
| Misleading-claim adoption/stability protocol | study_protocol_or_aggregate | [KV Faithfulness](https://aclanthology.org/2026.findings-emnlp.350/) | 源论文协议 |
| MLVU | named_dataset_or_benchmark | [Dynamic-VLM](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_Dynamic-VLM_Simple_Dynamic_Visual_Token_Compression_for_VideoLLM_ICCV_2025_paper.html) · [MemoryCard](https://aclanthology.org/2026.emnlp-main.553/) · [EAKV](https://proceedings.mlr.press/v306/hu26ab.html) · [VidLaDA / MARS](https://proceedings.mlr.press/v306/he26c.html) · [FlexMem](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Scaling_the_Long_Video_Understanding_of_Multimodal_Large_Language_Models_CVPR_2026_paper.html) | 源论文协议 |
| MMBench | named_dataset_or_benchmark | [L²-VMAS](https://proceedings.mlr.press/v306/yu26bf.html) | 源论文协议 |
| MME (28-normalized aggregate) | study_protocol_or_aggregate | [Foveated Compression](https://arxiv.org/abs/2610.07729) | 源论文协议 |
| MME (normalized aggregate) | study_protocol_or_aggregate | [CoverPruner](https://aclanthology.org/2026.emnlp-main.349/) | 源论文协议 |
| MME perception | named_dataset_or_benchmark | [TransPrune](https://openaccess.thecvf.com/content/CVPR2026/html/Li_TransPrune_Token_Transition_Pruning_for_Efficient_Large_Vision-Language_Model_CVPR_2026_paper.html) | 源论文协议 |
| MME-RealWorld | named_dataset_or_benchmark | [TEVA](https://openaccess.thecvf.com/content/ICCV2025/html/Jiang_Token-Efficient_VLM_High-Resolution_Image_Understanding_via_Dynamic_Region_Proposal_ICCV_2025_paper.html) | 源论文协议 |
| MME-RealWorld-Lite | named_dataset_or_benchmark | [ToolGate](https://aclanthology.org/2026.emnlp-main.384/) | 源论文协议 |
| MMLU | named_dataset_or_benchmark | [AdaCache](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0c0d84e06a860e20ccd2907bff2b6339-Abstract-Conference.html) · [RelayCaching](https://proceedings.mlr.press/v306/geng26a.html) | 源论文协议 |
| MMLU-Pro | named_dataset_or_benchmark | [CIB](https://arxiv.org/abs/2603.08462v3) · [MIST](https://arxiv.org/abs/2608.31066v3) · [Decide Early / Explain Later](https://aclanthology.org/2026.findings-emnlp.2412/) · [ADaPT](https://aclanthology.org/2026.findings-acl.165/) · [CoT Compression Conditions](https://aclanthology.org/2026.emnlp-main.1543/) · [AdaCache](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0c0d84e06a860e20ccd2907bff2b6339-Abstract-Conference.html) · [CLSR / LSF](https://proceedings.mlr.press/v306/pei26a.html) | mmlu-pro |
| MMStar | named_dataset_or_benchmark | [L²-VMAS](https://proceedings.mlr.press/v306/yu26bf.html) | 源论文协议 |
| MSC compression protocol | study_protocol_or_aggregate | [DAST](https://arxiv.org/abs/2502.11493) | 源论文协议 |
| MT6991 phone deployment protocol | study_protocol_or_aggregate | [EvoComp](https://arxiv.org/abs/2604.17087v1) | 源论文协议 |
| MTBench | named_dataset_or_benchmark | [SPIDE](https://aclanthology.org/2026.findings-acl.1040/) · [DART · Decoding](https://aclanthology.org/2026.emnlp-main.492/) · [LookaheadKV](https://proceedings.iclr.cc/paper_files/paper/2026/hash/746222c1871d3fa7a94bdacabc34e26c-Abstract-Conference.html) | 源论文协议 |
| Muir | named_dataset_or_benchmark | [L²-VMAS](https://proceedings.mlr.press/v306/yu26bf.html) | 源论文协议 |
| Multi-position forward-context protocol | study_protocol_or_aggregate | [LaT](https://aclanthology.org/2026.findings-acl.1241/) | 源论文协议 |
| MultiFieldQA-en | named_dataset_or_benchmark | [SARA](https://aclanthology.org/2026.acl-long.661/) | 源论文协议 |
| Multihop QA study protocol | study_protocol_or_aggregate | [IterCOMP](https://aclanthology.org/2026.acl-long.1559/) | 源论文协议 |
| MultiNews | named_dataset_or_benchmark | [GMSA](https://aclanthology.org/2026.acl-long.1324/) · [HalluKV](https://aclanthology.org/2026.acl-long.1542/) | 源论文协议 |
| Multiple-choice optical QA study protocol | study_protocol_or_aggregate | [OpticalRAG](https://arxiv.org/abs/2611.13675) | 源论文协议 |
| MuSiQue | named_dataset_or_benchmark | [HiPRAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/85255cf8f2d2318cc7cffd0b1bc66625-Abstract-Conference.html) | 源论文协议 |
| MuSiQue (200-item study subset) | study_variant_or_case | [BRIEF-Pro](https://aclanthology.org/2026.findings-acl.696/) | 源论文协议 |
| MVBench | named_dataset_or_benchmark | [L²-VMAS](https://proceedings.mlr.press/v306/yu26bf.html) | 源论文协议 |
| NarrativeQA | named_dataset_or_benchmark | [GMSA](https://aclanthology.org/2026.acl-long.1324/) · [SmartChunk](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5c1ff00b27ba052039bb41531236baac-Abstract-Conference.html) · [SARA](https://aclanthology.org/2026.acl-long.661/) · [LazyAttention](https://proceedings.mlr.press/v306/xia26f.html) | 源论文协议 |
| Natural Questions | named_dataset_or_benchmark | [LongLLMLingua](https://aclanthology.org/2024.acl-long.91/) | nq |
| Natural Questions (evidence-position study) | study_variant_or_case | [DAST](https://arxiv.org/abs/2502.11493) | nq |
| NaturalInstructions | named_dataset_or_benchmark | [Plan-and-Budget](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae8d4084f418bb51575c2ca6c658a05b-Abstract-Conference.html) | 源论文协议 |
| NaturalQA | named_dataset_or_benchmark | [GMSA](https://aclanthology.org/2026.acl-long.1324/) | nq |
| NewsQA | named_dataset_or_benchmark | [SmartChunk](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5c1ff00b27ba052039bb41531236baac-Abstract-Conference.html) | 源论文协议 |
| NIAH | named_dataset_or_benchmark | [GraphKV](https://aclanthology.org/2025.emnlp-main.1112/) · [KVzip](https://arxiv.org/abs/2505.23416v2) · [CompressKV](https://arxiv.org/abs/2606.24467v1) · [SnapKV](https://proceedings.neurips.cc/paper_files/paper/2024/hash/28ab418242603e0f7323e54185d19bde-Abstract-Conference.html) · [A³ · KV Fusion](https://aclanthology.org/2026.emnlp-main.113/) · [FastKV](https://aclanthology.org/2026.findings-acl.1610/) | 源论文协议 |
| Nine-action foveation protocol | study_protocol_or_aggregate | [Foveated Compression](https://arxiv.org/abs/2610.07729) | 源论文协议 |
| Nine-task visual study aggregate | study_protocol_or_aggregate | [Visual-Skip · Attention](https://arxiv.org/abs/2606.08511) | 源论文协议 |
| NLI answer-preservation study protocol | study_protocol_or_aggregate | [CAVEWOMAN](https://aclanthology.org/2026.emnlp-main.1235/) | 源论文协议 |
| NMI quality protocol | study_protocol_or_aggregate | [EHPC](https://arxiv.org/abs/2501.12959) | 源论文协议 |
| NQ | named_dataset_or_benchmark | [ACC-RAG](https://arxiv.org/abs/2507.22931) · [PISCO](https://aclanthology.org/2025.findings-acl.800/) · [EXIT](https://aclanthology.org/2025.findings-acl.253/) · [EffComp](https://aclanthology.org/2026.findings-aacl.49/) · [SmartChunk](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5c1ff00b27ba052039bb41531236baac-Abstract-Conference.html) · [HiPRAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/85255cf8f2d2318cc7cffd0b1bc66625-Abstract-Conference.html) · [AutoSearch](https://aclanthology.org/2026.findings-acl.1399/) · [ConvX](https://aclanthology.org/2026.findings-acl.1823/) | nq |
| NQ (DPR study route) | study_variant_or_case | [CORE-RAG](https://proceedings.mlr.press/v306/cui26i.html) | nq |
| OCR study protocol | study_protocol_or_aggregate | [VIG](https://aclanthology.org/2026.findings-emnlp.219/) | 源论文协议 |
| Office study protocol | study_protocol_or_aggregate | [ASTC](https://arxiv.org/abs/2610.41291) | 源论文协议 |
| OfficeBench | named_dataset_or_benchmark | [ACON](https://proceedings.mlr.press/v306/kang26b.html) | 源论文协议 |
| Olympiad | named_dataset_or_benchmark | [Art of Efficient Reasoning](https://aclanthology.org/2026.emnlp-main.819/) · [ADaPT](https://aclanthology.org/2026.findings-acl.165/) · [TokenProbe](https://arxiv.org/abs/2609.33970) · [LAPO](https://aclanthology.org/2026.findings-emnlp.1797/) | 源论文协议 |
| OlympiadBench | named_dataset_or_benchmark | [Shorthand for Thought](https://arxiv.org/abs/2604.26355v7) | 源论文协议 |
| Open-ended/multi-image study protocol | study_protocol_or_aggregate | [Dynamic-VLM](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_Dynamic-VLM_Simple_Dynamic_Visual_Token_Compression_for_VideoLLM_ICCV_2025_paper.html) | 源论文协议 |
| Oracle-evidence diagnostic | study_protocol_or_aggregate | [IterCOMP](https://aclanthology.org/2026.acl-long.1559/) | 源论文协议 |
| OVO | named_dataset_or_benchmark | [HERMES](https://aclanthology.org/2026.acl-long.381/) · [DSCache](https://proceedings.mlr.press/v306/pang26a.html) · [FlexMem](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Scaling_the_Long_Video_Understanding_of_Multimodal_Large_Language_Models_CVPR_2026_paper.html) | 源论文协议 |
| Parameter/token-normalized reasoning protocol | study_protocol_or_aggregate | [CONCISON](https://aclanthology.org/2026.aacl-long.268/) | 源论文协议 |
| PerceptionTest | named_dataset_or_benchmark | [Dynamic-VLM](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_Dynamic-VLM_Simple_Dynamic_Visual_Token_Compression_for_VideoLLM_ICCV_2025_paper.html) | 源论文协议 |
| Perplexity protocol | study_protocol_or_aggregate | [DynaKV](https://aclanthology.org/2026.emnlp-main.524/) | 源论文协议 |
| PIQA (25% study setting) | study_variant_or_case | [Z-tokens](https://arxiv.org/abs/2603.25340) | 源论文协议 |
| POPE (timing protocol) | study_protocol_or_aggregate | [EvoComp](https://arxiv.org/abs/2604.17087v1) | 源论文协议 |
| PopQA | named_dataset_or_benchmark | [PISCO](https://aclanthology.org/2025.findings-acl.800/) · [HiPRAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/85255cf8f2d2318cc7cffd0b1bc66625-Abstract-Conference.html) · [AutoSearch](https://aclanthology.org/2026.findings-acl.1399/) · [ConvX](https://aclanthology.org/2026.findings-acl.1823/) | 源论文协议 |
| Private RAG benchmark | named_dataset_or_benchmark | [SnapKV](https://proceedings.neurips.cc/paper_files/paper/2024/hash/28ab418242603e0f7323e54185d19bde-Abstract-Conference.html) | 源论文协议 |
| PRM800k | named_dataset_or_benchmark | [Decide Early / Explain Later](https://aclanthology.org/2026.findings-emnlp.2412/) | 源论文协议 |
| Profile/test deduplication protocol | study_protocol_or_aggregate | [Speculative Verification](https://aclanthology.org/2026.findings-acl.1809/) | 源论文协议 |
| Prompt-compression tree-baseline protocol | study_protocol_or_aggregate | [K-Token Merging](https://aclanthology.org/2026.emnlp-main.19/) | 源论文协议 |
| QASPER | named_dataset_or_benchmark | [HalluKV](https://aclanthology.org/2026.acl-long.1542/) · [SmartChunk](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5c1ff00b27ba052039bb41531236baac-Abstract-Conference.html) · [SARA](https://aclanthology.org/2026.acl-long.661/) | 源论文协议 |
| QMSum | named_dataset_or_benchmark | [SARA](https://aclanthology.org/2026.acl-long.661/) | 源论文协议 |
| QMSum (decode timing) | study_protocol_or_aggregate | [GraphKV](https://aclanthology.org/2025.emnlp-main.1112/) | 源论文协议 |
| QuALITY | named_dataset_or_benchmark | [SmartChunk](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5c1ff00b27ba052039bb41531236baac-Abstract-Conference.html) · [SARA](https://aclanthology.org/2026.acl-long.661/) | 源论文协议 |
| Query-independent variable-length KV protocol | study_protocol_or_aggregate | [LKV](https://aclanthology.org/2026.emnlp-main.1183/) | 源论文协议 |
| QwQ/batch-size study protocol | study_protocol_or_aggregate | [LongSpec](https://aclanthology.org/2026.acl-long.83/) | 源论文协议 |
| R1-Onevision | named_dataset_or_benchmark | [VIG](https://aclanthology.org/2026.findings-emnlp.219/) | 源论文协议 |
| RACE | named_dataset_or_benchmark | [Linguistic Rules](https://aclanthology.org/2026.emnlp-main.511/) | 源论文协议 |
| Randomized-noise study protocol | study_protocol_or_aggregate | [CORE-RAG](https://proceedings.mlr.press/v306/cui26i.html) | 源论文协议 |
| RealWorldQA | named_dataset_or_benchmark | [VIG](https://aclanthology.org/2026.findings-emnlp.219/) · [L²-VMAS](https://proceedings.mlr.press/v306/yu26bf.html) | 源论文协议 |
| Reasoning-retention and truncation protocol | study_protocol_or_aggregate | [Post-think Targets](https://aclanthology.org/2026.findings-acl.734/) | 源论文协议 |
| Reconstruction/continuation/QA study protocols | study_protocol_or_aggregate | [Z-tokens](https://arxiv.org/abs/2603.25340) | 源论文协议 |
| Reference-history conversation protocol | study_protocol_or_aggregate | [SOC](https://arxiv.org/abs/2611.39519) | 源论文协议 |
| Reflexion/USACO | named_dataset_or_benchmark | [AgentSpec (Decoding)](https://aclanthology.org/2026.emnlp-main.585/) | 源论文协议 |
| Retrieval-call study protocols | study_protocol_or_aggregate | [STACK](https://aclanthology.org/2026.findings-acl.1128/) | 源论文协议 |
| RewardBench | named_dataset_or_benchmark | [RACER](https://proceedings.mlr.press/v306/zhang26iv.html) | 源论文协议 |
| RewardBench2 | named_dataset_or_benchmark | [RACER](https://proceedings.mlr.press/v306/zhang26iv.html) | 源论文协议 |
| RULER | named_dataset_or_benchmark | [LCLM](https://arxiv.org/abs/2606.09659) · [A³ · KV Fusion](https://aclanthology.org/2026.emnlp-main.113/) · [LookaheadKV](https://proceedings.iclr.cc/paper_files/paper/2026/hash/746222c1871d3fa7a94bdacabc34e26c-Abstract-Conference.html) · [CacheNotes](https://aclanthology.org/2026.eacl-long.309/) | ruler |
| RULER (4k/8k/16k protocol) | study_protocol_or_aggregate | [ProphetKV](https://proceedings.mlr.press/v306/wang26y.html) | ruler |
| RULER (4k–32k protocol) | study_protocol_or_aggregate | [DynaKV](https://aclanthology.org/2026.emnlp-main.524/) | ruler |
| RULER (four-task study subset) | study_variant_or_case | [VerKV](https://arxiv.org/abs/2611.11319) | ruler |
| RULER (up-to-128k protocol) | study_protocol_or_aggregate | [FastKV](https://aclanthology.org/2026.findings-acl.1610/) | ruler |
| RULER niah_multikey_1 (32k study setting) | study_variant_or_case | [ConsistKV](https://aclanthology.org/2026.findings-emnlp.1793/) | ruler |
| RVS-Ego | named_dataset_or_benchmark | [DSCache](https://proceedings.mlr.press/v306/pang26a.html) | 源论文协议 |
| RVS-Movie | named_dataset_or_benchmark | [DSCache](https://proceedings.mlr.press/v306/pang26a.html) | 源论文协议 |
| SCBench (12-task-group study protocol) | study_protocol_or_aggregate | [KVzip](https://arxiv.org/abs/2505.23416v2) | 源论文协议 |
| ScienceQA | named_dataset_or_benchmark | [CLSR / LSF](https://proceedings.mlr.press/v306/pei26a.html) | 源论文协议 |
| Search-query/tool-selection study protocol | study_protocol_or_aggregate | [Decide Early / Explain Later](https://aclanthology.org/2026.findings-emnlp.2412/) | 源论文协议 |
| Seven-task relative-score aggregate | study_protocol_or_aggregate | [CoViST](https://arxiv.org/abs/2609.33397v1) | 源论文协议 |
| Seven-task study aggregate | study_protocol_or_aggregate | [DART · Decoding](https://aclanthology.org/2026.emnlp-main.492/) | 源论文协议 |
| Seven-task visual relative-score aggregate | study_protocol_or_aggregate | [Information Horizon](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_When_Token_Pruning_is_Worse_than_Random_Understanding_Visual_Token_CVPR_2026_paper.html) | 源论文协议 |
| Seven/nine-task visual study aggregates | study_protocol_or_aggregate | [ZOO-Prune](https://openaccess.thecvf.com/content/CVPR2026/html/Kim_ZOO-Prune_Training-Free_Token_Pruning_via_Zeroth-Order_Gradient_Estimation_in_Vision-Language_CVPR_2026_paper.html) | 源论文协议 |
| ShareGPT | named_dataset_or_benchmark | [LLMLingua](https://aclanthology.org/2023.emnlp-main.825/) | 源论文协议 |
| SimpleVQA | named_dataset_or_benchmark | [L²-VMAS](https://proceedings.mlr.press/v306/yu26bf.html) | 源论文协议 |
| Six unsubtitled video-QA study aggregate | study_protocol_or_aggregate | [STTM](https://openaccess.thecvf.com/content/ICCV2025/html/Hyun_Multi-Granular_Spatio-Temporal_Token_Merging_for_Training-Free_Acceleration_of_Video_LLMs_ICCV_2025_paper.html) | 源论文协议 |
| Six-QA study aggregate | study_protocol_or_aggregate | [OSCAR](https://proceedings.iclr.cc/paper_files/paper/2026/hash/064aae662bdd38d031e33596b215d50c-Abstract-Conference.html) | 源论文协议 |
| Six-task study aggregate | study_protocol_or_aggregate | [VIG](https://aclanthology.org/2026.findings-emnlp.219/) | 源论文协议 |
| Six-task-group study aggregate | study_protocol_or_aggregate | [Compression in the Wild](https://arxiv.org/abs/2604.02985) | 源论文协议 |
| Six-VQA study aggregate | study_protocol_or_aggregate | [EvoComp](https://arxiv.org/abs/2604.17087v1) | 源论文协议 |
| Skill-distillation difficulty protocols | study_protocol_or_aggregate | [TRS](https://aclanthology.org/2026.acl-industry.154/) | 源论文协议 |
| SNI (1000-English-task study protocol) | study_protocol_or_aggregate | [TokMem](https://iclr.cc/virtual/2026/poster/10009482) | 源论文协议 |
| Soft-prefix switching study protocol | study_protocol_or_aggregate | [UCoT](https://aclanthology.org/2026.acl-long.1810/) | 源论文协议 |
| Soft/hard/self-declared budget protocols | study_protocol_or_aggregate | [SelfBudgeter](https://aclanthology.org/2026.findings-acl.1063/) | 源论文协议 |
| Spec-Bench | named_dataset_or_benchmark | [AgentSpec (Decoding)](https://aclanthology.org/2026.emnlp-main.585/) | 源论文协议 |
| SpecBench (10% profile/90% test protocol) | study_protocol_or_aggregate | [Speculative Verification](https://aclanthology.org/2026.findings-acl.1809/) | 源论文协议 |
| SPLADE top-50/BM25 top-100 retrieval protocols | study_protocol_or_aggregate | [RRK](https://aclanthology.org/2026.emnlp-main.1336/) | 源论文协议 |
| SQuAD | named_dataset_or_benchmark | [ACC-RAG](https://arxiv.org/abs/2507.22931) · [KVzip](https://arxiv.org/abs/2505.23416v2) | 源论文协议 |
| SQuAD (308-prompt study subset) | study_variant_or_case | [MetaKV](https://arxiv.org/abs/2609.07966v1) | 源论文协议 |
| SQuAD-v2 | named_dataset_or_benchmark | [SARA](https://aclanthology.org/2026.acl-long.661/) | 源论文协议 |
| StreamingBench real-time (2500-question study protocol) | study_protocol_or_aggregate | [DSCache](https://proceedings.mlr.press/v306/pang26a.html) | 源论文协议 |
| Summary-generation and two-expert rating protocols | study_protocol_or_aggregate | [Reasoning for Summarization](https://aclanthology.org/2026.findings-acl.859/) | 源论文协议 |
| SuperGPQA | named_dataset_or_benchmark | [AdaCache](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0c0d84e06a860e20ccd2907bff2b6339-Abstract-Conference.html) | 源论文协议 |
| Swap knowledge-change protocol | study_protocol_or_aggregate | [Soft Compression · New Knowledge](https://arxiv.org/abs/2612.00825) | 源论文协议 |
| SWE agent study protocol | study_protocol_or_aggregate | [Beyond Token Savings](https://arxiv.org/abs/2609.32961) | 源论文协议 |
| SWE-bench Lite | named_dataset_or_benchmark | [AgentSpec (Decoding)](https://aclanthology.org/2026.emnlp-main.585/) | 源论文协议 |
| SWE-QA | named_dataset_or_benchmark | [RepoDistill](https://aclanthology.org/2026.findings-acl.217/) | 源论文协议 |
| Task-level compression/instance-retrieval study protocol | study_protocol_or_aggregate | [Compression + Retrieval](https://aclanthology.org/2026.findings-aacl.179/) | 源论文协议 |
| TempCompass | named_dataset_or_benchmark | [Dynamic-VLM](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_Dynamic-VLM_Simple_Dynamic_Visual_Token_Compression_for_VideoLLM_ICCV_2025_paper.html) | 源论文协议 |
| Ten-image/two-video study aggregate | study_protocol_or_aggregate | [HAWK](https://openaccess.thecvf.com/content/CVPR2026/html/Zhu_HAWK_Head_Importance-Aware_Visual_Token_Pruning_in_Multimodal_Models_CVPR_2026_paper.html) | 源论文协议 |
| Terminal agent study protocol | study_protocol_or_aggregate | [Beyond Token Savings](https://arxiv.org/abs/2609.32961) | 源论文协议 |
| Thought/post-thought reasoning protocol | study_protocol_or_aggregate | [Entropy-Guided](https://aclanthology.org/2026.findings-emnlp.837/) | 源论文协议 |
| Three judged-accuracy study tasks | study_variant_or_case | [Linguistic Rules](https://aclanthology.org/2026.emnlp-main.511/) | 源论文协议 |
| Throttled-NVLink relay protocol | study_protocol_or_aggregate | [RelayCaching](https://proceedings.mlr.press/v306/geng26a.html) | 源论文协议 |
| TimeScope | named_dataset_or_benchmark | [FlexMem](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Scaling_the_Long_Video_Understanding_of_Multimodal_Large_Language_Models_CVPR_2026_paper.html) | 源论文协议 |
| Toy activation tasks | named_dataset_or_benchmark | [Activation Aggregation](https://arxiv.org/abs/2607.08399) | 源论文协议 |
| TravelPlanner (tool-free study protocol) | study_protocol_or_aggregate | [Plan-and-Budget](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae8d4084f418bb51575c2ca6c658a05b-Abstract-Conference.html) | 源论文协议 |
| TREC | named_dataset_or_benchmark | [ACC-RAG](https://arxiv.org/abs/2507.22931) | 源论文协议 |
| TREC (cache-budget study) | study_variant_or_case | [HiKV](https://doi.org/10.1109/TCSI.2026.3716602) | 源论文协议 |
| TriviaQA | named_dataset_or_benchmark | [ACC-RAG](https://arxiv.org/abs/2507.22931) · [PISCO](https://aclanthology.org/2025.findings-acl.800/) · [EXIT](https://aclanthology.org/2025.findings-acl.253/) · [EffComp](https://aclanthology.org/2026.findings-aacl.49/) · [AdaCache](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0c0d84e06a860e20ccd2907bff2b6339-Abstract-Conference.html) · [SARA](https://aclanthology.org/2026.acl-long.661/) · [LazyAttention](https://proceedings.mlr.press/v306/xia26f.html) · [HiPRAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/85255cf8f2d2318cc7cffd0b1bc66625-Abstract-Conference.html) · [AutoSearch](https://aclanthology.org/2026.findings-acl.1399/) · [ConvX](https://aclanthology.org/2026.findings-acl.1823/) | 源论文协议 |
| TriviaQA (approximately 1k study subset) | study_variant_or_case | [MADARA](https://arxiv.org/abs/2606.25191) | 源论文协议 |
| TriviaQA (DPR/BM25 study routes) | study_variant_or_case | [CORE-RAG](https://proceedings.mlr.press/v306/cui26i.html) | 源论文协议 |
| TSP study protocol | study_protocol_or_aggregate | [LT Signals](https://proceedings.iclr.cc/paper_files/paper/2026/hash/03e81b3bdb6c0a61093defd319d12203-Abstract-Conference.html) | 源论文协议 |
| Two-choice oracle diagnostic | study_protocol_or_aggregate | [MADARA](https://arxiv.org/abs/2606.25191) | 源论文协议 |
| Uniform/Zipf document-stream protocol | study_protocol_or_aggregate | [LazyAttention](https://proceedings.mlr.press/v306/xia26f.html) | 源论文协议 |
| Update (266-item study set) | study_variant_or_case | [Soft Compression · New Knowledge](https://arxiv.org/abs/2612.00825) | 源论文协议 |
| Updates/clauses/steps/proofs/constraints synthetic protocols | study_protocol_or_aggregate | [Efficiency Decomposition](https://arxiv.org/abs/2602.09805) | 源论文协议 |
| V* | named_dataset_or_benchmark | [TEVA](https://openaccess.thecvf.com/content/ICCV2025/html/Jiang_Token-Efficient_VLM_High-Resolution_Image_Understanding_via_Dynamic_Region_Proposal_ICCV_2025_paper.html) · [ToolGate](https://aclanthology.org/2026.emnlp-main.384/) | 源论文协议 |
| Video-MME | named_dataset_or_benchmark | [Dynamic-VLM](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_Dynamic-VLM_Simple_Dynamic_Visual_Token_Compression_for_VideoLLM_ICCV_2025_paper.html) · [MemoryCard](https://aclanthology.org/2026.emnlp-main.553/) · [EAKV](https://proceedings.mlr.press/v306/hu26ab.html) · [FlexMem](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Scaling_the_Long_Video_Understanding_of_Multimodal_Large_Language_Models_CVPR_2026_paper.html) | video-mme |
| Video-MME (without subtitles) | study_variant_or_case | [Stateful Hybrid](https://arxiv.org/abs/2603.00198) · [HERMES](https://aclanthology.org/2026.acl-long.381/) · [VidLaDA / MARS](https://proceedings.mlr.press/v306/he26c.html) | video-mme |
| Video-MME Long | named_dataset_or_benchmark | [StreamMeCo](https://aclanthology.org/2026.findings-acl.647/) | video-mme |
| Visual task study aggregate | study_protocol_or_aggregate | [EntropyPrune](https://aclanthology.org/2026.findings-emnlp.385/) | 源论文协议 |
| Visual-domain first-100-prompt study subsets | study_variant_or_case | [ALR + IRA](https://arxiv.org/abs/2609.38795) | 源论文协议 |
| VN (180-frame study protocol) | study_protocol_or_aggregate | [STTM](https://openaccess.thecvf.com/content/ICCV2025/html/Hyun_Multi-Granular_Spatio-Temporal_Token_Merging_for_Training-Free_Acceleration_of_Video_LLMs_ICCV_2025_paper.html) | 源论文协议 |
| VQA/OCR/chart/hallucination study aggregate | study_protocol_or_aggregate | [CoverPruner](https://aclanthology.org/2026.emnlp-main.349/) | 源论文协议 |
| VTC-Bench (compression-dependent Group A protocol) | study_protocol_or_aggregate | [VTC-Bench](https://aclanthology.org/2026.acl-long.195/) | 源论文协议 |
| WebArena (655-task no-Maps study subset) | study_variant_or_case | [Online Memory Budget Study](https://aclanthology.org/2026.emnlp-main.1657/) | 源论文协议 |
| WebQA (tuning/reporting split) | study_variant_or_case | [Soft Compression · New Knowledge](https://arxiv.org/abs/2612.00825) | 源论文协议 |
| WebQuestions | named_dataset_or_benchmark | [ACC-RAG](https://arxiv.org/abs/2507.22931) | 源论文协议 |
| WorkArena-L1 (33 types × 3 seeds) | study_variant_or_case | [Online Memory Budget Study](https://aclanthology.org/2026.emnlp-main.1657/) | 源论文协议 |
| ZeroSCROLLS | named_dataset_or_benchmark | [LongLLMLingua](https://aclanthology.org/2024.acl-long.91/) · [LLMLingua-2](https://aclanthology.org/2024.findings-acl.57/) | 源论文协议 |
| ZeroSearch turn-budget protocol | study_protocol_or_aggregate | [AnySearch](https://aclanthology.org/2026.findings-emnlp.1857/) | 源论文协议 |
| DAPO-Math-17k | named_dataset_or_benchmark | [SpeCo](https://arxiv.org/abs/2612.23918) | 源论文协议 |

## 逐篇数据与预算协议

### dast

[DAST: Context-Aware Compression in LLMs via Dynamic Allocation of Soft Tokens](https://arxiv.org/abs/2502.11493)

**输入输出**: 文本/问题→压缩文本或潜在位置→答案

**训练来源、标注与预算**: 实验沿用 Beacon 的训练数据路线：1B token 预训练，LongAlpaca、BookSum 及合成指令微调；Llama-2-7B-chat 与 Qwen-2-7B，8×A800 80GB。不能将分配策略简单等同于整个系统无需训练。

**评估、规模、划分、指标、基线与预算**: LongBench单文档、多文档和few-shot任务；另用NaturalQuestions检查关键证据位置，MSC比较约4×—24×压缩约束。表3主要辨别分配策略与打分信号，并非统一全流程时延基准。

**泛化、泄漏与成本条件**: 主要模型约7B；作者未系统验证更大模型。本文重点是质量和预算分配，不能从压缩倍率推算端到端加速；幻觉与遗忘仍列为待研究问题。

所读版本与段落：arXiv 2502.11493v1; §2.1—2.3；§3.1—3.4表1—3；§5；附录A及B.1—B.2

### ehpc

[Efficient Prompt Compression with Evaluator Heads for Long-Context Transformer Inference](https://arxiv.org/abs/2501.12959)

**输入输出**: 文本/问题→压缩文本或潜在位置→答案

**训练来源、标注与预算**: 不进行压缩器参数训练，但需要可读取内部注意力的本地模型及模型对应的探针校准；不能理解为只调用黑盒API就能完成压缩。EMI的目标读取模型可以是黑盒API。

**评估、规模、划分、指标、基线与预算**: Llama-3.1-8B进行压缩，greedy/temperature 0；表5压缩设备为48GB显存GPU。表4约2000/3000目标长度与表5的2048计时设置分别保留。NMI另与H2O、SnapKV、GemFilter在缓存长度约束下比较。

**泛化、泄漏与成本条件**: 合成探针上的头稳定性和下游效果是经验结果，不保证任意任务证据都被保留。需要本地内部访问；跨API服务的时延、计费与本地压缩成本须共同计算。

所读版本与段落：NeurIPS 2025 official PDF; §3.1—3.5；§4表2—3；§5.1—5.2表4—5

### refinement

[How Does Soft Context Compression Adapt to New Knowledge? Test-Time Refinement on Top of Supervised Training](https://arxiv.org/abs/2612.00825)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: 检查发布的Mistral-7B PISCO/xRAG，并在Qwen3.5-4B、Llama-3.2-3B上控制压缩器/读取器训练方式。默认gold passage隔离检索错误；另有五段输入。学习率等在200个Web QA测试问题上选择，并另报剩余800题。

**评估、规模、划分、指标、基线与预算**: Swap、Update(266)、Fresh(914)、Web QA等；作者自建模型与发布模型的训练、输入段数和指标不同，论文比较各自raw-reader缺口，不按绝对准确率跨模型排榜。PISCO top-1细化K=10，top-5 K=50；时间表来自自建Qwen模型，不是PISCO/Mistral质量表的同配置。

**泛化、泄漏与成本条件**: 细化只恢复部分损失；新信息集含合成与过滤，仍有数据质量边界。PISCO标准BERGEN集总体变化很小；xRAG在TriviaQA有负结果。索引开销需要复用摊销，不能称作零成本。当前为预印本；数据按作者发布方式访问，不在页面重发测试题。

所读版本与段落：arXiv 2612.00825v1; §2—6表1—3；附录A.1；D.12表25—26；E表27—30

### acc-rag

[Enhancing RAG Efficiency with Adaptive Context Compression](https://arxiv.org/abs/2507.22931)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: Mistral-7B-Instruct，压缩LoRA/decoder冻结；重建与续写预训练、蒸馏微调，另训练RL选择器。附录C报告压缩器预训练约20h、微调约50h、选择器约1h；不同训练阶段硬件分别记录。

**评估、规模、划分、指标、基线与预算**: ColBERT top-5，NQ/TriviaQA/WQ/TREC/SQuAD，temperature 0；质量用包含参考答案的Match，效率用FTIT而非完整回答时间。§5.2累计Match假定理想选择器，只用于压缩容量分析。

**泛化、泄漏与成本条件**: 不能照摘要把所有结果写成无质量损失：主表平均Match仍低于vanilla RAG。选择器准确性是瓶颈，训练分别进行；累计理想选择器得分不等实际系统得分。附录C描述在其称为test set的选择器样本上选模型；§4.4说明该样本来自QA训练集。保留这个划分说明，不据此断言下游测试泄漏。

所读版本与段落：arXiv 2507.22931v3; §3.1—3.2；§4；§5.1—5.9表1—4；Limitations；附录C/J

### pisco

[PISCO: Pretty Simple Compression for Retrieval-Augmented Generation](https://aclanthology.org/2025.findings-acl.800/)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: 453k Wikipedia问题，128-token片段、每题5个检索文档；16×时每文档8个向量。正式PDF摘要写48h/单A100，Anthology网页摘要写24h；本页不把这两个记录混成一致耗时。

**评估、规模、划分、指标、基线与预算**: BERGEN；SPLADE-v3检索与DeBERTa-v3重排；通用集为ASQA/HotpotQA/NQ/TriviaQA/PopQA，greedy，最多128输出token。跨方法表中有不同骨干和单文档限制，不能把整张表当严格同条件排行榜。

**泛化、泄漏与成本条件**: 128-token文档→8向量不等于端到端16倍加速；离线编码、索引与teacher训练成本需要另计。ParaphraseRC等域存在性能损失；标准Wikipedia QA上的接近表现不能代替对新事实的测试。当前仓库README含connector及预训练工作流，覆盖PISCO/OSCAR新接口

所读版本与段落：ACL 2025 Findings official PDF; §3.2；§4.1—4.4表2、图4—8；附录A—D；作者当前README

### exit

[EXIT: Context-Aware Extractive Compression for Enhancing Retrieval-Augmented Generation](https://aclanthology.org/2025.findings-acl.253/)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: HotpotQA支持句标注训练Gemma-2B-it分类器，含正例、同文档hard negatives和随机负例；427k句，4-bit/float16、LoRA rank64。附录B报告训练约90h；不是免训练方法。

**评估、规模、划分、指标、基线与预算**: Contriever-MSMARCO，2018-12 Wikipedia；NQ/TQA/HQA/2Wiki；8B用单A100-80GB，70B用4卡。主要效率口径包含压缩及读取生成；表1、图4和表2是不同报告设置，数值不合并为同一速度比。

**泛化、泄漏与成本条件**: 更大分类器可增加准确率但抵消时延收益：HQA上Gemma7B约1.50秒，超过无压缩。保留更多相关句有利质量，但并不使所有查询都达到固定最高压缩率。与固定句数消融的token预算不同，不能把差分全归因于自适应策略。

所读版本与段落：ACL 2025 Findings official PDF; §3—5；§6.1—6.5表1—3、图3—5；附录B.1—B.4及C.5

### oscar

[OSCAR: Online Soft Compression for RAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/064aae662bdd38d031e33596b215d50c-Abstract-Conference.html)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: 同时训练压缩器与读取器；压缩器全参数、读取器LoRA，Mistral-7B教师序列蒸馏，893k查询、训练top5文档。小Llama压缩器还需预训练，浅层同骨干变体与之不同。不同读取骨干需要重新适配。

**评估、规模、划分、指标、基线与预算**: 训练5文档，评测10文档；SPLADE-v3与DeBERTa-v3，另有BM25无重排退化测试。表1Match、表2 LLM评判和GPT-4 pairwise分别保留，不混为一个准确率。

**泛化、泄漏与成本条件**: query-dependent软表示增加在线开销，不能套用离线PISCO的查询成本。联合重排近乎免费只在替代原有重排计算且成本相当的条件下成立。表1FLOPs、附录D高batch计时和峰值显存使用不同测量设置；不能推广为所有服务都2—5倍。正式标题为Online Soft Compression for RAG，arXiv v2改为And Reranking；本条明确两个版本，不与同名操作系统控制OSCAR合并。

所读版本与段落：ICLR 2026 official PDF; §3—4表1—2；§4.3；附录D表6

### tale

[Token-Budget-Aware LLM Reasoning](https://aclanthology.org/2025.findings-acl.1274/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: EP不做参数训练，但额外调用预算估计器；PT需要离线多次生成、正确性检查和SFT/DPO。真值参与离线目标生成，不能把搜索最优预算当作测试时免费可得的oracle。

**评估、规模、划分、指标、基线与预算**: GSM8K、答案可从题面读取的GSM8K-Zero及MathBench；输出token和包含输入/缓存的历史费用分别列。API价格属于论文当时设置，不作为今日报价。

**泛化、泄漏与成本条件**: 表3说明文字80.22%/138.53与表内Average81.03%/148.72不同，本条锚定表格行。GSM8K-Zero体现过度推理，但不能代表困难数学。预算提示不等于硬解码长度上限。跨模型MathBench-College存在准确率下降；全部节省应计预算估计调用。

所读版本与段落：ACL 2025 Findings official PDF; §4算法1—2；§5；§6表3—5；arXiv版本记录

### pace

[PACE: Prefix-Protected and Difficulty-Aware Compression for Efficient Reasoning](https://aclanthology.org/2026.findings-acl.1545/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: DeepSeek-R1-Distill-Qwen1.5B/7B，Skywork-o1，32×A100，batch64、每题8rollout；初始前缀512、保护100步。训练难度依赖真值评分，不是线上无标签难度估计器。

**评估、规模、划分、指标、基线与预算**: Pass@1按每题16次独立生成平均，temperature0.6、32k窗口；数学之外另测GPQA-D/LiveCodeBench-v6/IFEval。质量与生成长度是主要结果，没有据此换算统一秒数或美元节省。

**泛化、泄漏与成本条件**: 摘要最高质量增益4.1pp和最高压缩55.7%分别来自1.5B和7B，不能拼成同一模型结果。表1MATH500长度1490与表3完整方法行1390不一致，保留主表作为数值锚点，不自行统一。当前实验限两种小模型；推理行为比例来自模型标注，变化不是对每个步骤必要性的因果证明。

所读版本与段落：ACL 2026 Findings official PDF; §3—5表1—3、图4—5；Limitations

### cib

[Reasoning as Compression: Unifying Budget Forcing via the Conditional Information Bottleneck](https://arxiv.org/abs/2603.08462v3)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 1.5B—7B推理模型，GRPO每题16生成，冻结Qwen2.5-Base1.5B/7B仅训练时评分；附录E为150步、8×H100训练。主文训练开销表另用4×H100测量，配置分列。

**评估、规模、划分、指标、基线与预算**: 五数学任务并另测GPQA/MMLU-Pro/LiveCodeBench；temperature0.6、top-p0.95、32K、16生成。部分外部基线从文献引用，不是作者在完全相同环境重跑。

**泛化、泄漏与成本条件**: 输出省token与训练prior的显存/前向开销分别计；先验仅训练期使用，不能称整个流程零额外计算。AIME仅30题，部分增益与SEM同量级；强压缩与跨领域仍有负结果。会议标注尚缺可核准的对应正式记录，发表来源按对应arXiv版本列示。

所读版本与段落：arXiv2603.08462v3; §3—5表1—4；附录E

### shorthand

[Shorthand for Thought: Compressing LLM Reasoning via Entropy-Guided Supertokens](https://arxiv.org/abs/2604.26355v7)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: OpenThoughts3、三模型族、五数学基准，每格5次运行。比较新词表、无新词表SFT及不同训练强度，不能把方法说成纯tokenizer替换或免训练。

**评估、规模、划分、指标、基线与预算**: QwQ32B、Qwen3-30B-A3B、DeepSeek-R1-Distill-Llama70B；AIME24/25、MATH500、Minerva、OlympiadBench。分词压缩、生成token与墙钟时间分列。

**泛化、泄漏与成本条件**: 附录I的token置信区间采用paired SD≈0.24×平均长度的估计假设，需保留该统计条件，不当作完整原始逐题方差审计。推理类别转移是汇总相关模式，尚无留出正确性预测或经验证的早停策略。跨tokenizer族迁移与非数学压缩尚未确立；正文时延平均文字和表值并不完全一致，统一速度结论需依赖具体测时设置。

所读版本与段落：arXiv2604.26355v7; §4—6表2—5；附录A/I

### mist

[Every Token Leaves a Ripple in the Stream of Thought: Eliciting Model-Internal Token Saliency for Chain-of-Thought Compression](https://arxiv.org/abs/2608.31066v3)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 1.5B—8B四模型；在训练题自生成并筛保正确CoT，同一批链复用给所有scorer；LoRA rank8、学习率5e-5、3epochs、保留率0.5—0.9混合。评分利用已知答案，参数访问与梯度不可缺。

**评估、规模、划分、指标、基线与预算**: 数学GSM8K/MATH500，另有MMLU-Pro/BBH；训练保留率γ控制监督链，不是推理生成硬上限。实际compression rate相对full-chain LoRA基线单独测。

**泛化、泄漏与成本条件**: 一阶近似忽略高阶相互作用，是模型内部显著性估计，不等于精确因果贡献分解。需要内部激活和梯度，不适用于仅黑盒API；更大模型、开放生成与多轮迁移尚未建立。不把引用的benchmark代码当作者方法实现。

所读版本与段落：arXiv2608.31066v3; §3—4.4表1、图3—7；附录C；Limitations

### confidence

[Learning to Stop without Learning to Stop: Self-Supervised Confidence Training Improves Reasoning Efficiency](https://arxiv.org/abs/2609.31619v1)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: AIME2000—2023，AIME2024验证选检查点；前三模型全参数更新、GPT-OSS20B为LoRA。附录训练池695题、分组与各模型选中回合不同；摘要600题说法不能当统一精确使用量。

**评估、规模、划分、指标、基线与预算**: 每题16次生成平均，AIME2025/GSM8K/GPQA-D/LiveCodeBench/HumanEval；平均准确率不是pass@16。推理不加置信度指令/估计器/早停器，训练期probe调用另计。

**泛化、泄漏与成本条件**: 报告准确率变化不显著不等于已经证明等效；仍保留各任务损失和样本量。训练题数与抽样轮次的主文/附录口径需区分；自监督标签构建无真值，不意味着验证与模型选择也不需评估答案。论文与作者主页未核准方法代码入口；尚不标记可独立复现。

所读版本与段落：arXiv2609.31619v1; §4—6表1—3；附录A/B

### triattention

[TriAttention: Efficient Long Reasoning with Trigonometric KV Compression](https://arxiv.org/abs/2604.04921v1)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 不微调模型参数，但需要离线校准。附录考查50k—960k校准token及跨领域数据；校准成本和运行时打分均应计入，不能称零准备成本。

**评估、规模、划分、指标、基线与预算**: 四推理模型；AIME24/25每题8采样平均，MATH500每题1次；max32k、temperature0.6、top-p0.95。速度按单A100-80GB、16K解码、各方法最大batch测；GPT-OSS另用H100/FA3。

**泛化、泄漏与成本条件**: 吞吐提升包含更小缓存允许增大batch，不是batch1响应时延；10.7×以32K/3072作缓存尺度，不能写生成token减少10.7×。低预算仍可显著伤害数学准确率；Q/K集中只是近似，范数补偿和跨域校准实验不能证明任意架构都有效。§5.2.3部分消融文字45.8与表3主配置42.1不同，数值锚点保留各表，不自行合并。

所读版本与段落：arXiv2604.04921v1; §3—5表1—5；附录校准敏感性表F

### graphkv

[GraphKV: Breaking the Static Selection Paradigm with Graph-Based KV Cache Eviction](https://aclanthology.org/2025.emnlp-main.1112/)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 无需参数训练；源节点比例、邻域大小、传播轮数仍需经验设置。不是图神经网络训练，也没有在本专题运行其补充实现。

**评估、规模、划分、指标、基线与预算**: 单NVIDIA H20、beam search；三种7/8B模型、LongBench及NIAH。图4 Llama3-8B的8K输入/128缓存：PyramidKV90.3→96.9%，属于检索任务而非综合数学推理。

**泛化、泄漏与成本条件**: 图结构的动态指多轮更新得分，不自动表示每一生成步都重新构图。现有计时为QMSum解码，可能受输出长度影响；未证明构图开销可被所有请求摊薄，也非完整链路TTFT。

所读版本与段落：arXiv2509.00388v1正文; §3—7表1—3；§9；附录A.1

### kvzip

[KVzip: Query-Agnostic KV Cache Compression with Context Reconstruction](https://arxiv.org/abs/2505.23416v2)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: pair级无需梯度训练，但每个新上下文额外前向评分；完整注意力前向仍约为初次prefill的两倍，只有显式评分计算部分变为O(mn)。head级一次校准属于另一个工作点。

**评估、规模、划分、指标、基线与预算**: SQuAD、GSM8K、NIAH和SCBench共12组，100—170K上下文；多查询框架中先独立压缩再复制缓存。主要质量用BF16、greedy；图8计时明确为FP16；另测W8A8KV4组合。

**泛化、泄漏与成本条件**: 约2×是attention层解码延迟改善，不是总响应2×；重建评分须结合查询次数与文档更新率摊销。query-aware基线被放在query-agnostic复用框架测量，结果说明这一服务条件，不等于其原始单查询协议全面失效。重建可作为信息覆盖代理，不能证明逐事实完整或行为完全一致；head级和pair级预算及准备成本不同。

所读版本与段落：arXiv2505.23416v2; §3—4图8—12；§3.4复杂度区分

### dynamic-vlm

[Dynamic-VLM: Simple Dynamic Visual Token Compression for VideoLLM](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_Dynamic-VLM_Simple_Dynamic_Visual_Token_Compression_for_VideoLLM_ICCV_2025_paper.html)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 先558K对齐再端到端图像/视频训练，包含约2M GPT-4V/4o合成QA；图像阶段每帧16—576随机token，视频训练16K上下文。性能变化包含训练数据、训练策略与压缩结构多种因素。

**评估、规模、划分、指标、基线与预算**: 多选VideoMME/MLVU/TempCompass/EgoSchema/PerceptionTest；另有开放VideoQA和多图零样本测试。默认greedy，1FPS并按最大帧均采样；主实验最多120帧。

**泛化、泄漏与成本条件**: 开放VideoQA用GPT-3.5-turbo-0613评分，与0301/N/A基线分列；论文明确裁判版本影响可超过10pp，不做跨裁判绝对排序。没有从主表质量直接推算统一墙钟加速或API费；训练与合成数据费用也不能省略。

所读版本与段落：ICCV2025官方正文PDF; §3—6表2—6，正文页3—8

### sttm

[Multi-Granular Spatio-Temporal Token Merging for Training-Free Acceleration of Video LLMs](https://openaccess.thecvf.com/content/ICCV2025/html/Hyun_Multi-Granular_Spatio-Temporal_Token_Merging_for_Training-Free_Acceleration_of_Video_LLMs_ICCV_2025_paper.html)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 冻结已有模型，无参数训练；阈值经验调到近似预算，实际保留比例随视频变化。query-agnostic允许同一视频多问题复用缓存，但不是对动态视频流已完成在线验证。

**评估、规模、划分、指标、基线与预算**: 无字幕六视频QA；1FPS，VNBench最多180帧、其余128帧；7B单A100-80GB，72B四卡。计时目标是TTFT，不能等同完整长答案总耗时。

**泛化、泄漏与成本条件**: 30%是近似预算，单VideoMME视频保留范围3.3—51.2%；固定阈值不等于逐请求硬性内存上限。过早/过粗合并伤害细粒度needle和OCR；空间与时间联合八叉树显著弱于分解合并，说明局部相似并非普适充分条件。正文依据arXiv v1及其内含附录，CVF仅用于核准正式会刊。

所读版本与段落：arXiv2507.07990v1; §3—4表1、5—10；文内附录表11

### covist

[CoViST: Visual Token Compression via Composable States](https://arxiv.org/abs/2609.33397v1)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 不做参数训练；头增益由冻结投影计算，query通过CLIP文本/内部instruction选择影响保留集合。跨架构需重新计算增益和适配位置接口，不能把训练免除理解为接口零改动。

**评估、规模、划分、指标、基线与预算**: 七任务按各任务/full分数比再平均，MME与准确率不能直接算术混合；对比文献缺失任务时按已报任务平均，且未统一重跑。效率包含视觉编码与状态构建，自然EOS。

**泛化、泄漏与成本条件**: 主表与消融保留率分母不同：表6排除VQAv2；不能用其六集100%替换七集99.9%。Pro质量优势与Fixed更快同时存在；平均层预算、首层输入、prefill缓存和内容外换行token必须分别记录。当前论文称代码将公开，尚无确认作者方法仓库；不同论文各自预算/基准下的排名不能当统一复现实验。

所读版本与段落：arXiv2609.33397v1; §3—4表1—6；§4.1评测分母

### evocomp

[EvoComp: Learning Visual Token Compression for Multimodal Large Language Models via Semantic-Guided Evolutionary Labeling](https://arxiv.org/abs/2604.17087v1)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 冻结原MLLM，额外训练202M/233M选择器；4×A100-80GB、30epoch，TextVQA验证选模型。每样本初始48加10轮各48为528次候选评估（按算法计数，非528次串行墙钟调用），离线搜索总GPU时未完整量化。

**评估、规模、划分、指标、基线与预算**: 六视觉QA集；GPU POPE/A100单独报告prefill175→43ms、总246→93ms。手机为MT6991、W4A16KV8、固定输入形状/128步prefill、最大频率；压缩前后context1024/256，不是同编译形状的纯token差分。

**泛化、泄漏与成本条件**: 原MLLM免微调并非整个方法免训练；gold答案只用于离线标签，不能把标签搜索质量当在线免费oracle。192token的99.3%质量与64token的2.0×速度不是同一预算；手机一个例子的总时间不能推广为长答案平均服务指标。文中llama.cpp是部署基础，不冒充EvoComp实现；跨模型pooling适配的有限测试未证明普遍迁移。

所读版本与段落：arXiv2604.17087v1; §3—4表1—5；附录A训练与C部署

### metakv

[MetaKV: Adaptive KV Cache Compression for Constrained LLM Inference](https://arxiv.org/abs/2609.07966v1)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: Llama3.1-8B/单RTX PRO6000 Blackwell96GB；四任务各2048prompt、85/15划分，训练侧5折调参。需离线跑候选收集真值；换硬件/模型需重新profile及训练预测器，原LLM未微调。

**评估、规模、划分、指标、基线与预算**: GSM8K/SQuAD用EM，ARC/HellaSwag用候选NLL；每集308测试prompt。额外选择器平均10.96ms；KV内存不等于含权重与激活的GPU总显存。

**泛化、泄漏与成本条件**: 延迟预测MAPE38.19%，正确性AUROC0.70；预测过滤不是SLO硬保证，Oracle在不可行候选池下也会违约。表1caption指1232测试样本，邻近文字称8192全profile，使用表头/§3.1留出协议，不合并口径。四任务与一个硬件/模型尚不能外推长视频、工具链或跨硬件配置选择；离线profile总费用未摊销成通用盈亏点。

所读版本与段落：arXiv2609.07966v1; §2—4表1—2、图2—4；附录A表3

### compresskv

[CompressKV: Semantic-Retrieval-Guided KV-Cache Compression for Resource-Efficient Long-Context LLM Inference](https://arxiv.org/abs/2606.24467v1)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 不做参数训练；SRH识别依赖带答案span的离线校准，层分配误差在LongBench测量后固定复用。预先profile不同于测试时oracle；校准/评测划分的完整独立性还需资源核对，不能自行宣称已排除所有重合。

**评估、规模、划分、指标、基线与预算**: LongBench16任务与NIAH，greedy，四个7—32B骨干；统一仅prefill驱逐并固定总跨层预算。效率图6用单A100/FA2、4K—128K输入和固定1024生成；未从曲线臆读精确倍数。

**泛化、泄漏与成本条件**: 摘要3%缓存保97%以上针对QA子任务，不替代16任务均值；NIAH0.7%也依赖模型/上下文长度分母。仅用prefill驱逐评测，不自动证明长生成中缓存仍恒定或支持新的多查询复用。与KIVI/前填充加速器有具体组合实验；这不意味着可乘算不同论文的最高加速比。

所读版本与段落：arXiv2606.24467v1; §3—4.7表1—3、图5—8

### risk-kv

[The risk of KV cache compression](https://arxiv.org/abs/2607.01520v2)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 理论不训练原LLM；实用聚类需Nyström近似主特征空间。版本为v2的问题设定、定理陈述、算法和实验，不声称逐行证明复核。下界需有界value、足够key/query半径及维度等Assumption4.1，不是所有现实缓存的逐例不可能性。

**评估、规模、划分、指标、基线与预算**: 单H100约95,830MiB，YaRN131K，greedy且关闭CoT；超上下文按官方规则截中部，原任务128K—2M words不等于全部输入被完整处理。运行约100GPU时含失败。

**泛化、泄漏与成本条件**: 风险是单头attention输出MSE，不等同最终答案错误率或完整多层模型保证；query-aware指知道分布，并非免费知道每个未来问题。最坏情形中随机采样的阶最优与特定任务上不能改善是两种论断；经验收益可来自分布结构。实际聚类初始measure取uniform以改善数值稳定性，而理论softmax等价measure含key范数权重；不能默认实用实现逐条件满足全部定理。未报端到端墙钟加速。

所读版本与段落：arXiv2607.01520v2; §3；§4定理/假设陈述（证明未独立核验）；§5—6表1；附录D

### coverpruner

[Who Speaks for the Pruned? Visual Token Pruning as Coverage Optimization](https://aclanthology.org/2026.emnlp-main.349/)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 冻结原模型；需要projector与早期decoder内部访问。探针不是跑完整LLM后抽出所有层注意力；仍需一次成对相似矩阵和随预算增长的贪心选择，不适合仅黑盒API直接套用。

**评估、规模、划分、指标、基线与预算**: 三骨干，多VQA/OCR/图表/幻觉任务；MME归一化后进入平均。计时A6000/FP16，100次前向、10次warmup，排除tokenization、视觉编码与projection；表8准备成本另列。

**泛化、泄漏与成本条件**: 覆盖代理在小目标、计数和局部文字上可能失真；同projector相似不构成答案证据可互换的证明。固定选择只在decode前做一次，不解决长推理视觉需求变化；pairwise矩阵为O(n²)。主表NeXT/320的TextVQA57.8低于VisionZip58.8，正文概括所有OCR预算最优过强，表中存在反例。

所读版本与段落：arXiv2609.03158v1; §3—5表1—5；§7；附录A.1/E表8—11

### dstp

[Why and When Visual Token Pruning Fails? A Study on Relevant Visual Information Shift in MLLMs Decoding](https://arxiv.org/abs/2604.12358v2)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 不微调模型，阈值0.75、持续20步；需保存reserved表示和内部注意力。诊断RVIS的0.7阈值与部署0.75不同。项目当前只有预印本与说明，尚无确认可运行作者方法代码。

**评估、规模、划分、指标、基线与预算**: 五推理和三理解任务；质量评测4×L40S、效率单卡，greedy、最多4096生成。表3临时并集平均38.1%；附录K假定1000生成的FLOPs不等于表4实际变长输出的墙钟。

**泛化、泄漏与成本条件**: 保留reserved供恢复，活跃集合缩小不等于永久删除全部缓存；总显存应按实测，不能仅按33.3%推算。RVIS频率与成功率的分层相关、长度控制和干预改善支持该机制，但不证明它是所有剪枝失败的唯一因果来源。诊断成功率分母限定Full答对样本。更高准确率仍伴随原模型差距；需要动态调用与额外memory，超过k的短暂预算须明确。

所读版本与段落：arXiv2604.12358v2; §3—5表1—4；附录E/H/K/N；作者项目资源状态

### avtp

[Adaptive Visual Token Pruning for Efficient Multi-Image Understanding in Large Visual Language Models](https://aclanthology.org/2026.findings-emnlp.122/)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 不训练参数，但选层在MMBench/POPE/ScienceQA/MMStar各100例做离线attention分析；在线隐藏状态打分兼容FlashAttention2。importance解释是启发式，不是计算了梯度或严格因果贡献。

**评估、规模、划分、指标、基线与预算**: 单A100-80GB、五多图集、三骨干，baseline用FA2；OOM配置无法可靠量时。附录α的图级比例夹在5—95%，全局token总量与每图token数不同仍需实际报告。

**泛化、泄漏与成本条件**: OOM引起的低准确率与算法本身丢信息要分开；无法运行的配置不构成严格同成功样本的质量排序。附录5%保留MIRB45.21→33.17，激进压缩仍伤害质量；不能从50%工作点推到5%。正式标题较arXiv变化，作者/机制/版本逐项对应

所读版本与段落：arXiv2608.26806v2; §3—4表1—4；§6；附录A表5—6

### llmlingua

[LLMLingua: Compressing Prompts for Accelerated Inference of Large Language Models](https://aclanthology.org/2023.emnlp-main.825/)

**输入输出**: 文本/问题→压缩文本或潜在位置→答案

**训练来源、标注与预算**: 以Alpaca指令数据对齐压缩小模型，实验使用Alpaca-7B或GPT2-Alpaca；读取器为GPT-3.5-Turbo-0301、Claude-1.3，temperature 0。推理删除不更新读取器，不表示压缩器从未训练。

**评估、规模、划分、指标、基线与预算**: GSM8K、BBH、ShareGPT及Arxiv-March23；不同任务对应不同few-shot/长度限制。费用估算用论文当时API单价，参数量FLOPs近似依赖7B/175B和实现假设。

**泛化、泄漏与成本条件**: 高困惑度不必然等于答案证据；强压缩可以损伤推理和结构。GPT-4恢复案例不证明可逆或无损；须纳入压缩模型加载、推理和目标服务计时。

所读版本与段落：arXiv 2310.05736v2; §4—5，表1—6；Limitations；附录A/B/D

### longllmlingua

[LongLLMLingua: Accelerating and Enhancing LLMs in Long Context Scenarios via Prompt Compression](https://aclanthology.org/2024.acl-long.91/)

**输入输出**: 文本/问题→压缩文本或潜在位置→答案

**训练来源、标注与预算**: Llama-2-7B-Chat压缩，GPT-3.5-Turbo-0613/16k及LongChat-13B-16k读取，temperature 0。问题条件压缩通常需每个query重新计算，不能直接当跨问题共享缓存。

**评估、规模、划分、指标、基线与预算**: NaturalQuestions、LongBench、ZeroSCROLLS等；V100 32GB计时包含压缩与API请求，保留不同长度约束和读取模型。答案恢复、顺序及预算的消融分别检查。

**泛化、泄漏与成本条件**: 改善可来自减少截断、重排和证据选择，不能全归因于少token。问题感知增加压缩开销，细微语义和多跳证据仍可能损失；API网络与输出长度影响总时延。

所读版本与段落：arXiv 2310.06839v2; §4—5，表1—4；Limitation；附录B/C/D

### llmlingua2

[LLMLingua-2: Data Distillation for Efficient and Faithful Task-Agnostic Prompt Compression](https://aclanthology.org/2024.findings-acl.57/)

**输入输出**: 文本/问题→压缩文本或潜在位置→答案

**训练来源、标注与预算**: 以MeetingBank为核心构造蒸馏标签；分类器训练10epochs、Adam、1e-5、batch10。teacher标签和压缩器训练成本发生在离线，不适用于纯免训练归类。

**评估、规模、划分、指标、基线与预算**: MeetingBank QA/摘要、LongBench、ZeroSCROLLS及GSM8K/BBH；部分基线沿用先前论文。whole-word预算与读取器tokenizer可能不同，不能保证API token严格等于指定词数。

**泛化、泄漏与成本条件**: 蒸馏指令鼓励忠实，不构成所有任务关键证据保留保证；会议域与分布外结构任务要分开验证。问题无关便于复用，但不保证效果优于问题感知；恢复案例不等于无损。

所读版本与段落：arXiv 2403.12968v2; §3—5，表1—5；Limitations；附录H/I/K/P

### snapkv

[SnapKV: LLM Knows What You are Looking for Before Generation](https://proceedings.neurips.cc/paper_files/paper/2024/hash/28ab418242603e0f7323e54185d19bde-Abstract-Conference.html)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 无需参数微调，需访问各层/头注意力及缓存；完整prompt仍先prefill。选择依赖当前指令/问题，未证明任意新query可安全复用同一子集。

**评估、规模、划分、指标、基线与预算**: LongBench使用观察窗口32、pool kernel7；needle示例另用窗口16/kernel5。固定生成长度的decode计时、各骨干质量、内部RAG基准与Medusa组合实验分别保留。

**泛化、泄漏与成本条件**: 不降低完整prefill的原始计算；生成缓存随输出增长。内部RAG数据未公开，长输入可运行不等于所有细节可恢复；不能相乘不同实验的最高加速比。

所读版本与段落：arXiv 2404.14469v2; §4—6，表1—4；附录A/B

### gmsa

[GMSA: Enhancing Context Compression via Group Merging and Layer Semantic Alignment](https://aclanthology.org/2026.acl-long.1324/)

**输入输出**: 文本/问题→压缩文本或潜在位置→答案

**训练来源、标注与预算**: 表1骨干为Llama-3.2-3B-Instruct与Qwen3-4B-Instruct；AE用PwC，五个下游集各采样20k，8×H20。训练/测试上下文约12K/32K，比较原始reader与经任务训练的模型须保留适配差异。

**评估、规模、划分、指标、基线与预算**: NaturalQA、2Wiki、HotpotQA、NarrativeQA、MultiNews；EM/F1与摘要F1分列。分组平均和LSA消融可解释组件作用，不把训练后质量增益全归因于更短输入。

**泛化、泄漏与成本条件**: NQ表字段异常尚未由作者更正或解释，不能私自交换列或纠正数值。软token需模型内部接口与离线训练，不能直接移植任意黑盒API；正文骨干文字/表格及效率说明有差异。

所读版本与段落：arXiv 2505.12215v2; §4—5，表1—3，图4；Limitations；附录D；正式PDF第7页表1视觉核对

### codepromptzip

[CODEPROMPTZIP: Code-specific Prompt Compression for Retrieval-Augmented Generation in Coding Tasks with LMs](https://aclanthology.org/2026.findings-acl.1384/)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: Java方法级三任务：assertion generation、bug fixing、code suggestion；随机2000验证/2000测试，CodeT5微调10epochs、AdamW5e-5、batch16。主读取器GPT-3.5-Turbo one-shot，另测CodeLlama13B/Gemini1.0。

**评估、规模、划分、指标、基线与预算**: τ_code表示代码token删除比例；问题未压缩，因此整个prompt删除率不同。代码压缩训练和验证优先级需要任务数据；未见完整端到端秒数/硬件测量，不从token比推算速度。

**泛化、泄漏与成本条件**: 仅Java方法级证据，不外推Python、仓库级依赖或编译正确性；解析损坏实验只覆盖特定截断比例。表3个别EM字段0.417与周围百分数口径不一致；本页不用该字段推导。

所读版本与段落：arXiv 2502.14925v2 正文HTML; §3—6，表1—3；§8；附录A/D/E

### itercomp

[IterCOMP: Reasoning-aware Adaptive Prompt Compression for Multi-hop Question Answering](https://aclanthology.org/2026.acl-long.1559/)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: Llama3-8B读取；MuSiQue仅answerable子集，HotpotQA和2Wiki；MuSiQue百分位90、另两集85。阈值/预算参考开发集及oracle分析，不能作为未见分布的免费最优预算。

**评估、规模、划分、指标、基线与预算**: 多跳QA，最多五次过滤/判断，答案评分EM/F1。最终保留长度与全流程累计模型输入/输出分开；oracle evidence为上界分析而非可部署免费真值。

**泛化、泄漏与成本条件**: 错误后续query、误判充分及早停会传播损失；控制器额外调用可能抵消最终reader节约。arXiv标识2608.13588与记录的首次日期2026-07-12月份不一致；日期沿用一手metadata/history并保留此来源异常，未自行改成8月。

所读版本与段落：arXiv 2608.13588v1; §4—5，表3—6；Limitations；附录B

### crop

[CROP: Token-Efficient Reasoning in Large Language Models via Regularized Prompt Optimization](https://aclanthology.org/2026.aacl-long.45/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 不微调基座；Gemini2.0Flash做evaluator，Gemini3.1Pro或DeepSeekv4Pro做离线meta-optimizer；在线目标Gemini2.0Flash、Qwen2.5-7B。λ验证集网格0.01—0.5，默认0.2；batch128，BBH自建25/25/50划分。

**评估、规模、划分、指标、基线与预算**: 五任务GSM8K、BBH Object Counting、LogiQA、MATH、HotpotQA；输出token与EM/accuracy成对。静态在线提示和离线搜索调用分开，未给可通用硬件下的完整秒数。

**泛化、泄漏与成本条件**: 强正则与低容量优化器均可能令推理崩溃；收益依赖离线任务数据和后续调用量。作者假设prefix cache可摊薄输入，但本研究没有把输入成本纳入总账；实际cache命中、提示变更和不同API应另测。

所读版本与段落：AACL-IJCNLP2026 official PDF; 正式PDF §3—5，表3—5；Limitations；附录B—D表6—8

### effcomp

[EffComp: Efficient Prompt Compression via Hybrid Reinforcement & Supervised Learning](https://aclanthology.org/2026.findings-aacl.49/)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: 目标Gemma-2-9B-IT，Contriever/MSMARCO与2018Wiki检索，四个英文QA集；训练过滤full答错和no-context已答对样本。阶段I RTX3090、阶段II A10040GB，NF4读取器；单次greedy评测最多10输出token。

**评估、规模、划分、指标、基线与预算**: HQA/2Wiki/NQ/TriviaQA与LongBench；Cβ是准确率与删减率的加权调和分数，Raw删减率0使Cβ=0，并非Raw回答质量零。阶段II超过2048输入被过滤，selector亦有长度上限，分布/截断和reader量化影响可比性。

**泛化、泄漏与成本条件**: NLI评估把neutral与contradiction均计作幻觉，且judge差异很大，不当人评真实幻觉率。效率实验是短答案、单卡、500样本工作点，不外推长生成或在线并发；GRPO和reranker的离线/在线成本要分别计入。

所读版本与段落：arXiv 2611.02766v1; §3—5，表1—3；Limitations；附录B、C.7—C.8表11—13

### lclm

[End-to-End Context Compression at Scale](https://arxiv.org/abs/2606.09659)

**输入输出**: 文本/问题→压缩文本或潜在位置→答案

**训练来源、标注与预算**: 先adapter warmup，再解冻encoder，再全参数continual pretrain及SFT。小规模架构搜索每配置38B token；全规模训练使用32节点×4 MI300A，另有21.5M SFT样本。表5区分encoder/decoder tokens，不能把两者相加当独立原文量。

**评估、规模、划分、指标、基线与预算**: RULER、LongBench、LongHealth；H200单样本、encoder batch32，每设置30次warmup后20次取最快；TTFT含编码，不是完整响应均值。KV对照用HF，Fig5所有decoder用vLLM另加编码时间，不跨图拼最高值。

**泛化、泄漏与成本条件**: 需读取器全参数训练与内部软token接口；离线训练成本显著，不能视为现成任意API的插件。1024-window会切分跨块信息；因果/池化/adapter的优劣依赖预算和训练尺度，不能从小规模loss推所有下游最优。expand工具在RULER有调用上限，需返还原文和额外生成；在线compaction保留少量准确率损失，未证明全场景无损。

所读版本与段落：arXiv 2606.09659v2; §3—7，图3—7；附录B表5、E计算环境

### compression-wild

[Prompt Compression in the Wild: Measuring Latency, Rate Adherence, and Quality for Faster LLM Inference](https://arxiv.org/abs/2604.02985)

**输入输出**: 文本/问题→压缩文本或潜在位置→答案

**训练来源、标注与预算**: 不提出新压缩器训练；A10040GB、GTX1080Ti11GB及M1Pro16GB测压缩，目标Mistral7B、Llama3.1-70B及GPT3.5Turbo/GPT4omini；HF、vLLM与TGI分列。

**评估、规模、划分、指标、基线与预算**: 延迟每组12次、前4warmup不计；压缩microbenchmark单条LongBench约51k上下文采样，测50—48000长度；E2E重点生成首个token，是prefill收益上界视角。质量greedy/temperature0，六类任务各用原指标。

**泛化、泄漏与成本条件**: 商业API无可靠加速且长输入可慢于0.5×，存在网络和不可观测服务实现因素，不能证明所有商业服务必然无效。microbenchmark单条prompt、TTFT与LongBench质量不是联合固定质量下的同一工作点；不得把其结论外推为所有潜在表示或已优化内核都无价值。使用tiktoken定义输入/压缩长度，目标模型分词器可能不同；默认内部chunk batch50与请求batch1是不同维度。

所读版本与段落：arXiv 2604.02985v1; §3—4.5，表1、图1—5；§5

### activation-aggregation

[Prompt Compression via Activation Aggregation](https://arxiv.org/abs/2607.08399)

**输入输出**: 文本/问题→压缩文本或潜在位置→答案

**训练来源、标注与预算**: 冻结原LLM、以目标输出交叉熵训练压缩网络；Llama3.1-8B默认抽取12层/注入2层，附测Ministral8B、Qwen3.5-4B、Llama3.2-1B，RTXA5500。八个toy task训练、三类OOD；附录E五epochs。

**评估、规模、划分、指标、基线与预算**: Toy任务精确匹配，ARC-Easy多选题；模型相关抽取/注入层经过网格选择。对同一system prompt复用的经济性只是应用设想，未提供完整秒数或API费用实验。

**泛化、泄漏与成本条件**: 要求白盒激活访问，不能直接用于关闭内部接口的商业API。原文至少经过部分层，压缩不是零成本；需区分一次性问题压缩与重复prompt摊销。长上下文、复杂推理和高信息密度未建立；方法/附录中TC隐藏维度写法有差异，不据此声称精确复现配置。

所读版本与段落：arXiv 2607.08399v1; §2—5，表1—3、图4—6；Limitations；附录E

### decide-early

[LLMs Decide Early and Explain Later: You Can Stop Them Early](https://aclanthology.org/2026.findings-emnlp.2412/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 完整rollout及逐前缀强制回答产生离线训练标签，标签是最终输出是否一致，不是答案正确性。按example划分train/validation/test，比较各任务probe与多任务合并probe；generic仍在这些任务合并训练集上学习。

**评估、规模、划分、指标、基线与预算**: MCQ/MMLU-Pro、Numeric/PRM800k、Search-query、Tool-selection；Qwen3多规模、GPT-OSS20B、Gemma4-12B，L40S48GB。数值任务偏短答案，工具选择和搜索分别观察工具ID与检索排名；未给可跨服务外推的端到端加速。

**泛化、泄漏与成本条件**: 强制结束及答案前缀是干预，观测到的输出稳定不证明内在信念已确定或全部后续推理无因果作用。保持最终答案也可能保持错误；泛化到全新任务、长开放输出或多模态仍未建立。离线全轨迹/逐前缀label成本不能算作零。

所读版本与段落：EMNLP 2026 · Findings official PDF; 正式PDF §2—4、表1/图4—5；arXiv v1附录E训练细节（正式章节编号已变）

### set-cover

[Confidence-Weighted Token Set Cover for Early Hypothesis Pruning in Self-Consistency](https://aclanthology.org/2026.findings-acl.2046/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 原模型不更新，但要求生成log-probability与部分路径控制；Qwen2.5-Math1.5B/7B、Granite3.3-2B/8B、Phi4。每题预采256样本、16seed，按N8/16/32/64分组平均。

**评估、规模、划分、指标、基线与预算**: MATH500及AIME24/25合并；temperature1.0/top-p0.95，单A10080GB/vLLM。论文按步长曲线上达到并持续不低于SC准确率的位置计算节约，10—35%不是预先固定任意阈值的保证。

**泛化、泄漏与成本条件**: 词面token覆盖不等于逻辑路径多样性；固定初始优先级的快速cover不宣称求得全局最优。步长需外部给定/验证；没有code或其他领域验证，也没有用总token直接证明在线延迟同幅改善。第三方math-harness不当作者方法实现。

所读版本与段落：ACL 2026 · Findings official PDF; 正式PDF §2—3算法1—2、表1—2；Limitations；附录C/E/F

### art-efficient

[The Art of Efficient Reasoning: Data, Reward, and Optimization](https://aclanthology.org/2026.emnlp-main.819/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 主体DeepSeek-R1-Distill-Qwen1.5B、DeepScaleR；pass rate>0.5定义easy；batch128，初始N8/max rollout16K/target4K、lr1e-6，后比较N24及rollout=target4K。研究总计约20万GPU小时，不能把搜索总费当单模型固定训练成本。

**评估、规模、划分、指标、基线与预算**: AIME25、AMC、MATH500、Minerva、Olympiad及LiveCodeBench；Mean@8和Pass@8分列；easy/hard由当前模型采样答对率定义，属于相对模型难度。off-policy结果基于easy、大N等联合设置，不从中抽出通用最优陈旧度。

**泛化、泄漏与成本条件**: 数学训练到代码的长度迁移不保证所有领域正确性；创造性、极大模型尚未覆盖。TLDR用困难长轨迹保护能力与本研究easy-RL保有效奖励，训练阶段和目标不同，不可读成矛盾的普遍数据难度定律。

所读版本与段落：EMNLP 2026 · Main official PDF; 正式PDF §2—4、图2—7/表1；Limitations；对应arXiv v3用于结构定位

### crisp

[CRISP: Compressing Redundancy in Chain-of-Thought via Intrinsic Saliency Pruning](https://aclanthology.org/2026.findings-acl.1961/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: MATH训练集各五难度层500，共2500已答对/≤8192样本；DeepSeek-R1-Distill1.5B/7B全参数3epochs。存在离线完整rollout、注意力、SimCSE、操作搜索及refiner成本，不是在线即插即用免训练剪枝。

**评估、规模、划分、指标、基线与预算**: GSM8K最大4096、MATH500/AMC23最大8192，temperature0.6/top-p0.95；环境4×L20及4×RTX3090节点。TE为Acc/长度的合成量，不是实测速度。主文lr1e-5、对应arXiv附录C.3写1e-6，版本/章节配置差异保留。

**泛化、泄漏与成本条件**: 终止位置的attention需要完整轨迹，只用于离线构造监督，不能当部署前已知未来信号。attention显著性及答案PPL不是逻辑必要性证明；refiner可以改写内容，2500正确轨迹筛选带来选择边界；完整搜索总时延未从token数反推。

所读版本与段落：ACL 2026 · Findings official PDF; 正式PDF §3—5、表1—2/图3—6；arXiv v1附录C.3实现详情

### neat

[NEAT: Neuron-Based Early Exit for Large Reasoning Models](https://aclanthology.org/2026.findings-acl.1231/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 不训练参数，但用20条MATH训练集完整轨迹进行模型特定校准，初始top-k300；需内部神经元与logits访问。Qwen3系列及DeepSeek蒸馏模型，三次生成均值，temperature0.6/top-p0.95。

**评估、规模、划分、指标、基线与预算**: MATH500/AMC23/AIME24/GPQA-D；校准神经元数量和阈值模型相关，终止marker可为</think>或**，不保证任意模型/任务共享同一配置。时延结论限定论文相同框架及硬件。

**泛化、泄漏与成本条件**: 训练免费不等于校准或内部监测免费；无需额外rollout指在线，不是整个研究没有完整轨迹。终止相关激活是经验代理，过早退出和过强反思抑制仍可损伤准确率；封闭API无法直接部署。

所读版本与段落：ACL 2026 · Findings official PDF; 正式PDF §3—4、表1—3/图3—4；附录A.2/A.5

### tldr

[Too Long, Do Re-weighting for Efficient LLM Reasoning Compression](https://aclanthology.org/2026.acl-long.1856/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 简单GSM8K短CoT与s1困难长CoT；DS-R1-Distill7B/14B，500steps/lr1e-5，每32steps在512道历史AIME开发题验证；两台各8×80GB，一台训练一台验证。经验参照不是不可超越的理论能力上界。

**评估、规模、划分、指标、基线与预算**: 各任务用对应tokenizer；GSM8K/MATH/Minerva每题4次，AIME/AMC8次，平均正确率不是多数投票。A.C.R将负删减截0；主文称保持基线开发集精度，附录B.2实际选模允许≥0.8×基线，不能称严格同精度约束。

**泛化、泄漏与成本条件**: Eq9 P.D.R公式与表中低准确率工作点的折扣行为有口径疑点，不用该综合分数替代原始质量/长度。采样权重、开发集及双机同步均有成本；保留困难长数据对SFT有效，不直接推导RL也应只用难题。

所读版本与段落：ACL 2026 · Main official PDF; 正式PDF §3—5、表1—3；附录B.2/B.3/C表6

### adapt

[ADaPT: Token-Level Decoupling for Efficient Large Reasoning Models](https://aclanthology.org/2026.findings-acl.165/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: Qwen2.5-3B/7B Base；公开短/长CoT冷启动，阶段II8.5k CSQA/GSM8K/MATH可验证问答。推理通过模式概率阈值改变使用比例；需要训练与模式token接口，非免训练prompt。

**评估、规模、划分、指标、基线与预算**: Easy CSQA/GSM8K/ARC，Hard MATH500/MMLU-Pro/Olympiad/AIME24；AIME用temperature0.6的avg@32，其余temperature0 pass@1。主文SFT+GRPO均值文字63.1与表63.3不同，本页以表值为锚。

**泛化、泄漏与成本条件**: 模式选择只近似效率决策，同一模式内部仍会变长，不能把文中结构化MDP描述当对实际token数的严格定理。§4.3阈值变化方向文字与其概率判别条件不一致，未据此给出调参方向；未报告可通用端到端加速。

所读版本与段落：ACL 2026 · Findings official PDF; 正式PDF §3—4、表1/图2—5；Limitation

### dtsr

[When Is Thinking Enough? Early Exit via Sufficiency Assessment for Efficient Reasoning](https://aclanthology.org/2026.acl-long.1080/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 不更新参数；Qwen3-8B/14B/32B，τ100、k64；vLLM/continuous batching，temperature0.6/top-p0.95、16K最大输出，各集三次平均pass@1。检查本身是额外模型调用，不是只读已有一个logit。

**评估、规模、划分、指标、基线与预算**: 五类数学/科学主表，另LiveCodeBench及开放例子；§4.2收益部分来自异步continuous batching，而DEER同步基线会等待。对应正文未明确计时硬件/batch，不能把秒数跨论文或归因于单一评分机制。

**泛化、泄漏与成本条件**: 主要验证Qwen3；自我评分100不是经校准正确概率100%，低阈值会误停。未系统量化检查全部prefill/输出的累积token账；开放问题仅示例不能证明一般开放任务质量保持。

所读版本与段落：ACL 2026 · Main official PDF; 正式PDF §2—4、算法1、表1—3、图3—6；Limitations

### step-pruner

[Beyond Token Length: Step Pruner for Efficient and Accurate Reasoning in Large Language Models](https://aclanthology.org/2026.findings-acl.94/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: DeepScaleR-preview40K，DS-R1-Distill1.5B/7B；正式PDF设batch128、每题4rollout、T0.9/训练cap8000、lr1e-6、β0.001。arXivv3的lr0.001/β0.01已变化，不混作正式复现配置。

**评估、规模、划分、指标、基线与预算**: 四任务AIME24/GPQA-D/MATH500/GSM8K；lighteval/T0.6，每题一次生成。S*只是有限采样组内最小正确步骤数，不是题目的理论最少推理复杂度；AES综合量不等同实际延迟。

**泛化、泄漏与成本条件**: 段落边界可被合并操作规避；正文“mask所有错误步骤奖励”与Eq9对过长错误解仍施罚的表述有差异，具体实现需进一步核对。训练停止口径在摘要和方法/曲线描述不同；未独立实现算法，未从输出长度推导墙钟速度。

所读版本与段落：ACL 2026 · Findings official PDF; 正式PDF §3—5、表1—2、图3—5；arXiv v3对应§3—5用于版本差异对照

### entropyprune

[EntropyPrune: Matrix Entropy Guided Visual Token Pruning for Multimodal Large Language Models](https://aclanthology.org/2026.findings-emnlp.385/)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 冻结模型但需内部Q/K特征和模型相关ECL校准；LLaVA1.5、NeXT、Video-LLaVA、Qwen2.5-VL；A6000，PyTorch2.1.2/CUDA11.8。LLaVA/NeXT默认第二层，不保证所有架构同层。

**评估、规模、划分、指标、基线与预算**: 原指标各自保留后构造平均，区分视觉token删除率、后续LLM FLOPs和整卡峰值；表6同剪枝层比较选择器，剥离一部分层选择优势。

**泛化、泄漏与成本条件**: 谱熵是表征分散代理，不构成答案所需信息的严格边界；ECL经验最佳不等于理论证明所有任务可安全删。需白盒；不同版本/预算的最高保留率与加速不拼接，视觉编码和剪枝校准的全链路费用仍需另列。

所读版本与段落：EMNLP 2026 · Findings official PDF; 正式PDF §3—4.7、表1—6；Limitations；附录B.3

### tokenprobe

[On the Token Value Inequality in Efficient Reasoning](https://arxiv.org/abs/2609.33970)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: DeepScaleR40K，五个0.6B—8B骨干；训练4096、open模型评测8192。8×H10080GB，8B主训练约38h20m，不含失败探索/API评测。无额外线上控制器不等于训练免费。

**评估、规模、划分、指标、基线与预算**: AIME25/MATH500/AMC/Olympiad，另四类域外任务。S4.2明确主API行用soft2K提示、本方法hard8K；补充Gemini8K点可反超，不把摘要“击败旗舰”当同预算普遍优势；$0.10/M本地serving为作者估算非当前实付价。

**泛化、泄漏与成本条件**: 高可预测性可来自重复错误，NormLP与正确性可在训练改变后反转；高logp不是逐token逻辑必要性或因果价值证明。主表API比较同时改变budget和服务实现；不把输出均值相近当精确预算匹配。78页正文含附录只读主§2—5和指定S4/S8内容，未审计所有证明或附录。

所读版本与段落：arXiv 2609.33970v1; arXiv v1 §2—5、表1—2/图4—5；附录S4.2—S4.3、S8（含主PDF）

### vig

[VIG: Visual Information Gain as a Reward Signal for Multimodal Chain-of-Thought Compression](https://aclanthology.org/2026.findings-emnlp.219/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: Qwen3-VL-Thinking2B/4B/8B，2948条MMStar/MathVista/LogicVista，直接GRPO无SFT warmup；8×H20，500steps。静态图像与相同架构族为主要证据。

**评估、规模、划分、指标、基线与预算**: greedy/T0，每checkpoint一次解码，paired-bootstrap按item估区间，不含训练seed方差。六主任务与R1-Onevision/OCR/RealWorldQA分开。附录C区分population互信息与实测可为负的plug-in熵差；保留均值代理边界。

**泛化、泄漏与成本条件**: VIG衡量图像依赖而非视觉正确或反事实必要性；高分也可能来自自信幻觉，低分可能是必要计算，不能直接后处理删除低分句。附录G回本公式在固定额外GPU小时下N随吞吐率正比；作者随后“更快服务更快回本”的方向文字与公式不符。本页采用明确假设的公式，不报通用投资收益。跨架构泛化未建立，去图pass可分布外；单实例熵差不保证非负，未对全文理论证明作独立审计。

所读版本与段落：EMNLP 2026 · Findings official PDF; 正式PDF §3—4、表1—4；Limitations；附录C/F/G（并对照arXiv v2同节）

### verkv

[Verify Before You Fetch: Reliable KV Cache Compression for LLM Inference](https://arxiv.org/abs/2611.11319)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 无需模型参数训练；需要白盒KV、CPU完整缓存及定制内核。理论假设固定查询独立于最初采样、精确草图、收缩系数及取回顺序不依赖采样结果；实现只验证分母D，不是完整模型输出的概率正确保证。

**评估、规模、划分、指标、基线与预算**: 质量评测KVPress，三模型BF16，RULER4项各50题、LOFT5项各25题，32K/128K；系统评测为vLLM fork、单H100。表2每query-head决策/每KV-head步/每forward缓存读取，与表1每生成token字节分母分开；2-bit草图1.76%全缓存已计入驻留预算。

**泛化、泄漏与成本条件**: 完整KV仍存CPU，没有把整机缓存容量同时缩至GPU比例。部署草图近似误差未纳入证书；自回归自适应查询与固定查询理论假设亦须区分。greedy补取不证明全局最小传输；高压缩、长上下文和不同模型质量仍下降。无需CPU取回的query-head比例不等于整层免传输比例。

所读版本与段落：arXiv 2611.11319v1; arXiv v1 §3—5、表1—2、图3—6；定理条件与实现边界；非全部证明独立审计

### agent-compression-study

[Beyond Token Savings: A Systematic Study of Context Compression in LLM Agents](https://arxiv.org/abs/2609.32961)

**输入输出**: 文本/问题→压缩文本或潜在位置→答案

**训练来源、标注与预算**: 原模型不更新；默认同一Agent模型另调用摘要。mini-swe-agent，Qwen3.5-35B-A3B、Devstral-Small2-24B、GLM4.7-Flash；三次尝试，主比较100 SWE-bench Verified和40 Terminal-Bench，阈值扫描仅25/15子集。

**评估、规模、划分、指标、基线与预算**: SWE四A10080GB/并发16；Terminal四RTX A600048GB/并发4，vLLM BF16、T0.2、单输出cap4096。成功率包含超时失败；主资源比只对双方有数据且未达时间上限的配对任务，步数上限仍纳入。扫描图左右两部分超时纳入规则不同。

**泛化、泄漏与成本条件**: 估计输入成本=新输入+0.1×缓存输入+摘要输入，不含输出费用；缓存命中由prompt变化重建，Qwen实际关闭prefix cache，不能称测得的API账单/命中率。压缩触发用cl100k估算并不含chat-template；不同模型阈值经各自标定，无法把跨模型差异完全归因架构。35K运行并不代表35K独立任务。

所读版本与段落：arXiv 2609.32961v1; arXiv v1 §2—4、主要结果图；附录A.2—A.5（含A.3硬件与A.5资源/计费样本定义）

### astc

[In-Model Context Compression with Agentic Soft Tokens for Long-Horizon LLM Agents](https://arxiv.org/abs/2610.41291)

**输入输出**: 文本/问题→压缩文本或潜在位置→答案

**训练来源、标注与预算**: 不更新参数；主体冻结Qwen3.5-9B混合GDN-attention，需要内部状态、KV改写及模型特定保护规则。理论的条件KL依赖未被选择器统一控制的下游Lipschitz误差；不保证任意未来轨迹等价。

**评估、规模、划分、指标、基线与预算**: AppWorld、Office及八项客观QA，完整Agent轨迹统计包含辅助压缩调用的attention pairs。固定续写/单次commit实验控制轨迹后测局部影响，自主运行会产生不同轨迹，二者证据分开；未用pair数换算实测墙钟加速。

**泛化、泄漏与成本条件**: “soft空间包含hard空间”是表示能力陈述，不能证明实际ASTC经验质量最优；局部KL界不等于完整Agent成功保证。保护规则漏检、早层未压缩、混合架构依赖和阈值校准均限制迁移；对已训练外部压缩器的12—194×pairs/success含任务成功差，不能当同质量速度排序。

所读版本与段落：arXiv 2610.41291v2; arXiv v2 PDF §4—6、表1—3；条件定理及单commit/保护消融；未穷尽全部附录证明

### hikv

[HiKV: Hierarchical Importance-Aware KV Cache With Hardware Acceleration for LLM Decoding](https://doi.org/10.1109/TCSI.2026.3716602)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 无需参数训练，但按任务离线标定rI/rII满足<1%质量损失；FP16、batch1、prefill4096，四个0.5B—8B模型、LongBench十项子集。Verilog/Cadence16nm300MHz后布局估计，结合DRAMSim3/LLMViewer模拟，不是流片实测。

**评估、规模、划分、指标、基线与预算**: 任务敏感度允许的组合预算不同，如Mistral/TREC：H2O4×与HiKV8×在<1%损失条件比较；不是固定8×对全部任务都无损。跨工艺比较用DeepScaleTool归一到16nm。正式状态由IEEE页面、Crossref出版元数据交叉确认，作者稿模板“2015”不作发表年。

**泛化、泄漏与成本条件**: rI×rII更接近访问预算组合，不能直接把V行/K通道访问稀疏等同所有KV常驻字节同幅下降；在线排序、细粒度访存和元数据有成本。模拟系统速度、后布局硬件功耗和算法任务分数来源不同，不能替代GPU服务端完整请求实测；<1%标定依赖所选任务。

所读版本与段落：arXiv 2607.22389v1作者稿; 作者稿v1 PDF §III—V、表I—II、图17—19；硬件评估设置与§V.D；IEEE/Crossref仅用于发表核准

### efficiency-decomposition

[Beyond Accuracy: Decomposing the Reasoning Efficiency of LLMs](https://arxiv.org/abs/2602.09805)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 这是原始评测协议与实证研究，不是新压缩模型。25模型CogniLoad；14个共享开放模型跨GSM8K/ProofWriter/ZebraLogic，另12可见轨迹模型142800条；32,768为输入输出合并窗口。

**评估、规模、划分、指标、基线与预算**: CogniLoad状态更新/子句、GSM金步骤、ProofWriter深度、Zebra原子约束不是跨任务可直接相加的同一工作单位；无原生W时solver定义含参考正确答案与参考池。闭源只可统计暴露的输出token，不等于内部FLOPs或计费。

**泛化、泄漏与成本条件**: 完成不证明逻辑正确，截断定义受输出预算影响；参考求解器长度不是理论最少证明长度。可选zlib压缩率测词面重复，不测语义必要性；总体E0与逐题效率均值不同，不能互换。最新v2标题已改变，页面采用当前题名。

所读版本与段落：arXiv 2602.09805v2; arXiv v2 §3—5/§7、主要表2—4；公式定义与局限；未独立重跑全部142800条

### read-think

[Think More or Read More? A Token-Budget Theory of Reasoning with Shared Context](https://arxiv.org/abs/2610.23246)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 不训练模型参数，但要单Agent探测拟合，标定预算并非零。五个3B—12B开放模型、GSM8K/MATH500/MMLU-Pro/CSQA；前40%标定后60%评测，三seed、T1/vLLM。

**评估、规模、划分、指标、基线与预算**: 公平条件核心是每Agent可见上下文窗口，而非所有模型总GPU、总token或美元预算相同。peer revision可提高准确率上限0—6.7个百分点，初始轮投票理论不自动涵盖该收益。低预算地板效应与非地板单元分列。

**泛化、泄漏与成本条件**: 准确率随预算单调饱和为拟合假设；实际过度思考可能不单调。唯一最优性依赖额外形状条件，相关错误也不必恒定。“多读少想”的结论限定共享窗口约束和当前通信设置，不证明所有多Agent都劣于单Agent。仅阅读主要理论陈述及主实验，未独立审计全部39页证明。

所读版本与段落：arXiv 2610.23246v1; arXiv v1 §3—5、表2及980 matched-cell结果；定理假设与局限

### longspec

[LongSpec: Long-Context Lossless Speculative Decoding with Efficient Drafting and Verification](https://aclanthology.org/2026.acl-long.83/)

**输入输出**: 提示/前缀→草稿候选及验证→生成回答

**训练来源、标注与预算**: 冻结目标、训练草稿，SlimPajama6B→Prolong64K子集→自建长SFT，8×A10080GB；草稿缓存常量不表示目标完整缓存也常量。数据准备和目标前向费用存在。

**评估、规模、划分、指标、基线与预算**: 单A10080GB/FP16；五个较长输出LongBench子任务、T0/T1，短输出QA刻意未纳入主要速度比较。QwQ最长32K；批量扩展1—8单列。MagicDec在大batch可改善，低batch结果不推广全部吞吐服务。

**泛化、泄漏与成本条件**: 无损来自标准目标验证/拒绝采样和注意力精确合并，不意味着每次样本字符串相同或模型答案必然正确。需专门训练草稿及decoder-only结构；目标完整KV仍增长，短输出场景TTFT可能主导，论文主要工作负载不能直接覆盖。

所读版本与段落：ACL 2026 · Main official PDF; 正式PDF §3—4.5、表1—3/图5—6、Limitations；arXiv v4附录D训练/硬件配置

### spide

[SPIDE: Serial and Parallel Intertwined Speculative Decoding](https://aclanthology.org/2026.findings-acl.1040/)

**输入输出**: 提示/前缀→草稿候选及验证→生成回答

**训练来源、标注与预算**: 无需更新参数但在线预热约500draft token和概率标定；不是免费已知接受率。六对草稿/目标模型，默认greedy；四RTX3090服务器，资源分配依模型对而异。

**评估、规模、划分、指标、基线与预算**: MTBench/GSM8K/HumanEval，论文Cost只统计target forward-call次数相对SD，不是美元、FLOPs或GPU小时；不同表速度和调用成本的分母不同。首次时间只确认官方2026-07月份，未确认更早预印本。

**泛化、泄漏与成本条件**: 置信度乘积是在线接受代理，相关token、分布漂移和有限bin样本可影响预测；不能称严格校准后验。并行草稿和target会争抢算力/显存；保持分布的token验证与减少token总数是两件事，不能直接把速度比换成账单比。

所读版本与段落：ACL 2026 · Findings official PDF; 正式PDF §3—4、算法、表1—4；模型与指标设置；未独立执行实现

### sv

[Speculative Verification: Exploiting Information Gain for Speculative Decoding](https://aclanthology.org/2026.findings-acl.1809/)

**输入输出**: 提示/前缀→草稿候选及验证→生成回答

**训练来源、标注与预算**: draft和target不改结构，companion可现成、微调或量化，但新增模型/缓存和概率、耗时剖面。正式版扩为104个三模型组合、五个13—72B target及七类任务；arXiv摘要九组合三任务已不是正式主实验规模。

**评估、规模、划分、指标、基线与预算**: vLLM/cudagraph全基线、Azure A100多环境，LayerSkip用四A40；非greedy按各family采样。512样本建剖面、128—256测试且去重；SpecBench按task10%剖面90%测试。EAGLE3批量>1以tree width1比较，需保留实现条件。

**泛化、泄漏与成本条件**: 接受概率估计与goodput最优依profile和假设，不保证任意工作负载最优；多模型内存/资源重叠可能改变瓶颈。companion信息增益在所测90组合为正，不构成“共享部分训练数据必有正增益”的普遍定理。正式作者Dogyeong Yun与arXiv拼法不同，书目按官方名单。

所读版本与段落：ACL 2026 · Findings official PDF; 正式PDF §4—7.5、表1—3；arXiv v2附录A.1—A.3模型/数据/硬件；以正式版104组合为主

### confspec

[ConfSpec: Efficient Step-Level Speculative Reasoning via Confidence-Gated Verification](https://aclanthology.org/2026.acl-long.1221/)

**输入输出**: 提示/前缀→草稿候选及验证→生成回答

**训练来源、标注与预算**: 无额外外部judge模型，不代表免target生成或免草稿验证。DeepSeek1.5B/32B和Qwen3 1.7B/32B，默认γ0.9；三H200（target TP2+draft1）、vLLM0.10.1。

**评估、规模、划分、指标、基线与预算**: AIME24/AMC23/MATH500/GPQA/HumanEval，每题T0.6采16次算pass@1均值；DeepSeek输出cap32K、Qwen37K。Fig1高置信子集对target verifier的一致率81%/87%仍非100%，该target判定也不等于真逻辑正确。

**泛化、泄漏与成本条件**: 论文“matching distribution up to verification errors”不能替代严格分布保持；候选target步骤仍生成，节省主要是部分判别而非全部目标前向。正式作者名单Siran Liu/Zane Cao/Yongchao He与arXiv两人版本不同；arXiv编号2602却提交史Jan28，保留主源记录并显式说明。表2/3target均值及AIME小数不一致，不把其精度声称当统计等价检验。

所读版本与段落：ACL 2026 · Main official PDF; 正式PDF §4—5、算法1、图1、表2—4、Limitations；arXiv日期/作者仅作版本溯源

### dart-decoding

[DART: Low-Latency Parallel Drafting with Continuity-Aware Tree Pruning for Speculative Decoding](https://aclanthology.org/2026.emnlp-main.492/)

**输入输出**: 提示/前缀→草稿候选及验证→生成回答

**训练来源、标注与预算**: 冻结target，训练FC/decoder/LMhead及MASK，ShareGPT+UltraChat约280K例、3epochs、lr2e-5、context6400；默认d8、每位置25候选、beam20、树59节点。8×H20-3e/900GB服务器，默认推理batch1；单层草稿不能概括整机资源。

**评估、规模、划分、指标、基线与预算**: Qwen3 1.7B—32B及Llama2-7B，七任务含MTBench/HumanEval/Math500/LCB，主要T0、部分T1。主表个别速度1.84×与3.45×超出文中2.03—3.44的概括区间，引用具体模型点。与视觉token剪枝同名DART分开。

**泛化、泄漏与成本条件**: 单次前向次数不随horizon增长，不意味着计算量/内存绝对常数；候选树与N-gram访问仍需时间和CPU内存。精确分布保持来自目标验证而非N-gram语义等价。主要batch1结果不推断大并发服务收益；首次时间只确认EMNLP官方2026-10月份，未补造日期。

所读版本与段落：EMNLP 2026 · Main official PDF; 正式PDF §3—5、表1—4/图5；附录B—D训练/树设置/运行内存；未独立训练复现

### specextend

[SpecExtend: A Drop-in Enhancement for Speculative Decoding of Long Sequences](https://aclanthology.org/2026.findings-acl.2153/)

**输入输出**: 提示/前缀→草稿候选及验证→生成回答

**训练来源、标注与预算**: 无需新增训练，仍依赖已有草稿模型/权重；Vicuna/LongChat7B+68M或EAGLE，另Llama3.1-8B/EAGLE3。单A10080GB；主摘要生成256token/T0，AIME最长32K/T0.5。

**评估、规模、划分、指标、基线与预算**: 主表2、另方法对照表3、各组件表4为不同设置，不拼接；表5Llama/EAGLE3在16K相对原SD2.84×但相对AR2.36×。128K仅报告tok/s，部分AR OOM时不补造速度比。

**泛化、泄漏与成本条件**: 压缩的是草稿KV，不能把目标完整缓存也算同比缩小；缓存检索/更新和末层显式attention并非零成本。标准target验证可保留目标分布但不减少最终输出token；主语料较旧、短输出与高batch迁移需单独验证。表2和表3部分同标签工作点不同，保留各自原数不合并排名。

所读版本与段落：ACL 2026 · Findings official PDF; 正式PDF §3—4.5、算法与表1—6、图6；主要消融与极长输入OOM边界

### condensevlm

[From Saliency Ranking to Evidence Preservation: Visual Token Condensation for Efficient Multimodal Reasoning](https://aclanthology.org/2026.emnlp-main.771/)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 冻结模型、不额外训练；需视觉特征、显著性和空间位置。1−1/e是精确greedy对覆盖项的保证，实际MMR代理不自动继承；局部失真界假设语义/位置平滑，也不是完整MLLM正确性保证。

**评估、规模、划分、指标、基线与预算**: 六MLLM家族、通用/OCR/grounding/video；异质指标按相对未压缩得分平均，不是统一accuracy。表7总评测时间与单次latency分开，prefill栏原标0.5ms不外推为完整TTFT；表18明确全阶段计时。

**泛化、泄漏与成本条件**: 精确覆盖目标、代理选择算法及局部数值界是不同对象；上下文保留比例的最佳值任务相关，grounding偏向更少背景。基线出处按论文引用不重新认证其会议；早期OpenReview同简称稿不另计论文，也不据under-review页称ICLR录用。28页只读主§3—4和指定表14—19，不称所有证明已审。

所读版本与段落：EMNLP 2026 · Main official PDF; 正式PDF §3—4.5、表1—7、图4—5；附录表14—19尤其表18阶段计时

### vtc-bench

[Are We Using the Right Benchmark: An Evaluation Framework for Visual Token Compression Methods](https://aclanthology.org/2026.acl-long.195/)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 原创评测框架，不是综述或新压缩模型。主Qwen2-VL7B，另LLaVA-OV7B；四压缩方法、八数据集、75%—99%删除。downsample线性倍率D满足1/D²=保留率，仅适用于支持动态分辨率的模型。

**评估、规模、划分、指标、基线与预算**: Qwen maxpixels2408448/min3136，分辨率与token数匹配；原图可答性和降采样可答性都依filter/预算/评分器，跨预算的Group A并非同一题集。APRR平均相对得分，原文未以全链路延迟比较方法。

**泛化、泄漏与成本条件**: 按降采样失败选择测试集会使该基线条件正确率归零，这是有意的诊断取样；需同时保全体结果、子集大小和跨filter稳健性，不能当普遍无偏排行榜。过滤了原图答错和易例，分数不估计部署总体成功率；细粒度任务压缩优势不能推出所有低分辨率可答题无价值。

所读版本与段落：ACL 2026 · Main official PDF; 正式PDF §3—4.2、表1—4、图2；arXiv v3仅定位版本/作者资源

### vskip

[Chain-of-Thought Compression Should Not Be Blind: V-Skip for Efficient Multimodal Reasoning via Dual-Path Anchoring](https://aclanthology.org/2026.acl-long.887/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 需完整teacher轨迹、正确性过滤、attention提取及LoRA，冻结骨干；Qwen2-VL2/7/72B和LlamaVision11B，8×RTX3090服务器。未把未报告的teacher/LoRA总费用当零，也不假定所有模型单卡容纳。

**评估、规模、划分、指标、基线与预算**: DocVQA质量是ANLS而非准确率；主γ实为目标保留率，ActRatio实际长度比例。Eq2写γ|C|而§3.4/算法写保留1−γ，非0.5点含义不一致，采用原始长度与表点。附录声称split细节但附录B主要是指标定义，训练/测试样本数未明确。

**泛化、泄漏与成本条件**: 跨模态attention当互信息下界需要额外密度比条件；文中未把实际注意力校准成可核MI，不据代理保证必要性或事实正确。动机对视觉词高/低PPL的描述、算法文字conditioning与Eq4不完全一致；保留可核计算规则不强行消解。原始预印本Jan20首发，第三方Mar日期不替代主源；与Visual-Skip2606.08511同名工作区分。

所读版本与段落：ACL 2026 · Main official PDF; 正式PDF §3—4.3、表1—3；附录A.1算法/B.1—B.2指标；arXiv仅日期/版本核查

### k-token-merging

[Compressing Sequences in the Latent Embedding Space: K-Token Merging for Large Language Models](https://aclanthology.org/2026.emnlp-main.19/)

**输入输出**: 文本/问题→压缩文本或潜在位置→答案

**训练来源、标注与预算**: 主Qwen2.5-0.5B，LoRA r4/α16，encoder三层MLP；tree和Amazon各2.45M训练/50K测试，tree另19.6—34.6M curriculum样本；Python CommitPack50.4K/5K。训练/骨干适配成本不可省略。

**评估、规模、划分、指标、基线与预算**: 各方法在压缩输入上单独LoRA，部分树baseline引前文单次值；长度预算不完全同量。P–L F1为质量与删长比例调和均值，会给无压缩基线0，不作主要质量判断。主文94%计算估计来自K4的attention n²缩放及短输出假设，不是实测整模型FLOPs减少94%。

**泛化、泄漏与成本条件**: 所有输入embedding参与合并不等于信息无损；固定局部组和已训练reader需重新验证跨任务/骨干迁移。更大batch显存可下降是作者预期而非当前测得；不能用小模型消融的26.6%减显存覆盖7B主表增显存。

所读版本与段落：EMNLP 2026 · Main official PDF; 正式PDF §3—4.8、表1—5；主文脚注1理论估计；输出不压缩边界

### selfbudgeter

[SelfBudgeter: Adaptive Token Allocation for Efficient LLM Reasoning](https://aclanthology.org/2026.findings-acl.1063/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: DS-R1-Distill1.5B/7B，3630条冷启动（1500 GSM+1500 MATH+630 s1）一epoch，再STILL3约30K做三epoch GRPO。双A40用于SFT/推理、双A10080GB用于GRPO；含完整原始rollout及答案核验成本。

**评估、规模、划分、指标、基线与预算**: T0.6，三次不同seed评测均值；L1为prompt预算、E1硬截断，本方法自报预算，比较接口不同。reward正确最小值高于错误最大值是设计约束，不能保证优化后所有分布准确率不下降。

**泛化、泄漏与成本条件**: bmax是模型采到的正确解上界，不是题目理论最少预算；推理时不需要事先知道正确答案，但训练标签要知道。先给预算/强制prefill控制是显式预算接口，与LAPO忽略外部预算指令的“内化”并非同一种可控目标；未报告完整墙钟曲线则不由token直接推速度。

所读版本与段落：ACL 2026 · Findings official PDF; 正式PDF §3—4.6、表1/图3；附录A.1—A.2；arXiv v6仅版本定位

### hab

[Thinking Economically: A Hierarchical Framework for Adaptive-Complexity Reasoning in LLMs](https://aclanthology.org/2026.findings-acl.1965/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: Qwen2.5-7B/Llama3.1-8B，双A80080GB，LoRA r16；stage1五epoch/stage2三epoch、最大seq512。MATH500先按teacher可答性筛选后233/77/78 train/val/test；GSM抽2000后1007/434/462，不是完整标准测试集。

**评估、规模、划分、指标、基线与预算**: PPL只在训练数据准备；推理保留问题router与步数范围提示。局部斜率称Pareto probe不等于实际求得全局Pareto最优；Fisher梯度代理不证明每token因果必要。

**泛化、泄漏与成本条件**: teacher可答筛选和小样本使结论适用范围缩窄；采样最少正确步骤不是客观最少推理深度。固定类别消融改变实际总token，不能将差值全部归因动态分配；所测局部范围不支持所有budget控制比RL普遍优越。

所读版本与段落：ACL 2026 · Findings official PDF; 正式PDF §3—4.3.2、表1—3/图4；训练/数据划分细则；arXiv v1核首发记录

### anysearch

[One Policy, Any Budget: Internalizing Budget-Aware Search via Reinforcement Learning](https://aclanthology.org/2026.findings-emnlp.1857/)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: Qwen2.5-7B/Llama3.1-8B/Qwen3-4B、GRPO/Slime，NQ+Hotpot，Wikipedia2018+E5 top3；8H80080GB节点，训练B≤5。表7单run500steps：328GPUh对SearchR1320/StepSearch336，非训练免费。

**评估、规模、划分、指标、基线与预算**: 三次独立评估；预算单位是搜索call，工具耗尽仍可继续reason。ZeroSearch无检索时用maxturn=B+1对齐，工具预算含义不同；固定策略可以在推理变cap，K预算需K训练run是作者设定对照，不是所有方法必需。

**泛化、泄漏与成本条件**: 没有实际收费/完整墙钟验证时，不把每call更少转成同幅费用和速度；调用返回token量与缓存会改分母。单一wiki/dense-retrieval环境未证明网页动态工具、异质价格与超长轨迹泛化；标题any budget限定测试范围。

所读版本与段落：EMNLP 2026 · Findings official PDF; 正式PDF §3—4、表1—3/图3—5；附录A表7训练GPUh、A.3 token口径；arXiv首发补核

### lapo

[From Discovery to Internalization: Length-Adaptive Policy Optimization for Efficient Reasoning](https://aclanthology.org/2026.findings-emnlp.1797/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 两个1.5B骨干，10K数学（6K DeepScaleR+4K MATH），两阶段各三episodes、4K训练，测试统一32768；4A800环境。M和正确性来自训练rollout，非免费oracle；不把“自然长度分布”当内在题目难度真值。

**评估、规模、划分、指标、基线与预算**: MATH/Olympiad每题4次，AIME/AMC32次，Pass@1为采样正确率均值，非Pass@32。减少反思关键词和oracle长度相关是行为证据，不证明内部形成可识别预算表征或真实逻辑必要性。

**泛化、泄漏与成本条件**: 中位数依赖采样策略、能力和题型；窗口4K训练后32K评测的迁移不等于任意更长推理无损。核心两个1.5B数学模型；主文节省部署能耗是推断，不能用token直接认定实测能源减少。精确预算内化与用户可控制性需要分别评价。

所读版本与段落：EMNLP 2026 · Findings official PDF; 正式PDF §3—5.5、表1—4、Limitations；未穷尽21页附录

### compressagent

[Control Under Compression: Reliability Frontiers for Tool-Using Agents](https://arxiv.org/abs/2608.01056)

**输入输出**: 文本/问题→压缩文本或潜在位置→答案

**训练来源、标注与预算**: 不改agent参数；GLR/OAC渲染用冻结Gemma4-12B，gold义务和测试任务不参与压缩修复。九ACC×25测试=225，45开发，三固定Qwen API；15,525 logical runs，LLMLingua子集只两endpoint。

**评估、规模、划分、指标、基线与预算**: 675 Full共享，主13,500、LLMLingua1350；基础设施重试物理记录纳入费用，格式/环境失败与OAC BestEffort纳入无条件成功率。hierarchical bootstrap按ACC再task，独立顶层单位只有9，不把15525当独立情境。

**泛化、泄漏与成本条件**: WORR由OAC自己优化，只是内部探索相关r.669，不作跨方法语义保真或因果证明。Bmin可行不保证抽取完整、执行成功或安全。全为英文静态ACC和模拟工具，无真实邮件/文件动作；不同固定endpoint差异不是纯参数scale。LLMLingua GPT2特定配置解析失败不推所有LLMLingua2或新版都失败。

所读版本与段落：arXiv 2608.01056v1; arXiv v1 PDF §III—VI、表I—III/图2—5；确认性与探索性区分、资源/重试规则

### attncompress

[AttnCompress: Dynamic Attention-Guided Trajectory Compression for Software Engineering Agents](https://doi.org/10.1145/3832149)

**输入输出**: 文本/问题→压缩文本或潜在位置→答案

**训练来源、标注与预算**: 无需参数训练；Qwen3-4B proxy、Trae-Agent，8A100环境。SWE100验证调参、200测试（AgentDiet相同列表），不是完整500；三后端主表，QwenCoder五次重复另列。费用把本地proxy按官方API单价估价，含缓存输入折扣。

**评估、规模、划分、指标、基线与预算**: 逐实例累加agent输入/输出后平均，PStep只成功子集；不能把PPL边界代理当语法解析器保证。表6 4B analysis530.87秒、8B384.13，后文“4B更低”反向，且与Fig4计时不同，不称proxy尺度单调或已统一解释。

**泛化、泄漏与成本条件**: attention相关不证明信息必要性，漏掉路径/错误会失败；prefix静态仅在普通步，refresh仍失效缓存。正式状态据出版方注册元数据及作者排版稿，未称已比对ACM在线正式正文。PPL阈值符号/具体边界规则和表6文字冲突保留，源码未独立审计。

所读版本与段落：arXiv 2609.08318v1作者排版稿; arXiv v1 PDF §3—5.3、算法1、表1—7/Fig4；Crossref出版元数据

### teva

[Token-Efficient VLM: High-Resolution Image Understanding via Dynamic Region Proposal](https://openaccess.thecvf.com/content/ICCV2025/html/Jiang_Token-Efficient_VLM_High-Resolution_Image_Understanding_via_Dynamic_Region_Proposal_ICCV_2025_paper.html)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 四阶段：595K对齐、4M SO适配vision、4M SO+1M ShareGPT整模、4.17M指令；SO由caption文本生成约8M QA再检测过滤。vision/adapter/LLM有阶段性解冻，非免训练即插即用；两proposal组件也需推理。

**评估、规模、划分、指标、基线与预算**: V*/MMERealWorld及八通用任务；样本TEVA原分辨率、其他模型默认最大分辨率，跨模型/训练数据不同不作纯压缩因果排名。主文单A100例5K图2.5秒仅特定示例，不推全部请求；主PDF无完整训练GPUh。

**泛化、泄漏与成本条件**: 文本密集且信息均匀时无明显ROI可优先，作者承认优势受限；主体提议或检测漏检可能丢关键区域。正文称减少至144patch但同表80动态+81静态=161，保留算术不一致不改原表；首次时间仅官方2025年，不从会议月猜首发。

所读版本与段落：ICCV 2025 official PDF pp24147—24158; ICCV正式PDF §3—4.4、表1—4

### foveated

[Foveated Compression: Selective High-Resolution Preservation for Token-Efficient VLMs](https://arxiv.org/abs/2610.07729)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: merger以冻结teacher自生成答案行为蒸馏，selector却需九区域穷举任务评分/GT与tie-aware监督；不能把全方法称无标签。视觉encoder仍完整高分辨率执行一次，训练辅助开销非零。

**评估、规模、划分、指标、基线与预算**: 几何对齐尺寸可被252整除，短答案greedy最多16；MME/28宏平均。19.82%与20.99%并非严格相同实际token，2×resize24.57%另列。78.5%九动作全tie，随机命中winner约40.65%而非1/9。

**泛化、泄漏与成本条件**: prefill-free failure probe AUC.5239、第一token后entropy.7651（OOF .5476/.8072），是失败预测不是区域优选；后者已经支付LM计算，不能免费给selector用。无墙钟/FLOPs实测，不据token量宣称E2E更快。作者arXiv/README声称NeurIPS2026 VLM4RWD Workshop，官方活动存在但该项未确认该论文录用清单，保预印本；绝非NeurIPS主会。一个骨干、粗K1动作与高度tie限制泛化。

所读版本与段落：arXiv 2610.07729v2; arXiv v2 PDF §3—5、表1—3、merger/selector与matched probe；作者固定commit README资源身份

### visual-skip

[Look Less, Reason More: Block-wise Attention Skipping for Efficient Multimodal LLMs](https://arxiv.org/abs/2606.08511)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 免参数训练但需逐任务20-shot完整/干预LM前向校准；跨MME→OCR等域迁移会损失，不能把一个全局路径视作所有任务免费通用。VIG在此是KL间隙，区别前文VIG-RL奖励。

**评估、规模、划分、指标、基线与预算**: LLaVA/NeXT7/13B与Qwen2.5VL7B九任务，平均为相对任务分。表2FastV叠加MMB63.8→63.4、GQA60.4→60.1，不能照抄“所有九任务提高”。N19是所测工作点，N32平均91.08%。

**泛化、泄漏与成本条件**: 单层KL分数和的选择不提供联合跳层误差或最终答案保证；多seed趋势稳定也不证明数据集不变量。输出均值略升未给统计显著性，不称已证明regularization因果。Eq6视觉bypass写LN(HV)+HV，Eq7文本式缺原基线显式残差；保留公式口径，不假定等同普通identity实现。与输出CoT的V-Skip2601.13879为不同论文。

所读版本与段落：arXiv 2606.08511v1; arXiv v1 PDF §3—4.5.5、表1—5、图4—7；20-shot域迁移与复杂度边界

### semgeo

[Semantic-Guided Geometric Decoding for Token-Efficient Visual Grounding](https://arxiv.org/abs/2611.22577)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: Qwen3VL2B两阶段SFT+GRPO，配置数据10.40M/4.47M/100.13K annotation records，60k/15k/1.3k steps；SFT24GPU、GRPO8GPU。Gaussian coordinate CE联合训练LM与decoder；GRPO用类别内一对一匹配F1/IoU/grid reward，非免训练外挂。

**评估、规模、划分、指标、基线与预算**: 三run均值、计时SD，单GPU/batch1，生成时间含几何decoder；mean per-image boxes/s并非总boxes/总时间。保留输出框数不同（vLLM8.46 vs Qwen4.54），报告recall与F1，不能按每框恒定长度推效率。

**泛化、泄漏与成本条件**: 主要任务为专门grounding，输出格式重构不是通用语言CoT压缩；基线尺寸/训练不同，同2B坐标风格消融只在COCO另训，不能把全部收益归因少token。表IV Gaussian对onehot F1@mIoU+0.74，网格32×32对共享token+5.33，来自独立单数据训练协议；不混主多任务模型表I高分。保全部visualtokens，仅输出几何省串行步骤。

所读版本与段落：arXiv 2611.22577v1; arXiv v1 §III—IV、表I—V、图3—4；训练与native vLLM/Transformers分开

### stateful-hybrid

[Stateful Token Reduction for Long-Video Hybrid VLMs](https://arxiv.org/abs/2603.00198)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 共同SigLIP2视觉与四阶段流程，对比NemotronNanoV2VL12B和Qwen3VL8B。95K对齐、约12.5M SFT、LLaVAVideo长上下文、EAGLEVideo110K减token适配；分别报告免额外finetune与训练后。非两个参数量相同模型的纯架构因果试验。

**评估、规模、划分、指标、基线与预算**: VideoMME无字幕、LongVB、LVBench；25%是深度预算/remaining ratio而非删25%。训练128frame对基线最多96可能影响准确率。Qwen表3 50%平均62.49→61.41已降1.08，正文称50%提高不符均值。

**泛化、泄漏与成本条件**: 表1 baseline TTFT2.26s与正文/表3 4.65s、表5×1.9与4.65/1.21不一致，引用明确E2E和表3原数，不静默改表。部分去decay仍不达基线，不能照抄全部匹配或超过。state信息探针可解码并非所有问题必要信息都保存或严格无损；参数规模/训练最大帧不同。摘要3.8—4.2×仅LLM prefill，不推全请求同幅。

所读版本与段落：arXiv 2603.00198v2; arXiv v2 PDF §3—4.5、表1—6/图2—3；表8—9只按主文描述定位，不称完整附录已审

### offpolicy-sd

[Recovering Off-Policy Supervision for Speculative Decoding](https://arxiv.org/abs/2609.38795)

**输入输出**: 提示/前缀→草稿候选及验证→生成回答

**训练来源、标注与预算**: Qwen3VL8/4B与Qwen3-4B，固定ALLaVA/ShareGPT4V等数量或UltraChat，统一text-only DFlash初始化；三epoch主比较。IRA需R14，廉价ALR单独可R4；目标rollout属于训练成本。

**评估、规模、划分、指标、基线与预算**: 视觉每域前100prompt、生成cap256；MAT含每轮一个targettoken，任务间几何均值再跨replicate。8B MAT在A6000、表1速度H100，不能从不同卡绝对时间拼曲线。T0/T1分列；主评价接受与速度，并非减少最终回答token或数学准确率提高。

**泛化、泄漏与成本条件**: greedy rollout标签匹配greedy被验证路径，T1改善为实测而非该标签论证自动保证；有限任务/短cap不推广所有长CoT。浮点tree轨迹硬件差异保留，未独立核验exact sampling实现。MAT不是E2E唯一决定量；计时与训练摊销必须一起报告。

所读版本与段落：arXiv 2609.38795v2; arXiv v2 PDF §3—5、表1—5、图1—4；主训练时间与slot-control；未穷尽附录/无复现

### transprune

[TransPrune: Token Transition Pruning for Efficient Large Vision-Language Model](https://openaccess.thecvf.com/content/CVPR2026/html/Li_TransPrune_Token_Transition_Pruning_for_Efficient_Large_Vision-Language_Model_CVPR_2026_paper.html)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 免参数训练，需模型内部module输入输出和指令query/K；A10040GB，静态层/预算设置。不能从表征变化观察证明每token语义必要或无位置偏差。

**评估、规模、划分、指标、基线与预算**: 八图像+两视频任务，LLaVA/NeXT/Qwen2.5VL。MME用perception1506基线，不能与其他论文P+C1862/2310直接排。TFLOPs、逐层finaltokens和全程处理token总量分别记录。首次arXiv2025-07-28，README7月15新闻不替代。

**泛化、泄漏与成本条件**: 24最终视觉token不表示所有层仅24，也不表示LLM输入一开始删95.8%。TTV-only TextVQA58.2→50.9说明attention外新信号非通用充分替代。式7末项O(sd)省略token维度，真实TTV仍逐token处理；不据该简写声称开销与token量无关。Figure3“magnitude更接近原token”文字与norm比值高得分不同，按公式记录不强行解释。

所读版本与段落：CVPR 2026 · Main official PDF; CVPR正式PDF §3—4.3、表1—13（3—8页）；arXiv v2 §3—4辅助核对，日期/版本和作者README

### if-prune

[IF-Prune: Information-Flow Guided Token Pruning for Efficient Vision-Language Models](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_IF-Prune_Information-Flow_Guided_Token_Pruning_for_Efficient_Vision-Language_Models_CVPR_2026_paper.html)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: InternVL2.5-1B作guide，轻MLP/先验并LoRA一epoch适应latent输入；训练每例两次小模型forward，部署一次。guide跨InternVL26/8B复用要求视觉编码架构一致，不是任意异构免训迁移。

**评估、规模、划分、指标、基线与预算**: greedy/zero-shot八单图任务；guide从原输入估后验而非部署读取gold答案。Score ratio混异质指标且表5七项91.19与主表八项95.44不同口径，不互换。表5GQA65.53与表1 63.53不一致，保留。

**泛化、泄漏与成本条件**: KL-to-prior是正则与排序代理，不是每token对答案的因果边际互信息；mean gate只约束相对输入偏移，不能单独保证variance或完整KL有界。§4.6 β公式τmax−(τmax−τmin)min(1,s/γ)由大到小，文字却说先弱后强；实现/表差未审，不默改。需要guide与训练，95%token删除不等40%实测E2E提速。

所读版本与段落：CVPR 2026 · Main official PDF; CVPR正式PDF §3—4.6、表1—5、图2—5；3—8页main，无独立SI

### zoo-prune

[ZOO-Prune: Training-Free Token Pruning via Zeroth-Order Gradient Estimation in Vision-Language Models](https://openaccess.thecvf.com/content/CVPR2026/html/Kim_ZOO-Prune_Training-Free_Token_Pruning_via_Zeroth-Order_Gradient_Estimation_in_Vision-Language_CVPR_2026_paper.html)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 免训练/校准，准确率4A6000；NeXT为projector额外rank128因式化，计时单L40S。代理是投影局部Jacobian响应，visionencoder排序Spearman仅.55/.49，不是答案因果敏感性相等证明。

**评估、规模、划分、指标、基线与预算**: 主表七或九任务的相对均值，不是同一准确率。乘法融合NeXT160平均95.4对加法93.8，但个别单项并非全赢。计时GPU L40S与主准确率4A6000分开；m方向对每token有额外projector评估。

**泛化、泄漏与成本条件**: 命题O(h²)需更强光滑/Taylor余项条件，正文只写differentiable不足；实现单位球方向与命题未归一Gaussian也不同，不外推为任务信息保持界。不使用query并不保证所有问题相关细节；稠密图像/OCR仍降。官方CVPR2026主会与arXiv2025首发分别记；作者project入口，方法源码repo未确认不链接基础项目凑数。

所读版本与段落：CVPR 2026 · Main official PDF; CVPR正式PDF §3—4.2、表1—4/图2—7、算法1/命题3.1；arXiv v4辅助方法核对，未穷尽证明附录

### dynakv

[One Size Does Not Fit All: Token-Wise Adaptive Compression for KV Cache](https://aclanthology.org/2026.emnlp-main.524/)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: RedPajamaV2样本128Mtoken继续训练、8GPUh，α19/32/50×平均soft保留率平方；H200训练评测。推理保留率实测WikiText2平均，按α训出不同模型，不是严格每请求预算cap。

**评估、规模、划分、指标、基线与预算**: 16LongBench、多项RULER4K—32K、五短任务与PPL；表6 Snap1024+Dyna47%约5.9%预算，LB28.88对Full30.44（约94.9%）；新生成cache增长与不同域retain需另外测。

**泛化、泄漏与成本条件**: 方法强于被比较的低秩baseline不表示接近完整cache，尤其Qwen/极压缩；Qwen Matryoshka因逆Cayley NaN未列，不把缺项算胜出。U继续训练未给全局正交/条件数保证；保留全部token只压channel，token数不变。PCA能量集中和显著词单例不是对语义必要性的形式证明，128M训练与投影额外参数成本保留。

所读版本与段落：EMNLP 2026 · Main official PDF; EMNLP正式PDF §3—5开头、表1—6/图2—4，3—8页；未称所有appendix已审

### anchorkv

[AnchorKV: Training-Free KV Cache Compression via Joint Coverage Diversity and Semantic Importance Scoring](https://aclanthology.org/2026.emnlp-main.2428/)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 免参数训练，KVPress pureprefill、相同模型权重；Llama3.1-8B/Qwen2.5-7B/Qwen3.5-9B、10/20/30%留存。query-agnostic指未来decodequery未知，仍读取当前prefillcontext，不是完全无query计算。

**评估、规模、划分、指标、基线与预算**: LongBench16任务；表5coverage proxy dissim-only .905高但score41.51，hybrid .898/50.09（S4096），几何覆盖非质量充分条件。复用压后cache贯穿decode，不是query时重算或严格无限长度内存上限。

**泛化、泄漏与成本条件**: 局部anchor距离为set-level minmax coverage代理，均分块是稳健性选择非最优性定理；方差论证需要相邻误差相关假设，未穷尽附录证明。总预算若不足74保护token，max(剩余,0)仍保74，算法不保证任意极低cap；仅主测范围，短序列保护重叠也需实现处理。作者正文称未来发布，当前方法源码未确认。

所读版本与段落：EMNLP 2026 · Main official PDF; EMNLP正式PDF §3—4.5/Limitations、表1—6、算法1，3—9页；未穷尽附录A理论

### dual-phase

[A Reward-Guided Dual-Phase Framework for Adaptive Inference-Time Reasoning](https://aclanthology.org/2026.findings-acl.511/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: GSM约7.5K与MATH12.5K题各400K合约800K样本，生成/五续写验答，Qwen2.5-32B PRM finetune；7B PRM消融。不改generator也仍需reward训练和每候选打分，PRM输出“+/-”概率并非真实成功率校准。

**评估、规模、划分、指标、基线与预算**: 主GSM完整测试/MATH500，统一planexec格式与同reward给有verifier基线；不同任务用Llama3或3.1以能力适中，不能混为一个固定骨干。GSM约80%步触发早停，MATH约5%，收益与难度异质性有关。

**泛化、泄漏与成本条件**: reward侧FLOPs主配置<生成的1/10仅所测设置，仍加总且PRM32B的权重显存/训练和实际latency未计成免费。FLOPs表不等完整实测E2E延迟/价格。五rollout至少一正确是可达性标签，未证每步逻辑正确；数学结论不能直接外推代码测试无泄漏。正文code另附录，此轮不称已审全部代码实验。与视觉SD的DREAM及旧DART同名异义区分。

所读版本与段落：ACL 2026 · Findings official PDF; ACL Findings正式PDF §3—5.4.1、表1—5/图2—4，3—9页

### madara

[To Isolate or to Score? Model-Adaptive Assessment for Cost-Efficient Multi-Agent RAG](https://arxiv.org/abs/2606.25191)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: 不训LM参数；五7—9B模型、n100校准、三agent评10文档取top5，bf16/vLLM、A100/RTX8000、T.6。RSC自身无gold，但附录E明确NF EM需要QA答案；不需文档相关性标签不等全pipeline无标签。

**评估、规模、划分、指标、基线与预算**: 约1K子集Conflicts/FEVER/TriviaQA，非所有完整测试。RSC是评分扰动敏感相关，不证明CoT因果忠实。表3简化二选路由oracle命中3/10对entropy1/10，样本很少；多路径结果与二选oracle不混。

**泛化、泄漏与成本条件**: 表1Rand标1×calls却附录表18明确PDE-Random=d次生成、NF=1，d10与正文top5也不同；“省约4×”只能指所选评估heavy baseline，未证明相对普通RAG少调用或省同幅token/时间。一模型阈值向四模型迁移是所测经验，不是架构必然相变；单文档隔离不能合并跨文档证据。主文强“proves/mandatory”不当普遍因果结论。

所读版本与段落：arXiv 2606.25191v1; arXiv v1 PDF §3—7/Limitations、表1—6；附录E算法2/标签说明、L表18/M表19与调用注，PDF3—8/15/21页

### opticalrag

[OpticalRAG: Pixel-Space Compression for Token-Efficient Retrieval-Augmented Generation](https://arxiv.org/abs/2611.13675)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: 冻结encoder/Qwen2.5-7B，仅训练QDC/bridge；重构Wikipedia+C4 3800/200，SQuADv2/DROP/CoQA11400/600 train/dev。不是不训练对齐，只是不另做contrastive训练。GPU数、完整训练时长/在线E2E未报，不补造。

**评估、规模、划分、指标、基线与预算**: 仅多选QA，下一token选A/B/C/D不生成长答案。16只计visualprefix，还加最多1024token问题/选项/指令，并先付query完整LM前向；离线排版/编码/检索存储不进这16分母。CAP=S×((12001)/(B+1))^.05且仅S≥closedbook获bonus，是作者自定效用。

**泛化、泄漏与成本条件**: 定理5.1假设固定probe唯一margin、低秩充分答案统计及Lipschitz readout，存在full-width heads和任意Φ；不保证真实固定8头/冻结Qwen、检索丢失或图像编码无损。非所有长文可由16token无损复原。检索序列伪网格并非原页邻接；CAP不是标准accuracy或实际费用。表closedbook Len0却CAP不放大，与文字S≥S0公式有特例未清；该标量不能替代raw质量—总成本曲线。

所读版本与段落：arXiv 2611.13675v2; arXiv v2 PDF §3—7、定理5.1/表1/图3—4；附录D.7—D.8表10—11与选项协议，PDF4—10/27—28页；v1 HTML仅早期定位

### soc

[Omni-modal Compression can be Surprisingly Simple](https://arxiv.org/abs/2611.39519)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 免参数训练；Qwen2.5Omni3/7B与Qwen3Omni30B-A3B，H200/BF16/FA2。35%等ratio是跨层平均(r1+r2)/2，非所有层35%或原始输入只留35%。视频2FPS最多240帧，grid为相邻两帧。

**评估、规模、划分、指标、基线与预算**: QA greedy最多8token，长生成1024、会话4096且每目标turn用reference-answer history，不是自生成历史连续rollout。random三seed，其余未称全多seed显著。LongVALE/LongShOT固定100视频成本分解，单题latency与batch16 turn/s提升2.62×不同分母。

**泛化、泄漏与成本条件**: 同layer平均token不等同实际FLOPs/attention实现完全公平；FastV/SparseVLM为达到audio预算被扩展，非原方法原生。Qwen7B LVOmni35% SparseVLM32.1与SOC32.1并列，15%多项仍降。简单框架依然支付encoder/中层score和定制kernel成本，局部评分kernel5—10×不能作全pipeline同幅加速。长期会话rubric损失与goldhistory协议不能被省token结论覆盖。

所读版本与段落：arXiv 2611.39519v1; arXiv v1 §2—4.7、表8—16/图3—4；附录E表19完整阶段时延、输出长、peakmemory，非所有appendix已审

### z-tokens

[Large Language Model as Token Compressor and Decompressor](https://arxiv.org/abs/2603.25340)

**输入输出**: 文本/问题→压缩文本或潜在位置→答案

**训练来源、标注与预算**: Qwen3主0.6B另1.7/4B，LoRA r128/α256全projection；0.6B预训练2A80080GB、globalbatch8、片段1024、bf16/FlashAttention约3—4天。scheduledsampling0→.5改善自由解码，非off-the-shelf零训练。

**评估、规模、划分、指标、基线与预算**: 重建BLEU/CE、continuation PPL、QA EM/F1、summary ROUGE分开。表8自由解码与主表高BLEU评测协议未完全对齐，不用高BLEU推无损。表10PIQA25%精度67.30→62.70，时间142.57还慢于H2O134.28；不同质量点不强排。

**泛化、泄漏与成本条件**: v1摘要曾强调exact，v2正文采用重构质量与context-dependent codes；语义复用/低PPL不证明数字实体逐字保真，所有输入最多18×不是平均固定18×。(N/K)²仅attention项，仍有自回归压缩、MLP、生成和可选重建。理论假设固定β的指数distortion，EOS/实测相关不自动达到全局最优或外部硬cap；未报告完整pipeline peak不得当减整机显存55%。

所读版本与段落：arXiv 2603.25340v2; arXiv v2 §3—4.5、表2—13；附录A硬件训练与F完整adapter训练/推理算法；未读v1正文或穷尽全部附录

### encomp

[EnComp: Lightweight Encoder-Only Context Compression for Retrieval-Augmented Question Answering](https://aclanthology.org/2026.aacl-long.39/)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: HotpotQA train随机30%、9:1训验，保critical sentence监督，4090 LoRA；counterfactual额外forward在训练支付。多个passage分别压，不是一次联合编码全部检索文档；reader不改参数。

**评估、规模、划分、指标、基线与预算**: 五QA两reader×k5/20分两级平均，k20/.045与总体/.029不是同点；cl100k token长度、Lat为完整压缩流程，包含分句但不包含reader回答时间。三次实验采用不同batchsize，不等固定设置三seed置信区间。

**泛化、泄漏与成本条件**: 自模型doclogit删除差和Hotpot critical标签不是下游reader实际反事实因果效应，独立passage不显式学习跨文档组合冗余/互补。需要域标签，不能把一次推理当无监督训练。QASPER dev本EM9.9/F121.3低于Provence10.0/22.5；不能从优势摘要推所有非Wiki无损。约3×速度是压缩器比较，不是完整RAG或所有reader提速3×。

所读版本与段落：AACL-IJCNLP 2026 · Main official PDF; AACL-IJCNLP正式PDF §3—7、表1—5、图1—3，3—8页；主训练与不同retriever/语料评测

### real-kv

[REAL: REtrieval-reAsoning and Logic-constructed Attention Behaviors for Long-Context KV Cache Compression](https://aclanthology.org/2026.acl-long.1811/)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 免参数训练但需模型相关离线profile和手工needle角色信息；跨语言/任务迁移未充分验证。不把“failure-aware”当每次部署已知道将来失败，或把权重比当真实混淆矩阵准确率。

**评估、规模、划分、指标、基线与预算**: LongBench16与LBv2选共27子任务，两场景questionaware固定预算/questionagnostic比例分列；Fig7雷达以REAL=100归一，不是各法相对Full100。TTFT10run/矩阵5run，peakmemory图与max32K描述不全一致，未从图猜单点GB。

**泛化、泄漏与成本条件**: INF相关与invertedallocation崩溃支持分配有用，不证明“逻辑必要头”、所有模板免疫或答案正确保证。Algorithm1共享pool要有恰当分数归一/rounding，未独立核精确cap实现。正文结论称显著降低TTFT，但表5比Full更慢，引用原数。32×空间摘要是相对HeadKVR2工作点，不外推为所有请求完整缓存少32×且质量无损。

所读版本与段落：ACL 2026 · Main official PDF; ACL正式PDF §2—5/Limitations、算法1、表2—6/图6—12，3—9页；未穷尽A.7全细项或代码

### a3-fusion

[A3: Attention-Aware Accurate KV Cache Fusion for Fast Large Language Model Serving](https://aclanthology.org/2026.emnlp-main.113/)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 免参数训练，但离线encoder/cache预计算、SSD存储/加载仍需成本；模型需Transformer/RoPE。sameinput各reuse方法加载同cache，不能据共同常数推冷cache首次请求免费或无限吞吐。

**评估、规模、划分、指标、基线与预算**: LongBench11任务指标混合平均，NIAH用ROUGE而非严格EM、RULER用EM；r.15与CacheBlend对齐但LegoLink固定头尾20。cache-reuse本身不减少cache容量/显著decode吞吐，eviction扩展才改变二者。

**泛化、泄漏与成本条件**: 位置恢复不恢复跨块语义，部分重算仍有损，不称exactreuse。profile/diskIO/CPU并发与首次构建摊销未完整部署测试，作者定位算法研究。仅实测Snap eviction组合，量化仅讨论不宣称已验证。多个数据任务和型号并非每项胜，如QwenRULER部分single/multi低于CacheBlend；保原始子项。

所读版本与段落：EMNLP 2026 · Main official PDF; EMNLP正式PDF §3—4.3/Limitations、表1—3/图2—6，3—9页；未穷尽AppendixH部署分析

### fastkv

[FastKV: Decoupling of Context Reduction and KV Cache Compression for Prefill-Decoding Acceleration](https://aclanthology.org/2026.findings-acl.1610/)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 免参数训练但TSP层需校准比较full与剪后末hidden，非完全无校准。FA2/Transformers；基线H2O/PyramidInfer不能用FA2导致慢/OOM，速度优势包含实现因素。

**评估、规模、划分、指标、基线与预算**: TSP20%后半层→平均token-layer约60%，并非实测整模型FLOPs恰好60%。LongBench16、NIAH、RULER up128K；NIAH99.9不能代替RULER跨任务表现，baselineOOM不算其准确率0。

**泛化、泄漏与成本条件**: 式3argmin距离与文字“最早达阈值”不是同一规则，未给距离阈值；layer15为所测工作点，不称一般最优层。full/剪后hidden接近也不保证各未来答案不变。

所读版本与段落：ACL 2026 · Findings official PDF; ACL Findings正式PDF §3—5.4、表2—4/图1—5，3—8页；无独立源码执行或全长复现

### brief-pro

[BRIEF-Pro: Universal Context Compression with Short-to-Long Synthesis for Fast and Accurate Multi-Hop Reasoning](https://aclanthology.org/2026.findings-acl.696/)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: Llama3.2-3B LoRA、45.2K样本、平均6Kword上下文/约.2K摘要，三epoch/batch64、2A10080GB约两天；合成/teacher答案likelihood另有代价，不是纯提示或训练免费。

**评估、规模、划分、指标、基线与预算**: MuSiQue/HQA/2Wiki各200、LongSeal254，扩展上下文不是完整标准测试榜；QA均值为EM和F1再跨四集，Rate按word原/摘要而非token留存率。5/10/20目标实际6.2/10.4/18句，非严格预算cap。

**泛化、泄漏与成本条件**: AppendB.3非Wiki三集70B AUTO QA28.68低于Full32.53，泛化不普遍无损；同骨干L7C额外截distractors，不能直接把跨backbone差全归方法。训练oracle与gold似然只作训练标注，不作测试读取；部署摘要仍可误写/漏证据。代码/少样本ICL等主任务外未验证，universal标题不替代证据。

所读版本与段落：ACL 2026 · Findings official PDF; ACL Findings正式PDF §3—4.3/Limitations、表1—5；附录B.2训练/B.3表6跨域与图6阶段latency，PDF3—9/13—14/16页

### plan-budget

[Plan and Budget: Effective and Efficient Test-Time Scaling on Reasoning Large Language Models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae8d4084f418bb51575c2ca6c658a05b-Abstract-Conference.html)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 免参数训练，需8B planner和主32/70B或o4mini推理；五run均值SD，8192统一hardcutoff。总completion含planning+think+final，但未纳所有累计promptinput、planner硬件/钱与真实wallclock。

**评估、规模、划分、指标、基线与预算**: MATH500 accuracy/NI ROUGE/TravelPlanner hardconstraintpass各自指标，Travel toolfree。AppendH localprompt实际写up to <budget> words，与正文token口径不同；预算可行分配不等输出严格遵从，模板是引导而非证明每步硬截断。

**泛化、泄漏与成本条件**: BAM Eq6/附录D Eq17将异质β的λ幂直接消去；KKT要求c_jβ_j/b_j^(β_j+1)=共同λ。c=(1,1),β=(1,2),B10时其分配约4.425/5.575的边际约.0511/.0115不等，归一只保总和不保最优。正确需一维解λ；同β特例成立。同文附录先承认异质β需数值解再称归一完成证明，不一致；该核对不否认启发式实测。planner单独弱于主模型也不能因果排除其结构/内容对答案质量贡献。

所读版本与段落：ICLR 2026 · Main official PDF; ICLR正式PDF §3—5.2、表2—5、E3定义§2、附录D完整KKT及H localprompt，PDF4—9/15—16/24—25页

### lookaheadkv

[LookaheadKV: Fast and Accurate KV Cache Eviction by Glimpsing into the Future without Generation](https://proceedings.iclr.cc/paper_files/paper/2026/hash/746222c1871d3fa7a94bdacabc34e26c-Abstract-Conference.html)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: ChatQA50K/Tulu20K/Stack7K/fewshot9K约86K，input≤16K、teachergreedy≤512，LoRA r8α32全linear、32软token。六1—8B骨干各自训练，新参数<.5%；“不生成草稿”是在线，不是训练没有完整响应。

**评估、规模、划分、指标、基线与预算**: LongBench16英task/RULER/LongProc/MTBench，后者Qwen235B judge；表2 Qwen4B256本8.06低于Snap8.20，非每setting全胜。LAQ作者重实现，SpecKV需1/1.7B草稿，14.5×依实现/32K指定点。

**泛化、泄漏与成本条件**: GT是模型自身已生成响应attention，不是goldanswer因果必要性；用代理预估未来并无所有未来输出保证。16K训→32K测为有限迁移不推任意更长。先付完整prefill，主要存储/decoding优势；额外cost大幅减少不是相对Fullprefill大幅减少。理论latency1.74ms与实测38ms不同，不混用；这些推理计时不构成完整训练费用核算。

所读版本与段落：ICLR 2026 · Main official PDF; ICLR正式PDF §2—5.4、表1—5/图3—6，3—9页

### racer

[Reasoning Is Not Free: Robust Adaptive Cost-Efficient Routing for LLM-as-a-Judge](https://proceedings.mlr.press/v306/zhang26iv.html)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 主40K偏好对，训练前两模式都生成并按goldpreference评分、记token；Qwen1.7/4/8B。MLP60epoch、AdamW/dual非负投影与validbudget checkpoint。需要gold训练和embedding辅助，标签与推理线上分开。

**评估、规模、划分、指标、基线与预算**: JudgeBench/RewardBench/RewardBench2 heldout、T.6；cost是相对generationtoken，非实际USD/latency，不含4B embedding端到端代价。主文20repeat与AppendB.4十repeat不一致，advancedbaseline十replicate，未强行统一。

**泛化、泄漏与成本条件**: Eq3到Lagrangian漏显式+λC，Eq7又以argmax写正quadratic且只含λt，按字面不能定义预算dual更新；AppendB.3实际projected step与公式不同。标作推导/实现未核疑点，不据此认证全理论或否定经验结果。定理要求凸policy、boundedcost/densityratio，主四层神经policy不直接满足；经验分布KL球只重权已有support，不能自动保证任意未见域硬预算。固定τ重权也非δ约束已逐次精确求解，唯有实测OOD支持有限迁移。

所读版本与段落：ICML 2026 · Main official PDF; ICML/PMLR正式PDF §3—5.4、表1—3/图2—4；AppendB.1—B.5训练/embeddings/预算重复，PDF3—8/20—21页；正式publisher仓库PDF备用域取得

### linguistic-rules

[Every Time I Hire a Linguist, Inference Costs Go Down: On Linguistic Rules as Effective Prompt Compressors](https://aclanthology.org/2026.emnlp-main.511/)

**输入输出**: 文本/问题→压缩文本或潜在位置→答案

**训练来源、标注与预算**: 不更新receiver权重，但同四benchmark每集100训练/200测试，基准定向搜索四程序约26小时/50美元，使用LLM mutation、QA与judge。与通用预训baseline未获等额每任务搜索预算；英文spaCy小模型约12M，非完全没有模型。

**评估、规模、划分、指标、基线与预算**: RACE EM，其余三集GPT-5.4-mini judge accuracy，F1另报；比率原/压后word，四目标允许±.25/.5/.75/1窗口，不是token硬cap。重构路径另付不同LLM还原和receiver调用，QA正确不等原文精确可逆。

**泛化、泄漏与成本条件**: 表21多数跨方法CI跨0，只能统计不确定，不能宣称等效；RACE重压和Qasper重构有显著损失。低跨模型CV也可能均低分，不替代质量。仅标准英文散文，代码/JSON/数学/表格与混语未验证；规则在获选组合中被淘汰不证明普遍无用。离线搜索和重构成本须独立计账。

所读版本与段落：EMNLP 2026 · Main official PDF; EMNLP正式PDF §3—6/Limitations、表1—3/图4—5，4—10页；附录F表21—23第29页；未读全37页附录

### tracing-traces

[Tracing the Traces: Latent Temporal Signals for Efficient and Accurate Reasoning](https://proceedings.iclr.cc/paper_files/paper/2026/hash/03e81b3bdb6c0a61093defd319d12203-Abstract-Conference.html)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: LT特征本身无参数训练，但完整trace阈值用有正确性标签的30%校准/70%测试，三次shuffled split；Combined权重也依校准。早路径选择明确训练random forest，不能把整pipeline称无标签/免训练。需要hidden访问，非黑盒API。

**评估、规模、划分、指标、基线与预算**: 三14B家族GPQA Diamond/AIME2025/TSP，比较五样本MV总reasoning token。5条前缀与继续生成计入，但hidden缓存/统计、classifier校准和实际wallclock/峰显存无统一实测；顺序少采样与并行删路径是两种协议。

**泛化、泄漏与成本条件**: Aligned原式需要末段，不能用未来完整状态冒充早期可得；早期仅Net/Cumulative把当前末段作终点，未偷看最终gold。LT与正确性是预测相关不是因果解释。表2 Qwen ST-BoN GPQA63.63相对63.96应为-0.33pp，却印+2.54；不沿用错误delta。AUC均值不等每题可靠置信度或硬预算保证。

所读版本与段落：ICLR 2026 · Main official PDF; ICLR正式PDF §3—6、表1—2，第3—10页；附录C校准第23页/H跨数据集第29页；arXiv2510.10494仅首发元数据

### pruning-random

[When Token Pruning is Worse than Random: Understanding Visual Token Information in VLLMs](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_When_Token_Pruning_is_Worse_than_Random_Understanding_Visual_Token_CVPR_2026_paper.html)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 推理剪枝免参数训练；LLaVA1.5/Qwen2.5VL7B，诊断MME随机200样本；singleton多次前向是离线分析成本，部署用现有浅层selector+深层random。随机seed方差与通用稳定性未在主文量化。

**评估、规模、划分、指标、基线与预算**: 相对性能跨七集归一，MME分数非准确率；64等为跨层平均budget，深层选择位置另影响计算。A6000-40GB为作者所写硬件，不据此认证具体卡规格；attention baseline不能用FA影响速度。

**泛化、泄漏与成本条件**: 保0视觉后的文本hidden已在前面看过图，不等模型完全没有视觉信息；单token相对空集增量不是联合互补信息/条件互信息，所有singleton近0不证明整集合可删。作者另有全删实测，限所测模型/任务。对gold首token的oracle优胜不当可部署无gold选法。论文正文有ratio对应60/148/292与576基准四舍五入差异，需按实际表和平均budget读，不能把原始输入压到固定64用于全部层。

所读版本与段落：CVPR 2026 · Main official PDF; CVPR正式PDF §3—5、图4—9/表1—3，第3—8页

### hawk

[HAWK: Head Importance-Aware Visual Token Pruning in Multimodal Models](https://openaccess.thecvf.com/content/CVPR2026/html/Zhu_HAWK_Head_Importance-Aware_Visual_Token_Pruning_in_Multimodal_Models_CVPR_2026_paper.html)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 不训参数，但head权重依benchmark答案/评分作离线profile；数据划分/是否与主测样本独立及完整消融费用主文未充分说明，不能称无标签。评测8H20、效率单H20。

**评估、规模、划分、指标、基线与预算**: 图像10集、视频两集，视频统一8frame，不是长视频大量帧部署验证。固定/原生resolution预算分开；表5ratio .8表示删80%，而方法公式r写保留率，符号含义需辨别。

**泛化、泄漏与成本条件**: head消融独立收益并非head联合效应或因果必要性，所有benchmarkhead等drop时归一分母为0的处理未在式3明确。离线标签profile不能被training-free词覆盖。VideoMME90%本50.1低CDPruner50.4，WorldSense32.7低DivPrune32.8，平均仅并列93.7%；原文“始终领先”不逐项成立。消融变差不证明每设计在所有条件不可替代。

所读版本与段落：CVPR 2026 · Main official PDF; CVPR正式PDF §3—5、表1—5/图4，第3—8页

### geometry3d

[Geometry-Guided 3D Visual Token Pruning for Video-Language Models](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Geometry-Guided_3D_Visual_Token_Pruning_for_Video-Language_Models_CVPR_2026_paper.html)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: Video3DLLM/Qwen2-7B骨干按默认流程训练，VGGT冻结但模型输入接口已改；不能当直接在未改Video3DLLM上完全零训练部署。16/32frame384²，ScanNet室内场景派生五集。

**评估、规模、划分、指标、基线与预算**: Full与剪枝baseline都用带†几何增强模型；不是原始Video3DLLM零额外模型。§4.5所谓performance-efficiency横轴实为token删除比例，未给整pipeline TTFT/TPOT、VGGT开销、显存或GPU型号实测。

**泛化、泄漏与成本条件**: 几何encoder、相机深度预测、全局N×N attention和voxel选择不是免费，token减少不足推出真实时间/显存下降。新增VGGT1B与几何增强训练必须算进可比基线。单室内ScanNet来源五benchmark不等五独立域；高动态场景/相机异常/估深误差迁移未验证。voxel覆盖不是保证细节完整，caption/QA仍损失。

所读版本与段落：CVPR 2026 · Main official PDF; CVPR正式PDF §3—5、表1—5/图2—5，第3—8页

### duet-vlm

[DUET-VLM: Dual stage Unified Efficient Token reduction for VLM Training and Inference](https://openaccess.thecvf.com/content/CVPR2026/html/Singh_DUET-VLM_Dual_stage_Unified_Efficient_Token_reduction_for_VLM_Training_CVPR_2026_paper.html)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 同时比较inference-only与finetuned，LLaVA1.5/NeXT/Qwen和8frameVideoLLaVA，8AMD MI325；需访问vision attention和LLM内部。正式全文未给绝对训练/推理时长，不能由token数补造。

**评估、规模、划分、指标、基线与预算**: Avg是每任务相对Full再平均，avg token是跨层预算不是每层入口。PyramidDrop有未报POPE项而Avg仅四任务，和本五项均值不完全同分母；不同表加SeedBench又变六项。

**泛化、泄漏与成本条件**: “C+S最强”不普遍：表3 192档C99.7>C+S98.3，表7 128档C97.8>C+S97.3；微小相等/下降不当salient机制全面改进。重复固定图像空间坐标与视频动态未做长期细粒度可靠性证明；局部聚合w*k2上界不等唯一保留的原token数，邻域可重叠。真实时间仅相对报告，内核/硬件跨论文速度不排名。

所读版本与段落：CVPR 2026 · Main official PDF; CVPR正式PDF §3—5、算法1/表1—8，第3—8页

### unified-st

[Unified Spatiotemporal Token Compression for Video-LLMs at Ultra-Low Retention](https://openaccess.thecvf.com/content/CVPR2026/html/Du_Unified_Spatiotemporal_Token_Compression_for_Video-LLMs_at_Ultra-Low_Retention_CVPR_2026_paper.html)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 免参数训练，但有全局相似度、聚类和内部attention读取成本；主OV7B32frame196token/frame，Video7B64frame169/token，RTX4090或A100，主文未把每项硬件细节全部对应。

**评估、规模、划分、指标、基线与预算**: 五视频集平均raw分数再相对Full。A%/B%分别入口/深层非总token一律B%。表6VisionZip质量45.8对应主5%，FastVID46.9对应2%，ours50.7对应2%/1%，不当同入口预算纯算法墙钟排行榜。

**泛化、泄漏与成本条件**: 32→128frame+强压缩可超过16frameFull，但增加encoder工作与观察覆盖，非同帧公平只改变compression。FLOPs主要prefill/decode估算未证明包含整个视觉encoder/全局聚类。内部合并在1%极低点47.4→47.3轻降；“without sacrificing accuracy”不符合主表所有点。独立SI未读，开放ActivityNet与Qwen扩展不冒称该项主数值。

所读版本与段落：CVPR 2026 · Main official PDF; CVPR正式PDF §3—5、表1—6/图2—6，第3—8页

### forestprune

[ForestPrune: High-ratio Visual Token Compression for Video Multimodal Large Language Models Via Spatial-Temporal Forest Modeling](https://openaccess.thecvf.com/content/CVPR2026F/html/Ju_ForestPrune_High-ratio_Visual_Token_Compression_for_Video_Multimodal_Large_Language_CVPRF_2026_paper.html)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 免参数训练，Video7B64×169与OV7B32×196，候选可用G-Prune/VisionZip/random；仍付候选选择和(TN′)²邻接/距离与建树。主文未明确计时硬件和完整selector成本账。

**评估、规模、划分、指标、基线与预算**: CVPR2026F官方Findings，绝非CVPR主会。表1 STTM未报MVBench，平均四项与本五项不同分母；主80/90%压缩为删除率，算法b=保留率。

**泛化、泄漏与成本条件**: “globally optimal”是作者表述，Eq1输出distortion无可计算求解或最优性定理；树深与启发式角色不是该目标严格最优保证。Eq7点积当cos需归一前提，代码未逐行核，不代替作者修正。时间门控/相近二维坐标可能偏向较早视角；动态/重现例是定性支持而非运动所有条件保障。更高帧数同reader长度未控制encoder与建图总成本，不能视端到端同预算。

所读版本与段落：CVPR 2026 · Findings official PDF; CVPR Findings正式PDF §3—5、算法1/表1—4/图3—5，第3—8页

### cot-conditions

[When Compression Helps and When It Hurts: Condition-Aware Analysis of Chain-of-Thought Distillation](https://aclanthology.org/2026.emnlp-main.1543/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 主Llama3.1-8B、另Qwen2.5，Short来自NaturalReasoning5K、Long来自LIMO；Math与General分组，五benchmark。改写器/评分器和训练成本非免费，T.7被原文称greedy-like但实际非严格greedy。

**评估、规模、划分、指标、基线与预算**: Short Math GSM8K/MATH500，Long MATH500/AMC23/AIME24，General GPQA/MMLUPro；质量和生成长度均相对相应未压学生。控制realized预算较只控target好，但不同corpus、训练量与题域同时变化，不是单独长度因果实验。

**泛化、泄漏与成本条件**: “训练比是成本下界”是观察性的乐观代理，不是适用于所有模型/任务的数学下界；相关不等内在信息冗余证明。图3严格单调与表3普遍重合叙述保留不符，不忽略负点。

所读版本与段落：EMNLP 2026 · Main official PDF; EMNLP正式PDF §3—6、表1—3/图2—6，第3—8页；作者固定commit README资源状态；未读全部28页附录

### reasoning-skills

[Thinking with Reasoning Skills: Fewer Tokens, More Accuracy](https://aclanthology.org/2026.acl-industry.154/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 不更新推理LM权重，但93K源题轨迹和强模型抽卡有离线开销；DeepMath93K/10K独立split，coding34K筛26.6K后留1K，筛可靠本地judge；测试只给卡+题，源gold用作训练经验不混在线答案泄漏。

**评估、规模、划分、指标、基线与预算**: ACL Industry正式track；token#为completion，think可见时另分析，费用含输入输出但固定价格比只报归一百分比，不是当前实付价。难度按baseline思考长度切片，非独立已知题难度。

**泛化、泄漏与成本条件**: AoPS7616卡外部120题direct32次/TRS8次，作者限定描述性对比，不当等重复显著性；原文区分未用于本评测的后续7736合并库。检索近重复/外域泛化只按已报split，不扩大污染断言。原始轨迹、卡蒸馏、索引/检索和并发墙钟未完整摊销，归一单题费用不证明整个项目回本。

所读版本与段落：ACL 2026 · Industry official PDF; ACL Industry正式PDF §3—7/Limitations、表1—3、第3—8页；附录F费用第11页/I-J外测与负迁移第14页

### arlcp

[Stop Unnecessary Reflection: Training LRMs for Efficient Reasoning with Adaptive Reflection and Length Coordinated Penalty](https://proceedings.iclr.cc/paper_files/paper/2026/hash/08fe50bf209c57eecf0804f9f9ed639f-Abstract-Conference.html)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: DeepScaleR40K非测试题，8A100/16K/batch128、lr2e-6，主DSDistill1.5/7B，另Qwen1.7B。用gold答案算RL reward，部署无额外rollout判难；没有在线每题先多次采样再省token。

**评估、规模、划分、指标、基线与预算**: GSM1319/MATH500单集，AMC40/AIME各30小集合采16次报告平均pass@1，不是best-of16；评测T.6/16K。未给整pipeline墙钟/训练GPUh和美元账，长度削减不是同幅吞吐实测。

**泛化、泄漏与成本条件**: 错误轨迹反思多是条件相关，题难/长度等混杂，RL消融支持组合经验不证明反思词本身导致错误。数学方程中correct集合空或std0防护未明确，不能凭式子认证全实现健壮。“7B最高准确率与最大长度下降”需分开，AMC LASER更短2894对3260；无推理hardcap保证。整体变化是按任务平均，不等所有题总token加权降低同百分比。

所读版本与段落：ICLR 2026 · Main official PDF; ICLR正式PDF §3—6、算法1/表1—5，第3—10页

### summary-reasoning

[Understanding LLM Reasoning for Abstractive Summarization](https://aclanthology.org/2026.findings-acl.859/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 不训新参数；八领域各随机100test共800，不是完整八数据集。主要API一次/固定seed、temperature0，但SC方法定义需非零采样，多候选实际参数衔接有未明确处；不代作者补设定。

**评估、规模、划分、指标、基线与预算**: ROUGE1/2/L均值与BERTScore、NLI SummaC/AlignScore、两PhD人评并列；主0shot/2shot、不同模型-family不可当只改变reasoning的因果控制。表14 CR是最终summary/input比例，不含所有中间调用与隐藏think。

**泛化、泄漏与成本条件**: 没有实际预算使用量、总输入/输出/多调用费用或完整wallclock账；budget参数不等实际消费，短summary不证明端到端更省token。此处收为预算评测研究，不冒充新的通用压缩算法。相关r−.685/p.014只跨所测系统聚合，含模型差异；少量固定子集与人评不构成普遍因果或医疗法律任务建议。GPT5图示与Gemini混合指标分开，不能统一宣称思考必然损保真。

所读版本与段落：ACL 2026 · Findings official PDF; ACL Findings正式PDF §3—6/表1—3/图1—6，第3—9页；附录A第14页/I第15页/F表14第18页；未读全部27页附录

### consistkv

[ConsistKV: Layer Adaptive KV Cache Compression via Cross Layer Consensus](https://aclanthology.org/2026.findings-emnlp.1793/)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 不训参数，需完整prefill获得各层分数后再压缩；观察窗64/pooling5，邻层未来分数不能当本层prefill前已可得。A10080GB，Llama3.1-8B/Mistral7Bv.3/Gemma3-4B。

**评估、规模、划分、指标、基线与预算**: LongBench主表列15个任务项，指标F1/ROUGE/代码等混合均值；RULER只32K niah_multikey_1，不是完整RULER。缓存保留比例与整卡显存、decode吞吐、总时分别报告；效率表具体budget/精度细节不足以拼跨论文排名。

**泛化、泄漏与成本条件**: 需要完整prefill，主要改善后续解码与缓存，不认证降低原始prefill峰值。多层共识可能错过少数层关键证据，diversity只是启发式补救，不保证因果信息完整。长输出8K/4096总时仅省6.6%；128K比Pyramid稍慢。单次硬件结果和小幅均值优势没有跨任务无损或统计显著性保证。

所读版本与段落：EMNLP 2026 · Findings official PDF; EMNLP Findings正式PDF §3—5、表1—2、第2—8页；附录A/B含表6—7第11—12页；未穷尽全部附录

### hallukv

[Anchoring the Cache: Mitigating Contextual Hallucination in KV-Compressed Long-Context Summarization](https://aclanthology.org/2026.acl-long.1542/)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 不更新模型权重，但依赖离线头识别；HeadKV β1.05/window8，六个7/8B模型。FineSurE用Claude3.7判每句faithfulness，非人工标注真值。

**评估、规模、划分、指标、基线与预算**: 区分摘要ROUGE、FineSurE不忠实句比例及needle头profile；主要短缓存档64/128/256，附录Qasper/InfiniteBench另列，32K时延输入与256K显存输入不同，不合并为同一点。

**泛化、泄漏与成本条件**: 源文淘汰不可逆；source-lookback占比因删生成keys结构性提高，不单独证明摘要事实错误的因果根源。50%head屏蔽比20—30%差，硬二分不适合全部头。附录Qasper128幻觉45.36→45.93、InfiniteBench Qwen64的66.94→72.68有负点。主文链接FYYFU/HeadKV是baseline源码，不当HalluKV作者方法实现。

所读版本与段落：ACL 2026 · Main official PDF; ACL正式PDF §3—5/Limitations第3—9页；附录C效率/D任务扩展第12—13页

### entrokv

[EntroKV: Entropy-Guided Dynamic Budget Allocation for KV-Cache Compression](https://proceedings.mlr.press/v306/gao26a.html)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 免参数训练，但离线500条LongBench校准模型熵均值；Llama/Qwen2.5/Qwen3分别约.30/.45/.80，不能称无需profile。五次运行均值与标准差，A80080GB，温度.6/top_p.9。

**评估、规模、划分、指标、基线与预算**: 比较分配器时需同时匹配基础打分器、真实总KV数量、GQA物理头和保护token。附录E提供守恒实现选项，但正文实验是否全部启用及保护项计账未完全明确；不把默认β直接当精确全局cap。

**泛化、泄漏与成本条件**: 附录F集中度/majorization条件下top-k结论有意义，但单凭熵大小不能给top-k recall排序；(.6,.2,.2)熵高于(.5,.49,.01)，top1质量也更高，是有限标量反例，不反驳有majorization前提的版本。KKT边际收益相等是所设代理目标的条件，线性熵分配未由此成为下游质量全局最优。hindsight全局top-B仅是importance代理oracle，不是最终任务分数上界。官方PMLR和PDF链接确认作者仓库，获取未成功。

所读版本与段落：ICML 2026 · Main official PDF; ICML/PMLR正式PDF §3—5第3—9页；附录算法/校准/归一化E/理论F第15—21页；有界标量核算独立保存，非模型复现

### contrastkv

[ContrastKV: Robust KV Cache Eviction via Contrastive Signal Fusion for Multi-Query Generalization](https://aclanthology.org/2026.acl-long.417/)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 免参数训练；要先完整KB预填充、正重构和负信号计算，适合多次查询摊销。SCBench11集，3集调参、8集主测，三种7/8/14B模型；Llama超125K输入受限。

**评估、规模、划分、指标、基线与预算**: 正式主表分别列绝对原始任务指标和相对Full归一均值，不能混淆。双代理可并行并不抵消总FLOPs；完整重构长度约输入n，未提供固定查询次数的端到端摊销break-even。

**泛化、泄漏与成本条件**: 完整prefill OOM问题仍存在；query-agnostic是部署复用条件，不保证任意未来query充分。两类高分交集可能为空，分位门控不能直接证明每个head最少保护额度或全查询覆盖。小预算检索损失大，高预算不总赢；H2O来源5%经验比例不是普遍必要下界。未确认作者独立实现入口。

所读版本与段落：ACL 2026 · Main official PDF; ACL正式PDF §3—5、表1—4/图3—4/Limitations，第3—9页

### maskkv

[Mask Tokens as Prophet: Fine-Grained Cache Eviction for Efficient dLLM Inference](https://aclanthology.org/2026.findings-acl.170/)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: LLaDA8B/Dream7B，14个LongBench任务；层profile用六任务各10条共60条，约12s/A100，在线头分配约1.3%延时。无参数训练不等无校准/完全零成本。

**评估、规模、划分、指标、基线与预算**: dLLMCache与无缓存精度分列，扩散步数/刷新周期、离线及在线版本分开。首轮完整forward、系统实现和跨时近似共同影响收益，不能把与未优化baseline的最高倍数当纯token剪枝效果。

**泛化、泄漏与成本条件**: 附录算法3打印为Softmax(Qmask Kprompt^T)，仅prompt归一后每行和1，各头prompt总量相同，会退化为均匀head预算；主式6若全K归一后再取prompt则可非均匀。是伪代码与方法定义不一致，尚无作者实现证明实际程序有此错误。周期缓存近似可能累积drift，离线层分配依模型与校准分布。budget floor只给向下取整结果，不自动保证精确使用总额；不把掩码头重要性当因果必要性。

所读版本与段落：ACL 2026 · Findings official PDF; Official proceedings method, experiments and appendices; algorithm normalization comparison

### lkv

[LKV: End-to-End Learning of Head-wise Budgets and Token Selection for LLM KV Cache Eviction](https://aclanthology.org/2026.emnlp-main.1183/)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: Loom约23K混合样本，8A100训练<2h，骨干冻结；额外8.5M/9.56M参数约.11%/.12%。1000step，budget.5→.15/温度1→.001退火。65%原任务族与LongBench重叠但作者声明样本split分离；不能直接指控测试样本泄漏。

**评估、规模、划分、指标、基线与预算**: 问题无关压缩，varlen FlashAttention解码，尚非PagedAttention生产认证。表2预算分配器与token打分器交叉消融；预算/模型/硬件与Full一致时仍需计额外MLP、prefill和蒸馏开销。

**泛化、泄漏与成本条件**: 附录A称0<k<n就有1≤m<n不成立：x=(0,0),k=.1时λ=ln10且m=0；k=1.9时λ=-ln10且m=n。均满足CDF总量，却落到打印闭式分母为0或端支。需要边界分支，不能仅凭开区间排除；这一推导问题不直接证明程序实现存在同样错误。乘法与log-mask在实数下可等价，附录B的全程梯度有限结论仍需归一化分母有界等条件；有1/m中间量不等最终梯度必爆炸。k=1/τ=1仅近似Softmax，非严格恒等。

所读版本与段落：EMNLP 2026 · Main official PDF; EMNLP正式PDF §3—5第3—9页；附录A/B第11—14页、C/D设置第14—17页；有界CDF反例核算，非模型/作者代码运行

### sat

[SAT: Balancing Reasoning Accuracy and Efficiency with Stepwise Adaptive Thinking](https://aclanthology.org/2026.acl-long.2009/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 训练Pilot使用DeepSeek7B/PRM800K轨迹与Skywork7B标签；<5min仅小头训练，不能覆盖轨迹生成/teacher全部成本。基础LM主实验不更新参数，额外warm-up SFT为单列变体。H2096GB，主温度.6/top_p.95、16K上限。

**评估、规模、划分、指标、基线与预算**: 附录F.6 Qwen32B跨五集TPS接近，证明在该栈小Pilot开销低；并非通用异步完全隐藏证明。reflection/branching cue窗口归因W1/W2是词汇标记统计，正差记账不等因果中介分解。

**泛化、泄漏与成本条件**: step correctness分数是被监督代理，不等固有问题难度；阈值与newline分段受模型、语言和instruction following影响，标签不提供严格token上限。失败题节省少，AIME25失败10/12仍撞上限；warm-up SFT GPQA54.5→44.9也有负迁移。

所读版本与段落：ACL 2026 · Main official PDF; ACL正式PDF §3—5第3—9页；附录F.4—F.7第18—19页

### confidence-leaps

[Confidence Leaps in LLM Reasoning: Early Stopping and Cross-Model Transfer](https://aclanthology.org/2026.eacl-short.43/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 免模型参数训练；每模型/数据集τ按最大化评估准确率选择，文中未清楚给独立校准/留出划分，不能把所选点当无标签部署保证。三32B/70B模型，GPQA/LogiQA。

**评估、规模、划分、指标、基线与预算**: 需每个chunk额外强制答题概率探测，可能重复prefix前向；正文只量CoT剩余token，没有总probe FLOPs/重算、cache fork、端到端时延账。多个选项概率可枚举，不能直接迁移自由生成。

**泛化、泄漏与成本条件**: 选定τ未报告独立验证，所报不降准确点可能评估集调参；低coverage场景尤其不能从触发子集节省推出总体收益，乘简单coverage也未必等于token加权比。confidence变化与正确性和跨模型agreement是行为证据，不证明唯一语义因果机制；k−2等短轨迹可能不可用，transfer样本构成与适用域有限。

所读版本与段落：EACL 2026 · Short official PDF; EACL Short正式PDF §2—5/Limitations第2—5页；附录A/B/C分布与阈值图第7—8页

### reasoning-redundancy

[Not All Tokens Are Equally Important: Auditing and Compressing Redundancy in LLM Reasoning](https://aclanthology.org/2026.aacl-long.268/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 无参数训练，16开源模型entropy诊断、18模型五benchmark生成；FineWeb200短prefix作next-token JS/argmax实验。T0/max4096，Qwen关闭thinking、Nemotron none、gpt-oss low，非默认长推理模式；matcher使用成功样本交集。

**评估、规模、划分、指标、基线与预算**: Efficiency=准确率/(千输出token×总参数B)，MoE总参数非活跃计算、也非实付费用；300token输入前缀、prefix cache命中与API hidden reasoning没有全账。匹配交集的缺失机制可能依提示，不能仅凭同模型保证抽取误差相消。

**泛化、泄漏与成本条件**: FineWeb下一token JS小/argmax一致82—90%不证明完整轨迹或答案等价；附录F Gemma箭头top1仅约65—70%，非所有lever都82—90%。strip-continue允许5—8pp差，不是可验证无损。附录H gpt-oss约10—15%boxed在analysis未提取、Nemotron部分trace stripped；对不同prompt“影响相同”未被独立验证。输出token×总参数只作代理；更短过程不必保留全部原数值语义。

所读版本与段落：AACL-IJCNLP 2026 · Main official PDF; AACL-IJCNLP正式PDF §2—7/Limitations第2—9页；附录D—H含strip/缩写/箭头/配置第13—15页；未穷尽全21页

### interlat

[Enabling Agents to Communicate Entirely in Latent Space](https://aclanthology.org/2026.acl-long.1248/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: Qwen2.5 0.5B/7B与Llama3.1-8B开放内部状态，ALFWorld20步与MATH，三run/5%validation；actor和压缩sender分阶段训练，KL teacher三路径/完整计划有离线开销。黑盒API不可直接传hidden。

**评估、规模、划分、指标、基线与预算**: 表3time明确定义消息生成过程的端到端延时，不含整个ALFWorld交互、环境工具或所有actor行动。8latent是向量位置数量，BF16×hidden dimension的传输字节不能按8个token ID等价计；24×不是系统总时同倍下降。

**泛化、泄漏与成本条件**: 几何cos与输出entropy/Top-k分布支持表征分析，不证明同时执行多个独立推理分支；方向一致不保证全部事实保真。附录B权重全0时Lpref分母处理未完整给出。发送/接收适配、内部状态与模型训练成本限制即插即用；跨家族实验也是训练过的actor，不是零样本任意模型互通。论文规模与任务范围有限，未覆盖通用真实tool多轮。

所读版本与段落：ACL 2026 · Main official PDF; ACL正式PDF §3—5/Limitations第2—10页；附录B损失/基线第13—14页；消息生成计时与整体系统作用域单独核对

### stack

[Think Less, Know More: State-Aware Reasoning Compression with Knowledge Guidance for Efficient Reasoning](https://aclanthology.org/2026.findings-acl.1128/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: DeepScaleR40K；GPT-4o产生知识引导短链，5000冷启动样本80%任务/20%通用；4A10080GB。在线控制用于训练对构造，正式测试是否保留全部搜索/双前向控制及计时边界未完全交代，不能称整条链无辅助成本。

**评估、规模、划分、指标、基线与预算**: 质量为数学/GPQA答案准确，TE=Acc/Len×100；长度百分比为跨任务聚合而非每题token加权总账。附录m5检索6.3/8.4次与另一图示约3次来源设置不同，未强行合成单一全系统开销。

**泛化、泄漏与成本条件**: 低熵检索结果也可能自信地错误，entropy reduction不是真实证据可信度证明；50%无关混入与top1替换仅有限扰动控制。相邻答案分布稳定不保证正确，τ .03→.10准确82.2→78.9。额外teacher、搜索、双分布前向和试答不能因输出变短而免计。margin为零退化DPO不证明全程无质量损失；一致性早停AIME57.5略高57.4，作者“始终最佳”只限聚合。

所读版本与段落：ACL 2026 · Findings official PDF; ACL Findings正式PDF §3—4第3—9页/Limitations第10页；附录A—C第12—14页

### lc-r1

[Optimizing Length Compression in Large Reasoning Models](https://aclanthology.org/2026.acl-long.146/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: LC-Extractor是Qwen2.5-3B微调模型而非规则parser，Gemini2.5Flash标5000MATH样本再蒸馏；作者500人工检查494正确。LC-R1 2500 AIME/MATH混合，4A80080GB、TRL；基线数据量、epoch与长度cap不完全相同。

**评估、规模、划分、指标、基线与预算**: 多数任务8次采样平均Pass@1，AIME25 N64，T.7/top_p.95/max16384；表2又标LCB pass@10，与统一N8叙述不一致。无实际部署wallclock/费用；附录C.5 loss token总量29M仅代理，未包含完整rollout/teacher/extractor，虽报extractor约15%训练时间。

**泛化、泄漏与成本条件**: 对编辑后f(o)计算πold(f(o))不等原始采样经过f后的pushforward概率，不能直接继承标准on-policy GRPO无偏保证；这是目标/采样定义边界，未核实现，不称算法已无效。附录训练用1500与主文2500、SFT10K与5K、表4默认点与主表数值不同，保留设置不一致；AIME附录误写医学会议名称，不据此改数学benchmark身份。作者3B标注准确只覆盖抽样，不验证全域推理充分性。

所读版本与段落：ACL 2026 · Main official PDF; ACL正式PDF §2—4第3—8页；附录B/C.3—C.7第13—17页，含人审/训练成本/多seed

### ucot

[Can Reasoning Path still be Effective as Input? Bridging Post-Reasoning to Chain-of-Thought Compression](https://aclanthology.org/2026.acl-long.1810/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: compressor LoRA r8、executor r16，两阶段各3epoch，Qwen1.5B+Qwen7B/Llama8B；单A100、5seed主实验T.2，扩展GPQA/HumanEval T.8。训练两模型和projector，不能当冻结黑盒直接增加几个token。

**评估、规模、划分、指标、基线与预算**: 主表报告端到端latency，包含压缩器的详细计时同步/模型切换分解不足；输出token与soft前缀位置、两个模型显存应分列。ActRatio和指定ratio是不同量，例244.88/298.63约.82而表记.85，未解释分母不强行重算为同定义。

**泛化、泄漏与成本条件**: Le=Lsem×R有任一因子为0即可为0，不保证两目标各自最优；与teacher NLL相同也不代表gold概率足够高，last-hidden相似不证明全推导语义相同。论文未给这种严格保证。方法与强制Truncation基线的输出协议不同：后者可能直接截断未完成答案，不能把其低分全归必要步骤缺失。未执行或认证实现。

所读版本与段落：ACL 2026 · Main official PDF; ACL正式PDF §3—5第3—8页；附录A.4—A.6第14—15页（训练/解码/算法）

### kv-faithfulness

[Does Accuracy Equal Evidence? Reasoning Faithfulness under KV Cache Compression](https://aclanthology.org/2026.findings-emnlp.350/)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 不训练新压缩器；Qwen3-8B主实验，R1-Llama8B/Qwen30B扩展，10淘汰方法+KIVI2bit。H10080GB BF16、kvpress0.5.1，主256保留预算很激进；3seed，Claude judge另400条人审/二judge与50条第二人交叉。

**评估、规模、划分、指标、基线与预算**: Faithfulness在此是错误claim下答案稳定性/定向采纳，非完整因果忠实性；稳定地错也可高fidelity，故需合看正确率。KIVI保全部位置但低bit，与256淘汰不是同字节budget对照，不能认定量化普遍优于淘汰。

**泛化、泄漏与成本条件**: 固定trace已含answer cues，适合隔离信息保留，不能当完整线上生成收益。表3 KIVI RULER64.3低Full78.9，不是所有任务都近Full；IFEval无同样崩溃，结论任务依赖。judge把partial/无理由/unjudgeable均归不充分，衡量可审计可见说明而非内部计算真因；高人评一致仍是抽样验证，不认证每句所有事实。相关方法排名不证明独立KV“答案模块/证据模块”。

所读版本与段落：EMNLP 2026 · Findings official PDF; EMNLP Findings正式PDF §2—4第2—8页；附录A.1—A.3第14—16页、B第18页；未读全部补充实验

### cavewoman

[CAVEWOMAN: How Large Language Models Behave Under Linguistic Input and Output Compression](https://aclanthology.org/2026.emnlp-main.1235/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 免模型训练，八主模型+Kimi空输出另列、五集每模型11465题；API按2026年5月快照token价计账含GPT5.4隐藏输出，开源本地610GPUh仅作外部价投影。不是当前报价或本地真实美元账单。

**评估、规模、划分、指标、基线与预算**: NLI是对模型自己原回答的一致性，不是ground-truth完整事实验证。L1 NLI校准漏3%，L2 29%/L3 50%，只L1作为主结论。L2以上输入删词还混入紧cap截断；推理模型大量撞cap，不能推出语言删词本身普遍失败。

**泛化、泄漏与成本条件**: 准确率199格用未解析样本中抽200估计回填，显著性检验却用raw逐题提取，两个对象不等；人审与judge约71.9%一致、correct被反驳11.7%，误差尤其输入端。“短即无损省钱”依基线、模式、语言和cap；GPT5.4隐藏reasoning与local价投影分别记。仓库身份/源码，费用脚本静态查看，未重新跑API或复现全部记录。

所读版本与段落：EMNLP 2026 · Main official PDF; EMNLP正式PDF §3—4第3—8页；附录A第13—14页、C/D第19—20页、H/I第23页

### look-think

[Look and Think: Efficient Multimodal Reasoning via Modality-Decoupled Compression](https://aclanthology.org/2026.findings-acl.1241/)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: GPT5mini依据图/题/gold生成7861 M3CoT样本，OCR模型先提取文字，费用12.33美元是数据生成段。Qwen3VL2B Instruct/Thinking全流程SFT，4epoch/BF16；10checkpoint在独立validation选，测试单RTX3090/greedy4096。

**评估、规模、划分、指标、基线与预算**: Ctx Len是每次forward上下文长度求和，不是峰值窗口、输出token数或总显存。静态保留率.43/.45也非完整累积context比；默认多位置特殊片段计入生成/前向。训练金答案只用于teacher rationale，部署不需要gold。

**泛化、泄漏与成本条件**: 把保留不足一半context推成attention成本四分之一并非通用：AR decode访问已有KV主要随当步长度线性，且累积长度之比不能直接平方。需核实prefill、reintroduction和非attention计算。thinking文本/hidden可已带视觉信息，移除视觉KV不等彻底无视觉。最近互补步保护是结构启发式，不能保证更早细节完整；GPT错误来源标注非因果归因，且仅两2B骨干未证通用迁移。

所读版本与段落：ACL 2026 · Findings official PDF; ACL Findings正式PDF §3—4第3—8页；附录B.2/B.3第13页，数据与训练/评测设置

### entropy-conflict

[Demystifying Entropy Conflict: Why Reasoning Compression Stalls in Large Reasoning Models](https://aclanthology.org/2026.findings-emnlp.837/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: DS-R1-Distill1.5B/7B，DeepScaleR、VERL，8A800、每题8rollout，无KL，训练校准不碰测试。两个阶段仍各含正确性与长度权衡，不等数学上完全消除多目标冲突。

**评估、规模、划分、指标、基线与预算**: 报Pass@1、响应length和L-Acc效用；L-Acc以各base长度归一，同模型比有用，不能当统一跨模型计算或费用。案例将think计算移到post-think，需保留完整生成长度口径；未有墙钟、峰显存和训练总token账。

**泛化、泄漏与成本条件**: 定理只构造某一方向v的梯度投影在特定λ*相消，不证明整个梯度为0、Pareto驻点或训练必停。标量反例可在v抵消同时其他方向继续改进，不能把方向等式外推全局困境。高熵与gradient norm相关R≈.87不证明更新符号、连接词导致冗长或阶段法唯一修复；OE/OE*是特定实现/训练控制，不能推所有混合目标无效。正样本绝对advantage也改变优化对象。

所读版本与段落：EMNLP 2026 · Findings official PDF; EMNLP Findings正式PDF §3—5第3—8页；附录A—E第12—14页，含定理、训练参数和消融

### internalization

[When Internalization Fails: Finding Better Targets for Reasoning Compression](https://aclanthology.org/2026.findings-acl.734/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: NuminaMath1.5同10000题分8000/1000/1000，teacher完整轨迹先生成，短目标阶段carry LoRA但reset optimizer。T.3/max10000；仅一个有效student骨干，多teacher不等多student通用性。

**评估、规模、划分、指标、基线与预算**: token是每题所有解码的中位数，非均值总费用，未给真实wallclock/峰内存。首次k截断的额外post-think补偿是受控观察，训练保留率、think长度、最终总长分列。

**泛化、泄漏与成本条件**: 附录D明确段级删减+8latent可能不保留COCONUT原性质，失败只否定该直接适配，不能推出长链latent推理不可能。post-think由teacher已知答案自然写出，generic摘要/人写解法的分布与长度不同；连接词“therefore”频率是关联，未证保留该词就能恢复推理。困难题两者仍弱，没有统一样本精度等效证明。

所读版本与段落：ACL 2026 · Findings official PDF; ACL Findings正式PDF §3—5第3—8页；附录C/D第11—12页，含课程设置和COCONUT适配边界

### memory-utilization

[Bridging the Memorization-Utilization Gap: Near-Lossless Context Compression via Reinforcement Learning](https://aclanthology.org/2026.acl-long.682/)

**输入输出**: 文本/问题→压缩文本或潜在位置→答案

**训练来源、标注与预算**: CPT约1.02M样本、SFT144K/RL60K；FQLoRA部分全参，7B/32B共428/1208 H100 GPUh，RL16/8rollout，32/72B judge。不是只添加池化层或免费免训练编码。

**评估、规模、划分、指标、基线与预算**: 八QA集每1000含答案context，是压缩可用性而非检索召回全链路；LongBenchv2仅254题<100K，37.6对Full38.2。均值20runs/3warmup，H100单卡7B/4卡32B、FP16/FA2；不能把16×直接当TTFT或GPU总内存16×。

**泛化、泄漏与成本条件**: 高ROUGE重构不是逐事实精确可逆；n-gram多区引用支持隐式展开行为，未受控消融证明展开是性能提升唯一因果。相同架构/家族对照仍没有完全同额训练的uncompressed RL控制。PISCO/OSCAR不同骨干/既有训练域、maxcontext与OOM限制分开；Llama同家族补充有帮助但训练方式仍不同。独立块编码忽略跨块attention，多查询摊销与encoder成本尚需全账。

所读版本与段落：ACL 2026 · Main official PDF; ACL正式PDF §3—6第3—9页；附录D—K第15—17页，含同家族控制、生成长度、TTFT/内存与训练成本

### rrk

[Efficient Listwise Reranking with Compressed Document Representations](https://aclanthology.org/2026.emnlp-main.1336/)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: SPLADE top50、Jina0.6B teacher，MSMARCO .5M queries，每题16docs，另E2Rank .15M/BGE1.23M variants；2epoch约48h单A100，另PISCO预训练。annotation-free指没有新人工相关性标注，仍需teacher评分。

**评估、规模、划分、指标、基线与预算**: A100FP16/FA2，Jina因不兼容用SDPA；只计query scoring，离线压文档排除，加载预计算表<10%计入但跨query batching可不同。主表SPLADE top50、另BM25 top100/12集macro与pooled不同，不能拼表取最好。

**泛化、泄漏与成本条件**: 正文§4写8B、摘要/表1与表2写7B，记录骨干命名冲突，不自行改为另模型。16×基于训练128→8；2048→8为256×序列位置缩短，不等256×向量存储字节下降。完整RAG还要检索、压缩更新与回答，局部rerank加速不等最终answer保真/端到端速度。macro不显著不是等效检验；Wikipedia fact-checking集有明显劣势。未确认独立作者源码入口。

所读版本与段落：EMNLP 2026 · Main official PDF; EMNLP正式PDF §3—6第3—8页；表1/2/3/5/7和计时设置；第2页相关框架，部分表间文字有排版重复

### cpts

[CacheNotes: Task-Aware Key-Value Cache Compression for Reasoning-Intensive Knowledge Tasks](https://aclanthology.org/2026.eacl-long.309/)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 免参数训练，有离线CPT生成和任务模板，task-aware但query-agnostic；Llama8B/Qwen4B/14B，RULER加32B。CPT可以one-shot任务示例引导，非无任务先验的任意问题全保真。

**评估、规模、划分、指标、基线与预算**: LongBench16任务不同指标、RULER主4K6500对/string-match非strict EM，企业49文档×5合成题/LLM双答偏好非事实准确。性能512—2048预算与计时8K budget不是同一点。

**泛化、泄漏与成本条件**: 作者用39.4s离线对15.9s vanilla称约2题摊销，按该数字且线上.13s需至少3题；两段100K/128K输入也不完全对齐，不能认证通用break-even，更不是相对RAG两题回本。离线完整prefill OOM与动态corpus/合并缓存未解决；独立压块不能自动恢复跨文attention和位置。向量状态保留不保证任意后续任务细节。

所读版本与段落：EACL 2026 · Main official PDF; EACL Main正式PDF §3—5第3—8页、Limitations第9页；附录A/B第12—13页（synthetic构造/模板）

### manyicl

[Efficient Many-Shot In-Context Learning with Task-Level Compression and Instance-Level Retrieval](https://aclanthology.org/2026.findings-aacl.179/)

**输入输出**: 文本/问题→压缩文本或潜在位置→答案

**训练来源、标注与预算**: 免权重训练，Qwen14B关闭thinking/Gemma27B BF16 greedy，11 ManyICLBench任务，1K—16K池长跨3seed；synthetic每seed/预算256题，原始例外明确override default。

**评估、规模、划分、指标、基线与预算**: 单A100每query测检索/prefill/decode，prefix构建/压缩在共享pool题间摊销，summary生成额外离线排除；只给图中latency frontier，不臆造精确倍数。组合比单latent额外8条原文，pool同一并不等实际total budget相同。

**泛化、泄漏与成本条件**: 合成设计故意隔离规则/例外，可解释某失败但不能把“例外必先丢”推广所有压缩器/真实分布。检索取到相关证据也不保证模型优先服从。全长池、保留率和追加例子分别记；结果多数是跨长度均值，不能当同成本同长度的全局最优分配；还未自适应选择检索数或预算。

所读版本与段落：AACL-IJCNLP 2026 · Findings official PDF; AACL-IJCNLP Findings正式PDF §2—5第2—5页/Limitations第6页；附录A/B第7—8页（任务、例外生成和KV配置）

### repodistill

[RepoDistill: Distilling Repository Knowledge through Compression-Aware Budget Allocation and Policy Optimization](https://aclanthology.org/2026.findings-acl.217/)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: Qwen3Max每例10轨迹、两软件工程annotators选优κ.78，SFT5epoch/GRPO2epoch，32A100环境；12项目按8/2/2划分，无额外跨仓库泄漏主张。4B学预算，闭源可自行多调用或用4B预处理。

**评估、规模、划分、指标、基线与预算**: SWE-QA双judge×5次/五0—10分维度和，不是准确率百分比；CoderEval Pass@1/5/10，LongCodeU EM/Recall/BLEU分列。Direct无检索context，较它提升同时包含检索、训练和压缩，不当纯压缩因果效应；fixed LongCodeU另作补充。

**泛化、泄漏与成本条件**: 每函数离散ratio不是全局token硬cap，greedy MMR不保证代码依赖/语法完整。全账可能先完整扫描200K多次，闭源输入省66%不能直接当整个系统省66%或更快。测试只有两SWE项目，训练标签和最终judge仍有偏差；“No Training”指不更新参数而非没辅助调用。正式PDF作者匿名入口RepoDistill-6CE3与网页12B0不同，按对应版本记录，未冒称已取得源码。

所读版本与段落：ACL 2026 · Findings official PDF; ACL Findings正式PDF §2—4第3—8页；附录A.1第13—14页，human-in-loop、提示/数据/对照

### edd-pct

[Faster Speculative Decoding via Effective Draft Decoder with Pruned Candidate Tree](https://aclanthology.org/2025.acl-long.486/)

**输入输出**: 提示/前缀→草稿候选及验证→生成回答

**训练来源、标注与预算**: ShareGPT训练1epoch、A6000 48GB，Llama2Chat/Vicuna7/13B、batch1。sd/st按测量1.1/29.8ms或1.4/50.1ms校准，非与硬件无关固定界。

**评估、规模、划分、指标、基线与预算**: 主greedy，附录sampling T1；“acceptance rate”树场景为接受路径长/最大深度，并非全部候选token利用率。Walltime相对AR包括draft/verify，受batch/hardware/tree形状影响；未单列TTFT/峰显存/训练总GPUh。

**泛化、泄漏与成本条件**: 可靠图ECE .019来自Llama13B/MTBench按首拒前token条件统计，路径概率应是条件接受率连乘，排除拒后样本不自动保证独立；confidence近似不能当全分布精确接受率。简单sd−pj·st是局部期望代理，未建模树宽改变target验证成本与batch并行，不能称全局最优树。输出无损依赖正确target核验/残差重采样，草稿验证的理论保证与具体实现等价性分别判断

所读版本与段落：ACL 2025 · Main official PDF; ACL2025正式PDF §3—4/Limitations第3—9页，附录温度1表4—5第12页

### smartchunk

[SmartChunk Retrieval: Query-Aware Chunk Compression with Planning for Efficient Document RAG](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5c1ff00b27ba052039bb41531236baac-Abstract-Conference.html)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: 压缩编码器拟合生成摘要的嵌入；规划器以STITCH交替普通RL、带提示RL及困难例模仿学习，奖励联合答案、chunk使用、推理长度、格式及伪标签对齐。

**评估、规模、划分、指标、基线与预算**: 表1实际列NarrativeQA、QASPER、QuALITY、NQ与OOD NewsQA五项；主表使用GPT-4o judge与Recall@5答案span命中，附录另有ROUGE/F1。图3讨论训练+推理摊销。

**泛化、泄漏与成本条件**: 摘要“五个QA加一个OOD”与表1/§5.1的四个训练内加NewsQA口径不一致，按具体表报告；训练不是零成本，约2000查询的摊销交点只属于图3设置。

所读版本与段落：; ICLR2026正式版§4—5，pp.4—9，表1—3、图2—5。

### adacache

[AdaCache: Adaptive Caching and Context Augmentation for Efficient LLM Serving](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0c0d84e06a860e20ccd2907bff2b6339-Abstract-Conference.html)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 缓存与渐进上下文控制使用预训练Llama3-8B及Qwen3-4B/8B；设置为e5-base-v2检索、512-token块和默认top-6，置信阈值需要校准。

**评估、规模、划分、指标、基线与预算**: Llama3-8B、Qwen3-4B/8B，六个知识/QA数据集；RTX 6000 Ada 48GB，512-token块、e5-base-v2、默认top-6，EM与TTFT，图6拆分缓存和ACA。

**泛化、泄漏与成本条件**: 减少的是已召回上下文的处理，不是多轮远程检索；TTFT并非完整生成延迟。收益依赖跨请求复用和查询难度分布，置信门控不等独立正确性验证，需访问隐藏层与KV。

所读版本与段落：; ICLR2026正式版§3—4，pp.4—10，算法1、图5—8。

### sara

[SARA: Selective and Adaptive Retrieval-augmented Generation with Context Compression](https://aclanthology.org/2026.acl-long.661/)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: 先用Wikipedia对齐及重构训练encoder/projection并冻结读取器，随后以LoRA适配读取器；预训练为4张A100约36小时。

**评估、规模、划分、指标、基线与预算**: 9数据集、5读者/3家族；S2固定Mistral-7B与512/1024输入预算，S1摘要方法比较的后端口径另列。去重建下降7—9 F1；固定n改变k，k=10时两种输入趋同。OOD相关性增益大，但正确性只增0.3—2.2；压缩预训练约4×A100×36小时。

**泛化、泄漏与成本条件**: 正文称S1部分基线用GPT-4o，但表1caption称Mistral-7B，不能当完全匹配比较。附表11 TTFT19.91s却Latency1.98s且均标秒，时钟定义未闭合，不能写整链仅2秒或额外开销可忽略。改读者仍须适配，压缩会丢日期和数值细节。

所读版本与段落：ACL 2026 proceedings; ACL2026正式PDF §2—3 pp.2—8；A.1/A.3 pp.12—13，B.1—2/C/D pp.14—16，表11 p.20

### core-rag

[Less Is More: Elevating RAG via Performance-Driven Context Compression](https://proceedings.mlr.press/v306/cui26i.html)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: DeepSeek-V3教师摘要初始化Qwen2.5-1.5B压缩器；性能筛选SFT与GRPO各两轮，冻结Qwen2.5-14B读取器。RL使用8张H20、batch256、5个rollout，alpha由验证选择。

**评估、规模、划分、指标、基线与预算**: 2018-12-20 Wikipedia按100词无重叠切段；NQ用DPR、Trivia用DPR/BM25、Hotpot/2Wiki用MS-MARCO Contriever。前两集test、后两集dev；5段训练外推10段，并换读者及NQ转Hotpot。10段条件四集均值EM增3.3125点，四集平均证据token之和由5855降到170。SFT/RL各2epochs，RL八H20、batch256、5rollouts，alpha按验证集选。LongBench与随机噪声另列。

**泛化、泄漏与成本条件**: 任务分数保持与原文无损、逐例忠实性分别成立；NQ转Hotpot EM32.15低于完整32.99。随机无关段不代表自适应投毒。证据token排除了few-shot、问题和指令，压缩器还需读取/生成；附录B只有效率分析，未给推理实测时延表。过滤后训练量及独立种子不确定性未明，开放生成奖励扩展属于建议。

所读版本与段落：ICML 2026 proceedings; ICML2026正式PDF §3—4 pp.3—9表1—4；附录B/C与D.1/D.2 pp.13—14。

### prophetkv

[ProphetKV: User-Query-Driven Selective Recomputation for Efficient KV Cache Reuse in Retrieval-Augmented Generation](https://proceedings.mlr.press/v306/wang26y.html)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 无需微调；在独立缓存的512-token文档块上进行query-only注意力评分与选定token重算，产生在线额外前向。

**评估、规模、划分、指标、基线与预算**: Llama3.1-8B、Qwen2.5-14B、thinking Qwen3-14B用512-token块；RULER8k及4k/16k扩展、LongBench。20%重算时Llama RULER84.71对full88.82、LongBench50.80对50.19；Qwen2.5为88.60/90.28及53.43/54.86。H100 batch1 Llama16k TTFT1.13秒，对full5.23、EPIC1.08、CacheBlend1.29；StageI/II .050/1.082秒，采样峰值27.8GiB对full51.2。另测选分、层融合、上下文和块大小。

**泛化、泄漏与成本条件**: 任务均值保持与同答案或事实保证分别计量；StageI仍增加计算，所列EPIC时延更低。末尾query布局和注意力代理假设限制外推。oracle诊断先跑full/naive取特权分数，与实推分开。HF eager注意力时延不能直接推广至优化kernel、并发、构库和传输。Qwen3重复输出任务与Qwen2.5超长/OOM例明确排除；所读来源未提供已核作者Code入口。

所读版本与段落：ICML 2026 proceedings; ICML2026正式PDF §3—5 pp.3—8式1—7表1—2；附录E/F pp.17—18，内存、时延拆分、完整TTFT和任务排除。

### lazyattention

[LazyAttention: Efficient Retrieval-Augmented Generation with Deferred Positional Encoding](https://proceedings.mlr.press/v306/xia26f.html)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 主checkpoint Tulu3-Block-FT已针对Block-Attention微调；延迟位置编码以Triton kernel接入vLLM0.8.5.post1、PyTorch2.7和CUDA12.4。

**评估、规模、划分、指标、基线与预算**: 四QA集、H10096GB/GH200，统一paging/batch/显存，5文档请求的uniform与Zipfα2.1流量。摘要报偏斜下相对Block-Attn TTFT1.37倍/吞吐1.40倍。另有100k文档、10段/query、α1.1/1.5/2.1轨迹模拟；1GB高偏斜命中13.57%对7.27%，无限制中偏斜29.09/27.38。QA均值EM69.2对同vLLM Block69.3/full71.8；decode开销.13%。

**泛化、泄漏与成本条件**: 位置对齐精确性对应相同缓存块/BlockAttention运算，没有恢复缺失跨文档因果历史或保证full-attention答案。NarrativeQA59.7低于同vLLM61.0；服务与命中模拟文档数协议不同。收益依复用/显存/负载，hot缓存不含初始构建；跨硬件表也非独立复现。

所读版本与段落：arXiv:2606.04302v1; arXiv2606.04302v1 §2—4，PDFpp.2—9式1—7、表1—2、图4—5。

### hiprag

[HiPRAG: Hierarchical Process Rewards for Efficient Agentic Retrieval Augmented Generation](https://proceedings.iclr.cc/paper_files/paper/2026/hash/85255cf8f2d2318cc7cffd0b1bc66625-Abstract-Conference.html)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 主体Qwen2.5-3B/7B-Instruct在NQ/HotpotQA上PPO训练，4张A10080GB、400steps，每50步保存；GRPO group5与其他骨干另测。E5-base从2018Wikipedia返回top3；搜索检测使用GPT-4.1 mini/GPT-5 mini。

**评估、规模、划分、指标、基线与预算**: NQ、TriviaQA、PopQA、HotpotQA、2Wiki、MuSiQue、Bamboogle；CEM为答案包含而非严格EM，OSR/USR分别按搜索/非搜索步骤计分。表2提供同配置关闭过程奖励对照。

**泛化、泄漏与成本条件**: “过搜/欠搜”依赖检测器判断，不能当作逐动作真实因果效应；GPT-4.1 mini/GPT-5 mini的判别开销需另算。表1选最高平均CEM配置，不能把跨配置最高分等同单一默认策略。

所读版本与段落：; ICLR2026正式版§3—5，pp.4—9，式1—2、表1—2。

### distraction-aware-rag

[Beyond RAG vs. Long-Context: Learning Distraction-Aware Retrieval for Efficient Knowledge Grounding](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c7201deff8d507a8fe2e86d34094e154-Abstract-Conference.html)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: 冻结嵌入与回答LM，在LaRA定位/推理/比较划分上用正确性反馈训练小型Transformer及attention-pooling策略，预测Beta分布区间端点；不可回答任务由定位训练策略零样本迁移。

**评估、规模、划分、指标、基线与预算**: LaRA定位/推理/比较32k与128k，训练/测试8:2；Hallucination全为不可答，使用Location训练模型零样本评，另以Location/Comparison模型迁移HELMET NQ/HotpotQA。GPT-4o判正确；token相对LC、Location端到端延迟及10万/50万调用摊销训练成本，分开放/闭源模型报告。

**泛化、泄漏与成本条件**: 相似度带限制了可选集合，无法任意组合互补证据；学到的是特定模型/语料分布下答案效用，不是逐条事实真值。不可答任务直接训练会学无效拒答策略，作者已排除该训练目标；不能说所有六任务均独立训练8:2。总成本收益随部署量变化，token减少不自动同倍降延迟。

所读版本与段落：arXiv2509.21865v2 HTML; arXiv2509.21865v2 §3—5，算法1、表1—3、图3—5；Hallucination例外与零样本迁移协议。

### autosearch

[AutoSearch: Adaptive Search Depth for Efficient Agentic RAG via Reinforcement Learning](https://aclanthology.org/2026.findings-acl.1399/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 在NQ/HotpotQA上PPO训练Qwen2.5-3B/7B base，使用中间gold-EM/F1回报、外部观察mask、8张H20、1005steps、4096token；E5从2018Wikipedia取top3，累计回报GRPO另测。

**评估、规模、划分、指标、基线与预算**: Qwen2.5 3B/7B Base、NQ+Hotpot训练、E5/2018Wiki top3，六QA，8×H20、1005步、4096总token。7B均值EM46.8→48.0、搜索深度2.36→1.27相对Search-R1-base；三奖励消融、OSR及GRPO比较。SE=EM/平均深度，非实测货币效率。

**泛化、泄漏与成本条件**: 主表并非每任务质量或搜索次数都最好，复现基线与原作者结果不能直接混排。Fig6训练中的search time不是完整训练+索引+在线成本；最大搜索深度较低。附表4首行标OSR却复用主表SD数值，OSR应以主表2为指定口径，未强行合并。

所读版本与段落：Findings of ACL 2026 proceedings; Findings ACL2026正式PDF §3—5 pp.3—8，式1—12，C—E pp.12—13

### symbolic-languages

[When LLMs Develop Languages: Symbolic Communication for Efficient Multi-Agent Reasoning](https://proceedings.mlr.press/v306/pei26a.html)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 冻结骨干，每基准200–2000条带推理训练例用于离线演化，独立验证选第5代，评测4骨干；协议卡约500–2000token。

**评估、规模、划分、指标、基线与预算**: MMLU-Pro、GPQA-main、GSM8K、MATH500、AIME2021–2024、ScienceQA及HotpotQA；联合报告准确率和在线生成token，token等价费用另含指定前缀复用/缓存假设。

**泛化、泄漏与成本条件**: 符号解释器可实现性为理想假设；离线进化和500–2000token协议卡不能忽略；缓存系数随部署改变。

所读版本与段落：ICML 2026论文集PDF; PDF 3, 4, 5, 6, 7, 8, 19, 20；方法与主要实验，必要同PDF附录。

### acon

[ACON: Optimizing Context Compression for Long-horizon LLM Agents](https://proceedings.mlr.press/v306/kang26b.html)

**输入输出**: 文本/问题→压缩文本或潜在位置→答案

**训练来源、标注与预算**: 规则优化冻结执行代理权重，主设置为GPT-4.1代理/压缩器和o3优化器；小压缩器蒸馏另需训练及教师生成。

**评估、规模、划分、指标、基线与预算**: AppWorld test-normal168题、OfficeBench及8-objective QA；历史阈值4096或2048，观察1024/512/400依任务改变。完成分、平均峰值输入与token长度构造的dependency分列。

**泛化、泄漏与成本条件**: 峰值不含系统提示；dependency是长度代理，不等账单或时延。强压缩、历史观察同时压缩与小模型蒸馏需分别控制，精确信息任务仍可退化。

所读版本与段落：ICML2026 proceedings PDF; ICML正式PDF §3–4、表1–2；附录B.2–B.3/C

### agentspec-decoding

[AgentSpec: Speculative Decoding for Batch Inference of LLM Agents](https://aclanthology.org/2026.emnlp-main.585/)

**输入输出**: 提示/前缀→草稿候选及验证→生成回答

**训练来源、标注与预算**: 检索设计无需新增学习型草稿，运行时需块结构、历史索引与目标验证接口；设置为vLLM0.12.0 V1。

**评估、规模、划分、指标、基线与预算**: 单A10080GB、默认最大batch256、5次测量；Reflexion/USACO、DeepResearch、GAIA/OpenHands、SWE-bench Lite，3主模型；MiMo/MTP及非代理Spec-Bench另列。

**泛化、泄漏与成本条件**: goodput度量整工作流生成token/秒，不等终局成功率。效果依重复块、batch与硬件；所有任务尚无完整成对终局成功表，不能用验证机制代替实测任务保持。

所读版本与段落：EMNLP2026 proceedings PDF; EMNLP正式PDF §3–5、表1–2、附录A.1

### toolgate

[ToolGate: Token-Efficient Pre-Call Control for Tool-Augmented Vision-Language Agents](https://aclanthology.org/2026.emnlp-main.384/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 监督外部门控器，不更新VLM的RL策略；离线前后强制作答和轨迹结果构造标签。跨域训练排除五评测基准轨迹，同域gate另列。

**评估、规模、划分、指标、基线与预算**: Qwen3-VL30B/235B-FP8，六感知工具、温度0；V*、CVBench、HRBench4k/8k、MME-RealWorld-Lite，准确率宏均值、交互加工具输出token及每episode调用分列。

**泛化、泄漏与成本条件**: 前后作答是延迟/反事实效用代理，会漏保护性调用；收益含首次skip的终止规则。文本特征不能替代视觉核验，在线token账未覆盖离线探针/训练。

所读版本与段落：EMNLP2026 proceedings PDF; EMNLP正式PDF §4–8、表2–4、PDF5–9

### tokmem

[TokMem: One-Token Procedural Memory for Large Language Models](https://iclr.cc/virtual/2026/poster/10009482)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: 记忆学习阶段冻结骨干；默认APIGen组合先在辅助工具上LoRA，再冻结适配骨干训新token。0.20M仅记忆参数，未含先前适配。

**评估、规模、划分、指标、基线与预算**: SNI1000英语任务，各500train/50test，10/50/200/500/1000任务检查点，ROUGE-L和routing；APIGen50目标工具、5000合成train/500test、最多4call，另50辅助工具/5000适配。

**泛化、泄漏与成本条件**: 一token是每程序调用输入，不是总存储/训练免费。AST指标不是环境执行成功；组合依赖辅助工具组合训练，校准不代表可信度退休或跨骨干可移植。

所读版本与段落：arXiv2510.00444v2 (ICLR2026 header); arXiv2510.00444v2（ICLR2026标头）§2.2–2.4/3.1–3.4、表1–4、附录A/B及固定commit组合README

### online-memory-budget

[Are Online Skill and Memory Modules Always Worth Their Tokens? A Budget-Constrained Study of Web Agents](https://aclanthology.org/2026.emnlp-main.1657/)

**输入输出**: 任务/提示/预算→推理、动作或最终回答

**训练来源、标注与预算**: 原创预算实证研究，不新增学习型压缩器；辅助模块付在线推理费用。三骨干、三运行，中心设置不评离线技能长期摊销。

**评估、规模、划分、指标、基线与预算**: WebArena四域187/106/182/180共655任务、不含Map，任务加权成功及总token；WorkArena-L1 33类型×3seed仅Qwen3.6-27B；三次Any/All区别于单次成功率。

**泛化、泄漏与成本条件**: 未逐任务硬匹配token；结论限自包含在线Web，不外推离线技能摊销和强跨会话依赖。源码仅vanilla/AWM/ASI，ReasoningBank/WorkArena完整入口未定位。

所读版本与段落：EMNLP2026 proceedings PDF; EMNLP正式PDF §3.1–3.3/4–5表1–5，§6/8、附录C–F表6–8

### streammeco

[StreamMeCo: Long-Term Agent Memory Compression for Efficient Streaming Video Understanding](https://aclanthology.org/2026.findings-acl.647/)

**输入输出**: 文本/问题→压缩文本或潜在位置→答案

**训练来源、标注与预算**: 不重训任务模型；2张A10080GB、3次均值；聚类0.05、平衡0.1、衰减0.1；沿用M3-Agent图，Video-MME-Long把Gemini1.5Pro换为2.5Pro。

**评估、规模、划分、指标、基线与预算**: M3-Bench-robot/web、Video-MME-Long，文本节点删除比例、准确率和检索时延；固定30%压缩消融分离TMR。

**泛化、泄漏与成本条件**: 回答模型版本和检索分配影响收益；文字节点比例不等视觉token、物理字节或无限流固定内存。强压缩与TMR需配对消融。

所读版本与段落：ACL2026 Findings proceedings PDF; ACLFindings正式PDF §4.2–4.3/5.1/5.3表2

### memorycard

[MemoryCard: Topic-Aware Multi-Modal Clue Compression for Long-Video Question Answering](https://aclanthology.org/2026.emnlp-main.553/)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 冻结自读/回答模型；Qwen3-ASR转写、Qwen3-VL8B自读，离线构建费用单列；默认44卡为4高/8中/32低分辨率。

**评估、规模、划分、指标、基线与预算**: lmms-eval评Video-MME、MLVU、LongVideoBench；同回答器比较帧检索、完整卡片、无转写。卡数和分辨率共同改变视觉输入。

**泛化、泄漏与成本条件**: 语音访问、事件组织及渲染贡献需分离，构建与在线费用按重复查询工作负载摊销；单题实时场景未必回本。源中文姓名注释与PDF罗马字署名按显示变体保存。

所读版本与段落：EMNLP2026 proceedings PDF; EMNLP正式PDF §3.2/4/5.2表2、附录A.5–A.6

### eakv

[EAKV: An Entropy-Driven Adaptive KV Compression Framework for Long Video Understanding](https://proceedings.mlr.press/v306/hu26ab.html)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 无需参数训练；Qwen2/2.5-VL、LLaVA-Video、InternVL3.5，α0.3、τ1、上升/衰减0.8/0.1；需内部注意力与cache接口。

**评估、规模、划分、指标、基线与预算**: Video-MME、MLVU、LongVideoBench、LVBench，2FPS最多2048帧、lmms-eval；表4单A100、2048帧/256输出；4k/8k/16k配置分别比较。

**泛化、泄漏与成本条件**: ρ×帧数×每帧token×层×头预算随输入增长，不等无限流固定字节。熵只是分配代理；扩帧、cache量及组件需分别对照，总时间更短仍可首token更慢。

所读版本与段落：ICML2026 proceedings PDF; ICML正式PDF §3.1–3.5/4.1–4.4表4/6

### relaycaching

[RelayCaching: Accelerating LLM Collaboration via Decoding KV Cache Reuse](https://proceedings.mlr.press/v306/geng26a.html)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: Llama3.1-8B与Qwen2.5-Coder7B主要使用H20/BF16；另有Qwen3-0.6B、512前缀与2048输出的受控TTFT实验。需要模型内部缓存访问。

**评估、规模、划分、指标、基线与预算**: GSM8K、MMLU、HumanEval及AIME分别报告任务质量与延迟。跨机传输实验以限制NVLink模拟InfiniBand；预填充时间、完整任务时间与代理数分开。

**泛化、泄漏与成本条件**: 相同或兼容骨干与缓存布局是复用条件；阈值不是固定硬预算。组件TTFT不等整个多代理任务加速；受控传输模拟不等实测多节点部署。

所读版本与段落：ICML2026 proceedings PDF; ICML Sections 3–5; PDF 3–7 and 9

### dual-latent-memory

[Dual Latent Memory for Visual Multi-agent System](https://proceedings.mlr.press/v306/yu26bf.html)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: 冻结主VLM，三阶段训练外部记忆模块；GQA训练排除测试样本，8张H200141GB，容量50。五种VLM、四种规模、六种拓扑；熵窗16、λ0.5。

**评估、规模、划分、指标、基线与预算**: MMBench、MMStar、RealWorldQA、SimpleVQA及Muir、BLINK、MVBench、LVBench分别测视觉问答。输出token与视觉编码、潜在模块和通信计算分列。

**泛化、泄漏与成本条件**: 需要白盒隐状态和外部模块训练；输出token不能代表全部时延。InternVL均值token字段与逐单元格不一致，保留可定位工作点。通用首次提交日期不直接视为arXiv首次日期。

所读版本与段落：ICML2026 proceedings PDF; ICML method and experiments; PDF 3 and 6; source named protocol reading

### convx

[ConvX: A Lightweight Converter to Bridge Indexed Dense Representations and Large Language Models for Retrieval-Augmented Generation](https://aclanthology.org/2026.findings-acl.1823/)

**输入输出**: 查询/检索证据→选择或压缩证据→答案

**训练来源、标注与预算**: SPLADE检索、SFR离线编码、Mistral7B；2.5M Wiki-KILT段落、top5。三阶段分别28/60/9GPU小时。

**评估、规模、划分、指标、基线与预算**: NQ、TriviaQA、HotpotQA、ASQA、PopQA；跨度EM与压缩率配对，转换器延迟/GFLOPs及完整RAG成本分开。

**泛化、泄漏与成本条件**: 向量扩展仍丢失事实；未经实测的检索器替换不推为即插即用。p>0.05表示未检出差异，不能据此认定等效。压缩器时延不代表全部检索回答费用。

所读版本与段落：ACL2026 proceedings PDF; ACL Findings Sections 3–4; Tables 1–3; Figures 3–4; Appendices A–B

### hermes

[HERMES: KV Cache as Hierarchical Memory for Efficient Streaming Video Understanding](https://aclanthology.org/2026.acl-long.381/)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 无需新训练；Qwen2.5-VL、LLaVA-OneVision，16帧每块，逐层4k/6k缓存，深/中/浅比例30/60/10，FP16贪心。

**评估、规模、划分、指标、基线与预算**: VideoMME无字幕、OVO、EgoSchema dev等；准确率H200、时延A800，分硬件报告。固定总缓存与分层分配另测。

**泛化、泄漏与成本条件**: 位置更新策略随流式/离线任务变化；通用探针查询不等已知未来用户问题。硬件与骨干不同的时延保持分组。

所读版本与段落：ACL2026 proceedings PDF; ACL Section 3; main experiments; Tables 5–8

### dscache

[Decouple and Cache: KV Cache Construction for Streaming Video Understanding](https://proceedings.mlr.press/v306/pang26a.html)

**输入输出**: 上下文/查询及缓存状态→保留/重算缓存→回答

**训练来源、标注与预算**: 无需训练；LLaVA-OneVision0.5B/7B与Qwen2.5-VL7B。保存长度lU、参与计算lL、近期窗口lI分别控制。

**评估、规模、划分、指标、基线与预算**: StreamingBench实时2500问题、OVO、RVS-Ego/RVS-Movie；RVS0.5FPS与Table4的1FPS分开。

**泛化、泄漏与成本条件**: 更高质量伴随该工作点查询时间增加。RoPE平移等价需要保留相对距离，不能推广到任意历史重排/截断。此为自回归流式缓存方法。

所读版本与段落：ICML2026 proceedings PDF; ICML Sections 3.1–3.2, 4.1–4.3, 5.1 and 5.3; Tables 4–5

### vidlada

[VidLaDA: Bidirectional Diffusion Large Language Models for Efficient Video Understanding](https://proceedings.mlr.press/v306/he26c.html)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: LLaDA8B、SigLIP2-SO400M、2×2池化；短视频预训练、时间扩展、长视频训练。MARS自身无需新训练，默认64帧与LLaDA-V32帧分列。

**评估、规模、划分、指标、基线与预算**: VideoMME无字幕、MLVU、LVBench、LongVideoBench、EgoSchema；相同模型内配对缓存对照，batch1、CoT设置。

**泛化、泄漏与成本条件**: 完整离线上下文双向读取不同于因果流式处理；跨架构差异混合了训练、帧数和骨干。理论界依赖条件。代码入口与实际已存源码分别记录。

所读版本与段落：ICML2026 proceedings PDF; ICML method and experiments; MARS mechanism; PDF 3 and 6

### flexmem

[Scaling the Long Video Understanding of Multimodal Large Language Models via Visual Memory Mechanism](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Scaling_the_Long_Video_Understanding_of_Multimodal_Large_Language_Models_CVPR_2026_paper.html)

**输入输出**: 图像/视频/问题→选择或合并视觉状态→回答

**训练来源、标注与预算**: 主LLaVA-Video/OneVision冻结，索引线性权重需要拟合；离线512/1024帧，读取器13k/7k预算；OVO1FPS另列。

**评估、规模、划分、指标、基线与预算**: TimeScope、LVBench、MLVU、VideoMME、LongVideoBench及OVO；已知问题的编码选择与未知问题索引选择分开。

**泛化、泄漏与成本条件**: 读取器预算不约束整个历史库；快速索引保留质量随任务变化。正式CVF记录只支持2026年份，月份保持未指明。

所读版本与段落：CVPR2026 official open-access PDF; CVPR method and experiments; Table 5; PDF 3 and 6

### speco

[SpeCo: Unifying Draft Model Training for Speculative Decoding](https://arxiv.org/abs/2612.23918)

**输入输出**: 数学提示与策略模型特征→草稿生成与目标模型验证→采样轨迹及策略更新

**训练来源、标注与预算**: Qwen3-8B配合DSpark，在DAPO-Math-17k上用GRPO训练。每批64个提示，每个提示采样5次，回答上限8192个token。单机4张GPU训练100步，16张NPU训练200步。

**评估、规模、划分、指标、基线与预算**: 表1在各硬件上分别以关闭推测解码的同步训练为基线，报告平均采样耗时、完整训练步耗时与区间末接受长度。GPU跟踪训练奖励，NPU每5步验证AIME 2024的top-1准确率。

**泛化、泄漏与成本条件**: 异步采样只计与其他计算重叠后仍需等待的时间。整步计时包含在线适配，排除检查点读写和验证。论文报告单次运行，耗时下降不能直接换算成输出token减少量。

所读版本与段落：arXiv 2612.23918v1，§4–5.2，表1、图3–4
