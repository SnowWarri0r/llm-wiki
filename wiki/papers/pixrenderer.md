---
name: pixrenderer
type: paper
source: arXiv 2612.41443 全文（arxiv.org/html/2612.41443）+ 开源代码 github.com/Enderfga/PixRenderer
upstream: https://arxiv.org/abs/2612.41443
ingested: 2026-12-29
authors: "Guian Fang, Dongyue Lu, Shengju Qian, Hanlin Chen, Dixuan Lin, Junchao Huang, Lutao Jiang, Yuchao Gu, Xin Wang, Mike Zheng Shou · arXiv 2612.41443（2026-12）· 项目页 enderfga.cn/PixRenderer · 代码权重数据开源"
year: 2026
---

# PixRenderer · 不要 VAE 的流式参考渲染器

要解决的问题：游戏引擎、模拟器、写代码的 agent 能很快搭出会动的世界，但画面是灰盒子、语义色块、深度图。生成式参考渲染（[[generative-reference-rendering]]）让视频模型照着这些结构参考实时"翻拍"成照片级视频。交互用要快（每块马上出、单卡显存低）、要可控（参考精细度差异大，跟多紧要可调，色块颜色不能漏进画面）。现有渲染器两头的 3D VAE（[[video-vae]]）两样都拖：输入端编码慢、颜色泄漏；输出端蒸馏到 4 步后解码比去噪还慢。

## 一句话

**推理时两头的 3D VAE 都不要：输入端用训练时乱转色相的 5.47M 因果卷积编码器 + 按 α 掺噪的结构潜变量 + 结构 token 每块只算一遍；输出端直接读冻结骨干最后一步的隐状态，用 26.7M 的 2D 卷积 + 时间融合解码器出 720p。同骨干同数据的对照版总分持平（60.38），单卡快一倍、显存 39→21 GiB。**

## 核心设计

1. **底座**：Wan2.2-TI2V-5B（DiT 宽 3072、30 层；VAE 每 4 帧×16×16 像素一格、48 通道；每 2×2 格一个 token）。1280×704 每潜变量帧 880 token，每块 12 帧 = 3 潜变量帧。缓存 9 个最近 + 3 个锚点潜变量帧（[[kv-cache]]、[[block-causal-attention]]）。
2. **色相旋转编码器**（[[hue-rotation-augmentation]]，附录式 4）：BT.601 YCbCr 里把 (Cb,Cr) 随机转 θ~U(−π,π)，85% 片段；亮度不变、灰度图不变。编码器 = 4×4 pixel unshuffle + 两级时空下采样（64/128/256）→ 48 通道潜变量网格，因果卷积带小缓存。表 9：149.6M/404.9 ms/泄漏 39.78（Wan VAE）vs 5.47M/14.8 ms/32.68。
3. **依从强度 α**（[[adherence-strength-relaxation]]，式 1）：z̃_S = α z_S + (1−α) ε_S，t_S = 1000(1−α)，α∈[0.25,1]。形式就是流匹配的加噪插值，骨干当普通加噪潜变量读；t_S 作为结构 token 自己的时刻输入。四阶段一直随机抽 α，4 步学生保留它当推理旋钮。低 α 时对稠密几何做粗化（涨大或马赛克）。
4. **序列与一遍式 KV 缓存**：[R, z̃_S(α), X_t]，EchoRoPE 帧对齐（同帧结构/视频 token 坐标相同，R 在第 0 帧）；角色嵌入分"第一帧续写 / 风格参考"（代码共 6 种角色）。遮罩：R 只看自己，结构看 R 和本块结构，视频看全部 → 结构 K/V 在 4 步内不变，每块只算一遍（本页换算约省 43% token 次）。
5. **读隐状态**（[[hidden-state-pixel-readout]]）：s_last = 最后一步、最后一块、输出投影前的 3072 维隐状态；输出投影压到 192 个数（16×），VAE 要放大 64× 才到 12,288 个像素值，隐状态只需 4×。骨干全冻结，不改蒸馏轨迹，只在最后一步读。
6. **2D 卷积解码器**（代码）：LayerNorm + Linear 3072→8192（4 帧×8×8×32 通道）→ 拼成 176×320 → 3×3 卷积 + 残差块跨 token 混合（消块缝）→ 时间融合 → 两级 2× 双线性 + 卷积 → 704×1280 RGB。参数 26,744,246，94% 在第一层线性。
7. **时间融合**（代码写法）：f_k = c_k + g_k ⊙ A(W(c_{k−1}, u_k) − c_k)，(u_k, g_k) = M(c_k, c_{k−1})；运动场限 ±24 特征像素，首帧门为 0；跨潜变量帧传缓存。表 5：去掉融合 E_warp 8.28→17.02，交界清缓存 11.92，去运动 8.78。
8. **解码器训练**（式 2）：L1 + 0.045·LPIPS 对着同轨迹 3D VAE 解码 D(ẑ0)，不对原视频（4 步生成和原片纹理有出入，对原片学会糊）；配对数据由 FlashVSR+ 开源片段跑冻结模型得到。上限即 VAE。
9. **四阶段训练**：①双向 + 第 12 块对齐 DINOv3；②改块因果；③rank-256 LoRA 预测平均速度压到 4 步（时刻 1→0.913→0.733→0.143→0）；④冻结编码器，DMD（[[dmd-distillation]]）在自己推演上训，critic:student = 5:1（[[chunk-wise-self-forcing]]）。数据 55:30:15 稠密:稀疏:无结构；70% 真第一帧 / 30% 外部外观图。
10. **老师引导**（式 3，[[classifier-free-guidance]]）：v̂ = v_{¬c,S} + w_c(v_{c,S} − v_{¬c,S}) + α w_s (v_{c,S} − v_c)，w_c=3、w_s=0.5；老师永远读干净 S，只把结构项乘 α。表 10：w_s 越大越贴代理动作但身份掉。

