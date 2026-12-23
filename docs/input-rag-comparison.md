[返回论文目录](../README.md)

# 输入与 RAG 压缩：方法与证据对照

压缩器输出的表示、选择预算的方式和实际服务开销是三个独立问题。本组比较包含前序研究和2026年前沿工作，按机制建立联系；并非统一硬件、数据与模型上的复现实验。

| 工作 | 改变什么 | 问题与训练依赖 | 主要证据与解释边界 |
| --- | --- | --- | --- |
| [DAST](https://arxiv.org/html/2502.11493v1#S3) | 不同块获得的软token数量 | 有训练的软压缩基础；局部困惑度与全局注意力融合 | 表3动态38.14对均匀34.90；辨别分配收益，尚不能替代全流程计时 |
| [EHPC](https://proceedings.nips.cc/paper_files/paper/2025/file/e356ed5f27885c79c7cb597bb1107c94-Paper-Conference.pdf#page=8) | 原始文本中留下哪些token | 按模型做合成探针；压缩时读取本地注意力，不训练压缩器 | 表5压缩0.88秒，总计1.99秒；把0.88当回答时延会漏算读取 |
| [PISCO](https://aclanthology.org/2025.findings-acl.800.pdf#page=5) | 每段自然语言转为少量向量 | 序列级teacher蒸馏，同时训练压缩与读取LoRA；文档可离线编码 | 表2 Mistral均值0.71→0.68；无额外预训练不等于无训练/无teacher成本 |
| [EXIT](https://aclanthology.org/2025.findings-acl.253.pdf#page=7) | 保留哪些完整句子 | 问题+所属文档+候选句的并行分类；HotpotQA标注训练 | 表2 FLOPs增加而时延略降；并行度与自回归步数不能由token数代替 |
| [ACC-RAG](https://arxiv.org/html/2507.22931v3#S4) | 消费多少压缩表示前缀 | 分层训练压缩器与RL停止选择器；压缩可离线，停止决策在线 | 表1平均Match35.23低于RAG38.17；FTIT更低与平均质量损失并存 |
| [Soft Compression · New Knowledge](https://arxiv.org/html/2612.00825v1#S3) | 已存向量的内容 | 原文重建梯度只更新每段向量，不更新模型权重；上游仍有训练 | 表1新事件上回收部分损失；表25索引细化付费、batch1不见批量加速 |

## 动态预算不是同一种机制

DAST在给定总容量下重新分配块预算，ACC-RAG根据当前问题选择足够的嵌入前缀，EXIT按相关性阈值决定句子数量。三者都能改变最终保留长度，但控制变量、训练信号与接口不同。固定预算对照应同时固定总保留量和原始候选证据；EXIT的固定句数消融改变了长度，因此差分不能全部归因于“自适应”本身。[DAST · §2/表3](https://arxiv.org/html/2502.11493v1#S3)；[ACC-RAG · §3/表2—3](https://arxiv.org/html/2507.22931v3#S4)；[EXIT · §6.4/表3](https://aclanthology.org/2025.findings-acl.253.pdf#page=7)。

## token、FLOPs 和时延应分别报告

EXIT的表2中，压缩与读取合计38.40 TFLOPs，高于raw的13.04，但0.88秒略短于0.95秒；该论文将差异联系到并行分类。EHPC的0.88秒则只是压缩部分，加上读取才是1.99秒。两篇出现相同数字并不表示相同运行阶段，也不能合成一个性能排序。[EXIT · 表2](https://aclanthology.org/2025.findings-acl.253.pdf#page=7)；[EHPC · 表5](https://proceedings.nips.cc/paper_files/paper/2025/file/e356ed5f27885c79c7cb597bb1107c94-Paper-Conference.pdf#page=8)。

ACC-RAG测量首token推理时间，EXIT报告压缩和读取生成时间；它们回答的是不同服务问题。两者的训练、召回器和质量指标也不同，不能直接比较“几倍加速”。[ACC-RAG · §4.3](https://arxiv.org/html/2507.22931v3#S4)；[EXIT · §4/6.2](https://aclanthology.org/2025.findings-acl.253.pdf#page=7)。

## 标准问答集不能替代新事实测试

PISCO的原论文在五文档通用QA上接近各自raw-reader；2026年新知识工作在gold passage、新事件等条件下发现更大缺口。后者改变了问题分布、段落和评测协议，应理解为补充了适用条件，而不是在完全相同实验下推翻前者。PISCO/Mistral在Fresh top-1中从0.588提升到细化后的0.648，仍低于raw的0.872，说明“部分恢复”与“信息无损”需要分开。[PISCO · 表2](https://aclanthology.org/2025.findings-acl.800.pdf#page=5)；[Soft Compression · New Knowledge · §2—4/表1](https://arxiv.org/html/2612.00825v1#S3)。

## 离线成本怎样摊销

对可复用文档，比较应包含索引构建成本以及每次查询的费用。作为分析表达，可写为总成本 = 构建成本 + 查询次数 × 每次查询成本；只有压缩后的单次成本确实下降，增加复用才可能摊薄前期费用。这是比较口径，不是新增实验结果。

新知识论文的表25给出具体条件：Qwen PISCO-like、单L40S、batch16、每题5段、各8向量、生成16 token，读取1.18→0.54秒/批；10步细化另付约0.32秒/段。该配置按作者计算，含细化约42次段落被检索后才抵消前期时间；batch1约0.4秒，两种输入近似相同。数字只属于该配置，不能套到单用户API问答或PISCO/Mistral的质量表。[Soft Compression · New Knowledge · 附录D.12表25](https://arxiv.org/html/2612.00825v1#S3)。

## 哪些实验更能辨别下一步增量

比较同一检索集上的原文、长度匹配抽取、软表示与动态预算，并同时测证据覆盖和答案质量；分别扫描查询数、输入长度、输出长度和batch；在否定、数字、稀有实体及知识冲突上检查信息损伤；最后才检验多种压缩的联合收益。这些是由上述差异形成的实验建议，尚非已完成的统一验证。

## 从离线复用到在线问题相关压缩

[OSCAR](https://proceedings.iclr.cc/paper_files/paper/2026/file/064aae662bdd38d031e33596b215d50c-Paper-Conference.pdf#page=5)把查询放入软压缩器，可用同一次前向产生表示和重排分数。这拓展了本组PISCO的离线文档编码思路，但牺牲任意跨问题复用。正式版表1Mistral7B的0.68平均Match与raw0.68接近，20.33→6.15是TFLOPs；附录D表6另给高batch折算141.6→50.1ms，不能把两种倍率混作一个单请求服务结论。正式标题与arXiv v2标题不同，本清单保留两者关联。

## 从通用删词到可回答性：三个经典与三个2026方法

以下六篇扩展原代表组，围绕“如何决定保留什么”建立方法谱系；不是把不同读取器与数据集排成统一名次。

| 方法与正文 | 保留信号与单位 | 问题/训练依赖 | 可核对工作点与限制 |
| --- | --- | --- | --- |
| [LLMLingua](https://arxiv.org/html/2310.05736v2) §4—5 | 分层预算与迭代条件困惑度，示例/句子/token | 压缩小模型指令对齐；读取器不更新 | GSM8K78.85%/2366→79.08%/446；BBH强压缩70.07→56.85，信息量代理不保证推理证据 |
| [LongLLMLingua](https://arxiv.org/html/2310.06839v2) §4—5 | 问题条件似然、对比困惑度、重排/动态预算 | 每query需重新判断；生成后原文映射 | NQ位置10，54.1→71.2（不重排）→75.5（重排）；21.4pp含顺序效应 |
| [LLMLingua-2](https://arxiv.org/html/2403.12968v2) §3—5 | GPT-4删词标签蒸馏，双向keep/drop分类 | 离线teacher与训练；压缩可问题无关 | MeetingBank87.75→86.92EM/约3.1×；LongBench39.1低于Full44.0，接口便宜与任务最优不同 |
| [CodePromptZip](https://arxiv.org/html/2502.14925v2) §3—6 | Java AST类别、任务删除优先级、复制解码 | 任务/删除比例控制，CodeT5训练 | assertion42.1EM/440token优于LongLLMLingua34.1/474，但Full50.5/626；23.4%相对提升不是23.4pp |
| [IterCOMP](https://arxiv.org/html/2608.13588v1) §4—5 | 混合句子检索、可回答性判断、最多五轮 | 生成后续query，按证据充分性停止 | MuSiQueF1 19.92→27.36、reader保留0.14；难度4-hop仍20.72，控制器调用不在主费用表内 |
| [EffComp](https://arxiv.org/html/2611.02766v1) §3—5及附录C | 文档重排、全上下文句子分类、accuracy/压缩联合奖励 | SFT→GRPO→优质rollout监督回放 | HQA BGE36.3对Raw34.6、39.5×；2Wiki25.0低于Raw29.1；实际时延另看500样本工作点 |

### 四个不能由摘要最高值代替的区别

**任务相关和问题相关是两条轴。** LLMLingua-2为问题无关分类器，CodePromptZip按编程任务学习类别优先级，LongLLMLingua每个query重新打分，IterCOMP还根据中间可回答性重写query。前三者可能共享部分离线资产，最后一种会增加在线调用。一次压缩后能否复用，需要回答“换的是问题、任务还是读取器”，不能用一个通用/专用标签概括。来源：上表各方法章节。

**过滤证据与删除冗余的贡献要拆开。** LongLLMLingua重排带来额外增益；EffComp的无reranker/BGE版本在HQA分别37.4/36.3，压缩率却26.8×/39.5×；IterCOMP随着hop增加，平均轮数和保留长度都上升。跨论文综合判断：更短并不是所有设置的充分目标，固定召回与顺序、对齐reader最终长度后，才可辨别选择、结构与压缩各自作用。

**训练标签和在线答案泄漏分开。** CodePromptZip用验证集构造优先级，EffComp训练阶段用标准答案过滤并计算奖励；这属于离线监督，不等于部署时知道测试答案。相反，oracle evidence/预算上界也不能当免费可用组件。比较时应报告训练数据、调参划分及oracle是否仅分析用途。来源：[CodePromptZip](https://arxiv.org/html/2502.14925v2) §3/5，[EffComp](https://arxiv.org/html/2611.02766v1) §3/附录B，[IterCOMP](https://arxiv.org/html/2608.13588v1) §3—5。

**可回答性不能只看保留token。** LLMLingua-2的GPT-4恢复案例不证明可逆；CodePromptZip的CodeBLEU不证明编译通过；IterCOMP的末跳判断可能过早停止。应成对观察最终质量与结构/证据指标，并单列原文因超窗口被截断的对照。原研究尚未提供完全统一的固定质量比较，本页不补造排行榜。

## Agent历史：缩短上下文不保证执行更便宜

[Beyond Token Savings](https://arxiv.org/pdf/2609.32961v1)将压缩拆成“压什么/何时触发/删多少”，对三模型、100个SWE任务和40个Terminal任务各三次尝试。Qwen/SWE的工具清除TRC用0.57×累计token、0.79×墙钟，resolve53.7%；但Terminal若干策略约只用三分之一token，墙钟却长20%—80%。这是Agent在压缩后改变行为与调用序列的证据，不是仅压缩器内核慢。摘要可能引入额外调用、丢失操作锚点，导致重新查找和失败恢复。主资源比剔除超时运行，成功率却包含超时失败，故必须同时阅读两种分母。[Beyond Token Savings · §3—4/附录A.5](https://arxiv.org/pdf/2609.32961v1)。

账单更要拆开：原文估计的是新输入+0.1×缓存输入+摘要输入；输出不计入该“输入成本”。缓存由prompt变化估算，Qwen实际上关闭prefix caching。因此0.71×估计成本既不是已收取的服务账单，也不是实测cache hit rate。触发阈值来自各模型未压缩轨迹需求分位，不能把某一工作负载的阈值直接抄到另一模型。[Beyond Token Savings · A.4/A.5.2](https://arxiv.org/pdf/2609.32961v1)。

### 文本摘要、模型内软合并与检索证据不是同一接口

ASTC不把完整历史改写成自然语言，而在混合GDN-attention的内部状态形成可复用soft token；保护数字、标识符和API边界。Office主表48.42→54.74%且attention pairs少59.84%，但去保护的AppWorld从33.33降至20.83%。这支持保护精确值的重要性，不能证明每个soft token都保留全部未来信息。其早层仍完整读取，下游才短；query-cache交互数与attention pairs都不是字节或秒数。[ASTC · §4—6/表1—2](https://arxiv.org/pdf/2610.41291v2)。

已有RAG六篇主要面对查询与文档；Agent还须保留动作—工具输出、路径、错误和恢复状态。只保system与初始任务不等于保完整过程约束：Beyond Token Savings的TRC fallback还可能截去原先近期受保护的响应。可复用原文、结构化操作锚点和模型内软状态分别影响可核查性与迁移接口，需按任务比较。上述差别来自原文综合，尚无这两篇与RAG方法在同一Agent上的统一实验。[Beyond Token Savings · A.2](https://arxiv.org/pdf/2609.32961v1)；[ASTC · §4](https://arxiv.org/pdf/2610.41291v2)。

## 控制说明、工作历史和软输入：压缩的内容先区分

| 对象 | 新增证据 | 对照时要固定什么 |
| --- | --- | --- |
| 静态system/工具控制说明 | [CompressAgent](https://arxiv.org/pdf/2608.01056v1)：九ACC、控制协议与最终环境状态 | 执行工具/validator不压缩；运行失败与重试无条件记账；只九顶层独立ACC |
| 动态SE工作历史 | [AttnCompress](https://arxiv.org/pdf/2609.08318v1)：PPL块、proxy attention、近期原文与周期重选 | 原始历史保留外部，long prefix稳定仅普通步，refresh仍使cache失效 |
| 连续输入embedding | [K-Token Merging](https://aclanthology.org/2026.emnlp-main.19.pdf)：每K输入向量并成1、LoRA适配 | encoder训练/reader适配、输出仍未压缩、任务质量与显存实测 |
| 检索调用预算 | [AnySearch](https://aclanthology.org/2026.findings-emnlp.1857.pdf)：有脚手架退火后撤除，自适应B训练 | B是call而非token；top3文档长度/累计重读/缓存费用另外统计 |

CompressAgent与前述Agent历史研究并不冲突：历史研究保护system原文，CompressAgent恰好干预system侧控制说明，工具执行schema/validator保持原样。它的GLR保75%时93.8→92.7%成功仅是有限设置接近，非非劣保证；在35%预算SBC47.0%、OAC39.0%、GLR19.9，且OAC对GLR的确认性区间跨零。更长也不自动更好，义务覆盖也不自动保证可执行。[CompressAgent · §III—VI/表II—III](https://arxiv.org/pdf/2608.01056v1)。

AttnCompress把摘要替换为代理注意力与保留原始历史的重选，能在注意力转移后恢复旧证据。其Full→压缩主均值55.17→53.17%，输入减42.3%、估计cost减20.2%，但端到端304.2→366.7秒变慢；相对昂贵AgentDiet才快26.4%。五次QwenCoder重复实验中cost.0563→.0566，也不能说每模型都省钱。表6对4B/8B analysis时间的文字与数字反向，现阶段不从该表提炼proxy尺度规律。[AttnCompress · 表1—2/6/图4](https://arxiv.org/pdf/2609.08318v1)。

K-Token Merging把所有输入embedding参与聚合，不是信息无损证明；主体小模型、需要encoder和LoRA训练。7B/batch2的0.789→0.624秒伴随峰值显存增加6.6%。输入长度−75%对应attention n²项约−93.75%，未包含整模型线性层、encoder和生成阶段，不能替代测得的整模型FLOPs。[K-Token Merging · 脚注1/表4—5](https://aclanthology.org/2026.emnlp-main.19.pdf)。

AnySearch以正确答案/搜索次数衡量工具生产率，训练B1—5、测试到B8。主图“总token”指output+检索返回，不是每步所有prompt反复消费之和；因此与Agent历史研究的累计输入账不同。其单run328GPUh、相对SearchR1320，训练并未变免费。一个策略覆盖多个预算的摊销优势有实验条件，不能假定所有固定策略改变cap都必须重训。[AnySearch · §3—4/附录表7/A.3](https://aclanthology.org/2026.findings-emnlp.1857.pdf)。

## 先辨认收益来自隔离、压缩还是表示变化

| 方法 | 压缩/选择单位与接口 | 主要质量与成本证据 | 对照限制 |
| --- | --- | --- | --- |
| [EnComp](https://aclanthology.org/2026.aacl-long.39.pdf) | 395M encoder，逐passage一次预测句子删除效应，原句抽取 | Hotpot8B EM31.1→33.2、压缩.045秒、留13.8% | 只是compressor latency/显存；不同法保留率不完全一致 |
| [BRIEF-Pro](https://aclanthology.org/2026.findings-acl.696.pdf) | 3B自回归摘要；5/10/20句或AUTO | 70B四集QA44.98→45.58、word压缩32× | 合成长上下文子集；句数不严格、word不等token |
| [OpticalRAG](https://arxiv.org/pdf/2611.13675v2) | 离线文本→像素→patch索引，在线检索+16软prefix | LBv2 503题30.62→35.79；BAMBOO却61.0<RECOMP75.5 | 16只documentprefix；另有query完整LM与问题输入、离线编码 |
| [Z-tokens](https://arxiv.org/pdf/2603.25340v2) | 离散可变码、同骨干三LoRA，直接答或Z空间再还原 | Qwen4B30K E2E22.67→17.21秒，generation tok/s约翻倍 | 自回归compress已计时间，但generation显存不是全pipeline peak |
| [MADARA](https://arxiv.org/pdf/2606.25191v1) | 模型—任务先profile再固定路线；可隔离每文档答题 | Llama/TQA NF29.8→PDE79.6，随机隔离同79.6 | 不是普通提示压缩；多次生成可比NF多，跨文档链可能断 |

### “边际贡献”的反事实作用在哪个模型

EnComp训练时用自身doc可答logit比较完整passage与删句passage，再把差值蒸馏到句子head；Hotpot关键句标签提供rank监督。线上一次encoder避免逐句重算，是可信的摊销机制。但被估计的是这个可答模型的删除差，不是任意下游reader的真实答案效应，也没有联合所有文档的交互。BRIEF-Pro则用训练gold答案的LM似然剪oracle文档两端，以可读片段构造摘要监督；这同样只在训练有gold，不等测试依赖oracle。两个方法分别面向抽取与生成，对teacher成本、证据组合、域标签和重写错误应采用不同账目。[EnComp · §3](https://aclanthology.org/2026.aacl-long.39.pdf)；[BRIEF-Pro · §3.3](https://aclanthology.org/2026.findings-acl.696.pdf)。

EnComp的.029秒是两reader×两k再五集平均，.045秒是k20条件，不可任取较短值搭配另一工作点的质量。3.7×省显存和约2.75×快相对压缩器baseline，不是完整70B reader的RAG吞吐。BRIEF-Pro的32×按word计算，5句目标实际6.2、20句实际18.0；它提供粒度控制而非严格token预算。其70B非Wiki三集QA28.68仍低于Raw32.53，说明“universal”存在明确适用边界。[EnComp · 表1—2/§4.2](https://aclanthology.org/2026.aacl-long.39.pdf)；[BRIEF-Pro · 表5/附录表6](https://aclanthology.org/2026.findings-acl.696.pdf)。

### 十六个prefix与十六个总输入位置不同

OpticalRAG先用冻结Qwen完整编码最多1024token的query/选项，再把query投影进视觉空间检索top256，蒸馏成16个prefix；最终又输入prefix加问题文本。16只计documentprefix，不能解释成全pipeline只处理16token。像素排版、全部文档视觉编码与索引主要是离线工作，是否更便宜取决查询复用数、字体/页面规模、embedding存储和硬件，本论文未提供完整墙钟/费用摊销曲线。[OpticalRAG · §4/附录表10—11/D.8](https://arxiv.org/pdf/2611.13675v2)。

其lossless定理限定固定probe的唯一margin、低秩充分答案统计、Lipschitz readout，并构造足够宽的attention heads与任意Φ。它是条件存在性结果，不证明部署的8头、冻结Qwen和实际检索器对所有长文无损。主评测只选多选题；BAMBOO原始准确率61.0低于RECOMP75.5而自定CAP反更高，显示“最佳CAP”依赖质量—压缩偏好，不能冒称准确率最好。[OpticalRAG · 定理5.1/表1](https://arxiv.org/pdf/2611.13675v2)。

Z-tokens使用可变EOS和长度正则，能在相同基础骨干切换adapter。但语义复用、低PPL与高BLEU不等逐字可逆；v2明确采用重构质量，free-decoding500长度BLEU37.66不能被主表高BLEU覆盖。其30K输出64token完整时间加速约1.32×，生成阶段tok/s约1.98×，两者的差别正是自回归压缩等前置开销。选用Z空间推理还要单独生成响应码再解码，不能只数压后的提示长度。[Z-tokens · §3—4/表8/12/附录F](https://arxiv.org/pdf/2603.25340v2)。

### 隔离的价值不等评分永远无用

MADARA的Llama/TQA随机单文档隔离就达到完整PDE79.6%，说明该设置重评分增益有限；Mistral/Conflicts随机24.5却远低于full43.5，因而不能将结论扩大为所有弱模型都可去掉评分。MuSiQue100题随机隔离12%还低于Raw14%，3Agent30%高于PDE24%，跨文档推理需要组合证据。NF<30%这个固定规则在此会选PDE，未自动找到最好路径。[MADARA · 表1/6/附录算法2](https://arxiv.org/pdf/2606.25191v1)。

RSC扰动诊断自身无标签，但NF可答性校准需要标准QA答案，作者附录E已明确说明；校准监督与部署权限分别说明。MADARA表1把随机隔离标作1×calls，附录表18却给出d次生成对NF单次，且d10与主top5不同；因此其“省约4×”不等相对普通RAG省4×总token或墙钟。[MADARA · 附录E/L表18](https://arxiv.org/pdf/2606.25191v1)。

## 免线上语言模型评分，还需要核对离线搜索与压缩对象

Linguistic Rules用42个词法、句法、语义和篇章种子，经过六岛演化得到CPU程序；部署只调用spaCy，不再运行LM重要度评分。它的`compress(text)`不读取当前query，适合复用同一压缩结果，但没有由此获得任意问题的证据保证。高压缩时从删词转向选句，是已搜索到的程序趋势，不是句子选择在所有任务的理论最优性。[Linguistic Rules · §3/图5](https://aclanthology.org/2026.emnlp-main.511.pdf)。

| 比较对象 | 线上输入与调用 | 预先支付的成本 | 需要保留的质量边界 |
| --- | --- | --- | --- |
| Linguistic Rules | query-agnostic CPU解析/规则 | 同四benchmark训练400例，约26小时/50美元演化搜索 | RACE重压明显输，Qasper重构QA也弱 |
| EnComp | query–passage小encoder逐文档 | 带critical标签与训练期删句forward | 自模型可答性不等reader因果必要性 |
| BRIEF-Pro | 自回归摘要，另有reader | 合成45.2K、gold似然剪枝、3B训练 | word压缩与非Wiki负迁移 |
| TRS | 按新题检索skill，再增加输入前缀 | 大源题库轨迹、强模型蒸馏与索引 | 不压原query；代码任务可能更贵 |

来源：[Linguistic Rules · 正文方法与主要实验](https://aclanthology.org/2026.emnlp-main.511.pdf)；[EnComp · 正文方法与主要实验](https://aclanthology.org/2026.aacl-long.39.pdf)；[BRIEF-Pro · 正文方法与主要实验](https://aclanthology.org/2026.findings-acl.696.pdf)；[TRS · 正文方法与主要实验](https://aclanthology.org/2026.acl-industry.154.pdf)。

Linguistic Rules的Direct和Reconstruction不是同一条免费路径：重构先让另一LLM还原，再回答。QA可用不等原文逐字可逆，也未保证换问题仍保真。1.5×时Qasper Direct62.51%，2.5×RACE却69.52%对LLMLingua2的87.00%。长文本多项比较CI跨0，原文明确只能说统计不确定，不能称“效果等同”。[Linguistic Rules · 表1—2/21](https://aclanthology.org/2026.emnlp-main.511.pdf)。

该方法的1.5×总体压缩时延234.5±370.5ms，2.5×8.4±8.5ms，包含不同规则程序及长度分布；不应从“CPU且无LM”推断每个预算同样快。对照baseline的GPU/CPU不同，另有一次性载入与搜索，不能把压缩器单段几毫秒当完整RAG延时。[Linguistic Rules · 表22—23/Limitations](https://aclanthology.org/2026.emnlp-main.511.pdf)。

## 短自然语言和短latent，在成本账上连接输入与输出

Interlat把发送端推理压成短连续状态，交给训练过的接收端；这比“只把CoT放到上下文里”更进一步，但仍需sender生成、adapter和actor计算。消息位置数、向量传输字节与API计费token不同。对soft context的评估也应同时追踪encoder、compressed prefix以及回答时的额外展开，避免只报某一侧序列长度。[Interlat · §4/表3](https://aclanthology.org/2026.acl-long.1248.pdf)。

CONCISON则使用自然语言规则直接压输出，缩写表是tokenizer相关，155对中只保32—71对；缩写自身FineWeb省约.8—2.2%，大幅输出节省来自整个提示行为。它多付约270输入token，是否由prefix cache抵消取决于实际命中；输入更短、输出更短和全部API费用必须分开度量。[CONCISON · §5/附录E/H](https://aclanthology.org/2026.aacl-long.268.pdf)。

## 全局压缩与局部证据：组合也会产生干扰

把完整文档或示例池压成可复用表示，能够减少重复处理，但稀有例外与分布在多处的规则面临不同风险。以下比较的是信息放在哪里、谁来解码它，不能仅用一个压缩倍数判断保真。

| 方法 | 保留对象与使用接口 | 预先与在线成本 | 有界实验结论 |
| --- | --- | --- | --- |
| Memory Utilization RL | 16token块→1向量，每向量另加2边界；训练decoder按需展开 | 7B/32B训练428/1208 H100 GPUh；TTFT实验预计算encoder结果 | decoder位置实缩约5.3×；7B ID保98.8%，OOD仅93.1% |
| CacheNotes | 任务CPT给原corpus KV打分，CPT本身不作线上prefix | 离线完整prefill/CPT生成/评分，线上复用cache | broad多跳较强，直接局部检索RAG更好，换任务有负迁移 |
| Compression + Retrieval | ExpectedAttention保25%示例KV，再加top8原文例子 | prefix按共享题摊销；summary生成另排除 | 全局规则与局部例外互补，但正确override被检索到仍可能输给default |
| RRK | 文档离线压成8soft位置，listwise一次forward评分 | PISCO/蒸馏+48h微调，离线文档编码不计query scoring | rerank约.06s/query，平均nDCG略低更慢的大模型，不测最终QA保真 |
| RepoDistill | 多轮函数budget、PPL/MMR选代码块后送reader | 多轮4B/闭源、0.5B PPL、图检索和记忆更新 | 最终reader输入200K→67.4K不等整个pipeline省66% |

来源：[Memory Utilization RL · §3/表3/附录J/K](https://aclanthology.org/2026.acl-long.682.pdf)；[CacheNotes · §3—5](https://aclanthology.org/2026.eacl-long.309.pdf)；[Compression + Retrieval · §3—5](https://aclanthology.org/2026.findings-aacl.179.pdf)；[RRK · §3—6](https://aclanthology.org/2026.emnlp-main.1336.pdf)；[RepoDistill · §2—4](https://aclanthology.org/2026.findings-acl.217.pdf)。

### 近乎可重构与真正会用，是两个测试

Memory Utilization RL先训练重构、续写、摘要和QA，再用答案奖励优化decoder；它的提升支持“重构能力未必自动转化为答题能力”。但高ROUGE不等每个数字和事实精确可逆，隐式展开的n-gram匹配也只是行为证据，不能独立证明展开是性能提升的唯一原因。7B SQuAD92.3→79.8仍有明显损失，32B的高平均保留率也不是逐任务精度等效检验。[Memory Utilization RL · 表3/§6/附录D/E](https://aclanthology.org/2026.acl-long.682.pdf)。

UCoT在推理前由问题预测soft CoT，Interlat让发送者直接生成短latent，而上述方法编码真实外部context。三者监督与输入信息不同：不能将“由问题学得的推理先验”当成“已观察文档的无损压缩”，也不能把向量位置数当成同数token ID的存储字节。[UCoT · §4](https://aclanthology.org/2026.acl-long.1810.pdf)；[Interlat · §4](https://aclanthology.org/2026.acl-long.1248.pdf)；[Memory Utilization RL · §3](https://aclanthology.org/2026.acl-long.682.pdf)。

### 查到例外，并不等模型采用例外

ManyICL合成任务中，纯检索Local Exception准确1.000，纯压缩.158，组合恢复到.871。继续提高压缩，例外正确率仍可跌至.214；正确override始终被检索到，89.6—100%的错误却回答default。这提供了比“召回率不足”更具体的边界：压缩可能强化全局多数规律，进而与局部例外竞争。真实任务也非统一获益，Gemma GSM纯Latent .934比组合.925高。组合多了8条原文，比较时还需匹配真实总输入而不只匹配原始pool。[Compression + Retrieval · 表1/2/图4/附录A/B](https://aclanthology.org/2026.findings-aacl.179.pdf)。

CacheNotes的任务先验也有两面性：summarization CPT换到Passage Retrieval从39.5降到27.0，而QA变化不大。它保的是任务相关的原文KV，不是普遍完备的cheat sheet。多query复用需要语料、模型和任务先验稳定；独立压块再合并仍缺跨块attention和位置一致性，不属于已解决的任意大知识库增量更新。[CacheNotes · 图9/Limitations](https://aclanthology.org/2026.eacl-long.309.pdf)。

### 仓库代码与排序阶段的局部节省

RepoDistill把检索、训练和压缩同时加入Direct无context基线，较Direct提升不能全归因压缩；LongCodeU固定context与模块消融提供更合适的补充。函数比例0/25/50/75/100%也不构成全局硬cap，MMR的query困惑度差不是精确互信息，greedy选择不证明依赖链完整。它的代码生成收益按Pass@k读，32.1→42.6应为+10.5个百分点。[RepoDistill · §2/表2—3/附录A](https://aclanthology.org/2026.findings-acl.217.pdf)。

RRK压缩表示确有独立研究价值，但计时只包含query-time评分和加载，不含离线编码。Table7与PE-Rank/E2Rank的时延还来自其他文献估计，不能当完全同硬件实测排行榜。主BeIR表58.4/.06s对Jina59.8/.28s是质量—速度权衡；均值“不显著不同”也不是预设容差下的等效证明。[RRK · §4/表1/5/7](https://aclanthology.org/2026.emnlp-main.1336.pdf)。
