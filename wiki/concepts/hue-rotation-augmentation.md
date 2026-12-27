---
name: hue-rotation-augmentation
type: concept
sources: [pixrenderer]
updated: 2026-12-29
---

# 色相旋转增强 · 训练时乱转颜色，让编码器只学形状

## 一句话

在 YCbCr 的色差平面上随机转一个角度：颜色全变，亮度和灰度图都不变。

## 直觉

语义分割图里"车是红的"只是标注工具的配色。如果编码器每次看到的车都是红的，它就会把"红"当成车的一部分编进去，渲染器于是把车也画成红的。

办法是让颜色和内容之间没有稳定关系可学：每段训练数据换一套颜色。就像教小孩认形状时，每次都换不同颜色的积木，他就不会以为"三角形 = 红色"。

换颜色有两个约束：亮度不能动（亮暗交界本身就是边缘），灰度图不能动（深度图、线稿没有颜色，不该被改）。直接打乱 RGB 通道会改亮度；在 YCbCr 里转色相两条都满足。

## 怎么做的

BT.601 把 RGB 拆成亮度和两个色差：

\[ Y=0.299R+0.587G+0.114B,\quad \mathrm{Cb}=-0.168736R-0.331264G+0.5B,\quad \mathrm{Cr}=0.5R-0.418688G-0.081312B \]

- \(Y\)：亮度，三个权重之和为 1。
- \(\mathrm{Cb},\mathrm{Cr}\)：色差，每行系数之和为 0，所以灰色（\(R=G=B\)）得 0。

把 \((\mathrm{Cb},\mathrm{Cr})\) 当成平面上的点，绕原点转 \(\theta\)，\(Y\) 不动：

\[ \begin{bmatrix}\mathrm{Cb}'\\ \mathrm{Cr}'\end{bmatrix}=\begin{bmatrix}\cos\theta&-\sin\theta\\ \sin\theta&\cos\theta\end{bmatrix}\begin{bmatrix}\mathrm{Cb}\\ \mathrm{Cr}\end{bmatrix},\qquad \theta\sim\mathcal U(-\pi,\pi) \]

- 到原点的距离（饱和度）不变，角度（色相）变了。
- 灰色在原点上，怎么转都还是原点。
- 转完用逆变换 \(R=Y+1.402\,\mathrm{Cr}'\)、\(G=Y-0.344136\,\mathrm{Cb}'-0.714136\,\mathrm{Cr}'\)、\(B=Y+1.772\,\mathrm{Cb}'\) 回到 RGB，超出 0–1 的截断。

PixRenderer 对 85% 的训练片段做这个旋转，再交给自己训的结构编码器。

## 数字例子

玫红色 \((0.8,0.3,0.3)\)，转 180°：

1. \(Y=0.299\times0.8+0.587\times0.3+0.114\times0.3=0.4495\)；\(\mathrm{Cb}=-0.0844\)；\(\mathrm{Cr}=0.25\)。
2. \(\cos180^\circ=-1,\ \sin180^\circ=0\)，旋转矩阵是 \(-\mathbf I\)：\((\mathrm{Cb}',\mathrm{Cr}')=(0.0844,-0.25)\)。
3. 回 RGB：\(R=0.4495+1.402\times(-0.25)=0.099\)，\(G=0.4495-0.344136\times0.0844-0.714136\times(-0.25)=0.599\)，\(B=0.4495+1.772\times0.0844=0.599\)。玫红变青色。
4. 验亮度：\(0.299\times0.099+0.587\times0.599+0.114\times0.599=0.4495\) ✓。

灰色 \((0.5,0.5,0.5)\)：\(\mathrm{Cb}=\mathrm{Cr}=0\)，转完还是 \((0.5,0.5,0.5)\) ✓。

效果（PixRenderer 表 4 / 表 9）：同一个自训编码器，不加增强颜色泄漏 40.94，加了 38.70；用 Wan 3D VAE 编码是 44.50。

## 链接

- [[pixrenderer]] · 结构编码器的训练增强
- [[generative-reference-rendering]] · 颜色泄漏是这类任务的老问题
- [[video-vae]] · VAE 潜变量把颜色和几何搅在一起
