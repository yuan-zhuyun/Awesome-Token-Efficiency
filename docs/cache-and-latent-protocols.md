# 跨代理、检索与视频缓存的配对协议

## 比较设计

RelayCaching搬移已解码的代理缓存，ConvX从离线检索向量重建读取器槽位，双潜在记忆另有训练与触发成本。对照需固定骨干、任务、检索证据和通信，分别计KV位置、表示字节与输出token，不能把三者视为同一压缩单位。

HERMES、DSCache与FlexMem针对历史更新/选择；VidLaDA在完整离线视频上执行双向扩散。流式因果可见范围、提问时机、视频FPS和读取器长度先对齐，再比较准确率、构建、TTFT及完整延迟。DSCache的所测质量收益伴随查询时延增加，FlexMem的快速索引收益随任务变化；MARS吞吐采用相同扩散骨干内对照。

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

## 数据与访问

这里是七个研究协议组；QA、视频、帧、上下文位置与字节分别计数。官方论文与作者入口提供协议来源。未核实的逐划分规模、数据版本、数据许可和访问条款留为未指明，源码许可不推作数据许可。
