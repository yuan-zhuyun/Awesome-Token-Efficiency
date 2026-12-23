[返回论文目录](../README.md)

# 视觉与视频token：七篇表示、时间覆盖与动态需求对照

本组包含Dynamic-VLM、STTM、EvoComp、CoViST、CoverPruner、DSTP与AVTP。图像、视频、多图和视觉数学任务的输入形态不同，本页比较机制与证据范围，不把各自最佳保留率或速度拼成统一榜单。

| 工作与正文 | 选择/表示的对象 | 质量与效率工作点 | 不能省略的条件 |
| --- | --- | --- | --- |
| [Dynamic-VLM](https://openaccess.thecvf.com/content/ICCV2025/papers/Wang_Dynamic-VLM_Simple_Dynamic_Visual_Token_Compression_for_VideoLLM_ICCV_2025_paper.pdf#page=8) | 总预算在帧数和单帧细节间分配 | 12K预算下100token×120帧为60.9%，36×333帧58.7% | 模型和约2M合成QA联合训练；不是单模块免训练比较 |
| [STTM](https://arxiv.org/html/2507.07990v1#S4) | 四叉树空间粒度，跨帧向早帧合并 | VideoMME63.1→62.3%，TTFT2.039→0.640秒 | 无字幕/帧采样固定；单视频保留3.3—51.2%，不是硬30% |
| [EvoComp](https://arxiv.org/html/2604.17087v1#S4) | 答案损失搜索标签、训练小选择器 | 192token层2后裁剪保99.3%相对均值；手机总1154→726ms | 202M选择器和离线528候选评估；手机量化/context形状改变 |
| [CoViST](https://arxiv.org/html/2609.33397v1#S4) | 内容、贡献权重与原位置组成可继续缩减的状态 | Fixed160内容加48换行，总289.64→130.25ms | A800/POPE/batch1/自然EOS；Pro预算是层平均 |
| [CoverPruner](https://arxiv.org/html/2609.03158v1#S4) | 按被删token的需求加权，选原始覆盖代表 | LLaVA1.5/64保96.4%聚合质量；NeXT/320选择准备1.521ms/example | decoder ms/token与准备ms/example不同；不合并、不改token内容 |
| [DSTP](https://arxiv.org/html/2604.12358v2#S5) | decode时检测视觉需求转移，临时恢复reserved token | Qwen/MathVerse32.23→52.54%，每题119.35→102.55秒 | 初始33.3%，临时平均38.1%；保留reserved；InternVL反而慢 |
| [AVTP](https://arxiv.org/html/2608.26806v2#S4) | 隐藏状态变化打分，离线选层与多图预算 | Qwen/MuirBench64.81→65.54；MIRB45.21→41.88 | FA2/单A100、名义最终50%；OOM和真实质量损伤分开 |

## 一、覆盖、合并与带状态的代表具有不同语义

CoverPruner与CoViST都涉及覆盖，但前者只选择原始projected tokens，未把丢弃内容并入代表；后者还转移有效贡献、修正内容并把权重和原位置注入attention。STTM以时空局部性指导合并，EvoComp以任务损失学习保留集合。这些机制不能仅因都有相似度就当作同一种算法或彼此直接替代。

CoverPruner的submodular近似保证针对非负加权覆盖目标；“集合目标接近最优”不等价于“答案接近Full”。其NeXT/320 TextVQA57.8低于VisionZip58.8，平均最佳与每个OCR条件最佳不同。CoViST的Fixed/Pro又显示质量与速度可分离：同层平均预算下Pro通常有更好质量，但因更大初始集合与多次缩减更慢。

## 二、信息覆盖在时间上也会变化

Dynamic-VLM处理的第一种时间维度是视频内容：预算要在更多时间点和每帧细节之间分配。STTM进一步用相邻帧局部相似减少重复，但相似区域中的短暂文字或小动作仍需保护。DSTP处理的是另一种时间维度：即使同一张图不变，模型decode到不同推理步骤也可能需要不同视觉证据。

DSTP在预填充后保留reserved集合，检测转移再把新token与初始集合取并集，20步后恢复初始集合。它并未证明被剪表示可以永久删掉；初始k不是临时活跃集合的硬上限。表3的38.1%是并集期平均。与之对照，CoverPruner一次选择没有解码恢复机制；其VQA成绩不能直接推成视觉数学或多轮生成的同等可靠性。

RVIS诊断按Full已答对样本计算剪枝成功率，并排除4096长度截断样本；这种条件化分析不能代替全体样本准确率。注意力转移与失败相关、长度控制和恢复干预提供了有价值证据，但尚不足以称它是所有剪枝失败的唯一原因。

## 三、架构和attention内核决定部署边界

AVTP以隐藏状态变化替代在线完整attention地图，因此可继续使用FA2；但选择哪些层仍有离线attention分析，不能说完全无需attention或校准。Qwen3VL与InternVL的视觉attention分布不只集中在浅层，其选层不同于LLaVAOV。STTM的M-RoPE使用survived位置，CoViST保留原位置并加偏置，CoverPruner需要第0层LN/Q/K。一个“免训练”标签不足以回答是否改内核、需要哪些激活、能否接黑盒服务。

AVTP表中部分baseline发生OOM，低分包括未完成请求，延迟也无法可靠测量；这描述特定内存实现的实际可用性，并非同一成功样本上算法信息损伤的严格排序。对比应同时保留失败数量、有效样本分母和可运行配置。

## 四、实际速度不只由活跃token数决定

DSTP的Qwen3VL每题时间降低，但TPS24.99→24.11；收益同时来自生成长度2931.7→2412.7。InternVL每题9.14→9.99秒、显存25.2→26.3G，而准确率显著恢复。这是质量、速度和显存的工作点取舍，不能只摘录Qwen结果写成统一更快。附录固定1000生成的FLOPs也不能替代主表实际输出的时延。

CoverPruner的A6000/FP16表5为decoder ms/token，排除视觉编码、projection和tokenization；表8为额外准备ms/example。CoViST的POPE时延则包含视觉编码与状态构建。EvoComp手机还采用W4A16KV8、固定形状和最大频率；不同范围下的7.5×、2.22×、1.6×不可直接排序。

AVTP主表没有明标Latency单位，且Qwen/MIRB主表41.88与消融39.88不一致，阅读时保留原表与章节，不能自行统一。最终50%与每张图比例夹在5—95%也是不同预算约束；图像token数不均时，还需要直接报告全局实际数量与峰值。

## 五、训练与免训练都要记准备费用

EvoComp离线用真实答案评估候选mask，测试不使用答案；冻结原模型仍需训练选择器。Dynamic-VLM的性能包含合成数据与端到端训练。AVTP离线选层、CoViST冻结权重增益计算、CoverPruner一次probe与成对矩阵、DSTP每步监控都属于不同成本。完整比较应包含准备、在线压缩、全部层计算、生成长度及模型更新后的重建/重训。

下一步可在固定输入采样和基座下区分稀有小目标、OCR、瞬态事件、多图证据分配与长推理需求转移，再比较同预算曲线与尾部失败。这些比较条件分别控制输入、模型、质量与预算，组合方法的收益由配对实验检验。

## 补充：输入谱熵与输出视觉依赖

[EntropyPrune](https://aclanthology.org/2026.findings-emnlp.385.pdf)的ECL用于定位视觉输入剪枝层，逐token跨头谱熵决定保留；正式表1 LLaVA1.5-7B的192/576工作点聚合56.1→55.5，FLOPs8.80T→3.72T。NeXT高分辨率/OCR在320/2880预算43.7→30.5，均值保持不能掩盖细节损失。表5同MME工作点KV288→63.9MB，但整卡16.2→15.7GB，缓存条目缩减也不等于整卡同幅缩小。理论64×只针对特征谱分解，不是完整VLM加速。

[VIG](https://aclanthology.org/2026.findings-emnlp.219.pdf)压缩的是多模态输出CoT，故归入推理类清单；它没有直接删除输入视觉token。训练时多一次去图前向、GPUh增加17%，在线用普通decoder。视觉依赖代理不能保证读图正确，且低VIG句可能承载必要计算；与输入剪枝联合后的质量/速度是否叠加尚无本组控制实验，不能乘算最高收益。

## 证据覆盖、分辨率与样本选择

新增工作把两个问题分开：压缩器如何保存局部细节，以及测试集是否真的需要这些细节。CondenseVLM先选多样任务锚点、补少量上下文，再作空间—语义约束合并；TEVA在视觉编码前按问题提主体、检测区域，在固定patch容量中分配高分辨率局部。二者都改变“哪里有信息”，却处于不同阶段，有不同训练与辅助开销。VTC-Bench则改变被评价的样本总体，并不是另一个压缩器。

| 工作 | 预算/改变对象 | 主要证据 | 保留的条件 |
| --- | --- | --- | --- |
| [CondenseVLM · §3/表1/18](https://aclanthology.org/2026.emnlp-main.771.pdf) | 输入visual embedding锚点+合并，冻结模型 | LLaVA1.5保64/576，平均相对97.0%；A800保58全阶段0.334→0.191秒 | MMR是greedy覆盖的代理；局部失真假设不证明答案无损，TextVQA/Qwen高删减仍明显降 |
| [TEVA · §3—4/表1—4](https://openaccess.thecvf.com/content/ICCV2025/papers/Jiang_Token-Efficient_VLM_High-Resolution_Image_Understanding_via_Dynamic_Region_Proposal_ICCV_2025_paper.pdf) | 视觉编码前保256全局+473动态patch，另训练SO数据 | V* AR76.5/SRR77.6/OCR83.3；相对V* FPI12.31× | 新模型/四阶段训练+Llama主体提议/GroundingDINO；不是免训练下游剪token |
| [VTC-Bench · §3—4](https://aclanthology.org/2026.acl-long.195.pdf) | 原图可答且同预算downsample失败的Group A | ChartQA/删75% VisionZip−FastV差16.2pp，全体仅8.8pp | Group A随filter/预算变化，downsample在A为0由选样定义；不能只报子集替代总体 |

### 覆盖目标与实现代理的保证不同

CondenseVLM的facility-location覆盖项是单调子模，精确greedy有1−1/e近似比；实际用saliency减最大相似的MMR代理加速，不能直接把该近似比贴到实际实现。局部语义/空间平滑假设约束合并失真，也没有对所有下游问题的逻辑正确作保证。表1的平均相对97.0%可同时伴随GQA61.9→56.5；表3 Qwen2.5-VL高删减TextVQA85.0→61.3。应保原始子任务数值。[CondenseVLM · §3/表1/3](https://aclanthology.org/2026.emnlp-main.771.pdf)。

### 降采样是强基线，困难子集是补充诊断

VTC-Bench主表同预算下，删75%时Downsample平均相对91.0%，VisionZip84.9%；ChartQA却是65.0对66.9。该结果同时说明全局视觉题与局部图表细节的差别。再过滤出原图正确、downsample错误的Group A，downsample的0是条件定义，而非“压缩器在部署上完胜降采样”的新实验。跨budget子集会变化、跨目标模型仍依Qwen filter，需同时看全体分数、难例数量与过滤器敏感度。筛选后的分数不能与旧全样本榜直接排名。[VTC-Bench · 表1—4/§4.1](https://aclanthology.org/2026.acl-long.195.pdf)。

### 固定总patch与固定模型不是同一种公平性

TEVA保729视觉token并不代表与LLaVA/Monkey在相同训练和视觉编码器上只改变采样。SO数据、解冻阶段和辅助proposal都贡献性能；表4从256静态加到729也改变总容量。表1把同一RAP提供给部分区域基线，但对V*的12.31×完整pipeline和7.53×附加信息处理是不同分母，SpatialGPT的完整pipeline仅1.05×。文本密集且信息均匀时无区域可优先，作者明确承认限制。[TEVA · §4.2—4.4](https://openaccess.thecvf.com/content/ICCV2025/papers/Jiang_Token-Efficient_VLM_High-Resolution_Image_Understanding_via_Dynamic_Region_Proposal_ICCV_2025_paper.pdf)。

## 少看、少传与少说：视觉计算的三种位置

| 工作 | 改变的位置 | 新的选择信号 | 必须计入的条件 |
| --- | --- | --- | --- |
| [Foveated Compression](https://arxiv.org/pdf/2610.07729v2) | full-resolution编码后，LLM前混合粗细token | 训练小selector选择九区域之一 | 仍付全图encoder；merger蒸馏、selector穷举监督；未报墙钟 |
| [TransPrune](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_TransPrune_Token_Transition_Pruning_for_Efficient_Large_Vision-Language_Model_CVPR_2026_paper.pdf) | LLM中7/9/12层渐进剪 | TTV幅度/方向累积+指令attention | 浅层全长成本已付，final24不等全程24 |
| [ZOO-Prune](https://openaccess.thecvf.com/content/CVPR2026/papers/Kim_ZOO-Prune_Training-Free_Token_Pruning_via_Zeroth-Order_Gradient_Estimation_in_Vision-Language_CVPR_2026_paper.pdf) | projector后、LLM前选子集 | projector局部随机扰动响应×多样性 | m64双向projector评估，NeXT额外rank128因式化 |
| [IF-Prune](https://openaccess.thecvf.com/content/CVPR2026/papers/Sun_IF-Prune_Information-Flow_Guided_Token_Pruning_for_Efficient_Vision-Language_Models_CVPR_2026_paper.pdf) | 小VLM一次prefill指导大VLM输入 | learned posterior-to-prior KL | guide一epochLoRA、同架构约束和双模型推理 |
| [Visual-Skip · Attention](https://arxiv.org/pdf/2606.08511v1) | 部分层跳视觉query attention | 每任务20例、单层输出分布KL | 全部visual K/V与FFN仍保留；校准完整/干预计算 |
| [Stateful Hybrid](https://arxiv.org/pdf/2603.00198v2) | hybrid深层渐进缩序列 | 去位置decay的SSM内容对齐 | 12B hybrid/8B Transformer、训练/最大帧差异 |
| [SemGeo](https://arxiv.org/pdf/2611.22577v1) | 输出每实例坐标的串行解码 | 粗网格token+小几何decoder | visual输入不删；多阶段LM/decoder训练与不同框数 |

### 局部保真并不自动胜过全图降采样

Foveated以完全相同K1动作空间比较learned69.61、random67.98、fixed68.48，说明选择器有可测收益。但全图matched resize70.99更高，且实测token19.82%略少于混合20.99%。oracle82.73甚至超过full78.85，却使用测试任务评分选九区域，不能上线。这个oracle说明动作空间有潜力，不能替代可计算的选择器。78.5%样本九区域全tie；winner-set让随机命中率约40.65%，也不应以1/9制造过大提升。[Foveated Compression · 表1/§4](https://arxiv.org/pdf/2610.07729v2)。

同工作去掉问题embedding为69.80、完整69.77，当前区间未支持问题条件有额外帮助。失败预测probe又显示，生成第一token后的entropy比prefill-free信号更强；但“何时会失败”与“九区域选哪一个最好”不同，后者还不能免费读取已付LM计算的信号。uniform压缩与iso-resize的差异不显著，只能说未检出差异，不能宣称完成等效性证明。该负结果使query-aware selection、压缩器fidelity和信息获取成本成为三个独立变量。[Foveated Compression · 表2—3/§5](https://arxiv.org/pdf/2610.07729v2)。

### 新的重要性代理需要在其层级解释

TransPrune的变化幅度、ZOO-Prune的projector响应与IF-Prune的KL各有可检验定义，但不直接等于答案的因果必要信息。ZOO与visionencoder排序相关.55/.49仅为中等关联；其小扰动命题也针对局部投影，不是下游正确性界。IF的KL受learned prior和重构训练决定，sigmoid只限制mean相对输入的偏移，不能独立封住variance与完整KL。TransPrune单TTV在TextVQA58.2→50.9则表明新信号仍需指令补充。[TransPrune · §3/表7](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_TransPrune_Token_Transition_Pruning_for_Efficient_Large_Vision-Language_Model_CVPR_2026_paper.pdf)；[ZOO-Prune · §3/图2](https://openaccess.thecvf.com/content/CVPR2026/papers/Kim_ZOO-Prune_Training-Free_Token_Pruning_via_Zeroth-Order_Gradient_Estimation_in_Vision-Language_CVPR_2026_paper.pdf)；[IF-Prune · §3](https://openaccess.thecvf.com/content/CVPR2026/papers/Sun_IF-Prune_Information-Flow_Guided_Token_Pruning_for_Efficient_Vision-Language_Models_CVPR_2026_paper.pdf)。

Visual-Skip保全部视觉token，只少某些query的attention混合。LLaVA平均相对100.31%同时MME和SQA略降；Qwen平均94.16%、GQA60.5→51.3。其KL来自单层干预，按最低分叠加多个跳层并没有联合误差保证；20-shot路由也按任务校准。它与压短输出CoT的V-Skip是两篇不同论文，不合并身份或实验。[Visual-Skip · Attention · §3—4.5/表1—5](https://arxiv.org/pdf/2606.08511v1)。

### 循环state与几何decoder改变了何谓“保留”

Stateful Hybrid去掉SSM递推的时间衰减再排序，避免早期token仅因距离变低分；全递推score在部分模式比基线低8.09pp，去decay仍可低0.50。循环状态能承载部分被删token信息，是结构上的压缩路径，不是所有未来问题无损的证明。SemGeo则保全部视觉特征，减少四坐标逐一输出，在生成中复用语言/视觉hidden并行解码；其vLLM239.81→29.76token与1532.4→223.6ms包含训练与架构重构，不能当同模型直接删输出词的收益。[Stateful Hybrid · §3/表1/4](https://arxiv.org/pdf/2603.00198v2)；[SemGeo · §III/表IV—V](https://arxiv.org/pdf/2611.22577v1)。

## 多模态强简单基线与长输出检验

SOC把时间均匀覆盖、encoder saliency和少量特征多样性组合，再用中层问题attention精炼；实现额外Triton评分kernel和vLLM分层cache管理。它的价值在于让简单选择成为同预算强对照，并直接核对“FLOPs近似相同，墙钟却更慢”的情况：LVOmni3B OmniPrune1.785秒比Full1.263秒慢，SOC1.005秒较快。局部评分kernel5—10×并没有变成完整pipeline同幅加速。[SOC · §3/表9/11—12](https://arxiv.org/pdf/2611.39519v1)。

主QA最多8token输出，适合暴露prefill，但不能替代长生成。LongVALE35%的embedding+select+prefill1.55→1.10秒与完整12.284→9.997秒不同；同时输出287.4→237.6token，E2E差也受更短回答影响。LongShOT35%会话latency4.95→2.98秒，rubric却33.2→28.2，且每turn输入reference-answer history。它不是在自生成错误历史不断累积下验证长期可靠性。[SOC · 表10/附录E表19](https://arxiv.org/pdf/2611.39519v1)。

视觉表示用于文本RAG时，OpticalRAG的100patch/page和16prefix又是不同阶段；query编码、图像encoder和检索仍存在。Z-tokens的离散码则仍需要LM自回归压缩与解码。两者均把压缩转移到一种更适合后端处理的表示，但是否省总资源必须算上表示形成与读取的成本，不能只比较送入最终reader的prefix长度。[OpticalRAG · §4/表10](https://arxiv.org/pdf/2611.13675v2)；[Z-tokens · §3/表12](https://arxiv.org/pdf/2603.25340v2)。

## 选择信号的层深、离线标签与结构假设

| 工作 | 实际选择对象 | 信号与额外计算 | 可支持的结论 | 不可替代的限制 |
| --- | --- | --- | --- | --- |
| Information Horizon | 浅层选择+深层随机 | 离线gold首token概率干预，线上无需gold | 深层精细selector在所测条件收益变小 | singleton接近0不保证联合信息为0 |
| HAWK | 入口visual token | benchmark head消融权重+在线text点积 | 比等头权重更有效的所测配置 | 免参数训练仍依赖离线标签/模型profile |
| Geo3DPruner | 跨视角voxel内与voxel间 | 额外VGGT1B、相机/深度/全局attention | 几何增强模型上更好保室内结构 | 未给完整pipeline时间，baseline也带几何encoder |
| DUET-VLM | encoder小簇+LLM分层序列 | vision attention、局部邻域、text选择 | 两阶段可组合，训/免训均有结果 | C+S并非各点最佳；训练表有口径不符 |
| Unified ST Compression | 全视频主池/回收池与内部合并 | 相似度、DPC-KNN和问题attention | 超低预算质量前沿及分阶段时延 | TTFT收益远小于prefill最大倍数 |
| ForestPrune | 跨帧候选森林节点 | 二次邻接/距离、树角色规则 | 全帧联合启发式与高压缩经验收益 | 没有输出distortion的全局最优证明 |

来源：[Information Horizon · 正文方法与主要实验](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_When_Token_Pruning_is_Worse_than_Random_Understanding_Visual_Token_CVPR_2026_paper.pdf)；[HAWK · 正文方法与主要实验](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhu_HAWK_Head_Importance-Aware_Visual_Token_Pruning_in_Multimodal_Models_CVPR_2026_paper.pdf)；[Geo3DPruner · 正文方法与主要实验](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Geometry-Guided_3D_Visual_Token_Pruning_for_Video-Language_Models_CVPR_2026_paper.pdf)；[DUET-VLM · 正文方法与主要实验](https://openaccess.thecvf.com/content/CVPR2026/papers/Singh_DUET-VLM_Dual_stage_Unified_Efficient_Token_reduction_for_VLM_Training_CVPR_2026_paper.pdf)；[Unified ST Compression · 正文方法与主要实验](https://openaccess.thecvf.com/content/CVPR2026/papers/Du_Unified_Spatiotemporal_Token_Compression_for_Video-LLMs_at_Ultra-Low_Retention_CVPR_2026_paper.pdf)；[ForestPrune · 正文方法与主要实验](https://openaccess.thecvf.com/content/CVPR2026F/papers/Ju_ForestPrune_High-ratio_Visual_Token_Compression_for_Video_Multimodal_Large_Language_CVPRF_2026_paper.pdf)。ForestPrune的官方来源为CVPR Findings，其他五篇为CVPR主会，分别记录。

### 文本hidden已经看过图时，“不再需要visual token”如何解读

Information Horizon的干预先运行完整浅层，再保留目标visual或删光visual进入余层；此时文本hidden已可携带图像内容。因此，深层visual增量小并不是整个模型不使用视觉。每token相对空集的首个gold答案概率差，也不衡量token之间的联合互补性。全删不损的主张另外有任务/层深实验支持，但OCR与更强骨干的horizon更深，不能统一固定某层全部删除。[Information Horizon · §3—4/图4—9](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_When_Token_Pruning_is_Worse_than_Random_Understanding_Visual_Token_CVPR_2026_paper.pdf)。

HAWK的静态head分数来自benchmark消融，不是纯query无标签估计；主文未拆明校准/主测样本独立性与完整profile费用。它的MME E2E20m15s→15m04s约1.34×，同时KV668→148MB但整卡16.9→15.7GB，说明缓存与整机显存分母不同。视频统一8帧，也不能直接当长视频大量帧验证。[HAWK · 式3/表4—5](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhu_HAWK_Head_Importance-Aware_Visual_Token_Pruning_in_Multimodal_Models_CVPR_2026_paper.pdf)。

### 结构覆盖有价值，结构最优需要单独证据

Geo3DPruner借VGGT几何与voxel解决同一物体多视角冗余；比较Full、FastV、VisPruner也使用几何增强模型。室内五集均来自ScanNet，五任务不等五独立域。§4.5的效率轴实际是token删减率，没有VGGT、全局attention与整个流水线时间；因此只支持token预算下质量更好，尚不支持真实墙钟更快。[Geo3DPruner · §3—4/表1—5](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Geometry-Guided_3D_Visual_Token_Pruning_for_Video-Language_Models_CVPR_2026_paper.pdf)。

ForestPrune是候选筛选、语义/二维位置/时间连边、按树深删叶尾的启发式；其目标写为压后/原模型输出distortion，后续没有给求解该目标的严格最优性证明。“global”可以描述跨帧联合范围，不能自动升级“globally optimal”。Figure4的.55→.063秒按正文是prefill，不当完整生成加速；512帧同reader token的配置也额外支付encoder和建图。[ForestPrune · 式1/算法1/图4/表2](https://openaccess.thecvf.com/content/CVPR2026F/papers/Ju_ForestPrune_High-ratio_Visual_Token_Compression_for_Video_Multimodal_Large_Language_CVPRF_2026_paper.pdf)。

DUET的C+S设计在表3 192档98.3%低于C99.7%，表7也多处持平或更低；不能只按正文“最强”选择结论。表5 64token训练准确95.4%与表3训练97.2/97.6%不同，保留冲突，不把最快训练和最高准确率拼成一个点。[DUET-VLM · 表3/5/7](https://openaccess.thecvf.com/content/CVPR2026/papers/Singh_DUET-VLM_Dual_stage_Unified_Efficient_Token_reduction_for_VLM_Training_CVPR_2026_paper.pdf)。

Unified ST的22×是prefill701.2→31.3ms；TTFT1104.7→473.8ms仅2.33×，throughput27.6→35.7约1.29×。同一表不同方法质量对应的入口预算也不同，必须连同retention与raw质量读。它真实提供了阶段开销证据，但2%/1%时平均56.3→50.7，仍不能称完全无损。[Unified ST Compression · 表1/6](https://openaccess.thecvf.com/content/CVPR2026/papers/Du_Unified_Spatiotemporal_Token_Compression_for_Video-LLMs_at_Ultra-Low_Retention_CVPR_2026_paper.pdf)。

## 看图与思考的时间分工，需要专门训练

LaT以带gold的teacher/OCR rationale教模型声明looking或thinking，前者保视觉KV、后者暂移；同时压缩旧步，保最近一个互补模态步骤。它改变训练attention和推理缓存接口，不是任意MLLM无需适配的即插即用剪枝。数据7861例、生成12.33美元，训练四epoch；该费用不是整个项目训练总额。[LaT · §3/附录B](https://aclanthology.org/2026.findings-acl.1241.pdf)。

单RTX3090上Instruct的SFT .76/2.93s→LaT .74/2.46s，Thinking .77/3.19s→.77/2.62s，是明确有界的实际收益。Ctx Len170K→66K是各forward上下文长度累计，非最大窗口或整卡显存；OOD MMMU355K→208K而时间5.33→5.11s，不能用长度同幅估速度。[LaT · 表1/4](https://aclanthology.org/2026.findings-acl.1241.pdf)。

保留context不足一半也不自动意味着attention FLOPs四分之一：已有KV下逐token decode的注意力访问随当步context近线性，prefill、特殊片段、重引入及其他MLP仍要计。thinking文本可能已含视觉信息，暂移图像KV不等从未看图；最近互补步保护同样不是全部细粒度证据保真定理。[LaT · §3.2/4.3.1/图4](https://aclanthology.org/2026.findings-acl.1241.pdf)。