## 结果

- 表 4（一次换一件）：泄漏 44.50→40.94（换编码器）→38.70（加色相增强）；FPS 3.06→5.83、显存 38.07→21.34（换解码器）；总分全程 1 分内。
- 图 2：一块 4.30→2.06 s，响应 3.94→1.71 s（2.3×）；两卡 FP8 + SageAttention + 首块 4 步后续 3 步 + 4+3 缓存 = 25.65 FPS。
- 解码器：25.7× 快于 Wan VAE（1932.2→75.1 ms），PSNR 27.82 最高、E_warp 8.28 最低，LPIPS 0.1545 仍逊 VAE 0.1390；Seam32 −0.40 vs FastFrames 式 +45.68。
- WorldDraft 流式 5B：60.38 vs EdenLive 49.27；33B SolarRenderer 64.11 但泄漏 78.91。
- PROWBench 长推演 58.56 vs EdenLive 48.64、榜单最高 52.50。体型冲突头身比误差 0.0733 vs EdenLive 0.1861（对照版 0.0764，鲁棒性主要来自训练）。
- 迁移到 EdenLive：2k 步 PSNR 22.61→36.93；4K 精修 45.34M→4.71M 解码器，180.2→124.3 ms/帧。

## 排雷

VAE-free 仅推理；编码器不是小 VAE；"同画质"=总分相同；实时要两卡；体型鲁棒靠训练；33B 总分更高；读隐状态非首创（FastFrames）。

## 链接

- [[generative-reference-rendering]] · 这类任务
- [[hue-rotation-augmentation]] · 输入端去颜色
- [[adherence-strength-relaxation]] · α 旋钮
- [[hidden-state-pixel-readout]] · 输出端去 VAE
- [[video-vae]] · 被拆掉的部件
- [[kv-cache]] · 一遍式结构缓存
- [[block-causal-attention]] · 分块因果
- [[dmd-distillation]] · 阶段 4
- [[classifier-free-guidance]] · 式 3
- [[chunk-wise-self-forcing]] · 在自己推演上训
- [[flow-matching]] · 式 1 的来路
- [[teacher-forced-anyflow]] · 平均速度 / 时刻表
- [[m2r]] · 同期另一种"拿 VAE 开刀"（重训 FastVAE）
- [[lynnreal-omni]] · 轻量解码器蒸馏
