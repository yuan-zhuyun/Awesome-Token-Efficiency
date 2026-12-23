[返回论文目录](../README.md)

# KV缓存压缩：六篇机制、误差与资源约束对照

本页比较TriAttention、GraphKV、KVzip、CompressKV、MetaKV与The risk of KV cache compression。前四者主要改变缓存保留策略，MetaKV选择已有配置，最后一篇研究理论风险和merge-reduce算法。六篇不是同一benchmark排行榜；理论误差、综合质量和资源约束成功率分别解释。

| 工作与来源 | 决策或保证对象 | 具体证据 | 费用与边界 |
| --- | --- | --- | --- |
| [TriAttention](https://arxiv.org/html/2604.04921v1#S5) | 校准pre-RoPE查询中心，预测未来访问 | Qwen3/AIME25，2048缓存32.9%对Full40.8%；3072另点同40.8%、吞吐2.5× | 每128步驱逐；离线校准；速度取最大batch |
| [GraphKV](https://arxiv.org/html/2509.00388v1#S7) | 相似图衰减既有重要性，避免重复选择 | Llama3/512，SnapKV均值39.97→40.35 | PyramidKV的QMSum解码5.133→5.265秒；并非必然加速 |
| [KVzip](https://arxiv.org/html/2505.23416v2#S3) | 原文重建作为无未来问题时的覆盖代理 | 124K/FP16，每层attention0.39→0.17ms，缓存16.3→3.3GB | 新上下文额外评分前向；多查询摊销与head级离线方案分列 |
| [CompressKV](https://arxiv.org/html/2606.24467v1#S4) | SRH选择与跨层误差预算 | Llama3.1/256平均缓存46.71，对Snap45.21、Full49.08 | SRH和层误差离线测；仅prefill驱逐的协议不能当在线恒定缓存 |
| [MetaKV](https://arxiv.org/html/2609.07966v1#S3) | 预测资源后选10种配置，最大化预算内成功 | 2秒/80MB：CSR0.314→0.366，违约45.9→35.8% | 选择器10.96ms；内存仅KV；profile与跨硬件重训另计 |
| [KV compression risk](https://arxiv.org/html/2607.01520v2#S6) | 单头attention MSE的minimax上下界及因果merge-reduce | Qwen3-32B/long-v2，6152可见token时d128与Full点估计同37.04%，SE±4.65 | 对照prefill预算不相同；单seed；无端到端速度数字；适用理论条件与数值实现分别解释 |

## 一、未来query的信息量比“是否免训练”更能区分协议

TriAttention把离线查询统计作为未来访问的先验；CompressKV用答案span识别检索头，但在线仍按当前prompt的观察窗选token；GraphKV继承基础打分。它们需要模型内部信息，不是任意黑盒prompt压缩。KVzip在无未来问题时重建上下文，目标是同一缓存供多个问题复用。MetaKV又是另一层决策：它不发明新的token评分，而是预测哪个已有配置更可能满足当前请求约束。

风险论文中query-aware是已知未来query的分布，不等价于已知真实答案，也不等价于只读到当前问题。它的query-agnostic下界说明：在允许尖锐检索、足够维度/半径、有界value的最坏情形族中，仅有缓存冗余不足以保证对任意未知query都超越采样的风险阶。这个结论与KVzip在特定任务分布上的经验成功不矛盾；后者没有承诺对所有未来分布给统一保证。

## 二、代理误差与任务正确性不能互相替代

GraphKV以key相似性抑制冗余，CompressKV以attention输出Frobenius误差分配容量，风险论文显式跟踪softmax分子和归一化项的response profile。三种代理保留的对象不同。同key不意味着同value，同attention输出近似也不能自动推出多层推理答案完全不变。

风险论文的理论保证针对单头MSE。在实验中，d128聚类与Full同为37.04%，但标准误约4.65pp，且只跑一个随机种子；这只能作为该设定的点估计。实际聚类还为数值稳定使用uniform初始measure，而与softmax精确等价的理论measure含key范数权重。因此应分别阅读理论条件、算法实例和任务成绩，不能合成“已证明压缩后LLM准确率不下降”。

CompressKV表3的组件差分更直接：Mistral/256预算43.76→44.96→45.43，分别加入SRH选token和层分配；SRH相对传统检索头的增益为0.24。若把所有收益都称为“发现语义头”，会忽略预算分配和共享索引的共同作用。它的误差校准在LongBench完成，完整样本划分独立性还需要源资源进一步核对，不能在信息不足时直接指控泄漏或宣称不存在重合。

## 三、“每步只看K个”不等于“总存储只有K个”

风险论文§5核心attention至多2K个atoms，实际实验加最近块与8个sink后为3K+8；K2048对应6152。流式merge-reduce存储还有O(K log(t/K))的桶。KVzip先完整prefill，再评分并压缩；GraphKV还要构图，CompressKV要访问校准头。理论可见数量、实际分配GB、峰值GPU显存与准备阶段的最大值必须分别列。

MetaKV的预算明确是峰值KV内存，主表FP16为34.47MB，并不是8B模型加权重只需几十MB。其10候选中还包括不压缩；可行时优先FP16，说明自适应系统不必在每个请求都压得最狠。给定严格限制无可行配置时，它选择相对违约最少的候选，因此不能把预测过滤写成硬内存/时延SLO保证。

## 四、质量、违约与时延应同时看

MetaKV在2秒/80MB下CSR增加0.052，但准确率低2.2pp；改进来自质量与违约的联合取舍，不能只报“提高正确率”。其KVQuant4bit平均21.67秒而FP16仅2.01秒，说明当前硬件与内核实现决定量化实际速度。论文只覆盖一个模型与硬件，不能据此宣布KVQuant普遍更慢。

TriAttention的吞吐、GraphKV的解码时间、KVzip的attention层延迟、CompressKV的固定1024生成计时，与MetaKV的整请求时延回答不同问题。即使固定KV预算，输出长度变化也能改变总时延；即使缓存按比例下降，prefill峰值也可能不降。公平对照应同时固定基座、输入、生成规则、采样次数、batch与内核，再报告TTFT、TPOT、总响应和峰值内存。

## 五、已有证据支持的开放问题

- 压缩准则是否更好，应区分同总预算、同质量和同资源约束三个比较；图级去冗余或头级选择的收益要与跨层预算分开消融。
- 多查询复用应扫描问题数量、query分布变化与上下文更新率，并把首次评分/重建纳入总成本；没有完整计时不能给通用摊销次数。
- 输出压缩与KV压缩联合时，应检查是否增加重试、改变长度尾部或丢失中间状态；两个组件最佳加速比不能直接相乘。
- 强检索和长推理应分别压力测试：平均分维持可能掩盖稀有needle、数字或中间状态的损失。

这些比较条件用于区分预算、质量与资源收益；下节以SnapKV说明经典prompt缓存选择协议。

## 经典参照：SnapKV的冻结对象

[SnapKV](https://arxiv.org/html/2404.14469v2) §4—5在prefill尾部观察窗口中逐头投票，池化选出prompt KV；完整观察窗口保留，新生成KV追加。因此“2048缓存”描述受选prompt部分，不代表任意长生成时整个缓存恒定。完整prefill仍须发生，这与提前把输入编码为软token的[LCLM](https://arxiv.org/html/2606.09659v2)、跨query可复用的重建/元策略需要分别计时。

单A10080GB、固定512生成、16k/batch2的约3.6×是decode工作点；8.2×是可处理输入长度比。Mistral/GovReport在1024缓存32.85→25.89说明摘要细节损失，不能用平均保持率盖掉。后续KV方法若以SnapKV为基线，须确认预算是否跨层、生成KV如何处理、窗口/池化设置是否一致。

## GPU驻留、主机访问与硬件估计

VerKV保留CPU完整缓存：表1的8×—32×是GPU驻留预算，2-bit草图1.76%全缓存也占预算。默认Qwen3-4B/16×的1.6×decode收益相对完整CPU卸载；ε0.5时自身36.6ms/token，完整GPU驻留只5.8ms/token。它解决的是放不下时的传输取舍，不是证明在放得下时也比Dense更快。GQA又把多个query-head取回条目合并，75.3%决策需取回时，93.5%共享KV-head步骤实际取回，不能把二者当相同免访存率。[VerKV · 表2/§5.4/Fig6](https://arxiv.org/pdf/2611.11319v1)。

HiKV先淘汰token，再按Q通道和attention块选择K/V访问；专用排序器把选择开销纳入硬件。5.70×几何均值与7.95×最高速度来自匹配计算单元/SRAM的模拟，16nm面积/功耗来自后布局估计；FP16、batch1、4096prefill、按任务标定<1%质量损失。该证据不能被改写成实测A100或流片整服务加速。重要性组件占总面积8.64%，不是相对未给出的基线额外8.64%。[HiKV · §V/表I/图17—19](https://arxiv.org/pdf/2607.22389v1)。

这两篇也显示“有保证”有层次：VerKV精确草图的概率误差界不自动覆盖近似草图；HiKV的<1%是所测任务校准工作点，不是任意任务的保证。二者均没有通过节省KV直接减少最终输出token。与草稿方法的区别见[跨阶段导读的六方法对照](kv-visual-comparison.md)。

## 保多少维度与保哪些token

| 对照 | DynaKV | AnchorKV |
| --- | --- | --- |
| 被压对象 | 每token的K/V谱域前缀维度，token数不变 | token行，保留项原维度不变 |
| 学习与信号 | PCA初始化后继续训练128Mtoken；soft cutoff与平均率正则 | 免训，prefix/recent保护、分块配额、anchor距离×causalattention |
| 实体存储 | ragged连续buffer+起点索引，kernel按需重建 | 选中K/V行，decode复用压后cache |
| 预算含义 | WikiText2实测平均维度保留率，非每请求硬cap | 总行预算，极低cap还受74保护token约束 |
| 负向成本证据 | 4090吞吐29.65→29.84，仅约0.6%增 | Approx比Full快，但Hotpot179.905秒仍慢于无压缩138.751 |

DynaKV训练U和gate，KV8K从1024→197.87MB（20%配置）兑现缓存存储减少。但Qwen3-8B/48% LongBench48.97→32.14，明显低于Full；优于Palu21.36不能改写成近乎无损。继续训练、投影矩阵与索引也有成本，缓存MB不是整机峰显存。与Snap1024组合约5.9%预算LB28.88，相对Full30.44约94.9%，这才是指定配置的质量/容量点。[DynaKV · 表1/5—6/图4](https://aclanthology.org/2026.emnlp-main.524.pdf)。

AnchorKV的anchor是局部均值key，距离它远不等于对所有未来query有用，因而再以当前causalattention筛弱项。未来query未知与当前context无关是两种概念，论文只满足前者。表5纯diversity的coverage .905高于hybrid .898，LongBench却41.51低于50.09：代理几何覆盖不是质量充分条件。Full→Approx的GovReport497→183秒是任务级Full-query评分成本缩减，不是相对完整模型TTFT加速2.7×。[AnchorKV · §3—4/表2—5](https://aclanthology.org/2026.emnlp-main.2428.pdf)。

这两种压缩可在概念上沿channel与sequence轴组合，但组合的正确性、实际byte率、索引/对齐开销以及真实kernel速度仍应实测；不能由“正交”直接相乘准确率或承诺速度。DynaKV已测Snap组合，不能将该数据冒作AnchorKV组合实验。[DynaKV · §4.3](https://aclanthology.org/2026.emnlp-main.524.pdf)；[AnchorKV · §2.5/3](https://aclanthology.org/2026.emnlp-main.2428.pdf)。

## 预填充、未来重要度与缓存复用分别优化

| 工作 | 选择信号何时取得 | 主成本收益 | 仍支付什么 |
| --- | --- | --- | --- |
| [FastKV](https://aclanthology.org/2026.findings-acl.1610.pdf) | 浅层fullcontext后中层窗口attention | 后半层只传20%hidden、decode KV独立10/20% | 前半层完整prefill、TSP校准与选择；RULER仍掉分 |
| [LookaheadKV](https://proceedings.iclr.cc/paper_files/paper/2026/file/746222c1871d3fa7a94bdacabc34e26c-Paper-Conference.pdf) | 训练用已生成响应attention，在线32个learned位置 | 免在线draft，大幅降低相对draft的额外eviction成本 | 完整promptprefill、训练teacher生成/两次前向 |
| [REAL](https://aclanthology.org/2026.acl-long.1811.pdf) | 离线needle行为profile、线上windowattention | 更合理头预算、实体cache和kernel | profile与实际压缩开销；Full TTFT并未更低 |
| [A³ · KV Fusion](https://aclanthology.org/2026.emnlp-main.113.pdf) | 离线文档cache、在线浅层questionattention | 复用cache+只重算15%相关token | 离线构建/SSD加载；容量节约需要另加eviction |

FastKV的60%prefill口径由前半层100%、后半层20%token-layer平均而来，不代表所有计算恰好少40%。它允许KV保留10%独立于TSP20%，是两个可调轴；但RULER平均86.0→75.6，NIAH99.9不能覆盖这个质量损失。H2O/PyramidInfer未用FA2造成慢/OOM，实际速度比较也包含实现差异。[FastKV · 表2—4/§5.3](https://aclanthology.org/2026.findings-acl.1610.pdf)。

LookaheadKV的“14.5×”是32K时LAQ额外554ms对本额外38ms；总TTFT2314→1798ms实际约1.29×，而完整forward1760ms更快。它不减少完整prefill本身，而是用训练摊销降低重要度估计的附加成本。LongProc长输出2K F1从Full26.87→14.40，也不能仅以胜过LAQ11.49称无损。[LookaheadKV · 表3/图5](https://proceedings.iclr.cc/paper_files/paper/2026/file/746222c1871d3fa7a94bdacabc34e26c-Paper-Conference.pdf)。

REAL在手工needle上识别偏置和干扰，对给头分配预算有实证价值；但INF由attention质量比例构造，不是每头逻辑必要性的直接测量。Table5 Full4.45秒、REAL4.63秒，收益主要是比其他压缩baseline开销小和cache容量。其Fig7以REAL=100归一，是方法间相对图，不是完整模型无损率。Table6矩阵构建26—28ms也未拆清全部长度×位置probe的生成/预处理总账。[REAL · §2—5/表5—6/图7](https://aclanthology.org/2026.acl-long.1811.pdf)。

A³独立cache块的RoPE恢复只修位置，缺失跨块语义仍需部分重算；选择问题相关token在若干任务更有效，仍比Full质量低。reuse本身不省cache内存；1024容量的eviction扩展才释放约4.4GB并降低TPOT，且Llama均分43.18→41.72。各reuse方法加载相同预计算cache是受控实验中的共同条件，不能由此宣称冷启动、大规模索引或高并发IO成本消失。[A³ · KV Fusion · §3—4/表3/Limitations](https://aclanthology.org/2026.emnlp-main.113.pdf)。

## 从重要度到预算：共识、熵、反向信号与学习分配

KV压缩的新差异不只在“留下多少”，还在谁决定每层每头的额度、评分是否依赖当前问题，以及完整prefill之后还要额外支付什么。以下扩展已有KV对照，分别保留作用阶段与失败边界。

| 方法 | 重要度与预算信号 | 准备成本/作用阶段 | 关键质量与成本证据 |
| --- | --- | --- | --- |
| ConsistKV | 邻层共识+本层独有信息；分歧/熵调层额度 | 完整prefill后汇总邻层分数 | Llama30%均值42.41低Full46.94；32K时Snap更快 |
| EntroKV | 基础淘汰分数不变，以熵给头分预算 | 500条离线熵校准；在线熵统计 | Llama LongBench48.15近Full48.26，但RULER4K89.33低95.64 |
| LKV | 静态学得head比例，K/V内容MLP选token | 23K蒸馏；推理无query attention评分 | 200K decode3.19×，prefill却慢7.7%；128K检索有损 |
| ContrastKV | 全KB重构+随机噪声代理，双信号门控 | 预构建多query复用缓存，先完整prefill | 20%保91.68%相对均值，单检索项51.4→27.2 |
| HalluKV | 在HeadKV上删retrieval heads生成缓存 | 借离线head profile；decode持续调整 | 摘要幻觉多点下降，相对压缩基线慢5—7% |
| MaskKV | dLLM mask查询、层profile/头prompt偏好 | 扩散缓存近似+系统修正，非AR精确缓存 | 65%峰值下降含系统优化；GovReport128预算损失大 |

来源：[ConsistKV · 表1—2/6](https://aclanthology.org/2026.findings-emnlp.1793.pdf)；[EntroKV · §3/表1/附录E](https://github.com/mlresearch/v306/raw/refs/heads/main/assets/gao26a/gao26a.pdf)；[LKV · 表1/4](https://aclanthology.org/2026.emnlp-main.1183.pdf)；[ContrastKV · 表1/4](https://aclanthology.org/2026.acl-long.417.pdf)；[HalluKV · 表1/附录C](https://aclanthology.org/2026.acl-long.1542.pdf)；[MaskKV · 表1/5](https://aclanthology.org/2026.findings-acl.170.pdf)。

### 相同预算必须是实际缓存守恒

EntroKV主式6的线性熵预算不天然保证头平均等于β；附录E式10专门给出每步重归一化及整数余数分配，可以强制总额。公平比较应确认实验采用哪一版、保护token怎么计，并按GQA物理KV头统计，而不是仅匹配参数名β。这里既不能把主式视为已守恒，也不能忽略作者确实给出的归一化选项。[EntroKV · 式6/附录E式10](https://github.com/mlresearch/v306/raw/refs/heads/main/assets/gao26a/gao26a.pdf)。

LKV把head预算模型依赖性学进静态head embeddings，再由当前K/V预测token分数。它适于query-agnostic复用，但不属于根据每个新query实时更新head总比例。ContrastKV同样追求复用，却先付完整正向重构和负信号构建；并行计算不消除两者总计算。两者都需要给出查询次数、构建耗时与缓存失效才可算摊销，现有主表不足以提供通用break-even。[LKV · §3/附录C](https://aclanthology.org/2026.emnlp-main.1183.pdf)；[ContrastKV · §3/Limitations](https://aclanthology.org/2026.acl-long.417.pdf)。

### 熵、集中度与可用证据不能互相替代

EntroKV以集中度推导top-k质量是有条件的：majorization与单个熵数值的排序不同。分布(.6,.2,.2)熵高于(.5,.49,.01)，却也拥有更高top1质量，因此“熵更高必定更难保top-k”不能去掉集中度条件。KKT边际条件也未直接推出其线性规则是最终任务质量最优。该反例区分熵序与majorization条件。[EntroKV · 附录F](https://github.com/mlresearch/v306/raw/refs/heads/main/assets/gao26a/gao26a.pdf)。

ConsistKV以层间分歧保留特有token，HalluKV则在摘要时抑制生成上下文的自强化。它们支持“同一注意力分数不能覆盖全部用途”的综合判断，但未证明共识或lookback占比是事实正确性的充分条件。HalluKV在Mistralv.2幻觉率28.46→29.13反升，且源文被删的信息仍不可恢复；不能把更高source attention写成更少幻觉的必然保证。[ConsistKV · §3/表1](https://aclanthology.org/2026.findings-emnlp.1793.pdf)；[HalluKV · 表1/附录D](https://aclanthology.org/2026.acl-long.1542.pdf)。

### 打印公式、伪代码与实现要分级判断

LKV附录A用0&lt;k&lt;n排除全位于CDF一侧的情况并不成立：x=(0,0),k=.1的解λ=ln10，两个位置都在同一侧，但CDF和仍为.1。k=1.9也有另一侧端支。打印闭式需有这些分支；这一结论针对论文的边界推导，不构成对程序实现故障的判定。乘法attention避免log中间量的动机合理，但归一化分母与最终梯度仍需条件。[LKV · 附录A/B](https://aclanthology.org/2026.emnlp-main.1183.pdf)。

MaskKV主式6在全key上归一后取prompt占比，可以得到非均匀头偏好；附录算法3却打印只在prompt keys上Softmax，行和恒1，于是所有head prompt总量相同。这是方法与伪代码的内部不一致，需作者实现进一步辨别。它的65%峰值节省还包含mask-only投影和排除prompt hidden：已优化系统38.12→23.42GB约降38.6%，与原始68.13GB分母不同。[MaskKV · 式6/表5/算法3](https://aclanthology.org/2026.findings-acl.170.pdf)。

## 答案保留与证据保留的诊断

KV Faithfulness先让Full模型生成固定r，再让各压缩器读取同一q+r、只压r缓存，从&lt;/think&gt;继续生成。它隔离“已有内容还可不可用”，不等压缩器在真实在线生成时会走同一路径。主256token保留设置非常激进；另有2048在线实验作为作用域检查，不拿两者的结果互当对方数值。[KV Faithfulness · §2/附录A](https://aclanthology.org/2026.findings-emnlp.350.pdf)。

GPQA中Full57.7%准确、答案正确时错链42.3%，LagKV57.9%准确却错链90.2%；高准确度可能依答案线索而非可审计推导。AIME同正确答案且Full理由正确的匹配子集中，Snap的理由退化64.8%，KIVI4.2%。但KIVI2bit保全部位置，与256淘汰不是同字节预算；RULER KIVI64.3也低Full78.9，不能据此宣称量化所有任务无损胜出。[KV Faithfulness · 表3/5](https://aclanthology.org/2026.findings-emnlp.350.pdf)。

此处fidelity是错误中间声明插入后答案不变，稳定地错也可高分，因此与正确率、bias adoption及可见链judge并列。人审/多judge校准提高可信度，但没有证明可见理由等于内部计算真因。AIME KV约32×缩减而decode19.90→20.02ms/token不加速，再次说明缓存字节与实际服务速度分开。[KV Faithfulness · §3/表9/附录B](https://aclanthology.org/2026.findings-emnlp.350.pdf)。

CacheNotes把任务先验用于离线评分，和这些在线/诊断方法解决的问题不同。性能512—2048预算与8K cache计时不是同一点；在线.13s对RAG .61s来自已经构建缓存。离线13.5+25.9=39.4s不能忽略；按其展示的15.9s/题与.13s/题，单纯不等式至少3题才回本，且100K/128K输入尚未完全对齐，不构成精确通用盈亏平衡证据。[CacheNotes · 表2/RQ5](https://aclanthology.org/2026.eacl-long.309.pdf)。
