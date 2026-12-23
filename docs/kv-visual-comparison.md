[返回论文目录](../README.md)

# KV与视觉压缩：预算、位置与复用的七篇对照

独立对照入口：[KV六篇](kv-cache-comparison.md) · [视觉七篇](visual-token-comparison.md)。本页保留为跨阶段桥接导读，与两组存在条目重叠，不重复计论文。

这组研究覆盖三种KV方法与四种视觉/视频方法。比较目的是拆清压缩发生的阶段、信息代理和收益分母；不同模型与任务的分数不作横向排名。KV与视觉子组按各自任务和预算展开比较。

| 工作与正文 | 压缩对象和决策信号 | 质量与成本锚点 | 必须控制的条件 |
| --- | --- | --- | --- |
| [TriAttention](https://arxiv.org/html/2604.04921v1#S5) | 生成中的KV；pre-RoPE查询中心预测未来距离偏好，范数补偿 | AIME25缓存2048为32.9%，Full40.8%；3072另一个点同为40.8%、吞吐2.5× | 不同最大batch吞吐不是单请求时延；离线校准另计 |
| [GraphKV](https://arxiv.org/html/2509.00388v1#S7) | 既有缓存分数经相似图衰减，减少重复保留 | Llama3/SnapKV的LongBench均值39.97→40.35；PyramidKV在QMSum解码反而慢2.5% | 512缓存与基础分数固定；质量均值、检索命中与解码长度分开 |
| [KVzip](https://arxiv.org/html/2505.23416v2#S3) | 重建上下文时对原KV的cross-attention；可多问题复用 | 124K、A100、FP16的0.2缓存为3.3GB/0.17ms每层attention，Full16.3GB/0.39ms | 新上下文重建评分约额外两次prefill attention量级；不是生成总耗时 |
| [Dynamic-VLM](https://openaccess.thecvf.com/content/ICCV2025/papers/Wang_Dynamic-VLM_Simple_Dynamic_Visual_Token_Compression_for_VideoLLM_ICCV_2025_paper.pdf#page=8) | 总视觉预算在每帧细节和更多帧之间分配 | 12K预算的VideoMME：36/100/256token每帧对应58.7/60.9/59.3% | 帧数随之改变；约2M合成QA及全模型训练不能被省略 |
| [STTM](https://arxiv.org/html/2507.07990v1#S4) | 空间四叉树加跨帧定向合并；question-agnostic | VideoMME63.1→62.3%，TTFT2.039→0.640秒；实际5929/22086视觉token | 无字幕、帧采样固定；30%名义预算不等于每视频硬上限 |
| [CoViST](https://arxiv.org/html/2609.33397v1#S4) | 代表状态记录原位置、贡献权重和内容；支持层内继续缩减 | NeXT/POPE/Fixed160加48换行：TTFT263.94→102.72ms、生成289.64→130.25ms | Pro的160是层平均，首层处理更多；内容token和换行分别计 |
| [EvoComp](https://arxiv.org/html/2604.17087v1#S4) | 答案损失搜索离线标签，训练问题相关的视觉选择器 | 192token、层2裁剪保留99.3%相对性能；手机192总726ms、Full1154ms | 原模型冻结但选择器需训练；手机量化、context形状、额外121ms均计入 |

## 一、减少的是文本、激活还是缓存

TriAttention和GraphKV删除缓存条目，主要改变后续attention的读取量，原始提示和已生成的文本可以完全不变。KVzip也先完成完整prefill，再为复用缓存评分。它们不天然减少API输入/输出token账单，更不表示推理链变短。相反，Dynamic-VLM、STTM、CoViST与EvoComp让后续层处理更短的视觉表示；发生在首层前还是中间层，决定已付出的全长度计算有多少。上述七篇的“保留率”因而不能用同一个百分比排序。

还需要区分KV的序列条目与数值位宽。KVzip的驱逐和W8A8KV4可以组合，但位宽、条目比例及实际分配内存是三列。对GQA、滑窗混合层和不同隐藏维度，保留同样数量token不保证相同GB。该论文对Gemma3主要压缩global层，也不能写成所有层统一压缩。

## 二、信息重要性取决于要保留的能力

GraphKV从“高分条目是否重复”入手，相似图用于纠正选择集合；TriAttention从“最近查询能否代表未来查询”入手，pre-RoPE统计用于估计未来访问；KVzip从“无未来问题时怎样保存上下文”入手，用重建作为覆盖代理。这三者不是可互换的重要性定义。GraphKV的NIAH改善不直接证明长推理中间状态保留；TriAttention的数学结果也不直接证明任意新问题复用。

视觉侧同样存在信息分布差异。Dynamic-VLM说明总预算相同，过多低细节帧也会变差；STTM利用空间与时间局部性，但八叉树联合合并在needle任务上明显更差。CoViST进一步把代表携带的贡献和原位置显式传入attention；EvoComp则用任务答案损失监督选择。它们分别检验覆盖、连续性、位置解释与任务相关性，不能由共同的“去冗余”动机推导为同一种实现。

## 三、位置和数量本身就是模型接口

STTM合并后对普通RoPE重排编号，但Qwen2VL的M-RoPE使用survived位置；CoViST保留原始位置跨度，并加入基于贡献和距离的attention偏置。看起来都在“保留位置”，实际修改的接口不同。一个保留坐标与贡献权重的token也不再等价于一个原始patch。可检验的增量应固定代表集合，分别去除权重、改变位置跨度、保留相同内容token数，再比较质量和内核开销；CoViST表6已有部分对应消融，但其六任务平均不能替换主表七任务平均。

## 四、多查询复用有明确前提

KVzip的每上下文评分可在同一文档的多个问题间复用，STTM也不依赖问题。CoViST的instruction残差和EvoComp的文本输入则使保留集合依赖问题；Dynamic-VLM的帧预算可复用不自动表示所有下游KV都可跨任意提示共享。部署前应明确缓存键是否包含模型版本、视频采样、保留策略与问题。

以分析表达写总时间：T(Q)=T构建+Q×T单次。KVzip若增加构建时间但降低每查询成本，只有Q足够大且上下文没更新，才可能抵消前期支出；论文的attention层0.17ms不能直接作为T单次代入。另一个head级静态方案把准备成本移至每模型，也同时改变压缩粒度。此处没有足够完整的端到端数据给出通用盈亏平衡次数。

## 五、实际速度的证据必须跟着工作点走

TriAttention的2.5×来自16K解码、各自最大batch；CoViST的2.22×来自POPE、batch1、自然EOS并含视觉编码和压缩；STTM报告TTFT；EvoComp手机表含量化和固定形状编译。即使都有墙钟数据，也不能按这些倍数宣布谁最优。GraphKV出现PyramidKV解码慢2.5%的负结果，正好提醒同预算去冗余并不保证所有底座都加速。

EvoComp手机192与128token总时间接近（726/723ms），压缩器固定约121ms，prefill也因AR128块处理接近310/309ms；减少token没有连续线性地减少时延。64token进一步下降到569ms，但其质量不能从192token的99.3%直接沿用。CoViST-Pro则以更多初始token和层内缩减换质量，等层平均预算下比Fixed慢；这属于可报告的取舍。

## 六、下一组能形成新结论的实验

- 同一基座、同一长上下文分别测试单问题与多问题，扫描Q、缓存失效和更新率；压缩准备、TTFT、TPOT、总响应和峰值内存分别计。
- 长推理同时固定输出上限和KV预算，检查省缓存是否延长生成、增加重试或损失中间状态；先做单独干预，再试输出压缩与KV压缩组合，不乘算两个论文的最佳倍数。
- 视频固定总预算后扫描帧数与每帧粒度，使用OCR、小目标、短暂事件和新出现实体；报告逐视频尾部保留量，避免平均预算掩盖内存峰值。
- 对训练选择器，记录离线候选评估、训练GPU时、模型切换后的重训以及真实在线选择成本；对免训练方法同样记录校准与位置接口改造。

上述设计用于检验模型、任务与预算对组合收益的影响。

## 草稿、验证和上下文：六种解码系统的边界

下面六篇把观察范围延伸到解码系统：它们通常减少目标模型串行调用或提高并行利用率，而不是删除最终输出token。表中速度各有自己的基线；比较按各自模型、硬件与任务工作点解释。

| 工作 | 实际改变 | 证据锚点 | 必须另计的成本或保证条件 |
| --- | --- | --- | --- |
| [LongSpec](https://aclanthology.org/2026.acl-long.83.pdf) | 训练常量额外KV草稿，复用完整target KV；精确合并缓存/树注意力 | LongChat13B/RepoBench 29.74→96.96tok/s，3.26×相对FA | 草稿训练与目标完整KV仍在；表注HF分母与数值不一致，采用FA实际比值 |
| [SpecExtend](https://aclanthology.org/2026.findings-acl.2153.pdf) | target注意力挑选draft上下文块，兼用FA/HTA | AIME/EAGLE3 30.34→117.21tok/s；相对AR31.42则3.73× | 没重训不等于无检索/末层attention费用；目标KV未同比裁剪 |
| [SPIDE](https://aclanthology.org/2026.findings-acl.1040.pdf) | 根据在线接受率在串/并行草拟间切换 | HumanEval/DeepSeek相对AR4.52×，target调用为普通SD的1.26× | 速度更快仍可调用更多；Cost是调用次数，不是美元 |
| [Speculative Verification](https://aclanthology.org/2026.findings-acl.1809.pdf) | companion接受概率预测、验证长度和batch调度 | 最大batch平均相对SD1.4×；prefill throughput低约10% | 新增companion显存2.8%—8.1%，剖面与资源争用不为零 |
| [DART · Decoding](https://aclanthology.org/2026.emnlp-main.492.pdf) | 一次前向并行预测多位置，N-gram筛小树 | Qwen14B/T0平均2.77×相对AR；draft forward1.5ms另有树2ms | 3-gram约100GB CPU运行内存、43.5GB磁盘；“单层”不概括整机资源 |
| [ConfSpec](https://aclanthology.org/2026.acl-long.1221.pdf) | 小模型置信度决定谁判步骤语义等价 | DeepSeek均值81.99→81.51%、1.68×；叠加SD均值2.04× | 近似语义判断不保原分布；SD行≡*只保持基方法，target候选仍生成 |

### 验证保证必须指向具体对象

LongSpec/SpecExtend/SPIDE/SV/DART所述分布保持依赖完整目标验证与相应采样修正；草稿变差主要降低接受率与速度。ConfSpec允许语义等价判别决定是否接受整步，判别可能错，其“匹配准确率”来自有限任务的接近分数，不是相同分布定理。正式表2中DeepSeek/GPQA从61.71降至60.57%，HumanEval93.12降至91.33%；不能用平均数抹去单项损失。高置信子集对target判别的一致率也只有81%/87%，target判别并非逻辑真值。[ConfSpec · §4.1/算法1/表2](https://aclanthology.org/2026.acl-long.1221.pdf)。

VerKV的证书又是另一层：该定理以固定、与采样独立的查询和精确草图为前提，实际实现只验证attention分母。部署2-bit草图在ε0.01/0.05/0.1违反目标δ10%的现象由原文明确给出。不能从“verified”一词推成默认实现的答案正确率保证。[VerKV · §4/§5.5/Fig5](https://arxiv.org/pdf/2611.11319v1)。

### 减少哪部分KV，决定还能怎样组合

LongSpec以训练草稿共享target KV减少草稿增量缓存；SpecExtend以retrieval缩小draft KV，target仍完整。VerKV则把完整target KV放CPU，以GPU枢纽/草图和按需补取减少驻留与传输；ASTC在早层读取完整后缀后缩短下游层序列。它们作用部位不同，因此机制上可提出组合问题，但没有共同实验就不能把速度比相乘。尤其target注意力被压缩、草图近似或内部位置被合并后，草稿信息和精确验证前提可能同时改变。[LongSpec · §3](https://aclanthology.org/2026.acl-long.83.pdf)；[SpecExtend · §3.2](https://aclanthology.org/2026.findings-acl.2153.pdf)；[VerKV · §3—5](https://arxiv.org/pdf/2611.11319v1)；[ASTC · §4—6](https://arxiv.org/pdf/2610.41291v2)。

### 接受长度不是唯一目标

DART在Qwen8B的平均接受长度3.61小于EAGLE3的3.72，端到端仍更快，说明应看草拟、树构建和验证总时间。反过来ConfSpec树宽4使均值精度上升到82.03%，速度却只有0.71×。能并行提出更多候选不代表算力重叠免费；选择器、CPU索引与上下文竞争都可能成为新瓶颈。[DART · Decoding · 表1/图5/附录C](https://aclanthology.org/2026.emnlp-main.492.pdf)；[ConfSpec · 表4](https://aclanthology.org/2026.acl-long.1221.pdf)。

### 先固定服务条件，再比较质量与速度

LongSpec单A10080GB、DART主要batch1/H20、SV面向较大batch并对prefill/decode分别报告，三者不能按最大倍数排名。SpecExtend同一117.21tok/s分别相对EAGLE3与AR得到3.86×和3.73×；SPIDE的速度相对AR而Cost相对SD。应同时保存原始tok/s、batch、输入/输出长度、阶段、资源与准确率，随后才计算同条件差值。这一阅读口径也适用于KV和视觉压缩，避免把内部条目比例换成全链路收益。

## 草稿候选剪枝改变执行路径，不缩短目标输出

EDD+PCT使用target hidden训练单层draft，再按预计接受收益剪树；主结果是batch1 A6000上2.04—3.62× walltime加速，不是输出长度减少或大batch吞吐保证。缓存/视觉压缩可能改变模型信息与答案，正确核验的speculative decoding则努力保留target生成，二者的质量协议不同。[EDD + PCT · §3—4/表2](https://aclanthology.org/2025.acl-long.486.pdf)。

PCT的树acceptance rate定义为接受路径长度/最大深度，不是所有候选节点中有多少被使用；最长接受不必最快，Llama7B CNN中PCT τ2.74低EAGLE2的2.77仍更快。sd−pj·st局部代理未完整建模树宽的验证开销，校准confidence也不能自动当路径独立接受概率或全局最优树证明。[EDD + PCT · §3.2/表2](https://aclanthology.org/2025.acl-long.486.pdf)。
