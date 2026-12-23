# 论文详解

[返回论文目录](../README.md)

方法与数值对应所列正文版本。数据权限、reader、候选预算、构库、训练、更新和推理成本分别比较。

## [2023-10 · 公开记录] LLMLingua

LLMLingua: Compressing Prompts for Accelerated Inference of Large Language Models

**作者：** Huiqiang Jiang；Qianhui Wu；Chin-Yew Lin；Yuqing Yang；Lili Qiu

**出处：** EMNLP 2023 · Main · [Paper](https://aclanthology.org/2023.emnlp-main.825/) · [PDF](https://arxiv.org/pdf/2310.05736v2) · [Code](https://github.com/microsoft/LLMLingua)

**方法重点：** 通过分层预算、迭代token删除与小模型指令对齐，压缩示例和上下文，同时保留高压缩时的任务损失。

**方法与机制：** 预算控制器分别处理指令、问题与示例；粗粒度筛选先保语义完整，再以约100-token分块迭代估计条件困惑度，保留信息量较高的token。迭代的条件上下文区别于一次独立打分。

**训练与辅助成本：** 以Alpaca指令数据对齐压缩小模型，实验使用Alpaca-7B或GPT2-Alpaca；读取器为GPT-3.5-Turbo-0301、Claude-1.3，temperature 0。推理删除不更新读取器，不表示压缩器从未训练。

**实验协议与预算：** GSM8K、BBH、ShareGPT及Arxiv-March23；不同任务对应不同few-shot/长度限制。费用估算用论文当时API单价，参数量FLOPs近似依赖7B/175B和实现假设。

**结果与负例：** 表2 GSM8K：Full准确率78.85%/2366输入token；约5×为79.08%/446，约20×为77.33%/117。BBH高压缩工作点56.85%/110，Full70.07%，不能概括全部任务均几乎无损。；表6 GSM8K在V100 32GB压缩加API请求：Full8.6秒；5×2.3秒含0.3秒压缩，10×1.3秒含0.2秒压缩。输出长度也变化，不能据此外推任意服务的固定加速。；表3去掉迭代压缩，1-shot约束下GSM8K从79.08降到72.93；各消融长度并非完全一致。

**适用边界：** 高困惑度不必然等于答案证据；强压缩可以损伤推理和结构。GPT-4恢复案例不证明可逆或无损；须纳入压缩模型加载、推理和目标服务计时。

**正文版本：** arXiv 2310.05736v2（§4—5，表1—6；Limitations；附录A/B/D）

**日期：** 公开记录 2023-10-09

**结果版本入口：** [Body](https://arxiv.org/html/2310.05736v2)

**发表来源：** [Venue](https://aclanthology.org/2023.emnlp-main.825/)

## [2023-10 · 公开记录] LongLLMLingua

LongLLMLingua: Accelerating and Enhancing LLMs in Long Context Scenarios via Prompt Compression

**作者：** Huiqiang Jiang；Qianhui Wu；Xufang Luo；Dongsheng Li；Chin-Yew Lin；Yuqing Yang；Lili Qiu

**出处：** ACL 2024 · Main · [Paper](https://aclanthology.org/2024.acl-long.91/) · [PDF](https://arxiv.org/pdf/2310.06839v2) · [Code](https://github.com/microsoft/LLMLingua)

**方法重点：** 用问题相关困惑度、文档重排、动态预算和子序列恢复，处理长上下文中的噪声与位置偏差。

**方法与机制：** 粗粒度以给定文档后的问题似然排序，细粒度使用问题条件下的对比困惑度；按重要性分配长度并重排文档，生成后用压缩/原文子序列映射恢复实体。不是只改变删除率。

**训练与辅助成本：** Llama-2-7B-Chat压缩，GPT-3.5-Turbo-0613/16k及LongChat-13B-16k读取，temperature 0。问题条件压缩通常需每个query重新计算，不能直接当跨问题共享缓存。

**实验协议与预算：** NaturalQuestions、LongBench、ZeroSCROLLS等；V100 32GB计时包含压缩与API请求，保留不同长度约束和读取模型。答案恢复、顺序及预算的消融分别检查。

**结果与负例：** 表1 NQ、gold位置10：Full54.1%/2946token；约4×且不重排71.2%/748，重排后75.5%。相对Full的21.4个百分点增益含位置重排的作用。；表2 LongBench：Full平均44.0/10295token/15.6秒；2000-token约束48.3/1822/6.1秒；3000约束48.8/3283/10.0秒。指标均值不等于统一QA准确率。

**适用边界：** 改善可来自减少截断、重排和证据选择，不能全归因于少token。问题感知增加压缩开销，细微语义和多跳证据仍可能损失；API网络与输出长度影响总时延。

**正文版本：** arXiv 2310.06839v2（§4—5，表1—4；Limitation；附录B/C/D）

**日期：** 公开记录 2023-10-10

**结果版本入口：** [Body](https://arxiv.org/html/2310.06839v2)

**发表来源：** [Venue](https://aclanthology.org/2024.acl-long.91/)

## [2024-03 · 公开记录] LLMLingua-2

LLMLingua-2: Data Distillation for Efficient and Faithful Task-Agnostic Prompt Compression

**作者：** Zhuoshi Pan；Qianhui Wu；Huiqiang Jiang；Menglin Xia；Xufang Luo；Jue Zhang；Qingwei Lin；Victor Rühle；Yuqing Yang；Chin-Yew Lin；H. Vicky Zhao；Lili Qiu；Dongmei Zhang

**出处：** ACL 2024 · Findings · [Paper](https://aclanthology.org/2024.findings-acl.57/) · [PDF](https://arxiv.org/pdf/2403.12968v2) · [Code](https://github.com/microsoft/LLMLingua)

**方法重点：** 把GPT-4删词结果蒸馏成双向编码器的keep/drop分类，换取问题无关的并行文本压缩。

**方法与机制：** GPT-4被要求只删词、保持顺序，匹配生成词与原文后构造标签，并过滤高变异或对齐不良样本。XLM-RoBERTa-large/mBERT为每词聚合子词保留概率，选top预算并恢复原顺序；单独结合LongLLMLingua是另一配置。

**训练与辅助成本：** 以MeetingBank为核心构造蒸馏标签；分类器训练10epochs、Adam、1e-5、batch10。teacher标签和压缩器训练成本发生在离线，不适用于纯免训练归类。

**实验协议与预算：** MeetingBank QA/摘要、LongBench、ZeroSCROLLS及GSM8K/BBH；部分基线沿用先前论文。whole-word预算与读取器tokenizer可能不同，不能保证API token严格等于指定词数。

**结果与负例：** 表1 MeetingBank QA：Full EM87.75/3003token，LLMLingua-2为86.92/970（约3.1×）；摘要ROUGE-L35.15→34.24。；表2 LongBench约2000约束：LLMLingua-2平均39.1/1954token；Full44.0/10295，问题感知LongLLMLingua48.0/1809，问题无关接口具有质量取舍。；表5 MeetingBank、V100 32GB：5×配置总时延14.9→5.2秒，压缩0.4秒；不同配置的输入/生成长度同时变化。

**适用边界：** 蒸馏指令鼓励忠实，不构成所有任务关键证据保留保证；会议域与分布外结构任务要分开验证。问题无关便于复用，但不保证效果优于问题感知；恢复案例不等于无损。

**正文版本：** arXiv 2403.12968v2（§3—5，表1—5；Limitations；附录H/I/K/P）

**日期：** 公开记录 2024-03-19

**结果版本入口：** [Body](https://arxiv.org/html/2403.12968v2)

**发表来源：** [Venue](https://aclanthology.org/2024.findings-acl.57/)

## [2024-04 · 公开记录] SnapKV

SnapKV: LLM Knows What You are Looking for Before Generation

**作者：** Yuhong Li；Yingbing Huang；Bowen Yang；Bharat Venkitesh；Acyr Locatelli；Hanchen Ye；Tianle Cai；Patrick Lewis；Deming Chen

**出处：** NeurIPS 2024 · Main Conference · [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/28ab418242603e0f7323e54185d19bde-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2404.14469v2) · [Code](https://github.com/FasterDecoding/SnapKV)

**方法重点：** 利用prefill尾部观察窗口的逐头注意力，池化选出prompt KV，减少后续decode访问。

**方法与机制：** 最后一段query对前缀KV投票，每个头池化聚合相邻信息，再选固定容量减去观察窗口的top-KV并拼回完整窗口。只冻结选出的prompt缓存；新生成的KV仍追加。

**训练与辅助成本：** 无需参数微调，需访问各层/头注意力及缓存；完整prompt仍先prefill。选择依赖当前指令/问题，未证明任意新query可安全复用同一子集。

**实验协议与预算：** LongBench使用观察窗口32、pool kernel7；needle示例另用窗口16/kernel5。固定生成长度的decode计时、各骨干质量、内部RAG基准与Medusa组合实验分别保留。

**结果与负例：** §5.1单A100 80GB、LWM-Text-Chat-1M、固定生成512、容量2048：16k输入/batch2的decode约3.6×；8.2×指同batch可处理输入16k→131k，不是实测峰值显存直接缩小8.2×。；表1 Mistral-7B、1024缓存：GovReport32.85→25.89，Qasper33.06→29.51，存在明显任务损失。；表2 Command-R35B、4k缓存：相对质量聚合9.866→9.819；380k needle演示仅说明该设置可运行，不证明模型原生长度能力得到扩展。

**适用边界：** 不降低完整prefill的原始计算；生成缓存随输出增长。内部RAG数据未公开，长输入可运行不等于所有细节可恢复；不能相乘不同实验的最高加速比。

**正文版本：** arXiv 2404.14469v2（§4—6，表1—4；附录A/B）

**日期：** 公开记录 2024-04-22

**结果版本入口：** [Body](https://arxiv.org/html/2404.14469v2)

**发表来源：** [Venue](https://proceedings.neurips.cc/paper_files/paper/2024/hash/28ab418242603e0f7323e54185d19bde-Abstract-Conference.html)

## [2024-12 · 公开记录] Dynamic-VLM

Dynamic-VLM: Simple Dynamic Visual Token Compression for VideoLLM

**作者：** Han Wang；Yuxiang Nie；Yongjie Ye；Deng GuanYu；Yanjie Wang；Shuai Li；Haiyang Yu；Jinghui Lu；Can Huang

**出处：** ICCV 2025 · [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_Dynamic-VLM_Simple_Dynamic_Visual_Token_Compression_for_VideoLLM_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Wang_Dynamic-VLM_Simple_Dynamic_Visual_Token_Compression_for_VideoLLM_ICCV_2025_paper.pdf)

**方法重点：** 在总视觉预算下调整每帧token数与帧数，并以大规模合成视频QA训练适应可变压缩。

**方法与机制：** 逐帧视觉特征经动态压缩后连接时间戳和问题；比较pooling、ToMe和pruning，简化训练消融中adaptive pooling最好并成为默认。推理每帧token取min(总预算/帧数,576)。

**训练与辅助成本：** 先558K对齐再端到端图像/视频训练，包含约2M GPT-4V/4o合成QA；图像阶段每帧16—576随机token，视频训练16K上下文。性能变化包含训练数据、训练策略与压缩结构多种因素。

**实验协议与预算：** 多选VideoMME/MLVU/TempCompass/EgoSchema/PerceptionTest；另有开放VideoQA和多图零样本测试。默认greedy，1FPS并按最大帧均采样；主实验最多120帧。

**结果与负例：** 正式表3，7B VideoMME无/有字幕60.9/64.0%，LLaVA-OneVision7B58.2/61.5%；这不是只替换压缩模块的因果差分。；表6固定12K视觉预算：36token/帧、最多333帧58.7%；100token/帧、120帧60.9%；256token/帧、46帧59.3%。更多帧或更细单帧均不单调更好。

**适用边界：** 开放VideoQA用GPT-3.5-turbo-0613评分，与0301/N/A基线分列；论文明确裁判版本影响可超过10pp，不做跨裁判绝对排序。没有从主表质量直接推算统一墙钟加速或API费；训练与合成数据费用也不能省略。

**正文版本：** ICCV2025官方正文PDF（§3—6表2—6，正文页3—8）

**日期：** 公开记录 2024-12-12

**结果版本入口：** [Body](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_Dynamic-VLM_Simple_Dynamic_Visual_Token_Compression_for_VideoLLM_ICCV_2025_paper.html)

**发表来源：** [Venue](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_Dynamic-VLM_Simple_Dynamic_Visual_Token_Compression_for_VideoLLM_ICCV_2025_paper.html)

## [2024-12 · 公开记录] EXIT

EXIT: Context-Aware Extractive Compression for Enhancing Retrieval-Augmented Generation

**作者：** Taeho Hwang；Sukmin Cho；Soyeong Jeong；Hoyun Song；SeungYoon Han；Jong C. Park

**出处：** Findings · ACL 2025 · [Paper](https://aclanthology.org/2025.findings-acl.253/) · [PDF](https://aclanthology.org/2025.findings-acl.253.pdf) · [Code](https://github.com/ThisIsHwang/EXIT)

**方法重点：** 将候选句与所属整段文档共同输入分类器，并行预测Yes/No后按原顺序重组证据。

**方法与机制：** 句子级抽取，评分为P(Yes)/(P(Yes)+P(No))，阈值0.5；每个候选带其所在文档上下文。避免自回归生成摘要，也区别于孤立句子的相似度筛选。

**训练与辅助成本：** HotpotQA支持句标注训练Gemma-2B-it分类器，含正例、同文档hard negatives和随机负例；427k句，4-bit/float16、LoRA rank64。附录B报告训练约90h；不是免训练方法。

**实验协议与预算：** Contriever-MSMARCO，2018-12 Wikipedia；NQ/TQA/HQA/2Wiki；8B用单A100-80GB，70B用4卡。主要效率口径包含压缩及读取生成；表1、图4和表2是不同报告设置，数值不合并为同一速度比。

**结果与负例：** 正式版表1，Llama-3.1-8B四QA平均：EM 34.4→37.9，F1 44.8→47.5，压缩+生成时延约1.0→0.8秒；70B平均EM 38.8→42.5。；表2单A100：EXIT压缩35.44+读取2.96=38.40 TFLOPs，超过raw读取13.04；时延0.88对0.95秒。更少token、更多FLOPs和略短时延可以同时出现。

**适用边界：** 更大分类器可增加准确率但抵消时延收益：HQA上Gemma7B约1.50秒，超过无压缩。保留更多相关句有利质量，但并不使所有查询都达到固定最高压缩率。与固定句数消融的token预算不同，不能把差分全归因于自适应策略。

**正文版本：** ACL 2025 Findings official PDF（§3—5；§6.1—6.5表1—3、图3—5；附录B.1—B.4及C.5）

**日期：** 公开记录 2024-12-17

**结果版本入口：** [Body](https://aclanthology.org/2025.findings-acl.253.pdf)

**发表来源：** [Venue](https://aclanthology.org/2025.findings-acl.253/)

## [2024-12 · 公开记录] TALE

Token-Budget-Aware LLM Reasoning

**作者：** Tingxu Han；Zhenting Wang；Chunrong Fang；Shiyu Zhao；Shiqing Ma；Zhenyu Chen

**出处：** Findings · ACL 2025 · [Paper](https://aclanthology.org/2025.findings-acl.1274/) · [PDF](https://aclanthology.org/2025.findings-acl.1274.pdf) · [Code](https://github.com/ControllableModel/TALE)

**方法重点：** 区分在线估计预算并提示的TALE-EP，与离线搜索短而正确样本后进行SFT/DPO的TALE-PT。

**方法与机制：** 先观察过小预算可能反而使实际输出变长的token elasticity；EP由模型预测合理预算再答题，PT利用带真值的离线预算搜索构造目标。搜索能否保持正确、估计预算是否合理以及最终输出长度是不同问题。

**训练与辅助成本：** EP不做参数训练，但额外调用预算估计器；PT需要离线多次生成、正确性检查和SFT/DPO。真值参与离线目标生成，不能把搜索最优预算当作测试时免费可得的oracle。

**实验协议与预算：** GSM8K、答案可从题面读取的GSM8K-Zero及MathBench；输出token和包含输入/缓存的历史费用分别列。API价格属于论文当时设置，不作为今日报价。

**结果与负例：** 正式版表3，GPT-4o-mini六任务平均：Vanilla CoT准确率83.75%、输出461.25；TALE-EP为81.03%、148.72。明显省token同时平均下降2.72个百分点。；表5，Llama3.1-8B的GSM8K：CoT77.56%/241.51token；PT-SFT78.57%/139.63；PT-DPO74.11%/149.93。两种训练不能合并为同等保精度。

**适用边界：** 表3说明文字80.22%/138.53与表内Average81.03%/148.72不同，本条锚定表格行。GSM8K-Zero体现过度推理，但不能代表困难数学。预算提示不等于硬解码长度上限。跨模型MathBench-College存在准确率下降；全部节省应计预算估计调用。

**正文版本：** ACL 2025 Findings official PDF（§4算法1—2；§5；§6表3—5；arXiv版本记录）

**日期：** 公开记录 2024-12-24

**结果版本入口：** [Body](https://arxiv.org/html/2412.18547v6)

**发表来源：** [Venue](https://aclanthology.org/2025.findings-acl.1274/)

## [2025 · 年份] TEVA

Token-Efficient VLM: High-Resolution Image Understanding via Dynamic Region Proposal

**作者：** Yitong Jiang；Jinwei Gu；Tianfan Xue；Ka Chun Cheung；Pavlo Molchanov；Hongxu Yin；Sifei Liu

**出处：** ICCV 2025 · Main · [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Jiang_Token-Efficient_VLM_High-Resolution_Image_Understanding_via_Dynamic_Region_Proposal_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Jiang_Token-Efficient_VLM_High-Resolution_Image_Understanding_via_Dynamic_Region_Proposal_ICCV_2025_paper.pdf)

**方法重点：** 在视觉编码前按query提出并检测相关区域，以固定总patch预算混合低分辨率全局和高分辨率局部。

**方法与机制：** Llama3.1根据问题提出主体、GroundingDINO检出ROI，按面积分配局部patch并去重；仿射双线性采样，同时编码空间变换矩阵位置。主729个视觉token=256全局+473动态，不是生成后层剪枝。

**训练与辅助成本：** 四阶段：595K对齐、4M SO适配vision、4M SO+1M ShareGPT整模、4.17M指令；SO由caption文本生成约8M QA再检测过滤。vision/adapter/LLM有阶段性解冻，非免训练即插即用；两proposal组件也需推理。

**实验协议与预算：** V*/MMERealWorld及八通用任务；样本TEVA原分辨率、其他模型默认最大分辨率，跨模型/训练数据不同不作纯压缩因果排名。主文单A100例5K图2.5秒仅特定示例，不推全部请求；主PDF无完整训练GPUh。

**结果与负例：** 正式表1 V* 7B：AR76.5/SRR77.6/OCR83.3；对V*自身74.7/76.3/80.0。V*耗时相对TEVA为AIP7.53×、FPI12.31×，不是所有基线均12×，SpatialGPT FPI仅1.05×。；表4 TEVA3B静态256→256+473动态：V*45.0→61.6、TextVQA44.5→66.8，但同时总token增长；不能只归因位置。无SO训练TextVQA58.7对66.8，显示数据贡献。

**适用边界：** 文本密集且信息均匀时无明显ROI可优先，作者承认优势受限；主体提议或检测漏检可能丢关键区域。正文称减少至144patch但同表80动态+81静态=161，保留算术不一致不改原表；首次时间仅官方2025年，不从会议月猜首发。

**正文版本：** ICCV 2025 official PDF pp24147—24158（ICCV正式PDF §3—4.4、表1—4）

**结果版本入口：** [Body](https://openaccess.thecvf.com/content/ICCV2025/papers/Jiang_Token-Efficient_VLM_High-Resolution_Image_Understanding_via_Dynamic_Region_Proposal_ICCV_2025_paper.pdf)

**发表来源：** [Venue](https://openaccess.thecvf.com/content/ICCV2025/html/Jiang_Token-Efficient_VLM_High-Resolution_Image_Understanding_via_Dynamic_Region_Proposal_ICCV_2025_paper.html)

## [2025-01 · 公开记录] EHPC

Efficient Prompt Compression with Evaluator Heads for Long-Context Transformer Inference

**作者：** Weizhi Fei；Xueyan Niu；Guoqing Xie；Yingqing Liu；Bo Bai；Wei Han

**出处：** NeurIPS 2025 · Main Conference · [Paper](https://arxiv.org/abs/2501.12959) · [PDF](https://proceedings.nips.cc/paper_files/paper/2025/file/e356ed5f27885c79c7cb597bb1107c94-Paper-Conference.pdf)

**方法重点：** 用合成证据探针定位 evaluator heads，再在早期预填充中打分并按原顺序保留重要 token。

**方法与机制：** 一次按模型进行的Needle-in-a-Haystack探测定位高证据得分层及头；推理时聚合观察窗口对输入的注意力，池化后删去低分token。EMI用本地模型压缩后交给另一模型，NMI则用同一模型完成压缩与推理。

**训练与辅助成本：** 不进行压缩器参数训练，但需要可读取内部注意力的本地模型及模型对应的探针校准；不能理解为只调用黑盒API就能完成压缩。EMI的目标读取模型可以是黑盒API。

**实验协议与预算：** Llama-3.1-8B进行压缩，greedy/temperature 0；表5压缩设备为48GB显存GPU。表4约2000/3000目标长度与表5的2048计时设置分别保留。NMI另与H2O、SnapKV、GemFilter在缓存长度约束下比较。

**结果与负例：** 正式版表4：约2000-token约束下，LongBench平均49.6，原始prompt为44.0；这是多任务指标的论文内汇总，非统一QA准确率。；表5：平均14354→2048 token的子集上，压缩0.88秒，后续推理1.11秒，总计1.99秒；全prompt的ChatGPT-3.5-Turbo为2.16秒。0.88秒不能写成完整回答时延。

**适用边界：** 合成探针上的头稳定性和下游效果是经验结果，不保证任意任务证据都被保留。需要本地内部访问；跨API服务的时延、计费与本地压缩成本须共同计算。

**正文版本：** NeurIPS 2025 official PDF（§3.1—3.5；§4表2—3；§5.1—5.2表4—5）

**日期：** 公开记录 2025-01-22

**结果版本入口：** [Body](https://proceedings.nips.cc/paper_files/paper/2025/file/e356ed5f27885c79c7cb597bb1107c94-Paper-Conference.pdf)

**发表来源：** [Venue](https://proceedings.nips.cc/paper_files/paper/2025/hash/e356ed5f27885c79c7cb597bb1107c94-Abstract-Conference.html)

## [2025-01 · 公开记录] PISCO

PISCO: Pretty Simple Compression for Retrieval-Augmented Generation

**作者：** Maxime Louis；Hervé Déjean；Stéphane Clinchant

**出处：** Findings · ACL 2025 · [Paper](https://aclanthology.org/2025.findings-acl.800/) · [PDF](https://aclanthology.org/2025.findings-acl.800.pdf) · [Code](https://github.com/naver/pisco)

**方法重点：** 用原文读取器生成的回答做序列级蒸馏，同时适配压缩器和读取器，将文档转为可预计算软向量。

**方法与机制：** 每段追加memory tokens，取隐藏状态作为文档表示；压缩与解码使用不同LoRA。teacher读原文和问题生成silver回答，以回答序列的交叉熵训练两个模块。无需额外重建预训练是其训练选择，不是完全不训练。

**训练与辅助成本：** 453k Wikipedia问题，128-token片段、每题5个检索文档；16×时每文档8个向量。正式PDF摘要写48h/单A100，Anthology网页摘要写24h；本页不把这两个记录混成一致耗时。

**实验协议与预算：** BERGEN；SPLADE-v3检索与DeBERTa-v3重排；通用集为ASQA/HotpotQA/NQ/TriviaQA/PopQA，greedy，最多128输出token。跨方法表中有不同骨干和单文档限制，不能把整张表当严格同条件排行榜。

**结果与负例：** 正式版表2，5文档通用QA平均Match：Mistral-7B raw 0.71，PISCO16× 0.68；Llama-3.1-8B 0.69→0.69；Solar10.7B 0.73→0.74。表值均经四舍五入。；§4.3的预训练收益主要出现在低微调样本量；训练到约450k问题时额外预训练收益很小，不能外推为所有软压缩都无需预训练。

**适用边界：** 128-token文档→8向量不等于端到端16倍加速；离线编码、索引与teacher训练成本需要另计。ParaphraseRC等域存在性能损失；标准Wikipedia QA上的接近表现不能代替对新事实的测试。当前仓库README含connector及预训练工作流，覆盖PISCO/OSCAR新接口

**正文版本：** ACL 2025 Findings official PDF（§3.2；§4.1—4.4表2、图4—8；附录A—D；作者当前README）

**日期：** 公开记录 2025-01-27

**结果版本入口：** [Body](https://aclanthology.org/2025.findings-acl.800.pdf)

**发表来源：** [Venue](https://aclanthology.org/2025.findings-acl.800/)

## [2025-02 · 公开记录] DAST

DAST: Context-Aware Compression in LLMs via Dynamic Allocation of Soft Tokens

**作者：** Shaoshen Chen；Yangning Li；Zishan Xu；Yinghui Li；Xin Su；Zifei Shan；Hai-Tao Zheng

**出处：** arXiv 2025 · [Paper](https://arxiv.org/abs/2502.11493) · [PDF](https://arxiv.org/pdf/2502.11493v1)

**方法重点：** 将局部困惑度与全局注意力结合，在固定总软 token 预算下向不同上下文块动态分配容量。

**方法与机制：** 以分块软压缩为基础，先获得块内局部信息和压缩表示的全局注意力，融合得分后分配软 token；可选重分配算法满足块长度的整除约束。它改变的是各块的预算分配，不是根据每个问题决定是否提前结束读取。

**训练与辅助成本：** 实验沿用 Beacon 的训练数据路线：1B token 预训练，LongAlpaca、BookSum 及合成指令微调；Llama-2-7B-chat 与 Qwen-2-7B，8×A800 80GB。不能将分配策略简单等同于整个系统无需训练。

**实验协议与预算：** LongBench单文档、多文档和few-shot任务；另用NaturalQuestions检查关键证据位置，MSC比较约4×—24×压缩约束。表3主要辨别分配策略与打分信号，并非统一全流程时延基准。

**结果与负例：** 表3 Single-Doc：动态分配38.14，均匀分配34.90，随机34.52；去除PPL为37.60，去除注意力为37.24。；表1三类任务平均：Llama-2-7B为46.4，对Beacon的41.3；Qwen-2-7B为51.6，对49.7。带†基线来自Beacon论文，需保留引用结果的条件差异。

**适用边界：** 主要模型约7B；作者未系统验证更大模型。本文重点是质量和预算分配，不能从压缩倍率推算端到端加速；幻觉与遗忘仍列为待研究问题。

**正文版本：** arXiv 2502.11493v1（§2.1—2.3；§3.1—3.4表1—3；§5；附录A及B.1—B.2）

**日期：** 公开记录 2025-02-17

**结果版本入口：** [Body](https://arxiv.org/html/2502.11493v1)

## [2025-02 · 公开记录] CodePromptZip

CODEPROMPTZIP: Code-specific Prompt Compression for Retrieval-Augmented Generation in Coding Tasks with LMs

**作者：** Pengfei He；Shaowei Wang；Tse-Hsun Chen

**出处：** ACL 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-acl.1384/) · [PDF](https://arxiv.org/pdf/2502.14925v2)

**方法重点：** 按代码语法类别与下游任务构建删除优先级，以CodeT5和复制机制压缩检索代码示例。

**方法与机制：** JavaParser AST标记symbol/signature/invocation/identifier/structure五类，通过验证集性能下降/删token收益排优先级。按任务及删除比例构造目标，再训练带任务/比例控制token的CodeT5；复制与词表混合解码，不是硬性纯抽取。

**训练与辅助成本：** Java方法级三任务：assertion generation、bug fixing、code suggestion；随机2000验证/2000测试，CodeT5微调10epochs、AdamW5e-5、batch16。主读取器GPT-3.5-Turbo one-shot，另测CodeLlama13B/Gemini1.0。

**实验协议与预算：** τ_code表示代码token删除比例；问题未压缩，因此整个prompt删除率不同。代码压缩训练和验证优先级需要任务数据；未见完整端到端秒数/硬件测量，不从token比推算速度。

**结果与负例：** 表2 assertion：Full EM50.5/626prompt token；CodePromptZip42.1/440，LongLLMLingua34.1/474。相对后者提升约23.4%，对应8.0个百分点；仍比Full低8.4个百分点。；表2 Bugs2Fix CodeBLEU61.9，对Full81.4；code suggestion23.7，对24.7。复制机制消融56.7→61.9 CodeBLEU，不是编译或功能正确率。

**适用边界：** 仅Java方法级证据，不外推Python、仓库级依赖或编译正确性；解析损坏实验只覆盖特定截断比例。表3个别EM字段0.417与周围百分数口径不一致；本页不用该字段推导。

**正文版本：** arXiv 2502.14925v2 正文HTML（§3—6，表1—3；§8；附录A/D/E）

**日期：** 公开记录 2025-02-19

**结果版本入口：** [Body](https://arxiv.org/html/2502.14925v2)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-acl.1384/)

## [2025-02 · 首挂] LongSpec

LongSpec: Long-Context Lossless Speculative Decoding with Efficient Drafting and Verification

**作者：** Penghui Yang；Cunxiao Du；Fengzhuo Zhang；Haonan Wang；Tianyu Pang；Chao Du；Bo An

**出处：** ACL 2026 · Main · [Paper](https://aclanthology.org/2026.acl-long.83/) · [PDF](https://aclanthology.org/2026.acl-long.83.pdf) · [Code](https://github.com/sail-sg/LongSpec)

**方法重点：** 训练常量额外KV的草稿层共享目标缓存，结合位置训练与混合树注意力加速长输入和长推理解码。

**方法与机制：** 草稿单层滑窗self-attention加复用target KV的cross-attention，共享embedding/LMhead；Anchor-Offset保留首4位置并随机大offset，flash-noisy训练模拟未验证token。HTA把完整缓存FlashAttention与小树masked kernel按logsumexp精确合并。

**训练与辅助成本：** 冻结目标、训练草稿，SlimPajama6B→Prolong64K子集→自建长SFT，8×A10080GB；草稿缓存常量不表示目标完整缓存也常量。数据准备和目标前向费用存在。

**实验协议与预算：** 单A10080GB/FP16；五个较长输出LongBench子任务、T0/T1，短输出QA刻意未纳入主要速度比较。QwQ最长32K；批量扩展1—8单列。MagicDec在大batch可改善，低batch结果不推广全部吞吐服务。

**结果与负例：** 正式表1 LongChat13B/RepoBench T0：FA29.74→96.96tok/s，3.26×；表注写相对HF却与表内FA分母一致，不能用HF13.85再称3.26×。；表3 QwQ32B/AIME24：18.92→42.63tok/s，2.25×；四数学任务平均约2.34×。表中accepted length不是生成输出长度删减。

**适用边界：** 无损来自标准目标验证/拒绝采样和注意力精确合并，不意味着每次样本字符串相同或模型答案必然正确。需专门训练草稿及decoder-only结构；目标完整KV仍增长，短输出场景TTFT可能主导，论文主要工作负载不能直接覆盖。

**正文版本：** ACL 2026 · Main official PDF（正式PDF §3—4.5、表1—3/图5—6、Limitations；arXiv v4附录D训练/硬件配置）

**日期：** 预印本首挂 2025-02-24；正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.acl-long.83.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.acl-long.83/)

## [2025-03 · 公开记录] OSCAR

OSCAR: Online Soft Compression for RAG

**作者：** Maxime Louis；Thibault Formal；Hervé Déjean；Stéphane Clinchant

**出处：** ICLR 2026 · Conference · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/064aae662bdd38d031e33596b215d50c-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/064aae662bdd38d031e33596b215d50c-Paper-Conference.pdf) · [Code](https://github.com/naver/pisco)

**方法重点：** 以小型或浅层压缩器按问题在线生成软表示，并可共享一次前向同时进行文档重排。

**方法与机制：** 每个问题—文档对追加memory tokens，取隐藏状态交给读取模型；选择同骨干前N层，或小Llama加connector。可增加\[RR\] token并蒸馏重排分数。相比PISCO的文档预计算，表示依赖当前问题，不能直接按文档跨任意问题复用。

**训练与辅助成本：** 同时训练压缩器与读取器；压缩器全参数、读取器LoRA，Mistral-7B教师序列蒸馏，893k查询、训练top5文档。小Llama压缩器还需预训练，浅层同骨干变体与之不同。不同读取骨干需要重新适配。

**实验协议与预算：** 训练5文档，评测10文档；SPLADE-v3与DeBERTa-v3，另有BM25无重排退化测试。表1Match、表2 LLM评判和GPT-4 pairwise分别保留，不混为一个准确率。

**结果与负例：** 正式版表1，Mistral7B六QA集平均Match：raw0.68，OSCAR-llama0.68；压缩+生成20.33→6.15 TFLOPs，约3.3倍计算量缩减，不是直接墙钟加速。；附录D表6，标准128-token问题+10段各128token、32-token答案：Mistral7B总时间141.6→50.1ms；batch256后折为单题成本。24B用batch32，不代表单请求batch1时延。

**适用边界：** query-dependent软表示增加在线开销，不能套用离线PISCO的查询成本。联合重排近乎免费只在替代原有重排计算且成本相当的条件下成立。表1FLOPs、附录D高batch计时和峰值显存使用不同测量设置；不能推广为所有服务都2—5倍。正式标题为Online Soft Compression for RAG，arXiv v2改为And Reranking；本条明确两个版本，不与同名操作系统控制OSCAR合并。

**正文版本：** ICLR 2026 official PDF（§3—4表1—2；§4.3；附录D表6）

**日期：** 公开记录 2025-03-17

**结果版本入口：** [Body](https://arxiv.org/html/2504.07109v2)

**发表来源：** [Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/064aae662bdd38d031e33596b215d50c-Abstract-Conference.html)

**其他版本题名：** OSCAR: Online Soft Compression And Reranking

## [2025-05 · 首挂] SelfBudgeter

SelfBudgeter: Adaptive Token Allocation for Efficient LLM Reasoning

**作者：** Zheng Li；Qingxiu Dong；Jingyuan Ma；Di Zhang；Kai Jia；Zhifang Sui

**出处：** ACL 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-acl.1063/) · [PDF](https://aclanthology.org/2026.findings-acl.1063.pdf)

**方法重点：** 冷启动学先报预算再答题，以正确性、预算惩罚和长度遵从奖励训练逐题自适应输出。

**方法与机制：** 输出&lt;budget&gt;整数再&lt;solution&gt;；原模型已答对训练题的长度作bmax，未答对设无限。正确轨迹偏向预算下界、错误轨迹偏向上界，PB罚过高预报；动态α从6.0到0.1逐渐收紧，避免固定宽容差诱导预算膨胀。

**训练与辅助成本：** DS-R1-Distill1.5B/7B，3630条冷启动（1500 GSM+1500 MATH+630 s1）一epoch，再STILL3约30K做三epoch GRPO。双A40用于SFT/推理、双A10080GB用于GRPO；含完整原始rollout及答案核验成本。

**实验协议与预算：** T0.6，三次不同seed评测均值；L1为prompt预算、E1硬截断，本方法自报预算，比较接口不同。reward正确最小值高于错误最大值是设计约束，不能保证优化后所有分布准确率不下降。

**结果与负例：** 正式表1 1.5B/GSM73.09→84.10%、2865→1232token；MATH74.93→78.47%、5327→2327。AIME25则22.22→21.11%、14444→4288，平均不代表各题保质。；7B/MATH86.73→86.87%、5387→2667；AIME28.89→30.00%、22159→12242。原预印本摘要74.47%最大压缩不混作这些正式工作点。

**适用边界：** bmax是模型采到的正确解上界，不是题目理论最少预算；推理时不需要事先知道正确答案，但训练标签要知道。先给预算/强制prefill控制是显式预算接口，与LAPO忽略外部预算指令的“内化”并非同一种可控目标；未报告完整墙钟曲线则不由token直接推速度。

**正文版本：** ACL 2026 · Findings official PDF（正式PDF §3—4.6、表1/图3；附录A.1—A.2；arXiv v6仅版本定位）

**日期：** 预印本首挂 2025-05-16；正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-acl.1063.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-acl.1063/)

## [2025-05 · 公开记录] GMSA

GMSA: Enhancing Context Compression via Group Merging and Layer Semantic Alignment

**作者：** Jiwei Tang；Zhicheng Zhang；Shunlong Wu；Jingheng Ye；Lichen Bai；Zitai Wang；Tingwei Lu；Lin Hai；Yiming Zhao；Hai-Tao Zheng；Hong-Gee Kim

**出处：** ACL 2026 · Main · [Paper](https://aclanthology.org/2026.acl-long.1324/) · [PDF](https://arxiv.org/pdf/2505.12215v2)

**方法重点：** 平均合并连续token的编码表示，再以可训练语义对齐层连接软token与任务微调读取器。

**方法与机制：** 编码器LoRA产生隐状态，按压缩率r对连续组求均值；Layer Semantic Alignment采用由读取器首层初始化的一层自注意力。自编码阶段更新编码器及LSA、冻结读取器，任务阶段微调整个读取器。

**训练与辅助成本：** 表1骨干为Llama-3.2-3B-Instruct与Qwen3-4B-Instruct；AE用PwC，五个下游集各采样20k，8×H20。训练/测试上下文约12K/32K，比较原始reader与经任务训练的模型须保留适配差异。

**实验协议与预算：** NaturalQA、2Wiki、HotpotQA、NarrativeQA、MultiNews；EM/F1与摘要F1分列。分组平均和LSA消融可解释组件作用，不把训练后质量增益全归因于更短输入。

**结果与负例：** 正式PDF表1 Qwen3-4B、4×：HotpotQA EM/F1为52.28/67.93，原prompt44.30/60.31；2Wiki55.75/63.07，对33.10/43.48。；表1存在待解释字段：Qwen4×的NaturalQA EM60.38高于F1 58.09，Llama4×亦56.87高于55.49；对PDF表头与数值，不据此宣称NQ领先。；§5.3的约5×时延指32×压缩/NQ，附录D的约8×说明对应不同压缩设置且文本口径不一致；保留原位置，不合并成统一加速结论。

**适用边界：** NQ表字段异常尚未由作者更正或解释，不能私自交换列或纠正数值。软token需模型内部接口与离线训练，不能直接移植任意黑盒API；正文骨干文字/表格及效率说明有差异。

**正文版本：** arXiv 2505.12215v2（§4—5，表1—3，图4；Limitations；附录D；正式PDF第7页表1视觉核对）

**日期：** 公开记录 2025-05-18

**结果版本入口：** [Body](https://arxiv.org/html/2505.12215v2)

**发表来源：** [Venue](https://aclanthology.org/2026.acl-long.1324/)

## [2025-05 · 首挂] Plan-and-Budget

Plan and Budget: Effective and Efficient Test-Time Scaling on Reasoning Large Language Models

**作者：** Junhong Lin；Xinyue Zeng；Jie Zhu；Song Wang；Julian Shun；Jun Wu；Dawei Zhou

**出处：** ICLR 2026 · Main · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae8d4084f418bb51575c2ca6c658a05b-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/ae8d4084f418bb51575c2ca6c658a05b-Paper-Conference.pdf) · [Code](https://github.com/junhongmit/P-and-B)

**方法重点：** 以小planner分解问题与估难度，再按内容权重和位置衰减给各子问题提示局部预算。

**方法与机制：** BAM假定uncertainty=c/b^β+irreducible项，部署不估c/β而用Llama3.1-8B输出decomposition/难度；权重乘uniform/linear/poly/exponential/cosine再归一并floor。不是实际求解各子题不确定性曲线。

**训练与辅助成本：** 免参数训练，需8B planner和主32/70B或o4mini推理；五run均值SD，8192统一hardcutoff。总completion含planning+think+final，但未纳所有累计promptinput、planner硬件/钱与真实wallclock。

**实验协议与预算：** MATH500 accuracy/NI ROUGE/TravelPlanner hardconstraintpass各自指标，Travel toolfree。AppendH localprompt实际写up to &lt;budget&gt; words，与正文token口径不同；预算可行分配不等输出严格遵从，模板是引导而非证明每步硬截断。

**结果与负例：** 正式表3 DSQwen32B/MATH89.76→linear90.04%、2105.12→1336.27token；o4mini93.16→cos91.32、711.20→522.89，效率更高仍损1.84pp。；表4 NaturalInstructions DSQwen ROUGE43.47→poly41.44、968.17→600.04，E3却1.95→2.86。E3=A²/T重质量但非最低质量约束；Travel最高相对提升不是70pp绝对accuracy。

**适用边界：** BAM Eq6/附录D Eq17将异质β的λ幂直接消去；KKT要求c_jβ_j/b_j^(β_j+1)=共同λ。c=(1,1),β=(1,2),B10时其分配约4.425/5.575的边际约.0511/.0115不等，归一只保总和不保最优。正确需一维解λ；同β特例成立。同文附录先承认异质β需数值解再称归一完成证明，不一致；该核对不否认启发式实测。planner单独弱于主模型也不能因果排除其结构/内容对答案质量贡献。

**正文版本：** ICLR 2026 · Main official PDF（ICLR正式PDF §3—5.2、表2—5、E3定义§2、附录D完整KKT及H localprompt，PDF4—9/15—16/24—25页）

**日期：** 预印本首挂 2025-05-22；正式发表月 2026-04

**结果版本入口：** [Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/ae8d4084f418bb51575c2ca6c658a05b-Paper-Conference.pdf)

**发表来源：** [Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae8d4084f418bb51575c2ca6c658a05b-Abstract-Conference.html)

## [2025-05 · 首挂] SpecExtend

SpecExtend: A Drop-in Enhancement for Speculative Decoding of Long Sequences

**作者：** Jungyoub Cha；Hyunjong Kim；Sungzoon Cho

**出处：** ACL 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-acl.2153/) · [PDF](https://aclanthology.org/2026.findings-acl.2153.pdf) · [Code](https://github.com/jycha98/SpecExtend)

**方法重点：** 不重训草稿，利用目标注意力跨模型检索重要上下文块，缩小草稿KV并优化长序列验证。

**方法与机制：** target保留完整上下文，按最新已接受token的末层attention对chunk排序，动态更新draft KV。target最后一层改普通attention取分数，有真实开销；其他层HTA、prefill用FA；短输入关闭HTA避免开销。

**训练与辅助成本：** 无需新增训练，仍依赖已有草稿模型/权重；Vicuna/LongChat7B+68M或EAGLE，另Llama3.1-8B/EAGLE3。单A10080GB；主摘要生成256token/T0，AIME最长32K/T0.5。

**实验协议与预算：** 主表2、另方法对照表3、各组件表4为不同设置，不拼接；表5Llama/EAGLE3在16K相对原SD2.84×但相对AR2.36×。128K仅报告tok/s，部分AR OOM时不补造速度比。

**结果与负例：** 正式表2 Vicuna7B/68M/GovReport16K：16.56→33.84tok/s，SpecExtend相对普通SD约2.04×，相对AR2.82×；表中speedup分母是AR。；Fig6 DeepSeek8B/AIME：AR31.42、EAGLE3 30.34、增强117.21tok/s；相对EAGLE3为3.86×，相对AR为3.73×。不能混作同一基线加速。；表4单组件CMR在16K1.46×、FA1.25×、HTA1.19×；1K的HTA0.96×。三项独立消融不能直接相乘冒充实测组合。

**适用边界：** 压缩的是草稿KV，不能把目标完整缓存也算同比缩小；缓存检索/更新和末层显式attention并非零成本。标准target验证可保留目标分布但不减少最终输出token；主语料较旧、短输出与高batch迁移需单独验证。表2和表3部分同标签工作点不同，保留各自原数不合并排名。

**正文版本：** ACL 2026 · Findings official PDF（正式PDF §3—4.5、算法与表1—6、图6；主要消融与极长输入OOM边界）

**日期：** 预印本首挂 2025-05-27；正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-acl.2153.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-acl.2153/)

## [2025-05 · 公开记录] KVzip

KVzip: Query-Agnostic KV Cache Compression with Context Reconstruction

**作者：** Jang-Hyun Kim；Jinuk Kim；Sangwoo Kwon；Jae W. Lee；Sangdoo Yun；Hyun Oh Song

**出处：** NeurIPS 2025 · Main Conference · [Paper](https://arxiv.org/abs/2505.23416v2) · [PDF](https://arxiv.org/pdf/2505.23416v2) · [Code](https://github.com/snu-mllab/KVzip) · [Venue](https://proceedings.neurips.cc/paper_files/paper/2025/hash/f4eaa4b8f2d08edb3f0af990d56134ea-Abstract-Conference.html)

**方法重点：** 通过teacher-forced原文重建测量缓存重要性，构造可供同一上下文多个新问题复用的压缩KV。

**方法与机制：** prefill后输入重复提示和原文，以重建查询对原缓存的最大cross-attention打分；2K分块降低显式评分矩阵的峰值内存。另有按模型预先汇总的静态head驱逐，不能与每上下文pair评分混成同一成本。

**训练与辅助成本：** pair级无需梯度训练，但每个新上下文额外前向评分；完整注意力前向仍约为初次prefill的两倍，只有显式评分计算部分变为O(mn)。head级一次校准属于另一个工作点。

**实验协议与预算：** SQuAD、GSM8K、NIAH和SCBench共12组，100—170K上下文；多查询框架中先独立压缩再复制缓存。主要质量用BF16、greedy；图8计时明确为FP16；另测W8A8KV4组合。

**结果与负例：** 图8，Llama3.1-8B、124K、单A100、FP16：缓存比例1.0→0.2时16.3→3.3GB，每层attention解码延迟0.39→0.17ms；这是层内attention指标，未包含整条生成。；§4图9：Qwen2.5-7B-1M大多数检索任务在30%缓存保性能，但Retr.Prefix-Suffix是例外；不能写所有任务均无损。

**适用边界：** 约2×是attention层解码延迟改善，不是总响应2×；重建评分须结合查询次数与文档更新率摊销。query-aware基线被放在query-agnostic复用框架测量，结果说明这一服务条件，不等于其原始单查询协议全面失效。重建可作为信息覆盖代理，不能证明逐事实完整或行为完全一致；head级和pair级预算及准备成本不同。

**正文版本：** arXiv2505.23416v2（§3—4图8—12；§3.4复杂度区分）

**日期：** 公开记录 2025-05-29，NeurIPS会期 2025-12

**结果版本入口：** [Body](https://arxiv.org/html/2505.23416v2)

## [2025-06 · 公开记录] TLDR

Too Long, Do Re-weighting for Efficient LLM Reasoning Compression

**作者：** Zhong-Zhi Li；Xiao Liang；Zihao Tang；Lei Ji；Peijie Wang；Haotian Xu；Xing W；Haizhen Huang；Weiwei Deng；Yeyun Gong；Zhijiang Guo；Xiao Liu；Fei Yin；Cheng-Lin Liu

**出处：** ACL 2026 · Main · [Paper](https://aclanthology.org/2026.acl-long.1856/) · [PDF](https://aclanthology.org/2026.acl-long.1856.pdf) · [Code](https://github.com/zzli2022/TLDR)

**方法重点：** 根据开发集长度与准确率反馈，动态调整简单短轨迹与困难长轨迹的SFT采样权重。

**方法与机制：** 用System1短轨迹模型和System2长轨迹模型作为经验参照，周期性测量开发集平均长度/准确率，归一化差距后以指数更新数据混合比例。它改变训练采样与参数，不是在线逐题路由或长度硬截断。

**训练与辅助成本：** 简单GSM8K短CoT与s1困难长CoT；DS-R1-Distill7B/14B，500steps/lr1e-5，每32steps在512道历史AIME开发题验证；两台各8×80GB，一台训练一台验证。经验参照不是不可超越的理论能力上界。

**实验协议与预算：** 各任务用对应tokenizer；GSM8K/MATH/Minerva每题4次，AIME/AMC8次，平均正确率不是多数投票。A.C.R将负删减截0；主文称保持基线开发集精度，附录B.2实际选模允许≥0.8×基线，不能称严格同精度约束。

**结果与负例：** 正式表1 7B六任务均值72.2→72.3%、A.C.R44.9%；但GSM8K89.4→87.7、Minerva46.0→41.0。14B平均71.7→73.5%，A.C.R35.8%，不能说两个尺度均超过40%。；表2四任务，固定混合71.2%/44.98%删减，动态74.9%/38.95%，体现质量—压缩取舍；表3 TLDR训练88.1 A100 GPU小时，非在线响应时间。

**适用边界：** Eq9 P.D.R公式与表中低准确率工作点的折扣行为有口径疑点，不用该综合分数替代原始质量/长度。采样权重、开发集及双机同步均有成本；保留困难长数据对SFT有效，不直接推导RL也应只用难题。

**正文版本：** ACL 2026 · Main official PDF（正式PDF §3—5、表1—3；附录B.2/B.3/C表6）

**日期：** 公开记录 2025-06-03；正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.acl-long.1856.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.acl-long.1856/)

**预印本题名：** TL;DR: Too Long, Do Re-weighting for Efficient LLM Reasoning Compression

## [2025-07 · 发表] EDD + PCT

Faster Speculative Decoding via Effective Draft Decoder with Pruned Candidate Tree

**作者：** Huanran Zheng；Xiaoling Wang

**出处：** ACL 2025 · Main · [Paper](https://aclanthology.org/2025.acl-long.486/) · [PDF](https://aclanthology.org/2025.acl-long.486.pdf) · [Code](https://github.com/boom-R123/Faster_SD)

**方法重点：** 单层draft decoder借target hidden作soft prompt，以预计接受收益剪候选树，减少串行验证调用。

**方法与机制：** 复制embedding/LMhead、draft全参训练，target冻结，倒数第4层hidden与随机5—10块dual-mask避免未来泄漏，KL对齐分布。PCT用路径confidence乘积估接受率、sd/st阈值停扩展，末叶.01再删，target树mask并行核验。

**训练与辅助成本：** ShareGPT训练1epoch、A6000 48GB，Llama2Chat/Vicuna7/13B、batch1。sd/st按测量1.1/29.8ms或1.4/50.1ms校准，非与硬件无关固定界。

**实验协议与预算：** 主greedy，附录sampling T1；“acceptance rate”树场景为接受路径长/最大深度，并非全部候选token利用率。Walltime相对AR包括draft/verify，受batch/hardware/tree形状影响；未单列TTFT/峰显存/训练总GPUh。

**结果与负例：** 表2 Llama13B HumanEval PCT3.62×相对AR，EAGLE2在同EDD下3.35×；Llama7B CNN2.04×较低，acceptance length PCT2.74略低EAGLE2 2.77却更快。；表3 MTBench EDD+PCT3.04×，去target hidden2.58×、不删leaf2.95×；附录T1 Llama7B CNN1.96×，温度协议分开。加速不等输出更少token。

**适用边界：** 可靠图ECE .019来自Llama13B/MTBench按首拒前token条件统计，路径概率应是条件接受率连乘，排除拒后样本不自动保证独立；confidence近似不能当全分布精确接受率。简单sd−pj·st是局部期望代理，未建模树宽改变target验证成本与batch并行，不能称全局最优树。输出无损依赖正确target核验/残差重采样，草稿验证的理论保证与具体实现等价性分别判断

**正文版本：** ACL 2025 · Main official PDF（ACL2025正式PDF §3—4/Limitations第3—9页，附录温度1表4—5第12页）

**日期：** 正式发表月 2025-07

**结果版本入口：** [Body](https://aclanthology.org/2025.acl-long.486.pdf)

**发表来源：** [Venue](https://aclanthology.org/2025.acl-long.486/)

## [2025-07 · 公开记录] STTM

Multi-Granular Spatio-Temporal Token Merging for Training-Free Acceleration of Video LLMs

**作者：** Jeongseok Hyun；Sukjun Hwang；Su Ho Han；Taeoh Kim；Inwoong Lee；Dongyoon Wee；Joon-Young Lee；Seon Joo Kim；Minho Shim

**出处：** ICCV 2025 · [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Hyun_Multi-Granular_Spatio-Temporal_Token_Merging_for_Training-Free_Acceleration_of_Video_LLMs_ICCV_2025_paper.html) · [PDF](https://arxiv.org/pdf/2507.07990v1) · [Code](https://github.com/HYUNJS/STTM)

**方法重点：** 先用四叉树选择空间粒度，再把跨帧重叠且相似的区域并向早帧，以一次合并减少视频prefill。

**方法与机制：** 空间粗到细按相似阈值保留token，时间部分构造指向前帧的连接并用向量化union-find找根；合并后重排位置。7B默认在第3层前处理，72B在第1层前；Qwen2VL的M-RoPE采用survived位置，不能统一用重编号。

**训练与辅助成本：** 冻结已有模型，无参数训练；阈值经验调到近似预算，实际保留比例随视频变化。query-agnostic允许同一视频多问题复用缓存，但不是对动态视频流已完成在线验证。

**实验协议与预算：** 无字幕六视频QA；1FPS，VNBench最多180帧、其余128帧；7B单A100-80GB，72B四卡。计时目标是TTFT，不能等同完整长答案总耗时。

**结果与负例：** 表1，LLaVA-Video7B、30%名义预算：六集平均相对准确率97.8%、相对TTFT33.1%、实际token27.6%；97.8%是相对各自full的比例，不是绝对准确率。；附录表11绝对值：VideoMME63.1→62.3%，TTFT2.039→0.640秒、22086→5929token；VNBench77.6→76.0%。不宣称所有任务无损。

**适用边界：** 30%是近似预算，单VideoMME视频保留范围3.3—51.2%；固定阈值不等于逐请求硬性内存上限。过早/过粗合并伤害细粒度needle和OCR；空间与时间联合八叉树显著弱于分解合并，说明局部相似并非普适充分条件。正文依据arXiv v1及其内含附录，CVF仅用于核准正式会刊。

**正文版本：** arXiv2507.07990v1（§3—4表1、5—10；文内附录表11）

**日期：** 公开记录 2025-07-10

**结果版本入口：** [Body](https://arxiv.org/html/2507.07990v1)

**发表来源：** [Venue](https://openaccess.thecvf.com/content/ICCV2025/html/Hyun_Multi-Granular_Spatio-Temporal_Token_Merging_for_Training-Free_Acceleration_of_Video_LLMs_ICCV_2025_paper.html)

## [2025-07 · 公开记录] ACC-RAG

Enhancing RAG Efficiency with Adaptive Context Compression

**作者：** Shuyu Guo；Shuo Zhang；Zhaochun Ren

**出处：** arXiv 2025 · [Paper](https://arxiv.org/abs/2507.22931) · [PDF](https://arxiv.org/pdf/2507.22931v3)

**方法重点：** 离线生成按粒度组织的压缩表示，再用选择器判断当前问题是否已有足够上下文。

**方法与机制：** 分层压缩器通过不同前缀粒度训练，将信息放入可逐步读取的嵌入序列；选择器读decoder隐藏状态，决定停止还是增加上下文。动态的是消费的嵌入前缀，而不是简单对原文设一个全局删除率。

**训练与辅助成本：** Mistral-7B-Instruct，压缩LoRA/decoder冻结；重建与续写预训练、蒸馏微调，另训练RL选择器。附录C报告压缩器预训练约20h、微调约50h、选择器约1h；不同训练阶段硬件分别记录。

**实验协议与预算：** ColBERT top-5，NQ/TriviaQA/WQ/TREC/SQuAD，temperature 0；质量用包含参考答案的Match，效率用FTIT而非完整回答时间。§5.2累计Match假定理想选择器，只用于压缩容量分析。

**结果与负例：** 表1五个QA集平均：RAG Match 38.17、FTIT 3371；ACC-RAG Match 35.23、FTIT 697。FTIT保留原表数值，表中未明确标注单位；首token更快，同时平均Match下降2.94分。；附录J，NQ：FTIT 630，其中选择器47，约占7%；同表RAG为3264。选择器不是零开销。

**适用边界：** 不能照摘要把所有结果写成无质量损失：主表平均Match仍低于vanilla RAG。选择器准确性是瓶颈，训练分别进行；累计理想选择器得分不等实际系统得分。附录C描述在其称为test set的选择器样本上选模型；§4.4说明该样本来自QA训练集。保留这个划分说明，不据此断言下游测试泄漏。

**正文版本：** arXiv 2507.22931v3（§3.1—3.2；§4；§5.1—5.9表1—4；Limitations；附录C/J）

**日期：** 公开记录 2025-07-24

**结果版本入口：** [Body](https://arxiv.org/html/2507.22931v3)

## [2025-07 · 首挂] TransPrune

TransPrune: Token Transition Pruning for Efficient Large Vision-Language Model

**作者：** Ao Li；Yuxiang Duan；Jinghui Zhang；Congbo Ma；Yutong Xie；Gustavo Carneiro；Mohammad Yaqub；Hu Wang

**出处：** CVPR 2026 · Main · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_TransPrune_Token_Transition_Pruning_for_Efficient_Large_Vision-Language_Model_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_TransPrune_Token_Transition_Pruning_for_Efficient_Large_Vision-Language_Model_CVPR_2026_paper.pdf) · [Code](https://github.com/liaolea/TransPrune)

**方法重点：** 以视觉token跨模块幅度和方向变化的累积量结合指令attention进行LLM内部渐进剪枝。

**方法与机制：** TTV=softmax(1−abs(cos输入输出))×输出/输入L2norm，attention与FFN相加、层7—12累积；7/9/12剪，α.5合指令→图像attention，仅TTV累积。保留部分attention访问，兼容FlashAttention不等于无需attention。

**训练与辅助成本：** 免参数训练，需模型内部module输入输出和指令query/K；A10040GB，静态层/预算设置。不能从表征变化观察证明每token语义必要或无位置偏差。

**实验协议与预算：** 八图像+两视频任务，LLaVA/NeXT/Qwen2.5VL。MME用perception1506基线，不能与其他论文P+C1862/2310直接排。TFLOPs、逐层finaltokens和全程处理token总量分别记录。首次arXiv2025-07-28，README7月15新闻不替代。

**结果与负例：** 正式表1 LLaVA1.5高配3.82→1.56TFLOPs、相对平均100.0%，但TextVQA58.2→57.8、POPE85.9→85.0。低配1.19TFLOPs/98.4%。；表4VisionZip192token/97.2%→组合最终24token/.44TFLOPs/97.2%，相对完整仍低2.8%；表8MME延迟FastV125.2/PDrop115.2/本111.4ms，未列完整模型latency。

**适用边界：** 24最终视觉token不表示所有层仅24，也不表示LLM输入一开始删95.8%。TTV-only TextVQA58.2→50.9说明attention外新信号非通用充分替代。式7末项O(sd)省略token维度，真实TTV仍逐token处理；不据该简写声称开销与token量无关。Figure3“magnitude更接近原token”文字与norm比值高得分不同，按公式记录不强行解释。

**正文版本：** CVPR 2026 · Main official PDF（CVPR正式PDF §3—4.3、表1—13（3—8页）；arXiv v2 §3—4辅助核对，日期/版本和作者README）

**日期：** 预印本首挂 2025-07-28；正式发表月 2026-06

**结果版本入口：** [Body](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_TransPrune_Token_Transition_Pruning_for_Efficient_Large_Vision-Language_Model_CVPR_2026_paper.pdf)

**发表来源：** [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Li_TransPrune_Token_Transition_Pruning_for_Efficient_Large_Vision-Language_Model_CVPR_2026_paper.html)

## [2025-08 · 公开记录] CWSC

Confidence-Weighted Token Set Cover for Early Hypothesis Pruning in Self-Consistency

**作者：** Md Arafat Sultan；Ramón Fernandez Astudillo

**出处：** ACL 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-acl.2046/) · [PDF](https://aclanthology.org/2026.findings-acl.2046.pdf)

**方法重点：** 以置信度加权的token集合覆盖，逐轮剪除并行self-consistency中的重复候选路径。

**方法与机制：** 每条部分路径对应unique-token集合，权重1−几何平均token概率；按初始weight/集合大小排序的快速近似覆盖选择继续生成子集。固定或逐轮减半的步长，保留完成候选后最终多数投票；无需额外judge模型。

**训练与辅助成本：** 原模型不更新，但要求生成log-probability与部分路径控制；Qwen2.5-Math1.5B/7B、Granite3.3-2B/8B、Phi4。每题预采256样本、16seed，按N8/16/32/64分组平均。

**实验协议与预算：** MATH500及AIME24/25合并；temperature1.0/top-p0.95，单A10080GB/vLLM。论文按步长曲线上达到并持续不低于SC准确率的位置计算节约，10—35%不是预先固定任意阈值的保证。

**结果与负例：** 正式表1 Qwen2.5-Math1.5B/MATH500、N32：CWSC用SC的65.8%总token、最长串行路径94.6%；Adaptive-Consistency虽总token40.3%，串行token却774.4%。后者不是墙钟实测比。；表2全40设置：CWSC优于仅无权覆盖82.5%、优于仅置信度65.0%；附录C随机同数量剪枝被CWSC胜过92.5%。

**适用边界：** 词面token覆盖不等于逻辑路径多样性；固定初始优先级的快速cover不宣称求得全局最优。步长需外部给定/验证；没有code或其他领域验证，也没有用总token直接证明在线延迟同幅改善。第三方math-harness不当作者方法实现。

**正文版本：** ACL 2026 · Findings official PDF（正式PDF §2—3算法1—2、表1—2；Limitations；附录C/E/F）

**日期：** 公开记录 2025-08-06；正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-acl.2046.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-acl.2046/)

## [2025-08 · 公开记录] GraphKV

GraphKV: Breaking the Static Selection Paradigm with Graph-Based KV Cache Eviction

**作者：** Xuelin Li；Xiangqi Jin；Linfeng Zhang

**出处：** EMNLP 2025 · Main · [Paper](https://aclanthology.org/2025.emnlp-main.1112/) · [PDF](https://aclanthology.org/2025.emnlp-main.1112.pdf)

**方法重点：** 在既有KV重要性分数上构建稀疏相似图，传播衰减信号以减少高分token之间的重复。

**方法与机制：** 源节点来自原分数top-k，仅计算源与其余key的余弦相似度；对top-m邻居多轮乘性衰减，再按更新分数保留缓存。可套在SnapKV、PyramidKV或KNorm上，改的是保留集合而非模型权重。

**训练与辅助成本：** 无需参数训练；源节点比例、邻域大小、传播轮数仍需经验设置。不是图神经网络训练，也没有在本专题运行其补充实现。

**实验协议与预算：** 单NVIDIA H20、beam search；三种7/8B模型、LongBench及NIAH。图4 Llama3-8B的8K输入/128缓存：PyramidKV90.3→96.9%，属于检索任务而非综合数学推理。

**结果与负例：** 表1，Llama3-8B、缓存512：LongBench16任务均值Full41.65，SnapKV39.97，+GraphKV40.35；KNorm20.64→29.76。增益强依赖基础打分。；表3，QMSum同512预算：PyramidKV解码5.133→5.265秒（反而+2.5%）；SnapKV5.474→4.912秒。不能概括为所有底座都不增加时延。

**适用边界：** 图结构的动态指多轮更新得分，不自动表示每一生成步都重新构图。现有计时为QMSum解码，可能受输出长度影响；未证明构图开销可被所有请求摊薄，也非完整链路TTFT。

**正文版本：** arXiv2509.00388v1正文（§3—7表1—3；§9；附录A.1）

**日期：** 公开记录 2025-08-30

**结果版本入口：** [Body](https://arxiv.org/html/2509.00388v1)

**发表来源：** [Venue](https://aclanthology.org/2025.emnlp-main.1112/)

## [2025-09 · 首挂] Speculative Verification

Speculative Verification: Exploiting Information Gain for Speculative Decoding

**作者：** Sungkyun Kim；Jaemin Kim；Dogyeong Yun；Jiho Shin；Junyeol Lee；Jiwon Seo

**出处：** ACL 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-acl.1809/) · [PDF](https://aclanthology.org/2026.findings-acl.1809.pdf)

**方法重点：** 增加小型companion预测草稿接受率，以接受信息与验证耗时剖面动态选择验证长度和批量分配。

**方法与机制：** 以draft/companion分布重叠S及已采token接受比A估计条件接受概率；最大化预计接受token/测得验证时间，收益下降时停止草拟。通过标准target验证与重采样保留分布，并行双microbatch、MPS和紧凑验证输入共同实现。

**训练与辅助成本：** draft和target不改结构，companion可现成、微调或量化，但新增模型/缓存和概率、耗时剖面。正式版扩为104个三模型组合、五个13—72B target及七类任务；arXiv摘要九组合三任务已不是正式主实验规模。

**实验协议与预算：** vLLM/cudagraph全基线、Azure A100多环境，LayerSkip用四A40；非greedy按各family采样。512样本建剖面、128—256测试且去重；SpecBench按task10%剖面90%测试。EAGLE3批量&gt;1以tree width1比较，需保留实现条件。

**结果与负例：** 正式§7.2最大batch约32—64时平均相对SD1.4×、最高1.9×，不等于相对AR或每batch恒定收益。；§7.4 prefill throughput相对SD约低10%、相对target低30%；Qwen72B decode在B32/B64分别约高25%/52%，体现prefill/decode取舍。；表3两个配置新增companion约1.3%—5.3%计算、2.8%—8.1%显存，减少不必要target计算；不能写无额外开销。

**适用边界：** 接受概率估计与goodput最优依profile和假设，不保证任意工作负载最优；多模型内存/资源重叠可能改变瓶颈。companion信息增益在所测90组合为正，不构成“共享部分训练数据必有正增益”的普遍定理。正式作者Dogyeong Yun与arXiv拼法不同，书目按官方名单。

**正文版本：** ACL 2026 · Findings official PDF（正式PDF §4—7.5、表1—3；arXiv v2附录A.1—A.3模型/数据/硬件；以正式版104组合为主）

**日期：** 预印本首挂 2025-09-29；正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-acl.1809.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-acl.1809/)

**预印本题名：** Speculative Verification: Exploiting Information Gain to Refine Speculative Decoding

## [2025-09 · 首挂] ZOO-Prune

ZOO-Prune: Training-Free Token Pruning via Zeroth-Order Gradient Estimation in Vision-Language Models

**作者：** Youngeun Kim；Youjia Zhang；Huiling Liu；Aecheon Jung；Sunwoo Lee；Sungeun Hong

**出处：** CVPR 2026 · Main · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Kim_ZOO-Prune_Training-Free_Token_Pruning_via_Zeroth-Order_Gradient_Estimation_in_Vision-Language_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Kim_ZOO-Prune_Training-Free_Token_Pruning_via_Zeroth-Order_Gradient_Estimation_in_Vision-Language_CVPR_2026_paper.pdf) · [Project](https://aim-skku.github.io/ZOO-Prune)

**方法重点：** 用projector局部随机扰动响应而非反向传播估token敏感度，再乘多样性greedy选视觉token。

**方法与机制：** m64单位归一高斯方向、h.01，投影M(x±hu)中心差向量L2均值，minmax归一后乘1−maxcos所选embedding；最高敏感先选。只扰动小projector，非反复全LM，且无需问题attention。

**训练与辅助成本：** 免训练/校准，准确率4A6000；NeXT为projector额外rank128因式化，计时单L40S。代理是投影局部Jacobian响应，visionencoder排序Spearman仅.55/.49，不是答案因果敏感性相等证明。

**实验协议与预算：** 主表七或九任务的相对均值，不是同一准确率。乘法融合NeXT160平均95.4对加法93.8，但个别单项并非全赢。计时GPU L40S与主准确率4A6000分开；m方向对每token有额外projector评估。

**结果与负例：** 正式表3 NeXT保160/2880（删94.4%）平均相对95.4%，TextVQA61.30→55.42、GQA64.20→59.93；LLaVA1.5保64平均95.20%。不能称删94.4%完全无损。；图7/§4.2 POPE/NeXT160token E2E2.30×、prefill2.59×；Qwen2.5VL保10%平均90.8%，不同架构高压缩损失明显，不能全模型套95%。

**适用边界：** 命题O(h²)需更强光滑/Taylor余项条件，正文只写differentiable不足；实现单位球方向与命题未归一Gaussian也不同，不外推为任务信息保持界。不使用query并不保证所有问题相关细节；稠密图像/OCR仍降。官方CVPR2026主会与arXiv2025首发分别记；作者project入口，方法源码repo未确认不链接基础项目凑数。

**正文版本：** CVPR 2026 · Main official PDF（CVPR正式PDF §3—4.2、表1—4/图2—7、算法1/命题3.1；arXiv v4辅助方法核对，未穷尽证明附录）

**日期：** 预印本首挂 2025-09-29；正式发表月 2026-06

**结果版本入口：** [Body](https://openaccess.thecvf.com/content/CVPR2026/papers/Kim_ZOO-Prune_Training-Free_Token_Pruning_via_Zeroth-Order_Gradient_Estimation_in_Vision-Language_CVPR_2026_paper.pdf)

**发表来源：** [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Kim_ZOO-Prune_Training-Free_Token_Pruning_via_Zeroth-Order_Gradient_Estimation_in_Vision-Language_CVPR_2026_paper.html)

## [2025-10 · 公开记录] Step Pruner

Beyond Token Length: Step Pruner for Efficient and Accurate Reasoning in Large Language Models

**作者：** Canhui Wu；Qiong Cao；Chang Li；Zhenfang Wang；Chao Xue；Yuwei Fan；Wei Xi；Xiaodong He

**出处：** ACL 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-acl.94/) · [PDF](https://aclanthology.org/2026.findings-acl.94.pdf) · [Code](https://github.com/Guncuke/StepPruner)

**方法重点：** 用组内最少正确段落数作为奖励参照，以GRPO减少步骤冗余，并监测训练时合并段落的作弊。

**方法与机制：** 双换行段落近似步骤；从组内正确解找最少步数S*，正确性加超额步骤负奖励，全组错误时跳过更新。训练后期步骤数降而段长增，输出不再缩短时停止训练；这不是在线早停答案。

**训练与辅助成本：** DeepScaleR-preview40K，DS-R1-Distill1.5B/7B；正式PDF设batch128、每题4rollout、T0.9/训练cap8000、lr1e-6、β0.001。arXivv3的lr0.001/β0.01已变化，不混作正式复现配置。

**实验协议与预算：** 四任务AIME24/GPQA-D/MATH500/GSM8K；lighteval/T0.6，每题一次生成。S*只是有限采样组内最小正确步骤数，不是题目的理论最少推理复杂度；AES综合量不等同实际延迟。

**结果与负例：** 正式表1 7B/AIME24：53.3%/14839→50.0%/4502（约69.7%少token），损失3.3个百分点；MATH50091.8%/4053→92.0%/1353。；1.5B GPQA33.8%/9896→41.9%/4446；表2去正确性奖励后MATH只8.8%/348token，极短可代表训练崩溃。

**适用边界：** 段落边界可被合并操作规避；正文“mask所有错误步骤奖励”与Eq9对过长错误解仍施罚的表述有差异，具体实现需进一步核对。训练停止口径在摘要和方法/曲线描述不同；未独立实现算法，未从输出长度推导墙钟速度。

**正文版本：** ACL 2026 · Findings official PDF（正式PDF §3—5、表1—2、图3—5；arXiv v3对应§3—5用于版本差异对照）

**日期：** 公开记录 2025-10-04；正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-acl.94.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-acl.94/)

## [2025-10 · 首挂] VTC-Bench

Are We Using the Right Benchmark: An Evaluation Framework for Visual Token Compression Methods

**作者：** Chenfei Liao；Wensong Wang；Zichen Wen；Xu Zheng；Yiyu Wang；Haocong He；Yuanhuiyi Lyu；Lutao Jiang；Xin Zou；Yuqian Fu；Bin Ren；Linfeng Zhang；Xuming Hu

**出处：** ACL 2026 · Main · [Paper](https://aclanthology.org/2026.acl-long.195/) · [PDF](https://aclanthology.org/2026.acl-long.195.pdf) · [Code](https://github.com/Chenfei-Liao/VTC-Bench)

**方法重点：** 用原图可答但同预算降采样失败的样本构建视觉压缩敏感子集，补充全数据集平均分。

**方法与机制：** 固定Qwen2-VL filter先剔原图答错题，再按等token预算降采样答对/答错分B/A组。每个压缩率重建子集，在Group A比较目标方法；跨模型时仍用Qwen filter，不把同一受试模型结果当独立划分。

**训练与辅助成本：** 原创评测框架，不是综述或新压缩模型。主Qwen2-VL7B，另LLaVA-OV7B；四压缩方法、八数据集、75%—99%删除。downsample线性倍率D满足1/D²=保留率，仅适用于支持动态分辨率的模型。

**实验协议与预算：** Qwen maxpixels2408448/min3136，分辨率与token数匹配；原图可答性和降采样可答性都依filter/预算/评分器，跨预算的Group A并非同一题集。APRR平均相对得分，原文未以全链路延迟比较方法。

**结果与负例：** 正式表1 Qwen2-VL7B/删75%：Downsample相对平均91.0%，VisionZip84.9%；但ChartQA65.0对66.9，不能称降采样所有任务更好。；同75% GroupA表3 VisionZip/FastV在ChartQA51.2/35.0，差16.2pp；全样本表1为66.9/58.1，差8.8pp。A组downsample0由分组定义产生，不是新证明。

**适用边界：** 按降采样失败选择测试集会使该基线条件正确率归零，这是有意的诊断取样；需同时保全体结果、子集大小和跨filter稳健性，不能当普遍无偏排行榜。过滤了原图答错和易例，分数不估计部署总体成功率；细粒度任务压缩优势不能推出所有低分辨率可答题无价值。

**正文版本：** ACL 2026 · Main official PDF（正式PDF §3—4.2、表1—4、图2；arXiv v3仅定位版本/作者资源）

**日期：** 预印本首挂 2025-10-08；正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.acl-long.195.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.acl-long.195/)

## [2025-10 · 首挂] LT Signals

Tracing the Traces: Latent Temporal Signals for Efficient and Accurate Reasoning

**作者：** Martina G. Vilas；Safoora Yousefi；Besmira Nushi；Eric Horvitz；Vidhisha Balachandran

**出处：** ICLR 2026 · Main · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/03e81b3bdb6c0a61093defd319d12203-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/03e81b3bdb6c0a61093defd319d12203-Paper-Conference.pdf) · [Code](https://github.com/martinagvilas/LT-signals)

**方法重点：** 用分段hidden-state轨迹的净位移、累计位移和方向一致性，选择完整答案或提前保留一条采样路径。

**方法与机制：** 每500token平均各层hidden，Net=首末距离/段数，Cumulative=sum相邻距离，Aligned=局部变化对首末向量cos。完整trace逐条生成，过阈值就停止后续采样，最多5条否则MV；另在5并行trace各2K时以random forest选1条继续。

**训练与辅助成本：** LT特征本身无参数训练，但完整trace阈值用有正确性标签的30%校准/70%测试，三次shuffled split；Combined权重也依校准。早路径选择明确训练random forest，不能把整pipeline称无标签/免训练。需要hidden访问，非黑盒API。

**实验协议与预算：** 三14B家族GPQA Diamond/AIME2025/TSP，比较五样本MV总reasoning token。5条前缀与继续生成计入，但hidden缓存/统计、classifier校准和实际wallclock/峰显存无统一实测；顺序少采样与并行删路径是两种协议。

**结果与负例：** 表1 R1-D/AIME2025 MV@5 56.67%→Net61.90%，token省68.7%；Phi4/GPQA MV70.20→Net68.80反降1.4pp。整体作者平均token省48%，最高70.6%是特定点。；表2 2K早选R1-D/TSP27.50→26.25，token省62.5%；Phi4/TSP41.25→45.63、省71.7%。附录H跨数据集Qwen/GPQA63.96→62.31仍掉1.7pp，非所有模型/任务无损。

**适用边界：** Aligned原式需要末段，不能用未来完整状态冒充早期可得；早期仅Net/Cumulative把当前末段作终点，未偷看最终gold。LT与正确性是预测相关不是因果解释。表2 Qwen ST-BoN GPQA63.63相对63.96应为-0.33pp，却印+2.54；不沿用错误delta。AUC均值不等每题可靠置信度或硬预算保证。

**正文版本：** ICLR 2026 · Main official PDF（ICLR正式PDF §3—6、表1—2，第3—10页；附录C校准第23页/H跨数据集第29页；arXiv2510.10494仅首发元数据）

**日期：** 预印本首挂 2025-10-12；正式发表月 2026-04

**结果版本入口：** [Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/03e81b3bdb6c0a61093defd319d12203-Paper-Conference.pdf)

**发表来源：** [Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/03e81b3bdb6c0a61093defd319d12203-Abstract-Conference.html)

## [2025-10 · 首挂] BRIEF-Pro

BRIEF-Pro: Universal Context Compression with Short-to-Long Synthesis for Fast and Accurate Multi-Hop Reasoning

**作者：** Jia-Chen Gu；Junyi Zhang；Di Wu；Yuankai Li；Kai-Wei Chang；Nanyun Peng

**出处：** ACL 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-acl.696/) · [PDF](https://aclanthology.org/2026.findings-acl.696.pdf) · [Code](https://github.com/JasonForJoy/BRIEF)

**方法重点：** 从短QA的oracle/distractor文档同源扩写长上下文，以gold答案似然剪head/tail构造目标，训练可按句数输出的3B摘要器。

**方法与机制：** Wikipedia源位置前后加句，扩写ratio均值20；仅训练时按移除句后gold答案LL变化，从oracle两端迭代剪至有用，连成target。训练K为target句数配instruction；部署HIGH5/MED10/LOW20或AUTO，无需goldoracle但会自回归生成摘要。

**训练与辅助成本：** Llama3.2-3B LoRA、45.2K样本、平均6Kword上下文/约.2K摘要，三epoch/batch64、2A10080GB约两天；合成/teacher答案likelihood另有代价，不是纯提示或训练免费。

**实验协议与预算：** MuSiQue/HQA/2Wiki各200、LongSeal254，扩展上下文不是完整标准测试榜；QA均值为EM和F1再跨四集，Rate按word原/摘要而非token留存率。5/10/20目标实际6.2/10.4/18句，非严格预算cap。

**结果与负例：** 正式表3 70B AUTO平均QA44.98→45.58、word压缩32×；对LongLLMLingua40.91为+4.67pp，非各单任务+4.67%。LongSeal Full15.35/20.05→12.99/17.59仍降。；§4.3总TFLOPs为Full约8%/LLMLingua约24%（70B），附录图6完整时间约Full14%，非同幅32×速度；图6逐阶段相加，未独立验证服务IO/并发。

**适用边界：** AppendB.3非Wiki三集70B AUTO QA28.68低于Full32.53，泛化不普遍无损；同骨干L7C额外截distractors，不能直接把跨backbone差全归方法。训练oracle与gold似然只作训练标注，不作测试读取；部署摘要仍可误写/漏证据。代码/少样本ICL等主任务外未验证，universal标题不替代证据。

**正文版本：** ACL 2026 · Findings official PDF（ACL Findings正式PDF §3—4.3/Limitations、表1—5；附录B.2训练/B.3表6跨域与图6阶段latency，PDF3—9/13—14/16页）

**日期：** 预印本首挂 2025-10-15；正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-acl.696.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-acl.696/)

## [2025-12 · 首挂] Information Horizon

When Token Pruning is Worse than Random: Understanding Visual Token Information in VLLMs

**作者：** Yahong Wang；Juncheng Wu；Zhangkai Ni；Longzhen Yang；Yihang Liu；Chengmei Yang；Ying Wen；Lianghua He；Xianfeng Tang；Hui Liu；Yuyin Zhou

**出处：** CVPR 2026 · Main · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_When_Token_Pruning_is_Worse_than_Random_Understanding_Visual_Token_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_When_Token_Pruning_is_Worse_than_Random_Understanding_Visual_Token_CVPR_2026_paper.pdf) · [Code](https://github.com/YahongWang1/Information-Horizon)

**方法重点：** 以单视觉token对首个gold答案token概率的增量作诊断，揭示深层精细选择常接近随机，并组合浅层选择与深层随机剪枝。

**方法与机制：** 先完整浅层得到视觉/文本hidden，再在目标层只保一个视觉token与保0个相减p(gold首token)；ground-truth信号用于解释性实验，不是线上随机剪枝需要答案。information horizon随任务/OCR和骨干改变，不固定所有层。

**训练与辅助成本：** 推理剪枝免参数训练；LLaVA1.5/Qwen2.5VL7B，诊断MME随机200样本；singleton多次前向是离线分析成本，部署用现有浅层selector+深层random。随机seed方差与通用稳定性未在主文量化。

**实验协议与预算：** 相对性能跨七集归一，MME分数非准确率；64等为跨层平均budget，深层选择位置另影响计算。A6000-40GB为作者所写硬件，不据此认证具体卡规格；attention baseline不能用FA影响速度。

**结果与负例：** 正式表1 Qwen保50%：DART平均相对92.7→DART+Random93.9，OCRBench75.5→77.9；DivPrune96.7→96.9，但OCRBench84.1→83.3反降。不是随机法每任务都最佳。；表3 LLaVA/TextVQA avg64token：Full9.22T/272.4ms/58.3%，DART+Random2.36T/162.2ms/53.4%；CUDA127.4→47.1ms，分别省41%总体latency与63%CUDA，非同幅73%端到端。

**适用边界：** 保0视觉后的文本hidden已在前面看过图，不等模型完全没有视觉信息；单token相对空集增量不是联合互补信息/条件互信息，所有singleton近0不证明整集合可删。作者另有全删实测，限所测模型/任务。对gold首token的oracle优胜不当可部署无gold选法。论文正文有ratio对应60/148/292与576基准四舍五入差异，需按实际表和平均budget读，不能把原始输入压到固定64用于全部层。

**正文版本：** CVPR 2026 · Main official PDF（CVPR正式PDF §3—5、图4—9/表1—3，第3—8页）

**日期：** 预印本首挂 2025-12-08

**结果版本入口：** [Body](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_When_Token_Pruning_is_Worse_than_Random_Understanding_Visual_Token_CVPR_2026_paper.pdf)

**发表来源：** [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_When_Token_Pruning_is_Worse_than_Random_Understanding_Visual_Token_CVPR_2026_paper.html)

## [2026-01 · 首挂] V-Skip · CoT

Chain-of-Thought Compression Should Not Be Blind: V-Skip for Efficient Multimodal Reasoning via Dual-Path Anchoring

**作者：** Dongxu Zhang；Yiding Sun；Cheng Tan；Wenbiao Yan；Ning Yang；Jihua Zhu；Haijun Zhang

**出处：** ACL 2026 · Main · [Paper](https://aclanthology.org/2026.acl-long.887/) · [PDF](https://aclanthology.org/2026.acl-long.887.pdf) · [Project](https://dongxu-zhang.github.io/v-skip.github.io/)

**方法重点：** 离线联合语言surprisal与跨模态attention保留推理token，再LoRA蒸馏为直接生成短多模态CoT。

**方法与机制：** 正确答案轨迹先过滤，Stext用token负log概率，Svis对中间层聚合跨头最大图像attention质量；二者任一高即保留。压缩轨迹作监督，线上不再显式算门控。它压输出推理，不是视觉输入层跳过。

**训练与辅助成本：** 需完整teacher轨迹、正确性过滤、attention提取及LoRA，冻结骨干；Qwen2-VL2/7/72B和LlamaVision11B，8×RTX3090服务器。未把未报告的teacher/LoRA总费用当零，也不假定所有模型单卡容纳。

**实验协议与预算：** DocVQA质量是ANLS而非准确率；主γ实为目标保留率，ActRatio实际长度比例。Eq2写γ|C|而§3.4/算法写保留1−γ，非0.5点含义不一致，采用原始长度与表点。附录声称split细节但附录B主要是指标定义，训练/测试样本数未明确。

**结果与负例：** 正式表1 Qwen2-VL7B/γ0.5：MMMU54.1→48.2（−5.9pp）、245→120.1token、6.42→3.49秒；DocVQA ANLS91.6→83.7（−7.9pp）、189→98.4、4.87→2.71秒。；表2 2B/7B/72B的MMMU损失8.5/5.9/3.2pp是所测三点，不能称普适scale law；表1γ1时延6.42→6.54，也不支持绝对零额外延迟。

**适用边界：** 跨模态attention当互信息下界需要额外密度比条件；文中未把实际注意力校准成可核MI，不据代理保证必要性或事实正确。动机对视觉词高/低PPL的描述、算法文字conditioning与Eq4不完全一致；保留可核计算规则不强行消解。原始预印本Jan20首发，第三方Mar日期不替代主源；与Visual-Skip2606.08511同名工作区分。

**正文版本：** ACL 2026 · Main official PDF（正式PDF §3—4.3、表1—3；附录A.1算法/B.1—B.2指标；arXiv仅日期/版本核查）

**日期：** 预印本首挂 2026-01-20；正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.acl-long.887.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.acl-long.887/)

## [2026-01 · 首挂] ConfSpec

ConfSpec: Efficient Step-Level Speculative Reasoning via Confidence-Gated Verification

**作者：** Siran Liu；Zane Cao；Yongchao He

**出处：** ACL 2026 · Main · [Paper](https://aclanthology.org/2026.acl-long.1221/) · [PDF](https://aclanthology.org/2026.acl-long.1221.pdf)

**方法重点：** 草稿模型先判断候选与目标步骤的语义等价，高置信直接采纳，低置信升级目标判别。

**方法与机制：** 按双换行划分step；草稿每轮5步，目标仍生成对应候选continuation作参照，再以草稿Yes/No原始softmax概率门控γ。低置信调用target verifier；语义接受与token级拒绝采样不同，近似判别会改变生成轨迹。

**训练与辅助成本：** 无额外外部judge模型，不代表免target生成或免草稿验证。DeepSeek1.5B/32B和Qwen3 1.7B/32B，默认γ0.9；三H200（target TP2+draft1）、vLLM0.10.1。

**实验协议与预算：** AIME24/AMC23/MATH500/GPQA/HumanEval，每题T0.6采16次算pass@1均值；DeepSeek输出cap32K、Qwen37K。Fig1高置信子集对target verifier的一致率81%/87%仍非100%，该target判定也不等于真逻辑正确。

**结果与负例：** 正式表2 DeepSeek五任务平均准确率81.99→81.51%、速度1.68×；Qwen86.32→86.18%、1.30×。逐任务有损，不能声称严格无损。；组合n-gram SD在DeepSeek最高2.24×、平均2.04×；≡*指保持ConfSpec基方法准确率，不是保持原target分布。；表3 γ0.8平均72.63%/1.83×，γ0.9为81.51%/1.68×；表4树宽4仅0.71×而准确率82.03%，更广搜索可变慢。

**适用边界：** 论文“matching distribution up to verification errors”不能替代严格分布保持；候选target步骤仍生成，节省主要是部分判别而非全部目标前向。正式作者名单Siran Liu/Zane Cao/Yongchao He与arXiv两人版本不同；arXiv编号2602却提交史Jan28，保留主源记录并显式说明。表2/3target均值及AIME小数不一致，不把其精度声称当统计等价检验。

**正文版本：** ACL 2026 · Main official PDF（正式PDF §4—5、算法1、图1、表2—4、Limitations；arXiv日期/作者仅作版本溯源）

**日期：** 预印本首挂 2026-01-28；正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.acl-long.1221.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.acl-long.1221/)

## [2026-02 · 公开记录] NEAT

NEAT: Neuron-Based Early Exit for Large Reasoning Models

**作者：** Kang Liu；Yongkang Liu；Xiaocui Yang；Peidong Wang；Wen Zhang；Shi Feng；Yifei Zhang；Daling Wang

**出处：** ACL 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-acl.1231/) · [PDF](https://aclanthology.org/2026.findings-acl.1231.pdf) · [Code](https://github.com/KpKqwq/Early_Exist_Circuit)

**方法重点：** 校准少量终止相关神经元，在线以激活匹配在继续、抑制反思和提前结束之间分级控制。

**方法与机制：** 按终止token概率增益选候选FFN神经元，再以晚期激活中心、分散度及跨样本一致性筛选；当前激活与终止参考向量比较余弦和模长，强匹配结束，较弱匹配只屏蔽反思词logits。

**训练与辅助成本：** 不训练参数，但用20条MATH训练集完整轨迹进行模型特定校准，初始top-k300；需内部神经元与logits访问。Qwen3系列及DeepSeek蒸馏模型，三次生成均值，temperature0.6/top-p0.95。

**实验协议与预算：** MATH500/AMC23/AIME24/GPQA-D；校准神经元数量和阈值模型相关，终止marker可为&lt;/think&gt;或**，不保证任意模型/任务共享同一配置。时延结论限定论文相同框架及硬件。

**结果与负例：** 正式表1 Qwen3-8B平均准确率75.7→75.6%、平均删减23.0%；MATH50094.6→95.0%、5140→3906，AIME61.1→60.0%、11924→9067，不能概括每任务保质。；§4.3及附录A.2：单A600048GB/vLLM、最大16384，AIME24平均每题延迟约降21%—23%；CGRS虽缩输出却慢41%—63%。；表2只硬退出阈值0.4的MATH准确率87.2、长度2287，对Full92.2/3743；温和抑制与硬退出的风险不同。

**适用边界：** 训练免费不等于校准或内部监测免费；无需额外rollout指在线，不是整个研究没有完整轨迹。终止相关激活是经验代理，过早退出和过强反思抑制仍可损伤准确率；封闭API无法直接部署。

**正文版本：** ACL 2026 · Findings official PDF（正式PDF §3—4、表1—3/图3—4；附录A.2/A.5）

**日期：** 公开记录 2026-02-02；正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-acl.1231.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-acl.1231/)

## [2026-02 · 首挂] Efficiency Decomposition

Beyond Accuracy: Decomposing the Reasoning Efficiency of LLMs

**作者：** Daniel Kaiser；Arnoldo Frigessi；Ali Ramezani-Kebrya；Benjamin Ricaud

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2602.09805) · [PDF](https://arxiv.org/pdf/2602.09805v2)

**方法重点：** 把正确答案/总生成token精确拆成完成率、完成后正确率与长度，另以声明的外部工作量分析冗长来源。

**方法与机制：** E0=1000×总正确数/总生成token，等价于1000×完成率×条件正确率/平均长度，并取log作归因。工作量W来自原生任务结构或参考模型池中正确且效率最高的求解器；VO=T/W及负载耦合κ分开，不把平均比例当总体比例。

**训练与辅助成本：** 这是原始评测协议与实证研究，不是新压缩模型。25模型CogniLoad；14个共享开放模型跨GSM8K/ProofWriter/ZebraLogic，另12可见轨迹模型142800条；32,768为输入输出合并窗口。

**实验协议与预算：** CogniLoad状态更新/子句、GSM金步骤、ProofWriter深度、Zebra原子约束不是跨任务可直接相加的同一工作单位；无原生W时solver定义含参考正确答案与参考池。闭源只可统计暴露的输出token，不等于内部FLOPs或计费。

**结果与负例：** CogniLoad GPT5准确率0.92/6897token，o3为0.89/5869；更高准确率不自动更高E0。准确率—E0排名相关约0.63。；表4十四模型跨任务E0相关0.424—0.881、中位0.644，高于accuracy相关中位0.343，但小样本bootstrap区间较宽，不是排序恒定。；表3 CogniLoad换参考池solver-workload相关中位0.841、最低约0.637；留去最强模型最低0.772，说明操作性尺度有池依赖。

**适用边界：** 完成不证明逻辑正确，截断定义受输出预算影响；参考求解器长度不是理论最少证明长度。可选zlib压缩率测词面重复，不测语义必要性；总体E0与逐题效率均值不同，不能互换。最新v2标题已改变，页面采用当前题名。

**正文版本：** arXiv 2602.09805v2（arXiv v2 §3—5/§7、主要表2—4；公式定义与局限；未独立重跑全部142800条）

**日期：** 预印本首挂 2026-02-10

**结果版本入口：** [Body](https://arxiv.org/pdf/2602.09805v2)

## [2026-02 · 公开记录] PACE

PACE: Prefix-Protected and Difficulty-Aware Compression for Efficient Reasoning

**作者：** Ruixiang Feng；Yuntao Wen；Silin Zhou；Ke Shi；Yifan Wang；Ran Le；Zhenwei An；Zongchao Chen；Chen Yang；Guangyue Peng；Yiming Jia；Dongsheng Wang；Tao Zhang；Lisi Chen；Yang Song；Shen Gao；Shuo Shang

**出处：** Findings · ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.1545/) · [PDF](https://aclanthology.org/2026.findings-acl.1545.pdf) · [Code](https://github.com/JackWenx/PACE)

**方法重点：** 在GRPO中逐渐撤去受保护的推理前缀，并按训练rollout组的正确率调节长度惩罚。

**方法与机制：** 冻结初始策略生成前缀锚点，训练中线性缩短到零；以每题组内pass rate为难度代理，简单题施加更强长度惩罚，困难题保留探索。推理时不再需要受保护策略。

**训练与辅助成本：** DeepSeek-R1-Distill-Qwen1.5B/7B，Skywork-o1，32×A100，batch64、每题8rollout；初始前缀512、保护100步。训练难度依赖真值评分，不是线上无标签难度估计器。

**实验协议与预算：** Pass@1按每题16次独立生成平均，temperature0.6、32k窗口；数学之外另测GPQA-D/LiveCodeBench-v6/IFEval。质量与生成长度是主要结果，没有据此换算统一秒数或美元节省。

**结果与负例：** 表1，7B四数学任务均值：准确率68.9→69.5，长度7431→3293，输出减少55.7%；1.5B为53.2→57.3，7392→3944，减少46.6%。；§5.3前缀长度研究：MATH500上512前缀93.1%，1024前缀90.3%；作者指出过长前缀可能过早暴露答案并导致捷径。

**适用边界：** 摘要最高质量增益4.1pp和最高压缩55.7%分别来自1.5B和7B，不能拼成同一模型结果。表1MATH500长度1490与表3完整方法行1390不一致，保留主表作为数值锚点，不自行统一。当前实验限两种小模型；推理行为比例来自模型标注，变化不是对每个步骤必要性的因果证明。

**正文版本：** ACL 2026 Findings official PDF（§3—5表1—3、图4—5；Limitations）

**日期：** 公开记录 2026-02-12

**结果版本入口：** [Body](https://arxiv.org/html/2602.11639v1)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-acl.1545/)

## [2026-02 · 首挂] ARLCP

Stop Unnecessary Reflection: Training LRMs for Efficient Reasoning with Adaptive Reflection and Length Coordinated Penalty

**作者：** Zewei Yu；Lirong Gao；Yuke Zhu；Bo Zheng；Junbo Zhao；Sheng Guo；Haobo Wang

**出处：** ICLR 2026 · Main · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/08fe50bf209c57eecf0804f9f9ed639f-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/08fe50bf209c57eecf0804f9f9ed639f-Paper-Conference.pdf) · [Code](https://github.com/ZeweiYu1/ARLCP)

**方法重点：** 用回答正确性乘动态反思/长度惩罚进行RLOO训练，让推理模型减少冗长反思与总输出。

**方法与机制：** 每题采16rollout，关键词匹配RTC与LEN，对正确响应均值/标准差归一经sigmoid；RTC≤40/≤80/&gt;80用α1 .05/.10/.15，总α .2减得长度权重，reward=C(1−α1fRTC−α2fLEN)。估难度来自已生成响应而非生成前query predictor。

**训练与辅助成本：** DeepScaleR40K非测试题，8A100/16K/batch128、lr2e-6，主DSDistill1.5/7B，另Qwen1.7B。用gold答案算RL reward，部署无额外rollout判难；没有在线每题先多次采样再省token。

**实验协议与预算：** GSM1319/MATH500单集，AMC40/AIME各30小集合采16次报告平均pass@1，不是best-of16；评测T.6/16K。未给整pipeline墙钟/训练GPUh和美元账，长度削减不是同幅吞吐实测。

**结果与负例：** 正式表1 1.5B跨五任务平均+5.81pp、长度相对变化均值-53.05%；7B+2.69pp/-34.96%，但MATH50091.20→91.00下降。每题不保证无损，GSM7B694→578也不是所有题平均减35%。；表2长度惩罚单独更短-58.1%但仅+1.4pp；完整-53.1%/+5.8pp体现质量—长度取舍。Qwen1.7/GSM90.67→89.99下降，MMLU7B63.4→64.1/1257→742为单一外域点。

**适用边界：** 错误轨迹反思多是条件相关，题难/长度等混杂，RL消融支持组合经验不证明反思词本身导致错误。数学方程中correct集合空或std0防护未明确，不能凭式子认证全实现健壮。“7B最高准确率与最大长度下降”需分开，AMC LASER更短2894对3260；无推理hardcap保证。整体变化是按任务平均，不等所有题总token加权降低同百分比。

**正文版本：** ICLR 2026 · Main official PDF（ICLR正式PDF §3—6、算法1/表1—5，第3—10页）

**日期：** 预印本首挂 2026-02-12；正式发表月 2026-04

**结果版本入口：** [Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/08fe50bf209c57eecf0804f9f9ed639f-Paper-Conference.pdf)

**发表来源：** [Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/08fe50bf209c57eecf0804f9f9ed639f-Abstract-Conference.html)

## [2026-02 · 公开记录] EntropyPrune

EntropyPrune: Matrix Entropy Guided Visual Token Pruning for Multimodal Large Language Models

**作者：** Yahong Wang；Juncheng Wu；Zhangkai Ni；Chengmei Yang；Yihang Liu；Longzhen Yang；Yuyin Zhou；Ying Wen；Lianghua He

**出处：** EMNLP 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-emnlp.385/) · [PDF](https://aclanthology.org/2026.findings-emnlp.385.pdf) · [Code](https://github.com/YahongWang1/EntropyPrune)

**方法重点：** 先以层间矩阵熵下降定位剪枝层，再以token跨头表示的谱熵保留视觉信息较丰富的token。

**方法与机制：** 离线图像集测Q/K状态层间熵，定位ECL；该层把每token各head特征组成矩阵、中心化/归一化，按协方差谱熵打分保留top预算。用h×h对偶Gram替代dh×dh分解，同非零谱加速；不需要显式attention maps。

**训练与辅助成本：** 冻结模型但需内部Q/K特征和模型相关ECL校准；LLaVA1.5、NeXT、Video-LLaVA、Qwen2.5-VL；A6000，PyTorch2.1.2/CUDA11.8。LLaVA/NeXT默认第二层，不保证所有架构同层。

**实验协议与预算：** 原指标各自保留后构造平均，区分视觉token删除率、后续LLM FLOPs和整卡峰值；表6同剪枝层比较选择器，剥离一部分层选择优势。

**结果与负例：** 正式表1 LLaVA1.5-7B保192/576：聚合56.1→55.5、Rel98.8%，FLOPs8.80T→3.72T（少57.7%）。arXiv早版摘要68.2%/96.0%不是此工作点。；正式表2 NeXT保320/2880：聚合48.5→45.1、OCRBench43.7→30.5；保留率高不代表细节/OCR无损。；表5 MME/128token：Lat459.6→330.1、KV288→63.9MB、总显存16.2→15.7GB；原表时间标s但计时聚合分母不明，不称单题330秒。理论64×只针对谱分解复杂度。

**适用边界：** 谱熵是表征分散代理，不构成答案所需信息的严格边界；ECL经验最佳不等于理论证明所有任务可安全删。需白盒；不同版本/预算的最高保留率与加速不拼接，视觉编码和剪枝校准的全链路费用仍需另列。

**正文版本：** EMNLP 2026 · Findings official PDF（正式PDF §3—4.7、表1—6；Limitations；附录B.3）

**日期：** 公开记录 2026-02-19；正式发表月 2026-10

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-emnlp.385.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-emnlp.385/)

## [2026-02 · 首挂] DUET-VLM

DUET-VLM: Dual stage Unified Efficient Token reduction for VLM Training and Inference

**作者：** Aditya Kumar Singh；Hitesh Kandala；Pratik Prabhanjan Brahma；Zicheng Liu；Emad Barsoum

**出处：** CVPR 2026 · Main · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Singh_DUET-VLM_Dual_stage_Unified_Efficient_Token_reduction_for_VLM_Training_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Singh_DUET-VLM_Dual_stage_Unified_Efficient_Token_reduction_for_VLM_Training_CVPR_2026_paper.pdf) · [Code](https://github.com/AMD-AGI/DUET-VLM)

**方法重点：** 在VisionZip式显著token外，对残余token作小邻域聚合，再用PyramidDrop式层内text引导逐阶段减少视觉序列。

**方法与机制：** CLIP V2V选k1 dominant，再从residual挑k2高分中心，每中心w4邻居平均；未分配residual直接丢，算法未保证各邻域互斥。LLM默认16层保一半、24层全删，C/全部文本/C+salient variants分开，全部原text仍保留。

**训练与辅助成本：** 同时比较inference-only与finetuned，LLaVA1.5/NeXT/Qwen和8frameVideoLLaVA，8AMD MI325；需访问vision attention和LLM内部。正式全文未给绝对训练/推理时长，不能由token数补造。

**实验协议与预算：** Avg是每任务相对Full再平均，avg token是跨层预算不是每层入口。PyramidDrop有未报POPE项而Avg仅四任务，和本五项均值不完全同分母；不同表加SeedBench又变六项。

**结果与负例：** 表1 LLaVA inference-only avg64token保95.4%，TextVQA58.2→56.4；文§4.2速度1.16×而非token88.9%同比加速。表4 VideoLLaVA2048→avg136保97.6%，MSVD69.8→67.7。；表5训练时间相对降低26%/31%/36%，对应192/128/64；64档95.4%与表3训练C97.2/C+S97.6不一致，不能合并成36%更快且97.6%同一实验。

**适用边界：** “C+S最强”不普遍：表3 192档C99.7&gt;C+S98.3，表7 128档C97.8&gt;C+S97.3；微小相等/下降不当salient机制全面改进。重复固定图像空间坐标与视频动态未做长期细粒度可靠性证明；局部聚合w*k2上界不等唯一保留的原token数，邻域可重叠。真实时间仅相对报告，内核/硬件跨论文速度不排名。

**正文版本：** CVPR 2026 · Main official PDF（CVPR正式PDF §3—5、算法1/表1—8，第3—8页）

**日期：** 预印本首挂 2026-02-21

**结果版本入口：** [Body](https://openaccess.thecvf.com/content/CVPR2026/papers/Singh_DUET-VLM_Dual_stage_Unified_Efficient_Token_reduction_for_VLM_Training_CVPR_2026_paper.pdf)

**发表来源：** [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Singh_DUET-VLM_Dual_stage_Unified_Efficient_Token_reduction_for_VLM_Training_CVPR_2026_paper.html)

## [2026-02 · 公开记录] Art of Efficient Reasoning

The Art of Efficient Reasoning: Data, Reward, and Optimization

**作者：** Taiqiang Wu；Zenan Xu；Bo Zhou；Ngai Wong

**出处：** EMNLP 2026 · Main · [Paper](https://aclanthology.org/2026.emnlp-main.819/) · [PDF](https://aclanthology.org/2026.emnlp-main.819.pdf) · [Project](https://wutaiqiang.github.io/project/Art)

**方法重点：** 以统一GRPO实验拆解长度适应、推理恢复、训练难度、负样本处理和rollout预算。

**方法与机制：** 用正确且短于目标长度的二值奖励作起点；跟踪正确/错误rollout长度、policy entropy，以及2K—32K推理预算曲线。分别改变prompt难度、rollout数、负样本mask和off-policy陈旧度，形成训练配方而非单个新打分器。

**训练与辅助成本：** 主体DeepSeek-R1-Distill-Qwen1.5B、DeepScaleR；pass rate&gt;0.5定义easy；batch128，初始N8/max rollout16K/target4K、lr1e-6，后比较N24及rollout=target4K。研究总计约20万GPU小时，不能把搜索总费当单模型固定训练成本。

**实验协议与预算：** AIME25、AMC、MATH500、Minerva、Olympiad及LiveCodeBench；Mean@8和Pass@8分列；easy/hard由当前模型采样答对率定义，属于相对模型难度。off-policy结果基于easy、大N等联合设置，不从中抽出通用最优陈旧度。

**结果与负例：** 正式Fig2 AIME25/Qwen3：0.6B输出下降40.3%、Mean@8提高11.2个百分点；30B-A3B-Thinking下降14.5%、提高2.1个百分点。它们不是Pass@8或单次greedy准确率。；§2—3/Fig3—7：过强长度偏置在2K预算有利、32K可能损伤上限；只用难prompt或把全部错误rollout屏蔽可能出现熵爆炸/推理崩溃，N24在LCB相对N8的收益较小。

**适用边界：** 数学训练到代码的长度迁移不保证所有领域正确性；创造性、极大模型尚未覆盖。TLDR用困难长轨迹保护能力与本研究easy-RL保有效奖励，训练阶段和目标不同，不可读成矛盾的普遍数据难度定律。

**正文版本：** EMNLP 2026 · Main official PDF（正式PDF §2—4、图2—7/表1；Limitations；对应arXiv v3用于结构定位）

**日期：** 公开记录 2026-02-24；正式发表月 2026-10

**结果版本入口：** [Body](https://aclanthology.org/2026.emnlp-main.819.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.emnlp-main.819/)

## [2026-02 · 首挂] Stateful Hybrid

Stateful Token Reduction for Long-Video Hybrid VLMs

**作者：** Jindong Jiang；Amala Sanjay Deshmukh；Kateryna Chumachenko；Karan Sapra；Zhiding Yu；Guilin Liu；Andrew Tao；Pavlo Molchanov；Jan Kautz；Wonmin Byeon

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2603.00198) · [PDF](https://arxiv.org/pdf/2603.00198v2)

**方法重点：** 针对Mamba—Attention混合长视频模型，晚期渐进减token并剔除SSM位置衰减对相关性排序的干扰。

**方法与机制：** attention层以text→visual权重排序，Mamba用abs(bbar_i·c_text)内容对齐、去掉全递推乘积的时间decay，保时间序。比较attention-only/Mamba/混合/all及step/sigmoid低到高剪枝；循环state可承载已丢token的部分信息。

**训练与辅助成本：** 共同SigLIP2视觉与四阶段流程，对比NemotronNanoV2VL12B和Qwen3VL8B。95K对齐、约12.5M SFT、LLaVAVideo长上下文、EAGLEVideo110K减token适配；分别报告免额外finetune与训练后。非两个参数量相同模型的纯架构因果试验。

**实验协议与预算：** VideoMME无字幕、LongVB、LVBench；25%是深度预算/remaining ratio而非删25%。训练128frame对基线最多96可能影响准确率。Qwen表3 50%平均62.49→61.41已降1.08，正文称50%提高不符均值。

**结果与负例：** 表1/2 25%剩余，hybrid all免finetune平均61.97→61.98，训练后63.34；表4全dynamic在Attn+2M平均53.88（−8.09pp），去decay61.47仍低基线0.50。；§4.3单A100/256frame完整vision+projector+LM 5.567→2.125秒（2.62×），LLM表3 4.65→1.14秒（4.1×）不是同分母。训练64frame壁钟1390→942秒、显存少8.7%。

**适用边界：** 表1 baseline TTFT2.26s与正文/表3 4.65s、表5×1.9与4.65/1.21不一致，引用明确E2E和表3原数，不静默改表。部分去decay仍不达基线，不能照抄全部匹配或超过。state信息探针可解码并非所有问题必要信息都保存或严格无损；参数规模/训练最大帧不同。摘要3.8—4.2×仅LLM prefill，不推全请求同幅。

**正文版本：** arXiv 2603.00198v2（arXiv v2 PDF §3—4.5、表1—6/图2—3；表8—9只按主文描述定位，不称完整附录已审）

**日期：** 预印本首挂 2026-02-27

**结果版本入口：** [Body](https://arxiv.org/pdf/2603.00198v2)

## [2026-03 · 发表] Confidence Leaps

Confidence Leaps in LLM Reasoning: Early Stopping and Cross-Model Transfer

**作者：** Pavel Tikhonov；Ivan Oseledets；Elena Tutubalina

**出处：** EACL 2026 · Short · [Paper](https://aclanthology.org/2026.eacl-short.43/) · [PDF](https://aclanthology.org/2026.eacl-short.43.pdf) · [Code](https://github.com/tikhonovpavel/confidence-leaps-in-llm)

**方法重点：** 在多个选择题答案的概率突升时提前停止CoT，研究可跨模型转移的关键推理段。

**方法与机制：** 按Wait/However/Hmm等段首词切chunk，对每个prefix补结束think和boxed标记，探测A/B/C/D概率；任一选项增量&gt;τ就返回该选项，无触发保留完整答案。无需gold在线运行，但原分析的“转向正确答案”依gold事后分组。

**训练与辅助成本：** 免模型参数训练；每模型/数据集τ按最大化评估准确率选择，文中未清楚给独立校准/留出划分，不能把所选点当无标签部署保证。三32B/70B模型，GPQA/LogiQA。

**实验协议与预算：** 需每个chunk额外强制答题概率探测，可能重复prefix前向；正文只量CoT剩余token，没有总probe FLOPs/重算、cache fork、端到端时延账。多个选项概率可枚举，不能直接迁移自由生成。

**结果与负例：** 表1 Qwen3 GPQA准确69.7→69.7，覆盖10.6%，被触发样本平均省31.5%/1323token；LogiQA覆盖3.5%、省19.2%，不能把子集比率写成全数据总token下降。；R1 GPQA68.9→77.6、覆盖54%、触发子集省24.2%；阈值选择与抽样误差须保留。transfer含关键chunk时gpt-oss20B direct70.59%，前一chunk41.79%，但属于选出的单次变更轨迹子集。

**适用边界：** 选定τ未报告独立验证，所报不降准确点可能评估集调参；低coverage场景尤其不能从触发子集节省推出总体收益，乘简单coverage也未必等于token加权比。confidence变化与正确性和跨模型agreement是行为证据，不证明唯一语义因果机制；k−2等短轨迹可能不可用，transfer样本构成与适用域有限。

**正文版本：** EACL 2026 · Short official PDF（EACL Short正式PDF §2—5/Limitations第2—5页；附录A/B/C分布与阈值图第7—8页）

**日期：** 正式发表月 2026-03

**结果版本入口：** [Body](https://aclanthology.org/2026.eacl-short.43.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.eacl-short.43/)

## [2026-03 · 发表] CacheNotes

CacheNotes: Task-Aware Key-Value Cache Compression for Reasoning-Intensive Knowledge Tasks

**作者：** Giulio Corallo；Orion Weller；Fabio Petroni；Paolo Papotti

**出处：** EACL 2026 · Main · [Paper](https://aclanthology.org/2026.eacl-long.309/) · [PDF](https://aclanthology.org/2026.eacl-long.309.pdf) · [Code](https://github.com/giulio98/cachenotes)

**方法重点：** 离线生成任务导向cheat sheet，再用其query对原corpus KV打分压缩，线上只复用原文KV。

**方法与机制：** CPT是注意力探针而非线上文本前缀；C+S前向提取Qs/Kc，行softmax乘Vs范数后平均top-k，每层头均额；重新RoPE。chunked exact-softmax降评分矩阵峰内存，但原corpus仍需完整prefill。

**训练与辅助成本：** 免参数训练，有离线CPT生成和任务模板，task-aware但query-agnostic；Llama8B/Qwen4B/14B，RULER加32B。CPT可以one-shot任务示例引导，非无任务先验的任意问题全保真。

**实验协议与预算：** LongBench16任务不同指标、RULER主4K6500对/string-match非strict EM，企业49文档×5合成题/LLM双答偏好非事实准确。性能512—2048预算与计时8K budget不是同一点。

**结果与负例：** 512预算LongBench SingleDoc Llama比RAG+7.58F1、Qwen+3.8；直接检索synthetic RAG更好，多跳分散证据CacheNotes较强。换摘要CPT到PassageRetrieval39.5→27.0，明显负迁移。；表2 H100在线TTFT RAG .61→.13s约4.69×，128KFull15.88→.13但CAG已warm为.28s。离线100K：生成2K CPT13.5s+压缩25.9s，不能从全账删除。

**适用边界：** 作者用39.4s离线对15.9s vanilla称约2题摊销，按该数字且线上.13s需至少3题；两段100K/128K输入也不完全对齐，不能认证通用break-even，更不是相对RAG两题回本。离线完整prefill OOM与动态corpus/合并缓存未解决；独立压块不能自动恢复跨文attention和位置。向量状态保留不保证任意后续任务细节。

**正文版本：** EACL 2026 · Main official PDF（EACL Main正式PDF §3—5第3—8页、Limitations第9页；附录A/B第12—13页（synthetic构造/模板））

**日期：** 正式发表月 2026-03

**结果版本入口：** [Body](https://aclanthology.org/2026.eacl-long.309.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.eacl-long.309/)

## [2026-03 · 公开记录] CIB

Reasoning as Compression: Unifying Budget Forcing via the Conditional Information Bottleneck

**作者：** Fabio Valerio Massoli；Andrey Kuzmin；Arash Behboodi

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2603.08462v3) · [PDF](https://arxiv.org/pdf/2603.08462v3)

**方法重点：** 将推理压缩写为条件信息瓶颈目标，以正确性奖励与冻结语言模型先验的累计surprisal控制长度。

**方法与机制：** 回答器始终可以直接看prompt，故用条件于prompt的信息瓶颈而非假设prompt→CoT→answer是唯一信息通路；GRPO中加入语义先验成本。使用变分界和奖励代理，不能把可优化代理直接等同于精确测出的互信息。

**训练与辅助成本：** 1.5B—7B推理模型，GRPO每题16生成，冻结Qwen2.5-Base1.5B/7B仅训练时评分；附录E为150步、8×H100训练。主文训练开销表另用4×H100测量，配置分列。

**实验协议与预算：** 五数学任务并另测GPQA/MMLU-Pro/LiveCodeBench；temperature0.6、top-p0.95、32K、16生成。部分外部基线从文献引用，不是作者在完全相同环境重跑。

**结果与负例：** 表1，DeepScaleR1.5B：五数学任务平均44.8%/6747token，温和CIB为46.3%/5101；更强压缩45.7%/4814。准确率与压缩强度存在工作点。；表3 DLER1.5B训练step time：长度奖励21.1秒，7B先验23.2秒；tokens/sec3691→3449。冻结先验没有反传，但不是零训练费用。

**适用边界：** 输出省token与训练prior的显存/前向开销分别计；先验仅训练期使用，不能称整个流程零额外计算。AIME仅30题，部分增益与SEM同量级；强压缩与跨领域仍有负结果。会议标注尚缺可核准的对应正式记录，发表来源按对应arXiv版本列示。

**正文版本：** arXiv2603.08462v3（§3—5表1—4；附录E）

**日期：** 公开记录 2026-03-09

**结果版本入口：** [Body](https://arxiv.org/html/2603.08462v3)

## [2026-03 · 首挂] LookaheadKV

LookaheadKV: Fast and Accurate KV Cache Eviction by Glimpsing into the Future without Generation

**作者：** Jinwoo Ahn；Ingyu Seong；Akhil Kedia；Junhan Kim；Hyemi Jang；Kangwook Lee；Yongkweon Jeon

**出处：** ICLR 2026 · Main · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/746222c1871d3fa7a94bdacabc34e26c-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/746222c1871d3fa7a94bdacabc34e26c-Paper-Conference.pdf) · [Code](https://github.com/SamsungLabs/LookaheadKV)

**方法重点：** 学习32个软lookahead token与仅作用于这些位置的LoRA，预测生成响应的attention重要度以替代在线草稿。

**方法与机制：** teacher先生成Y，responsequery→promptkeys平均attention作GT；lookahead前向L1归一后跨head/layer KL蒸馏。normaltoken不启LoRA，prefill时选topK后去掉lookahead，decode用压cache；不改变参数骨干不等压后答案完全不变。

**训练与辅助成本：** ChatQA50K/Tulu20K/Stack7K/fewshot9K约86K，input≤16K、teachergreedy≤512，LoRA r8α32全linear、32软token。六1—8B骨干各自训练，新参数&lt;.5%；“不生成草稿”是在线，不是训练没有完整响应。

**实验协议与预算：** LongBench16英task/RULER/LongProc/MTBench，后者Qwen235B judge；表2 Qwen4B256本8.06低于Snap8.20，非每setting全胜。LAQ作者重实现，SpecKV需1/1.7B草稿，14.5×依实现/32K指定点。

**结果与负例：** 正式表3 Llama8B/32K/预算128：Fullforward TTFT1760ms、ours1798、LAQ2314。14.5×来自LAQ额外554ms/ours38ms，仅额外eviction开销；整TTFT只是约1.29×，且比Full慢2.16%。；表4 greedy LongBench Full49.88→47.72，T.8 Full47.82→45.81；LongProc HTML→TSV长输出2K FullF126.87→14.40，虽比LAQ11.49强仍大损。

**适用边界：** GT是模型自身已生成响应attention，不是goldanswer因果必要性；用代理预估未来并无所有未来输出保证。16K训→32K测为有限迁移不推任意更长。先付完整prefill，主要存储/decoding优势；额外cost大幅减少不是相对Fullprefill大幅减少。理论latency1.74ms与实测38ms不同，不混用；这些推理计时不构成完整训练费用核算。

**正文版本：** ICLR 2026 · Main official PDF（ICLR正式PDF §2—5.4、表1—5/图3—6，3—9页）

**日期：** 预印本首挂 2026-03-11；正式发表月 2026-04

**结果版本入口：** [Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/746222c1871d3fa7a94bdacabc34e26c-Paper-Conference.pdf)

**发表来源：** [Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/746222c1871d3fa7a94bdacabc34e26c-Abstract-Conference.html)

## [2026-03 · 首挂] Unified ST Compression

Unified Spatiotemporal Token Compression for Video-LLMs at Ultra-Low Retention

**作者：** Junhao Du；Jialong Xue；Anqi Li；Jincheng Dai；Guo Lu

**出处：** CVPR 2026 · Main · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Du_Unified_Spatiotemporal_Token_Compression_for_Video-LLMs_at_Ultra-Low_Retention_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Du_Unified_Spatiotemporal_Token_Compression_for_Video-LLMs_at_Ultra-Low_Retention_CVPR_2026_paper.pdf)

**方法重点：** 跨时空把高attention且低相似token留入主池，残余DPC-KNN聚类回收，再在LLM内按问题attention/相似度合并。

**方法与机制：** encoder CLS/等效平均attention先排序，最大cos&lt;τ.7才进retentionpool，recycle密度峰聚类0.3比例；内部18层按全text最大attention与cos各.5，保一半并将余token并入最近保留者。外部queryagnostic与内部queryaware拆开。

**训练与辅助成本：** 免参数训练，但有全局相似度、聚类和内部attention读取成本；主OV7B32frame196token/frame，Video7B64frame169/token，RTX4090或A100，主文未把每项硬件细节全部对应。

**实验协议与预算：** 五视频集平均raw分数再相对Full。A%/B%分别入口/深层非总token一律B%。表6VisionZip质量45.8对应主5%，FastVID46.9对应2%，ours50.7对应2%/1%，不当同入口预算纯算法墙钟排行榜。

**结果与负例：** 正式表1 OV7B 2%入口/1%深层，Avg56.3→50.7（90.1%保留）、FLOPs41.4→1.1T；1%/.5% Avg47.3保84.1%，不是极低预算质量不损。；表6 prefill701.2→31.3ms约22×，但TTFT1104.7→473.8ms仅2.33×，35.7对27.6token/s约1.29×。Process74ms；FastVID TTFT446.2更快，ours质量50.7对46.9更高。

**适用边界：** 32→128frame+强压缩可超过16frameFull，但增加encoder工作与观察覆盖，非同帧公平只改变compression。FLOPs主要prefill/decode估算未证明包含整个视觉encoder/全局聚类。内部合并在1%极低点47.4→47.3轻降；“without sacrificing accuracy”不符合主表所有点。独立SI未读，开放ActivityNet与Qwen扩展不冒称该项主数值。

**正文版本：** CVPR 2026 · Main official PDF（CVPR正式PDF §3—5、表1—6/图2—6，第3—8页）

**日期：** 预印本首挂 2026-03-23

**结果版本入口：** [Body](https://openaccess.thecvf.com/content/CVPR2026/papers/Du_Unified_Spatiotemporal_Token_Compression_for_Video-LLMs_at_Ultra-Low_Retention_CVPR_2026_paper.pdf)

**发表来源：** [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Du_Unified_Spatiotemporal_Token_Compression_for_Video-LLMs_at_Ultra-Low_Retention_CVPR_2026_paper.html)

## [2026-03 · 首挂] ForestPrune

ForestPrune: High-ratio Visual Token Compression for Video Multimodal Large Language Models Via Spatial-Temporal Forest Modeling

**作者：** Shaobo Ju；Baiyang Song；Tao Chen；Jiapeng Zhang；Qiong Wu；Chao Chang；Huaixi Wang；Yiyi Zhou；Rongrong Ji

**出处：** CVPR 2026 · Findings · [Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Ju_ForestPrune_High-ratio_Visual_Token_Compression_for_Video_Multimodal_Large_Language_CVPRF_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026F/papers/Ju_ForestPrune_High-ratio_Visual_Token_Compression_for_Video_Multimodal_Large_Language_CVPRF_2026_paper.pdf) · [Code](https://github.com/luminousllsa/ForestPrune)

**方法重点：** 对跨帧候选token建语义、位置和时间约束的森林，按树深/根干叶角色启发式删token。

**方法与机制：** 每帧先取50%候选，cos≥.9且位置距离≤.8、先前时间可连；相似度减λ距离分配子节点，多root时合根，按depth先删叶/尾，超紧预算剩根取更早时间。是全帧联合结构启发式，未给原输出distortion全局最优证明。

**训练与辅助成本：** 免参数训练，Video7B64×169与OV7B32×196，候选可用G-Prune/VisionZip/random；仍付候选选择和(TN′)²邻接/距离与建树。主文未明确计时硬件和完整selector成本账。

**实验协议与预算：** CVPR2026F官方Findings，绝非CVPR主会。表1 STTM未报MVBench，平均四项与本五项不同分母；主80/90%压缩为删除率，算法b=保留率。

**结果与负例：** 正式表1剪90%：Video平均相对94.6%，VideoMME62.8→59.1；OV平均95.8%，VideoMME58.7→55.8。Figure4 Video预填充.55→.063s、FLOPs80.9→6.5、峰显存34.76→23.43GB，非完整生成延时同幅8.7×。；表2同10816 reader输入token，64frame Full VideoMME62.8，512frame87.5%剪枝66.5；MLVU256frame72.5但512frame72.2，帧越多不严格单调，更不能据此称领先所有模型（Qwen3VL78.1）。

**适用边界：** “globally optimal”是作者表述，Eq1输出distortion无可计算求解或最优性定理；树深与启发式角色不是该目标严格最优保证。Eq7点积当cos需归一前提，代码未逐行核，不代替作者修正。时间门控/相近二维坐标可能偏向较早视角；动态/重现例是定性支持而非运动所有条件保障。更高帧数同reader长度未控制encoder与建图总成本，不能视端到端同预算。

**正文版本：** CVPR 2026 · Findings official PDF（CVPR Findings正式PDF §3—5、算法1/表1—4/图3—5，第3—8页）

**日期：** 预印本首挂 2026-03-24

**结果版本入口：** [Body](https://openaccess.thecvf.com/content/CVPR2026F/papers/Ju_ForestPrune_High-ratio_Visual_Token_Compression_for_Video_Multimodal_Large_Language_CVPRF_2026_paper.pdf)

**发表来源：** [Venue](https://openaccess.thecvf.com/content/CVPR2026F/html/Ju_ForestPrune_High-ratio_Visual_Token_Compression_for_Video_Multimodal_Large_Language_CVPRF_2026_paper.html)

**预印本题名：** ForestPrune: High-ratio Visual Token Compression for Video Multimodal Large Language Models via Spatial-Temporal Forest Modeling

## [2026-03 · 首挂] Z-tokens

Large Language Model as Token Compressor and Decompressor

**作者：** Wenbing Li；Yiran Wang；Zikai Song；Jielei Zhang；Tianhao Zhao；Junkai Lin；Wei Yang

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2603.25340) · [PDF](https://arxiv.org/pdf/2603.25340v2)

**方法重点：** 在同一冻结骨干切换三个LoRA，把自然语言编码为可变长离散Z符号，可直接答题或在Z空间生成后还原。

**方法与机制：** 扩展8K码本与EOS-Z，自回归压缩、GumbelSoftmax straight-through、重构/码本KL/commitment与(K/N−1/r)²长度正则；推理三adapter分别压缩/还原/可选Z→Z。1024窗stride256重叠约束，不能把重叠局部压缩率当全篇去重率。

**训练与辅助成本：** Qwen3主0.6B另1.7/4B，LoRA r128/α256全projection；0.6B预训练2A80080GB、globalbatch8、片段1024、bf16/FlashAttention约3—4天。scheduledsampling0→.5改善自由解码，非off-the-shelf零训练。

**实验协议与预算：** 重建BLEU/CE、continuation PPL、QA EM/F1、summary ROUGE分开。表8自由解码与主表高BLEU评测协议未完全对齐，不用高BLEU推无损。表10PIQA25%精度67.30→62.70，时间142.57还慢于H2O134.28；不同质量点不强排。

**结果与负例：** v2表6 QuALITY38.48→39.25，但NarrativeQA16.32→16.24、QASPER18.44→18.31；Z空间infer版未普遍优于直接版。重建表2 nominal4×BLEU99.31，而表8 free长500仅37.66，不是逐字lossless证据。；表12 Qwen4B/30K/同64输出完整时间22.67→17.21秒（1.32×，含压缩+生成），生成阶段吞吐24.09→47.69、显存56.48→25.40GB；后两项不含完整压缩阶段峰值。

**适用边界：** v1摘要曾强调exact，v2正文采用重构质量与context-dependent codes；语义复用/低PPL不证明数字实体逐字保真，所有输入最多18×不是平均固定18×。(N/K)²仅attention项，仍有自回归压缩、MLP、生成和可选重建。理论假设固定β的指数distortion，EOS/实测相关不自动达到全局最优或外部硬cap；未报告完整pipeline peak不得当减整机显存55%。

**正文版本：** arXiv 2603.25340v2（arXiv v2 §3—4.5、表2—13；附录A硬件训练与F完整adapter训练/推理算法；未读v1正文或穷尽全部附录）

**日期：** 预印本首挂 2026-03-26

**结果版本入口：** [Body](https://arxiv.org/pdf/2603.25340v2)

## [2026-04 · 公开记录] Compression in the Wild

Prompt Compression in the Wild: Measuring Latency, Rate Adherence, and Quality for Faster LLM Inference

**作者：** Cornelius Kummer；Lena Jurkschat；Michael Färber；Sahar Vahdati

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2604.02985) · [PDF](https://arxiv.org/pdf/2604.02985v1)

**方法重点：** 在三种硬件和多种服务框架上分解LLMLingua压缩开销、实际预算与任务质量，检验token减少能否兑现时延收益。

**方法与机制：** 实测LLMLingua/LLMLingua-small/LLMLingua-2及small版；分别测压缩模型前向、外围顺序处理、target prefill及回答质量。它是有原始实验的评测研究，不作为新压缩算法。

**训练与辅助成本：** 不提出新压缩器训练；A10040GB、GTX1080Ti11GB及M1Pro16GB测压缩，目标Mistral7B、Llama3.1-70B及GPT3.5Turbo/GPT4omini；HF、vLLM与TGI分列。

**实验协议与预算：** 延迟每组12次、前4warmup不计；压缩microbenchmark单条LongBench约51k上下文采样，测50—48000长度；E2E重点生成首个token，是prefill收益上界视角。质量greedy/temperature0，六类任务各用原指标。

**结果与负例：** §4.2/Fig3：A100、batch1、16k输入，Llama3.1-70B/vLLM的TTFT速度最高约1.4×；≤1000输入仅0.9—1.0×。Mistral/vLLM在≤4000输入、≤5×压缩时存在额外开销，HF的3—4×不能直接移植。；§4.1 48k、1.5×压缩下LLMLingua总约21秒、外围约13秒；LLMLingua-2最长约3秒。压缩器模型更快不代表整个压缩流程同倍数更快。；§4.3 LongBench目标3000、平均约3.7×：摘要较稳，Passage Counting低于20%→低于4.5%，部分分类任务下降最高52%；原文超窗口的QA改善含减少截断的因素。

**适用边界：** 商业API无可靠加速且长输入可慢于0.5×，存在网络和不可观测服务实现因素，不能证明所有商业服务必然无效。microbenchmark单条prompt、TTFT与LongBench质量不是联合固定质量下的同一工作点；不得把其结论外推为所有潜在表示或已优化内核都无价值。使用tiktoken定义输入/压缩长度，目标模型分词器可能不同；默认内部chunk batch50与请求batch1是不同维度。

**正文版本：** arXiv 2604.02985v1（§3—4.5，表1、图1—5；§5）

**日期：** 公开记录 2026-04-03

**结果版本入口：** [Body](https://arxiv.org/html/2604.02985v1)

## [2026-04 · 公开记录] TriAttention

TriAttention: Efficient Long Reasoning with Trigonometric KV Compression

**作者：** Weian Mao；Xi Lin；Wei Huang；Yuxin Xie；Tianfu Fu；Bohan Zhuang；Song Han；Yukang Chen

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2604.04921v1) · [PDF](https://arxiv.org/pdf/2604.04921v1) · [Code](https://github.com/WeianMao/triattention)

**方法重点：** 用pre-RoPE查询中心预测未来距离偏好，结合频带范数与集中度给KV打分，避免仅依赖最近的查询窗口。

**方法与机制：** 离线收集每头查询均值和范数，按RoPE三角级数估计已存key在多个未来偏移上的得分；集中度调节范数补偿。GQA各query头先z-score再max聚合，每生成128token才触发一次top-B驱逐。

**训练与辅助成本：** 不微调模型参数，但需要离线校准。附录考查50k—960k校准token及跨领域数据；校准成本和运行时打分均应计入，不能称零准备成本。

**实验协议与预算：** 四推理模型；AIME24/25每题8采样平均，MATH500每题1次；max32k、temperature0.6、top-p0.95。速度按单A100-80GB、16K解码、各方法最大batch测；GPT-OSS另用H100/FA3。

**结果与负例：** 表1，Qwen3-8B的AIME25：Full40.8%，2048缓存下R-KV17.5%、TriAttention32.9%；同预算改善并未在该点完全恢复Full。；表4另一工作点：AIME25缓存3072时同为40.8%，吞吐222.8→563.5token/s（2.5×）。MATH500缓存1024时69.6→68.4%，吞吐6.3×；不能将6.3×与AIME同精度拼接。

**适用边界：** 吞吐提升包含更小缓存允许增大batch，不是batch1响应时延；10.7×以32K/3072作缓存尺度，不能写生成token减少10.7×。低预算仍可显著伤害数学准确率；Q/K集中只是近似，范数补偿和跨域校准实验不能证明任意架构都有效。§5.2.3部分消融文字45.8与表3主配置42.1不同，数值锚点保留各表，不自行合并。

**正文版本：** arXiv2604.04921v1（§3—5表1—5；附录校准敏感性表F）

**日期：** 公开记录 2026-04-06

**结果版本入口：** [Body](https://arxiv.org/html/2604.04921v1)

## [2026-04 · 公开记录] CROP

CROP: Token-Efficient Reasoning in Large Language Models via Regularized Prompt Optimization

**作者：** Deep Shah；Sanket Badhe；Nehal Kathrotia；Priyanka Tiwari

**出处：** AACL-IJCNLP 2026 · Main · [Paper](https://aclanthology.org/2026.aacl-long.45/) · [PDF](https://aclanthology.org/2026.aacl-long.45.pdf)

**方法重点：** 离线聚合准确率与简洁性文本反馈，优化静态系统提示以减少在线输出推理token。

**方法与机制：** 任务evaluator与brevity evaluator分别生成文本反馈，元优化器合并后更新system prompt；正文说明仅输出长度超阈值才给简洁惩罚，候选按Accuracy−λ×相对CoT输出长度选择。这里的文本梯度不是对离散提示求真实导数。

**训练与辅助成本：** 不微调基座；Gemini2.0Flash做evaluator，Gemini3.1Pro或DeepSeekv4Pro做离线meta-optimizer；在线目标Gemini2.0Flash、Qwen2.5-7B。λ验证集网格0.01—0.5，默认0.2；batch128，BBH自建25/25/50划分。

**实验协议与预算：** 五任务GSM8K、BBH Object Counting、LogiQA、MATH、HotpotQA；输出token与EM/accuracy成对。静态在线提示和离线搜索调用分开，未给可通用硬件下的完整秒数。

**结果与负例：** 正式版表3 Gemini2.0Flash/GSM8K：CoT95.3%/198.4输出token；CROP93.4%/50.0，token下降74.8%，准确率下降1.9个百分点。MATH85.1%/509→83.6%/312，不能说全部准确率无损。；§5.4及附录B：batch1会退化至53.4%/10token，batch≥32才较稳定；五次GSM8K独立初始化均值93.2±1.5%、51.4±4.3token，不证明所有任务统计等效。；附录D表8按作者当时API价格：离线优化约$2.18、每query节省约$0.00006，约36333次query回本。未计输入成本，不当作当前报价或所有部署通用阈值。

**适用边界：** 强正则与低容量优化器均可能令推理崩溃；收益依赖离线任务数据和后续调用量。作者假设prefix cache可摊薄输入，但本研究没有把输入成本纳入总账；实际cache命中、提示变更和不同API应另测。

**正文版本：** AACL-IJCNLP2026 official PDF（正式PDF §3—5，表3—5；Limitations；附录B—D表6—8）

**日期：** 公开记录 2026-04-08

**结果版本入口：** [Body](https://aclanthology.org/2026.aacl-long.45.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.aacl-long.45/)

## [2026-04 · 公开记录] DTSR

When Is Thinking Enough? Early Exit via Sufficiency Assessment for Efficient Reasoning

**作者：** Yang Xiang；Yixin Ji；Ruotao Xu；Dan Qiao；Zheming Yang；Juntao Li；Min Zhang

**出处：** ACL 2026 · Main · [Paper](https://aclanthology.org/2026.acl-long.1080/) · [PDF](https://aclanthology.org/2026.acl-long.1080.pdf)

**方法重点：** 在反思词触发点调用同一模型检查当前思考是否足够，跳过过密检查后决定停止或继续。

**方法与机制：** 检测Wait/Alternatively/But等信号，至少间隔k个新token才把问题及当前完整CoT送入第三人称充分性评分prompt。评分达到τ后追加结束marker并生成答案；未达则返回原反思位置继续，不把检查文本拼入原推理。

**训练与辅助成本：** 不更新参数；Qwen3-8B/14B/32B，τ100、k64；vLLM/continuous batching，temperature0.6/top-p0.95、16K最大输出，各集三次平均pass@1。检查本身是额外模型调用，不是只读已有一个logit。

**实验协议与预算：** 五类数学/科学主表，另LiveCodeBench及开放例子；§4.2收益部分来自异步continuous batching，而DEER同步基线会等待。对应正文未明确计时硬件/batch，不能把秒数跨论文或归因于单一评分机制。

**结果与负例：** 正式表1 14B平均84.4→84.8%、5761→3748token，下降34.9%；8B81.9→81.0%、6510→4428，质量仍降0.9个百分点。；表2 MATH500总延迟3.1→1.9秒、AMC8.3→6.2秒；相应长度4480→2247、6562→3975。MATH Full长度与表1的4503略异，保留计时表自身工作点。；Fig4检查间隔越小未必越快：k≤64时重复检查增加成本，k&gt;64又因错过退出点导致输出增长。

**适用边界：** 主要验证Qwen3；自我评分100不是经校准正确概率100%，低阈值会误停。未系统量化检查全部prefill/输出的累积token账；开放问题仅示例不能证明一般开放任务质量保持。

**正文版本：** ACL 2026 · Main official PDF（正式PDF §2—4、算法1、表1—3、图3—6；Limitations）

**日期：** 公开记录 2026-04-08；正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.acl-long.1080.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.acl-long.1080/)

## [2026-04 · 首挂] HAWK

HAWK: Head Importance-Aware Visual Token Pruning in Multimodal Models

**作者：** Qihui Zhu；Tao Zhang；Yuchen Wang；Shuangwu Chen；Xiaobin Tan；Jian Yang；Yang Liu；Yinfei Pan

**出处：** CVPR 2026 · Main · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhu_HAWK_Head_Importance-Aware_Visual_Token_Pruning_in_Multimodal_Models_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhu_HAWK_Head_Importance-Aware_Visual_Token_Pruning_in_Multimodal_Models_CVPR_2026_paper.pdf)

**方法重点：** 将离线head消融的静态权重，与不加RoPE的在线text—vision相关分数相乘，按分数保留视觉token。

**方法与机制：** 在多个benchmark逐head消融，分数drop减最小值后L1归一再跨集平均；第一层Wq/Wk投影文本/视觉，不加RoPE，原式未softmax的点积对文本平均，再按head权重求和topK。非只用最后querytoken或所有头等权。

**训练与辅助成本：** 不训参数，但head权重依benchmark答案/评分作离线profile；数据划分/是否与主测样本独立及完整消融费用主文未充分说明，不能称无标签。评测8H20、效率单H20。

**实验协议与预算：** 图像10集、视频两集，视频统一8frame，不是长视频大量帧部署验证。固定/原生resolution预算分开；表5ratio .8表示删80%，而方法公式r写保留率，符号含义需辨别。

**结果与负例：** 正式表1 Qwen固定1296→256视觉token，相对平均96%，ChartQA86.3→77.2、TextVQA85.1→83.7。原生90%剪枝相对89.7%，不是90%剪掉仍96%通用点。；表5 MME全套E2E20m15s→15m04s约1.34×，MME2315→2311；单样本KV668→148MB，整卡memory16.9→15.7GB，不能把KV78%下降当整卡下降78%。

**适用边界：** head消融独立收益并非head联合效应或因果必要性，所有benchmarkhead等drop时归一分母为0的处理未在式3明确。离线标签profile不能被training-free词覆盖。VideoMME90%本50.1低CDPruner50.4，WorldSense32.7低DivPrune32.8，平均仅并列93.7%；原文“始终领先”不逐项成立。消融变差不证明每设计在所有条件不可替代。

**正文版本：** CVPR 2026 · Main official PDF（CVPR正式PDF §3—5、表1—5/图4，第3—8页）

**日期：** 预印本首挂 2026-04-09

**结果版本入口：** [Body](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhu_HAWK_Head_Importance-Aware_Visual_Token_Pruning_in_Multimodal_Models_CVPR_2026_paper.pdf)

**发表来源：** [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Zhu_HAWK_Head_Importance-Aware_Visual_Token_Pruning_in_Multimodal_Models_CVPR_2026_paper.html)

## [2026-04 · 公开记录] DSTP

Why and When Visual Token Pruning Fails? A Study on Relevant Visual Information Shift in MLLMs Decoding

**作者：** Jiwan Kim；Kibum Kim；Wonjoong Kim；Byung-Kwan Lee；Chanyoung Park

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2604.12358v2) · [PDF](https://arxiv.org/pdf/2604.12358v2) · [Project](https://ptkjw1997.github.io/DSTP-page/)

**方法重点：** 检测decode阶段视觉注意力转移，在短暂窗口内恢复先前未激活的视觉token以支持多步推理。

**方法与机制：** 保留初始集合并将被剪token存入reserved集合；比较当前/初始注意力余弦相似度。低于阈值后重评全部视觉token，临时使用原集与新top-k的并集，L步后回原集；并集大小k—2k，不是全程固定k。

**训练与辅助成本：** 不微调模型，阈值0.75、持续20步；需保存reserved表示和内部注意力。诊断RVIS的0.7阈值与部署0.75不同。项目当前只有预印本与说明，尚无确认可运行作者方法代码。

**实验协议与预算：** 五推理和三理解任务；质量评测4×L40S、效率单卡，greedy、最多4096生成。表3临时并集平均38.1%；附录K假定1000生成的FLOPs不等于表4实际变长输出的墙钟。

**结果与负例：** 表1 Qwen3-VL4B、初始33.3%：FastV五任务相对均值55.68→82.90%；MathVerse绝对32.23→52.54%，Full61.29%，仍有8.75pp差距。；表4单L40S：Qwen每题119.35→102.55秒，但TPS24.99→24.11；InternVL每题9.14→9.99秒、显存25.2→26.3G，质量21.57→40.22%。不能称所有底座速度都更快。

**适用边界：** 保留reserved供恢复，活跃集合缩小不等于永久删除全部缓存；总显存应按实测，不能仅按33.3%推算。RVIS频率与成功率的分层相关、长度控制和干预改善支持该机制，但不证明它是所有剪枝失败的唯一因果来源。诊断成功率分母限定Full答对样本。更高准确率仍伴随原模型差距；需要动态调用与额外memory，超过k的短暂预算须明确。

**正文版本：** arXiv2604.12358v2（§3—5表1—4；附录E/H/K/N；作者项目资源状态）

**日期：** 公开记录 2026-04-14

**结果版本入口：** [Body](https://arxiv.org/html/2604.12358v2)

## [2026-04 · 首挂] K-Token Merging

Compressing Sequences in the Latent Embedding Space: K-Token Merging for Large Language Models

**作者：** Zihao Xu；John Harvill；Ziwei Fan；Yizhou Sun；Hao Ding；Hao Wang

**出处：** EMNLP 2026 · Main · [Paper](https://aclanthology.org/2026.emnlp-main.19/) · [PDF](https://aclanthology.org/2026.emnlp-main.19.pdf) · [Code](https://github.com/shsjxzh/K-Token-Merging)

**方法重点：** 以小MLP把每K个连续输入embedding合并为一向量，联合LoRA适应读取，输出仍用原词表。

**方法与机制：** K分组pad至整除，均值加近零MLP残差初始化；输入压缩，后续生成token保持原长并追加混合前缀。只在原始输出位置计算NLL，不作显式重建保证。

**训练与辅助成本：** 主Qwen2.5-0.5B，LoRA r4/α16，encoder三层MLP；tree和Amazon各2.45M训练/50K测试，tree另19.6—34.6M curriculum样本；Python CommitPack50.4K/5K。训练/骨干适配成本不可省略。

**实验协议与预算：** 各方法在压缩输入上单独LoRA，部分树baseline引前文单次值；长度预算不完全同量。P–L F1为质量与删长比例调和均值，会给无压缩基线0，不作主要质量判断。主文94%计算估计来自K4的attention n²缩放及短输出假设，不是实测整模型FLOPs减少94%。

**结果与负例：** 表1 K4树准确率99.98→98.46%，输入少75%；表2 Amazon93.51→91.39%，有质量损失。代码表3以PPL1.293→1.379评估，不是执行通过率。；表4 QwenCoder7B/batch2/K2：PPL1.263→1.277，延迟0.789→0.624秒、吞吐5.271→6.736样本/秒，但峰值显存35983→38349MB（增加6.6%）。

**适用边界：** 所有输入embedding参与合并不等于信息无损；固定局部组和已训练reader需重新验证跨任务/骨干迁移。更大batch显存可下降是作者预期而非当前测得；不能用小模型消融的26.6%减显存覆盖7B主表增显存。

**正文版本：** EMNLP 2026 · Main official PDF（正式PDF §3—4.8、表1—5；主文脚注1理论估计；输出不压缩边界）

**日期：** 预印本首挂 2026-04-16；正式发表月 2026-10

**结果版本入口：** [Body](https://aclanthology.org/2026.emnlp-main.19.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.emnlp-main.19/)

**预印本题名：** Compressing Sequences in the Latent Embedding Space: $K$-Token Merging for Large Language Models

## [2026-04 · 公开记录] EvoComp

EvoComp: Learning Visual Token Compression for Multimodal Large Language Models via Semantic-Guided Evolutionary Labeling

**作者：** Jiafei Song；Fengwei Zhou；Jin Qu；Wenjin Jason Li；Tong Wu；Gengjian Xue；Zhikang Zhao；Daomin Wei；Yichao Lu；Bailin Na

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2604.17087v1) · [PDF](https://arxiv.org/pdf/2604.17087v1)

**方法重点：** 用答案损失引导进化搜索建立token标签，再训练小型视觉—文本选择器，在冻结MLLM上裁剪输入。

**方法与机制：** 视觉token以最近词表嵌入分组，每组搜索一个保留token；48候选、12父代、10轮，用gold response loss评估。单层双向transformer选择器用GHM与余弦分离损失学习；测试只用图像和问题，不给真实答案。

**训练与辅助成本：** 冻结原MLLM，额外训练202M/233M选择器；4×A100-80GB、30epoch，TextVQA验证选模型。每样本初始48加10轮各48为528次候选评估（按算法计数，非528次串行墙钟调用），离线搜索总GPU时未完整量化。

**实验协议与预算：** 六视觉QA集；GPU POPE/A100单独报告prefill175→43ms、总246→93ms。手机为MT6991、W4A16KV8、固定输入形状/128步prefill、最大频率；压缩前后context1024/256，不是同编译形状的纯token差分。

**结果与负例：** 表1 LLaVA1.5-7B保留192/576：第2层后裁剪99.3%相对均值，输入前裁剪98.7%；保留64时分别93.9/94.9%，早晚裁剪优势随预算变化。；表4手机GQA例：576→192token总1154→726ms（1.6×），64为569ms（2.0×），压缩自身121ms。摘要最高1.6×与表中2.0×不同，锚定具体预算。

**适用边界：** 原MLLM免微调并非整个方法免训练；gold答案只用于离线标签，不能把标签搜索质量当在线免费oracle。192token的99.3%质量与64token的2.0×速度不是同一预算；手机一个例子的总时间不能推广为长答案平均服务指标。文中llama.cpp是部署基础，不冒充EvoComp实现；跨模型pooling适配的有限测试未证明普遍迁移。

**正文版本：** arXiv2604.17087v1（§3—4表1—5；附录A训练与C部署）

**日期：** 公开记录 2026-04-18

**结果版本入口：** [Body](https://arxiv.org/html/2604.17087v1)

## [2026-04 · 公开记录] CRISP

CRISP: Compressing Redundancy in Chain-of-Thought via Intrinsic Saliency Pruning

**作者：** Yangsong Lan；Hongliang Dai；Piji Li

**出处：** ACL 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-acl.1961/) · [PDF](https://aclanthology.org/2026.findings-acl.1961.pdf) · [Code](https://github.com/yslanprime/CRISP)

**方法重点：** 把结束思考位置的注意力作为离线步骤显著性，搜索删改融合后的训练轨迹，再SFT生成紧凑推理。

**方法与机制：** 完整生成后聚合&lt;/think&gt;到各双换行步骤的注意力；相邻语义相似用FUSE，按显著性限制KEEP/PRUNE/REWRITE集合，再用正确答案似然增益减长度罚贪心选操作。辅助生成refiner重连语句，原/压缩轨迹混合SFT，控制token选择输出模式。

**训练与辅助成本：** MATH训练集各五难度层500，共2500已答对/≤8192样本；DeepSeek-R1-Distill1.5B/7B全参数3epochs。存在离线完整rollout、注意力、SimCSE、操作搜索及refiner成本，不是在线即插即用免训练剪枝。

**实验协议与预算：** GSM8K最大4096、MATH500/AMC23最大8192，temperature0.6/top-p0.95；环境4×L20及4×RTX3090节点。TE为Acc/长度的合成量，不是实测速度。主文lr1e-5、对应arXiv附录C.3写1e-6，版本/章节配置差异保留。

**结果与负例：** 正式表2 7B三任务平均：准确率83.6→83.9%，平均token2971→1235；MATH500单项87.4→84.2%、3053→1146，不能用均值称所有任务无损。；1.5B平均73.3→71.9%、3483→1669；Fig6 REWRITE约57.2%、KEEP3.2%，重写而非纯删除是主要构造方式。

**适用边界：** 终止位置的attention需要完整轨迹，只用于离线构造监督，不能当部署前已知未来信号。attention显著性及答案PPL不是逻辑必要性证明；refiner可以改写内容，2500正确轨迹筛选带来选择边界；完整搜索总时延未从token数反推。

**正文版本：** ACL 2026 · Findings official PDF（正式PDF §3—5、表1—2/图3—6；arXiv v1附录C.3实现详情）

**日期：** 公开记录 2026-04-19；正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-acl.1961.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-acl.1961/)

## [2026-04 · 首挂] Geo3DPruner

Geometry-Guided 3D Visual Token Pruning for Video-Language Models

**作者：** Han Li；Zehao Huang；Jiahui Fu；Naiyan Wang；Si Liu

**出处：** CVPR 2026 · Main · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Geometry-Guided_3D_Visual_Token_Pruning_for_Video-Language_Models_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Geometry-Guided_3D_Visual_Token_Pruning_for_Video-Language_Models_CVPR_2026_paper.pdf) · [Code](https://github.com/homothetic/Geo3DPruner)

**方法重点：** 利用额外3D几何encoder把跨视角token归到voxel，先体素内选代表，再迭代选择空间多样体素。

**方法与机制：** SigLIP特征+冻结VGGT1B几何特征替代原3D位置编码；相机/深度反投影0.1m voxel，体素内incoming attention保50%，体素间每轮选8个再在未选候选重算重要度，直到token预算。是启发式而非全局最优求解。

**训练与辅助成本：** Video3DLLM/Qwen2-7B骨干按默认流程训练，VGGT冻结但模型输入接口已改；不能当直接在未改Video3DLLM上完全零训练部署。16/32frame384²，ScanNet室内场景派生五集。

**实验协议与预算：** Full与剪枝baseline都用带†几何增强模型；不是原始Video3DLLM零额外模型。§4.5所谓performance-efficiency横轴实为token删除比例，未给整pipeline TTFT/TPOT、VGGT开销、显存或GPU型号实测。

**结果与负例：** 正式表1 16frame3136→640token：跨五集九指标保96.1%，ScanRefer@.5 52.3→51.1、ScanQA EM29.7→28.0；320token保92.1%。；表2 32frame6272→640token保92.0%，ScanQA EM29.8→26.8；表4 16frame90%预算，SDP比随机voxel在Scan2Cap CIDEr80.3对61.4，但各项归一三集均值不与九指标总体混。

**适用边界：** 几何encoder、相机深度预测、全局N×N attention和voxel选择不是免费，token减少不足推出真实时间/显存下降。新增VGGT1B与几何增强训练必须算进可比基线。单室内ScanNet来源五benchmark不等五独立域；高动态场景/相机异常/估深误差迁移未验证。voxel覆盖不是保证细节完整，caption/QA仍损失。

**正文版本：** CVPR 2026 · Main official PDF（CVPR正式PDF §3—5、表1—5/图2—5，第3—8页）

**日期：** 预印本首挂 2026-04-20

**结果版本入口：** [Body](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Geometry-Guided_3D_Visual_Token_Pruning_for_Video-Language_Models_CVPR_2026_paper.pdf)

**发表来源：** [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Geometry-Guided_3D_Visual_Token_Pruning_for_Video-Language_Models_CVPR_2026_paper.html)

## [2026-04 · 首挂] TRS

Thinking with Reasoning Skills: Fewer Tokens, More Accuracy

**作者：** Guangxiang Zhao；Qilong Shi；Xusen Xiao；Xiangzheng Zhang；Tong Yang；Lin Sun

**出处：** ACL 2026 · Industry · [Paper](https://aclanthology.org/2026.acl-industry.154/) · [PDF](https://aclanthology.org/2026.acl-industry.154.pdf) · [Code](https://github.com/stallone0000/Reasoning-Skill)

**方法重点：** 离线从成功/失败轨迹提取可检索的程序性skill，线上注入少量提示以减少重新探索。

**方法与机制：** 源题/答案/轨迹/正确性经强summarizer生成Trigger/Do/Avoid/Check/Risk卡与10—20keyword；数学BM25 top1、代码BM25+BGE-M3混合top5，卡片query无关离线存储，线上轻量提示忽略冲突。

**训练与辅助成本：** 不更新推理LM权重，但93K源题轨迹和强模型抽卡有离线开销；DeepMath93K/10K独立split，coding34K筛26.6K后留1K，筛可靠本地judge；测试只给卡+题，源gold用作训练经验不混在线答案泄漏。

**实验协议与预算：** ACL Industry正式track；token#为completion，think可见时另分析，费用含输入输出但固定价格比只报归一百分比，不是当前实付价。难度按baseline思考长度切片，非独立已知题难度。

**结果与负例：** 正式表1 Gemini数学94.8→95.5，completion7490→6106、估计费用82.5%；但coding72.0→71.7质量下降。GPTOSS代码54.2→58.3，却token5080→5177、估费104.8%，有益技能不一定省费。；表2固定500子集Full93K卡Doubao92.6&lt;Direct92.8，OSS91.2&gt;90.6；同2.5K卡85.2不与93K覆盖混为纯结构优势。表5不匹配数学skill用于分类费用平均+75.9%/+59.2%。

**适用边界：** AoPS7616卡外部120题direct32次/TRS8次，作者限定描述性对比，不当等重复显著性；原文区分未用于本评测的后续7736合并库。检索近重复/外域泛化只按已报split，不扩大污染断言。原始轨迹、卡蒸馏、索引/检索和并发墙钟未完整摊销，归一单题费用不证明整个项目回本。

**正文版本：** ACL 2026 · Industry official PDF（ACL Industry正式PDF §3—7/Limitations、表1—3、第3—8页；附录F费用第11页/I-J外测与负迁移第14页）

**日期：** 预印本首挂 2026-04-23；正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.acl-industry.154.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.acl-industry.154/)

## [2026-04 · 公开记录] Decide Early / Explain Later

LLMs Decide Early and Explain Later: You Can Stop Them Early

**作者：** Ayan Datta；Zhixue Zhao；Mounika Marreddy；Bhuvanesh Verma；Radhika Mamidi；Alexander Mehler

**出处：** EMNLP 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-emnlp.2412/) · [PDF](https://aclanthology.org/2026.findings-emnlp.2412.pdf) · [Code](https://github.com/advin4603/LLMs-Decide-Early-And-Explain-Later)

**方法重点：** 以强制结束思考后的答案轨迹定位稳定时刻，再训练线性门控预测何时可提前输出。

**方法与机制：** 按句子切reasoning，逐前缀追加结束标记及任务答案前缀，得到中间答案；最后一次变化是事后参照点，k=3平滑短暂翻转。上线门控用某层末token隐状态的线性sigmoid，阈值控制退出。

**训练与辅助成本：** 完整rollout及逐前缀强制回答产生离线训练标签，标签是最终输出是否一致，不是答案正确性。按example划分train/validation/test，比较各任务probe与多任务合并probe；generic仍在这些任务合并训练集上学习。

**实验协议与预算：** MCQ/MMLU-Pro、Numeric/PRM800k、Search-query、Tool-selection；Qwen3多规模、GPT-OSS20B、Gemma4-12B，L40S48GB。数值任务偏短答案，工具选择和搜索分别观察工具ID与检索排名；未给可跨服务外推的端到端加速。

**结果与负例：** 正式版表1 Qwen3-4B/MCQ：无答案变化58.6% raw、67.0%平滑；有变化样本的最后变化后token均值555.2/867.1。它是事后潜在节约，不是在线可免费观测的停止点。；§4.3/Fig4—5，Qwen3-4B门控约节省500token、准确率损失低于2个百分点；Search省100token时检索排名Kendall-τ约0.97，并非答案正确率97%。

**适用边界：** 强制结束及答案前缀是干预，观测到的输出稳定不证明内在信念已确定或全部后续推理无因果作用。保持最终答案也可能保持错误；泛化到全新任务、长开放输出或多模态仍未建立。离线全轨迹/逐前缀label成本不能算作零。

**正文版本：** EMNLP 2026 · Findings official PDF（正式PDF §2—4、表1/图4—5；arXiv v1附录E训练细节（正式章节编号已变））

**日期：** 公开记录 2026-04-24；正式发表月 2026-10

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-emnlp.2412.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-emnlp.2412/)

**预印本题名：** Large Language Models Decide Early and Explain Later

## [2026-04 · 公开记录] Shorthand for Thought

Shorthand for Thought: Compressing LLM Reasoning via Entropy-Guided Supertokens

**作者：** Zhenyu Zhao；Sander Land；Daniel M. Bikel；Waseem Alshikh

**出处：** COLM 2026 · [Paper](https://arxiv.org/abs/2604.26355v7) · [PDF](https://arxiv.org/pdf/2604.26355v7) · [Code](https://github.com/writer/shorthand-for-thought)

**方法重点：** 用过滤后的跨词BPE合并高频推理短语，扩展250个supertokens，再以SFT学习采用新词表。

**方法与机制：** 压缩的是重复短语的分词表达，不直接删除推理步骤；新token以组成token嵌入的均值初始化。主配置解冻最前3层和最后1层，并对新增词表行训练；SFT无扩词表对照用于分离训练本身的影响。

**训练与辅助成本：** OpenThoughts3、三模型族、五数学基准，每格5次运行。比较新词表、无新词表SFT及不同训练强度，不能把方法说成纯tokenizer替换或免训练。

**实验协议与预算：** QwQ32B、Qwen3-30B-A3B、DeepSeek-R1-Distill-Llama70B；AIME24/25、MATH500、Minerva、OlympiadBench。分词压缩、生成token与墙钟时间分列。

**结果与负例：** 表2跨三个模型的平均生成token减少8.1%；无扩词表SFT对照约减少0.47%。DeepSeek-R1-Distill-Llama70B在MATH500准确率下降3.3pp，90%CI\[-5.38,-1.22\]。；附录I以±2pp做TOST：15格中3格等效、11格不确定、1格明确下降。不能把14/15未明确下降写成14/15已证明等效。

**适用边界：** 附录I的token置信区间采用paired SD≈0.24×平均长度的估计假设，需保留该统计条件，不当作完整原始逐题方差审计。推理类别转移是汇总相关模式，尚无留出正确性预测或经验证的早停策略。跨tokenizer族迁移与非数学压缩尚未确立；正文时延平均文字和表值并不完全一致，统一速度结论需依赖具体测时设置。

**正文版本：** arXiv2604.26355v7（§4—6表2—5；附录A/I）

**日期：** 公开记录 2026-04-29

**结果版本入口：** [Body](https://arxiv.org/html/2604.26355v7)

**发表来源：** [Venue](https://proceedings.colm.cc/paper_files/paper/2026/hash/874cfcfdb9decc30f38edee5d0264153-Abstract-Conference.html)

## [2026-05 · 首挂] RACER

Reasoning Is Not Free: Robust Adaptive Cost-Efficient Routing for LLM-as-a-Judge

**作者：** Wenbo Zhang；Lijinghua Zhang；Liner Xiang；Hengrui Cai

**出处：** ICML 2026 · Main · [Paper](https://proceedings.mlr.press/v306/zhang26iv.html) · [PDF](https://github.com/mlresearch/v306/raw/refs/heads/main/assets/zhang26iv/zhang26iv.pdf) · [Code](https://github.com/onepounchman/RACER)

**方法重点：** 以正确判断和生成成本训练think/no-think judge路由，在分布变化时分别对reward和cost作鲁棒重加权。

**方法与机制：** KL相对经验分布的uncertaintyset，reward向低收益例重权、cost向高费用例重权，entropy正则policy与dual变量；受控实验bge+linear，主实验Qwen3Embedding4B分别编码prompt/两response拼向量、四层MLP。不是每题先运行两judge再选择。

**训练与辅助成本：** 主40K偏好对，训练前两模式都生成并按goldpreference评分、记token；Qwen1.7/4/8B。MLP60epoch、AdamW/dual非负投影与validbudget checkpoint。需要gold训练和embedding辅助，标签与推理线上分开。

**实验协议与预算：** JudgeBench/RewardBench/RewardBench2 heldout、T.6；cost是相对generationtoken，非实际USD/latency，不含4B embedding端到端代价。主文20repeat与AppendB.4十repeat不一致，advancedbaseline十replicate，未强行统一。

**结果与负例：** 正式表2 targetC4、三OOD集均值：8B RACER90.0%/cost3.9，MIRT88.9/3.4、KNN86.8/2.6，较高质量不代表同实际成本；RouteLLMMF88.2/4.1已超target，保realizedcost。；表3 4B/C2 β0准确85.2/cost1.9→β.005 85.5/2.0，约.3pp；主Fig4约半AllReasoningcost接近/超过质量为所测曲线，不当全域精确50%节省。

**适用边界：** Eq3到Lagrangian漏显式+λC，Eq7又以argmax写正quadratic且只含λt，按字面不能定义预算dual更新；AppendB.3实际projected step与公式不同。标作推导/实现未核疑点，不据此认证全理论或否定经验结果。定理要求凸policy、boundedcost/densityratio，主四层神经policy不直接满足；经验分布KL球只重权已有support，不能自动保证任意未见域硬预算。固定τ重权也非δ约束已逐次精确求解，唯有实测OOD支持有限迁移。

**正文版本：** ICML 2026 · Main official PDF（ICML/PMLR正式PDF §3—5.4、表1—3/图2—4；AppendB.1—B.5训练/embeddings/预算重复，PDF3—8/20—21页；正式publisher仓库PDF备用域取得）

**日期：** 预印本首挂 2026-05-11；正式发表月 2026-09

**结果版本入口：** [Body](https://github.com/mlresearch/v306/raw/refs/heads/main/assets/zhang26iv/zhang26iv.pdf)

**发表来源：** [Venue](https://proceedings.mlr.press/v306/zhang26iv.html)

## [2026-05 · 首挂] HAB

Thinking Economically: A Hierarchical Framework for Adaptive-Complexity Reasoning in LLMs

**作者：** Yubo Gao；Haotian Wu；Hong Chen；Junquan Huang；Yibo Yan；Jungang Li；Zihao Dongfang；Sicheng Tao；PS Tan；Jie Zhang；Xuming Hu

**出处：** ACL 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-acl.1965/) · [PDF](https://aclanthology.org/2026.findings-acl.1965.pdf)

**方法重点：** 先学问题级推理深度类别，再以步骤PPL排序、扰动质量斜率和训练期梯度剪枝学习细粒度保留。

**方法与机制：** Qwen-Max候选中最少正确步骤生成router标签，short/medium/long映射为步数范围。训练阶段step head学PPL成对排序，sigmoid预算；扰动δ估NLL—保留量斜率调权，embedding梯度平方近似Fisher选token，压缩行为内化后不线上算Fisher。

**训练与辅助成本：** Qwen2.5-7B/Llama3.1-8B，双A80080GB，LoRA r16；stage1五epoch/stage2三epoch、最大seq512。MATH500先按teacher可答性筛选后233/77/78 train/val/test；GSM抽2000后1007/434/462，不是完整标准测试集。

**实验协议与预算：** PPL只在训练数据准备；推理保留问题router与步数范围提示。局部斜率称Pareto probe不等于实际求得全局Pareto最优；Fisher梯度代理不证明每token因果必要。

**结果与负例：** 正式表2所筛MATH测试78题：Qwen79.49→82.05%、482.2→327.3token；GSM表1 93.94→95.24%、283→211.1。不能与完整MATH500论文直接排分。；Llama/GSM83.16→87.23%但244.5→232.2，节约较小；AIME探索划分15/5/12且按teacher可答筛选，Pass@50不混Pass@1。

**适用边界：** teacher可答筛选和小样本使结论适用范围缩窄；采样最少正确步骤不是客观最少推理深度。固定类别消融改变实际总token，不能将差值全部归因动态分配；所测局部范围不支持所有budget控制比RL普遍优越。

**正文版本：** ACL 2026 · Findings official PDF（正式PDF §3—4.3.2、表1—3/图4；训练/数据划分细则；arXiv v1核首发记录）

**日期：** 预印本首挂 2026-05-31；正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-acl.1965.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-acl.1965/)

## [2026-06 · 发表] IF-Prune

IF-Prune: Information-Flow Guided Token Pruning for Efficient Vision-Language Models

**作者：** Guohao Sun；Yufei Wang；Sizhuo Ma；Yuege Xie；Yuting Cheng；Zhiqiang Tao；Jian Wang

**出处：** CVPR 2026 · Main · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_IF-Prune_Information-Flow_Guided_Token_Pruning_for_Efficient_Vision-Language_Models_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Sun_IF-Prune_Information-Flow_Guided_Token_Pruning_for_Efficient_Vision-Language_Models_CVPR_2026_paper.pdf)

**方法重点：** 训练小VLM的token级高斯后验与共享先验，以KL打分单次prefill指导同架构大VLM剪视觉输入。

**方法与机制：** 文本置视觉之前使小模型visualhidden含query；MLP预测posterior variance与sigmoid门控mean，先验mean/variance可学习。训练重参数化latent重构答案加KL，推理仅KL topK并保原始空间位置，大模型读所选原V而非latent。

**训练与辅助成本：** InternVL2.5-1B作guide，轻MLP/先验并LoRA一epoch适应latent输入；训练每例两次小模型forward，部署一次。guide跨InternVL26/8B复用要求视觉编码架构一致，不是任意异构免训迁移。

**实验协议与预算：** greedy/zero-shot八单图任务；guide从原输入估后验而非部署读取gold答案。Score ratio混异质指标且表5七项91.19与主表八项95.44不同口径，不互换。表5GQA65.53与表1 63.53不一致，保留。

**结果与负例：** 正式表1 InternVL2-26B/K5/L0：TextVQA82.45→79.04、ChartQA84.92→70.96、MMVet64→51.42，论文Score95.44%不表示各任务保95%。总FLOPs117.7T→4.7Tguide+67.3Tlarge=约61.2%。；表4 8B/5K例prefill229.1→238.5ms略慢，decode55.8→47.6ms、throughput16.9→19.5token/s；SGPprefill524.5ms。表2 K20 guide IF97.56低于SGP98.29，非全预算赢。

**适用边界：** KL-to-prior是正则与排序代理，不是每token对答案的因果边际互信息；mean gate只约束相对输入偏移，不能单独保证variance或完整KL有界。§4.6 β公式τmax−(τmax−τmin)min(1,s/γ)由大到小，文字却说先弱后强；实现/表差未审，不默改。需要guide与训练，95%token删除不等40%实测E2E提速。

**正文版本：** CVPR 2026 · Main official PDF（CVPR正式PDF §3—4.6、表1—5、图2—5；3—8页main，无独立SI）

**日期：** 正式发表月 2026-06

**结果版本入口：** [Body](https://openaccess.thecvf.com/content/CVPR2026/papers/Sun_IF-Prune_Information-Flow_Guided_Token_Pruning_for_Efficient_Vision-Language_Models_CVPR_2026_paper.pdf)

**发表来源：** [Venue](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_IF-Prune_Information-Flow_Guided_Token_Pruning_for_Efficient_Vision-Language_Models_CVPR_2026_paper.html)

## [2026-06 · 首挂] Visual-Skip · Attention

Look Less, Reason More: Block-wise Attention Skipping for Efficient Multimodal LLMs

**作者：** Jie Ma；Zhike Qiu；Jiayi Ji；Xiaoshuai Sun；Rongrong Ji

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2606.08511) · [PDF](https://arxiv.org/pdf/2606.08511v1)

**方法重点：** 不删视觉token，而在任务校准认为冗余的层跳过视觉query注意力，保留文本读取视觉K/V和全部FFN。

**方法与机制：** 20个任务校准image-text，以完整与单层visual bypass输出分布KL定义VIG，选N个最低层；跳过层text query仍读所有视觉K/V，视觉query不作attention混合，全部token仍作FFN。attention主项降至Nt²+NtNv，非整层或所有视觉计算归零。

**训练与辅助成本：** 免参数训练但需逐任务20-shot完整/干预LM前向校准；跨MME→OCR等域迁移会损失，不能把一个全局路径视作所有任务免费通用。VIG在此是KL间隙，区别前文VIG-RL奖励。

**实验协议与预算：** LLaVA/NeXT7/13B与Qwen2.5VL7B九任务，平均为相对任务分。表2FastV叠加MMB63.8→63.4、GQA60.4→60.1，不能照抄“所有九任务提高”。N19是所测工作点，N32平均91.08%。

**结果与负例：** 表1 LLaVA1.5-7B/N19平均相对100.31%，MME1866.1→1853.3、SQA69.6→69.3仍下降；Qwen2.5VL平均94.16%，MMMU50.4→43.3、GQA60.5→51.3。；表3 RTX3090 LLaVA7B 8.54→7.69TFLOPs，latency171.71→158.40ms；NeXT7B527.34→486.50ms。ShortV108.4ms更快但平均97.73%，不同质量点。

**适用边界：** 单层KL分数和的选择不提供联合跳层误差或最终答案保证；多seed趋势稳定也不证明数据集不变量。输出均值略升未给统计显著性，不称已证明regularization因果。Eq6视觉bypass写LN(HV)+HV，Eq7文本式缺原基线显式残差；保留公式口径，不假定等同普通identity实现。与输出CoT的V-Skip2601.13879为不同论文。

**正文版本：** arXiv 2606.08511v1（arXiv v1 PDF §3—4.5.5、表1—5、图4—7；20-shot域迁移与复杂度边界）

**日期：** 预印本首挂 2026-06-07

**结果版本入口：** [Body](https://arxiv.org/pdf/2606.08511v1)

## [2026-06 · 公开记录] LCLM

End-to-End Context Compression at Scale

**作者：** Ang Li；Sean McLeish；Haozhe Chen；Nimit Kalra；Zaiqian Chen；Artem Gazizov；Venkata Anoop Suhas Kumar Morisetty；Bhavya Kailkhura；Harshitha Menon；Zhuang Liu；Brian R. Bartoldson；Tom Goldstein；Sanae Lotfi；Micah Goldblum；Pavel Izmailov

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2606.09659) · [PDF](https://arxiv.org/pdf/2606.09659v2) · [Code](https://github.com/LeonLixyz/LCLM)

**方法重点：** 通过大规模分阶段端到端训练，让小编码器将局部文本块变成读取器可直接消费的潜在上下文。

**方法与机制：** Qwen3-Embedding-0.6B编码器默认因果窗口1024，每16token均值池化，再由MLP映射进Qwen3-4B-Instruct-2507。预训练交错压缩/原始span，只监督原始token；重建辅助任务及SFT覆盖长QA、对话、推理和工具轨迹。

**训练与辅助成本：** 先adapter warmup，再解冻encoder，再全参数continual pretrain及SFT。小规模架构搜索每配置38B token；全规模训练使用32节点×4 MI300A，另有21.5M SFT样本。表5区分encoder/decoder tokens，不能把两者相加当独立原文量。

**实验协议与预算：** RULER、LongBench、LongHealth；H200单样本、encoder batch32，每设置30次warmup后20次取最快；TTFT含编码，不是完整响应均值。KV对照用HF，Fig5所有decoder用vLLM另加编码时间，不跨图拼最高值。

**结果与负例：** §6.2/Fig5、单H200/vLLM、64k LongHealth5：16× LCLM准确率66.25%、TTFT0.21秒；Llama3.2-1B22.50%/0.81秒，Qwen3-0.6B32.75%/0.97秒。不是同规模免训练方法的等预算比较。；Fig4同卡单样本峰值含encoder及decoder：16×在512K约23GB，1M约37GB；1M的8×/4×约65/121GB。超长可运行不代表所有任务内容恢复。；§7.2全5000 MATH：每512生成token压成32潜在token，保留最近256原文；准确率92.46→90.52%，平均活跃KV位置缩短3.1×、最大7.9×，位置数不是已分配显存字节。

**适用边界：** 需读取器全参数训练与内部软token接口；离线训练成本显著，不能视为现成任意API的插件。1024-window会切分跨块信息；因果/池化/adapter的优劣依赖预算和训练尺度，不能从小规模loss推所有下游最优。expand工具在RULER有调用上限，需返还原文和额外生成；在线compaction保留少量准确率损失，未证明全场景无损。

**正文版本：** arXiv 2606.09659v2（§3—7，图3—7；附录B表5、E计算环境）

**日期：** 公开记录 2026-06-08

**结果版本入口：** [Body](https://arxiv.org/html/2606.09659v2)

## [2026-06 · 公开记录] ADaPT

ADaPT: Token-Level Decoupling for Efficient Large Reasoning Models

**作者：** Tingyun Li；Zishang Jiang；Jinyi Han；Xinyi Wang；Sihang Jiang；Han Xia；Zhaoqian Dai；Ma Shuguang；Fei Yu；Jiaqing Liang；Yanghua Xiao

**出处：** ACL 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-acl.165/) · [PDF](https://aclanthology.org/2026.findings-acl.165.pdf) · [Code](https://github.com/SpongeBob-0715/ADaPT_Token_Level_Decoupling)

**方法重点：** 把效率奖励限制到首个推理模式token，用双模式rollout学习何时快答与何时长思考。

**方法与机制：** SFT先学&lt;think&gt;/&lt;answer&gt;格式；GRPO的首token回报包含模式偏好和正确性，后续token只接正确性。两种forced-start各半估计快/慢成功率，首token按行为概率1/2做重要性处理并用CISPO稳定更新，其他位置保留GRPO。

**训练与辅助成本：** Qwen2.5-3B/7B Base；公开短/长CoT冷启动，阶段II8.5k CSQA/GSM8K/MATH可验证问答。推理通过模式概率阈值改变使用比例；需要训练与模式token接口，非免训练prompt。

**实验协议与预算：** Easy CSQA/GSM8K/ARC，Hard MATH500/MMLU-Pro/Olympiad/AIME24；AIME用temperature0.6的avg@32，其余temperature0 pass@1。主文SFT+GRPO均值文字63.1与表63.3不同，本页以表值为锚。

**结果与负例：** 正式表1 7B相对SFT+GRPO：平均准确率63.3→62.7%，长度1540→1031；forced-think63.7/1569，forced-answer57.9/423。三者是不同质量—费用工作点。；3B SFT+GRPO53.1%/1539→ADaPT51.9%/1013，仍有精度损失；不能把保留慢模式能力等同自适应路由永不损失。

**适用边界：** 模式选择只近似效率决策，同一模式内部仍会变长，不能把文中结构化MDP描述当对实际token数的严格定理。§4.3阈值变化方向文字与其概率判别条件不一致，未据此给出调参方向；未报告可通用端到端加速。

**正文版本：** ACL 2026 · Findings official PDF（正式PDF §3—4、表1/图2—5；Limitation）

**日期：** 公开记录 2026-06-18；正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-acl.165.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-acl.165/)

## [2026-06 · 公开记录] CompressKV

CompressKV: Semantic-Retrieval-Guided KV-Cache Compression for Resource-Efficient Long-Context LLM Inference

**作者：** Xiaolin Lin；Jingcun Wang；Olga Kondrateva；Yiyu Shi；Bing Li；Grace Li Zhang

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2606.24467v1) · [PDF](https://arxiv.org/pdf/2606.24467v1) · [Code](https://github.com/TUDa-HWAI/CompressKV)

**方法重点：** 按答案跨度注意力识别语义检索头，用其选token，再按离线重建误差分配层预算。

**方法与机制：** 每层取top4 SRH，聚合最近8token观察窗并以kernel5平滑，所有GQA组共享选中索引。层预算按full/压缩attention输出的归一化Frobenius误差分配，最小32、最大3倍平均预算。

**训练与辅助成本：** 不做参数训练；SRH识别依赖带答案span的离线校准，层分配误差在LongBench测量后固定复用。预先profile不同于测试时oracle；校准/评测划分的完整独立性还需资源核对，不能自行宣称已排除所有重合。

**实验协议与预算：** LongBench16任务与NIAH，greedy，四个7—32B骨干；统一仅prefill驱逐并固定总跨层预算。效率图6用单A100/FA2、4K—128K输入和固定1024生成；未从曲线臆读精确倍数。

**结果与负例：** 表1 Llama3.1-8B、每层平均256缓存：Full49.08，SnapKV45.21，CompressKV46.71；1024缓存为48.24。该工作点仍低于Full。；表3 Mistral7B/256：SnapKV43.76→加SRH44.96→加层分配45.43；SRH对TRH单独增益为0.24。不能把所有提升归因于一个头定义。

**适用边界：** 摘要3%缓存保97%以上针对QA子任务，不替代16任务均值；NIAH0.7%也依赖模型/上下文长度分母。仅用prefill驱逐评测，不自动证明长生成中缓存仍恒定或支持新的多查询复用。与KIVI/前填充加速器有具体组合实验；这不意味着可乘算不同论文的最高加速比。

**正文版本：** arXiv2606.24467v1（§3—4.7表1—3、图5—8）

**日期：** 公开记录 2026-06-23

**结果版本入口：** [Body](https://arxiv.org/html/2606.24467v1)

## [2026-06 · 首挂] MADARA

To Isolate or to Score? Model-Adaptive Assessment for Cost-Efficient Multi-Agent RAG

**作者：** Jungseob Lee；Chanjun Park；Heuiseok Lim

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2606.25191) · [PDF](https://arxiv.org/pdf/2606.25191v1)

**方法重点：** 先诊断模型—任务的多文档能力与评分行为，再选择隔离回答、分数归一、CoT评分或阈值过滤。

**方法与机制：** RSC用shuffle/contradict/random三扰动后的评分Spearman，再查三个相关值是否严格递减；NF EM&lt;30%先PDE，余按RSC/.5耦合分SDA/CoT/ATF。路径在模型—任务校准后固定，不是每query另学路由。PDE独立文档答题再加权投票，PDE-Random省去评估。

**训练与辅助成本：** 不训LM参数；五7—9B模型、n100校准、三agent评10文档取top5，bf16/vLLM、A100/RTX8000、T.6。RSC自身无gold，但附录E明确NF EM需要QA答案；不需文档相关性标签不等全pipeline无标签。

**实验协议与预算：** 约1K子集Conflicts/FEVER/TriviaQA，非所有完整测试。RSC是评分扰动敏感相关，不证明CoT因果忠实。表3简化二选路由oracle命中3/10对entropy1/10，样本很少；多路径结果与二选oracle不混。

**结果与负例：** 表1 Llama/TriviaQA NF29.8→PDE79.6，随机隔离也79.6；但Mistral/Conflicts随机24.5远低full43.5，不能推广所有弱模型评分均无用。；表6 MuSiQue100题NF14%、PDE24、PDE-Random12、3Agent/SDA30；低NF规则会选PDE而非最好方法。dense检索Llama NF34.6越30阈值却仍需PDE的例子，显示固定边界失效。

**适用边界：** 表1Rand标1×calls却附录表18明确PDE-Random=d次生成、NF=1，d10与正文top5也不同；“省约4×”只能指所选评估heavy baseline，未证明相对普通RAG少调用或省同幅token/时间。一模型阈值向四模型迁移是所测经验，不是架构必然相变；单文档隔离不能合并跨文档证据。主文强“proves/mandatory”不当普遍因果结论。

**正文版本：** arXiv 2606.25191v1（arXiv v1 PDF §3—7/Limitations、表1—6；附录E算法2/标签说明、L表18/M表19与调用注，PDF3—8/15/21页）

**日期：** 预印本首挂 2026-06-23

**结果版本入口：** [Body](https://arxiv.org/pdf/2606.25191v1)

## [2026-06 · 首挂] CAVEWOMAN

CAVEWOMAN: How Large Language Models Behave Under Linguistic Input and Output Compression

**作者：** Morayo Danielle Adeyemi；Ryan A. Rossi；Franck Dernoncourt

**出处：** EMNLP 2026 · Main · [Paper](https://aclanthology.org/2026.emnlp-main.1235/) · [PDF](https://aclanthology.org/2026.emnlp-main.1235.pdf) · [Code](https://github.com/danielle34/cavewoman)

**方法重点：** 在同题同模型上分别压问题与压回答，联合核算费用、答案准确和对原回答的语义一致性。

**方法与机制：** 输入端spaCy POS逐级删功能词/留名动数/留名数/截15词，输出端完整问题加相应简写指令；两条件上限随L0→L4从400降300/200/150/20，另有L0-neutral去掉逐步推理要求。

**训练与辅助成本：** 免模型训练，八主模型+Kimi空输出另列、五集每模型11465题；API按2026年5月快照token价计账含GPT5.4隐藏输出，开源本地610GPUh仅作外部价投影。不是当前报价或本地真实美元账单。

**实验协议与预算：** NLI是对模型自己原回答的一致性，不是ground-truth完整事实验证。L1 NLI校准漏3%，L2 29%/L3 50%，只L1作为主结论。L2以上输入删词还混入紧cap截断；推理模型大量撞cap，不能推出语言删词本身普遍失败。

**结果与负例：** L1输出相对要求逐步推理的L0在18/20 API格更便宜，平均约1.7×；对neutral则GPT4o/Haiku/Sonnet约1.2×、GPT5.4反更贵。输入L1三个API模型总费升，GPT5.4 ComQA最高+96%。；六非可见推理模型L1约50.1%答案正确但不蕴含原neutral回答；然而两次普通采样也只有45.5%互蕴含，pair judge对正确L1有70%判推理相同，不能把50%直接叫50%事实错误。

**适用边界：** 准确率199格用未解析样本中抽200估计回填，显著性检验却用raw逐题提取，两个对象不等；人审与judge约71.9%一致、correct被反驳11.7%，误差尤其输入端。“短即无损省钱”依基线、模式、语言和cap；GPT5.4隐藏reasoning与local价投影分别记。仓库身份/源码，费用脚本静态查看，未重新跑API或复现全部记录。

**正文版本：** EMNLP 2026 · Main official PDF（EMNLP正式PDF §3—4第3—8页；附录A第13—14页、C/D第19—20页、H/I第23页）

**日期：** 预印本首挂 2026-06-23；正式发表月 2026-10

**结果版本入口：** [Body](https://aclanthology.org/2026.emnlp-main.1235.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.emnlp-main.1235/)

## [2026-07 · 发表] SPIDE

SPIDE: Serial and Parallel Intertwined Speculative Decoding

**作者：** Wenru Xu；Peixuan Xu；Ziqi Yang；Ming Hu；Zihui Wang；Jianzhong Qi；Rongshan Yu；Xiaoliang Fan；Cheng Wang

**出处：** ACL 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-acl.1040/) · [PDF](https://aclanthology.org/2026.findings-acl.1040.pdf)

**方法重点：** 以在线置信度预测接受长度，在串行草拟与验证同时继续草拟的并行模式间切换。

**方法与机制：** 按draft置信度维护20-bin接受概率映射，验证后更新；累计概率阈值选择验证时机。高概率进入验证与继续草拟重叠，拒绝则回滚并回串行；提交token仍由标准target验证。

**训练与辅助成本：** 无需更新参数但在线预热约500draft token和概率标定；不是免费已知接受率。六对草稿/目标模型，默认greedy；四RTX3090服务器，资源分配依模型对而异。

**实验协议与预算：** MTBench/GSM8K/HumanEval，论文Cost只统计target forward-call次数相对SD，不是美元、FLOPs或GPU小时；不同表速度和调用成本的分母不同。首次时间只确认官方2026-07月份，未确认更早预印本。

**结果与负例：** 表1 HumanEval DeepSeek1.3B/33B：相对自回归4.52×，target调用Cost为普通SD的1.26×，平均接受24.83；SD相对AR2.79×、接受8.25。；表2 GSM TinyLlama1.1B/CodeLlama34B：4.56×相对AR、Cost1.40×相对SD；“更快”可同时增加target前向调用。

**适用边界：** 置信度乘积是在线接受代理，相关token、分布漂移和有限bin样本可影响预测；不能称严格校准后验。并行草稿和target会争抢算力/显存；保持分布的token验证与减少token总数是两件事，不能直接把速度比换成账单比。

**正文版本：** ACL 2026 · Findings official PDF（正式PDF §3—4、算法、表1—4；模型与指标设置；未独立执行实现）

**日期：** 正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-acl.1040.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-acl.1040/)

## [2026-07 · 发表] DREAM · Dual Phase

A Reward-Guided Dual-Phase Framework for Adaptive Inference-Time Reasoning

**作者：** Yingqian Cui；Zhenwei Dai；Pengfei He；Bing He；Hui Liu；Zhan Shi；Xianfeng Tang；Jingying Zeng；Suhang Wang；Yue Xing；Jiliang Tang；Benoit Dumoulin

**出处：** ACL 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-acl.511/) · [PDF](https://aclanthology.org/2026.findings-acl.511.pdf)

**方法重点：** 把每步规划与执行分开采样评分，以双阈值早停或追加样本在两阶段间分配搜索计算。

**方法与机制：** beam每轮先N1计划保n1，再每计划采N2执行保n2；足够高reward候选则早停，无候选过低阈值再加m1/m2。主实验实际用共享一个PRM，不是必需两个独立大模型；步标签以五rollout任一正确作正例。

**训练与辅助成本：** GSM约7.5K与MATH12.5K题各400K合约800K样本，生成/五续写验答，Qwen2.5-32B PRM finetune；7B PRM消融。不改generator也仍需reward训练和每候选打分，PRM输出“+/-”概率并非真实成功率校准。

**实验协议与预算：** 主GSM完整测试/MATH500，统一planexec格式与同reward给有verifier基线；不同任务用Llama3或3.1以能力适中，不能混为一个固定骨干。GSM约80%步触发早停，MATH约5%，收益与难度异质性有关。

**结果与负例：** 正式表5 GSM/Llama8B，DREAM宽16 94.62%/2442token/4.68e15总FLOPs；REBASE93.86%/2426/4.49e15，不能说同宽既更少token又更省算。DREAM(8)+93.86%/1508/2.79e15才约等准确率省37.9%总FLOPs。；表3 AMC23最大60.0%对MV30.0%，token23515对22586不同预算；40题样本每2.5pp一题，未报多seed显著性，不把最高30pp当同精确预算普遍增益。

**适用边界：** reward侧FLOPs主配置&lt;生成的1/10仅所测设置，仍加总且PRM32B的权重显存/训练和实际latency未计成免费。FLOPs表不等完整实测E2E延迟/价格。五rollout至少一正确是可达性标签，未证每步逻辑正确；数学结论不能直接外推代码测试无泄漏。正文code另附录，此轮不称已审全部代码实验。与视觉SD的DREAM及旧DART同名异义区分。

**正文版本：** ACL 2026 · Findings official PDF（ACL Findings正式PDF §3—5.4.1、表1—5/图2—4，3—9页）

**日期：** 正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-acl.511.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-acl.511/)

## [2026-07 · 发表] REAL

REAL: REtrieval-reAsoning and Logic-constructed Attention Behaviors for Long-Context KV Cache Compression

**作者：** Mengjie Li；Yuan Feng；Xike Xie；William J. Song

**出处：** ACL 2026 · Main · [Paper](https://aclanthology.org/2026.acl-long.1811/) · [PDF](https://aclanthology.org/2026.acl-long.1811.pdf) · [Code](https://github.com/yonseicasl/REAL)

**方法重点：** 以手工needle区分检索推理、偏置和干扰注意力，按各头INF分数分配缓存，再用querywindow选token。

**方法与机制：** 30长度1K—30K×33位置构造probe，按retrieval/bias/distraction/widespread逻辑角色汇总attention；INF为WR/(WR+WD)和WR/(WR+WB)调和均值。每头basic+共享pool预算，保querywindow并按attention topK，flattencache专用CUDA append。

**训练与辅助成本：** 免参数训练但需模型相关离线profile和手工needle角色信息；跨语言/任务迁移未充分验证。不把“failure-aware”当每次部署已知道将来失败，或把权重比当真实混淆矩阵准确率。

**实验协议与预算：** LongBench16与LBv2选共27子任务，两场景questionaware固定预算/questionagnostic比例分列；Fig7雷达以REAL=100归一，不是各法相对Full100。TTFT10run/矩阵5run，peakmemory图与max32K描述不全一致，未从图猜单点GB。

**结果与负例：** 主§4.2 LongBench Llama预算256约保Full98%；但Fig9 KV64 NarrativeQA25.56→22.02、Hotpot43.57→37.11仍有损。LBv2 MistralLarge8192得31.8对Full31.24为特定点。；表5 Mistral first-token的Avg列报告Full-KV 4.45秒、REAL 4.63秒、HeadKV-R2 4.72秒；按显示的十次计时重算分别为4.455、4.615、4.644秒，表列均值与逐次数字分列引用，不据此报告精确加速百分比。表6矩阵构建26—28ms，不作所有990probe生成/一次性全profile成本已审定。

**适用边界：** INF相关与invertedallocation崩溃支持分配有用，不证明“逻辑必要头”、所有模板免疫或答案正确保证。Algorithm1共享pool要有恰当分数归一/rounding，未独立核精确cap实现。正文结论称显著降低TTFT，但表5比Full更慢，引用原数。32×空间摘要是相对HeadKVR2工作点，不外推为所有请求完整缓存少32×且质量无损。

**正文版本：** ACL 2026 · Main official PDF（ACL正式PDF §2—5/Limitations、算法1、表2—6/图6—12，3—9页；未穷尽A.7全细项或代码）

**日期：** 正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.acl-long.1811.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.acl-long.1811/)

## [2026-07 · 发表] FastKV

FastKV: Decoupling of Context Reduction and KV Cache Compression for Prefill-Decoding Acceleration

**作者：** Dongwon Jo；Jiwon Song；Yulhwa Kim；Jae-Joon Kim

**出处：** ACL 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-acl.1610/) · [PDF](https://aclanthology.org/2026.findings-acl.1610.pdf) · [Code](https://github.com/dongwonjo/FastKV)

**方法重点：** 先让浅层处理完整上下文，再单层选择少量hidden向深层传播；每层KV保留预算独立设置。

**方法与机制：** TSP层取最近8token到历史attention、poolkernel7、跨head平均top20%并保window；Llama15/Ministral17层才缩hidden。各层独立保10/20%KV，分离lateprefill token-layer量与decodecache；GQA仍有perhead布局代价。

**训练与辅助成本：** 免参数训练但TSP层需校准比较full与剪后末hidden，非完全无校准。FA2/Transformers；基线H2O/PyramidInfer不能用FA2导致慢/OOM，速度优势包含实现因素。

**实验协议与预算：** TSP20%后半层→平均token-layer约60%，并非实测整模型FLOPs恰好60%。LongBench16、NIAH、RULER up128K；NIAH99.9不能代替RULER跨任务表现，baselineOOM不算其准确率0。

**结果与负例：** 正式表2 Llama10%KV/60%prefill平均Full50.19→48.47、Snap48.73；20%49.07对Full50.19，非准确率完全保持。RULER表3 86.0→75.6（128K76.3→68.2）明显损失。；单A100SXM、固定生成256，主称最高prefill1.82×/decode2.87×，128K完整流程超过2×。阶段最高值不同，不相乘当5.22×；GemFilter可能更快但质量更低。

**适用边界：** 式3argmin距离与文字“最早达阈值”不是同一规则，未给距离阈值；layer15为所测工作点，不称一般最优层。full/剪后hidden接近也不保证各未来答案不变。

**正文版本：** ACL 2026 · Findings official PDF（ACL Findings正式PDF §3—5.4、表2—4/图1—5，3—8页；无独立源码执行或全长复现）

**日期：** 正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-acl.1610.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-acl.1610/)

## [2026-07 · 发表] Reasoning for Summarization

Understanding LLM Reasoning for Abstractive Summarization

**作者：** Haohan Yuan；Haopeng Zhang

**出处：** ACL 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-acl.859/) · [PDF](https://aclanthology.org/2026.findings-acl.859.pdf)

**方法重点：** 系统检验摘要任务的显式多步策略与内部思考预算，发现多思考常未提升保真压缩。

**方法与机制：** 同GPT4.1比较CoT/抽取再摘要/QAG/引用/plan/分块/迭代修订/多候选rubric选择；SC是judge择优而非字面多数投票。另控GPT5思考等级、Gemini2.5Flash预算0/256/1024。

**训练与辅助成本：** 不训新参数；八领域各随机100test共800，不是完整八数据集。主要API一次/固定seed、temperature0，但SC方法定义需非零采样，多候选实际参数衔接有未明确处；不代作者补设定。

**实验协议与预算：** ROUGE1/2/L均值与BERTScore、NLI SummaC/AlignScore、两PhD人评并列；主0shot/2shot、不同模型-family不可当只改变reasoning的因果控制。表14 CR是最终summary/input比例，不含所有中间调用与隐藏think。

**结果与负例：** 正式表3固定Vanilla/Gemini ArXiv预算0→1024，ROUGE .2284→.1954，AlignScore .8779→.7472，但SummaC .4831→.5317反升：多预算无稳定收益，不是所有保真指标单调下跌。；图4人评faithfulness E2A3.98/GPT5 4.42，对GEval4.99/4.96顺序相反；GPT5人评简洁仅3.17。低输出/高自动score都不能单独代表保留充分证据。

**适用边界：** 没有实际预算使用量、总输入/输出/多调用费用或完整wallclock账；budget参数不等实际消费，短summary不证明端到端更省token。此处收为预算评测研究，不冒充新的通用压缩算法。相关r−.685/p.014只跨所测系统聚合，含模型差异；少量固定子集与人评不构成普遍因果或医疗法律任务建议。GPT5图示与Gemini混合指标分开，不能统一宣称思考必然损保真。

**正文版本：** ACL 2026 · Findings official PDF（ACL Findings正式PDF §3—6/表1—3/图1—6，第3—9页；附录A第14页/I第15页/F表14第18页；未读全部27页附录）

**日期：** 正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-acl.859.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-acl.859/)

## [2026-07 · 发表] HalluKV

Anchoring the Cache: Mitigating Contextual Hallucination in KV-Compressed Long-Context Summarization

**作者：** Yu Fu；Chen Luo；Josef Valvoda；Xin Zhang；Xuejing Lei；Xiao Pan；Hui Liu；Yue Dong

**出处：** ACL 2026 · Main · [Paper](https://aclanthology.org/2026.acl-long.1542/) · [PDF](https://aclanthology.org/2026.acl-long.1542.pdf)

**方法重点：** 在压缩prefill缓存上，删除部分retrieval heads的已生成token缓存，促使摘要持续回看源文。

**方法与机制：** 沿HeadKV压缩源文；按既有needle profile选top20%检索头，这些头逐步丢弃新生成KV，其余头仍保留生成上下文。不是补回已从源文淘汰的证据，也不是把所有head都设成source-only。

**训练与辅助成本：** 不更新模型权重，但依赖离线头识别；HeadKV β1.05/window8，六个7/8B模型。FineSurE用Claude3.7判每句faithfulness，非人工标注真值。

**实验协议与预算：** 区分摘要ROUGE、FineSurE不忠实句比例及needle头profile；主要短缓存档64/128/256，附录Qasper/InfiniteBench另列，32K时延输入与256K显存输入不同，不合并为同一点。

**结果与负例：** GovReport/MultiNews两集，Llama3-8B平均HeadKV ROUGE24.75/幻觉率43.83→25.88/38.34；Mistralv.2 ROUGE25.85→26.48，但幻觉28.46→29.13反升。；附录C同H200，4096输出时比Full解码延时低34%，256K显存约低34%；相对压缩baseline本身却慢5—7%，不能称零额外开销。

**适用边界：** 源文淘汰不可逆；source-lookback占比因删生成keys结构性提高，不单独证明摘要事实错误的因果根源。50%head屏蔽比20—30%差，硬二分不适合全部头。附录Qasper128幻觉45.36→45.93、InfiniteBench Qwen64的66.94→72.68有负点。主文链接FYYFU/HeadKV是baseline源码，不当HalluKV作者方法实现。

**正文版本：** ACL 2026 · Main official PDF（ACL正式PDF §3—5/Limitations第3—9页；附录C效率/D任务扩展第12—13页）

**日期：** 正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.acl-long.1542.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.acl-long.1542/)

## [2026-07 · 发表] ContrastKV

ContrastKV: Robust KV Cache Eviction via Contrastive Signal Fusion for Multi-Query Generalization

**作者：** Xingchi Chen；Peiyuan Zong；Ziqiang Gao；Qing Li；Yong Jiang；Fa Zhu；Hui Li

**出处：** ACL 2026 · Main · [Paper](https://aclanthology.org/2026.acl-long.417/) · [PDF](https://aclanthology.org/2026.acl-long.417.pdf)

**方法重点：** 用知识库重构与随机噪声两个代理查询的注意力差异，构造可复用的query-agnostic缓存。

**方法与机制：** 正查询重构全KB、负查询均匀词表噪声，按查询组max聚合；头内分位门控同时高记1、同时低记0，其余沿positive，再做层级boost与全局筛选。negative不是真正语义补集，也不是训练contrastive loss。

**训练与辅助成本：** 免参数训练；要先完整KB预填充、正重构和负信号计算，适合多次查询摊销。SCBench11集，3集调参、8集主测，三种7/8/14B模型；Llama超125K输入受限。

**实验协议与预算：** 正式主表分别列绝对原始任务指标和相对Full归一均值，不能混淆。双代理可并行并不抵消总FLOPs；完整重构长度约输入n，未提供固定查询次数的端到端摊销break-even。

**结果与负例：** Qwen7B 20%预算保91.68%归一相对分数，非91.68%绝对准确率；RetrPrefixSuffix Full51.4→27.2。50%平均96.68低于KVzip97.08，非所有预算占优。；表4 decode110.81→55.28ms/token，KV7.8→1.5GB；后者是缓存，未包含模型权重/全部GPU显存。

**适用边界：** 完整prefill OOM问题仍存在；query-agnostic是部署复用条件，不保证任意未来query充分。两类高分交集可能为空，分位门控不能直接证明每个head最少保护额度或全查询覆盖。小预算检索损失大，高预算不总赢；H2O来源5%经验比例不是普遍必要下界。未确认作者独立实现入口。

**正文版本：** ACL 2026 · Main official PDF（ACL正式PDF §3—5、表1—4/图3—4/Limitations，第3—9页）

**日期：** 正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.acl-long.417.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.acl-long.417/)

## [2026-07 · 发表] MaskKV

Mask Tokens as Prophet: Fine-Grained Cache Eviction for Efficient dLLM Inference

**作者：** Jianuo Huang；Yaojie Zhang；Yicun Yang；Benhao Huang；Linfeng Zhang

**出处：** ACL 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-acl.170/) · [PDF](https://aclanthology.org/2026.findings-acl.170.pdf)

**方法重点：** 为扩散语言模型用mask查询选择prompt缓存，并联合层预算、头预算与系统缓存优化。

**方法与机制：** mask→prompt注意力评分；离线按层input/output余弦差分组分配，在线按各头prompt注意力占比微调。prompt/response缓存周期刷新并处理drift，是dLLM近似缓存，不能当AR精确缓存直接套用。

**训练与辅助成本：** LLaDA8B/Dream7B，14个LongBench任务；层profile用六任务各10条共60条，约12s/A100，在线头分配约1.3%延时。无参数训练不等无校准/完全零成本。

**实验协议与预算：** dLLMCache与无缓存精度分列，扩散步数/刷新周期、离线及在线版本分开。首轮完整forward、系统实现和跨时近似共同影响收益，不能把与未优化baseline的最高倍数当纯token剪枝效果。

**结果与负例：** 256预算保LLaDA约94.33%、Dream98.66%的dLLMCache基线平均分；LLaDA cached38.61本已低于无cache39.14，不是相对原始无缓存完全无损。128档GovReport29.75→13.60，均值掩盖摘要退化。；表5缓存系统峰内存68.13→mask-only投影53.74→排除prompt hidden38.12→在线38.12→离线23.42GB。65%整体下降包含系统修正；从已修正38.12到23.42约38.6%，不能全归功淘汰器。

**适用边界：** 附录算法3打印为Softmax(Qmask Kprompt^T)，仅prompt归一后每行和1，各头prompt总量相同，会退化为均匀head预算；主式6若全K归一后再取prompt则可非均匀。是伪代码与方法定义不一致，尚无作者实现证明实际程序有此错误。周期缓存近似可能累积drift，离线层分配依模型与校准分布。budget floor只给向下取整结果，不自动保证精确使用总额；不把掩码头重要性当因果必要性。

**正文版本：** ACL 2026 · Findings official PDF（Official proceedings method, experiments and appendices; algorithm normalization comparison）

**日期：** 正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-acl.170.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-acl.170/)

## [2026-07 · 发表] SAT

SAT: Balancing Reasoning Accuracy and Efficiency with Stepwise Adaptive Thinking

**作者：** Weiyang Huang；Xuefeng Bai；Kehai Chen；Xinyang Chen；Yibin Chen；Weili Guan；Min Zhang

**出处：** ACL 2026 · Main · [Paper](https://aclanthology.org/2026.acl-long.2009/) · [PDF](https://aclanthology.org/2026.acl-long.2009.pdf) · [Code](https://github.com/byxw13/SAT_Code)

**方法重点：** 以小型Pilot预测当前步骤的正确性代理，驱动NORMAL/FAST/SLOW/SKIP状态机控制推理详略。

**方法与机制：** 冻结30M GTE-small语义encoder，加不确定性特征和约.15M GRU/MLP，蒸馏7B PRM；newline步骤反馈、history/hysteresis控制标签注入。SKIP在持续困难时软结束，并非判断题目已正确解决。

**训练与辅助成本：** 训练Pilot使用DeepSeek7B/PRM800K轨迹与Skywork7B标签；&lt;5min仅小头训练，不能覆盖轨迹生成/teacher全部成本。基础LM主实验不更新参数，额外warm-up SFT为单列变体。H2096GB，主温度.6/top_p.95、16K上限。

**实验协议与预算：** 附录F.6 Qwen32B跨五集TPS接近，证明在该栈小Pilot开销低；并非通用异步完全隐藏证明。reflection/branching cue窗口归因W1/W2是词汇标记统计，正差记账不等因果中介分解。

**结果与负例：** 作者平均少25.1%token、准确+1.5pp，但Qwen14B AIME24 73.3→71.1、QwQ AIME25 63.3→58.9有损。；Qwen14B MATH500图9：96.2→96.6，TPS30.14→29.98，时间.63×表示少37%时间、约1.59×速度；7B Pilot变体显存1.49×/TPS.67×，轻量Pilot不能泛化到任意大评估器。

**适用边界：** step correctness分数是被监督代理，不等固有问题难度；阈值与newline分段受模型、语言和instruction following影响，标签不提供严格token上限。失败题节省少，AIME25失败10/12仍撞上限；warm-up SFT GPQA54.5→44.9也有负迁移。

**正文版本：** ACL 2026 · Main official PDF（ACL正式PDF §3—5第3—9页；附录F.4—F.7第18—19页）

**日期：** 正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.acl-long.2009.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.acl-long.2009/)

## [2026-07 · 发表] Interlat

Enabling Agents to Communicate Entirely in Latent Space

**作者：** Zhuoyun Du；Runze Wang；Huiyu Bai；Zouying Cao；Xiaoyong Zhu；Yu Cheng；Bo Zheng；Wei Chen；Haochao Ying

**出处：** ACL 2026 · Main · [Paper](https://aclanthology.org/2026.acl-long.1248/) · [PDF](https://aclanthology.org/2026.acl-long.1248.pdf) · [Code](https://github.com/XiaoDu-flying/Interlat)

**方法重点：** 训练代理用连续hidden-state消息通信，再让发送模型直接生成固定短latent序列，减少通信生成步骤。

**方法与机制：** 接收端adapter为self-attention+projector，以任务CE、matched/mismatched分布分离、text-plan KL/cos及token→latent课程训练；压缩阶段冻结actor，训练sender自回归hidden反馈，任务CE+不确定性加权agreement+全局方向对齐。是可训练表示压缩，不是单纯换agent数量。

**训练与辅助成本：** Qwen2.5 0.5B/7B与Llama3.1-8B开放内部状态，ALFWorld20步与MATH，三run/5%validation；actor和压缩sender分阶段训练，KL teacher三路径/完整计划有离线开销。黑盒API不可直接传hidden。

**实验协议与预算：** 表3time明确定义消息生成过程的端到端延时，不含整个ALFWorld交互、环境工具或所有actor行动。8latent是向量位置数量，BF16×hidden dimension的传输字节不能按8个token ID等价计；24×不是系统总时同倍下降。

**结果与负例：** 表3 Qwen Full seen70.48/unseen65.42、消息9.19s；未训8latent64.00/57.46、.39s约24×，训练8latent66.43/60.45、.20s，不能用Full精度配最短时延宣称无损。；表2 MATH整体CoT38.35优于Interlat36.88，Level5反为15.05→15.80；三agent同拓扑latent树62.85/60.77对text61.19/56.75，是特定受控实验，不是任意团队规模保证。

**适用边界：** 几何cos与输出entropy/Top-k分布支持表征分析，不证明同时执行多个独立推理分支；方向一致不保证全部事实保真。附录B权重全0时Lpref分母处理未完整给出。发送/接收适配、内部状态与模型训练成本限制即插即用；跨家族实验也是训练过的actor，不是零样本任意模型互通。论文规模与任务范围有限，未覆盖通用真实tool多轮。

**正文版本：** ACL 2026 · Main official PDF（ACL正式PDF §3—5/Limitations第2—10页；附录B损失/基线第13—14页；消息生成计时与整体系统作用域单独核对）

**日期：** 正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.acl-long.1248.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.acl-long.1248/)

## [2026-07 · 发表] STACK

Think Less, Know More: State-Aware Reasoning Compression with Knowledge Guidance for Efficient Reasoning

**作者：** Yi Sui；Chaozhuo Li；Dawei Song

**出处：** ACL 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-acl.1128/) · [PDF](https://aclanthology.org/2026.findings-acl.1128.pdf)

**方法重点：** 以步骤熵选择知识引导或自提示压缩，构造在线长短训练对并用动态margin DPO学习简短推理。

**方法与机制：** 窗口熵检测hesitation，触发Bing top5检索；原模型与有证据且要求简洁的模型做log概率对比，以相对熵下降门控抑制部分token。长于2000且高自信时自提示摘要；相邻步骤强制试答分布KL小则停止，长短链正确性和压缩比形成MDPO margin。

**训练与辅助成本：** DeepScaleR40K；GPT-4o产生知识引导短链，5000冷启动样本80%任务/20%通用；4A10080GB。在线控制用于训练对构造，正式测试是否保留全部搜索/双前向控制及计时边界未完全交代，不能称整条链无辅助成本。

**实验协议与预算：** 质量为数学/GPQA答案准确，TE=Acc/Len×100；长度百分比为跨任务聚合而非每题token加权总账。附录m5检索6.3/8.4次与另一图示约3次来源设置不同，未强行合成单一全系统开销。

**结果与负例：** 表1 DS1.5B GSM83.2/2247token→87.4/684，三数学集作者平均准确+4.8pp、长度-59.9%、latency16.14→7.23s；7B平均+2.7pp、长度-54.5%，分别读不拼接。；7B AIME STACK57.4%/7274token；MuTIS54.7/6548更短；GPQA STACK52.7/4573与MuTIS50.9/4378，TE1.15反低1.16。并非每项成本指标最佳。

**适用边界：** 低熵检索结果也可能自信地错误，entropy reduction不是真实证据可信度证明；50%无关混入与top1替换仅有限扰动控制。相邻答案分布稳定不保证正确，τ .03→.10准确82.2→78.9。额外teacher、搜索、双分布前向和试答不能因输出变短而免计。margin为零退化DPO不证明全程无质量损失；一致性早停AIME57.5略高57.4，作者“始终最佳”只限聚合。

**正文版本：** ACL 2026 · Findings official PDF（ACL Findings正式PDF §3—4第3—9页/Limitations第10页；附录A—C第12—14页）

**日期：** 正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-acl.1128.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-acl.1128/)

## [2026-07 · 发表] LC-R1

Optimizing Length Compression in Large Reasoning Models

**作者：** Zhengxiang Cheng；Dongping Chen；Mingyang Fu；Tianyi Zhou

**出处：** ACL 2026 · Main · [Paper](https://aclanthology.org/2026.acl-long.146/) · [PDF](https://aclanthology.org/2026.acl-long.146.pdf)

**方法重点：** 借真值定位首次正确答案前缀，删去后续检查，再对压缩轨迹与结束think token施加GRPO奖励。

**方法与机制：** 长链o经f变成首个正确答案前缀R′+原最终答A；正确组归一长度奖励，全token组聚合优势，在&lt;/think&gt;另给删除冗余比例bonus或过早停止惩罚。Extractor只用于训练与VT诊断，非部署时知道正确答案再停。

**训练与辅助成本：** LC-Extractor是Qwen2.5-3B微调模型而非规则parser，Gemini2.5Flash标5000MATH样本再蒸馏；作者500人工检查494正确。LC-R1 2500 AIME/MATH混合，4A80080GB、TRL；基线数据量、epoch与长度cap不完全相同。

**实验协议与预算：** 多数任务8次采样平均Pass@1，AIME25 N64，T.7/top_p.95/max16384；表2又标LCB pass@10，与统一N8叙述不一致。无实际部署wallclock/费用；附录C.5 loss token总量29M仅代理，未包含完整rollout/teacher/extractor，虽报extractor约15%训练时间。

**结果与负例：** 表2 7B GSM91.6→88.1、1842→450token；总体作者平均相对准确-1.84%、长度-46.32%。1.5B相对准确-2.14%、长度-51.86%，不是各掉约2个百分点。；三seed表7 7B相对准确-2.8±.9%、长度-50.7±.8%；1.5B -2.8±1.8%/-51.8±1.2%。VT97%以上不等必要步骤完整，首次出现对答案也可能只是猜中。

**适用边界：** 对编辑后f(o)计算πold(f(o))不等原始采样经过f后的pushforward概率，不能直接继承标准on-policy GRPO无偏保证；这是目标/采样定义边界，未核实现，不称算法已无效。附录训练用1500与主文2500、SFT10K与5K、表4默认点与主表数值不同，保留设置不一致；AIME附录误写医学会议名称，不据此改数学benchmark身份。作者3B标注准确只覆盖抽样，不验证全域推理充分性。

**正文版本：** ACL 2026 · Main official PDF（ACL正式PDF §2—4第3—8页；附录B/C.3—C.7第13—17页，含人审/训练成本/多seed）

**日期：** 正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.acl-long.146.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.acl-long.146/)

## [2026-07 · 发表] UCoT

Can Reasoning Path still be Effective as Input? Bridging Post-Reasoning to Chain-of-Thought Compression

**作者：** Chengzhengxu Li；Xiaoming Liu；Zhaohan Zhang；Shengchao Liu；Guoxin Ma；Yu Lan；Cong Wang；Chao Shen

**出处：** ACL 2026 · Main · [Paper](https://aclanthology.org/2026.acl-long.1810/) · [PDF](https://aclanthology.org/2026.acl-long.1810.pdf) · [Code](https://github.com/czx-li/UCoT)

**方法重点：** 让1.5B模型由问题一次前向预测soft CoT，再训练7/8B回答器利用该前缀生成较短推理。

**方法与机制：** 压缩器输入只有Q+占位符，从hidden取M16/32/64个soft位置，离线用teacher CoT重构监督；不是线上先生成完整CoT再编码。两层MLP投影、executor LoRA；截短残余训练CoT后，以最后hidden MAE与gold答案NLL差平方的乘积为目标。

**训练与辅助成本：** compressor LoRA r8、executor r16，两阶段各3epoch，Qwen1.5B+Qwen7B/Llama8B；单A100、5seed主实验T.2，扩展GPQA/HumanEval T.8。训练两模型和projector，不能当冻结黑盒直接增加几个token。

**实验协议与预算：** 主表报告端到端latency，包含压缩器的详细计时同步/模型切换分解不足；输出token与soft前缀位置、两个模型显存应分列。ActRatio和指定ratio是不同量，例244.88/298.63约.82而表记.85，未解释分母不强行重算为同定义。

**结果与负例：** 表1 Qwen GSM .5目标：92.17→86.55，298.63→140.36输出token，3.83→1.86s；比TokenSkip83.47高3.08pp，却比Full低5.62pp。MATH61.6→53.7亦有损。；长链表3 Qwen3 HumanEval .9：UCoT48.33低TokenSkip48.75；.5时46.55高42.52但较Full51.83低。强预算优于baseline不等所有预算无损或最好。

**适用边界：** Le=Lsem×R有任一因子为0即可为0，不保证两目标各自最优；与teacher NLL相同也不代表gold概率足够高，last-hidden相似不证明全推导语义相同。论文未给这种严格保证。方法与强制Truncation基线的输出协议不同：后者可能直接截断未完成答案，不能把其低分全归必要步骤缺失。未执行或认证实现。

**正文版本：** ACL 2026 · Main official PDF（ACL正式PDF §3—5第3—8页；附录A.4—A.6第14—15页（训练/解码/算法））

**日期：** 正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.acl-long.1810.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.acl-long.1810/)

## [2026-07 · 发表] LaT

Look and Think: Efficient Multimodal Reasoning via Modality-Decoupled Compression

**作者：** Xidi Cai；Junhao Zheng；Jingye Li；Boyuan Li；Shaowei Zhang；Qianli Ma

**出处：** ACL 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-acl.1241/) · [PDF](https://aclanthology.org/2026.findings-acl.1241.pdf)

**方法重点：** 训练模型声明looking或thinking步骤，思考时暂移视觉KV，并压缩旧步骤、保留最近互补模态的细节。

**方法与机制：** 新增Prefix/StepType/Compression/Continual片段默认2/4/4/1位置；预测片段首token后插整段。训练attention mask模拟视觉移出/重引入和旧步丢弃，推理删KV；最近相反类型步骤保原文，其余压成hidden。

**训练与辅助成本：** GPT5mini依据图/题/gold生成7861 M3CoT样本，OCR模型先提取文字，费用12.33美元是数据生成段。Qwen3VL2B Instruct/Thinking全流程SFT，4epoch/BF16；10checkpoint在独立validation选，测试单RTX3090/greedy4096。

**实验协议与预算：** Ctx Len是每次forward上下文长度求和，不是峰值窗口、输出token数或总显存。静态保留率.43/.45也非完整累积context比；默认多位置特殊片段计入生成/前向。训练金答案只用于teacher rationale，部署不需要gold。

**结果与负例：** Instruct SFT .76/170K累积context/2.93s→LaT .74/66K/2.46s；Thinking .77/197K/3.19→.77/67K/2.62。前者省约16%时间而非61%同幅。；OOD MMMU .54/355K/5.33→.55/208K/5.11，只约4%时间下降；MathVista .61→.60、3.92对4.56s。精度保持是近似且任务不同。

**适用边界：** 把保留不足一半context推成attention成本四分之一并非通用：AR decode访问已有KV主要随当步长度线性，且累积长度之比不能直接平方。需核实prefill、reintroduction和非attention计算。thinking文本/hidden可已带视觉信息，移除视觉KV不等彻底无视觉。最近互补步保护是结构启发式，不能保证更早细节完整；GPT错误来源标注非因果归因，且仅两2B骨干未证通用迁移。

**正文版本：** ACL 2026 · Findings official PDF（ACL Findings正式PDF §3—4第3—8页；附录B.2/B.3第13页，数据与训练/评测设置）

**日期：** 正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-acl.1241.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-acl.1241/)

## [2026-07 · 发表] Post-think Targets

When Internalization Fails: Finding Better Targets for Reasoning Compression

**作者：** Mourad Heddaya；Manley Roberts；Rohan Wadhawan；Chenhao Tan

**出处：** ACL 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-acl.734/) · [PDF](https://aclanthology.org/2026.findings-acl.734.pdf)

**方法重点：** 比较截断、分阶段内化和短目标蒸馏，发现压短think可能只把计算迁到post-think。

**方法与机制：** 同题R1/QwQ teacher，Qwen2.5-7B base LoRA先全链再训练短目标；ICoT式前缀/段落删除/迭代摘要逐渐到无思考，另比较post-think、官方解答和generic摘要。评测明确合计&lt;/think&gt;后生成。

**训练与辅助成本：** NuminaMath1.5同10000题分8000/1000/1000，teacher完整轨迹先生成，短目标阶段carry LoRA但reset optimizer。T.3/max10000；仅一个有效student骨干，多teacher不等多student通用性。

**实验协议与预算：** token是每题所有解码的中位数，非均值总费用，未给真实wallclock/峰内存。首次k截断的额外post-think补偿是受控观察，训练保留率、think长度、最终总长分列。

**结果与负例：** 表2 R1全链29.2%、中位6974总token；post-think18.5%/511，少很多但仍掉10.7pp。QwQ29.3/9131→18.3/541；不是保持Full能力。；R1 Summary1 18.7%/664、Summary2 14.5/477；post-think处于较好frontier，不能称每个精确长度都最优。无思考8.1%、课程多为7.1—10.2%；COCONUT适配4.2%，只8latent极强压缩。

**适用边界：** 附录D明确段级删减+8latent可能不保留COCONUT原性质，失败只否定该直接适配，不能推出长链latent推理不可能。post-think由teacher已知答案自然写出，generic摘要/人写解法的分布与长度不同；连接词“therefore”频率是关联，未证保留该词就能恢复推理。困难题两者仍弱，没有统一样本精度等效证明。

**正文版本：** ACL 2026 · Findings official PDF（ACL Findings正式PDF §3—5第3—8页；附录C/D第11—12页，含课程设置和COCONUT适配边界）

**日期：** 正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-acl.734.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-acl.734/)

## [2026-07 · 发表] Memory Utilization RL

Bridging the Memorization-Utilization Gap: Near-Lossless Context Compression via Reinforcement Learning

**作者：** Yujan Ting；Xu Tang；Terrence Chen；Weijing Huang

**出处：** ACL 2026 · Main · [Paper](https://aclanthology.org/2026.acl-long.682/) · [PDF](https://aclanthology.org/2026.acl-long.682.pdf)

**方法重点：** 把独立16token块平均池化成记忆向量，经过预训练、SFT和答案奖励RL训练其实际可用性。

**方法与机制：** 共享LLM encoder/decoder加线性投影，每向量另包两个boundary位置，16×仅原token/向量，decoder实际序列缩约5.3×。前期重构/续写/摘要/QA混训及bridge；RL预生成SFT encoder记忆，仅更新decoder，学习按需引用与展开。

**训练与辅助成本：** CPT约1.02M样本、SFT144K/RL60K；FQLoRA部分全参，7B/32B共428/1208 H100 GPUh，RL16/8rollout，32/72B judge。不是只添加池化层或免费免训练编码。

**实验协议与预算：** 八QA集每1000含答案context，是压缩可用性而非检索召回全链路；LongBenchv2仅254题&lt;100K，37.6对Full38.2。均值20runs/3warmup，H100单卡7B/4卡32B、FP16/FA2；不能把16×直接当TTFT或GPU总内存16×。

**结果与负例：** 表3 7B ID83.07→82.10保98.8%，但OOD71.94→67.00仅93.1%；SQuAD92.3→79.8。32B ID87.90→86.20、OOD76.88→75.80，均值near-lossless不等逐任务等效。；附录J 120K预计算记忆后7B TTFT11241→842ms(13.3×)、峰37.5→18.9GB；32B39900→3497ms(11.4×)。编码/首次构建未计入该TTFT；32B平均输出168.54→189.75反增约12.6%。

**适用边界：** 高ROUGE重构不是逐事实精确可逆；n-gram多区引用支持隐式展开行为，未受控消融证明展开是性能提升唯一因果。相同架构/家族对照仍没有完全同额训练的uncompressed RL控制。PISCO/OSCAR不同骨干/既有训练域、maxcontext与OOM限制分开；Llama同家族补充有帮助但训练方式仍不同。独立块编码忽略跨块attention，多查询摊销与encoder成本尚需全账。

**正文版本：** ACL 2026 · Main official PDF（ACL正式PDF §3—6第3—9页；附录D—K第15—17页，含同家族控制、生成长度、TTFT/内存与训练成本）

**日期：** 正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.acl-long.682.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.acl-long.682/)

## [2026-07 · 发表] RepoDistill

RepoDistill: Distilling Repository Knowledge through Compression-Aware Budget Allocation and Policy Optimization

**作者：** Xin Yin；Zixiang Ding；Yiang Zhang；Qiang Wang；Rui Wang；Chao Ni；Zhe Cui

**出处：** ACL 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-acl.217/) · [PDF](https://aclanthology.org/2026.findings-acl.217.pdf)

**方法重点：** 先GraphRAG定位代码依赖，再多轮分配各函数保留比例、用PPL/MMR选块压缩给回答模型。

**方法与机制：** tree-sitter节点/CONTAIN/INVOKE，0.6B embedding选锚点、1-hop/最短路径；CAPO每10K块输出各函数0/25/50/75/100%与≤200word记忆。0.5B Coder PPL分段和query PPL差代理MMR选块，非真实互信息/全局knapsack最优。

**训练与辅助成本：** Qwen3Max每例10轨迹、两软件工程annotators选优κ.78，SFT5epoch/GRPO2epoch，32A100环境；12项目按8/2/2划分，无额外跨仓库泄漏主张。4B学预算，闭源可自行多调用或用4B预处理。

**实验协议与预算：** SWE-QA双judge×5次/五0—10分维度和，不是准确率百分比；CoderEval Pass@1/5/10，LongCodeU EM/Recall/BLEU分列。Direct无检索context，较它提升同时包含检索、训练和压缩，不当纯压缩因果效应；fixed LongCodeU另作补充。

**结果与负例：** Qwen4B SWE-QA五judge维度之和28.25→35.19，对GRACE31.53提升3.66；Python Pass@10 32.1→42.6是+10.5pp而非相对+10.5%。；200K检索上下文压成SWE67.4K/Code74.5K，约省66%/63%；只描述最终reader输入，未量全部多轮allocator、0.5B PPL调用和图检索wallclock/费用。

**适用边界：** 每函数离散ratio不是全局token硬cap，greedy MMR不保证代码依赖/语法完整。全账可能先完整扫描200K多次，闭源输入省66%不能直接当整个系统省66%或更快。测试只有两SWE项目，训练标签和最终judge仍有偏差；“No Training”指不更新参数而非没辅助调用。正式PDF作者匿名入口RepoDistill-6CE3与网页12B0不同，按对应版本记录，未冒称已取得源码。

**正文版本：** ACL 2026 · Findings official PDF（ACL Findings正式PDF §2—4第3—8页；附录A.1第13—14页，human-in-loop、提示/数据/对照）

**日期：** 正式发表月 2026-07

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-acl.217.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-acl.217/)

## [2026-07 · 公开记录] KV compression risk

The risk of KV cache compression

**作者：** Lukas Haverbeck；Carmen Amo Alonso；Andres Felipe Posada-Moreno；Sebastian Trimpe；Marco Pavone

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2607.01520v2) · [PDF](https://arxiv.org/pdf/2607.01520v2) · [Code](https://github.com/lukashaverbeck/kv-risk)

**方法重点：** 把KV压缩写成单头attention的稀疏加权近似，区分已知未来query分布与完全未知时的minimax风险。

**方法与机制：** response profile同时记录softmax分子及归一化项的扰动，以协方差谱描述可压缩性。因果prefill用并行prefix scan，decode用merge-reduce；设计无偏、控制采样方差并保护特征的局部reducer，未来分布仅以近似特征Phi提供信息。

**训练与辅助成本：** 理论不训练原LLM；实用聚类需Nyström近似主特征空间。版本为v2的问题设定、定理陈述、算法和实验，不声称逐行证明复核。下界需有界value、足够key/query半径及维度等Assumption4.1，不是所有现实缓存的逐例不可能性。

**实验协议与预算：** 单H100约95,830MiB，YaRN131K，greedy且关闭CoT；超上下文按官方规则截中部，原任务128K—2M words不等于全部输入被完整处理。运行约100GPU时含失败。

**结果与负例：** 表1 Qwen3-32B int4、LongBench-v2 long：Full37.04±4.65%，聚类d128同为37.04±4.65%；random34.26±4.57%。单seed且SE重叠，不证明统计等效或聚类显著优于随机。；Full的prefill/decode可见预算均130944，本文方案均6152；传统对照prefill仍130944、decode6152。§5理论attention至多2K，实测加最近块/8sink后为3K+8，K2048。

**适用边界：** 风险是单头attention输出MSE，不等同最终答案错误率或完整多层模型保证；query-aware指知道分布，并非免费知道每个未来问题。最坏情形中随机采样的阶最优与特定任务上不能改善是两种论断；经验收益可来自分布结构。实际聚类初始measure取uniform以改善数值稳定性，而理论softmax等价measure含key范数权重；不能默认实用实现逐条件满足全部定理。未报端到端墙钟加速。

**正文版本：** arXiv2607.01520v2（§3；§4定理/假设陈述（证明未独立核验）；§5—6表1；附录D）

**日期：** 公开记录 2026-07-01

**结果版本入口：** [Body](https://arxiv.org/html/2607.01520v2)

## [2026-07 · 公开记录] Activation Aggregation

Prompt Compression via Activation Aggregation

**作者：** Thibaud Ardoin；Semira Einsele；Evis Bregu；Gerhard Wunder

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2607.08399) · [PDF](https://arxiv.org/pdf/2607.08399v1)

**方法重点：** 把短指令的中层激活加权为单个向量，注入早层残差流，检验任务信息的可压缩性。

**方法与机制：** 读取完整prompt中间层隐状态H；W-MLP逐token输出标量权重并加权求和，或小Transformer经CLS输出单patch。将向量替换早层placeholder残差，继续前向；压缩阶段需先跑原prompt部分网络。

**训练与辅助成本：** 冻结原LLM、以目标输出交叉熵训练压缩网络；Llama3.1-8B默认抽取12层/注入2层，附测Ministral8B、Qwen3.5-4B、Llama3.2-1B，RTXA5500。八个toy task训练、三类OOD；附录E五epochs。

**实验协议与预算：** Toy任务精确匹配，ARC-Easy多选题；模型相关抽取/注入层经过网格选择。对同一system prompt复用的经济性只是应用设想，未提供完整秒数或API费用实验。

**结果与负例：** 表2 Toy Task测试：Full86.92%，W-MLP85.35%，TC70.63%；OOD为94.95%、63.01%、43.89%。近2个百分点只限域内，不能代表跨任务泛化。；§3.3 ARC-Easy压缩问题但保留选项：Llama3.1-8B的W-MLP训练93%/测试77%，TC87%/48%；这是短问题可恢复性，不是长文任意压成单token的证据。

**适用边界：** 要求白盒激活访问，不能直接用于关闭内部接口的商业API。原文至少经过部分层，压缩不是零成本；需区分一次性问题压缩与重复prompt摊销。长上下文、复杂推理和高信息密度未建立；方法/附录中TC隐藏维度写法有差异，不据此声称精确复现配置。

**正文版本：** arXiv 2607.08399v1（§2—5，表1—3、图4—6；Limitations；附录E）

**日期：** 公开记录 2026-07-09

**结果版本入口：** [Body](https://arxiv.org/html/2607.08399v1)

## [2026-07 · 公开记录] IterCOMP

IterCOMP: Reasoning-aware Adaptive Prompt Compression for Multi-hop Question Answering

**作者：** JungMin Yun；YoungBin Kim

**出处：** ACL 2026 · Main · [Paper](https://aclanthology.org/2026.acl-long.1559/) · [PDF](https://arxiv.org/pdf/2608.13588v1)

**方法重点：** 以混合句子检索和逐轮可回答性检查，按推理需求累积多跳证据并自适应停止。

**方法与机制：** 冻结bge-m3，dense/lexical按λ0.6融合后做全局百分位过滤；LLM判断证据是否充分，不足则生成后续检索query，最多五轮，累计保留的句子供最终回答。

**训练与辅助成本：** Llama3-8B读取；MuSiQue仅answerable子集，HotpotQA和2Wiki；MuSiQue百分位90、另两集85。阈值/预算参考开发集及oracle分析，不能作为未见分布的免费最优预算。

**实验协议与预算：** 多跳QA，最多五次过滤/判断，答案评分EM/F1。最终保留长度与全流程累计模型输入/输出分开；oracle evidence为上界分析而非可部署免费真值。

**结果与负例：** 表3 MuSiQue：Raw EM9.69/F1 19.92，IterCOMP16.67/27.36，最终reader输入保留率0.14；Hotpot31.60/43.63→37.65/51.78，保留率0.19。；表4 MuSiQue：2-hop F1 30.19/平均1.98轮/228token；4-hop F1 20.72/3.08轮/403token，难题仍更昂贵且更弱。；表6 API成本下降75.5%—79.4%、速度1.13—2.01×只计最终QA读取，明确未纳入控制器及压缩调用，不能叫全流程节省。

**适用边界：** 错误后续query、误判充分及早停会传播损失；控制器额外调用可能抵消最终reader节约。arXiv标识2608.13588与记录的首次日期2026-07-12月份不一致；日期沿用一手metadata/history并保留此来源异常，未自行改成8月。

**正文版本：** arXiv 2608.13588v1（§4—5，表3—6；Limitations；附录B）

**日期：** 公开记录 2026-07-12

**结果版本入口：** [Body](https://arxiv.org/html/2608.13588v1)

**发表来源：** [Venue](https://aclanthology.org/2026.acl-long.1559/)

## [2026-07 · 首挂] HiKV

HiKV: Hierarchical Importance-Aware KV Cache With Hardware Acceleration for LLM Decoding

**作者：** Chao Fang；Jun Yin；Man Shi；Marian Verhelst

**出处：** IEEE TCSI 2026 · Journal · [Paper](https://doi.org/10.1109/TCSI.2026.3716602) · [PDF](https://arxiv.org/pdf/2607.22389v1)

**方法重点：** 以token级保留和元素级读取两层重要性压缩，协同设计可重构排序器减少外存流量。

**方法与机制：** Stage I近期/重要双bank，近期累计、重要项在轮次边界刷新并用minheap更新；Stage II按query选择K通道、按attention在每chunk选择V行。RIS复用局部排序与堆操作，缓存保存、实际访问比例及元素选择分别计。

**训练与辅助成本：** 无需参数训练，但按任务离线标定rI/rII满足&lt;1%质量损失；FP16、batch1、prefill4096，四个0.5B—8B模型、LongBench十项子集。Verilog/Cadence16nm300MHz后布局估计，结合DRAMSim3/LLMViewer模拟，不是流片实测。

**实验协议与预算：** 任务敏感度允许的组合预算不同，如Mistral/TREC：H2O4×与HiKV8×在&lt;1%损失条件比较；不是固定8×对全部任务都无损。跨工艺比较用DeepScaleTool归一到16nm。正式状态由IEEE页面、Crossref出版元数据交叉确认，作者稿模板“2015”不作发表年。

**结果与负例：** Fig17—18匹配512FP16MAC/2MBSRAM平台下，外存流量几何均值13.94%、解码速度几何均值5.70×、最高7.95×；不当作A100真实整应用速度。；Fig19模型内能耗估计降低80%—90%，基线&gt;96%来自DRAM；区域/功耗与设备条件明确。表1总面积2.059mm²、135.4mW，重要性组件占总面积8.64%，不是相对一个基线额外面积8.64%。

**适用边界：** rI×rII更接近访问预算组合，不能直接把V行/K通道访问稀疏等同所有KV常驻字节同幅下降；在线排序、细粒度访存和元数据有成本。模拟系统速度、后布局硬件功耗和算法任务分数来源不同，不能替代GPU服务端完整请求实测；&lt;1%标定依赖所选任务。

**正文版本：** arXiv 2607.22389v1作者稿（作者稿v1 PDF §III—V、表I—II、图17—19；硬件评估设置与§V.D；IEEE/Crossref仅用于发表核准）

**日期：** 预印本首挂 2026-07-24；正式发表月 2026-07

**结果版本入口：** [Body](https://arxiv.org/pdf/2607.22389v1)

**发表来源：** [Venue](https://ieeexplore.ieee.org/document/11630672)

## [2026-08 · 首挂] CompressAgent

Control Under Compression: Reliability Frontiers for Tool-Using Agents

**作者：** Yinghan Hou；Zongyou Yang

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2608.01056) · [PDF](https://arxiv.org/pdf/2608.01056v1)

**方法重点：** 压缩静态Agent控制说明而保持工具执行环境不变，以最终环境状态测协议与约束是否仍可执行。

**方法与机制：** 九ACC分工具/参数/策略/计划/输出/恢复义务；截断MT、通用重写GLR、分节SBC及依赖闭包OAC。OAC用自动规则义务权重greedy、LLM渲染、最多两次repair再确定性回退；硬闭包长度Bmin只判断放不放得下。

**训练与辅助成本：** 不改agent参数；GLR/OAC渲染用冻结Gemma4-12B，gold义务和测试任务不参与压缩修复。九ACC×25测试=225，45开发，三固定Qwen API；15,525 logical runs，LLMLingua子集只两endpoint。

**实验协议与预算：** 675 Full共享，主13,500、LLMLingua1350；基础设施重试物理记录纳入费用，格式/环境失败与OAC BestEffort纳入无条件成功率。hierarchical bootstrap按ACC再task，独立顶层单位只有9，不把15525当独立情境。

**结果与负例：** 表II Full93.8%、GLR保75%为92.7%，输入9079.4→7120.8/run，固定标准价估计CNY0.01657→0.01339；active latency中位4.21→5.03秒，不是更快。；35%保留SBC47.0%、OAC39.0%、GLR19.9%；OAC−GLR+19.11pp的ACC级95%CI\[-0.59,40.59\]、Holm p.1563，不证普遍优越。25%对照p.3906同样不显著。

**适用边界：** WORR由OAC自己优化，只是内部探索相关r.669，不作跨方法语义保真或因果证明。Bmin可行不保证抽取完整、执行成功或安全。全为英文静态ACC和模拟工具，无真实邮件/文件动作；不同固定endpoint差异不是纯参数scale。LLMLingua GPT2特定配置解析失败不推所有LLMLingua2或新版都失败。

**正文版本：** arXiv 2608.01056v1（arXiv v1 PDF §III—VI、表I—III/图2—5；确认性与探索性区分、资源/重试规则）

**日期：** 预印本首挂 2026-08-02

**结果版本入口：** [Body](https://arxiv.org/pdf/2608.01056v1)

## [2026-08 · 公开记录] VIG

VIG: Visual Information Gain as a Reward Signal for Multimodal Chain-of-Thought Compression

**作者：** Wen Luo；Xiaohan Yi；Xiaotao Huang；Liqun Huang

**出处：** EMNLP 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-emnlp.219/) · [PDF](https://aclanthology.org/2026.findings-emnlp.219.pdf) · [Code](https://github.com/chaser682/vig)

**方法重点：** 把有图/去图两次前向的预测熵差作为GRPO奖励，压缩多模态输出推理而非视觉输入token。

**方法与机制：** 同一轨迹在相同policy下做有图和移除视觉span的text-only前向，计算think块逐token熵差，均值裁至\[-1,1\]后结合format/答案奖励；不直接施加输出长度罚，额外前向仅在训练。

**训练与辅助成本：** Qwen3-VL-Thinking2B/4B/8B，2948条MMStar/MathVista/LogicVista，直接GRPO无SFT warmup；8×H20，500steps。静态图像与相同架构族为主要证据。

**实验协议与预算：** greedy/T0，每checkpoint一次解码，paired-bootstrap按item估区间，不含训练seed方差。六主任务与R1-Onevision/OCR/RealWorldQA分开。附录C区分population互信息与实测可为负的plug-in熵差；保留均值代理边界。

**结果与负例：** 正式表1 8B：六任务平均58.54%/2248.5→64.92%/1524.3；相对plainGRPO62.88%/1975.4，额外约2.04pp及23%短。MathVision32.20仍低于ThinkPrune32.57，不是所有子任务最佳。；2B相对强基线准确率优势较小且统一step400检查不显著，53%输出触4096上限；4B/8B承载更强质量结论。；附录G训练GRPO35.3→VIG41.3GPUh（+17%）；按假定1000 output token/s/GPU、每题省454token估计约48K请求回本，不是实测部署阈值。

**适用边界：** VIG衡量图像依赖而非视觉正确或反事实必要性；高分也可能来自自信幻觉，低分可能是必要计算，不能直接后处理删除低分句。附录G回本公式在固定额外GPU小时下N随吞吐率正比；作者随后“更快服务更快回本”的方向文字与公式不符。本页采用明确假设的公式，不报通用投资收益。跨架构泛化未建立，去图pass可分布外；单实例熵差不保证非负，未对全文理论证明作独立审计。

**正文版本：** EMNLP 2026 · Findings official PDF（正式PDF §3—4、表1—4；Limitations；附录C/F/G（并对照arXiv v2同节））

**日期：** 公开记录 2026-08-22；正式发表月 2026-10

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-emnlp.219.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-emnlp.219/)

## [2026-08 · 公开记录] AVTP

Adaptive Visual Token Pruning for Efficient Multi-Image Understanding in Large Visual Language Models

**作者：** Rongyang Zhang；Chengqiang Lu；Cong Li；Hongchao Gu；Tingjia Shen；Xuyang Zhi；Qimeng Wang；Yan Gao；Yi Wu；Yao Hu；Hao Wang；Enhong Chen

**出处：** Findings · EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.122/) · [PDF](https://arxiv.org/pdf/2608.26806v2) · [Code](https://github.com/zry13/AVTP)

**方法重点：** 以跨层隐藏状态变化代替在线完整attention打分，预先选择架构适合的剪枝层，并在多图间调节保留量。

**方法与机制：** 重要性为1−cos(当前隐藏状态,上次剪枝层状态)，按图均值调节保留比例；离线按视觉attention层排名选择剪枝层。LLaVAOV选1层，InternVL1/19/25，Qwen3VL1/14/19，渐进剪枝最终名义50%。

**训练与辅助成本：** 不训练参数，但选层在MMBench/POPE/ScienceQA/MMStar各100例做离线attention分析；在线隐藏状态打分兼容FlashAttention2。importance解释是启发式，不是计算了梯度或严格因果贡献。

**实验协议与预算：** 单A100-80GB、五多图集、三骨干，baseline用FA2；OOM配置无法可靠量时。附录α的图级比例夹在5—95%，全局token总量与每图token数不同仍需实际报告。

**结果与负例：** 表2 Qwen3VL8B/MuirBench：准确率64.81→65.54，Latency原表2086.79→1454.00；MIRB45.21→41.88。表头未明标时间单位，本专题不擅自补单位或概括全部任务都2×。；表3 Qwen3VL8B：去除选层和图自适应63.69/36.23/50.50，完整65.54/39.88/54.55（Muir/MIRB/BLINK）；MIRB39.88与表2/附录41.88不同，保留表别。

**适用边界：** OOM引起的低准确率与算法本身丢信息要分开；无法运行的配置不构成严格同成功样本的质量排序。附录5%保留MIRB45.21→33.17，激进压缩仍伤害质量；不能从50%工作点推到5%。正式标题较arXiv变化，作者/机制/版本逐项对应

**正文版本：** arXiv2608.26806v2（§3—4表1—4；§6；附录A表5—6）

**日期：** 公开记录 2026-08-27

**结果版本入口：** [Body](https://arxiv.org/html/2608.26806v2)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-emnlp.122/)

**其他版本题名：** Multi-Image Visual Token Pruning in Large Visual Language Models

## [2026-08 · 公开记录] MIST

Every Token Leaves a Ripple in the Stream of Thought: Eliciting Model-Internal Token Saliency for Chain-of-Thought Compression

**作者：** Tianyi Zhao；Yinhan He；Wendy Zheng；Jundong Li；Chen Chen

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2608.31066v3) · [PDF](https://arxiv.org/pdf/2608.31066v3)

**方法重点：** 用残差流中token的必要性与充分性一阶代理打分，剪出训练链后适配模型生成更短推理。

**方法与机制：** 必要性近似移除内部贡献对答案似然的影响，充分性近似把该贡献放入无CoT计算的作用；以梯度×激活、层权重合并两轴。每条链两次反传评分，属于离线训练数据构建，不是推理时免费打分。

**训练与辅助成本：** 1.5B—8B四模型；在训练题自生成并筛保正确CoT，同一批链复用给所有scorer；LoRA rank8、学习率5e-5、3epochs、保留率0.5—0.9混合。评分利用已知答案，参数访问与梯度不可缺。

**实验协议与预算：** 数学GSM8K/MATH500，另有MMLU-Pro/BBH；训练保留率γ控制监督链，不是推理生成硬上限。实际compression rate相对full-chain LoRA基线单独测。

**结果与负例：** §4.2/表1，GSM8K Qwen2.5-7B：实际推理长度减少21.3%，准确率相对full-chain降2.4pp；TokenSkip为20.0%/降4.3pp。；MATH500上Qwen2.5-1.5B及Llama3.1-8B的跨保留预算平均准确率分别增5.3pp、1.2pp；这不是每个预算或所有任务都增长。

**适用边界：** 一阶近似忽略高阶相互作用，是模型内部显著性估计，不等于精确因果贡献分解。需要内部激活和梯度，不适用于仅黑盒API；更大模型、开放生成与多轮迁移尚未建立。不把引用的benchmark代码当作者方法实现。

**正文版本：** arXiv2608.31066v3（§3—4.4表1、图3—7；附录C；Limitations）

**日期：** 公开记录 2026-08-31

**结果版本入口：** [Body](https://arxiv.org/html/2608.31066v3)

## [2026-09 · 首挂] AnySearch

One Policy, Any Budget: Internalizing Budget-Aware Search via Reinforcement Learning

**作者：** Xiaowei Sun；Jin Li；Yili Hong；Yikun Fu；Yanghua Xiao

**出处：** EMNLP 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-emnlp.1857/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1857.pdf) · [Code](https://github.com/xwsun01/AnySearch)

**方法重点：** 以先有预算脚手架再撤除的两阶段RL，把外部搜索次数分配内化为单个可变预算策略。

**方法与机制：** PhaseI预算5→1退火，逐轮注入remaining/used/total并提示信息充分性；PhaseII撤脚手架，只在开头给总B，以近W次各预算正确率自适应采样。正确性/格式/长度奖励加绝对剩余budget和组内最少正确调用奖励，易题提高效率权重。

**训练与辅助成本：** Qwen2.5-7B/Llama3.1-8B/Qwen3-4B、GRPO/Slime，NQ+Hotpot，Wikipedia2018+E5 top3；8H80080GB节点，训练B≤5。表7单run500steps：328GPUh对SearchR1320/StepSearch336，非训练免费。

**实验协议与预算：** 三次独立评估；预算单位是搜索call，工具耗尽仍可继续reason。ZeroSearch无检索时用maxturn=B+1对齐，工具预算含义不同；固定策略可以在推理变cap，K预算需K训练run是作者设定对照，不是所有方法必需。

**结果与负例：** 正式表1 B5七任务平均EM Qwen0.431对StepSearch0.403；Llama0.448对0.410；训练外B6—8在所测任务也有效，不推无限任意预算。；表2 Hotpot/Llama/B5：准确率0.402、TP0.378，对SearchR10.364/0.236；TP=总正确题/总搜索调用，不是执行延迟。Fig3输出+检索token更少，不包含所有累计prompt重读。

**适用边界：** 没有实际收费/完整墙钟验证时，不把每call更少转成同幅费用和速度；调用返回token量与缓存会改分母。单一wiki/dense-retrieval环境未证明网页动态工具、异质价格与超长轨迹泛化；标题any budget限定测试范围。

**正文版本：** EMNLP 2026 · Findings official PDF（正式PDF §3—4、表1—3/图3—5；附录A表7训练GPUh、A.3 token口径；arXiv首发补核）

**日期：** 预印本首挂 2026-09-01；正式发表月 2026-10

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-emnlp.1857.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-emnlp.1857/)

## [2026-09 · 公开记录] CoverPruner

Who Speaks for the Pruned? Visual Token Pruning as Coverage Optimization

**作者：** Qingchan Zhu；Weihang You；Hanqi Jiang；Changdi Yang；Tianming Liu；Geng Yuan

**出处：** EMNLP 2026 · Main · [Paper](https://aclanthology.org/2026.emnlp-main.349/) · [PDF](https://arxiv.org/pdf/2609.03158v1)

**方法重点：** 把token选择改成覆盖被删证据的集合优化，以首层问题注意力作需求权重，保留原始代表而不合并。

**方法与机制：** projector空间余弦相似矩阵逐行中心化并截为非负；需求由第0层LN/Q/K对用户指令的轻量探针估计。贪心最大化每个原token到最相似代表的加权覆盖增量。1−1/e保证针对该集合目标，不针对最终答案质量。

**训练与辅助成本：** 冻结原模型；需要projector与早期decoder内部访问。探针不是跑完整LLM后抽出所有层注意力；仍需一次成对相似矩阵和随预算增长的贪心选择，不适合仅黑盒API直接套用。

**实验协议与预算：** 三骨干，多VQA/OCR/图表/幻觉任务；MME归一化后进入平均。计时A6000/FP16，100次前向、10次warmup，排除tokenization、视觉编码与projection；表8准备成本另列。

**结果与负例：** 表1 LLaVA1.5-7B保留64/576：聚合Acc69.0→66.5，Rel96.4%；TextVQA58.2→55.6，不能把平均保持写成OCR无损。；表5 NeXT7B/POPE/320：decoder prefill246→33ms/token、decode52→20ms/token；表8另报选择准备1.521ms/example。两种单位不能直接相加或冒充完整响应7.5×。

**适用边界：** 覆盖代理在小目标、计数和局部文字上可能失真；同projector相似不构成答案证据可互换的证明。固定选择只在decode前做一次，不解决长推理视觉需求变化；pairwise矩阵为O(n²)。主表NeXT/320的TextVQA57.8低于VisionZip58.8，正文概括所有OCR预算最优过强，表中存在反例。

**正文版本：** arXiv2609.03158v1（§3—5表1—5；§7；附录A.1/E表8—11）

**日期：** 公开记录 2026-09-02

**结果版本入口：** [Body](https://arxiv.org/html/2609.03158v1)

**发表来源：** [Venue](https://aclanthology.org/2026.emnlp-main.349/)

## [2026-09 · 公开记录] MetaKV

MetaKV: Adaptive KV Cache Compression for Constrained LLM Inference

**作者：** Michael Wang；Keith Li；Roozbeh Bostandoost

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2609.07966v1) · [PDF](https://arxiv.org/pdf/2609.07966v1) · [Code](https://github.com/MichaelWang0505/MetaKV)

**方法重点：** 在正确性、实际时延与峰值KV预算之间按prompt选择量化、驱逐、稀疏访问或不压缩配置。

**方法与机制：** 以LightGBM预测10候选的时延、KV内存和正确概率；先过滤预算。若FP16可行优先选FP16，否则每方法留下最轻压缩，再选预测正确率最高者。无可行配置时最小化相对违约量，并不保证硬约束一定满足。

**训练与辅助成本：** Llama3.1-8B/单RTX PRO6000 Blackwell96GB；四任务各2048prompt、85/15划分，训练侧5折调参。需离线跑候选收集真值；换硬件/模型需重新profile及训练预测器，原LLM未微调。

**实验协议与预算：** GSM8K/SQuAD用EM，ARC/HellaSwag用候选NLL；每集308测试prompt。额外选择器平均10.96ms；KV内存不等于含权重与激活的GPU总显存。

**结果与负例：** §3.2，2秒/80MB约束下CSR0.314→0.366，违约率45.9→35.8%；准确率反而低2.2pp。CSR是答对且同时满足两个资源约束的比例，不能写成准确率提高5.2pp。；表1同1232留出prompt：FP16准确率0.645/2.01秒/34.47MB；KVQuant4bit0.630/21.67秒/11.71MB。这个实现中省KV显著更慢，不是所有量化内核的通用结论。

**适用边界：** 延迟预测MAPE38.19%，正确性AUROC0.70；预测过滤不是SLO硬保证，Oracle在不可行候选池下也会违约。表1caption指1232测试样本，邻近文字称8192全profile，使用表头/§3.1留出协议，不合并口径。四任务与一个硬件/模型尚不能外推长视频、工具链或跨硬件配置选择；离线profile总费用未摊销成通用盈亏点。

**正文版本：** arXiv2609.07966v1（§2—4表1—2、图2—4；附录A表3）

**日期：** 公开记录 2026-09-07

**结果版本入口：** [Body](https://arxiv.org/html/2609.07966v1)

## [2026-09 · 首挂] AttnCompress

AttnCompress: Dynamic Attention-Guided Trajectory Compression for Software Engineering Agents

**作者：** Zhengran Zeng；Yixin Li；Rui Xie；Wei Ye；Shikun Zhang

**出处：** ACM PACMSE 2026 · ISSTA · [Paper](https://doi.org/10.1145/3832149) · [PDF](https://arxiv.org/pdf/2609.08318v1) · [Code](https://github.com/ZZR0/AttnCompress)

**方法重点：** 用小代理模型同一前向提取行PPL与末query-token注意力，分块选择并周期重评历史恢复曾丢证据。

**方法与机制：** 行PPL差峰值分段，末生成start token到块的均值attention排序保20%；最近2轮原始，中间buffer重算，长期前缀不变保cache，每10轮global refresh从原始历史再选。原始历史仍留外部以便复活，非整机删除80%。

**训练与辅助成本：** 无需参数训练；Qwen3-4B proxy、Trae-Agent，8A100环境。SWE100验证调参、200测试（AgentDiet相同列表），不是完整500；三后端主表，QwenCoder五次重复另列。费用把本地proxy按官方API单价估价，含缓存输入折扣。

**实验协议与预算：** 逐实例累加agent输入/输出后平均，PStep只成功子集；不能把PPL边界代理当语法解析器保证。表6 4B analysis530.87秒、8B384.13，后文“4B更低”反向，且与Fig4计时不同，不称proxy尺度单调或已统一解释。

**结果与负例：** 表1三模型均值Full55.17→53.17%、输入1118.16k→644.66k，总cost.1189→.0949美元；相对AgentDiet .1429少33.6%，不同分母不拼。；Fig4端到端Full304.2→366.7秒（更慢），比AgentDiet498.5快26.4%；proxy占66.6秒。表2重复run QwenFull44.1→43.7%，cost.0563→.0566，个别配置并不省钱。；表3验证集去PPL/attention/rolling从42%分别39/35/37；Table7多语Full20.33→19.67%，仍有质量损失。

**适用边界：** attention相关不证明信息必要性，漏掉路径/错误会失败；prefix静态仅在普通步，refresh仍失效缓存。正式状态据出版方注册元数据及作者排版稿，未称已比对ACM在线正式正文。PPL阈值符号/具体边界规则和表6文字冲突保留，源码未独立审计。

**正文版本：** arXiv 2609.08318v1作者排版稿（arXiv v1 PDF §3—5.3、算法1、表1—7/Fig4；Crossref出版元数据）

**日期：** 预印本首挂 2026-09-08；正式发表月 2026-10

**结果版本入口：** [Body](https://arxiv.org/pdf/2609.08318v1)

**发表来源：** [Venue](https://doi.org/10.1145/3832149)

## [2026-09 · 公开记录] ConfSFT

Learning to Stop without Learning to Stop: Self-Supervised Confidence Training Improves Reasoning Efficiency

**作者：** Parsa Hosseini；Akasha Tigalappanavara；Sumit Nawathe；Chenrui Fan；Sourya Basu；Genta Indra Winata；Anirban Das；Soheil Feizi；Nima Chitsazan

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2609.31619v1) · [PDF](https://arxiv.org/pdf/2609.31619v1)

**方法重点：** 只监督中间推理状态的自生成置信度标签，测试时正常生成，不额外触发置信度早停。

**方法与机制：** 在Wait等决策点试答，以答案token概率几何均值量化为2%间隔标签；只在标签token上计算CE，其余prompt/轨迹mask。策略更新后重采轨迹，目标无长度或停止项。标签表示模型自身概率，不自动等于校准后的真实正确率。

**训练与辅助成本：** AIME2000—2023，AIME2024验证选检查点；前三模型全参数更新、GPT-OSS20B为LoRA。附录训练池695题、分组与各模型选中回合不同；摘要600题说法不能当统一精确使用量。

**实验协议与预算：** 每题16次生成平均，AIME2025/GSM8K/GPQA-D/LiveCodeBench/HumanEval；平均准确率不是pass@16。推理不加置信度指令/估计器/早停器，训练期probe调用另计。

**结果与负例：** 表1 Qwen3-4B五任务均值：69.4%→69.5%，生成token平均减少19.2%；Gemma4-E2B为60.8%→60.1%、减少10.3%。不同模型并非准确率都上升。；§6.1打乱置信度与位置标签消融的节省较弱或反向；§6.2段落标记仍能有效，但训练题数/学习率同时改变，不能只归因于标记。

**适用边界：** 报告准确率变化不显著不等于已经证明等效；仍保留各任务损失和样本量。训练题数与抽样轮次的主文/附录口径需区分；自监督标签构建无真值，不意味着验证与模型选择也不需评估答案。论文与作者主页未核准方法代码入口；尚不标记可独立复现。

**正文版本：** arXiv2609.31619v1（§4—6表1—3；附录A/B）

**日期：** 公开记录 2026-09-25

**结果版本入口：** [Body](https://arxiv.org/html/2609.31619v1)

## [2026-09 · 首挂] Beyond Token Savings

Beyond Token Savings: A Systematic Study of Context Compression in LLM Agents

**作者：** Ritul Satish；Prasoon Sinha；Akiho Kawada；Neeraja J. Yadwadkar

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2609.32961) · [PDF](https://arxiv.org/pdf/2609.32961v1)

**方法重点：** 以三模型、两类Agent任务系统拆解压缩内容、触发时机和删除深度对成功率与整条执行成本的影响。

**方法与机制：** 组合截断、工具输出清除、完整/部分摘要及结构化摘要等12种策略；保护system与初始任务原文。阈值来自未压缩轨迹峰值需求的5/15/25分位，深度只对可调策略控制；不是统一10K或窗口百分比。

**训练与辅助成本：** 原模型不更新；默认同一Agent模型另调用摘要。mini-swe-agent，Qwen3.5-35B-A3B、Devstral-Small2-24B、GLM4.7-Flash；三次尝试，主比较100 SWE-bench Verified和40 Terminal-Bench，阈值扫描仅25/15子集。

**实验协议与预算：** SWE四A10080GB/并发16；Terminal四RTX A600048GB/并发4，vLLM BF16、T0.2、单输出cap4096。成功率包含超时失败；主资源比只对双方有数据且未达时间上限的配对任务，步数上限仍纳入。扫描图左右两部分超时纳入规则不同。

**结果与负例：** Qwen/SWE工具清除TRC resolve53.7%，累计token为FC的0.57×、延迟0.79×、估计输入账单0.71×；全摘要虽token0.59×，成功率却低11个百分点。；Terminal/Qwen多种策略约只用三分之一token，墙钟仍可长20%—80%；摘要生成、额外步骤和恢复改变整条轨迹，不能只比较压缩后的单prompt。；相近总体成功率会掩盖任务替换：TRC+SU解52题、FC53题，却新增解7题并丢8题；多数成功定义为三次至少两次。

**适用边界：** 估计输入成本=新输入+0.1×缓存输入+摘要输入，不含输出费用；缓存命中由prompt变化重建，Qwen实际关闭prefix cache，不能称测得的API账单/命中率。压缩触发用cl100k估算并不含chat-template；不同模型阈值经各自标定，无法把跨模型差异完全归因架构。35K运行并不代表35K独立任务。

**正文版本：** arXiv 2609.32961v1（arXiv v1 §2—4、主要结果图；附录A.2—A.5（含A.3硬件与A.5资源/计费样本定义））

**日期：** 预印本首挂 2026-09-26

**结果版本入口：** [Body](https://arxiv.org/pdf/2609.32961v1)

## [2026-09 · 公开记录] CoViST

CoViST: Visual Token Compression via Composable States

**作者：** Qi Zhang；Xiandong Meng；Ronggang Wang；Siwei Ma

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2609.33397v1) · [PDF](https://arxiv.org/pdf/2609.33397v1)

**方法重点：** 把代表特征、原位置、有效贡献权重与选择记录组成可继续压缩的状态，并显式进入attention。

**方法与机制：** 覆盖引导选代表；将被移除token的贡献转移给相似代表，并以置信门控修正内容。原位置及log贡献偏置进入冻结decoder；Fixed在prefill前一次压缩，Pro先大后小两次层内缩减并继承状态。

**训练与辅助成本：** 不做参数训练；头增益由冻结投影计算，query通过CLIP文本/内部instruction选择影响保留集合。跨架构需重新计算增益和适配位置接口，不能把训练免除理解为接口零改动。

**实验协议与预算：** 七任务按各任务/full分数比再平均，MME与准确率不能直接算术混合；对比文献缺失任务时按已报任务平均，且未统一重跑。效率包含视觉编码与状态构建，自然EOS。

**结果与负例：** 表1 LLaVA1.5-7B：64token时Fixed保留98.1%相对平均性能，Pro在平均每层64预算保留99.1%；不是同样64输入token的对比，也未证明统计等效。；表5 LLaVA-NeXT7B/POPE/A800/batch1/FP16/SDPA：Fixed160内容token加48换行，TTFT263.94→102.72ms，生成289.64→130.25ms；Pro同均值预算为122.12/150.84ms。

**适用边界：** 主表与消融保留率分母不同：表6排除VQAv2；不能用其六集100%替换七集99.9%。Pro质量优势与Fixed更快同时存在；平均层预算、首层输入、prefill缓存和内容外换行token必须分别记录。当前论文称代码将公开，尚无确认作者方法仓库；不同论文各自预算/基准下的排名不能当统一复现实验。

**正文版本：** arXiv2609.33397v1（§3—4表1—6；§4.1评测分母）

**日期：** 公开记录 2026-09-27

**结果版本入口：** [Body](https://arxiv.org/html/2609.33397v1)

## [2026-09 · 公开记录] TokenProbe

On the Token Value Inequality in Efficient Reasoning

**作者：** Runjia Zeng；Hang Hua；Yiyang Liu；Zhiqiang Tao；Ruixiang Tang；Qifan Wang；Cheng Han；Dongfang Liu

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2609.33970) · [PDF](https://arxiv.org/pdf/2609.33970v1) · [Project](https://runjia.tech/tokenprobe/)

**方法重点：** 以轨迹内标准化log概率寻找高密度窗口，区别诊断相关性与选择性GRPO优化的效果。

**方法与机制：** NormLP为每条完整轨迹token logp的z-score，TokenProbe是高于轨迹均值的token比例；贪心选择非重叠高分窗口。KL变体在超预算冗余token上减弱锚定/增加稀疏压力；RS变体改正确rollout的advantage，错误rollout不改shaping。

**训练与辅助成本：** DeepScaleR40K，五个0.6B—8B骨干；训练4096、open模型评测8192。8×H10080GB，8B主训练约38h20m，不含失败探索/API评测。无额外线上控制器不等于训练免费。

**实验协议与预算：** AIME25/MATH500/AMC/Olympiad，另四类域外任务。S4.2明确主API行用soft2K提示、本方法hard8K；补充Gemini8K点可反超，不把摘要“击败旗舰”当同预算普遍优势；$0.10/M本地serving为作者估算非当前实付价。

**结果与负例：** 表2 Qwen3-8B：61.9%/6252→KL62.7%/1476（少76.4%）或RS68.3%/2313；DeepScaleR1.5B59.6→KL56.1，存在质量损失。；§5及附录S8：过压缩可增加重复并使长度反弹，SFT删轨迹可能丢自我修正；三次训练均值方差仅对两个代表配置检查，不能推广所有表点显著。

**适用边界：** 高可预测性可来自重复错误，NormLP与正确性可在训练改变后反转；高logp不是逐token逻辑必要性或因果价值证明。主表API比较同时改变budget和服务实现；不把输出均值相近当精确预算匹配。78页正文含附录只读主§2—5和指定S4/S8内容，未审计所有证明或附录。

**正文版本：** arXiv 2609.33970v1（arXiv v1 §2—5、表1—2/图4—5；附录S4.2—S4.3、S8（含主PDF））

**日期：** 公开记录 2026-09-27

**结果版本入口：** [Body](https://arxiv.org/pdf/2609.33970v1)

## [2026-09 · 发表] EntroKV

EntroKV: Entropy-Guided Dynamic Budget Allocation for KV-Cache Compression

**作者：** Wenhao Gao；Haoran Cao；Yueyan Li；Yonggao Xiao；Caixia Yuan；Xiaojie Wang

**出处：** ICML 2026 · Main · [Paper](https://proceedings.mlr.press/v306/gao26a.html) · [PDF](https://github.com/mlresearch/v306/raw/refs/heads/main/assets/gao26a/gao26a.pdf) · [Code](https://github.com/Taylor-Gavel/EntroKV)

**方法重点：** 以归一化注意力熵调节各KV头预算，可套用SnapKV、PyramidKV与D2O等已有打分器。

**方法与机制：** 每头H/log(n)，结合模型级离线平均熵构造线性预算；GQA下query heads聚合到物理KV heads。主式6/算法1不自动固定平均β，附录E式10另给每步归一化与整数余数分配，可强制总预算，二者须分开。

**训练与辅助成本：** 免参数训练，但离线500条LongBench校准模型熵均值；Llama/Qwen2.5/Qwen3分别约.30/.45/.80，不能称无需profile。五次运行均值与标准差，A80080GB，温度.6/top_p.9。

**实验协议与预算：** 比较分配器时需同时匹配基础打分器、真实总KV数量、GQA物理头和保护token。附录E提供守恒实现选项，但正文实验是否全部启用及保护项计账未完全明确；不把默认β直接当精确全局cap。

**结果与负例：** 表1 Llama LongBench Full48.26→Entro-Snap48.15，优于Snap47.01；RULER4K Full95.64→89.33仍有损；Qwen2.5 Entro-D2O45.89低于Full48.47。；熵与重要性衰减指数相关约R=.5，效率曲线接近所配基础方法；注意力矩阵已可得的假设决定新增reduction成本，不能外推FA2所有后端零开销。

**适用边界：** 附录F集中度/majorization条件下top-k结论有意义，但单凭熵大小不能给top-k recall排序；(.6,.2,.2)熵高于(.5,.49,.01)，top1质量也更高，是有限标量反例，不反驳有majorization前提的版本。KKT边际收益相等是所设代理目标的条件，线性熵分配未由此成为下游质量全局最优。hindsight全局top-B仅是importance代理oracle，不是最终任务分数上界。官方PMLR和PDF链接确认作者仓库，获取未成功。

**正文版本：** ICML 2026 · Main official PDF（ICML/PMLR正式PDF §3—5第3—9页；附录算法/校准/归一化E/理论F第15—21页；有界标量核算独立保存，非模型复现）

**日期：** 正式发表月 2026-09

**结果版本入口：** [Body](https://github.com/mlresearch/v306/raw/refs/heads/main/assets/gao26a/gao26a.pdf)

**发表来源：** [Venue](https://proceedings.mlr.press/v306/gao26a.html)

## [2026-09 · 首挂] ALR + IRA

Recovering Off-Policy Supervision for Speculative Decoding

**作者：** Jungseob Lee；Chanjun Park；Sugyeong Eo；Hyeonseok Moon

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2609.38795) · [PDF](https://arxiv.org/pdf/2609.38795v2) · [Code](https://github.com/js-lee-AI/ALR-IRA)

**方法重点：** 固定离策略训练语料不重写，利用target短greedy rollout重标草稿slot，并复用rollout中间状态训练次级anchor。

**方法与机制：** DFlash五层/K15，KD与erase仍沿corpusprefix；ALR从anchor做R14 targetrollout、top8+tail软标签，指数slot权重。IRA将一半128anchor块移到primaryrollout内，复用已有targetfeature/标签且尾端mask；相对全深ALR少primaryrollout，不是相对corpusKD零新计算。

**训练与辅助成本：** Qwen3VL8/4B与Qwen3-4B，固定ALLaVA/ShareGPT4V等数量或UltraChat，统一text-only DFlash初始化；三epoch主比较。IRA需R14，廉价ALR单独可R4；目标rollout属于训练成本。

**实验协议与预算：** 视觉每域前100prompt、生成cap256；MAT含每轮一个targettoken，任务间几何均值再跨replicate。8B MAT在A6000、表1速度H100，不能从不同卡绝对时间拼曲线。T0/T1分列；主评价接受与速度，并非减少最终回答token或数学准确率提高。

**结果与负例：** 表1 H100 greedy视觉ALLaVA，DFlash2.09×AR→ALRIRA2.82×，erase2.62×；ShareGPT ALR2.80×反而高于组合2.77×，组合MAT更高不必更快。text七任务2.35→2.80×；采样2.23→2.55×。；表2一epochIRA对各语料最佳erase训练时间：ALLaVA0.59倍、ShareGPT1.77倍；后者更贵。表4与长匹配targetregeneration MAT差&lt;0.4%是接受长度接近，不是质量/成本全面等价。

**适用边界：** greedy rollout标签匹配greedy被验证路径，T1改善为实测而非该标签论证自动保证；有限任务/短cap不推广所有长CoT。浮点tree轨迹硬件差异保留，未独立核验exact sampling实现。MAT不是E2E唯一决定量；计时与训练摊销必须一起报告。

**正文版本：** arXiv 2609.38795v2（arXiv v2 PDF §3—5、表1—5、图1—4；主训练时间与slot-control；未穷尽附录/无复现）

**日期：** 预印本首挂 2026-09-30

**结果版本入口：** [Body](https://arxiv.org/pdf/2609.38795v2)

## [2026-10 · 发表] DART · Decoding

DART: Low-Latency Parallel Drafting with Continuity-Aware Tree Pruning for Speculative Decoding

**作者：** Fuliang Liu；Xue Li；Ketai Zhao；Yinxi Gao；Ziyan Zhou；Zhonghui Zhang；Wanchun Dou；Sheng Zhong；Zhibin Wang；Chen Tian

**出处：** EMNLP 2026 · Main · [Paper](https://aclanthology.org/2026.emnlp-main.492/) · [PDF](https://aclanthology.org/2026.emnlp-main.492.pdf)

**方法重点：** 用目标多层隐状态和单层mask预测并行产生草稿logits，再以N-gram连贯性裁剪验证树。

**方法与机制：** 拼接target低中高层特征并投影，结合shifted embedding和d−1个MASK；单次因果前向预测d个未来位置。前缀共享稀疏mask训练、按未来位置以γ0.6退火KL；N-gram分数与logit联合beam筛树，最后仍由target进行标准验证。

**训练与辅助成本：** 冻结target，训练FC/decoder/LMhead及MASK，ShareGPT+UltraChat约280K例、3epochs、lr2e-5、context6400；默认d8、每位置25候选、beam20、树59节点。8×H20-3e/900GB服务器，默认推理batch1；单层草稿不能概括整机资源。

**实验协议与预算：** Qwen3 1.7B—32B及Llama2-7B，七任务含MTBench/HumanEval/Math500/LCB，主要T0、部分T1。主表个别速度1.84×与3.45×超出文中2.03—3.44的概括区间，引用具体模型点。与视觉token剪枝同名DART分开。

**结果与负例：** 正式表1 Qwen3-14B/T0七任务平均相对AR2.77×、EAGLE3为2.02×；T1为2.47×对1.89×。接受长度未必更大，如Qwen8B 3.61低于EAGLE3 3.72，仍更快。；Fig5 Qwen14B草稿前向1.5ms、另加tree pruning2ms；相对EAGLE3的6.8×只针对draft forward，不是端到端。；附录C.3：完整3-gram约100GB CPU运行内存；2-gram约20GB、保留75.7%的接受长度增益，Bloom3-gram约10GB/83.3%。内存—接受长度曲线不是质量或美元同幅改善。

**适用边界：** 单次前向次数不随horizon增长，不意味着计算量/内存绝对常数；候选树与N-gram访问仍需时间和CPU内存。精确分布保持来自目标验证而非N-gram语义等价。主要batch1结果不推断大并发服务收益；首次时间只确认EMNLP官方2026-10月份，未补造日期。

**正文版本：** EMNLP 2026 · Main official PDF（正式PDF §3—5、表1—4/图5；附录B—D训练/树设置/运行内存；未独立训练复现）

**日期：** 正式发表月 2026-10

**结果版本入口：** [Body](https://aclanthology.org/2026.emnlp-main.492.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.emnlp-main.492/)

## [2026-10 · 发表] CondenseVLM

From Saliency Ranking to Evidence Preservation: Visual Token Condensation for Efficient Multimodal Reasoning

**作者：** Xin Zou；Di Lu；Yibo Yan；Shuliang Liu；Yizhou Wang；Xiang Liu；Linfeng Zhang；Xuming Hu

**出处：** EMNLP 2026 · Main · [Paper](https://aclanthology.org/2026.emnlp-main.771/) · [PDF](https://aclanthology.org/2026.emnlp-main.771.pdf)

**方法重点：** 以证据覆盖、上下文锚点和空间约束合并取代单个视觉token显著性排序。

**方法与机制：** facility-location覆盖建模：任务锚点用saliency减最大相似的MMR代理，另给低显著但代表性强的上下文token小预算；残余token按语义相似减空间距离分派，sigmoid saliency权重聚合。一次O(n²d)相似矩阵在生成前支付。

**训练与辅助成本：** 冻结模型、不额外训练；需视觉特征、显著性和空间位置。1−1/e是精确greedy对覆盖项的保证，实际MMR代理不自动继承；局部失真界假设语义/位置平滑，也不是完整MLLM正确性保证。

**实验协议与预算：** 六MLLM家族、通用/OCR/grounding/video；异质指标按相对未压缩得分平均，不是统一accuracy。表7总评测时间与单次latency分开，prefill栏原标0.5ms不外推为完整TTFT；表18明确全阶段计时。

**结果与负例：** 正式表1 LLaVA1.5-7B保64/576：九任务平均相对得分97.0%，但GQA61.9→56.5、MME1862→1695；并非每任务近乎无损。Qwen2.5-VL保11.1%时表3平均88.5%、TextVQA85.0→61.3。；表18单A80080GB/生成50token：LLaVA1.5保58，完整0.334→0.191秒（1.75×）、19.0→14.5GB；包含相似0.8ms和选择重建1.1ms。NeXT配置2550→320为1.52×，不与主表2880输入混为同点。

**适用边界：** 精确覆盖目标、代理选择算法及局部数值界是不同对象；上下文保留比例的最佳值任务相关，grounding偏向更少背景。基线出处按论文引用不重新认证其会议；早期OpenReview同简称稿不另计论文，也不据under-review页称ICLR录用。28页只读主§3—4和指定表14—19，不称所有证明已审。

**正文版本：** EMNLP 2026 · Main official PDF（正式PDF §3—4.5、表1—7、图4—5；附录表14—19尤其表18阶段计时）

**日期：** 正式发表月 2026-10

**结果版本入口：** [Body](https://aclanthology.org/2026.emnlp-main.771.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.emnlp-main.771/)

## [2026-10 · 发表] LAPO

From Discovery to Internalization: Length-Adaptive Policy Optimization for Efficient Reasoning

**作者：** Xingyu Wu；Yuchen Yan；Shangke Lyu；Linjuan Wu；Yiwen Qiu；Yongliang Shen；Weiming Lu；Jian Shao；Jun Xiao；Yueting Zhuang

**出处：** EMNLP 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-emnlp.1797/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1797.pdf)

**方法重点：** 先以正确解长度分布探索合理区间，再把样本中位长度置于think内部作为训练期自述计划。

**方法与机制：** Discovery GRPO仅正确轨迹给长度奖励，取P30—P70及中位数M；无正确解暂4096。Internalization训练prompt置“I will answer...n tokens”，以σ120高斯遵从奖励；新解更新median、已解只取更小median，部署不提供目标。

**训练与辅助成本：** 两个1.5B骨干，10K数学（6K DeepScaleR+4K MATH），两阶段各三episodes、4K训练，测试统一32768；4A800环境。M和正确性来自训练rollout，非免费oracle；不把“自然长度分布”当内在题目难度真值。

**实验协议与预算：** MATH/Olympiad每题4次，AIME/AMC32次，Pass@1为采样正确率均值，非Pass@32。减少反思关键词和oracle长度相关是行为证据，不证明内部形成可识别预算表征或真实逻辑必要性。

**结果与负例：** 正式表1 DeepScaleR62.5→64.8%、6229→3832token（−38.5%）；DS-R157.9→59.1%、8086→4775。但DS-R1/AIME30.3→29.3，存在单项损失。；表3 MATH外部500token指令后实际2279、原2168；3500指令后2300，表现为抗长度指令，不能同时称精确遵从用户预算。；表4独立Oracle/NoTarget诊断85.3/84.9%、2187/2241、rho0.88，与主表86.3/2168不是同一评测点。

**适用边界：** 中位数依赖采样策略、能力和题型；窗口4K训练后32K评测的迁移不等于任意更长推理无损。核心两个1.5B数学模型；主文节省部署能耗是推断，不能用token直接认定实测能源减少。精确预算内化与用户可控制性需要分别评价。

**正文版本：** EMNLP 2026 · Findings official PDF（正式PDF §3—5.5、表1—4、Limitations；未穷尽21页附录）

**日期：** 正式发表月 2026-10

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-emnlp.1797.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-emnlp.1797/)

## [2026-10 · 发表] DynaKV

One Size Does Not Fit All: Token-Wise Adaptive Compression for KV Cache

**作者：** Liming Lu；Kaixi Qiu；Jiayu Zhou；Jushi Kai；Haoyan Zhang；Jingzhi Wang；Huanyu Wang；Bo Jiang；Jingwen Leng；Ziwei He；Zhouhan Lin

**出处：** EMNLP 2026 · Main · [Paper](https://aclanthology.org/2026.emnlp-main.524/) · [PDF](https://aclanthology.org/2026.emnlp-main.524.pdf)

**方法重点：** 按token与层动态保留不同数量的KV谱域前缀维度，以ragged连续存储和重建kernel兑现缓存压缩。

**方法与机制：** preRoPE K/V先PCA初始化可学习U，在谱域用独立线性softmax cutoff和反向cumsum构造单调softmask；推理τ阈值得hard前缀。拼接不同长度KV并索引，attention中按U逆选行重建后keys加RoPE，不显式物化完整densecache。

**训练与辅助成本：** RedPajamaV2样本128Mtoken继续训练、8GPUh，α19/32/50×平均soft保留率平方；H200训练评测。推理保留率实测WikiText2平均，按α训出不同模型，不是严格每请求预算cap。

**实验协议与预算：** 16LongBench、多项RULER4K—32K、五短任务与PPL；表6 Snap1024+Dyna47%约5.9%预算，LB28.88对Full30.44（约94.9%）；新生成cache增长与不同域retain需另外测。

**结果与负例：** 正式表1 LLaMA3-8B/47% LongBench30.44→29.73，20%24.83、8.5%17.71；Qwen3-8B48% 48.97→32.14明显下降，虽比Palu21.36高。；单4090生成100token/100run，吞吐29.65→29.84token/s仅约0.6%增长；8K WikiText KV1024→197.87MB（20%），是缓存内存而非整机峰显存。

**适用边界：** 方法强于被比较的低秩baseline不表示接近完整cache，尤其Qwen/极压缩；Qwen Matryoshka因逆Cayley NaN未列，不把缺项算胜出。U继续训练未给全局正交/条件数保证；保留全部token只压channel，token数不变。PCA能量集中和显著词单例不是对语义必要性的形式证明，128M训练与投影额外参数成本保留。

**正文版本：** EMNLP 2026 · Main official PDF（EMNLP正式PDF §3—5开头、表1—6/图2—4，3—8页；未称所有appendix已审）

**日期：** 正式发表月 2026-10

**结果版本入口：** [Body](https://aclanthology.org/2026.emnlp-main.524.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.emnlp-main.524/)

## [2026-10 · 发表] AnchorKV

AnchorKV: Training-Free KV Cache Compression via Joint Coverage Diversity and Semantic Importance Scoring

**作者：** Mengbo Wang；Zhuochen Fan；Dayu Wang；Zirui Liu；Peiyuan Zong；Guorui Xie；Zeyu Luan；Qing Li；Yong Jiang

**出处：** EMNLP 2026 · Main · [Paper](https://aclanthology.org/2026.emnlp-main.2428/) · [PDF](https://aclanthology.org/2026.emnlp-main.2428.pdf)

**方法重点：** prefill后保结构token、分块配额，再用偏离局部anchor的多样性乘causalattention重要度选择KV。

**方法与机制：** 保prefix10/recent64，中间4096token块按largest-remainder均分预算；D=1−cos(key,blockmeankey)，I为合法后续query的平均causalattention，S=D×I^(1−ρ)。Full全query，Approx均匀抽10%query；coverage随机方向探针只诊断，不直接优化。

**训练与辅助成本：** 免参数训练，KVPress pureprefill、相同模型权重；Llama3.1-8B/Qwen2.5-7B/Qwen3.5-9B、10/20/30%留存。query-agnostic指未来decodequery未知，仍读取当前prefillcontext，不是完全无query计算。

**实验协议与预算：** LongBench16任务；表5coverage proxy dissim-only .905高但score41.51，hybrid .898/50.09（S4096），几何覆盖非质量充分条件。复用压后cache贯穿decode，不是query时重算或严格无限长度内存上限。

**结果与负例：** 正式表1 Llama/10% Hotpot59.13→Full52.04/Approx51.58；PR-en100→26.50/22.00，而SnapKV58.00，方向覆盖不保证所有检索任务更优。；表3 Hotpot90%压缩walltime Full508.805→Approx179.905秒；无压缩138.751、Snap160.390，Approx仍更慢。表2GovReport497→183秒是Full→Approx任务测量，不是相对完整模型TTFT2.7×。

**适用边界：** 局部anchor距离为set-level minmax coverage代理，均分块是稳健性选择非最优性定理；方差论证需要相邻误差相关假设，未穷尽附录证明。总预算若不足74保护token，max(剩余,0)仍保74，算法不保证任意极低cap；仅主测范围，短序列保护重叠也需实现处理。作者正文称未来发布，当前方法源码未确认。

**正文版本：** EMNLP 2026 · Main official PDF（EMNLP正式PDF §3—4.5/Limitations、表1—6、算法1，3—9页；未穷尽附录A理论）

**日期：** 正式发表月 2026-10

**结果版本入口：** [Body](https://aclanthology.org/2026.emnlp-main.2428.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.emnlp-main.2428/)

## [2026-10 · 发表] A³ · KV Fusion

A3: Attention-Aware Accurate KV Cache Fusion for Fast Large Language Model Serving

**作者：** Yuechi Zhou；Yi Su；Jianxin Zhang；Qingrong Xia；Zhefeng Wang；Xinyu Duan；Baoxing Huai；Kehai Chen；Juntao Li；Min Zhang

**出处：** EMNLP 2026 · Main · [Paper](https://aclanthology.org/2026.emnlp-main.113/) · [PDF](https://aclanthology.org/2026.emnlp-main.113.pdf)

**方法重点：** 缓存独立文档块，在恢复全局RoPE位置后只重算问题相关token，以部分attention修复代替整篇prefill。

**方法与机制：** 离线独立S/512token文档块cache preRoPEkeys/values至SSD；线上拼接按最终全局位置加RoPE，完整浅层算question→docattention取15%Re，后层只Re+Q传播hidden但读整缓存并覆盖自身KV。可在首token后加SnapKV到C1024。

**训练与辅助成本：** 免参数训练，但离线encoder/cache预计算、SSD存储/加载仍需成本；模型需Transformer/RoPE。sameinput各reuse方法加载同cache，不能据共同常数推冷cache首次请求免费或无限吞吐。

**实验协议与预算：** LongBench11任务指标混合平均，NIAH用ROUGE而非严格EM、RULER用EM；r.15与CacheBlend对齐但LegoLink固定头尾20。cache-reuse本身不减少cache容量/显著decode吞吐，eviction扩展才改变二者。

**结果与负例：** 正式表1 Llama11task平均44.93→43.18，CacheBlend40.23；Mistral38.27→36.98、LCC62.68→65.22，但Trivia88.60→76.44明显下降。RULER Qwen98.41→84.17，仅略胜CacheBlend83.88。；§4.3 3090/FP16/FlashInfer约2×Vanilla TTFT，6K Re选择.1ms；不是生成3.3×（后者引用其他70B研究）。ex加约5ms TTFT换MultiQ TPOT少25%、10K约4.4GB释放，质量表3 Llama43.18→41.72。

**适用边界：** 位置恢复不恢复跨块语义，部分重算仍有损，不称exactreuse。profile/diskIO/CPU并发与首次构建摊销未完整部署测试，作者定位算法研究。仅实测Snap eviction组合，量化仅讨论不宣称已验证。多个数据任务和型号并非每项胜，如QwenRULER部分single/multi低于CacheBlend；保原始子项。

**正文版本：** EMNLP 2026 · Main official PDF（EMNLP正式PDF §3—4.3/Limitations、表1—3/图2—6，3—9页；未穷尽AppendixH部署分析）

**日期：** 正式发表月 2026-10

**结果版本入口：** [Body](https://aclanthology.org/2026.emnlp-main.113.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.emnlp-main.113/)

## [2026-10 · 发表] Linguistic Rules

Every Time I Hire a Linguist, Inference Costs Go Down: On Linguistic Rules as Effective Prompt Compressors

**作者：** Jianfei Ma；Zhaoxin Feng；Emmanuele Chersoni；Si Chen

**出处：** EMNLP 2026 · Main · [Paper](https://aclanthology.org/2026.emnlp-main.511/) · [PDF](https://aclanthology.org/2026.emnlp-main.511.pdf)

**方法重点：** 以离线LLM演化搜索组合词法、句法、语义和篇章规则，线上仅CPU运行spaCy压缩英文自然语言。

**方法与机制：** 42种子、6岛48格MAP-Elites、30代、三阶段筛选；compress(text)无query参数，fitness=min(Direct QA,先重构再QA)。规则含实体/否定保留、依存子树与句子选择；高压缩由token转句子操作，不是新LM评分器。

**训练与辅助成本：** 不更新receiver权重，但同四benchmark每集100训练/200测试，基准定向搜索四程序约26小时/50美元，使用LLM mutation、QA与judge。与通用预训baseline未获等额每任务搜索预算；英文spaCy小模型约12M，非完全没有模型。

**实验协议与预算：** RACE EM，其余三集GPT-5.4-mini judge accuracy，F1另报；比率原/压后word，四目标允许±.25/.5/.75/1窗口，不是token硬cap。重构路径另付不同LLM还原和receiver调用，QA正确不等原文精确可逆。

**结果与负例：** 正式表1三receiver平均Direct：1.5× Qasper62.51对PartPrompt61.99；RACE2.5×仅69.52对LLMLingua2 87.00，轻压长文较强不等全部任务优胜。表2 Qasper2.5×重构QA28.03低于Selection-p42.49。；附录F表22—23单输入压缩总体1.5×234.5±370.5ms、2.5×8.4±8.5ms，CPU峰约1.43GB；LLMLingua2相应359.1/357.6ms但使用A100。不是完整receiver/RAG时间或每输入同幅加速。

**适用边界：** 表21多数跨方法CI跨0，只能统计不确定，不能宣称等效；RACE重压和Qasper重构有显著损失。低跨模型CV也可能均低分，不替代质量。仅标准英文散文，代码/JSON/数学/表格与混语未验证；规则在获选组合中被淘汰不证明普遍无用。离线搜索和重构成本须独立计账。

**正文版本：** EMNLP 2026 · Main official PDF（EMNLP正式PDF §3—6/Limitations、表1—3/图4—5，4—10页；附录F表21—23第29页；未读全37页附录）

**日期：** 正式发表月 2026-10

**结果版本入口：** [Body](https://aclanthology.org/2026.emnlp-main.511.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.emnlp-main.511/)

## [2026-10 · 发表] CoT Compression Conditions

When Compression Helps and When It Hurts: Condition-Aware Analysis of Chain-of-Thought Distillation

**作者：** Siyang Lyu；Xinghao Chen；Zhijing Sun；Tong Liu；Dawei Zhu；Xiaoyu Shen

**出处：** EMNLP 2026 · Main · [Paper](https://aclanthology.org/2026.emnlp-main.1543/) · [PDF](https://aclanthology.org/2026.emnlp-main.1543.pdf) · [Project](https://github.com/EIT-NLP/CoT-Distillation-Compression)

**方法重点：** 把CoT蒸馏的评分信号、删除粒度、改写强度和训练/部署长度拆开，测量何种压缩可真正转成少输出。

**方法与机制：** Entropy/NLL/LLMLingua2分别按step/token删除；Gemini2.5Flash四级改写SP/SE/SF/FR，再LoRA训student。分目标保留率、实际训练保留率、部署生成token比，不能把压短teacher当压短student。

**训练与辅助成本：** 主Llama3.1-8B、另Qwen2.5，Short来自NaturalReasoning5K、Long来自LIMO；Math与General分组，五benchmark。改写器/评分器和训练成本非免费，T.7被原文称greedy-like但实际非严格greedy。

**实验协议与预算：** Short Math GSM8K/MATH500，Long MATH500/AMC23/AIME24，General GPQA/MMLUPro；质量和生成长度均相对相应未压学生。控制realized预算较只控target好，但不同corpus、训练量与题域同时变化，不是单独长度因果实验。

**结果与负例：** 表2 token剪30%时symbol/math删除率LLMLingua .15对Entropy/NLL .30；表3保留step Jaccard ENT/L2从轻删.75降到重删.36，不能把“70—80%共享骨架”推广全budget。；图3 Math-Short Llama四级accuracy68.1/61.5/60.7/49.4支持重构更脆弱，但Math-Long24.0/24.6/21.8/23.2非严格单调。图5 Long生成比明显高于训练比，未转移成相同比例部署节省。

**适用边界：** “训练比是成本下界”是观察性的乐观代理，不是适用于所有模型/任务的数学下界；相关不等内在信息冗余证明。图3严格单调与表3普遍重合叙述保留不符，不忽略负点。

**正文版本：** EMNLP 2026 · Main official PDF（EMNLP正式PDF §3—6、表1—3/图2—6，第3—8页；作者固定commit README资源状态；未读全部28页附录）

**日期：** 正式发表月 2026-10

**结果版本入口：** [Body](https://aclanthology.org/2026.emnlp-main.1543.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.emnlp-main.1543/)

## [2026-10 · 发表] ConsistKV

ConsistKV: Layer Adaptive KV Cache Compression via Cross Layer Consensus

**作者：** Dongjie Xu；Kai Qian；Weijie Shi；Fenglei Jin；Jiajie Xu

**出处：** EMNLP 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-emnlp.1793/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1793.pdf)

**方法重点：** 把邻层token共识与当前层独有信号结合，再按层间分歧和注意力熵调整缓存预算。

**方法与机制：** 滑窗注意力作为local分数；半径2的邻层输入相关加权共识加到local，并以ReLU(local-consensus)补充层特有token。sink4/recent64保护，非保护预算10%保diversity；以分歧和熵构造需求，调整PyramidKV式深度预算，并非逐层全局最优。

**训练与辅助成本：** 不训参数，需完整prefill获得各层分数后再压缩；观察窗64/pooling5，邻层未来分数不能当本层prefill前已可得。A10080GB，Llama3.1-8B/Mistral7Bv.3/Gemma3-4B。

**实验协议与预算：** LongBench主表列15个任务项，指标F1/ROUGE/代码等混合均值；RULER只32K niah_multikey_1，不是完整RULER。缓存保留比例与整卡显存、decode吞吐、总时分别报告；效率表具体budget/精度细节不足以拼跨论文排名。

**结果与负例：** 表1 Llama LongBench平均Full46.94，10%缓存34.36对Snap33.90/Pyramid33.93；30%42.41仍低Full。10%Qasper19.99低于Snap20.58，平均领先不等各任务领先。；表2 8K输入/1024输出总时27.88→25.29s，吞吐37.20→41.37token/s；附录表6 32K Full36.77→28.63s，但Snap26.98s更快；128K峰显存31.34→18.39GB。

**适用边界：** 需要完整prefill，主要改善后续解码与缓存，不认证降低原始prefill峰值。多层共识可能错过少数层关键证据，diversity只是启发式补救，不保证因果信息完整。长输出8K/4096总时仅省6.6%；128K比Pyramid稍慢。单次硬件结果和小幅均值优势没有跨任务无损或统计显著性保证。

**正文版本：** EMNLP 2026 · Findings official PDF（EMNLP Findings正式PDF §3—5、表1—2、第2—8页；附录A/B含表6—7第11—12页；未穷尽全部附录）

**日期：** 正式发表月 2026-10

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-emnlp.1793.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-emnlp.1793/)

## [2026-10 · 发表] LKV

LKV: End-to-End Learning of Head-wise Budgets and Token Selection for LLM KV Cache Eviction

**作者：** Enshuai Zhou；Yifan Hao；Chao Wang；Rui Zhang；Di Huang；Jiaming Guo；Xing Hu；Zidong Du；Qi Guo；Yunji Chen

**出处：** EMNLP 2026 · Main · [Paper](https://aclanthology.org/2026.emnlp-main.1183/) · [PDF](https://aclanthology.org/2026.emnlp-main.1183.pdf) · [Code](https://github.com/enszhou/LKV)

**方法重点：** 用可微预算与逐头KV打分网络学习query-agnostic淘汰，并蒸馏冻结Full Cache模型的输出。

**方法与机制：** LKV-H学习静态head embeddings和共享MLP，以Laplace-CDF Soft-TopK分配；LKV-T每头独立MLP仅读K/V，token分数随上下文变化，head总比例不依在线query。teacher KL+hidden MSE，定制Triton乘法attention供训练。

**训练与辅助成本：** Loom约23K混合样本，8A100训练&lt;2h，骨干冻结；额外8.5M/9.56M参数约.11%/.12%。1000step，budget.5→.15/温度1→.001退火。65%原任务族与LongBench重叠但作者声明样本split分离；不能直接指控测试样本泄漏。

**实验协议与预算：** 问题无关压缩，varlen FlashAttention解码，尚非PagedAttention生产认证。表2预算分配器与token打分器交叉消融；预算/模型/硬件与Full一致时仍需计额外MLP、prefill和蒸馏开销。

**结果与负例：** 15% Llama LongBench Full47.48→46.73；RULER128K62.30→55.34，约保88.8%，平均near-lossless不覆盖长检索。去任务族重叠Loom2 46.53/Loom3 45.25，低于原46.73。；200K输出吞吐12.6→40.3token/s约3.19×，prefill却82.40→88.76s慢约7.7%；KV25→3.75GB不是整卡显存同比减少。

**适用边界：** 附录A称0&lt;k&lt;n就有1≤m&lt;n不成立：x=(0,0),k=.1时λ=ln10且m=0；k=1.9时λ=-ln10且m=n。均满足CDF总量，却落到打印闭式分母为0或端支。需要边界分支，不能仅凭开区间排除；这一推导问题不直接证明程序实现存在同样错误。乘法与log-mask在实数下可等价，附录B的全程梯度有限结论仍需归一化分母有界等条件；有1/m中间量不等最终梯度必爆炸。k=1/τ=1仅近似Softmax，非严格恒等。

**正文版本：** EMNLP 2026 · Main official PDF（EMNLP正式PDF §3—5第3—9页；附录A/B第11—14页、C/D设置第14—17页；有界CDF反例核算，非模型/作者代码运行）

**日期：** 正式发表月 2026-10

**结果版本入口：** [Body](https://aclanthology.org/2026.emnlp-main.1183.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.emnlp-main.1183/)

## [2026-10 · 发表] KV Faithfulness

Does Accuracy Equal Evidence? Reasoning Faithfulness under KV Cache Compression

**作者：** Mengting Ai；Jingrui He；Yue Guo

**出处：** EMNLP 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-emnlp.350/) · [PDF](https://aclanthology.org/2026.findings-emnlp.350.pdf) · [Code](https://github.com/famous-blue-raincoat/Safe_KV_Compress)

**方法重点：** 固定完整推理轨迹后只压其KV，分别测答案、可审计推导和抗错误提示，诊断准确率掩盖的证据损失。

**方法与机制：** Full模型先生成think r，prefill相同q+r，保护question缓存，仅压r后在&lt;/think&gt;继续生成可见理由与答案；不是重评同一段文字的正确性。另插start/middle/end错误答案、替换错误推理块；RWAC同时按全部样本和答案正确子集归一。

**训练与辅助成本：** 不训练新压缩器；Qwen3-8B主实验，R1-Llama8B/Qwen30B扩展，10淘汰方法+KIVI2bit。H10080GB BF16、kvpress0.5.1，主256保留预算很激进；3seed，Claude judge另400条人审/二judge与50条第二人交叉。

**实验协议与预算：** Faithfulness在此是错误claim下答案稳定性/定向采纳，非完整因果忠实性；稳定地错也可高fidelity，故需合看正确率。KIVI保全部位置但低bit，与256淘汰不是同字节budget对照，不能认定量化普遍优于淘汰。

**结果与负例：** 表3 GPQA Full57.7%/正确答案中错链42.3%，LagKV57.9%却错链90.2%；AIME Snap50.0低Full67.4，错链65.5%对4.3%。同答案匹配子集Snap推导退化64.8%，KIVI4.2%。；表9 AIME KV2052.8→63.6MiB，但decode19.90→20.02ms/token未变快。在线2048预算AIME Snap26.7%/fidelity30.0，Full56.7/91.1，与固定trace256诊断分开。

**适用边界：** 固定trace已含answer cues，适合隔离信息保留，不能当完整线上生成收益。表3 KIVI RULER64.3低Full78.9，不是所有任务都近Full；IFEval无同样崩溃，结论任务依赖。judge把partial/无理由/unjudgeable均归不充分，衡量可审计可见说明而非内部计算真因；高人评一致仍是抽样验证，不认证每句所有事实。相关方法排名不证明独立KV“答案模块/证据模块”。

**正文版本：** EMNLP 2026 · Findings official PDF（EMNLP Findings正式PDF §2—4第2—8页；附录A.1—A.3第14—16页、B第18页；未读全部补充实验）

**日期：** 正式发表月 2026-10

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-emnlp.350.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-emnlp.350/)

## [2026-10 · 发表] Entropy-Guided

Demystifying Entropy Conflict: Why Reasoning Compression Stalls in Large Reasoning Models

**作者：** Hourun Zhu；Yang Gao；Wenlong Fei；Jiawei Li；Huashan Sun；Bowen Ren；Chengzhi Hu

**出处：** EMNLP 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-emnlp.837/) · [PDF](https://aclanthology.org/2026.findings-emnlp.837.pdf)

**方法重点：** 先用只奖励短正确轨迹的阶段压缩，再提高采样探索恢复能力，研究长度与正确性目标的冲突。

**方法与机制：** 训练集rollout校准最小L使clipped accuracy约30%，得到4096；超长置0，正样本绝对advantage×指数长度reward，400step后再400step标准组相对更新并保软长度惩罚。entropy用于诊断，不是线上熵门控早停。

**训练与辅助成本：** DS-R1-Distill1.5B/7B，DeepScaleR、VERL，8A800、每题8rollout，无KL，训练校准不碰测试。两个阶段仍各含正确性与长度权衡，不等数学上完全消除多目标冲突。

**实验协议与预算：** 报Pass@1、响应length和L-Acc效用；L-Acc以各base长度归一，同模型比有用，不能当统一跨模型计算或费用。案例将think计算移到post-think，需保留完整生成长度口径；未有墙钟、峰显存和训练总token账。

**结果与负例：** 表1 1.5B MATH87.2/5485→87.4/1180，AIME33.3/16927→36.7/3634；7B MATH93.4→92.4、AIME56.7→53.3、Olymp56.2→53.5有损。；附录2048更短但准确较低，8192时AIME43.3/6662高于4096的36.7/3634；默认4096是经验折中非最优保证。GPQA7B49.49→48.48、8570→4944。

**适用边界：** 定理只构造某一方向v的梯度投影在特定λ*相消，不证明整个梯度为0、Pareto驻点或训练必停。标量反例可在v抵消同时其他方向继续改进，不能把方向等式外推全局困境。高熵与gradient norm相关R≈.87不证明更新符号、连接词导致冗长或阶段法唯一修复；OE/OE*是特定实现/训练控制，不能推所有混合目标无效。正样本绝对advantage也改变优化对象。

**正文版本：** EMNLP 2026 · Findings official PDF（EMNLP Findings正式PDF §3—5第3—8页；附录A—E第12—14页，含定理、训练参数和消融）

**日期：** 正式发表月 2026-10

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-emnlp.837.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-emnlp.837/)

## [2026-10 · 发表] RRK

Efficient Listwise Reranking with Compressed Document Representations

**作者：** Hervé Déjean；Stéphane Clinchant

**出处：** EMNLP 2026 · Main · [Paper](https://aclanthology.org/2026.emnlp-main.1336/) · [PDF](https://aclanthology.org/2026.emnlp-main.1336.pdf)

**方法重点：** 离线把文档压成8个soft位置，再用一次listwise forward给候选文档排序。

**方法与机制：** PISCO式文档+memory tokens取hidden，LoRA compressor与reranker联合RankNet蒸馏；输入query/8位置文档+separator/重复query，以末query和各separator余弦评分，无逐文档ID生成。研究对象是reranker输入表示压缩，非纯检索小模型。

**训练与辅助成本：** SPLADE top50、Jina0.6B teacher，MSMARCO .5M queries，每题16docs，另E2Rank .15M/BGE1.23M variants；2epoch约48h单A100，另PISCO预训练。annotation-free指没有新人工相关性标注，仍需teacher评分。

**实验协议与预算：** A100FP16/FA2，Jina因不兼容用SDPA；只计query scoring，离线压文档排除，加载预计算表&lt;10%计入但跨query batching可不同。主表SPLADE top50、另BM25 top100/12集macro与pooled不同，不能拼表取最好。

**结果与负例：** 表1 RRK listwise BeIR nDCG58.4、.06s/query；Jina59.8/.28s，Qwen4B60.3/1.25s，节省时间同时平均质量略低，非全面同精度。；长文2048 DL20 RRK68.6，Qwen0.6B63.7，相对约10×；Table7 PE-Rank/E2Rank latency取文献估算，并非统一硬件与软件栈的直接测量。

**适用边界：** 正文§4写8B、摘要/表1与表2写7B，记录骨干命名冲突，不自行改为另模型。16×基于训练128→8；2048→8为256×序列位置缩短，不等256×向量存储字节下降。完整RAG还要检索、压缩更新与回答，局部rerank加速不等最终answer保真/端到端速度。macro不显著不是等效检验；Wikipedia fact-checking集有明显劣势。未确认独立作者源码入口。

**正文版本：** EMNLP 2026 · Main official PDF（EMNLP正式PDF §3—6第3—8页；表1/2/3/5/7和计时设置；第2页相关框架，部分表间文字有排版重复）

**日期：** 正式发表月 2026-10

**结果版本入口：** [Body](https://aclanthology.org/2026.emnlp-main.1336.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.emnlp-main.1336/)

## [2026-10 · 首挂] Foveated Compression

Foveated Compression: Selective High-Resolution Preservation for Token-Efficient VLMs

**作者：** Donghyun Han；Jangho Park；Yuseok Bae

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2610.07729) · [PDF](https://arxiv.org/pdf/2610.07729v2) · [Code](https://github.com/Donghyun99/Foveated-Compression)

**方法重点：** 在固定视觉输入预算中保一个高分辨率区域，并用强降采样与穷举区域oracle诊断选择器的真实差距。

**方法与机制：** 冻结Qwen2.5-VL7B，32.77M残差merger将3×3局部并为1；10.8M selector读native/compressed/difference/位置及问题embedding，选3×3九区域之一恢复native。均匀N/9=11.11%，K1混合17N/81=20.99%；MRoPE保持原坐标，无额外LLM prefill。

**训练与辅助成本：** merger以冻结teacher自生成答案行为蒸馏，selector却需九区域穷举任务评分/GT与tie-aware监督；不能把全方法称无标签。视觉encoder仍完整高分辨率执行一次，训练辅助开销非零。

**实验协议与预算：** 几何对齐尺寸可被252整除，短答案greedy最多16；MME/28宏平均。19.82%与20.99%并非严格相同实际token，2×resize24.57%另列。78.5%九动作全tie，随机命中winner约40.65%而非1/9。

**结果与负例：** 表1八任务37610例宏均值Native78.85、learnedK1 69.61、random67.98、fixed68.48；matched resize19.82%为70.99，比learned高1.38pp，paired95%CI\[.707,2.062\]。；同K1 oracle82.73高于native，但需测试答案择九区域，不可部署。均匀64.62 vs iso-resize64.86不显著不等于等效。表2去问题69.80对完整69.77，未证明问题条件本身贡献。

**适用边界：** prefill-free failure probe AUC.5239、第一token后entropy.7651（OOF .5476/.8072），是失败预测不是区域优选；后者已经支付LM计算，不能免费给selector用。无墙钟/FLOPs实测，不据token量宣称E2E更快。作者arXiv/README声称NeurIPS2026 VLM4RWD Workshop，官方活动存在但该项未确认该论文录用清单，保预印本；绝非NeurIPS主会。一个骨干、粗K1动作与高度tie限制泛化。

**正文版本：** arXiv 2610.07729v2（arXiv v2 PDF §3—5、表1—3、merger/selector与matched probe；作者固定commit README资源身份）

**日期：** 预印本首挂 2026-10-06

**结果版本入口：** [Body](https://arxiv.org/pdf/2610.07729v2)

## [2026-10 · 首挂] TB-MAD / Read or Think

Think More or Read More? A Token-Budget Theory of Reasoning with Shared Context

**作者：** Manh Nguyen；Sunil Gupta；Hung Le

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2610.23246) · [PDF](https://arxiv.org/pdf/2610.23246v1)

**方法重点：** 以每个Agent共享的读写窗口建模“读同伴”挤占思考空间，用单Agent标定选择群体规模。

**方法与机制：** 可生成空间g=W−q−c−(n−1)m，拟合饱和单Agent准确率曲线，再用相关错误的投票近似优化n。假设同质Agent、错误等相关、错误答案集中度和方差结构；连续解还需可行域与整数选择。

**训练与辅助成本：** 不训练模型参数，但要单Agent探测拟合，标定预算并非零。五个3B—12B开放模型、GSM8K/MATH500/MMLU-Pro/CSQA；前40%标定后60%评测，三seed、T1/vLLM。

**实验协议与预算：** 公平条件核心是每Agent可见上下文窗口，而非所有模型总GPU、总token或美元预算相同。peer revision可提高准确率上限0—6.7个百分点，初始轮投票理论不自动涵盖该收益。低预算地板效应与非地板单元分列。

**结果与负例：** 表2紧标定预算1M/2M时平均regret1.40个百分点，对比learned1.58、Star1.95；较大标定预算下SuccessiveHalving可超过TB-MAD，不称全部预算最佳。；980个匹配窗口和群体规模设置中，self-consistency匹配或胜过debate约93%；配对检验57%显著SC更好、0.5%显著debate更好、42.5%不可区分。

**适用边界：** 准确率随预算单调饱和为拟合假设；实际过度思考可能不单调。唯一最优性依赖额外形状条件，相关错误也不必恒定。“多读少想”的结论限定共享窗口约束和当前通信设置，不证明所有多Agent都劣于单Agent。仅阅读主要理论陈述及主实验，未独立审计全部39页证明。

**正文版本：** arXiv 2610.23246v1（arXiv v1 §3—5、表2及980 matched-cell结果；定理假设与局限）

**日期：** 预印本首挂 2026-10-16

**结果版本入口：** [Body](https://arxiv.org/pdf/2610.23246v1)

## [2026-10 · 首挂] ASTC

In-Model Context Compression with Agentic Soft Tokens for Long-Horizon LLM Agents

**作者：** Xuning He；Kai Fan；Runyu Zhang；Binghuan Wang；Yuxiang Zhang；Xue Jiang；Yihong Dong

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2610.41291) · [PDF](https://arxiv.org/pdf/2610.41291v2)

**方法重点：** 利用混合GDN-attention模型的原生状态选择可合并片段，在模型内部生成可复用软token并保留精确硬信息。

**方法与机制：** 早层先读取完整新后缀，用GDN创新量与端点恢复残差选择未保护位置，固定谱基、截尾均值FP32池化并经相对误差门控；数字/标识符/API和动作边界保留硬token。早层仍长序列，下游层缩短KV并复用，避免反复压缩已有soft span。

**训练与辅助成本：** 不更新参数；主体冻结Qwen3.5-9B混合GDN-attention，需要内部状态、KV改写及模型特定保护规则。理论的条件KL依赖未被选择器统一控制的下游Lipschitz误差；不保证任意未来轨迹等价。

**实验协议与预算：** AppWorld、Office及八项客观QA，完整Agent轨迹统计包含辅助压缩调用的attention pairs。固定续写/单次commit实验控制轨迹后测局部影响，自主运行会产生不同轨迹，二者证据分开；未用pair数换算实测墙钟加速。

**结果与负例：** 表1 Office：成功率48.42→54.74%，Attention Pairs为Base的40.16%（少59.84%）；AppWorld32.14→33.33%，Pairs80.56%。DKV是query-cache交互次数，不是实际缓存字节。；表2去除精确保护，AppWorld33.33→20.83%，Pairs反而更低；更短可能丢必要信息。随机/隐藏状态对照的成功差95%CI跨零，不称已显著胜过所有选择器。；表3 Qwen3.8-27B78.57→77.98%、Pairs少35.57%；KimiLinear低绝对基线1.47→4.41%，不据此宣称跨架构普遍保质。

**适用边界：** “soft空间包含hard空间”是表示能力陈述，不能证明实际ASTC经验质量最优；局部KL界不等于完整Agent成功保证。保护规则漏检、早层未压缩、混合架构依赖和阈值校准均限制迁移；对已训练外部压缩器的12—194×pairs/success含任务成功差，不能当同质量速度排序。

**正文版本：** arXiv 2610.41291v2（arXiv v2 PDF §4—6、表1—3；条件定理及单commit/保护消融；未穷尽全部附录证明）

**日期：** 预印本首挂 2026-10-30

**结果版本入口：** [Body](https://arxiv.org/pdf/2610.41291v2)

## [2026-11 · 发表] EnComp

EnComp: Lightweight Encoder-Only Context Compression for Retrieval-Augmented Question Answering

**作者：** Thao Do；Dinh Phu Tran；An Vo；Seon Kwon Kim；Daeyoung Kim

**出处：** AACL-IJCNLP 2026 · Main · [Paper](https://aclanthology.org/2026.aacl-long.39/) · [PDF](https://aclanthology.org/2026.aacl-long.39.pdf)

**方法重点：** 以小encoder一次编码query—passage，预测句子删除引起的自模型可答性差，再阈值抽取证据。

**方法与机制：** ModernBERT-large395M，整passage池化doclogit和句子vector；训练对每句redact，以stopgradient(zfull−zredacted)软target配SmoothL1、critical正负ranking、docBCE/zeroanchor。线上一次forward每passage，先docgate再句子分数/预算，按原序拼接。

**训练与辅助成本：** HotpotQA train随机30%、9:1训验，保critical sentence监督，4090 LoRA；counterfactual额外forward在训练支付。多个passage分别压，不是一次联合编码全部检索文档；reader不改参数。

**实验协议与预算：** 五QA两reader×k5/20分两级平均，k20/.045与总体/.029不是同点；cl100k token长度、Lat为完整压缩流程，包含分句但不包含reader回答时间。三次实验采用不同batchsize，不等固定设置三seed置信区间。

**结果与负例：** 正式表1 8B/Hotpot top20 Raw EM31.1/F141.7→本33.2/44.4，compress.045秒/留13.8%；NQ却37.2→36.2。70B/2Wiki AttnComp32.7/39.5高于本32.2/38.4，不是各项最优。；图1/§4.2 compressor峰1.86GB、.045秒，相对最强质量baseline约3.7×省compressor显存和2.75×快；表2平均本34.3EM/.029秒，对Attn33.8/.080秒，但保19.2%对16.5%，预算未同量。

**适用边界：** 自模型doclogit删除差和Hotpot critical标签不是下游reader实际反事实因果效应，独立passage不显式学习跨文档组合冗余/互补。需要域标签，不能把一次推理当无监督训练。QASPER dev本EM9.9/F121.3低于Provence10.0/22.5；不能从优势摘要推所有非Wiki无损。约3×速度是压缩器比较，不是完整RAG或所有reader提速3×。

**正文版本：** AACL-IJCNLP 2026 · Main official PDF（AACL-IJCNLP正式PDF §3—7、表1—5、图1—3，3—8页；主训练与不同retriever/语料评测）

**日期：** 正式发表月 2026-11

**结果版本入口：** [Body](https://aclanthology.org/2026.aacl-long.39.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.aacl-long.39/)

## [2026-11 · 发表] CONCISON

Not All Tokens Are Equally Important: Auditing and Compressing Redundancy in LLM Reasoning

**作者：** Nguyen-Khang Le；Dieu-Hien Nguyen；Dinh-Truong Do；Minh Le Nguyen

**出处：** AACL-IJCNLP 2026 · Main · [Paper](https://aclanthology.org/2026.aacl-long.268/) · [PDF](https://aclanthology.org/2026.aacl-long.268.pdf)

**方法重点：** 用tokenizer感知缩写、去话语冗余和箭头推导三条提示规则，一次生成较短推理。

**方法与机制：** 在155候选缩写中只保tok成本降低的32—71对；约300token系统prompt对比约30token CoT，要求保留数值、单位、公式、否定和代码，L1/L2/全版递增强度。所谓hard invariant实际是提示指令，不是受约束解码器。

**训练与辅助成本：** 无参数训练，16开源模型entropy诊断、18模型五benchmark生成；FineWeb200短prefix作next-token JS/argmax实验。T0/max4096，Qwen关闭thinking、Nemotron none、gpt-oss low，非默认长推理模式；matcher使用成功样本交集。

**实验协议与预算：** Efficiency=准确率/(千输出token×总参数B)，MoE总参数非活跃计算、也非实付费用；300token输入前缀、prefix cache命中与API hidden reasoning没有全账。匹配交集的缺失机制可能依提示，不能仅凭同模型保证抽取误差相消。

**结果与负例：** 表1 GPT-OSS120B 1675→644输出token(-62%)但准确68.8→65.8；Gemma31B75.8→73.4，GPQA单模型可掉11pp；Ministral3B平均掉15.3pp、Nemotron30B token反增16%。；表2六strong models全版平均减42.4%而精度58.0→57.1；原表ΔAcc却印-1.1pp，与所列58.0/57.1的-.9pp不一致，保留矛盾不拼接。L2减37.9%、约58.3，跨集均值不等逐题保真。

**适用边界：** FineWeb下一token JS小/argmax一致82—90%不证明完整轨迹或答案等价；附录F Gemma箭头top1仅约65—70%，非所有lever都82—90%。strip-continue允许5—8pp差，不是可验证无损。附录H gpt-oss约10—15%boxed在analysis未提取、Nemotron部分trace stripped；对不同prompt“影响相同”未被独立验证。输出token×总参数只作代理；更短过程不必保留全部原数值语义。

**正文版本：** AACL-IJCNLP 2026 · Main official PDF（AACL-IJCNLP正式PDF §2—7/Limitations第2—9页；附录D—H含strip/缩写/箭头/配置第13—15页；未穷尽全21页）

**日期：** 正式发表月 2026-11

**结果版本入口：** [Body](https://aclanthology.org/2026.aacl-long.268.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.aacl-long.268/)

## [2026-11 · 发表] Compression + Retrieval

Efficient Many-Shot In-Context Learning with Task-Level Compression and Instance-Level Retrieval

**作者：** Masayuki Kawarada；Ukyo Honda；Sho Takase

**出处：** AACL-IJCNLP 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-aacl.179/) · [PDF](https://aclanthology.org/2026.findings-aacl.179.pdf)

**方法重点：** 用压缩的完整示例池传递任务规律，再补少数原文检索示例，分析全局规则与稀有例外的干扰。

**方法与机制：** 同pool比较Full/BM25 top8/同模型摘要/ExpectedAttention KV删75%，及各自+top8。所谓Latent是保留KV状态，非新训练softencoder；只压demonstration prefix，system/query与检索原文不压。

**训练与辅助成本：** 免权重训练，Qwen14B关闭thinking/Gemma27B BF16 greedy，11 ManyICLBench任务，1K—16K池长跨3seed；synthetic每seed/预算256题，原始例外明确override default。

**实验协议与预算：** 单A100每query测检索/prefill/decode，prefix构建/压缩在共享pool题间摊销，summary生成额外离线排除；只给图中latency frontier，不臆造精确倍数。组合比单latent额外8条原文，pool同一并不等实际total budget相同。

**结果与负例：** 表1 Gemma Banking77 .780→Latent+Retrieve .835；但GSM Latent .934高于组合.925、Full .905，ARC .904→组合.873，非一律互补。；synthetic Global Full.572/检索.440/组合.566；Local Exception 检索1.000、Latent.158、组合.871。例外在删75%时Latent仅.009，强压组合例外.214，明明检索到override仍被default压倒。

**适用边界：** 合成设计故意隔离规则/例外，可解释某失败但不能把“例外必先丢”推广所有压缩器/真实分布。检索取到相关证据也不保证模型优先服从。全长池、保留率和追加例子分别记；结果多数是跨长度均值，不能当同成本同长度的全局最优分配；还未自适应选择检索数或预算。

**正文版本：** AACL-IJCNLP 2026 · Findings official PDF（AACL-IJCNLP Findings正式PDF §2—5第2—5页/Limitations第6页；附录A/B第7—8页（任务、例外生成和KV配置））

**日期：** 正式发表月 2026-11

**结果版本入口：** [Body](https://aclanthology.org/2026.findings-aacl.179.pdf)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-aacl.179/)

## [2026-11 · 公开记录] EffComp

EffComp: Efficient Prompt Compression via Hybrid Reinforcement &amp; Supervised Learning

**作者：** Romtham Tungsununtham；Piyawat Lertvittayakumjorn；Atiwong Suchato；Peerapon Vateekul

**出处：** AACL-IJCNLP 2026 · Findings · [Paper](https://aclanthology.org/2026.findings-aacl.49/) · [PDF](https://arxiv.org/pdf/2611.02766v1)

**方法重点：** 在跨文档句子抽取器上结合监督预训练、GRPO及优质rollout回放，联合学习QA表现与压缩率。

**方法与机制：** 可先对30篇检索文档重排保留10篇，ModernBERT在query及所有候选句子的\[SEN\]位置并行预测。先用答案字符串标签训练，后用准确性/压缩联合奖励做单步group bandit式GRPO，每轮保存优质动作做监督更新。

**训练与辅助成本：** 目标Gemma-2-9B-IT，Contriever/MSMARCO与2018Wiki检索，四个英文QA集；训练过滤full答错和no-context已答对样本。阶段I RTX3090、阶段II A10040GB，NF4读取器；单次greedy评测最多10输出token。

**实验协议与预算：** HQA/2Wiki/NQ/TriviaQA与LongBench；Cβ是准确率与删减率的加权调和分数，Raw删减率0使Cβ=0，并非Raw回答质量零。阶段II超过2048输入被过滤，selector亦有长度上限，分布/截断和reader量化影响可比性。

**结果与负例：** 表1 HQA Raw准确率34.6；无reranker EffComp37.4/26.8×，BGE36.3/39.5×；2Wiki Raw29.1、BGE25.0，强压缩并非所有任务保质。；附录C.7表11：A10040GB、Gemma2-9B、500 HQA样本、batch1，Raw总1.84秒，Jina版本压缩0.04+读取0.82=0.86秒，约53.3%下降；BGE总0.90秒。；表12 Jina压缩约1.2TFLOPs；它是操作量而非硬件TFLOP/s。BGE分项2.1+0.3但总写2.5的舍入/口径差异不自行修正。

**适用边界：** NLI评估把neutral与contradiction均计作幻觉，且judge差异很大，不当人评真实幻觉率。效率实验是短答案、单卡、500样本工作点，不外推长生成或在线并发；GRPO和reranker的离线/在线成本要分别计入。

**正文版本：** arXiv 2611.02766v1（§3—5，表1—3；Limitations；附录B、C.7—C.8表11—13）

**日期：** 公开记录 2026-11-02

**结果版本入口：** [Body](https://arxiv.org/html/2611.02766v1)

**发表来源：** [Venue](https://aclanthology.org/2026.findings-aacl.49/)

## [2026-11 · 首挂] VerKV

Verify Before You Fetch: Reliable KV Cache Compression for LLM Inference

**作者：** Devanshu Jha；Gaurav Kumar；Agniva Chowdhury；Kumar Krishna Agrawal；Aditya Desai

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2611.11319) · [PDF](https://arxiv.org/pdf/2611.11319v1) · [Code](https://github.com/epsilon-prime/verifiedKV)

**方法重点：** GPU保留随机枢纽与key草图，CPU保留完整KV；先验证误差，再按查询补取所需条目。

**方法与机制：** PoissonComp按重要性确定独立Bernoulli采样概率，预算为期望而非每次精确大小；sink/近期条目确定保留。KVFetch以收缩估计与Bernstein证书判断注意力归一化分母误差，按草图排序补取CPU条目；GQA共享KV头取并集。

**训练与辅助成本：** 无需模型参数训练；需要白盒KV、CPU完整缓存及定制内核。理论假设固定查询独立于最初采样、精确草图、收缩系数及取回顺序不依赖采样结果；实现只验证分母D，不是完整模型输出的概率正确保证。

**实验协议与预算：** 质量评测KVPress，三模型BF16，RULER4项各50题、LOFT5项各25题，32K/128K；系统评测为vLLM fork、单H100。表2每query-head决策/每KV-head步/每forward缓存读取，与表1每生成token字节分母分开；2-bit草图1.76%全缓存已计入驻留预算。

**结果与负例：** 表1 Qwen3-4B、8×GPU驻留压缩：平均任务得分为Dense的100.1%、驻留12.5%、每生成token取回2.6%；Qwen3.5-9B同预算为90.6%。这些是相对任务分数，不是答案准确率100.1%。；§5.4 Qwen3-4B/RULER32K/16×、默认ε0.05：decode比完整CPU卸载快1.6×，端到端约少5秒；不是相对完整GPU驻留加速。ε0.5时36.6ms/token，完整驻留仅5.8ms/token。；§5.5/Fig5：精确草图失效率&lt;0.7%，2-bit近似草图在ε0.01/0.05/0.1却超过目标δ10%；默认实现不能直接继承精确草图的证书保证。

**适用边界：** 完整KV仍存CPU，没有把整机缓存容量同时缩至GPU比例。部署草图近似误差未纳入证书；自回归自适应查询与固定查询理论假设亦须区分。greedy补取不证明全局最小传输；高压缩、长上下文和不同模型质量仍下降。无需CPU取回的query-head比例不等于整层免传输比例。

**正文版本：** arXiv 2611.11319v1（arXiv v1 §3—5、表1—2、图3—6；定理条件与实现边界；非全部证明独立审计）

**日期：** 预印本首挂 2026-11-08

**结果版本入口：** [Body](https://arxiv.org/pdf/2611.11319v1)

## [2026-11 · 首挂] OpticalRAG

OpticalRAG: Pixel-Space Compression for Token-Efficient Retrieval-Augmented Generation

**作者：** Senhao Liu；Yuheng Zhang；Chunyu Wei；Yueguo Chen；Xinran Zhang

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2611.13675) · [PDF](https://arxiv.org/pdf/2611.13675v2) · [Code](https://github.com/brighterr/OpticalRAG)

**方法重点：** 离线将文本排成图像并索引视觉patch，在线以文本query检索，再蒸馏为16个注入冻结LLM的软prefix。

**方法与机制：** DeepSeekOCR冻结encoder每640²页100×1024视觉向量；query过完整Qwen末层hidden、Wq+maxpool查FAISS top256，按原序排并可重排为伪平方网格depthwise↓2。16个learned query带qglobal，两层8头crossattention+MLP桥接3584维prefix，LLM再做选项logit预测。

**训练与辅助成本：** 冻结encoder/Qwen2.5-7B，仅训练QDC/bridge；重构Wikipedia+C4 3800/200，SQuADv2/DROP/CoQA11400/600 train/dev。不是不训练对齐，只是不另做contrastive训练。GPU数、完整训练时长/在线E2E未报，不补造。

**实验协议与预算：** 仅多选QA，下一token选A/B/C/D不生成长答案。16只计visualprefix，还加最多1024token问题/选项/指令，并先付query完整LM前向；离线排版/编码/检索存储不进这16分母。CAP=S×((12001)/(B+1))^.05且仅S≥closedbook获bonus，是作者自定效用。

**结果与负例：** v2表1 LBv2完整503题，closedbook30.62、普通RAG31.41、LLMLingua2 28.23、Optical35.79；BAMBOO本61.0低于RECOMP75.5，CAP却84.67高于81.80。；Figure4 query-driven Avg35.57对meanpool32.16，不与主表35.79混为同聚合点；long子集meanpool33.33反高于query31.48。16最优总体不证明所有长输入同预算最佳。

**适用边界：** 定理5.1假设固定probe唯一margin、低秩充分答案统计及Lipschitz readout，存在full-width heads和任意Φ；不保证真实固定8头/冻结Qwen、检索丢失或图像编码无损。非所有长文可由16token无损复原。检索序列伪网格并非原页邻接；CAP不是标准accuracy或实际费用。表closedbook Len0却CAP不放大，与文字S≥S0公式有特例未清；该标量不能替代raw质量—总成本曲线。

**正文版本：** arXiv 2611.13675v2（arXiv v2 PDF §3—7、定理5.1/表1/图3—4；附录D.7—D.8表10—11与选项协议，PDF4—10/27—28页；v1 HTML仅早期定位）

**日期：** 预印本首挂 2026-11-10

**结果版本入口：** [Body](https://arxiv.org/pdf/2611.13675v2)

## [2026-11 · 首挂] SemGeo

Semantic-Guided Geometric Decoding for Token-Efficient Visual Grounding

**作者：** Zhaojie Chen；Junyan Yang；Le Yang；Qi Dang；Yucheng Huang；Qianyi Che；Zhaoqiang Chen；Xinqi Zhu；Qiang Zhao

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2611.22577) · [PDF](https://arxiv.org/pdf/2611.22577v1)

**方法重点：** 把每物体四坐标的串行输出换为一个粗网格proposal，再用小几何decoder并行恢复精确边框。

**方法与机制：** 32×32网格token仍自回归枚举实例；取proposal之前位置四层hidden，四坐标query先读语言层再读保留的全部visualfeatures，再坐标selfattention，1000-bin分类并行输出。decoder11.02M不含新增词表，复用生成特征无第二backbone pass。

**训练与辅助成本：** Qwen3VL2B两阶段SFT+GRPO，配置数据10.40M/4.47M/100.13K annotation records，60k/15k/1.3k steps；SFT24GPU、GRPO8GPU。Gaussian coordinate CE联合训练LM与decoder；GRPO用类别内一对一匹配F1/IoU/grid reward，非免训练外挂。

**实验协议与预算：** 三run均值、计时SD，单GPU/batch1，生成时间含几何decoder；mean per-image boxes/s并非总boxes/总时间。保留输出框数不同（vLLM8.46 vs Qwen4.54），报告recall与F1，不能按每框恒定长度推效率。

**结果与负例：** 表V vLLM/Qwen3VL2B输出239.81→29.76token，生成1532.4→223.6ms、F1@.5 64.17→73.27；同2B RexOmni-Style56.64token/299.6ms，对SemGeo223.6ms而非6.85×同架构纯收益。；Transformers对LocateAnything3B 964.7→837.6ms，meanBPS6.08→7.62（1.25×）；vLLM对RexOmni3B为13.41→27.74BPS（2.07×）。RefCOCOg F1@mIoU76.30低于LocateAnything77.60。

**适用边界：** 主要任务为专门grounding，输出格式重构不是通用语言CoT压缩；基线尺寸/训练不同，同2B坐标风格消融只在COCO另训，不能把全部收益归因少token。表IV Gaussian对onehot F1@mIoU+0.74，网格32×32对共享token+5.33，来自独立单数据训练协议；不混主多任务模型表I高分。保全部visualtokens，仅输出几何省串行步骤。

**正文版本：** arXiv 2611.22577v1（arXiv v1 §III—IV、表I—V、图3—4；训练与native vLLM/Transformers分开）

**日期：** 预印本首挂 2026-11-17

**结果版本入口：** [Body](https://arxiv.org/pdf/2611.22577v1)

## [2026-11 · 首挂] SOC

Omni-modal Compression can be Surprisingly Simple

**作者：** Zhiyuan Liang；Pengcheng Wang；Jianyu Zhang；Jiashu Yang；Wangbo Zhao；Yang You

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2611.39519) · [PDF](https://arxiv.org/pdf/2611.39519v1) · [Code](https://github.com/jerryliang24/Simple-Omni-Compression)

**方法重点：** 以均匀时间配额和encoder显著性/特征多样性作为强简单基线，再在中层用问题attention精炼多模态上下文。

**方法与机制：** stageI按时间grid均分visual预算，.7比例saliency+.3独立初始化farthest-point DFC，audio按2秒窗归一saliency选；stageII中层textquery重选visual，audio主导LongShOT改精炼audio。Triton分块复用FA2 logsumexp，不物化完整attention；vLLM内管理分层有效长度。

**训练与辅助成本：** 免参数训练；Qwen2.5Omni3/7B与Qwen3Omni30B-A3B，H200/BF16/FA2。35%等ratio是跨层平均(r1+r2)/2，非所有层35%或原始输入只留35%。视频2FPS最多240帧，grid为相邻两帧。

**实验协议与预算：** QA greedy最多8token，长生成1024、会话4096且每目标turn用reference-answer history，不是自生成历史连续rollout。random三seed，其余未称全多seed显著。LongVALE/LongShOT固定100视频成本分解，单题latency与batch16 turn/s提升2.62×不同分母。

**结果与负例：** 表9 LVOmni/7B 555.4→237.3TFLOPs、1.657→1.123秒（1.48×），accuracy32.5→32.1；3B1.263→1.005秒/33.0→33.2。较快FastV.980秒质量31.7，不能称SOC最快。；LongShOT35%表10 rubric33.2→28.2，4.95→2.98秒；Table19 LongVALE35%完整12.284→9.997秒，而主表1.55→1.10只embedding+select+prefill。输出287.4→237.6，E2E也受变短影响。

**适用边界：** 同layer平均token不等同实际FLOPs/attention实现完全公平；FastV/SparseVLM为达到audio预算被扩展，非原方法原生。Qwen7B LVOmni35% SparseVLM32.1与SOC32.1并列，15%多项仍降。简单框架依然支付encoder/中层score和定制kernel成本，局部评分kernel5—10×不能作全pipeline同幅加速。长期会话rubric损失与goldhistory协议不能被省token结论覆盖。

**正文版本：** arXiv 2611.39519v1（arXiv v1 §2—4.7、表8—16/图3—4；附录E表19完整阶段时延、输出长、peakmemory，非所有appendix已审）

**日期：** 预印本首挂 2026-11-29

**结果版本入口：** [Body](https://arxiv.org/pdf/2611.39519v1)

## [2026-12 · 公开记录] Soft Compression · New Knowledge

How Does Soft Context Compression Adapt to New Knowledge? Test-Time Refinement on Top of Supervised Training

**作者：** Yu-Chi Lin；Pin-Zu Li；Keng-Chi Liu；Yun-Nung Chen

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2612.00825) · [PDF](https://arxiv.org/pdf/2612.00825v1) · [Code](https://github.com/Yuchi017/soft-compression-new-knowledge) · [Data](https://github.com/Yuchi017/soft-compression-new-knowledge/tree/main/data)

**方法重点：** 用知识替换、真实更新、新事件和新领域检验软压缩损失，并在索引时以重建梯度细化存储向量。

**方法与机制：** 从压缩器输出向量开始，冻结生成器所有权重，以原文重建损失做少量Adam更新，细化后的同数量向量替代原索引。没有使用问答标签进行逐段细化；但其上游压缩器仍经过训练。

**训练与辅助成本：** 检查发布的Mistral-7B PISCO/xRAG，并在Qwen3.5-4B、Llama-3.2-3B上控制压缩器/读取器训练方式。默认gold passage隔离检索错误；另有五段输入。学习率等在200个Web QA测试问题上选择，并另报剩余800题。

**实验协议与预算：** Swap、Update(266)、Fresh(914)、Web QA等；作者自建模型与发布模型的训练、输入段数和指标不同，论文比较各自raw-reader缺口，不按绝对准确率跨模型排榜。PISCO top-1细化K=10，top-5 K=50；时间表来自自建Qwen模型，不是PISCO/Mistral质量表的同配置。

**结果与负例：** 表1，PISCO/Mistral、Fresh、gold passage top-1：raw 0.872，压缩0.588，细化0.648。改善6.0个百分点，但仍低于raw 22.4个百分点。；附录D.12表25：Qwen PISCO-like、单L40S、batch16、五段各8向量、生成16 token：raw 1.18秒/批，向量0.54秒/批；索引时10步细化另付约0.32秒/段。batch1约0.4秒，不能套用批量加速。

**适用边界：** 细化只恢复部分损失；新信息集含合成与过滤，仍有数据质量边界。PISCO标准BERGEN集总体变化很小；xRAG在TriviaQA有负结果。索引开销需要复用摊销，不能称作零成本。当前为预印本；数据按作者发布方式访问，不在页面重发测试题。

**正文版本：** arXiv 2612.00825v1（§2—6表1—3；附录A.1；D.12表25—26；E表27—30）

**日期：** 公开记录 2026-12-01

**结果版本入口：** [Body](https://arxiv.org/html/2612.00825v1)

## SmartChunk

SmartChunk Retrieval: Query-Aware Chunk Compression with Planning for Efficient Document RAG

**作者：** Xuechen Zhang; Koustava Goswami; Samet Oymak; Jiasi Chen; Nedim Lipka

ICLR 2026 · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5c1ff00b27ba052039bb41531236baac-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/5c1ff00b27ba052039bb41531236baac-Paper-Conference.pdf)

**方法重点:** 由query与文档元数据预测chunk粒度范围，以压缩编码器直接生成高层嵌入，减少反复摘要。

**方法与机制:** STITCH交替使用普通RL、带hint的RL和困难样本模仿学习；压缩器拟合摘要的嵌入表示，推理时免逐节点生成摘要。伪标签并不保证最优粒度。

**训练与辅助成本:** 压缩编码器拟合生成摘要的嵌入；规划器以STITCH交替普通RL、带提示RL及困难例模仿学习，奖励联合答案、chunk使用、推理长度、格式及伪标签对齐。

**实验协议与预算:** 表1实际列NarrativeQA、QASPER、QuALITY、NQ与OOD NewsQA五项；主表使用GPT-4o judge与Recall@5答案span命中，附录另有ROUGE/F1。图3讨论训练+推理摊销。

**结果与工作点:** 图3在论文模型和价格下的训练/推理摊销交点约为2000次查询；成功伪标签提供指导，未构成最优chunk保证。

**适用边界:** 摘要“五个QA加一个OOD”与表1/§5.1的四个训练内加NewsQA口径不一致，按具体表报告；训练不是零成本，约2000查询的摊销交点只属于图3设置。

**正文版本：**  (ICLR2026正式版§4—5，pp.4—9，表1—3、图2—5。).

**日期：** 2026; year_only


## AdaCache

AdaCache: Adaptive Caching and Context Augmentation for Efficient LLM Serving

**作者：** Zihao Zeng; Siyi Li; Xinyu Yan; Lei Xiao; Wei Yang Bryan Lim

ICLR 2026 · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0c0d84e06a860e20ccd2907bff2b6339-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/0c0d84e06a860e20ccd2907bff2b6339-Paper-Conference.pdf)

**方法重点:** 结合硬前缀、软前缀与独立KV缓存，以不同重算比例和置信门控渐进加入已检索chunk。

**方法与机制:** 一次top-k检索后，prefill阶段逐段扩上下文；末四层最后token的KL与熵决定停止。硬匹配免重算、软匹配低比例重算、独立缓存更高比例重算。

**训练与辅助成本:** 缓存与渐进上下文控制使用预训练Llama3-8B及Qwen3-4B/8B；设置为e5-base-v2检索、512-token块和默认top-6，置信阈值需要校准。

**实验协议与预算:** Llama3-8B、Qwen3-4B/8B，六个知识/QA数据集；RTX 6000 Ada 48GB，512-token块、e5-base-v2、默认top-6，EM与TTFT，图6拆分缓存和ACA。

**结果与工作点:** 图6分开缓存与上下文增补的贡献；实验联合度量EM与TTFT，完整回答速度仍需另计解码。

**适用边界:** 减少的是已召回上下文的处理，不是多轮远程检索；TTFT并非完整生成延迟。收益依赖跨请求复用和查询难度分布，置信门控不等独立正确性验证，需访问隐藏层与KV。

**正文版本：**  (ICLR2026正式版§3—4，pp.4—10，算法1、图5—8。).

**日期：** 2026; year_only


## SARA

SARA: Selective and Adaptive Retrieval-augmented Generation with Context Compression

**作者：** Yiqiao Jin; Kartik Sharma; Vineeth Rakesh; Yingtong Dou; Menghai Pan; Mahashweta Das; Srijan Kumar

ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.661/) · [PDF](https://aclanthology.org/2026.acl-long.661.pdf) · [Code](https://github.com/Ahren09/SARA)

**方法重点:** 把少量原文与单token压缩向量混合输入，并按嵌入新颖性或条件自信息重选证据。

**方法与机制:** 先用Wikipedia做嵌入对齐和上下文重建，冻结读者训练编码/投影；再LoRA适配读者。n=10候选中k=5保留原文，其余每256-token块压成向量；EMB用问题与首候选均值作锚点，迭代最小化集合均值差；CSI用代理LM估计条件惊奇度，二者是不同选择版本。

**训练与辅助成本:** 先用Wikipedia对齐及重构训练encoder/projection并冻结读取器，随后以LoRA适配读取器；预训练为4张A100约36小时。

**实验协议与预算:** 9数据集、5读者/3家族；S2固定Mistral-7B与512/1024输入预算，S1摘要方法比较的后端口径另列。去重建下降7—9 F1；固定n改变k，k=10时两种输入趋同。OOD相关性增益大，但正确性只增0.3—2.2；压缩预训练约4×A100×36小时。

**结果与工作点:** 十个候选、k=5时保留五个原文，其余每256-token段落压成一个向量；移除重构约损失7–9 F1。域外相关性增益高于0.3–2.2的正确性增益。 表11同单位标注TTFT 19.91秒、latency 1.98秒，完整速度比较前需明确两者定义。

**适用边界:** 正文称S1部分基线用GPT-4o，但表1caption称Mistral-7B，不能当完全匹配比较。附表11 TTFT19.91s却Latency1.98s且均标秒，时钟定义未闭合，不能写整链仅2秒或额外开销可忽略。改读者仍须适配，压缩会丢日期和数值细节。

**正文版本：** ACL 2026 proceedings (ACL2026正式PDF §2—3 pp.2—8；A.1/A.3 pp.12—13，B.1—2/C/D pp.14—16，表11 p.20).

**日期：** 2025-07-08; arxiv_first_submission; formal 2026-07


## CORE-RAG

Less Is More: Elevating RAG via Performance-Driven Context Compression

**作者：** Ziqiang Cui; Yunpeng Weng; Xing Tang; Peiyang Liu; Shiwei Li; Bowei He; Jiamin Chen; Yansen Zhang; Xiuqiang He; Rui Zhang; Chen Ma

ICML 2026 · [Paper](https://proceedings.mlr.press/v306/cui26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cui26i/cui26i.pdf) · [Code](https://github.com/ziqiangcui/CORE-RAG-ICML26)

**方法重点:** CORE-RAG以冻结读者的最终答案质量，学习面向问题的文本压缩器。

**方法与机制:** DeepSeek-V3摘要先初始化小压缩器：摘要改善回答则保留，原本无摘要答对但加摘要变差则用空摘要，其余丢弃；再用GRPO优化读者EM加alpha倍token F1，读者始终冻结。主设Qwen2.5-1.5B压缩、14B作答，推理贪心生成短摘要后回答。

**训练与辅助成本:** DeepSeek-V3教师摘要初始化Qwen2.5-1.5B压缩器；性能筛选SFT与GRPO各两轮，冻结Qwen2.5-14B读取器。RL使用8张H20、batch256、5个rollout，alpha由验证选择。

**实验协议与预算:** 2018-12-20 Wikipedia按100词无重叠切段；NQ用DPR、Trivia用DPR/BM25、Hotpot/2Wiki用MS-MARCO Contriever。前两集test、后两集dev；5段训练外推10段，并换读者及NQ转Hotpot。10段条件四集均值EM增3.3125点，四集平均证据token之和由5855降到170。SFT/RL各2epochs，RL八H20、batch256、5rollouts，alpha按验证集选。LongBench与随机噪声另列。

**结果与工作点:** 十段落时四数据集平均EM增3.3125点；四个数据集平均值相加，摘要共170 token，原始证据5855 token。 NQ到Hotpot迁移EM32.15，原文32.99；证据token统计未含问题、指令及few-shot，论文未给实测推理时延表。

**适用边界:** 任务分数保持与原文无损、逐例忠实性分别成立；NQ转Hotpot EM32.15低于完整32.99。随机无关段不代表自适应投毒。证据token排除了few-shot、问题和指令，压缩器还需读取/生成；附录B只有效率分析，未给推理实测时延表。过滤后训练量及独立种子不确定性未明，开放生成奖励扩展属于建议。

**正文版本：** ICML 2026 proceedings (ICML2026正式PDF §3—4 pp.3—9表1—4；附录B/C与D.1/D.2 pp.13—14。).

**日期：** 2026-09-29; formal_proceedings_date; formal 2026-09-29

正式PDF与PMLR均11作者；会议7月6—11，卷出版2026-09-29，首稿日期未知。作者仓库另沿用CORE: Lossless Compression for Retrieval-Augmented LLMs via Reinforcement Learning标签。


## ProphetKV

ProphetKV: User-Query-Driven Selective Recomputation for Efficient KV Cache Reuse in Retrieval-Augmented Generation

**作者：** Shihao Wang; Jiahao Chen; Yanqi Pan; Hao Huang; Yichen Hao; Xiangyu Zou; Wen Xia; Chongyang Qiu; Wentao Zhang; Pengfei Wang

ICML 2026 · [Paper](https://proceedings.mlr.press/v306/wang26y.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26y/wang26y.pdf)

**方法重点:** ProphetKV以跨层query到上下文注意力，为独立文档KV缓存的局部重算挑选token。

**方法与机制:** Stage I仅让末尾query访问缓存上下文，按head、query token和层平均注意力；统一子集再做Stage II全层重算。价值函数推导以query注意力代理解码注意力，并假设所选状态重算近似完整prefill；无需微调。

**训练与辅助成本:** 无需微调；在独立缓存的512-token文档块上进行query-only注意力评分与选定token重算，产生在线额外前向。

**实验协议与预算:** Llama3.1-8B、Qwen2.5-14B、thinking Qwen3-14B用512-token块；RULER8k及4k/16k扩展、LongBench。20%重算时Llama RULER84.71对full88.82、LongBench50.80对50.19；Qwen2.5为88.60/90.28及53.43/54.86。H100 batch1 Llama16k TTFT1.13秒，对full5.23、EPIC1.08、CacheBlend1.29；StageI/II .050/1.082秒，采样峰值27.8GiB对full51.2。另测选分、层融合、上下文和块大小。

**结果与工作点:** 20%重算时Llama的RULER为84.71/Full88.82，LongBench50.80/50.19；Qwen2.5相应88.60/90.28及53.43/54.86。 H100、batch1、Llama16k的TTFT为1.13秒，Full5.23、EPIC1.08、CacheBlend1.29；两阶段0.050/1.082秒，采样峰值内存27.8/Full51.2 GiB。

**适用边界:** 任务均值保持与同答案或事实保证分别计量；StageI仍增加计算，所列EPIC时延更低。末尾query布局和注意力代理假设限制外推。oracle诊断先跑full/naive取特权分数，与实推分开。HF eager注意力时延不能直接推广至优化kernel、并发、构库和传输。Qwen3重复输出任务与Qwen2.5超长/OOM例明确排除；所读来源未提供已核作者Code入口。

**正文版本：** ICML 2026 proceedings (ICML2026正式PDF §3—5 pp.3—8式1—7表1—2；附录E/F pp.17—18，内存、时延拆分、完整TTFT和任务排除。).

**日期：** 2026-09-29; formal_proceedings_date; formal 2026-09-29

PDF首面与PMLR作者一致，Shihao Wang/Jiahao Chen同等贡献；首稿日期未知。


## LazyAttention

LazyAttention: Efficient Retrieval-Augmented Generation with Deferred Positional Encoding

**作者：** Haocheng Xia; Mihir Pamnani; Hanxi Fang; Supawit Chockchowwat; Yongjoo Park

ICML 2026 · [Paper](https://proceedings.mlr.press/v306/xia26f.html) · [PDF](https://arxiv.org/pdf/2606.04302) · [Code](https://github.com/illinoisdata/lazy-attention)

**方法重点:** LazyAttention把位置调整延迟到attention kernel，让同一份文档KV在不同逻辑偏移复用。

**方法与机制:** 用RoPE相对偏移恒等式将旋转融合进运算：prefill仅转一次key，decode在文档偏移变化时转query tile。两类Triton核接入vLLM0.8.5.post1、PyTorch2.7/CUDA12.4；主checkpoint为已做Block-Attention微调的Tulu3-Block-FT。

**训练与辅助成本:** 主checkpoint Tulu3-Block-FT已针对Block-Attention微调；延迟位置编码以Triton kernel接入vLLM0.8.5.post1、PyTorch2.7和CUDA12.4。

**实验协议与预算:** 四QA集、H10096GB/GH200，统一paging/batch/显存，5文档请求的uniform与Zipfα2.1流量。摘要报偏斜下相对Block-Attn TTFT1.37倍/吞吐1.40倍。另有100k文档、10段/query、α1.1/1.5/2.1轨迹模拟；1GB高偏斜命中13.57%对7.27%，无限制中偏斜29.09/27.38。QA均值EM69.2对同vLLM Block69.3/full71.8；decode开销.13%。

**结果与工作点:** 论文偏斜服务流相对Block-Attention的摘要收益为TTFT1.37倍、吞吐1.40倍。独立10万文档、每题10文档模拟中，1GB高偏斜命中率13.57%，对照7.27%。 QA平均EM69.2，对照同vLLM Block-Attention69.3、Full71.8；NarrativeQA59.7/同vLLM61.0；实测decode额外开销0.13%。

**适用边界:** 位置对齐精确性对应相同缓存块/BlockAttention运算，没有恢复缺失跨文档因果历史或保证full-attention答案。NarrativeQA59.7低于同vLLM61.0；服务与命中模拟文档数协议不同。收益依复用/显存/负载，hot缓存不含初始构建；跨硬件表也非独立复现。

**正文版本：** arXiv:2606.04302v1 (arXiv2606.04302v1 §2—4，PDFpp.2—9式1—7、表1—2、图4—5。).

**日期：** 2026-06-03; arxiv_first_submission; formal 2026-09-29

所读正文为arXiv:2606.04302v1（2026-06-03）；正式身份为ICML 2026论文集。论文集与预印本字节是否相同未指明。


## HiPRAG

HiPRAG: Hierarchical Process Rewards for Efficient Agentic Retrieval Augmented Generation

**作者：** Peilin Wu; Mian Zhang; Kun Wan; Wentian Zhao; Kaiyu He; Xinya Du; Zhiyu Chen

ICLR 2026 · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/85255cf8f2d2318cc7cffd0b1bc66625-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/85255cf8f2d2318cc7cffd0b1bc66625-Paper-Conference.pdf) · [Code](https://github.com/qualidea1217/HiPRAG)

**方法重点:** 把轨迹拆成可解析的搜索/非搜索步骤，以分层过程奖励同时约束过搜和欠搜。

**方法与机制:** 策略模型独立回答搜索子问题，再由外部judge判断与步骤结论是否等价；非搜索步由外部verifier核查。过程加分以最终答案与格式正确为门控，主实验PPO，另测GRPO。

**训练与辅助成本:** 主体Qwen2.5-3B/7B-Instruct在NQ/HotpotQA上PPO训练，4张A10080GB、400steps，每50步保存；GRPO group5与其他骨干另测。E5-base从2018Wikipedia返回top3；搜索检测使用GPT-4.1 mini/GPT-5 mini。

**实验协议与预算:** NQ、TriviaQA、PopQA、HotpotQA、2Wiki、MuSiQue、Bamboogle；CEM为答案包含而非严格EM，OSR/USR分别按搜索/非搜索步骤计分。表2提供同配置关闭过程奖励对照。

**结果与工作点:** 受控Qwen2.5-3B-Instruct/PPO设置下平均搜索2.45（Search-R1）或2.15（β-GRPO）降至1.75，论文对应29%与19%。 表1标HiPRAG-7B Avg.CEM67.2%，其展示的七个数据集分数无权均值61.67%；当前所读表未交代聚合权重，逐数据集数值与独立搜索次数比较分别保留。

**适用边界:** “过搜/欠搜”依赖检测器判断，不能当作逐动作真实因果效应；GPT-4.1 mini/GPT-5 mini的判别开销需另算。表1选最高平均CEM配置，不能把跨配置最高分等同单一默认策略。

**正文版本：**  (ICLR2026正式版§3—5，pp.4—9，式1—2、表1—2。).

**日期：** 2025-10-09; arxiv_first_submission


## LDAR

Beyond RAG vs. Long-Context: Learning Distraction-Aware Retrieval for Efficient Knowledge Grounding

**作者：** Seongwoong Shim; Myunsoo Kim; Jae Hyeon Cho; Byung-Jun Lee

ICLR 2026 · [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c7201deff8d507a8fe2e86d34094e154-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/c7201deff8d507a8fe2e86d34094e154-Paper-Conference.pdf) · [Code](https://github.com/ku-dmlab/LDAR)

**方法重点:** 只读取query—passage相似度分布，学习一个连续分位区间，在信息覆盖与联合干扰间选择证据量。

**方法与机制:** 冻结嵌入和回答LLM；相似度周期编码后用Transformer与attention pooling预测两个Beta分布，采样下/上分位选排序后的连续passage带。用答案正确性反馈作policy-gradient训练轻量网络，主目标无token惩罚；不是读取全文逐段判真。

**训练与辅助成本:** 冻结嵌入与回答LM，在LaRA定位/推理/比较划分上用正确性反馈训练小型Transformer及attention-pooling策略，预测Beta分布区间端点；不可回答任务由定位训练策略零样本迁移。

**实验协议与预算:** LaRA定位/推理/比较32k与128k，训练/测试8:2；Hallucination全为不可答，使用Location训练模型零样本评，另以Location/Comparison模型迁移HELMET NQ/HotpotQA。GPT-4o判正确；token相对LC、Location端到端延迟及10万/50万调用摊销训练成本，分开放/闭源模型报告。

**结果与工作点:** 表2零样本开放模型均值HotpotQA的LC/RAG/LDAR为44.2/55.8/60.0，token比例1.000/0.019/0.321；NQ37.4/41.0/49.2，比例1.000/0.021/0.214。 GPT-4o在NQ上LDAR60.0、token比例0.738，仍低于LC61.0；模型和任务的质量/节约分别评价。

**适用边界:** 相似度带限制了可选集合，无法任意组合互补证据；学到的是特定模型/语料分布下答案效用，不是逐条事实真值。不可答任务直接训练会学无效拒答策略，作者已排除该训练目标；不能说所有六任务均独立训练8:2。总成本收益随部署量变化，token减少不自动同倍降延迟。

**正文版本：** arXiv2509.21865v2 HTML (arXiv2509.21865v2 §3—5，算法1、表1—3、图3—5；Hallucination例外与零样本迁移协议。).

**日期：** 2025-09-26; arxiv_first_submission; formal 2026-04-20

正文Jae Hyeon Cho在正式引用元数据中简写为Jae Cho；保留原作者顺序。


## AutoSearch

AutoSearch: Adaptive Search Depth for Efficient Agentic RAG via Reinforcement Learning

**作者：** Jingbo Sun; Wenyue Chong; Songjun Tu; Qichao Zhang; Yaocheng Zhang; Jiajun Chai; Xiaohan Wang; Wei Lin; Guojun Yin; Dongbin Zhao

Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.1399/) · [PDF](https://aclanthology.org/2026.findings-acl.1399.pdf) · [Code](https://github.com/bofusun/AutoSearch)

**方法重点:** 用训练时的中间自答与参考答案匹配，学习减少足够搜索之后的冗余检索。

**方法与机制:** 每次检索后另生成中间答案，以gold EM首个命中定义tc，并以历史最佳gold F1差奖励搜索质量；同时给格式/重复动作和终点EM奖。PPO训练时屏蔽外部观察token，另比较把累计奖用于GRPO。自答由当前策略生成，正确性仍依参考答案，非无标签自我验证。

**训练与辅助成本:** 在NQ/HotpotQA上PPO训练Qwen2.5-3B/7B base，使用中间gold-EM/F1回报、外部观察mask、8张H20、1005steps、4096token；E5从2018Wikipedia取top3，累计回报GRPO另测。

**实验协议与预算:** Qwen2.5 3B/7B Base、NQ+Hotpot训练、E5/2018Wiki top3，六QA，8×H20、1005步、4096总token。7B均值EM46.8→48.0、搜索深度2.36→1.27相对Search-R1-base；三奖励消融、OSR及GRPO比较。SE=EM/平均深度，非实测货币效率。

**结果与工作点:** 相对重现的Search-R1-base，7B平均EM46.8→48.0，搜索深度2.36→1.27；EM/深度是定义的综合比率。 三项奖励移除及GRPO变体拆解组件；附录表4的OSR列重复深度数字，采用主表2明确定义。

**适用边界:** 主表并非每任务质量或搜索次数都最好，复现基线与原作者结果不能直接混排。Fig6训练中的search time不是完整训练+索引+在线成本；最大搜索深度较低。附表4首行标OSR却复用主表SD数值，OSR应以主表2为指定口径，未强行合并。

**正文版本：** Findings of ACL 2026 proceedings (Findings ACL2026正式PDF §3—5 pp.3—8，式1—12，C—E pp.12—13).

**日期：** 2026-04-19; arxiv_first_submission; formal 2026-07


## CLSR / LSF

When LLMs Develop Languages: Symbolic Communication for Efficient Multi-Agent Reasoning

**作者：** Zhengqi Pei; Qingming Huang; Shuhui Wang

ICML 2026 · [Paper](https://proceedings.mlr.press/v306/pei26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pei26a/pei26a.pdf)

**方法重点:** 冻结LLM提出/批评/变异LSF词典、语法及约束，按正确且省token轨迹迭代；在线router可多轮组合并聚合。

**方法与机制:** 多个worker提出、批评和变异紧凑Language Symbolism Framework的词典、语法及约束，离线保留正确且省token轨迹；在线router选择和多轮组合各worker表达。

**训练与辅助成本:** 冻结骨干，每基准200–2000条带推理训练例用于离线演化，独立验证选第5代，评测4骨干；协议卡约500–2000token。

**实验协议与预算:** MMLU-Pro、GPQA-main、GSM8K、MATH500、AIME2021–2024、ScienceQA及HotpotQA；联合报告准确率和在线生成token，token等价费用另含指定前缀复用/缓存假设。

**结果与工作点:** Qwen3-8B GPQA准确率49.1→47.7，生成token1085→228；AIME46.1→43.7，两个工作点均有质量代价。

**适用边界:** 符号解释器可实现性为理想假设；离线进化和500–2000token协议卡不能忽略；缓存系数随部署改变。

**正文版本：** ICML 2026论文集PDF (PDF 3, 4, 5, 6, 7, 8, 19, 20；方法与主要实验，必要同PDF附录。).

**日期：** 2026-07; conference_month; formal 2026-09-29


## ACON

ACON: Optimizing Context Compression for Long-horizon LLM Agents

**作者：** Minki Kang; Wei-Ning Chen; Dongge Han; Huseyin A. Inan; Lukas Wutschitz; Yanzhi Chen; Robert Sim; Saravan Rajmohan

ICML 2026 · [Paper](https://proceedings.mlr.press/v306/kang26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/kang26b/kang26b.pdf) · [Code](https://github.com/microsoft/acon)

**方法重点:** 分别为历史和最新观察设置压缩阈值；对比原上下文成功而压缩后失败的轨迹，优化自然语言压缩规则。先 UT 恢复任务效用，再可选 CO 压缩冗余；另可蒸馏小压缩器，执行代理保持固定。

**方法与机制:** 历史与最新观察分设阈值，对比原上下文成功、压缩后失败的轨迹修订自然语言规则；先UT恢复任务效用，再可选CO压缩冗余，可进一步蒸馏小压缩器。

**训练与辅助成本:** 规则优化冻结执行代理权重，主设置为GPT-4.1代理/压缩器和o3优化器；小压缩器蒸馏另需训练及教师生成。

**实验协议与预算:** AppWorld test-normal168题、OfficeBench及8-objective QA；历史阈值4096或2048，观察1024/512/400依任务改变。完成分、平均峰值输入与token长度构造的dependency分列。

**结果与工作点:** AppWorld历史UTCO完成56.0→56.5，平均峰值9.93k→7.33k；Hard子组39.7→30.2，UT单独51.2。 OfficeBench UT74.74低于无压缩76.84；QA历史UT为EM0.373/F10.494。

**适用边界:** 峰值不含系统提示；dependency是长度代理，不等账单或时延。强压缩、历史观察同时压缩与小模型蒸馏需分别控制，精确信息任务仍可退化。

**正文版本：** ICML2026 proceedings PDF (ICML正式PDF §3–4、表1–2；附录B.2–B.3/C).

**日期：** 2025-10-01; arxiv_first_submission; formal 2026-09-29

## AgentSpec (Decoding)

AgentSpec: Speculative Decoding for Batch Inference of LLM Agents

**作者：** Xin Wang; Ziming Miao; Yi Zhu; Hui Shen; Zhongwei Wan; Fan Yang; Mi Zhang

EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.585/) · [PDF](https://aclanthology.org/2026.emnlp-main.585.pdf)

**方法重点:** 代理应用传入agent/query身份与语义块界符；服务端用增量PDA跟踪当前块，只从同块同查询历史检索草稿，并按重复模式支持度分配批内推测token，再交目标模型验证。不是改变工具权限的同名规则系统。

**方法与机制:** 应用传入agent/query身份与语义块界符；增量下推自动机跟踪当前块，仅从同块同查询历史取草稿，按重复模式支持度分配批内推测token，最后目标验证。

**训练与辅助成本:** 检索设计无需新增学习型草稿，运行时需块结构、历史索引与目标验证接口；设置为vLLM0.12.0 V1。

**实验协议与预算:** 单A10080GB、默认最大batch256、5次测量；Reflexion/USACO、DeepResearch、GAIA/OpenHands、SWE-bench Lite，3主模型；MiMo/MTP及非代理Spec-Bench另列。

**结果与工作点:** Qwen3-8B工作流goodput相对AR1.07–1.31倍；代码636.09→828.10token/秒，1.30倍。 GPT-OSS20B代码289.26→584.43token/秒，2.02倍；每请求拒绝率26.4%对EAGLE3 53.3%是诊断指标。

**适用边界:** goodput度量整工作流生成token/秒，不等终局成功率。效果依重复块、batch与硬件；所有任务尚无完整成对终局成功表，不能用验证机制代替实测任务保持。

**正文版本：** EMNLP2026 proceedings PDF (EMNLP正式PDF §3–5、表1–2、附录A.1).

**日期：** 2026-10; publication_month; formal 2026-10

## ToolGate

ToolGate: Token-Efficient Pre-Call Control for Tool-Augmented Vision-Language Agents

**作者：** Anjie Liu; Yan Song; Zhixun Chen; Ziqin Gong; Zhongwei Yu; Jun Wang

EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.384/) · [PDF](https://aclanthology.org/2026.emnlp-main.384.pdf) · [Code](https://github.com/iamlilAJ/toolgate)

**方法重点:** 对拟执行工具调用先作execute/skip门控：冻结文本嵌入+结构特征的L2 logistic regression；监督标签为调用前错、调用后对且最终成功。它是监督学习的外部控制器，作为RL工具策略的成本对照。

**方法与机制:** 冻结文本嵌入和结构特征输入L2 logistic regression，概率≥0.5执行；正标签为调用前错、调用后对且最终成功，首次skip触发固定最终作答指令。

**训练与辅助成本:** 监督外部门控器，不更新VLM的RL策略；离线前后强制作答和轨迹结果构造标签。跨域训练排除五评测基准轨迹，同域gate另列。

**实验协议与预算:** Qwen3-VL30B/235B-FP8，六感知工具、温度0；V*、CVBench、HRBench4k/8k、MME-RealWorld-Lite，准确率宏均值、交互加工具输出token及每episode调用分列。

**结果与工作点:** 跨域30B70.83→71.15，token费用64%，调用2.73→1.00；235B75.22→75.30，费用69%。 同域30B72.48/费用67%含同域监督，不作零样本迁移。

**适用边界:** 前后作答是延迟/反事实效用代理，会漏保护性调用；收益含首次skip的终止规则。文本特征不能替代视觉核验，在线token账未覆盖离线探针/训练。

**正文版本：** EMNLP2026 proceedings PDF (EMNLP正式PDF §4–8、表2–4、PDF5–9).

**日期：** 2026-10; conference_month; formal 2026-10

## TokMem

TokMem: One-Token Procedural Memory for Large Language Models

**作者：** Zijun Wu; Yongchang Hao; Lili Mou

ICLR 2026 Poster · [Paper](https://iclr.cc/virtual/2026/poster/10009482) · [PDF](https://arxiv.org/pdf/2510.00444) · [Code](https://github.com/MANGA-UOFA/TokMem)

**方法重点:** 扩词表并训练输入/输出共享的程序embedding，以模型自身路由和串接；新增embedding范数校准缓解旧token被压制。SNI原子/合成APIGen组合评测；默认组合方案先在额外工具上LoRA适配，再冻结适配骨干训练新token。

**方法与机制:** 新增程序词表token，训练输入/输出共享embedding及LM-head对应行，生成程序—响应序列；范数校准防新token压制旧词表，由模型自身选择和组合。

**训练与辅助成本:** 记忆学习阶段冻结骨干；默认APIGen组合先在辅助工具上LoRA，再冻结适配骨干训新token。0.20M仅记忆参数，未含先前适配。

**实验协议与预算:** SNI1000英语任务，各500train/50test，10/50/200/500/1000任务检查点，ROUGE-L和routing；APIGen50目标工具、5000合成train/500test、最多4call，另50辅助工具/5000适配。

**结果与工作点:** Qwen0.5B在1000任务routing94.7%，Sentence-BERT检索79.7%；8B适配后ToolF199.1/ArgF189.3，无适配82.8/62.8。 3B单call训练的组合ArgF1均值54.5对23.4。

**适用边界:** 一token是每程序调用输入，不是总存储/训练免费。AST指标不是环境执行成功；组合依赖辅助工具组合训练，校准不代表可信度退休或跨骨干可移植。

**正文版本：** arXiv2510.00444v2 (ICLR2026 header) (arXiv2510.00444v2（ICLR2026标头）§2.2–2.4/3.1–3.4、表1–4、附录A/B及固定commit组合README).

**日期：** 2025-10-01; first_public_record

## Online Memory Budget Study

Are Online Skill and Memory Modules Always Worth Their Tokens? A Budget-Constrained Study of Web Agents

**作者：** Sina Hajimiri; Masih Aminbeidokhti; Jose Dolz; Ismail Ben Ayed; Issam H. Laradji; Spandana Gella; Nicolas Gontier

EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.1657/) · [PDF](https://aclanthology.org/2026.emnlp-main.1657.pdf) · [Code](https://github.com/ServiceNow/budget-constrained-web-agents)

**方法重点:** 在在线Web任务中汇总actor与诱导/检索/验证的全部LLM token，将10步增强模块与15步及树裁剪vanilla比较；另测相同裁剪、更高步数及三运行任务级Any/All稳定性。

**方法与机制:** 汇总actor输入输出与workflow诱导、skill合成、检索及验证token；10步增强代理与15步普通代理及树裁剪变体比较，再扫步数和重复运行稳定性。

**训练与辅助成本:** 原创预算实证研究，不新增学习型压缩器；辅助模块付在线推理费用。三骨干、三运行，中心设置不评离线技能长期摊销。

**实验协议与预算:** WebArena四域187/106/182/180共655任务、不含Map，任务加权成功及总token；WorkArena-L1 33类型×3seed仅Qwen3.6-27B；三次Any/All区别于单次成功率。

**结果与工作点:** Gemini普通代理均值44.78%/73.6ktoken，对AWM39.34%/99.3k；Reddit步数扫描可在AWM预算内超过其成功率。 GPT-mini普通90.2k、AWM88.5k说明步数对齐只是近似预算控制。

**适用边界:** 未逐任务硬匹配token；结论限自包含在线Web，不外推离线技能摊销和强跨会话依赖。源码仅vanilla/AWM/ASI，ReasoningBank/WorkArena完整入口未定位。

**正文版本：** EMNLP2026 proceedings PDF (EMNLP正式PDF §3.1–3.3/4–5表1–5，§6/8、附录C–F表6–8).

**日期：** 2026-06-12; first_public_record; formal 2026-10

## StreamMeCo

StreamMeCo: Long-Term Agent Memory Compression for Efficient Streaming Video Understanding

**作者：** Junxi Wang; Te Sun; Jiayi Zhu; Junxian Li; Haowen Xu; Zichen Wen; Xuming Hu; Zhiyu Li; Linfeng Zhang

Findings ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.647/) · [PDF](https://aclanthology.org/2026.findings-acl.647.pdf) · [Code](https://github.com/Celina-love-sweet/StreamMeCo)

**方法重点:** 分别压缩孤立和连接文字记忆节点，再以时间衰减重新分配检索名额。

**方法与机制:** 孤立文字节点min–max采样，连接节点结合实体权重与嵌入处理；时间衰减TMR另行分配检索名额，压缩和检索是独立组件。

**训练与辅助成本:** 不重训任务模型；2张A10080GB、3次均值；聚类0.05、平衡0.1、衰减0.1；沿用M3-Agent图，Video-MME-Long把Gemini1.5Pro换为2.5Pro。

**实验协议与预算:** M3-Bench-robot/web、Video-MME-Long，文本节点删除比例、准确率和检索时延；固定30%压缩消融分离TMR。

**结果与工作点:** 30%压缩不含TMR，robot+0.4点、web−0.9点。 70%文字节点压缩的总体改善含TMR，1.87倍是检索速度，不是整系统。

**适用边界:** 回答模型版本和检索分配影响收益；文字节点比例不等视觉token、物理字节或无限流固定内存。强压缩与TMR需配对消融。

**正文版本：** ACL2026 Findings proceedings PDF (ACLFindings正式PDF §4.2–4.3/5.1/5.3表2).

**日期：** 2026-07; publication_month; formal 2026-07

## MemoryCard

MemoryCard: Topic-Aware Multi-Modal Clue Compression for Long-Video Question Answering

**作者：** Qing Yang; Pengcheng Huang; Xinze Li; Zhenghao Liu; Yukun Yan; Yu Gu; Ge Yu; Gang Li; Maosong Sun

EMNLP 2026 · Main · [Paper](https://aclanthology.org/2026.emnlp-main.553/) · [PDF](https://aclanthology.org/2026.emnlp-main.553.pdf) · [Code](https://github.com/NEUIR/MemoryCard)

**方法重点:** 将事件片段、语义gist、代表帧、转写和时间跨度渲染为统一记忆卡片，再按问题检索。

**方法与机制:** 自读视频及对齐语音生成事件单元，把gist、关键帧、转写和时间段渲染为卡片；LongCLIP按问题检索、分辨率分配后恢复时间顺序。

**训练与辅助成本:** 冻结自读/回答模型；Qwen3-ASR转写、Qwen3-VL8B自读，离线构建费用单列；默认44卡为4高/8中/32低分辨率。

**实验协议与预算:** lmms-eval评Video-MME、MLVU、LongVideoBench；同回答器比较帧检索、完整卡片、无转写。卡数和分辨率共同改变视觉输入。

**结果与工作点:** 固定Qwen3-VL帧检索60.8、完整卡64.7、无转写61.3；表1 Qwen3-VL8B Video-MME57.4→64.7、MLVU57.2→66.5、LongVideoBench56.3→60.1。

**适用边界:** 语音访问、事件组织及渲染贡献需分离，构建与在线费用按重复查询工作负载摊销；单题实时场景未必回本。源中文姓名注释与PDF罗马字署名按显示变体保存。

**正文版本：** EMNLP2026 proceedings PDF (EMNLP正式PDF §3.2/4/5.2表2、附录A.5–A.6).

**日期：** 2026-10; publication_month; formal 2026-10

作者采用正文罗马字署名；来源引用记录另含中文注释显示形式，内部单独保留。

## EAKV

EAKV: An Entropy-Driven Adaptive KV Compression Framework for Long Video Understanding

**作者：** Hengrui Hu; Jingyu Li; Juntao Liang; Guanyu Chen; Lan Zhang

ICML 2026 · Main · [Paper](https://proceedings.mlr.press/v306/hu26ab.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/hu26ab/hu26ab.pdf)

**方法重点:** RoPE前计算各层各头注意力熵，将30%预算均分作安全底座、其余按标准化熵softmax分配；快升慢衰稳定重要度，保留top-K并合并残差为锚点。

**方法与机制:** RoPE前按层/头注意力熵分配预算，30%均分安全底座，其余按标准化熵softmax分配；快升慢衰平滑，保top项并把残差合并为锚点。

**训练与辅助成本:** 无需参数训练；Qwen2/2.5-VL、LLaVA-Video、InternVL3.5，α0.3、τ1、上升/衰减0.8/0.1；需内部注意力与cache接口。

**实验协议与预算:** Video-MME、MLVU、LongVideoBench、LVBench，2FPS最多2048帧、lmms-eval；表4单A100、2048帧/256输出；4k/8k/16k配置分别比较。

**结果与工作点:** 表6固定256帧/4k缓存，加安全底座使LVBench48.2→49.0；时间积分一行同时128→256帧，不能纯归因模块。 表4总时延15.54→7.17秒而TTFT3.12→3.28秒；主表Qwen2.5-VL7B LVBench45.3→50.1。

**适用边界:** ρ×帧数×每帧token×层×头预算随输入增长，不等无限流固定字节。熵只是分配代理；扩帧、cache量及组件需分别对照，总时间更短仍可首token更慢。

**正文版本：** ICML2026 proceedings PDF (ICML正式PDF §3.1–3.5/4.1–4.4表4/6).

**日期：** 2026-09-29; official_online_date; formal 2026-09-29


## RelayCaching

RelayCaching: Accelerating LLM Collaboration via Decoding KV Cache Reuse

**作者：** Yingsheng Geng; Yuchong Gao; Weihong Wu; Guyue Liu; Jiang Liu

ICML 2026 · [Paper](https://proceedings.mlr.press/v306/geng26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/geng26a/geng26a.pdf) · [Code](https://github.com/YingshengGeng/RelayCaching)

**方法重点:** 跨兼容模型代理复用解码KV：搬移RoPE前缓存，离线相似度定位关键层区间，合并值方向偏移、累计注意力影响和末尾token后局部重算。相对均值阈值随输入改变保留量。

**方法与机制:** 跨兼容模型代理复用解码KV：搬移RoPE前缓存，离线相似度定位关键层区间，合并值方向偏移、累计注意力影响和末尾token后局部重算。相对均值阈值随输入改变保留量。

**训练与辅助成本:** Llama3.1-8B与Qwen2.5-Coder7B主要使用H20/BF16；另有Qwen3-0.6B、512前缀与2048输出的受控TTFT实验。需要模型内部缓存访问。

**实验协议与预算:** GSM8K、MMLU、HumanEval及AIME分别报告任务质量与延迟。跨机传输实验以限制NVLink模拟InfiniBand；预填充时间、完整任务时间与代理数分开。

**结果与工作点:** 0.6B受控第五代理TTFT493.9→104.8ms，组件加速4.71倍。 四代理随机图MMLU68.95→64.71，下降4.24个百分点。

**适用边界:** 相同或兼容骨干与缓存布局是复用条件；阈值不是固定硬预算。组件TTFT不等整个多代理任务加速；受控传输模拟不等实测多节点部署。

**正文版本：** ICML2026 proceedings PDF (ICML Sections 3–5; PDF 3–7 and 9).

**日期：** 2026-07; conference_month; formal 2026-09-29

## L²-VMAS

Dual Latent Memory for Visual Multi-agent System

**作者：** Xinlei Yu; Chengming Xu; Zhangquan Chen; Bo Yin; Cheng Yang; Yongbo He; Yihao Hu; Jiangning Zhang; Cheng Tan; Xiaobin Hu; Shuicheng Yan

ICML 2026 · [Paper](https://proceedings.mlr.press/v306/yu26bf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yu26bf/yu26bf.pdf)

**方法重点:** 将视觉编码器多粒度感知与分块推理隐状态存入双潜在记忆，经学习压缩、键值匹配和容量合并/删除。滑窗熵触发后由门控选择感知或思考记忆，精炼为8个潜在输入。

**方法与机制:** 将视觉编码器多粒度感知与分块推理隐状态存入双潜在记忆，经学习压缩、键值匹配和容量合并/删除。滑窗熵触发后由门控选择感知或思考记忆，精炼为8个潜在输入。

**训练与辅助成本:** 冻结主VLM，三阶段训练外部记忆模块；GQA训练排除测试样本，8张H200141GB，容量50。五种VLM、四种规模、六种拓扑；熵窗16、λ0.5。

**实验协议与预算:** MMBench、MMStar、RealWorldQA、SimpleVQA及Muir、BLINK、MVBench、LVBench分别测视觉问答。输出token与视觉编码、潜在模块和通信计算分列。

**结果与工作点:** Qwen3-VL8B Thinking均值72.5→76.5，增加4.0个百分点、相对约5.5%；token6154→3473。 LLaVA MMBench84.7→84.4；2B设置存在退化。

**适用边界:** 需要白盒隐状态和外部模块训练；输出token不能代表全部时延。InternVL均值token字段与逐单元格不一致，保留可定位工作点。通用首次提交日期不直接视为arXiv首次日期。

**正文版本：** ICML2026 proceedings PDF (ICML method and experiments; PDF 3 and 6; source named protocol reading).

**日期：** 2026-07; conference_month; formal 2026-09-29

## ConvX

ConvX: A Lightweight Converter to Bridge Indexed Dense Representations and Large Language Models for Retrieval-Augmented Generation

**作者：** Bonggeun Choi; Keunha Kim; Junho Han; Youngjoong Ko

Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.1823/) · [PDF](https://aclanthology.org/2026.findings-acl.1823.pdf) · [Code](https://github.com/NLPlab-skku/ConvX)

**方法重点:** 将SFR向量拆成M块，经含多头自注意力的三层转换器映射到读取器槽位；槽位词表分布最大池化恢复词汇，结合均值隐藏态MSE与KL。冻结转换器后LoRA重构/续写，再用原文RAG自蒸馏。

**方法与机制:** 将SFR向量拆成M块，经含多头自注意力的三层转换器映射到读取器槽位；槽位词表分布最大池化恢复词汇，结合均值隐藏态MSE与KL。冻结转换器后LoRA重构/续写，再用原文RAG自蒸馏。

**训练与辅助成本:** SPLADE检索、SFR离线编码、Mistral7B；2.5M Wiki-KILT段落、top5。三阶段分别28/60/9GPU小时。

**实验协议与预算:** NQ、TriviaQA、HotpotQA、ASQA、PopQA；跨度EM与压缩率配对，转换器延迟/GFLOPs及完整RAG成本分开。

**结果与工作点:** 平均跨度EM：16倍0.508、128倍0.505，原文0.589、PISCO0.542。 部分阶段删除消融提高均值，说明阶段贡献需逐任务比较。

**适用边界:** 向量扩展仍丢失事实；未经实测的检索器替换不推为即插即用。p>0.05表示未检出差异，不能据此认定等效。压缩器时延不代表全部检索回答费用。

**正文版本：** ACL2026 proceedings PDF (ACL Findings Sections 3–4; Tables 1–3; Figures 3–4; Appendices A–B).

**日期：** 2026-07; publication_month; formal 2026-07

## HERMES

HERMES: KV Cache as Hierarchical Memory for Efficient Streaming Video Understanding

**作者：** Haowei Zhang; Shudong Yang; Jinlan Fu; See-Kiong Ng; Xipeng Qiu

ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.381/) · [PDF](https://aclanthology.org/2026.acl-long.381.pdf)

**方法重点:** 浅层偏近期、深层偏语义、中层混合保留KV；跨层平滑重要度并汇总淘汰token，流式延迟更新RoPE。

**方法与机制:** 浅层偏近期、深层偏语义、中层混合保留KV；跨层平滑重要度并汇总淘汰token，流式延迟更新RoPE。

**训练与辅助成本:** 无需新训练；Qwen2.5-VL、LLaVA-OneVision，16帧每块，逐层4k/6k缓存，深/中/浅比例30/60/10，FP16贪心。

**实验协议与预算:** VideoMME无字幕、OVO、EgoSchema dev等；准确率H200、时延A800，分硬件报告。固定总缓存与分层分配另测。

**结果与工作点:** 同设置Table6平滑使VideoMME54.74→58.44。 流式Table7 lazy/eager OVO56.94/56.06；离线Table8 eager/lazy VideoMME58.44/54.93。

**适用边界:** 位置更新策略随流式/离线任务变化；通用探针查询不等已知未来用户问题。硬件与骨干不同的时延保持分组。

**正文版本：** ACL2026 proceedings PDF (ACL Section 3; main experiments; Tables 5–8).

**日期：** 2026-07; publication_month; formal 2026-07

The printed byline uses See-Kiong Ng; the citation display uses See Kiong Ng. No change of author identity or order is inferred.

## DSCache

Decouple and Cache: KV Cache Construction for Streaming Video Understanding

**作者：** Zhanzhong Pang; Dibyadip Chatterjee; Fadime Sener; Angela Yao

ICML 2026 · Main · [Paper](https://proceedings.mlr.press/v306/pang26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pang26a/pang26a.pdf) · [Code](https://github.com/pangzhan27/DSCache)

**方法重点:** 近期输入特征与较早累积KV分离；问题到达时由近期片段和sink构建即时KV再接入历史，减少旧上下文污染。RoPE前缓存支持位置搬移。

**方法与机制:** 近期输入特征与较早累积KV分离；问题到达时由近期片段和sink构建即时KV再接入历史，减少旧上下文污染。RoPE前缓存支持位置搬移。

**训练与辅助成本:** 无需训练；LLaVA-OneVision0.5B/7B与Qwen2.5-VL7B。保存长度lU、参与计算lL、近期窗口lI分别控制。

**实验协议与预算:** StreamingBench实时2500问题、OVO、RVS-Ego/RVS-Movie；RVS0.5FPS与Table4的1FPS分开。

**结果与工作点:** 同LLaVA-OneVision7B/H200/1FPS，DSCache准确率79.12，对均匀76.92；OVO57.5对55.6。 查询时延0.30对0.21秒，显存均16GB。

**适用边界:** 更高质量伴随该工作点查询时间增加。RoPE平移等价需要保留相对距离，不能推广到任意历史重排/截断。此为自回归流式缓存方法。

**正文版本：** ICML2026 proceedings PDF (ICML Sections 3.1–3.2, 4.1–4.3, 5.1 and 5.3; Tables 4–5).

**日期：** 2026-09-29; official_online_date; formal 2026-09-29

## VidLaDA / MARS

VidLaDA: Bidirectional Diffusion Large Language Models for Efficient Video Understanding

**作者：** Zhihao He; Tieyuan Chen; Kangyu Wang; Ziran Qin; Yang Shao; Chaofan Gan; Shijie Li; Zuxuan Wu; Weiyao Lin

ICML 2026 · Main · [Paper](https://proceedings.mlr.press/v306/he26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/he26c/he26c.pdf) · [Code](https://github.com/ShareLab-SII/VidLaDA)

**方法重点:** LLaDA双向扩散读取完整视频；MARS按模态和深度改变KV刷新频率，文本与深层更常刷新。首步全注意力，视觉刷新结合局部帧与全局锚点。

**方法与机制:** LLaDA双向扩散读取完整视频；MARS按模态和深度改变KV刷新频率，文本与深层更常刷新。首步全注意力，视觉刷新结合局部帧与全局锚点。

**训练与辅助成本:** LLaDA8B、SigLIP2-SO400M、2×2池化；短视频预训练、时间扩展、长视频训练。MARS自身无需新训练，默认64帧与LLaDA-V32帧分列。

**实验协议与预算:** VideoMME无字幕、MLVU、LVBench、LongVideoBench、EgoSchema；相同模型内配对缓存对照，batch1、CoT设置。

**结果与工作点:** MLVU-test原模型50.2%/3.3token每秒→MARS50.7%/33.6。 LongVideoBench59.8%/2.1→59.7%/25.2。

**适用边界:** 完整离线上下文双向读取不同于因果流式处理；跨架构差异混合了训练、帧数和骨干。理论界依赖条件。代码入口与实际已存源码分别记录。

**正文版本：** ICML2026 proceedings PDF (ICML method and experiments; MARS mechanism; PDF 3 and 6).

**日期：** 2026-09-29; official_online_date; formal 2026-09-29

## FlexMem

Scaling the Long Video Understanding of Multimodal Large Language Models via Visual Memory Mechanism

**作者：** Tao Chen; Kun Zhang; Qiong Wu; Xiao Chen; Chao Chang; Xiaoshuai Sun; Yiyi Zhou; Rongrong Ji

CVPR 2026 · Main · [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Scaling_the_Long_Video_Understanding_of_Multimodal_Large_Language_Models_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_Scaling_the_Long_Video_Understanding_of_Multimodal_Large_Language_Models_CVPR_2026_paper.pdf) · [Code](https://github.com/city1517/FlexMem)

**方法重点:** 双上下文/局部KV库迭代压缩并按需召回历史片段。MemIndex用三层、每层五个视觉索引特征拟合编码相关性，快速选择8帧片段。

**方法与机制:** 双上下文/局部KV库迭代压缩并按需召回历史片段。MemIndex用三层、每层五个视觉索引特征拟合编码相关性，快速选择8帧片段。

**训练与辅助成本:** 主LLaVA-Video/OneVision冻结，索引线性权重需要拟合；离线512/1024帧，读取器13k/7k预算；OVO1FPS另列。

**实验协议与预算:** TimeScope、LVBench、MLVU、VideoMME、LongVideoBench及OVO；已知问题的编码选择与未知问题索引选择分开。

**结果与工作点:** Table5双库LongVideoBench63.6，高于仅上下文62.5/仅局部62.6；LVBench51.0对49.9/49.7。 快速索引LVBench45.7对编码51.0；MLVU72.1对72.4。

**适用边界:** 读取器预算不约束整个历史库；快速索引保留质量随任务变化。正式CVF记录只支持2026年份，月份保持未指明。

**正文版本：** CVPR2026 official open-access PDF (CVPR method and experiments; Table 5; PDF 3 and 6).

**日期：** 2026; formal_record_year_only; formal 2026

## [2026-12 · 首挂] SpeCo

SpeCo: Unifying Draft Model Training for Speculative Decoding

**作者：** Peixiang Tan；Shuang Li；Runping Chen；Shuai Yuan；Jihuan Li；Yiran Xiong；Hengan Zhou；Minjie Zhang；Zeyong Cai；Yunxing Chen；Beirong Zhou；Meiqing Zhang

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2612.23918) · [PDF](https://arxiv.org/pdf/2612.23918v1) · [Code](https://github.com/verl-project/verl-SpeCo)

**方法重点：** 复用强化学习采样结果和策略模型的中间特征，在线更新草稿模型。根据接受长度等指标暂停或恢复训练，减少策略变化带来的草稿失配。

**方法与机制：** 用当前批次或回放样本训练草稿模型，向采样引擎同步新权重。Train+Freeze结合按指标冻结和困难样本混合，GPU同步实验另测在空闲时段更新草稿的开销。

**训练与辅助成本：** Qwen3-8B配合DSpark，在DAPO-Math-17k上用GRPO训练。每批64个提示，每个提示采样5次，回答上限8192个token。单机4张GPU训练100步，16张NPU训练200步。

**实验协议与预算：** 表1在各硬件上分别以关闭推测解码的同步训练为基线，报告平均采样耗时、完整训练步耗时与区间末接受长度。GPU跟踪训练奖励，NPU每5步验证AIME 2024的top-1准确率。

**结果与负例：** GPU异步Train+Freeze相对同步基线，采样等待从320.1秒降至114.3秒（2.80×），完整训练步从607.4秒降至404.3秒（1.50×）。同为GPU异步模式时，关闭推测解码的基线为511.4秒/步，Train+Freeze为404.3秒/步，按表1耗时计算约1.26×。

**适用边界：** 异步采样只计与其他计算重叠后仍需等待的时间。整步计时包含在线适配，排除检查点读写和验证。论文报告单次运行，耗时下降不能直接换算成输出token减少量。

**正文版本：** arXiv 2612.23918v1（§4–5.2，表1、图3–4）

**日期：** 预印本首挂 2026-12-15

**结果版本入口：** [Body](https://arxiv.org/html/2612.23918v1)
