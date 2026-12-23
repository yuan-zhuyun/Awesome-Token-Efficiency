# 证据表示、缓存复用与局部重算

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

## 配对比较

SmartChunk以问题选择chunk层级，SARA混合原文与单向量，CORE-RAG按冻结读取器的答案奖励训练文本摘要。固定同一检索候选池、读取器及证据预算后，分别检查原始数字、日期、桥接事实和答案指标。

AdaCache在固定top-k结果内逐步加入上下文，ProphetKV按query注意力选择全深度重算子集，LazyAttention延迟位置编码以复用同一物理KV。分别固定缓存冷热、文档偏移、重算比例和批量，记录构建、选择、重算、TTFT及完整解码。ProphetKV的20%重算点与LazyAttention的偏斜服务流使用不同协议；单独复现后再比较端到端结果。
