# 预算、构建与复用：配对协议

完整费用按步骤分账：离线训练/构建、在线辅助推理、检索和传输、actor预填充与解码。相同平均质量或相同最终上下文长度不足以匹配全部预算，需给出任务/模型/预算工作点。

## 三组比较

ACON改变历史和观察的内容，Online Memory Budget Study改变可用步数与辅助模块。固定同一任务环境，分别测试上下文规则、步数扫描、全部actor和辅助token；同时保留Hard子组和超时。

AgentSpec和DART/SpecExtend以目标验证换取解码速度，ToolGate则改变工具执行轨迹。前者联报batch、索引及验证负担，后者联报首次skip终止规则、调用数、工具输出token和终局准确率，不能以同一个“少token”指标合并。

MemoryCard和StreamMeCo组织可复用证据，EAKV修改模型内部KV。固定视频、语音访问与回答器后，分离事件/转写贡献、文字节点删除、检索分配及层头缓存；扩帧实验另列，不把检索倍数当完整时延。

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

## 元数据与访问条件

上述是8个研究协议组，不是8个独立数据集。QA样本、Web任务、工具、程序、视频、帧、文字节点、KV位置和字节分别计数。未提供的数据版本、逐划分规模、数据许可与访问条款保持未指明；论文/作者入口是协议来源，代码许可不推作数据许可。构建、辅助调用和小模型训练是否计入，逐工作点说明。
