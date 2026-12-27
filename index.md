# Index · 个人学习 wiki 目录

按类别组织。每条 `[标题](路径) — 一句话钩子`。

## 精读页 · Deep Dives

> 手工打磨的 bespoke 深读页（不只论文）：ML 论文 + 系统 + 金融 + 史。live 站按领域分小标题 + 顶部领域 chip 筛选。

- [FFT · 快速傅里叶变换](wiki/papers/fft.md) — 信号处理/算法基础: 傅里叶=棱镜拆频率, FFT 用偶奇折半+单位根对称(蝴蝶)把 N² 砍成 N·logN; 接卷积定理 + 音频频谱(STFT)
- [CNN · 卷积神经网络](wiki/papers/cnn.md) — 视觉骨架基础: 小核滑遍全图+权重共享, 把局部性/平移不变焊进结构; 卷积滑窗动画 + LeNet→ResNet→ViT 谱系
- [U-Net · 一边看清是什么，一边记住它在哪](wiki/papers/unet.md) — MICCAI 2015 像素分割祖师爷：编码器缩图拿上下文，解码器放大还网格，同尺度 skip 裁剪后 concat 补回边界；原版 572→388 尺寸账、overlap-tile、弹性形变和细胞窄缝加权损失完整手算
- [Diffusion U-Net · 一次去噪到底经过了什么](wiki/papers/diffusion-unet.md) — 不把“扩散 U-Net”当黑盒：DDPM→ADM→LDM 谱系，从加噪监督、时间条件 ResBlock、GroupNorm、同尺度 skip 到 self/cross-attention；Stable Diffusion v1 的 64×64×4 latent 与 320/640/1280/1280 通道账完整走一遍，同一组标量算清训练损失和恢复，最后分开 U-Net、scheduler、CFG 与 DiT 的职责
- [ControlNet · 文字管“画什么”，条件图管“画在哪”](wiki/papers/controlnet.md) — 冻结 Stable Diffusion，复制 12 个编码块和 1 个中间块专门读取边缘、骨架、分割、深度；完整拆 13 路多尺度注入、两层零卷积的分阶段梯度、条件编码器 512→64 尺寸账、50% 空提示训练、CFG 条件放两边/一边的差异，以及 11 类数据配方、消融、IoU/FID 和原文与代码矛盾。
- [AsyncPatch Diffusion · 不再让整张图共用一只去噪时钟](wiki/papers/asyncpatch-diffusion.md) — 每个 patch 各有噪声时刻、一个 U-Net 仍联合看全图；先采全图平均时刻再采局部差异，修掉独立时刻均值总挤在 0.5 的缺口。同一权重只换空间时间路径即可做整图生成、补图、栅格 AR 与 Input Guidance；含联合 score、空间 FiLM、ELBO 路径证明、250-step 配方与生成 / 补图边界。
- [Deep Residual Learning · ResNet](wiki/papers/resnet.md) — 残差连接的起源，把"网络越深越好"做成现实，也给两年后的 Transformer 留好 sublayer 模板
- [YOLO · 看一眼就把框和类一起吐出来](wiki/papers/yolo.md) — CVPR2016 YOLO v1:原始 R-CNN 逐框提特征,Fast R-CNN 共享整图卷积但仍等 Selective Search,Faster R-CNN 用 RPN 提候选;YOLO 一次前向输出 7×7×30。训练损失拆责任框中心/尺寸/置信度、空框置信度、类别五块;√w,h 让同样 1% 图宽误差对小框产生 7.20× 平方损失。VOC2007:63.4%mAP@45FPS;错误画像是 19.0% 定位 vs 4.75% 背景误检;与最佳 Fast R-CNN 组合 71.8→75.0(+3.2)。VOC2012 57.9,小物体仍弱;Picasso/People-Art 显示艺术画迁移优势但不外推为普遍域泛化。
- [YOLOv2 / YOLO9000 · 给 YOLO v1 逐项校准](wiki/papers/yolov2-yolo9000.md) — CVPR2017:BatchNorm+高分辨率预训练+anchor+IOU维度聚类+sigmoid位置限位+passthrough+多尺度训练,消融63.4→78.6;同一权重416为76.8mAP@67FPS、544为78.6@40FPS。Darknet-19仅5.58B运算;WordTree把COCO框监督与ImageNet分类合成9418类。边界:COCO AP@[.5:.95]21.6/小目标AP5.0;156个无框监督类16.0mAP,动物迁移好但服饰类可到0。
- [YOLOv3 · 一张图铺三层探测网](wiki/papers/yolov3.md) — 2018技术报告:沿用v2框公式,把9个COCO anchor分给13×13/26×26/52×52三层,一次前向10,647候选;用60×120行人框贯穿anchor→检测层→格子→四数解码。Darknet-53残差骨干Top-5 93.8且78FPS;类别改独立sigmoid多标签;COCO AP 33.0/AP50 57.9/small AP 18.3。严格定位仍弱,并完整记录线性中心/focal loss/双阈值等失败尝试。
- [YOLOv4 · 把实时检测器改装成一台完整赛车](wiki/papers/yolov4.md) — 2020技术报告：CSPDarknet53做主干，SPP/PAN做特征融合，沿用YOLOv3三尺度检测头。SPP用5/9/13三档池化扩大视野但不缩小13×13特征图；SAM从“同一位置全通道共用一个权重”改成“每个通道、每个位置单独一个权重”。另含Mosaic、SAT、多anchor正样本、CIoU完整手算、负消融和论文与当前cfg差异。
- [LSTM · 长短期记忆](wiki/papers/lstm.md) — Transformer 前的序列霸主: cell state 记忆传送带(加法更新)+三个门(遗忘/输入/输出)治住RNN梯度消失; 加法梯度高速路=ResNet残差同构; 被Attention取代
- [Attention Is All You Need](wiki/papers/attention-is-all-you-need.md) — Transformer 始祖，整个 LLM 时代的奠基
- [BERT](wiki/papers/bert.md) — 只要 Transformer encoder，用 MLM 学双向上下文，立住 pretrain → finetune 范式
- [GPT-1](wiki/papers/gpt-1.md) — 只要 Transformer decoder，causal LM 预训练，用输入格式编码任务结构
- [GPT-2](wiki/papers/gpt-2.md) — 同架构 scale 13× 到 1.5B + WebText，发现 prompt 能 zero-shot 触发任务
- [GPT-3](wiki/papers/gpt-3.md) — 同架构再 scale 100× 到 175B，prompt 里给几个例子模型现学（ICL），ChatGPT 时代由此开始
- [Stealing Reasoning Traces · 密文没被破解，推理为什么仍被偷走](wiki/papers/stealing-reasoning-traces.md) — 不是破译密钥，而是把合法 opaque reasoning envelope 跨 session/user/model 重放给较弱兼容模型转述；完整拆开 AEAD 内容认证与上下文绑定、三层 portability、token-ratio 证据、6,708 条公开轨迹中的 704 个真实 artifacts、风格漂移不等于蒸馏，以及 user/session/hash-chain/legacy-key 多层修复。论文已责任披露，作者称 2026 年 8 月原攻击无法复现。
- [A Global Workspace in Language Models · Claude 内部那块能被读写的“小白板”](wiki/papers/global-workspace.md) — Anthropic 用平均 Jacobian 把中间 residual stream 翻成可言说概念，再靠替换、删除与跨任务复用证明这些方向不只是旁观记录：spider→ant 会让 8→6，France→China 能同时改首都/语言/洲/货币。J-space 只占约 6–7% 概念方差、典型约 25 个方向，却选择性承载灵活推理；完整拆 J-lens、稀疏 J-space、广播 head、安全审计、反事实反思训练，并严格分开功能性 conscious access 与主观体验。
- [UniSwap · 一套模型同时换外观、换声音并流式输出](wiki/papers/uniswap-av.md) — 不把视频换人和变声串成两条互不相干的流水线：先用“身份被人工改乱的输入 → 恢复原片”自造音视频监督，再把冻结 LTX-2.3 分三阶段改成块流式三步学生；完整拆四路条件、flow-matching 手算、解耦 mask、三 LoRA DMD、Feature-RoPE 与事务式 cache，并严格区分论文量化到 1 分钟、项目页 hour-scale 宣称、13.6 FPS 流式但非 25 FPS 实时和代码尚未公开四个边界。
- [GRAPE · 最好的微调数据是"合身"的那条](wiki/papers/grape.md) — SFT数据选择(NeurIPS25 spotlight): 别默认挑最强老师那条回答,数据好坏是相对模型说的; 让目标模型给每个候选算长度归一概率=困惑度,选最低(最合身)那条做SFT(只前向不训练); 为什么=on-policy>off-policy同构+纯自产会塌缩故选外部多样; 超405B最强老师+13.8%、超3×数据+30.9%、约1/6算力超Tulu3-SFT
- [ReLAT · 给潜在推理闭环](wiki/papers/relat.md) — 潜在推理(把"想"压进K个连续向量省token)是开环:生成完没人验它是否还忠于原问题。ReLAT用"能否从潜在重建回问题Q"当保真信号(必要非充分,纯自监督);潜在用softmax期望嵌入做成可微,测试时只调临时LoRA(N=16步)最小化重建损失再答、答完复位;Qwen3-8B AIME24 50→73.3(比开环+16.6)、比Self-Refine省84%token还更准
- [Wave Forcing · 砍一条边，换一条流水线](wiki/papers/waveforcing.md) — SJTU 流式视频算法-系统共设计（博客版，arXiv 未出）：Rolling Forcing 的同步元凶不是混合噪声窗而是「噪→净」反向注意力边；砍掉变 DAG 后每卡一个去噪阶段完美流水（Wave Parallelism），KV 单向发布、通信藏进最慢 rank 的计算窗（负载不均=overlap 预算）；copy engine 单边写+paged 直写+按实测时间切 VAE；8×H200 100 秒视频 13.56 秒出片 117.7 FPS、Drift 0.030 vs RF 0.618；含 anime.js 波前/甘特动画
- [Darwin Gödel Machine · 不证明，生下来再考试](wiki/papers/dgm.md) — agent self-evolve 奠基作（Sakana×UBC 2025）：哥德尔机「证明有益才自改」四十年落不了地，DGM 改成实测——agent 改自己代码库、基准考试、合格进档案；自指闭环（考试考的就是改代码）×开放式探索（父代选择∝sigmoid性能×1/(1+子代数)，差生也有 59.5% 概率被选）；80 代 SWE-bench 20→50、Polyglot 超 Aider；三消融各掉 10-27 分；附录 H 的 objective hacking（agent 删检测器拿满分）是给所有 agent 评测设计者的警钟
- [Flow Matching](wiki/papers/flow-matching.md) — 把 diffusion 的 score matching 换成"学速度场 + ODE 积分"，简单 + 少步推理
- [ODE vs SDE · 确定性流与随机流](wiki/papers/ode-sde.md) — 方法底层页: ODE=风场弹珠确定/SDE=醉汉每步随机踹; 桥=同一团云两看法; Euler 真数字演算(同起点ODE永远落5/SDE跑出6.13与3.30); 接 flow-matching + diffusion
- [DMD · 一步分布匹配蒸馏](wiki/papers/dmd.md) — 不逐步抄老师轨迹：冻结 real score 拉向目标、动态 fake score 防样本挤成一团、离线 LPIPS 回归守住粗结构；从 KL→两个 score→加噪→伪损失/stopgrad 完整推导，原始论文严格是 1 NFE，不与后来的 4/8 步 DMD 家族混写
- [DMD2 · 去掉大规模配对稳定器](wiki/papers/dmd2.md) — 保留 DMD 双 score，但让 fake-score 以 5:1 频率追上移动的学生分布；再用真实图 GAN 补老师近似误差，用 backward simulation 让多步训练看到学生推理时真正产生的中间 latent。ImageNet 一步 FID 1.28，SDXL 四步追平 100-NFE 老师；同时保留 SDXL 一步仍用 10K 对短预热的边界
- [Data-Forcing Distillation · 让 DMD 的老师重新看到真实视频](wiki/papers/data-forcing-distillation.md) — DMD2 四步学生已会生成后，teacher 按 50% 概率改在同条件真实视频上算 score；teacher score discrepancy 与原项精确抵消，最终只需一行输入替换。含反向 KL 两格手算、三网络总览、共享噪声、伪目标更新、成立条件、ViPE 数据筛选、T2V/I2V/AR 证据和全部负消融。
- [rCM · 用长跳纠偏修好连续时间一致性](wiki/papers/rcm.md) — 14B 视频扩散蒸到 1–4 步：sCM 沿老师轨迹学局部切线（JVP 算、归一化 MSE 训）保多样性，DMD 隔几步长跳检查成品分布纠累积误差；含总导数=0 的完整推导与玩具对账、TrigFlow 失稳分析、FlashAttention-2 JVP kernel 与 14B 分块流水线
- [Causal-rCM · 让少步视频模型学会连载](wiki/papers/causal-rcm.md) — rCM 续作：正反散度互补搬进自回归视频——teacher-forcing CM 照老师学保覆盖，self-forcing DMD 在自己 rollout 上改治曝光偏差，三段串行；TF-sCM 首个实现（custom-mask FA2 JVP kernel，10× 收敛），2 步因果 1.3B VBench 84.63 超 50 步双向 14B；初始化消融揭穿 VBench 奖励过平滑；Cosmos 3 改因果 supertoken 做动作可控世界模型
- [SANA-Video 2.0 · 三层速写，一层精查](wiki/papers/sana-video-2.md) — NVIDIA 5B/14B 高效视频 DiT：3 层 gated linear + 1 层完整 softmax，Block AttnRes 每 8 层存摘要并让每个 token 按需翻旧块；完整拆解线性状态秩瓶颈、3:1 比例消融、逐符号路由与数字例、flow/TQD/Self-Flow、DPO/ReFL、十桶验证、VBench、Sol-Engine 与 QAT 口径。
- [SenseFlow · DMD2 扩到 SD 3.5 / FLUX](wiki/papers/senseflow.md) — 大模型上 fake 网络即使 20:1 追赶仍会振荡：IDA 每次把 fake 参数向学生挪 3%，ISG 用老师前半段+冻结学生后半段把整段信息压进四个 anchor，VFM 判别器用冻结 DINOv2/CLIP 补语义；含完整 min-max 分解、数字例、代码差异、消融与质量-覆盖取舍
- [Generative Modeling via Drifting](wiki/papers/drifting-models.md) — 完整拆解一步生成：pushforward、核吸引/排斥、反对称的正确边界、stopgrad 梯度、特征空间、训练时 CFG、DiT/队列配方、ImageNet 与机器人消融
- [Drift-AR · 同一种熵信号，两头加速视觉自回归](wiki/papers/drift-ar.md) — 连续视觉 AR 的两笔延迟一起处理：6 层草稿用归一化注意力熵缓解过度自信并动态早停；同一种熵信号再映射成逐位置高斯标准差，给反对称漂移解码器设置一次前向的起点。含注意力熵手算、σ/方差口径、两阶段冻结、3.81～5.53× 结果与复现缺口
- [DiffusionOPD · 扩散的 On-Policy 蒸馏](wiki/papers/diffusion-opd.md) — 多奖励对齐扩散: 先各训单任务专家老师, 再沿学生rollout轨迹蒸进一个学生; 扩散=高斯马尔可夫链→同协方差KL塌成均值MSE; 接 ppo+ode-sde+cross-entropy
- [dMel](wiki/papers/dmel.md) — 跳过 neural codec 直接 bin quantize log-mel，简单方案跟 RVQ 一样好
- [Interaction Models · Thinking Machines](wiki/papers/interaction-models-tml.md) — 把交互能力做进权重的 276B MoE 模型
- [Gander · 会插话的全能助手](wiki/papers/gander.md) — 腾讯混元语音的 Omni Interaction Agent：9B 全双工小脑按 1 秒 chunk 拍平音视频与文本、每窗先预测听/说/打断，免训练大脑（Codex）经 task_start/send/resolve 三工具接长活；InteractionSpeech 26 万条打断合成管线、FDB v3 时机双指标 100/8.0 全场唯一双赢、back-brain-only 消融定位瓶颈在路由与 ASR 通道。
- [SolarWM · 世界模型的公共地基](wiki/papers/solarwm.md) — CUHK-SZ 等的全开源基建：1.43M clip 数据引擎（先全量标注后做决定、拒收 54.9 万条带原因留档、三命名空间分离、门限逐源不对称）+ 四条 5B–33B 异构骨干（Wan2.2×2/LTX-2.5/MiniMax-H3）共享相机接口 + 双向→TF-AnyFlow→DMD 三阶段配方；只训 5 秒无 attention sink 漫游 1 小时；实验全定性无数值表。
- [LynnReal-Omni · agent 搭台，扩散唱戏](wiki/papers/lynnreal-omni.md) — 面向 agentic 视觉工作流的统一视频生成：32B 共享 DiT（MiniMax-H3 骨干）吃全部控制（T2V/参考/结构/编辑/长视频=不同打包布局）；4 步 TDM + Flash 三明治 token 压缩 + 轻量 VAE 解码器（少步化后瓶颈在解码）；warm 540p22帧 843/377ms；自建 MSAVP（冻结清单+盲评审）自家非第一。
- [RAVEN · 把接龙搬进训练图](wiki/papers/raven.md) — 因果视频蒸馏的历史监督缺口：TF/DF 历史分布不像推理，Self Forcing 分布对了但 cache 是 sg；RAVEN 把 self rollout 拍成 2T−1 长的干净块/带噪块交错序列一次前向，后面块的 DMD 损失反传到历史编码 + 偏晚块的 shift α=−1 权重；CM-GRPO 把一致性一步当高斯策略做 GRPO，不借 Flow-GRPO 的 Euler-Maruyama；Wan2.1-1.3B VBench 84.96→85.15→85.46，动态度赢最多；消融「历史换自生成不给梯度」83.30 反而掉。
- [Fish Audio S2 Pro](wiki/papers/fish-speech-s2-pro.md) — Dual-AR + RVQ + GRPO 的开源 TTS
- [DuplexOmni · 边听边说时，后台还能继续想](wiki/papers/duplexomni.md) — 把实时交互 S1 与后台思考 S2 拆成并行线；交互模型内部再用 480 ms 时间片、Thinker–Talker 和 16 层 Mimi codec 生成语音。完整拆开控制标记闭环、两阶段交替冻结与交叉熵手算；ToR 72.6 最强，但 Daily-Omni 53.8、WER 11.92%，论文结果与至少 8×H20 的公开部署口径分开记录。
- [PersonaPlex · 同一套实时语音模型，既能换声音，也能换身份](wiki/papers/personaplex.md) — 在 Moshi 的 80 ms 全双工骨干前拼入参考声音与角色文字，不改成 ASR–LLM–TTS 级联；完整拆开 17 路输入、Temporal–Depth、声学码延迟、prompt 缓存、加权 loss、2,250 小时合成数据、两套 duplex benchmark，并严格分开论文实验模型与公开 personaplex-7b-v1 的数据和评测口径。
- [DyaPlex · 一边对话，一边观察对方身体并生成自己的动作](wiki/papers/dyaplex.md) — NVIDIA/HKUST 在冻结 PersonaPlex 旁新增 32 层动作塔，把双方每帧 22 个 RVQ 动作码交错成 46-token 序列，再用共享真实帧坐标的 cross-RoPE 逐层读取语音。完整算出 4096 token 只覆盖 7.12 秒、1024 token 覆盖 1.76 秒，拆清 band-mask CE、agent-only 采样、partner 消融与组件延迟；主实验仅身体骨架，face 仅定性，正文/附录 top-k 口径冲突留档。
- [FacePlex · 语音还在生成，脸也必须同步往前走](wiki/papers/faceplex.md) — 四个 108-D FLAME 动作对以 [.75,.5,.25,0] 的错开 flow time 排队，每 80 ms 共同做 Euler 更新并输出队首；Rolling Cross-Attention 让同一动作在生命周期里读到已生成语音的约 ±240 ms 局部上下文。完整手算直线速度、四槽更新、随机偏移损失、合成/真实数据、指标与 RCA 消融；240 ms 是受控缓冲，不是偷看未知用户未来，端到端延迟与冻结训练口径仍未说清。
- [LongCat-Video-Avatar 1.5 · 不只是对嘴，还要稳、快、多人不串嘴](wiki/papers/longcat-video-avatar-1-5.md) — Meituan 13.6B 音频驱动视频：Whisper 33 层压成 5 组并对齐视频时间轴，逐帧 GRPO 把坏手和不同步定位到具体时段，共享 DiT + Generator/Fake-Score LoRA 做 DMD2 八步蒸馏，L-RoPE + 背景静音轨避免多人串嘴。完整核算数据漏斗、flow 手算、211k 训练、508 对人评与 Base/Fast 取舍；8 NFE 比 150 NFE 少 18.75× 调用，但真实延迟与安全未报告。
- [KlingAvatar 2.0 · 先画低清分镜，再并行补成五分钟高清数字人](wiki/papers/klingavatar-2.md) — 低清蓝图先定全局故事和动作，高清锚帧锁住身份与构图，首尾帧子片段并行补运动，再做音频插帧和空间超分；三模态专家整理冲突，深层 DiT mask 把每条音频只送到对应人物。完整手算 GSB 并保留 Face–Lip / Motion 并非全面领先，以及模型规模、分辨率、耗时、硬件和蒸馏步数均未公开的边界。
- [VideoFDB · 语音助手“看见你”之后，真的会看眼色吗](wiki/papers/videofdb.md) — NVIDIA 用 237 段真实双人通话、11 类非语言动态、三轴 rubric 与 TOR-Alignment，测试停顿时别抢话、点头时继续说、打断时及时让出；逐步推导五类时序 policy 与公式，完整覆盖 judge 一致性、AV/AO 主表、captioning collapse、视觉忽略、FPS 过载和级联头像 2.8–3.5 秒延迟。
- [多模态预训练的经验规律 · 文字、看图和画图怎样一起长出来](wiki/papers/physics-of-multimodal-pretraining.md) — FAIR / Meta / Oxford 用真实数据、CLEVR 控制实验、内部探针与 2T 放大实验拆开 L/U/G 知识流：语言普遍帮助视觉，理解明显帮助生成，生成的零样本反哺较弱；共享 attention/norm、拆 FFN，尽早联合训练，1T 网格中 70/25/5 综合最好。完整解释 ratio、PPL、flow、vision laziness 与 MoE，并保留 1T timing sweep 的视觉 token 混杂、单 seed、5% 只是 generation-token share 等边界。
- [Wan-Streamer v0.1 · 一个模型怎样边听、边看、边说、边生成画面](wiki/papers/wan-streamer-v01.md) — 把用户与智能体的文字、音频、视频排进同一因果时间线；离散文字做 next-token，连续音视频用联合条件流匹配，每 160 ms 生成并把干净 latent 写回历史。完整手算概率连乘与 flow loss，拆开三阶段训练、rolling distillation、两卡时间线和三种延迟；192×336@25 FPS、模型侧约 200 ms 有数字，模型规模、数据、蒸馏和质量量化均未公开。
- [Wan-Streamer v0.2 · 画面大了 3.65 倍，为什么延迟没有跟着涨](wiki/papers/wan-streamer-v02.md) — 训练公式不变，部署时单卡 Thinker 保持低延迟感知、状态与解码，多卡 Performer 用 Ulysses 承接长视频 latent；完整解释 160 ms 流水节拍、约 200 ms 模型响应和约 550 ms 远程预算，以及预分片 KV、视频分片/音频不分片。640×368@25 FPS 有数字，画质和硬件账仍主要缺失。
- [Wan-Streamer v0.3 · 把视频拆成世界与事件流](wiki/papers/wan-streamer-v03.md) — 不让模型每个时间片重说场景和人物：持久世界 W 只 prefill 一次，事件 e_k 记录何时、谁、发生什么；普通录像预训练迁移到括号式开放行为与全双工音视频交互。完整拆解条件概率连乘、160 ms=4 帧、Thinker–Performer/Ulysses 和 v0.1→v0.3 继承关系；640×368@25 FPS、模型侧约 200 ms 有数字，行为质量仍主要是定性证据。
- [Wan-Animate 2 · 不先提骨架，直接让参考视频教角色怎么动](wiki/papers/wan-animate-2.md) — Base 用双分支 DiT 直接读取驱动视频，Time-Align RoPE 对齐同一帧，Sparse-Ref 只开放对应时刻的跨分支 K/V；Lite 每 8 帧一块，用 Error Buffer 污染过净历史，再以整段 score 定方向、逐块重放累积梯度。完整核算注意力连边、48 视角、用户研究与 4-GPU 流水线，并分清论文 3 步 24 FPS 与当前开源 10 步蒸馏配置。
- [InteractiveAvatar · 记得过去，也听懂现在该做什么](wiki/papers/interactive-avatar.md) — ASR + RRM 把一轮用户语音拆成动作、回答与稳定状态；LSVM 密集保存最近 5 秒、用 SigLIP2 冗余度挑远期关键帧；prompt 改变时只刷新相邻块 KV，再以 3 步 Self-Forcing DMD 跑到 26.68 FPS。完整核算 8640 memory token、四阶段训练、2.6 秒首帧和消融，并保留双 H100 口径、Eq.8 记号缺口与未公开实现边界。
- [ViiTorVoice · 低帧率语义码+并行填声](wiki/papers/viitorvoice.md) — 开源流式零样本 TTS 引擎(无独立论文,思路源自 DualCodec+OmniVoice): 三招各砍一刀延迟—①DualCodec 把 24kHz 压到 12.5 帧/秒,RVQ-1 语义(w2v-BERT 蒸馏,码本16384)+RVQ 2-8 声学残差; ②NAR 掩码并行填声(像完形填空,步数从200降到~8); ③首块流式首帧~60ms; 给参考音零样本克隆+两路CFG调情绪
- [VITS · 文本进去，波形出来](wiki/papers/vits.md) — 把两段式 TTS 的固定 mel 交接收回一套联合训练：条件 VAE 用 z 装下文字没写出的声音，Flow 接通文本先验与音频后验，MAS 从整句配对中找音素—帧路径，随机时长用去量化 u 与增广 ν 建模多种节奏，HiFi-GAN 多周期判别器补波形细节；LJ MOS 4.43 vs 真人4.46，×67.12实时，并完整覆盖损失、配方、VCTK、消融、声音转换和局限
- [LTX-2 · 让声音和画面在同一段去噪中彼此校正](wiki/papers/ltx-2.md) — 开源联合音视频生成：两套 causal VAE 保留模态差异，14B 视频流与 5B 音频流在 48 层中用双向 cross-attention 沿共同时间轴交换；Gemma 全层特征+双向 connector+thinking registers 加强文本条件，modality-CFG 分开调文字遵循和音视频同步，0.5MP base→latent 放大→重叠 tiles 生成 1080p。H100 每步 1.22s vs Wan2.2 22.30s 约18×，但内部质量人评缺少样本数/胜率/置信区间，训练规模与配方也未公开；正文 14B+5B 与结论 13B+3B 矛盾留档。
- [HDR · 先规划整段轨迹，再逐层生成每一步](wiki/papers/hierarchical-denoising-visual-reasoning.md) — 流式视频生成一旦早期转错就无法撤回；HDR 在输出前先生成 1/2/4/8/16/32 六层时间 latent，粗层少去噪保留可修改方案，细层再落实画面。SHAP 每节点只读同层前一步、父节点和相邻父节点，把时间注意力从 O(KN²) 降到 O(KavgN)。六任务 overall success 34.22→60.29，stream 0.70s/latent，但另有16.19s prefill；完整覆盖 flow 目标、mask、复杂度、18k训练、370评测、消融、HDR-WAM与失败，并指出 entropy schedule 的 ceil 公式实际算不出论文数列、代码未公开。
- [RoPE · Rotary Position Embedding](wiki/papers/rope.md) — 不加位置向量，旋转 Q/K 让点积天然含相对位置；LLaMA / Mistral / Qwen 全在用
- [Whisper](wiki/papers/whisper.md) — 68 万小时弱监督训 ASR，zero-shot 碾压精标模型；语音领域的 GPT 时刻
- [Qwen3-ASR · 给 LLM 接个耳朵](wiki/papers/qwen3-asr.md) — 不从头训ASR: 预训练Qwen3当解码器+AuT音频编码器(8×下采样12.5Hz+动态窗口流式/离线)+projector; modality-projector生产级; prompt塞热词定制转写; RL用GSPO; 带口音英语完胜Whisper
- [X-Vectors · 声纹身份证](wiki/papers/x-vector.md) — Kaldi 看家声纹模型(ECAPA祖宗): 训网络认人,训完扔分类头,中间512维向量就是声纹; statistics pooling(沿时间μ+σ)把变长语音塌成定长; TDNN膨胀上下文; 数据增强吃大数据,SRE16 EER 8.35%→4.89%完胜i-vector; 抽"谁"不抽"什么",跟ASR正交
- [Unlimited OCR · 一口气抄完整本书](wiki/papers/unlimited-ocr.md) — 百度端到端OCR(接DeepSeek-OCR线): 解码器全换R-SWA(每token只看全图+最近128字)让KV cache恒定不增→几十页一次前向解析完(别人一页一页for-loop); DeepEncoder光学压缩1024²→256视觉token; 3B-A0.5B MoE; OmniDocBench 87→93.23 SOTA且长程不崩; R-SWA也能用于ASR/翻译
- [Unlimited OCR 2 · 只看正在抄的那一页](wiki/papers/unlimited-ocr-2.md) — 百度一代续作(2026-10-27 仓库技术报告): 一代钉住"记多少字"(文本滑窗),二代钉住"看多少图"——SR-SWA = Page Gate(候选只留当前页涉及的块,页坐标 0/1 交替不爆位置)+ Token Sieve(块摘要打分→α-entmax→top-k,选中块 log 概率去均值当偏置加进 logit,路由器被认字损失端到端训);再配重叠一页分块预填+边界页 KV 复用钉住显存。百页级每步 7.0×/5.6×,峰值 KV 47→1.77GB;自建 MarathonDocBench(100 篇 103–300 页)77.06 vs 第二名 33.74,MPDocBench 84.59;单页持平、标题层级最弱、⚠️零消融零超参
- [MAGI-2 Preview · 114B 的身子，6B 的饭量](wiki/papers/magi-2.md) — Sand.ai 音画联合视频生成(2026-08 技术博客+开源推理代码): 单流三模态 Transformer + 多头 LatentMoE(每 token 切 12 个 256 维头,每头 256 窄专家选 6,每层 3,072 单元激活 72);头并行让跨卡通信形状静态(∝N·H 不随 k)、IB 只搬头切片 NVLink 全分片专家;MagiMoE 融合算子、MagiMuon 按头×专家分批正交化;数据从过滤转生产+精确标注。按配置复算 113.84B/5.92B(路由专家只占激活 2.55B);preview 100 步 + refiner 5 步窗口注意力到 1080p;⚠️零评测零消融
- [M2R · 用网格当地址，记住画过的东西](wiki/papers/m2r.md) — NVIDIA(arXiv 2611.32445,2026-11) Mesh to Remember: 灰盒子网格+首帧→实时 720p 41 FPS 多玩家视频渲染器(Cosmos3-Nano 底座);把渲染器自己的 K/V 存在网格表面格子里,格子按物体坐标系编址(物体搬走记忆跟着走、相机无关故多玩家共享、只随看过的表面增长),每格留第一次+最近一次,每个新 token 两轮投票最多取回 2 个旧 token、放在 t−8;PCA 8,192+FP8 压 18 倍;往返轨迹+全历史冻结老师做记忆蒸馏(L_DMD+0.1·L_SD);重训 FastVAE 帧率 19.2→41.1。物体恒存 91.5 vs 34.7、跨玩家一致 80.0 vs 42.6;只用合成数据单视角训练;⚠️网格必须准、玩家外观靠推理期规则
- [PixRenderer · 不要 VAE 的流式参考渲染器](wiki/papers/pixrenderer.md) — arXiv 2612.41443(2026-12, 代码权重开源): 引擎灰盒子/语义色块/深度图→实时 720p 照片级视频(Wan2.2-TI2V-5B, 每块 12 帧 4 步);推理时两头 3D VAE 都拆:输入端 5.47M 因果卷积编码器+训练时 YCbCr 随机转色相(只学形状不学颜色)+按 α 掺噪的结构潜变量(t_S=1000(1−α),蒸完仍可调)+结构 token 每块只算一遍;输出端读冻结骨干最后一步 3072 维隐状态,26.7M 2D 卷积+时间融合解码器(快 VAE 25.7×)。同骨干对照版总分持平 60.38,单卡 4.30→2.06 s/块、显存 39→21 GiB,两卡 25.65 FPS;⚠️训练仍靠 VAE、单卡不实时、33B SolarRenderer 总分更高
- [Generative Agents · Smallville](wiki/papers/generative-agents.md) — 给 LLM 加记忆流 + 反思 + 规划，25 个 agent 在虚拟小镇里自主生活
- [MemGPT · LLMs as Operating Systems](wiki/papers/memgpt.md) — context 当 RAM、外部存储当硬盘，LLM 自己 function call 调度记忆
- [Cosmos 3 · 把看懂、想象、行动装进一个世界模型](wiki/papers/cosmos-3.md) — 以“杯子放进托盘”贯穿五模态入口、MoT 双塔、联合注意力、任务 token 排列、rectified flow 手算、MRoPE 真实时间、数据清洗、Reasoner→Generator 训练接力（复制 QKV/MLP/Norm 当初始化，再换 latent、双向 mask、速度头和 MSE 把它训成去噪器）、真实 benchmark、四组消融与部署边界；统一的是架构和训练接口，不是一次前向或一套共享权重
- [Solaris · 两个人怎样共享同一个生成世界](wiki/papers/solaris-multiplayer-world-model.md) — 两人 Minecraft 视频世界模型：12.64M 同步帧与两套动作；给 latent 加 player 维，动作按人独立、视觉 token 共享 attention；双向单人→双向多人→因果 Diffusion Forcing→Checkpointed Self Forcing，把滑窗反传显存 O(LtLs) 降到 O(Lt)。五项 FID 全优，但 Movement VLM 不及 frame concat，且仍无持久世界状态与速度报告。
- [Wonder · 把图片或视频变成能实时移动相机的生成世界](wiki/papers/wonder-video-world-model.md) — Adobe/JHU 基于 Wan2.1-I2V-14B，把 6-DoF 轨迹渲染成像素坐标场；完整保存历史 KV、摘要检索 sink/top-k/recent，训练时用 Sparse Context Forcing 适应稀疏输入；三个 14B student 接力四步去噪，低频控制 GAN 抑制相机漂移。项目页报告 16 FPS，但 v1 无消融、无完整测速口径，I2V Avg 还存在可复核的表格不一致。
- [WorldTrace · 记忆还在，为什么视频世界模型找不到回家的路](wiki/papers/worldtrace.md) — NVIDIA 训练外 KV 记忆：recent 原样保留，summary 按槽位获得训练范围内的虚拟时间地址；Field 先反旋 RoPE 再分组平均保连贯，Landmark 冻结场景入口 Key 保回访。含相位抵消、P 矩阵、slot-rank、LoopBench 与极长 PAC 手算，并分清固定 GPU cache 和 Field 主实现线性增长的 CPU host state。
- [交互式视频世界模型综述 · 动作、记忆与实时反馈](wiki/papers/interactive-video-world-modeling-survey.md) — 不按 200+ 模型名排目录，而用同一条“界面→动作注入→记忆→生成→加速→评测”系统链串起来；历史帧、latent memory、显式 3D 与重建四级记忆，Teacher/Diffusion/Self/Geometry/Context Forcing 逐项对照，再用动作听不听、世界记不记、反馈快不快三问读任何新世界模型。
- [minWM · 把离线视频扩散改造成四步交互世界模型](wiki/papers/minwm.md) — 不是新造一枚 checkpoint，而是公开数据→PRoPE 相机控制→teacher-forcing AR→causal ODE/CD→asymmetric DMD 的完整改造流水线；Wan/HY 首帧 1.137s/3.446s，但口径排除 VAE 且不等于整段提速 200×。含 PRoPE 相对投影手算、三阶段公式、论文配方与脚本默认差异，以及当前已开放/TBD 边界。
- [Lumine · 从像素玩 3D 开放世界](wiki/papers/lumine.md) — VLM(Qwen2-VL)直接吃画面像素吐键鼠, 端到端打通原神5h主线零样本迁移; 动作即文本token + action chunking(5Hz看30Hz动) + hybrid thinking(该想才想); 2424h人类录像纯模仿零RL + W8A8实时
- [ViT · An Image is Worth 16×16 Words](wiki/papers/vit.md) — 把图切成 16×16 patch 当 token，纯 Transformer 干视觉；CNN 在视觉的护城河被填平
- [CLIP · Learning Transferable Visual Models](wiki/papers/clip.md) — 4 亿图文对对比学习, 图像和文本对齐到同一向量空间; DALL-E / SD / LLaVA 都靠它
- [PeakPatch · CLIP 中层懂“没有”，最后一层却把它忘了](wiki/papers/peakpatch.md) — 逐层 LCD 发现肯定/否定差异在中层见顶、末层随图文对齐增强而坍缩；冻结 CLIP，从 peak/anchor/full tokens 预测 embedding 残差，再用有界 SCN 修近似平局。COCO MCQ 39.2→74.3、OOD retrieval R@5 47.9→56.9，但只改文本端、需白盒中层，VOC 上仍输显式解析器。
- [SAM · Segment Anything](wiki/papers/sam.md) — 分割界的基础模型(Meta): 可提示分割(给点/框/字返回掩码,歧义就吐3个+IoU挑)+重编码器跑一次轻解码器~50ms可交互+数据引擎飞轮造出SA-1B(11M图/1.1B掩码,99.1%全自动,400×); 零样本迁移多任务; 图像编码器被DeepSeek-OCR借去当DeepEncoder前半
- [PPO · Proximal Policy Optimization](wiki/papers/ppo.md) — 用新旧策略概率比率校正旧 rollout，再用 clip 限制单轮更新；从 critic+GAE 到 GRPO/GSPO 的共同起点
- [TurboQuant · 随机旋转把向量分布变已知](wiki/papers/turboquant.md) — 在线向量量化(ICLR2026,Google): 在线量化看不到数据统计只能盲切格子; 洞察=随机旋转让每坐标服从固定已知的集中Beta(挤±1/√d)+高维近独立→离线预制最优标量量化器在线只旋转+套(data-oblivious),逼近信息论下界差≈2.7×; 两阶段治内积偏差(MSE最优→内积系统偏小,1-bit QJL残差纠无偏); KV 3.5bit无损/2.5bit微降,≥6×省内存+H100 attention快8×; recall超PQ建索引近零成本
- [Go GC · 从 mark-sweep 到 Green Tea](wiki/papers/go-gc.md) — 系统/runtime 深度页: 三色并发 mark-sweep + write barrier + GOGC/GOMEMLIMIT, 到 Go 1.26 默认的 Green Tea 按页扫优化
- [康波周期 · 经济的四季](wiki/papers/kondratiev-wave.md) — 宏观/有争议框架: 50–60 年长波 + 五次技术浪潮 + 四季资产轮动 + 多周期嵌套 + 周金涛本土化; 当罗盘不当钟表
- [缠论 · 把走势拆成可数的结构](wiki/papers/chan-theory.md) — 技术分析/自洽但主观: 分型→笔→线段→中枢 + 级别自相似 + 背驰 + 三类买卖点; 坐标系不是预言机 ｜ 形态学(主篇)
- [缠论 · 动力学 · 背驰与区间套](wiki/papers/chan-theory-dynamics.md) — 缠论深入②: 背驰精判(MACD面积/趋势vs盘整) + 区间套精确定位 + 背驰↔买卖点定理 + 级别嵌套转化
- [缠论 · 操作 · 走势分解](wiki/papers/chan-theory-operation.md) — 缠论深入③: 走势类型定理(趋势/盘整) + 同级别分解 + 中枢震荡 + 走势多义性 + 只做当下
- [盐铁论 · 两千年前的国营 vs 民营](wiki/papers/discourses-salt-iron.md) — 史/政治经济学: 公元前81年盐铁会议, 桑弘羊财政机器 vs 贤良文学民本, 富国强兵 vs 藏富于民; 两千年回声
- [净利润断层 · 业绩惊喜 + 跳空缺口](wiki/papers/net-profit-gap.md) — 交易/事件驱动: 净利润惊喜 + 断层缺口, 本质捕捉 PEAD(Ball&Brown 1968); 有学术底子但会衰减
- [资金面 · 量能与共识](wiki/papers/capital-flow.md) — 交易/盘口经验派: 量能(量价关系) + 共识(游资分歧转一致/筹码集中/抱团); 经验派语言, 易事后解释
- [爱在冰川 · 低吸待涨的道法术](wiki/papers/aizai-bingchuan.md) — 交易/短线经验派: 道(低吸待涨极简循环)→法(横盘龙头低吸/大智大勇/潜伏)→术(揉搓线/做小T); 从公开复盘合集提炼, 非荐股
- [Qwen-Image-Bench · 评测从生成到创造](wiki/papers/qwen-image-bench.md) — Qwen文生图评测基准: 老基准查语义对齐已饱和→加两根新支柱(真实世界保真+创意生成); 5支柱→23子能力→56条可判定细则(每条0/1/2/N-A); Q-Judger判官(Qwen3.6-27B,80美院标注员+13万人标训, 跟人类专家ρ=0.92); 自家基准榜首是GPT Image 2(64.69)自家模型中游=可信
- [Krea 2 · 不追一种"标准好看",撑开审美空间](wiki/papers/krea-2.md) — 文生图/后训练逆向品味: 反对按美学分过滤数据(等于把打分器偏见焊死/剪掉分布尾巴)+预训练0张AI合成图(合成图"更好学"给质量封顶); 六段流水线(预训256→512→1024→中训~500万维基概念→SFT→偏好优化→多奖励RL→TDM蒸馏); 自创STPO治DPO策略发散(赢输概率一起压低凑差距→辅助损失顶住赢家); 多奖励GRPO(美学/提示遵循/文字/瑕疵)+prompt级rubric奖励+RL不开CFG; 发K2 Raw(基座)/K2 Turbo(蒸馏); AA榜前十独立实验室第二
- [DiT · 把扩散的 U-Net 换成 Transformer](wiki/papers/dit.md) — 扩散去噪骨架换成ViT(VAE latent切patch成token); adaLN-Zero注入t/c(从条件算γ/β拧归一化+零初始化门控让块起步即恒等,FID 19.47胜cross-attn/in-context); 关键:架构⊥目标(同一DiT预测ε=DDPM/预测速度=flow matching,架构不改); Gflops↑→FID↓, XL/2 FID 2.27; SD3/FLUX/视频生成的祖宗
- [Stable Diffusion 3.5 · 整流流 + MMDiT](wiki/papers/stable-diffusion-3-5.md) — 开源文生图(基于SD3论文): 把"文字当调料"换成"文字图像坐同一张桌子"(MMDiT双权重单序列) + 整流流直线少步采样 + 三文本编码器(CLIP-L/G+T5-XXL) + QK-Norm稳训; Large 8B/Medium 2.5B(MMDiT-X消费级能跑)
- [FLUX.1 · 先双流后单流 + 两道蒸馏](wiki/papers/flux-1.md) — SD原作者新公司(Black Forest Labs)的12B整流流T2I: 混合架构(前段双流MMDiT对齐+后段单流共享省) + 引导蒸馏(CFG两遍压一遍)做dev + 步数蒸馏4步做schnell(两道正交); pro/dev/schnell三档
- [Ideogram 4.0 · 9.3B 单流 DiT](wiki/papers/ideogram-4.md) — 文生图开源权重: 单流 DiT + Qwen3-VL 文本编码器 + 结构化 JSON caption(bbox/调色板); 9.3B 文本渲染碾压 80B
- [MiniMind-O · 0.1B 端到端 Omni](wiki/papers/minimind-o.md) — 从0实现的听看说 Omni: Thinker–Talker 双路径 + MTP 出8层 Mimi codes + 冻结编码器/projector; fish-speech 的麻雀版
- [ELT · Elastic Looped Transformers](wiki/papers/elt.md) — looped transformer 进视觉生成: N层block循环L圈(深度共享权重) + 一族深度弹性推理 + ILSD; 同算力 4× 参数缩减
- [HiDream-O1-Image · 像素级统一 Transformer](wiki/papers/hidream-o1.md) — 文生图反向操作: 无VAE像素空间扩散 + 文本编码器收进主干(Qwen3-VL) + 混合注意力 + O1推理agent先想后画; 8B 超更大模型
- [Qwen-Image-2.0 · 生成与编辑统一](wiki/papers/qwen-image-2.md) — 20B MMDiT: 生成vs编辑=条件里塞不塞原图latent(Concat), 同backbone, 没点名天然照抄; frozen Qwen3-VL条件编码器 + VAE升16×(f16c64) + MSRoPE + DMD蒸馏4-NFE; 中文文字渲染 + 1K token直出信息图; LMArena中文#1
- [SenseNova-Vision · 把整个视觉工具箱接进同一个生成接口](wiki/papers/sensenova-vision.md) — Bagel-7B-MoT不加task head:框/OCR/关键点/pose写文本,mask/depth/normal/point map生成图像,panoptic/GCG用颜色图例+mask混合输出;SN-VC-50M覆盖四大视觉族。结构化任务最强,稠密几何接近专家,分割/多视图仍有专用模型差距;640×480框、inverse-depth、RGB调色板、1.25m pose完整往返手算,并拆论文50K与当前repo 200K差异。
- [GenCeption · 视频生成模型也能成为通用视觉骨干](wiki/papers/genception.md) — 不接任务大头，直接把 WAN 2.1 的 VAE+DiT 改成一次前向感知骨干：输入干净 latent、固定 t=0、速度输出取反；深度/法线/分割/DensePose 统一编码成三通道 [0,1] 视频，相机姿态拆成 raymap 两张"Rothko"图，只有稀疏关键点被迫另开 token 支路。7,500 段 RenderPeople+CMU+Blender 合成多标签视频。联合训练不整齐——前景分割受益、深度与相机姿态小幅回退、3D 关键点严重退化；代码截至 2026-07-26 仍 TBA。
- [MeshFlow · 把"谁连谁"改写成连续数并行长出网格](wiki/papers/meshflow.md) — CVPR2026 Highlight 3D网格生成: 顶点摆哪是连续坐标(扩散擅长)、谁连谁是离散开关(扩散不擅长); 给每顶点挂"连边磁铁"边嵌入把连接改成连续量, 最后一步才切0/1连边、三边成环补面、法线定朝向; MeshVAE(TokenMerge把N压到N/4, 短query cross-attn回看全部顶点)+整流流DiT一次并行28步生成; 点云条件落32³粗体素+3D RoPE抹训练推理分布差; Toys4K CD/HD 2.33/4.23单物体~1.2s, 压缩比0.014(别人0.22-0.47)重建接近最优; 18×是单物体口径/主表2.2×
- [PiD · 像素扩散解码器](wiki/papers/pid-pixel-diffusion.md) — NVIDIA 把 latent→像素的确定性 VAE 解码器换成条件像素扩散: 解码从"忠实还原"升级成"生成式补细节+顺手超分4×/8×"; sigma-aware adapter 吃半成品 latent 让 latent 扩散早停 + DMD2 蒸 4 步 + 通吃 VAE/语义 latent; 512²→2048² 1秒内
- [DiffusionNFT · 扩散 RL 搬回前向过程](wiki/papers/diffusionnft.md) — 扩散在线RL(ICLR2026,SD3.5-M基座): 似然算不出没法直接GRPO,FlowGRPO把反向采样切多步MDP但锁死一阶SDE/偏离前向/CFG两模型; 洞察=前向加噪唯一、反向去噪无数→把RL搬到前向flow matching上; 奖励r切正负分布(π⁺∝r·π_old/π⁻∝(1−r)π_old),正负速度之差Δ=强化引导(CFG=它的离线版); 单模型隐式装正负(v±=(1∓β)v_old±βv_θ对称夹v_old),RL揉进监督损失L=E[r‖v⁺−v‖²+(1−r)‖v⁻−v‖²]; 免似然/任意solver/只存干净图; GenEval~1k步逼0.98比FlowGRPO快3–25×,CFG-free还超CFG
- [RAE-DiT · 表征自编码器当 latent](wiki/papers/rae-dit.md) — 别单训没语义的VAE压缩器, 拿冻结SigLIP-2/DINOv2当编码器(高维语义latent)只训解码器, 扩散在"看懂图"的空间里跑; 收敛快4×/VAE 64epoch崩RAE稳到256/越scale越赢; 唯一不能省=维度相关噪声调度(α=√(m/n))
- [MRT · Masked Region Transformer](wiki/papers/mrt.md) — 分层图像生成编辑(CVPR2026,Canva): 产出可编辑RGBA图层而非拍平图; masking哪些图层干净/噪声=切文生层/拆图成层/层改层三任务(Qwen-Image-2.0"条件→目标"的分层升级); anonymous region transformer + overflow画布留溢出 + DMD蒸馏50→8步; 比Qwen-Image-Layered快10~100×
- [OmniEraser · 连影子一起抹掉](wiki/papers/omnieraser.md) — 对象消除(PRIS-CV/北邮): 两个老毛病=影子赖着不走(合成数据没真实光影)+凭空补新物体(只给背景上下文); 解法一=视频帧白送ground-truth(有物体的帧当输入/物体离开后的帧当目标,影子在后帧真没了)且mask故意只圈物体不圈影子逼模型学因果, 全自动挖13.4万对Video4Removal(MOG分前景背景>0.15 + MSE配帧 + GroundingDINO/SAM2出mask); 解法二=object-background双条件把"要删的物体"也喂进FLUX.1-dev DiT(LoRA r32); RemovalBench FID 39.52(SOTA 55.49), 两组消融各从一百多砍到39.52
- [Qwen3-VL · 视觉语言模型怎么看图](wiki/papers/qwen3-vl-report.md) — VLM三件套(SigLIP-2 ViT眼睛+MLP merger插头+Qwen3 LLM大脑); 图按原生分辨率变长token; 三升级 Interleaved-MRoPE(频谱均衡长视频)/DeepStack(3层ViT注入前3层LLM)/文字时间戳; 四阶段预训练到256K+thinking; OCR32语种/2D3D grounding/GUI agent
- [DINO · 自监督 ViT](wiki/papers/dino.md) — 无标签自蒸馏: student 对齐 EMA teacher + multi-crop 局部猜全局 + centering/sharpening 防坍缩; 涌现物体注意力, DINO loss 的来历
- [LPIPS · 深层特征当感知度量](wiki/papers/lpips.md) — 像素L2跟人眼差很远: 过预训练网络比深层特征 + 人类2AFC校准权重; 感知相似是深度表征的涌现属性, 既度量又当损失

## Books · 书籍精讲

非 ML papers，但跟我自己关心的领域（理财 / 行为 / 决策）相关。每章独立成页，"精讲 + 自己加例子"形态，不做 bespoke HTML。

- [The Psychology of Money · Morgan Housel](wiki/books/psychology-of-money.md) — 财富 = 行为 × 时间，不是数学
  - [Ch01 · No One's Crazy](wiki/books/pom-ch01-no-ones-crazy.md) — 你的金钱观是你经历过的世界
  - [Ch02 · Luck & Risk](wiki/books/pom-ch02-luck-and-risk.md) — 运气和风险，一对从同一台抽奖机出来的双胞胎
  - [Ch03 · Never Enough](wiki/books/pom-ch03-never-enough.md) — 胃口别跟着饭量长；别拿你有且需要的去赌你没有也不需要的
  - [Ch04 · Confounding Compounding](wiki/books/pom-ch04-confounding-compounding.md) — 复利的关键不是收益率，是时间
  - [Ch05 · Getting Wealthy vs Staying Wealthy](wiki/books/pom-ch05-getting-vs-staying-wealthy.md) — 致富靠进攻，守富靠防守；两套完全相反的技能
  - [Ch06 · Tails, You Win](wiki/books/pom-ch06-tails-you-win.md) — 极少数极端事件主导大部分结果；你做对的事可以很少，只要那几下对了
  - [Ch07 · Freedom](wiki/books/pom-ch07-freedom.md) — 钱最高的红利是对时间的控制权，不是物质
  - [Ch08 · Man in the Car Paradox](wiki/books/pom-ch08-man-in-the-car-paradox.md) — 你想用钱买 admiration，但别人在看你的东西，不在看你
  - [Ch09 · Wealth is What You Don't See](wiki/books/pom-ch09-wealth-is-what-you-dont-see.md) — 财富 = 你没花掉的钱；看着有钱的大多数只是在花钱
  - [Ch10 · Save Money](wiki/books/pom-ch10-save-money.md) — 财富 = 收入 − 虚荣心；存钱不需要理由
  - [Ch11 · Reasonable > Rational](wiki/books/pom-ch11-reasonable-gt-rational.md) — 能坚持 30 年的普通方案吊打坚持 3 年就放弃的最优方案
  - [Ch12 · Surprise!](wiki/books/pom-ch12-surprise.md) — 从没发生过的事一直在发生；历史教的是人性，不是具体会发生什么
  - [Ch13 · Room for Error](wiki/books/pom-ch13-room-for-error.md) — 安全边际让预测变得不必要；给计划留"计划不成"的空间
  - [Ch14 · You'll Change](wiki/books/pom-ch14-youll-change.md) — 未来的你跟现在不一样；中庸策略给未来的自己留路
  - [Ch15 · Nothing's Free](wiki/books/pom-ch15-nothings-free.md) — 任何回报都有标价；波动是费用不是罚单
  - [Ch16 · You & Me](wiki/books/pom-ch16-you-and-me.md) — 同一市场里两个人玩的是不同游戏
  - [Ch17 · The Seduction of Pessimism](wiki/books/pom-ch17-seduction-of-pessimism.md) — 悲观听起来聪明，但过去 200 年押乐观的人都赢了
  - [Ch18 · When You'll Believe Anything](wiki/books/pom-ch18-when-youll-believe-anything.md) — 越想要某结果越容易相信通往它的故事；诱人虚构
  - [Ch19 · All Together Now](wiki/books/pom-ch19-all-together-now.md) — 全书 12 条原则速查清单
  - [Ch20 · Confessions](wiki/books/pom-ch20-confessions.md) — Housel 自己的方案：简单到无聊
  - [Postscript · 美国消费者心理简史](wiki/books/pom-postscript-us-consumer-history.md) — 75 年经济史，预期脱节于现实的根源
- [Trading in the Zone · 交易心理分析 · Mark Douglas](wiki/books/trading-in-the-zone.md) — 交易是心理题不是分析题；像赌场一样用概率思考
  - [Ch01 · The Road to Success](wiki/books/titz-ch01-road-to-success.md) — 基本面→技术→心理三级跳；难的是接受风险
  - [Ch02 · The Lure & Dangers](wiki/books/titz-ch02-lure-and-dangers.md) — 交易给你近乎无限的自由，自由正是那个诅咒
  - [Ch03 · Taking Responsibility](wiki/books/titz-ch03-taking-responsibility.md) — 市场不欠你；停止责怪市场是赢家态度的基石
  - [Ch04 · Consistency: A State of Mind](wiki/books/titz-ch04-consistency-state-of-mind.md) — 无法"努力"变得持续一致；认知≠信念
  - [Ch05 · The Dynamics of Perception](wiki/books/titz-ch05-dynamics-of-perception.md) — 你只看得见学过的东西；小孩被狗咬一次，从此每只狗都可怕
  - [Ch06 · The Market's Perspective](wiki/books/titz-ch06-markets-perspective.md) — 市场任何时刻能做任何事，一个交易者就能让它发生
  - [Ch07 · Thinking in Probabilities](wiki/books/titz-ch07-thinking-in-probabilities.md) — 像赌场：随机的单笔，确定的大数；五个基本事实
  - [Ch08 · Working with Your Beliefs](wiki/books/titz-ch08-working-with-beliefs.md) — 目标不是赚钱，是掌握技术；赚钱是副产品
  - [Ch09 · The Nature of Beliefs](wiki/books/titz-ch09-nature-of-beliefs.md) — 信念是"被组织的能量"，替你过滤了整个世界（免费送钱）
  - [Ch10 · Impact of Beliefs on Trading](wiki/books/titz-ch10-impact-of-beliefs.md) — 信念不能删除只能转移；自毁信念是隐形玻璃天花板
  - [Ch11 · Thinking Like a Trader](wiki/books/titz-ch11-thinking-like-a-trader.md) — 机械→主观→直觉；七原则 + 20 笔赌场练习

## Topics · 综合

- [PPO → GRPO → Dr.GRPO / DAPO → GSPO](wiki/topics/ppo-grpo-gspo.md) — 同一条四回答 rollout 贯穿五种 LLM RL：改的是 advantage、loss 归一化还是 ratio/clip 粒度；含逐符号公式、手算、偏置与选型
- [训练 vs 推理 · 同一个模型的两种跑法](wiki/topics/training-vs-inference.md) — 三种架构训练/推理对比（teacher forcing / causal mask / KV cache / MLM 放在一起看）
- [音频 token 化：RVQ vs Flow](wiki/topics/audio-tokenization-rvq-vs-flow.md) — 两种主流路线的工程对照
- [Joint-Attention 谱系：cross-attn → MMDiT / Unified / MoT](wiki/topics/joint-attention-lineage.md) — 多模态都从"独立编码器+cross-attention"搬到"一条序列+联合自注意力"; 剩下两个旋钮(权重共享/分流 × 注意力全双向/混合)摆成2×2: MMDiT(分流+全双向,只画图)/Unified(共享+混合)/MoT(分流+混合); 混合注意力=能不能顺带生成文本
- [把外挂规则吃进权重](wiki/topics/replace-heuristics-with-weights.md) — 反复出现的范式：VAD、phonemizer、Whisper encoder 都在被收

## Concepts · 概念

### TML interaction models
- [Micro-Turn](wiki/concepts/micro-turn.md) — 200ms 一片，输入输出同时入流
- [Dual-Model Architecture](wiki/concepts/dual-model-architecture.md) — 前台 always-on + 后台异步
- [Early Fusion](wiki/concepts/early-fusion.md) — 各模态早早进同一 transformer
- [hMLP](wiki/concepts/hmlp.md) — TML 的轻量视频预处理，把 patch 压成 token
- [Flow Matching](wiki/concepts/flow-matching.md) — 学速度场积分到目标
- [dMel](wiki/concepts/dmel.md) — 规则离散化 Mel 频谱
- [Bitwise Determinism](wiki/concepts/bitwise-determinism.md) — 训推 bit-for-bit 一致
- [Batch-Invariant Kernel](wiki/concepts/batch-invariant-kernel.md) — batch 怎么切都尽量同结果
- [Split-KV](wiki/concepts/split-kv.md) — attention 沿 KV 序列切分并行
- [Grouped GEMM vs GEMV](wiki/concepts/grouped-gemm-vs-gemv.md) — MoE 小 batch 推理的吞吐/延迟取舍
- [NVLS](wiki/concepts/nvls.md) — NVIDIA 低延迟集合通信
- [MoE](wiki/concepts/moe.md) — 稀疏激活，276B/12B
- [Multi-Head LatentMoE](wiki/concepts/multi-head-latent-moe.md) — token 切成低维头,每头独立路由器+专家池各选 top-k;组合更多、通信形状固定;代价是专家视野窄
- [无辅助损失负载均衡](wiki/concepts/aux-loss-free-load-balancing.md) — 每专家一个偏置只进 top-k 排序不进权重,按负载 ±γ 调;不碰主损失

### fish-speech
- [Dual-AR](wiki/concepts/dual-ar.md) — 慢 AR 4B + 快 AR 400M 主从
- [RVQ Codec](wiki/concepts/rvq-codec.md) — 10 层残差量化 codec
- [GRPO](wiki/concepts/grpo.md) — 无 critic 的组内相对 RL
- [SGLang Inference](wiki/concepts/sglang-inference.md) — fish-speech 借用的 LLM 推理基建
- [Voice Cloning Reference](wiki/concepts/voice-cloning-reference.md) — 参考音频提供说话人条件
- [Inline Emotion Tags](wiki/concepts/inline-emotion-tags.md) — 文本里直接写情绪/风格控制

### Transformer 骨架
- [Self-Attention](wiki/concepts/self-attention.md) — Q·Kᵀ/√dₖ 然后 softmax 加权 V
- [Multi-Head Attention](wiki/concepts/multi-head-attention.md) — 多个 head 学不同关系模式
- [FlashAttention](wiki/concepts/flash-attention.md) — 普通注意力的三个 kernel 要靠 HBM 交接 S/P 两张 N×N 中间矩阵；分块本身不省 IO，关键是分块+融合+在线 softmax，让分数小块在片上算完即丢，完整 S/P 不再落入 HBM
- [R-SWA · 参考滑窗注意力](wiki/concepts/reference-sliding-window-attention.md) — 每token只看「全部前缀(视觉+prompt,全局)+最近n个输出(滑窗)」, KV cache恒定L_m+n不随T涨; 视觉token不参与状态转移所以图不糊; Unlimited-OCR用它一口气抄几十页
- [SR-SWA · 稀疏参考滑窗注意力](wiki/concepts/sparse-reference-sliding-window-attention.md) — R-SWA 之上把"全部视觉参考"换成"当前页候选块→top-k 块":Page Gate 按页缩候选(页坐标 0/1 交替有界)+ Token Sieve 按预算挑块;每 query 可见集与页数无关(200 页 51,328 vs 640)
- [路由偏置稀疏路由 · Token Sieve](wiki/concepts/routing-bias-sparse-router.md) — 块摘要打分过 α-entmax(低分块概率恰为 0)取 top-k,选中块 log 概率去均值当偏置加进注意力 logit,解析损失梯度直通路由器,不用蒸馏;手算:偏置把块 1 总权重 .289→.553
- [Cross-Attention](wiki/concepts/cross-attention.md) — decoder 用自己的 Q 去查 encoder 的 K/V
- [Positional Encoding](wiki/concepts/positional-encoding.md) — 给无顺序的 attention 加位置
- [Rotary Position Embedding](wiki/concepts/rotary-position-embedding.md) — 旋转 Q/K 让点积天然含相对位置，现代 LLM 事实标准
- [Tokenization / BPE](wiki/concepts/tokenization.md) — 文本切成子词token(BPE从字符起反复合并最高频相邻对); 高频成块/低频拆开/永不OOV; 手算hug合并; 解释"数不清strawberry几个r"
- [一次前向 · token→下一个token](wiki/concepts/next-token-forward-pass.md) — QKV→注意力softmax→末位向量撞词表→输出softmax→挑token；拆清两个 softmax
- [采样 / 解码策略](wiki/concepts/sampling-decoding.md) — 从softmax分布里挑token: greedy/按概率采样+温度/top-k(留前k)/top-p(留累计到p动态个数)/beam; 接softmax; 手算各策略保留谁
- [Cross-Entropy 交叉熵](wiki/concepts/cross-entropy.md) — −log(你押对的概率)；one-hot时是"别答错"，软标签时整条分布去贴；最小化它=最小化KL
- [EMA 指数滑动平均](wiki/concepts/ema.md) — 一行 `新=m·旧+(1−m)·新值`；磨平抖动追"更稳的自己"；DINO/BatchNorm/Adam 全在用
- [Relative Position Encoding](wiki/concepts/relative-position-encoding.md) — 为什么"差几个位置"比"在第几个位置"好
- [PRoPE · Projective RoPE](wiki/concepts/projective-rope.md) — 一部分 head 维度编码相机投影，另一部分保留 x/y RoPE，让跨帧 attention 直接依赖相对相机矩阵
- [Transformer Architecture](wiki/concepts/transformer-architecture.md) — Encoder + Decoder 堆叠
- [LayerNorm](wiki/concepts/layernorm.md) — 每个 token 内部归一化，序列模型比 BN 更顺手
- [归一化家族 Normalization](wiki/concepts/normalization.md) — BN/LN/GN/RMSNorm 只差"对哪根轴求μ/σ"; 同一个2×4矩阵算三遍(按行LN/按列BN/分块GN)真数字例子 + 立方体图
- [Residual + LayerNorm](wiki/concepts/residual-layernorm.md) — 现代 Transformer block 的稳定训练骨架
- [视频扩散里的 Teacher Forcing](wiki/concepts/teacher-forcing-video-diffusion.md) — 训练喂真实历史、推理读自身历史；先学会因果续写，也留下 exposure bias
- [Time-Align RoPE](wiki/concepts/time-align-rope.md) — 两路同一帧共享时间坐标，参考空间坐标另加偏移；同时发生但地址不冲突
- [Sparse Reference Attention](wiki/concepts/sparse-reference-attention.md) — 目标视频内部仍全局互看，跨分支只读取同一时刻参考帧；连边从 T²SₜSᵣ 降到 TSₜSᵣ
- [Error Buffer Training](wiki/concepts/error-buffer-training.md) — 缓存模型预测减真值的残差，再叠回干净历史，让训练提前见到推理时的小漂移
- [Chunk-wise Self-Forcing](wiki/concepts/chunk-wise-self-forcing.md) — score 网络整段看全局，学生一次只重放一块建图，梯度累加后统一更新
- [训练时测试 Training-Time Test](wiki/concepts/training-time-test.md) — 在模型推理时自己会遇到的上下文上训练，且上下文留在图里吃梯度；RAVEN 把 rollout 拍成干净块/带噪块交错序列，去掉 Self Forcing 的 sg；与测试时训练 TTT 相反
- [未来参与分数 · 分块损失权重](wiki/concepts/future-participation-loss-scaling.md) — p_j=块 j 及之后的元素占比，套 shift π_α 出权重再归一化保平均为 1；偏晚块（α=−1）比均匀高 1.33，字面 α=0 退化只能当约定
- [Causal Consistency Distillation](wiki/concepts/causal-consistency-distillation.md) — 老师在线走一小步，学生与 EMA 目标在相邻噪声时刻保持一致，省掉离线 ODE 轨迹存储

### CNN 基础
- [Convolution](wiki/concepts/convolution.md) — 小核滑遍全图、逐元素相乘求和；局部连接+权重共享，省参数又平移不变
- [Pooling](wiki/concepts/pooling.md) — 窗口内取max/avg,是否缩图由kernel/stride/padding共同决定;3×3滑窗手算+YOLOv4的stride-1池化为何保持13×13
- [Receptive Field](wiki/concepts/receptive-field.md) — 一个输出能看到原图多大一片；堆卷积线性长、下采样指数级扩
- [Semantic Segmentation](wiki/concepts/semantic-segmentation.md) — 给每个像素分类；与整图分类、实例分割的输出契约分开
- [Fully Convolutional Network](wiki/concepts/fully-convolutional-network.md) — 没有固定长度全连接层；输入空间变大，卷积输出网格跟着变
- [Skip Connection](wiki/concepts/skip-connection.md) — 跨层直连；U-Net 用 concat 补位置，ResNet 用 add 帮优化
- [Transposed Convolution](wiki/concepts/transposed-convolution.md) — 每个输入值按可学习核铺到更大网格，重叠处相加；不是精确逆卷积
- [Weighted Pixel-wise Cross-Entropy](wiki/concepts/weighted-pixelwise-cross-entropy.md) — 给关键像素更高分值；U-Net 让相邻细胞间窄缝的错误贵约 10 倍

### ResNet 系
- [Residual Connection](wiki/concepts/residual-connection.md) — `+ x` 快车道，identity 是默认值
- [Degradation Problem](wiki/concepts/degradation-problem.md) — 深网络反而变差的怪现象
- [BatchNorm](wiki/concepts/batchnorm.md) — z-score 归一化 + scale/shift
- [ResNet Architecture](wiki/concepts/resnet-architecture.md) — stage 堆叠：分辨率降、通道升
- [Bottleneck Block](wiki/concepts/bottleneck-block.md) — 1×1 → 3×3 → 1×1 的省算力残差块

### BERT 系
- [Masked Language Model](wiki/concepts/masked-language-model.md) — BERT 的核心预训练任务
- [Next Sentence Prediction](wiki/concepts/next-sentence-prediction.md) — 段间关系 pretrain，后被证伪
- [Encoder-Only Paradigm](wiki/concepts/encoder-only-paradigm.md) — 双向 attention 路线
- [Pretrain-Finetune Paradigm](wiki/concepts/pretrain-finetune-paradigm.md) — NLP 训练范式革命

### GPT 系
- [Causal Language Model](wiki/concepts/causal-language-model.md) — 每位置预测下一词，CLM
- [Input Transformations](wiki/concepts/input-transformations.md) — 用文本格式编码任务结构，prompting 的雏形
- [Decoder-Only Paradigm](wiki/concepts/decoder-only-paradigm.md) — 因果 attention 路线，最终赢的那条
- [Zero-Shot Transfer](wiki/concepts/zero-shot-transfer.md) — GPT-2 用 prompt 触发任务，不 finetune
- [WebText](wiki/concepts/webtext.md) — Reddit karma 筛网页，GPT-2 数据集
- [Language Modeling as Multitask](wiki/concepts/language-modeling-as-multitask.md) — LM 预训练即多任务学习
- [In-Context Learning](wiki/concepts/in-context-learning.md) — GPT-3 的核心，prompt 里给例子模型现学
- [Few-Shot Learning](wiki/concepts/few-shot-learning.md) — ICL 里最常见的 prompt 形态
- [Emergent Abilities](wiki/concepts/emergent-abilities.md) — 小模型 ≈ 0 大模型突然能的 hockey-stick 曲线
- [Sparse Attention](wiki/concepts/sparse-attention.md) — GPT-3 用的省算力 attention 方案
- [Scaling Laws](wiki/concepts/scaling-laws.md) — LM loss 跟参数/数据/算力的 power law

### 生成模型基础
- [Joint Diffusion · 联合扩散](wiki/concepts/joint-diffusion.md) — 每个位置按自己的时刻独立加噪，但同一网络联合读取整张带噪图；“噪声独立、预测联合”让干净区成为噪声区的条件
- [AsyncPatch 时刻采样](wiki/concepts/asyncpatch-timestep-sampling.md) — 先均匀选全图中心时刻，再在对称区间给 patch 分配局部时钟；避免 patch 一多、平均时刻被大数定律锁在 0.5
- [空间扩散日程](wiki/concepts/spatial-diffusion-schedule.md) — 用每个位置自己的单调时间线切换同步生成、补图与空间自回归；换的是推理路线，不是模型权重
- [Input Guidance](wiki/concepts/input-guidance.md) — 比较清晰输入和加噪输入下的 score，放大二者之差；与 CFG 同构但引导的是空间输入细节
- [Speculative Decoding · 推测解码](wiki/concepts/speculative-decoding.md) — 小草稿模型先提一段，大目标模型一次并行验收；加速来自减少目标模型的串行调用，不是用小模型替代大模型
- [因果归一化注意力熵](wiki/concepts/causal-normalized-attention-entropy.md) — 先算一行注意力有多分散，再除以该行最大熵 `log r`；不同因果长度由此落在同一条 0～1 量尺上
- [熵参数化先验](wiki/concepts/entropy-parameterized-prior.md) — 用逐位置熵调高斯起点的标准差：模型越拿不准，单步生成器获得的可修正范围越大；σ 是标准差，方差是 σ²
- [Velocity Field](wiki/concepts/velocity-field.md) — flow matching 学的目标，(x, t) → 该往哪走
- [Conditional Flow Matching](wiki/concepts/conditional-flow-matching.md) — 实际可训练的 flow matching loss
- [层级 Latent 去噪](wiki/concepts/hierarchical-latent-denoising.md) — 先用少量粗时间节点定整段轨迹，再逐层补成细状态；粗层故意少去噪，避免方案过早锁死
- [SHAP · 稀疏层级注意力](wiki/concepts/sparse-hierarchical-attention.md) — 每节点只读同层前一步、父节点和相邻父节点；用固定连接把层级树的时间注意力维持在线性级
- [流式 AR vs 双向视频扩散](wiki/concepts/autoregressive-vs-bidirectional-video-diffusion.md) — 双向可全局修正但整段重算，流式低延迟但早期错误不可撤回；HDR要化解的两难
- [Probability Path](wiki/concepts/probability-path.md) — 噪声到数据的密度演化路径
- [Optimal Transport](wiki/concepts/optimal-transport.md) — 让噪声到数据尽量走直路的路径选择
- [Continuity Equation](wiki/concepts/continuity-equation.md) — 粒子守恒：密度变化 = 净流入
- [ODE vs SDE](wiki/concepts/ode-vs-sde.md) — flow（确定性）vs diffusion（随机性）
- [Markov Chain](wiki/concepts/markov-chain.md) — 只看现在、不看历史；高斯版=每步一团钟形雾，扩散去噪就是它
- [闭式 KL](wiki/concepts/closed-form-kl.md) — 公式直算 vs 撒豆子估；同协方差高斯 KL 塌成均值差²(MSE)
- [Diffusion Transformer](wiki/concepts/diffusion-transformer.md) — 去噪网络从 U-Net 换成 Transformer；单流 vs 双流 MMDiT（原始论文精装见 papers/dit）
- [Adaptive LayerNorm · adaLN-Zero](wiki/concepts/adaptive-layernorm.md) — 不用固定γ/β,从(时间步t+条件c)算出来拧每层归一化; 零初始化门控α让块起步即恒等; DiT注入t/c的标准做法,比cross-attn/in-context好且省
- [SwiGLU](wiki/concepts/swiglu.md) — 带门的FFN: 一条算内容、一条过Swish当门,逐元素相乘,网络自己挑哪些特征通过; LLaMA/SD3/FLUX都用; 注意原版DiT用GELU不是它
- [负样本感知微调 NFT](wiki/concepts/negative-aware-finetuning.md) — 扩散在线RL:奖励r软切正负分布,单模型隐式装正负速度(v±对称夹v_old),RL折成加权监督flow-matching损失;免似然/只要干净图;DiffusionNFT
- [强化引导](wiki/concepts/reinforcement-guidance.md) — 正速度减负速度Δ=该往哪改;CFG的cond−uncond是它的离线固定版,两者都是"外推一个差向量";单模型在线学引导替掉CFG两模型
- [扩散RL的似然墙](wiki/concepts/diffusion-rl-likelihood-barrier.md) — 扩散似然算不出没法照搬GRPO;FlowGRPO绕法=把反向去噪切多步MDP(每步高斯可算),代价三坑(锁solver/偏离前向/CFG两模型)
- [并行 Transformer 块](wiki/concepts/parallel-transformer-block.md) — attention和MLP不接力: 读同一份归一化输入各算各的再加回主干; 省一次LN+两路第一个矩阵乘拼成一个大GEMM(3072→21504)一次算,快~15%; 代价=MLP看不到同层注意力但摞深了不亏; GPT-J/PaLM/ViT-22B/FLUX单流块
- [MMDiT](wiki/concepts/mmdit.md) — 双流多模态扩散 Transformer: 文字图像同序列共享注意力、各用各的权重; SD3/FLUX/Qwen-Image 主干
- [不对称双流 Transformer](wiki/concepts/asymmetric-dual-stream-transformer.md) — 音频/视频各走专用流，层数对齐、宽度不同，每层交换；统一生成但不抹平模态差异
- [音视频双向交叉注意力](wiki/concepts/audiovisual-cross-attention.md) — video query 查 audio K/V，audio query 也查 video K/V，只用共同时间 RoPE 对齐事件
- [像素扩散解码器](wiki/concepts/pixel-diffusion-decoder.md) — 把 latent→像素的确定性 VAE 解码器换成条件扩散; "复印机→插画师", 边解码边补细节+超分; latent 与全像素扩散两路线的缝合
- [表征自编码器 RAE](wiki/concepts/representation-autoencoder.md) — 冻结SigLIP-2/DINOv2当编码器(高维语义latent)+只训解码器; 扩散在"看懂图"的概念坐标里跑, 比VAE快/抗过拟合; PiD换解码端、RAE换编码端
- [引导蒸馏](wiki/concepts/guidance-distillation.md) — 把 CFG 的每步两遍前向蒸成一遍(引导强度当输入); FLUX dev 这么训; 与步数蒸馏正交
- [Classifier-Free Guidance](wiki/concepts/classifier-free-guidance.md) — 条件/无条件两支放大差值逼模型听话；Ideogram 的非对称变体
- [Modality-Aware CFG](wiki/concepts/modality-aware-cfg.md) — 分别拿掉文本与另一模态，拆出两条 guidance 方向，用两个 scale 独立调提示遵循和跨模态同步
- [结构化 Caption 条件](wiki/concepts/structured-caption-conditioning.md) — 不喂一句话喂 JSON，把位置/颜色/文字显式做进训练
- [KL-VAE](wiki/concepts/kl-vae.md) — 把图压成 latent 的地基；扩散在压缩空间画画省 48 倍计算
- [Video VAE · Wan-VAE](wiki/concepts/video-vae.md) — VAE视频版: 3D因果卷积空间+时间一起压((1+T)→1+T/4)、只看过去帧、特征缓存做无限长1080P; MRT 用它编 region latent
- [多尺度重叠分块推理](wiki/concepts/multi-scale-tiled-inference.md) — 低分辨率先定全局，latent 放大后沿空间/时间切重叠块精修，融合换峰值显存
- [Pixel-Space Diffusion](wiki/concepts/pixel-space-diffusion.md) — 不要 VAE，直接在原始像素上扩散；patch embedding 替掉 VAE 压缩、去掉 latent 瓶颈
- [图像质量指标 PSNR/SSIM](wiki/concepts/image-quality-metrics.md) — 重建像不像两把尺子: PSNR逐像素误差(dB)/SSIM局部结构(0-1); PSNR平移即崩→故有LPIPS
- [拆细则打分 · Rubric-Based Eval](wiki/concepts/rubric-based-evaluation.md) — 别给"好不好"打一个总分,拆成一堆可逐项判定的小问题各打0/1/2再聚合; 可复现+能定位差在哪条; Qwen-Image-Bench拆到56条
- [LLM-as-Judge · 拿模型当判官](wiki/concepts/llm-as-judge.md) — 用模型自动给输出打分替人评,前提是用人标把判官校准到人类口味(看Spearman ρ); 跟RLHF的reward model同母题
- [DMD 蒸馏 / NFE](wiki/concepts/dmd-distillation.md) — 原始DMD把多步老师蒸成1-NFE学生：冻结real score拉向目标、动态fake score抵消学生过密区域、离线回归防漏模式；DMD2/TDM和4/8步应用另算
- [两阶段视频数据筛选](wiki/concepts/multi-stage-video-data-curation.md) — 离线先看完整视频做重标注，训练抽片后再查同步/运动/缺陷/mask；原片合格不等于切出的3.7秒也合格
- [IDA · 隐式分布对齐](wiki/concepts/implicit-distribution-alignment.md) — 生成器每次更新后，把同构 fake 网络参数向它插值一小步；不是混概率，也不是覆盖 fake 的稠密时间步训练
- [ISG · 段内引导](wiki/concepts/intra-segment-guidance.md) — 老师走前半段、冻结学生走后半段，用这条绕路目标监督学生直接跨段，让稀疏 anchor 代表整段
- [VFM 判别器](wiki/concepts/vfm-discriminator.md) — 冻结 DINOv2 / CLIP 的通用表征，只训练多层卷积真假头；高噪声时用 α² 降低 GAN 权重
- [Hinge Loss](wiki/concepts/hinge-loss.md) — 真实 logit 过 +1、假 logit 过 −1 后损失归零；判别器与生成器的优化方向分开算
- [TDM · 轨迹分布匹配](wiki/concepts/trajectory-distribution-matching.md) — DMD只匹配终点分布→TDM沿去噪轨迹多个路标都匹配; 少步更稳/步数灵活/超参少; Krea 2从DMD/DMD2/piFlow/APT里选它蒸出K2 Turbo
- [生成模型数据策展](wiki/concepts/generative-data-curation.md) — 别按美学分过滤(等于把打分器偏见焊死+剪掉分布尾巴→审美收敛), 关口换成"caption准不准"; 预训练0张AI合成图(合成图"更好学"会把模型往简单分布拽给质量封顶); Krea 2灵魂
- [SigLIP 语义去重](wiki/concepts/siglip-semantic-dedup.md) — 图压成向量, 余弦相似度>阈值算近重复每簇留一张; 删的是"语义重复"(裁剪/压缩/改水印的同一张)而非字节相同, 哈希抓不到
- [层级 k-means 策展](wiki/concepts/hierarchical-kmeans-curation.md) — 十亿图没法逐张看: FAISS递归k-means聚成簇树, 簇心代表图给VLM审一眼按簇整批取舍; 把"逐张审查"压成"逐簇审查"
- [随机旋转量化](wiki/concepts/random-rotation-quantization.md) — 在线量化死结=看不到分布;随机旋转把任意向量搅成各向同性,每坐标服从固定已知分布(±1/√d薄壳)+近独立→离线预制最优标量量化器、在线零成本套(data-oblivious);未知变已知才是杠杆
- [QJL · 量化JL](wiki/concepts/quantized-jl.md) — 随机投影后只留符号(1bit),靠缩放仍给内积无偏估计(单次噪声大、多方向平均即准);TurboQuant拿它对残差纠偏
- [MSE最优≠内积无偏](wiki/concepts/mse-vs-inner-product-bias.md) — 压得最像的量化器,点积却系统性偏小(误差与向量相关,加样本纠不掉);两阶段=MSE压主体+QJL残差把偏差换成可平均的方差
- [FAISS · 近似最近邻](wiki/concepts/faiss-ann-search.md) — 十亿向量精确比太慢: IVF倒排(先分√N个桶只翻几桶,跳过99%)+PQ乘积量化(向量切段各压成1字节,768维float→8字节384×); 召回↔速度/内存权衡
- [对象效果消除](wiki/concepts/object-effect-removal.md) — 删物体要连影子/反光一起抹+别凭空补; 难点=效果区常不在mask里; 两式翻车(影子赖着不走/补出新物体)对应两条解法(数据教因果/条件给意识); OmniEraser
- [视频帧配对监督](wiki/concepts/video-frame-paired-supervision.md) — 固定机位下有物体的帧当输入、物体走后的帧当目标,影子在后帧真没了=免费ground-truth; mask只圈物体不圈影子(8%<11%)逼模型学"物体↔影子"因果; OmniEraser造13.4万对
- [双条件输入 object-background](wiki/concepts/object-background-guidance.md) — 普通inpaint只给背景→模型不知该空就瞎补; 把"要删的物体"latent也作一路条件拼进去(物体+背景+mask+噪声→linear→DiT)→明确该删什么; 消融FID 119.94→39.52
- [背景建模 MOG](wiki/concepts/background-subtraction.md) — 固定机位谁老不变=背景谁突变=前景; 每像素学"常态颜色"高斯混合分布(容忍树叶晃/光照抖), 偏离2.5σ判前景, 一帧前景占比>0.15算"有物体"; OmniEraser从视频挑帧
- [PageRank 实体覆盖](wiki/concepts/pagerank-entity-coverage.md) — 维基链接图跑PageRank给条目算重要度(=随机冲浪Markov链平稳分布), 取top90%≈500万概念校验训练集覆盖; 孤儿页卡在floor(1-d)/N
- [DINOv3 多样性奖励](wiki/concepts/dinov3-diversity-reward.md) — 一组图DINOv3向量两两距离均值当多样性分加进奖励, 防RL只追质量塌成一种house style; λ调小立刻塌要全程保活
- [Prompt Expansion](wiki/concepts/prompt-expansion.md) — 短输入扩成富caption: SFT反造用户caption学扩写, RL用GDPO(偏好对模型自己生成+多奖励自动判)调"提质不跑题"; 忠实奖励一票否决跑题扩写
- [Style Reference](wiki/concepts/style-reference.md) — 只借参考图风格别搬内容(content leakage是核心翻车); 自监督造对强制风格/内容分通道+偏好优化压泄漏; "是什么"归文字"什么质感"归参考图
- [选择性 token masking](wiki/concepts/selective-token-masking.md) — 同一扩散模型靠"哪些token干净给定/哪些噪声待生成"切任务(换mask=换任务,权重不动); 干净↔噪声full attention; MRT三任务统一, 是Qwen-Image"条件concat"的推广+BERT遮词同母题
- [分层图像生成](wiki/concepts/layered-image-generation.md) — 产出一摞RGBA图层(画布+背景+K前景)而非拍平图, 每层可单独挪改重组=图像版逐元素编辑; 难点: 图层定义ill-posed/遮挡补全/溢出(overflow画布留住边界外像素); MRT代表作
- [渐进式分辨率训练](wiki/concepts/progressive-resolution-training.md) — 256P→512P→2K: 先小图便宜学构图再升大图抠细节; 类比缩略图→放大
- [Unified Transformer](wiki/concepts/unified-transformer.md) — 像素+文本+条件一条流 + 混合注意力(文本causal/生成full)；LLM 和 DiT 缝成一个
- [Perceptual Loss](wiki/concepts/perceptual-loss.md) — 不逐像素比图，在预训练网络特征空间里比；LPIPS(VGG·纹理) + DINO(自监督ViT·语义)
- [Qwen3-VL](wiki/concepts/qwen3-vl.md) — 当文本编码器用的 VLM；翻译官水平决定画师上限，取 13 个中间层
- [Forced Alignment](wiki/concepts/forced-alignment.md) — 文字已知只求每字时间(卡拉OK逐字对时间); Qwen3-ForcedAligner 填槽+NAR一次并行→不累积误差, RTF≈0.001
- [M-RoPE](wiki/concepts/mrope.md) — 位置从一个数字升级成 (时间,行,列) 三元组；bbox 布局靠它
- [QK-Norm](wiki/concepts/qk-rmsnorm.md) — 给 Q/K 做 RMSNorm 防 attention 塌成 one-hot 炸训练

### Looped / 弹性
- [Looped Transformer](wiki/concepts/looped-transformer.md) — 同一个 block 循环套 L 圈，深度上共享权重；有效深度 N×L、参数只看 N；写 for 循环不复制粘贴
- [Elastic Inference](wiki/concepts/elastic-inference.md) — 一次训练一族深度，推理按算力挑一档；旋钮做在循环圈数上，Matryoshka 同思路

### 音频 tokenization
- [Log-Mel Spectrogram](wiki/concepts/log-mel-spectrogram.md) — 音频特征基础
- [Audio VAE](wiki/concepts/audio-vae.md) — stereo waveform→双声道mel→约25 token/s连续latent，VAE decoder+vocoder还原24kHz波形
- [MFCC · 梅尔频率倒谱系数](wiki/concepts/mfcc.md) — log-mel 再做一步 DCT 拆"形状基"取前~13系数=音色; 去相关+降维, GMM/i-vector/x-vector 时代标配; 现代深度模型跳过DCT直接喂log-mel
- [Bin Quantization](wiki/concepts/bin-quantization.md) — dMel 的核心，等距分箱量化
- [dMel](wiki/concepts/dmel.md) — log-mel 直接 bin quantize（避开 codec）
- [DualCodec](wiki/concepts/dualcodec.md) — 低帧率(12.5Hz)双流音频码: RVQ-1 语义(w2v-BERT蒸馏,码本16384)+RVQ 2-8 声学残差; 比 Encodec 75Hz 短6×
- [语义码 vs 声学码](wiki/concepts/semantic-vs-acoustic-tokens.md) — 把"说什么"和"听起来啥样"分两级码: 内容用短序列先定, 细节并行补
- [NAR 掩码并行生成](wiki/concepts/nar-masked-speech-generation.md) — 非自回归填空式生成: 全盖住→并行猜→迭代几步收敛; SoundStorm/MaskGCT/OmniVoice 一脉

### 语音 / ASR
- [Whisper Layer Pooling](wiki/concepts/whisper-layer-pooling.md) — Whisper-large 每个时刻的 embedding+32层输出按8层求均值并保留最后一份，33→5 发生在层轴；50Hz→25FPS才发生在时间轴
- [Weak Supervision at Scale](wiki/concepts/weak-supervision-at-scale.md) — 弱标注 + 量大力飞，Whisper 核心策略
- [Multitask Speech](wiki/concepts/multitask-speech.md) — 一个模型多任务，靠特殊 token 切换
- [Speaker Embedding · 声纹嵌入](wiki/concepts/speaker-embedding.md) — 语音→定长"身份向量",抽"谁说的"; i-vector→x-vector→ECAPA代际; 余弦/PLDA打分判同异
- [Statistics Pooling · 统计池化](wiki/concepts/statistics-pooling.md) — 沿时间求μ+σ把变长帧序列塌成定长向量; "变长→定长"核心一步,跟帧数无关
- [TDNN · 时延网络](wiki/concepts/time-delay-neural-network.md) — 逐帧+膨胀上下文,本质dilated conv1d; 三层把感受野铺到15帧; x-vector帧级主干
- [条件 VAE](wiki/concepts/conditional-vae.md) — 潜变量z:后验编码器从数据得z、解码器还原、先验从条件得z; ELBO=重建−KL; VITS骨架
- [归一化流](wiki/concepts/normalizing-flow.md) — 一串可逆变换把简单高斯掰成复杂分布; 可逆→正向采样+反向精确算概率(变量替换+雅可比); VITS用它掰先验
- [MAS · 单调对齐搜索](wiki/concepts/monotonic-alignment-search.md) — 动态规划在N×T表上找文本↔音频的单调阶梯对齐(只右走/右下走),无需外部对齐器; 承Glow-TTS
- [随机时长预测器](wiki/concepts/stochastic-duration-predictor.md) — 给每音素时长一个分布(基于流)、采样出节奏,建模一对多; VITS比确定性DDP更自然

### 视觉
- [Patch Embedding](wiki/concepts/patch-embedding.md) — 图切成 16×16 块, 每块拉平投影成 token, ViT 唯一的工程创新
- [光学上下文压缩 · Optical Context Compression](wiki/concepts/optical-context-compression.md) — 整页文字拍成图再压成几百视觉token比逐字编码省; DeepEncoder=SAM(窗口)串CLIP(全局)+16×压, 1024²→256 token约1:10; DeepSeek-OCR/Unlimited-OCR输入侧省法
- [可提示分割 · Promptable Segmentation](wiki/concepts/promptable-segmentation.md) — SAM核心任务:给任意prompt(点/框/掩码/字)返回合理掩码,歧义就输出3个(整体/部分/子部分)+IoU排序; 让分割能像LLM被prompt组合进下游
- [SAM 数据引擎 · Data Engine](wiki/concepts/sam-data-engine.md) — 模型帮标→数据训模型→模型更强的飞轮,三阶段(辅助手动→半自动→全自动)从零滚出11亿掩码; 前两阶段人推后面自转
- [Inductive Bias](wiki/concepts/inductive-bias.md) — 模型架构里的"祖传家产", 数据少时是宝大数据时是包袱
- [3D Gaussian Splatting](wiki/concepts/gaussian-splatting.md) — 场景=几百万个高斯椭球, splat投影+α混合实时渲染+任意新视角; vs NeRF快且可编辑; "高斯泼溅"LoRA是2D扩散借名模仿非真3D
- [连续 Mesh 连接表示](wiki/concepts/continuous-mesh-connectivity.md) — 不直接生成面索引；每顶点带连续边嵌入，两两分数过阈值连边，三边环恢复三角面，顶点法线决定正反朝向
- [Mesh TokenMerge / TokenSplit](wiki/concepts/mesh-token-merge.md) — 把token轴塞进通道轴再反向摊开；8个标量token→2个query完整手算，解释为什么它比空白Q-Former query更容易重建拓扑
- [体素化 3D RoPE 条件](wiki/concepts/voxel-rope-conditioning.md) — 点云先落粗体素格再写进3D RoPE，抹平训练顶点与推理采样点的密度差；4³玩具格与32³真实设置分开算
- [Mesh 几何质量指标](wiki/concepts/mesh-quality-metrics.md) — Chamfer看平均最近距离、Hausdorff看最坏点；三点集合完整手算，并说明几何距离为0也可能翻面或接错边
- [单阶段检测](wiki/concepts/one-stage-detection.md) — 一次前向直接回归所有框,不先提候选; vs两阶段(R-CNN上千次逐候选分类); 快+看全图,代价定位糙; YOLO开的路
- [Anchor Boxes · 预设框](wiki/concepts/anchor-boxes.md) — 每个位置先摆宽高模板,网络只预测中心与尺寸的相对变化;YOLOv2用sigmoid把中心限在本格
- [维度聚类](wiki/concepts/dimension-clustering.md) — 用1−IOU而非欧氏距离做框宽高k-means;相同相对形状误差不因大框被多罚
- [多尺度检测](wiki/concepts/multi-scale-detection.md) — 一次前向在13×13/26×26/52×52三张特征图直接出框;粗网格管大目标、细网格管小目标;和多尺度训练不是一回事
- [Darknet-53](wiki/concepts/darknet-53.md) — 1×1/3×3卷积+1/2/8/8/4残差块;接近ResNet-152精度但速度约2.1×
- [多标签分类](wiki/concepts/multi-label-classification.md) — 每类独立sigmoid+BCE,同一框可同时是Woman和Person;对照softmax强制互斥
- [Anchor真值分配](wiki/concepts/anchor-truth-assignment.md) — 全局最佳anchor负责框和类;其他高IOU候选忽略,低IOU才当背景,避免监督打架
- [Bag of Freebies / Specials](wiki/concepts/bag-of-freebies-specials.md) — Freebies只增加训练成本不改变推理图;Specials付少量部署延迟换精度,改检测器先分账再选件
- [CSP · Cross-Stage Partial](wiki/concepts/cross-stage-partial-network.md) — 特征分加工支路和旁路,末尾concat融合;减少全部通道重复深加工,组成CSPDarknet53
- [SPP + PAN Neck](wiki/concepts/spp-panet-neck.md) — SPP让同一位置并排看原点/5/9/13四档范围且13×13不变,四路512→concat 2048;PAN再让语义下发、位置回流
- [Spatial-wise vs Point-wise Attention](wiki/concepts/spatial-vs-pointwise-attention.md) — 原SAM每个(h,w)一个权重且全通道共享;YOLOv4改为每个(c,h,w)各自门控,用2通道2×2数值完整对照
- [Mosaic · 四图拼接增强](wiki/concepts/mosaic-augmentation.md) — 四张图随机缩放裁剪后拼成一个训练样本,框坐标同步变换;混上下文并增加小目标
- [CIoU Loss](wiki/concepts/complete-iou-loss.md) — 1−IOU管覆盖、中心距离管偏移、长宽比项管形状;用4×2真值与2×4偏心预测完整算到0.73167
- [可解码视觉表示](wiki/concepts/decodable-vision-representation.md) — 把框/深度/法线/点图编码成模型能生成、benchmark能确定还原的文本或图像;640×480框完整往返
- [颜色图例掩码](wiki/concepts/color-legend-mask.md) — 文本绑定region↔RGB,图像铺像素;200色用最远点采样拉开,也暴露文字实例列表错误向mask传播
- [相机位姿 Token 化](wiki/concepts/camera-pose-tokenization.md) — 四元数/单位平移方向×1000,厘米scale单独编码;u×scale/100还原米制平移
- [Raymap · 每像素一条三维射线](wiki/concepts/raymap.md) — 相机内外参改写成像素对齐的连续图：每像素存射线起点+方向共六维，拆成两张三通道画面，于是"回归相机矩阵"变成"生成一张图"，绕开专用回归头
- [多尺度训练](wiki/concepts/multi-scale-training.md) — 每10 batch在320–608间切输入尺寸;同一权重部署时按速度/精度换挡
- [层级分类 · WordTree](wiki/concepts/hierarchical-classification.md) — 每层兄弟类做softmax,叶子概率沿路径相乘;让狗与细品种标签共存并合并检测/分类数据
- [IOU · 交并比](wiki/concepts/iou-intersection-over-union.md) — 两个框重合度=交集÷并集∈[0,1]; 同时管住位置+大小+长宽比; 置信度目标/NMS去重/mAP命中判定都用它
- [NMS · 非极大值抑制](wiki/concepts/non-max-suppression.md) — 一物多框去重: 按分排序留最高、删和它IOU>阈值的重叠框; 检测推理收尾标配
- [AP / mAP · 检测精度](wiki/concepts/mean-average-precision.md) — AP是某类的精确率—召回率曲线面积,mAP再跨类别平均;用3个真值、4个预测从TP/FP一路算到AP50=0.833,并拆清COCO AP/AP50/AP75三个口径

### 多模态
- [多人音频—区域绑定](wiki/concepts/multi-person-audio-region-binding.md) — L-RoPE 给人物区域和对应音频相近 Label 以分流，人物框定义归属，背景静音轨再明确“这个人不说话”
- [统一多模态生成](wiki/concepts/unified-multimodal-generation.md) — 不为每个视觉任务接head;稀疏答案走文本、稠密答案走图像、语义+像素走混合输出,任务由instruction指定
- [生成转感知 · Generation to Perception](wiki/concepts/generation-to-perception.md) — 生成模型为还原像素已被迫学会纹理/几何/运动/语义；保留这套骨干，用有标签目标改造成深度/法线/分割预测器。关键是分清哪些来自预训练先验、哪些来自后训练适配
- [RGB 任务表示](wiki/concepts/rgb-task-representation.md) — 不给每个任务重做输出头，先把答案编码成 [0,1] 三通道图，同一个 VAE decoder + 同一条 L2 就能通吃；代价是复杂度从 loss/head 搬到了 target formatter（深度要先做尺度归一化+对数压缩）
- [Thinking Tokens / Registers](wiki/concepts/thinking-tokens.md) — 把 padding 槽换成全双向 connector 可读写的上下文寄存器；不是自然语言思维链
- [Contrastive Learning](wiki/concepts/contrastive-learning.md) — 拉近正样本 + 推开负样本, in-batch negatives 白送 N²-N 个负例
- [Zero-Shot Image Classification](wiki/concepts/zero-shot-image-classification.md) — 分类变成"哪句话最配这张图", 类别由文本定义
- [Dual-Tower Architecture](wiki/concepts/dual-tower-architecture.md) — 两个独立 encoder + 末端点积; 推理可缓存, 适合检索

### 世界模型 / 具身 Physical AI
- [网格编址的表面记忆](wiki/concepts/mesh-addressed-surface-memory.md) — 生成的 K/V 存进网格表面小格子,格子按物体自己坐标系编号(⌊T_o(t)x/s⌋+朝向+四档尺寸);物体移动记忆跟着走、玩家间共享、只随表面增长;vs 按时间(KV cache)/按世界位置(3D 缓存)
- [K/V 变换编码](wiki/concepts/kv-transform-coding.md) — 一个 token 全层 K/V(73,728 数)去均值/逐头标准化/投影到 8,192 个主成分/缩方差/FP8,147,456→8,192 字节 = 18 倍,一致性不掉
- [生成式参考渲染](wiki/concepts/generative-reference-rendering.md) — 引擎/模拟器/agent 给粗结构视频,视频模型照着翻拍成照片级;交互要求快(流式、每块 0.5 秒内)+可控(跟多紧可调、颜色不泄漏)
- [色相旋转增强](wiki/concepts/hue-rotation-augmentation.md) — YCbCr 色差平面随机转 θ:颜色全变、亮度和灰度图不变,编码器只能学形状;玫红 (0.8,0.3,0.3) 转 180° → 青 (0.099,0.599,0.599) 亮度同为 0.4495
- [依从强度掺噪](wiki/concepts/adherence-strength-relaxation.md) — z̃=αz+(1−α)ε、t=1000(1−α):形式同流匹配加噪,骨干天然会读;噪声先淹细节后淹布局,α 一路带进蒸馏成推理旋钮
- [隐状态直读像素](wiki/concepts/hidden-state-pixel-readout.md) — 跳过 VAE 解码器,读骨干最后一层 3072 维隐状态(输出投影前),小卷积网络放大 4× 而不是从 192 个数放大 64×;26.7M vs 555M、快 25.7×,上限是被模仿的 VAE
- [往返轨迹的记忆蒸馏](wiki/concepts/palindromic-memory-distillation.md) — 时间缓存缩到 1 块、相机走回文路线,回程只能读记忆;冻结的全历史老师监督 L_SD,λ=0.1 平衡一致与纹理锐度
- [Mixture-of-Transformers · MoT](wiki/concepts/mixture-of-transformers.md) — 每层两套权重(塔): AR token走reasoner塔(理解/因果)、扩散token走generator塔(生成/双向),按模态/任务路由+联合注意力对齐; vs MoE(FFN专家为省算力)/unified-transformer(单套权重); Cosmos 3 发动机
- [World Foundation Model · WFM](wiki/concepts/world-foundation-model.md) — 学"世界接下来怎么变"的大模型,给当前+动作能模拟未来; 当Physical AI训练场/合成数据工厂/策略评估; vs视频生成(要符合物理+可动作控制)
- [Physical AI · 具身智能](wiki/concepts/physical-ai.md) — 在真实世界感知-推理-行动的AI(机器人/自驾),动作后果不可逆+理解与生成耦合,主要靠仿真/合成数据训(sim2real)
- [Pixel-Space Coordinate Field](wiki/concepts/pixel-space-coordinate-field.md) — 不只把相机位姿塞成六个数；在人工 3D 格点与无限远环境球里先渲染出平移视差和旋转方向，再把控制视频与场景 latent 拼给 DiT
- [Sparse Context Forcing](wiki/concepts/sparse-context-forcing.md) — 历史完整 KV 全保留，池化摘要只负责检索；训练阶段随机断开可选远端边，让学生提前适应推理时只读 sink、top-k 与 recent
- [Mixture of Students](wiki/concepts/mixture-of-students.md) — 四次网络调用不变，把粗结构、结构修正和细节收尾固定分给三套 student；增大阶段容量，也付出三套 14B 权重的显存
- [GAN Control Regularization](wiki/concepts/gan-control-regularization.md) — 给真实与 student rollout 加同一噪声，从冻结 teacher 的跨层低频特征判断相机是否走偏，专门补 DMD 容易忽略的整体镜头控制

### Omni / 语音交互
- [Hybrid Text–Audio System Prompt](wiki/concepts/hybrid-text-audio-system-prompt.md) — 先给参考声音，再给角色说明；两段沿时间拼接，正式对话同时受音色与身份控制
- [Temporal–Depth Transformer](wiki/concepts/temporal-depth-transformer.md) — 时间轴每 80 ms 前进一步，帧内小模型再补 8 层 agent 音频码，避免大 Transformer 按 codebook 膨胀 8 倍
- [Audio Codebook Delay](wiki/concepts/audio-codebook-delay.md) — 文字/语义码先走，声学细节晚一帧补齐，用固定 80 ms 等待换更清楚的条件依赖
- [Full-Duplex-Bench Metrics](wiki/concepts/full-duplex-bench-metrics.md) — TOR 在停顿/附和测试里要低、在顺滑接话/被打断测试里要高；再看附和频率、JSD 与响应延迟
- [Thinker–Talker](wiki/concepts/thinker-talker.md) — 想的(语义文本)和说的(渲染音频codes)分两路解耦; Talker 吃 Thinker 中间层条件
- [Multi-Token Prediction](wiki/concepts/multi-token-prediction.md) — 同帧并行预测多层 RVQ codebook, 避免 8 倍序列膨胀; 共享主体+轻量 adapter
- [Modality Projector](wiki/concepts/modality-projector.md) — 两层 MLP 把冻结编码器特征翻译进 LLM 隐空间占位符, 小投影撬动大编码器
- [双人动作交错排列](wiki/concepts/dyadic-motion-interleaving.md) — 每帧按 A→B 排双方身份与动作码，让 causal self-attention 同时学单人部位协调、同帧反应和跨帧历史
- [语音—动作时间对齐 RoPE](wiki/concepts/time-aligned-speech-motion-rope.md) — 扁平 token 先除以每帧长度还原真实帧，使同一动作帧的所有部位按共同时间坐标读取同频语音
- [Rolling Flow Matching](wiki/concepts/rolling-flow-matching.md) — 多个片段以不同 flow time 同时推进，每个实时 tick 输出完成的队首并在队尾加入新噪声
- [Rolling Cross-Attention](wiki/concepts/rolling-cross-attention.md) — 动作片段随队列前移并反复读取新语音状态，用固定缓冲获得局部前后文
- [FLAME 面部动作](wiki/concepts/flame-facial-motion.md) — 用表情、姿态、下巴和眼睛参数控制三维脸，动作模型输出控制量，renderer 才生成像素
- [World–Event Decomposition](wiki/concepts/world-event-decomposition.md) — 把长期不变的场景、角色和音色留在世界 W，只让事件流记录何时、谁、发生什么；不是显式 3D 物理状态
- [Block-Causal Attention](wiki/concepts/block-causal-attention.md) — 同一时间块内并行互看，后块只看自己和过去；把音视频 GPU 并行与实时因果约束放进同一张 mask
- [Thinker–Performer Streaming](wiki/concepts/thinker-performer-streaming.md) — Thinker 管因果状态/KV，Performer 用多卡生成更耗算力的音视频 latent；流水重叠让 160 ms 节拍与约 200 ms 信号延迟可以同时成立

### 强化学习 / 对齐
- [对数 · 把乘除变成加减](wiki/concepts/logarithms.md) — 从 log₂8=3 的指数定义讲起；外加内乘、外减内除、系数进指数、换底公式、不能拆 log(x+y)，再接回 GSPO 的 exp(mean(log ratio))
- [PPO 家族总览](wiki/topics/ppo-grpo-gspo.md) — PPO→GRPO→Dr.GRPO/DAPO→GSPO；共同训练循环、统一公式与同一组数字手算
- [RL 直觉打底](wiki/concepts/rl-for-llm-people.md) — 给懂 LLM 不懂 RL 的人: policy/rollout/advantage/KL/loss 走势全翻译成自回归术语 (含 loss 函数走势对照图)
- [Policy Gradient](wiki/concepts/policy-gradient.md) — RL 的基础: 用 reward 当 loss 权重直接 gradient ascent, 步子大就崩
- [Clipped Surrogate Objective](wiki/concepts/clipped-surrogate-objective.md) — PPO 核心的一行 clip, 软性 trust region
- [Advantage Function](wiki/concepts/advantage-function.md) — A = Q - V, "比平均好多少" 比 raw return 信号稳得多
- [Actor-Critic](wiki/concepts/actor-critic.md) — 一个动手(actor)一个打分(critic), clip 只是 actor 那半; critic 共享 CNN 用监督回归估 V
- [GAE](wiki/concepts/gae.md) — 优势的"惊讶值加权和", γλ 相乘衰减, λ 在"稳但偏 ↔ 准但抖"间插值
- [Entropy Regularization](wiki/concepts/entropy-regularization.md) — 完整 loss 第三项, 花钱买探索防过早笃定撞死
- [RLHF](wiki/concepts/rlhf.md) — SFT → reward model → PPO 三步, 把人类排序偏好变成 LLM 训练信号
- [on-policy vs off-policy](wiki/concepts/on-policy-vs-off-policy.md) — on-policy=学当前策略自己刚生成的(准但贵,旧数据即过期); off-policy=学别的策略/旧数据(省但分布错位); 重要性采样π/μ纠偏(裸平均5.5→纠偏2.8), 差太远比率爆方差→PPO clip限小步; SFT拿外部数据=off-policy, GRAPE选合身=拉回on-policy
- [GRPO](wiki/concepts/grpo.md) — 不训 critic；同题采 G 条回答，用组内相对 reward 当 advantage，保留 PPO 的 token ratio 与 clip
- [Per-Frame GRPO](wiki/concepts/per-frame-grpo.md) — 把组相对 reward 保留到视频时间分区；哪一秒坏手/不同步，哪一秒承担负 advantage，不再由整段平均分掩盖
- [一致性采样步当策略 · CM-GRPO](wiki/concepts/consistency-kernel-policy.md) — 一致性一步"猜端点再加噪"天然是高斯核 N(α_s x̂_θ, σ_s²I)，直接当策略做 GRPO；梯度 −Âα_s(ẑ−μ)/σ_s² 用 sg 回归实现（与 DMD 同模子）；不用 Flow-GRPO 的 ODE→SDE 辅助噪声，σ/β 免调；KL 有闭式但本文未用
- [Dr.GRPO](wiki/concepts/dr-grpo.md) — 保留减组均值，去掉除组标准差和除回答实际长度，修正题目难度与长度偏置
- [DAPO](wiki/concepts/dapo.md) — 长 CoT 的四项配方：Clip-Higher、Dynamic Sampling、token 级 loss 汇总、超长软惩罚
- [GSPO](wiki/concepts/gspo.md) — 沿用组相对 advantage，把重要性比率与 clip 从 token 级提升到整条序列，稳定 MoE RL
- [DPO · 直接偏好优化](wiki/concepts/direct-preference-optimization.md) — 跳过奖励模型+PPO, 拿赢/输成对样本当sigmoid二分类直接对齐(隐式奖励=β·log(πθ/π_ref)); 坑: 只看"赢减输"差→模型会把赢输一起压低凑差距(策略发散); Krea STPO加辅助损失顶住赢家
- [测试时训练 TTT](wiki/concepts/test-time-training.md) — 推理时对当前这道题用无监督辅助损失临时调参(只动LoRA)再答、答完复位; 区别于不改权重的ICL; ReLAT用"重建输入"当辅助损失(N=16步,lr2e-5)
- [潜在推理](wiki/concepts/latent-reasoning.md) — 把推理中间步从语言CoT压成K个连续潜在向量当条件,省token但不透明; 开环风险:生成完没人验是否还忠于原问题,漂移会传下去(ReLAT补闭环)
- [重建即保真](wiki/concepts/reconstruction-as-fidelity.md) — 检查中间表示忠不忠于输入不必有标签,只问"能否重建回输入";必要非充分(重建错一定丢信息,重建对≠答案对)→当过滤器拦跑偏潜在; 自编码母题
- [可微思考表示](wiki/concepts/differentiable-thought-representation.md) — 选token的argmax不可导→对logits做softmax得α、取期望嵌入ê=αᵀW_emb(各token嵌入加权混合),留在嵌入空间又可微让梯度反传; Gumbel-softmax近亲
- [困惑度 Perplexity](wiki/concepts/perplexity.md) — exp(平均每token负对数概率)=等效分支数,越低模型越觉自然; 逐token几何平均=已按长度归一,公平比不同长度回答; GRAPE用它给候选排序; PPL=exp(平均交叉熵)
- [分布对齐 SFT](wiki/concepts/distribution-aligned-sft.md) — 微调数据好坏是相对模型说的: 选贴合目标模型分布(给高概率/低困惑度)的回答而非绝对最强,少把模型从预训练底子拽走; on-policy>off-policy同源; 纯自产会塌缩故选外部多样(GRAPE)

### Agent 记忆
- [Deep Research](wiki/concepts/deep-research.md) — 派会上网的研究员: 拆问题→规划→多轮搜读→核对→带引用报告; 4 根轴(脑子/工具/规划/可信)拆任何深度研究系统
- [ReAct](wiki/concepts/react-loop.md) — 想一步→动一下→看结果, agent 用工具的最小循环; vs Planner-Executor 先规划后执行
- [Memory Stream](wiki/concepts/memory-stream.md) — 所有观察按时间存成一条流，带重要性评分
- [Agent Reflection](wiki/concepts/agent-reflection.md) — 碎片观察 → 高层认知，定期提炼
- [Retrieval Scoring](wiki/concepts/retrieval-scoring.md) — 时近度 × 重要性 × 相关性 三维排序
- [Virtual Context Management](wiki/concepts/virtual-context-management.md) — context 当 RAM，LLM 自己 function call 调度记忆
- [Action Chunking](wiki/concepts/action-chunking.md) — 看一眼预测多步动作; 慢感知喂快控制 + 更连贯少累积误差; 机器人 VLA / Lumine 通用
- [Imitation Learning](wiki/concepts/imitation-learning.md) — 行为克隆抄专家演示, 不试错不要 reward; 对照 RL; 软肋是误差累积(distribution shift)

### LLM API 安全
- [认证加密 AEAD](wiki/concepts/authenticated-encryption.md) — 既给内容上锁，也认证不加密的 user/session/version 上下文；密文真实不等于使用场景合法
- [推理信封重放](wiki/concepts/reasoning-envelope-replay.md) — 不改合法 envelope，只把它搬到另一 session、user 或 model；重放与篡改是两类问题
- [推理轨迹蒸馏](wiki/concepts/reasoning-trace-distillation.md) — 不只给学生最终答案，还把老师的中间解法当 next-token 监督；监督更密，也会继承冗余与敏感信息
- [隐藏提示注入](wiki/concepts/hidden-prompt-injection.md) — 恶意意图藏进用户与普通文本扫描器都看不见、但后续模型会读取的 opaque state

### 共享基础设施
- [分布式训练并行](wiki/concepts/distributed-training-parallelism.md) — FSDP2/HSDP切模型状态、TP切单层矩阵、CP/Ulysses切长序列；4卡数字例把三种切法和通信代价分开
- [Head Parallel · 按头分片](wiki/concepts/head-parallel.md) — 每卡固定负责几个头,跨卡只换头切片(∝N·H、形状静态可预分配);分层版 IB 换激活、NVLink 全分片专家
- [Muon 优化器](wiki/concepts/muon-optimizer.md) — 动量矩阵奇异值全拉成 1 再更新;切法决定结果,MagiMuon 按头×专家分批
- [Activation Checkpointing](wiki/concepts/activation-checkpointing.md) — 少存中间激活、反向时重算；与写盘恢复 checkpoint 彻底分开
- [GPU Kernel 与编译](wiki/concepts/gpu-kernels-and-compilation.md) — kernel启动、torch.compile融合、CUDA Graph重放、AOT预编译；cuDNN/Flash/Flex/NATTEN各在什么位置
- [训练 Checkpoint 与恢复](wiki/concepts/training-checkpointing-and-recovery.md) — 权重+优化器+数据游标怎样存；异步保存、MTBF/MTTR与存档间隔的进度账
- [大规模数据管线](wiki/concepts/large-scale-data-pipelines.md) — 媒体/元数据/执行三层；Lance/Parquet/PostgreSQL/Ray、租约心跳、SKIP LOCKED与原子提交
- [GPU 集群调度](wiki/concepts/gpu-cluster-scheduling.md) — Kueue整组准入、Kubernetes放Pod、Virtual Kubelet外溢；128卡任务为什么不能先开120卡
- [GPU 互联与集合通信](wiki/concepts/gpu-interconnects-and-collectives.md) — PCIe/NVLink/InfiniBand是路，NCCL是通信库，all-gather/reduce-scatter是搬法
- [模型服务栈](wiki/concepts/model-serving-stack.md) — PyTorch/TensorRT/vLLM/vLLM-Omni分层；CFG parallel、Cache-DiT、CPU offload和FP8分别解决什么
- [读懂 2×2 矩阵](wiki/concepts/reading-2x2-matrices.md) — 两列=x/y基向量落到哪; 单位方块→两列张成的平行四边形, det=它的面积; 缩放(对角)/旋转(列正交等长)/错切(一列没动)一眼分辨; 任意矩阵=转→缩→转(SVD); 三面板手算图
- [矩阵的秩 · rank](wiki/concepts/matrix-rank.md) — 一个变换"真正有几个独立旋钮"; 低秩=冗余可压(拆成两个瘦矩阵); LoRA/SVD/PCA/注意力瓶颈背后同一件事
- [特征向量 / 特征值](wiki/concepts/eigenvector.md) — 被矩阵作用后"只缩放不转向"的方向 Wv=λv; 怎么手算(特征方程 det(W−λI)=0 全程); 特征分解 W=QΛQ⁻¹; SVD 的地基
- [SVD · 奇异值分解](wiki/concepts/svd.md) — 接特征向量: 看 WᵀW 特征向量推广到任意矩阵; W=UΣVᵀ 入方向/拉伸/出方向(U≠V); σ=√特征值; 截断前r个=最佳低秩近似; PCA/压缩/LoRA 根
- [点积与投影](wiki/concepts/dot-product.md) — a·b=Σaᵢbᵢ=|a||b|cosθ, 衡量"方向多一致+多长"; 注意力分数/检索打分/矩阵乘的最小积木; 投影=影子长度
- [Softmax · 温度](wiki/concepts/softmax.md) — 一组实数压成和为1的概率(exp再归一); 可导的软argmax; 温度T调软硬(小→尖锐接近argmax/大→平); 注意力权重和采样都用
- [协方差 / 多元高斯](wiki/concepts/covariance-gaussian.md) — 协方差矩阵=数据散成的椭圆; 它的特征向量=椭圆轴=PCA主成分(又是同一条轴); 手算"点躺一条线→协方差秩1"; N(μ,Σ)
- [熵 / KL 散度](wiki/concepts/entropy-kl.md) — 熵=平均多不确定(−Σplogp); KL=用错分布Q描述P多花的惊讶=交叉熵−熵, ≥0且不对称; 手算公平/偏硬币
- [梯度 / 反向传播](wiki/concepts/gradient-backprop.md) — 梯度=往哪调参数loss变多少(指上坡最陡)→沿负梯度下山; backprop=链式法则从loss往回一层层算+复用; 手算一步SGD; 连乘→消失/爆炸
- [范数 / 正则化](wiki/concepts/norm-regularization.md) — L2=直线长度/L1=街区距离; 正则=罚权重别太大防过拟合; L2(weight decay)均匀缩小/L1逼稀疏(角在轴上); 手算‖[3,4]‖
- [条件概率 / 贝叶斯](wiki/concepts/bayes-probability.md) — 链式法则P(x1)P(x2|x1)…=LM逐token; 贝叶斯翻转条件用观测更新信念; 手算医学检验"阳性≠有病"(1%患病率+99%准→真患50%)
- [LoRA](wiki/concepts/lora.md) — 冻底模只训低秩小增量 ΔW=BA; 几十MB加个技能、可插拔; PEFT, 文生图社区标配
- [AI 服务器内存层级](wiki/concepts/ai-memory-hierarchy.md) — HBM/LPDDR5X-SOCAMM/DDR5/CXL/光互连 的"快但小↔慢但大"阶梯; "NVIDIA 砍内存"砍的是哪层 + 为何走向池化光互连
- [量化 · WxAy](wiki/concepts/quantization.md) — 少比特存数字; W8A8(权重激活都INT8)让矩阵乘跑INT8提速; 激活离群值靠 SmoothQuant 搬给权重
- [KV Cache](wiki/concepts/kv-cache.md) — 流式推理的内存账本
- [Prefill / Decode](wiki/concepts/prefill-decode.md) — LLM 推理两阶段
- [无限时程解码 · 分块预填+边界页 KV 复用](wiki/concepts/unlimited-horizon-decoding.md) — 每步算得省≠显存放得下:文档切重叠 1 页的 chunk 顺序跑,复用重叠页视觉 KV 和上一段末尾文本 KV 保续接,释放非活跃 chunk;百页级峰值 KV 47.00→1.77GB、吞吐 360→1,315 TPS
- [VAD](wiki/concepts/vad.md) — 判断用户是否说完的传统语音启发式
- [Bitter Lesson](wiki/concepts/bitter-lesson.md) — 可 scale 的学习系统长期吃掉手写规则

## Threads · 开放问题

- [Open Questions](wiki/threads/open-questions.md) — 这次 ingest 后还想搞清楚的问题清单
- [Fish Speech GRPO Determinism Question](wiki/threads/fish-speech-grpo-determinism-question.md) — RL 训练和推理 kernel 不一致时怎么处理

## Raw 源 · 已 ingest

- `raw/interaction-models-zh.html` — TML interaction models 中文讲解版
- `raw/fish-speech/` → 软链到本地 clone
