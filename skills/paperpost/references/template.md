# Template

Use the first part for post responsibilities. Use the final SDQ example for concrete shape, style, density, and section scale.

## File

- Prefer the paper nickname, such as `SDQ.md`.

## Frontmatter

- Hugo metadata for date, title, description, author, tags, and pinned status.
- Keep `author: MTandHJ`, `draft: false`, and `pinned: false` unless the user says otherwise.
- Reuse tags from `references/tags.md` when possible; report any new tags.
- Do not invent venue, year, PDF URL, code URL, author list, or paper claims.

## Sections

the relevant prior work or empirical observations to motivate 

- `研究背景`: Introduce the problem setting and define the notation necessary to understand the rest of the note. Whenever possible, cite existing posts that already explain the relevant background concepts, rather than repeating the same material in full.
- `核心思想`: Present the paper in a clear and logical manner. Clearly introduce the central problem and key challenges, explain how they are established empirically or theoretically, and clarify why prior work cannot adequately address them, then systematically describe the overall method and highlight the main contributions (those that differ from prior work or are critical to addressing the main problem). Move complex technical extensions to the `附录` and nonessential implementation details `关键洞察` to ensure a smooth presentation.
- `关键洞察`: Cover important details that are intentionally omitted from `核心思想` to preserve the clarity and continuity of the main exposition. These may include implementation details, design choices, subtle technical considerations, and particularly noteworthy experimental observations, results, or conclusions.
- `继往开来`: Explain the significance of the work in the broader research trajectory. In particular, discuss how it addresses limitations or unresolved problems in prior work, and how its ideas, techniques, or findings may influence or inspire subsequent research.
- `附录`: Optional. Include proofs, derivations, auxiliary concepts, and other technical details that are omitted from `核心思想` to keep the main narrative concise and readable.
- `参考文献`: Required. List all referenced works using the same HTML list format as the provided example.

## Markdown Rules

- Insert a blank line before and after every display formula block.
- Keep formulas on a single line whenever possible; otherwise, Hugo may fail to render them correctly.
- Use standalone `$$` lines to delimit display formulas.
- Within formulas, add spaces around comparison operators, such as `i < j` and `x > 0`, to prevent Markdown/Hugo from interpreting them as HTML tags.


## Example

Use this as the main style example for paper posts: concise, bullet-first, focused on a few key mechanisms and judgments rather than exhaustive coverage.

```markdown
---
date: "2026-09-13"
draft: false
title: "Structure Diffusion Quantization: Learning Stable Coarse-to-Fine Semantic IDs for Generative Recommendation"
description: "SDQ, 图扩散连续视角下的离散向量量化"
author: MTandHJ
tags:
  - Paper
  - Generative
  - Residual
  - Vector Quantization
  - Graph Diffusion
  - Theoretical
  - 2026
pinned: false
---

## 研究背景

- (**Generative Recommendation**) [生成式推荐](/posts/tiger/) 模仿 Large Language Models (LLMs), 采用自回归的方式进行推理和预测. 然而, 不同于语言天然的"原子性"和"组合性", 推荐场景下用户和商品如何通过 "token" 进行组合和表示是一个尚无定论的问题: 单纯利用文字 (比如商品标题) 往往难以充分表征对应的用户/商品.

- (**Vector Quantization**) [向量量化](/posts/vq-vae/) 则提供了将向量 $\bm{x} \in \mathbb{R}^d \rightarrow s \in \mathbb{N}$ 的映射工具, [残差量化 (RQ-VAE)](/posts/rq-vae/) 则实现了 $\bm{x} \in \mathbb{R}^d \rightarrow \underbrace{(s_1, s_2, \ldots, s_K)}_{\text{SID}}$, 所得 SID 通过有序的离散编码组合来代表某个 item. [TIGER](/posts/tiger/) 等主流生成式推荐方法普遍采用残差量化的初衷是希望 $s_1 \rightarrow s_2 \cdots \rightarrow s_K$ 有一个层次递进的过程, **即靠前的编码吸收向量 $\bm{x}$ 中的主要粗粒度信息, 靠后的编码吸收细粒度信息**.

- (**符号说明**)
    - $\mathcal{V}$: item 集合;
    - $\bm{h}$: semantic embedding;
    - $\bm{x} = f(\bm{h}) \in \mathbb{R}^d$: 经过 encoder $f(\cdot)$ 之后的低维向量表示;
    - $\hat{\bm{h}} = g(\ldots)$: 经过 decoder $g(\cdot)$ 重建的语义向量表示;
    - $\mathbf{H}, \mathbf{X}$: 相应的矩阵形式;
    - $\mathbf{C} \in \mathbb{R}^{M \times d}$: 码本 (codebook), 其中每一行 $\bm{c}$ 表示 code vector;
    - $\mathbf{A} \in \mathbb{R}^{|\mathcal{V}| \times |\mathcal{V}|}$: item-item 矩阵, 本文采用共现矩阵;
    - $\tilde{\mathbf{A}} = \mathbf{D}^{-1/2} \mathbf{A} \mathbf{D}^{-1/2}$: 对称归一化后的邻接矩阵;
    - $\tilde{\mathbf{L}} = \mathbf{I} - \tilde{\mathbf{A}}$: 拉普拉斯矩阵;

## 核心思想

![20260913143137](https://raw.githubusercontent.com/MTandHJ/blog_source/master/images/20260913143137.png)

- (**Residual Quantization**) 将残差初始化为 $\bm{r}_1 = \bm{x}$, 残差量化将 item 的向量表示 $\bm{x} \in \mathbb{R}^d$ 按照如下方式逐步编码:

    $$
    \tag{1}
    \bm{r}_{k+1} = \bm{r}_k - \Pi(\bm{r}_k; \mathbf{C}_k), \quad \Pi(\bm{r}_k; \mathbf{C}_k) := \underset{\bm{c}_s \in \mathbf{C}_k}{\text{argmin}} \|\bm{r}_k - \bm{c}_s\|.
    $$

    即残差量化的每一阶段都尽可能地利用码本 $\mathbf{C}_k$ 中的向量来表征残差 $\bm{r}_k$, 并更新残差用于下一阶段. 组合每一阶段所得的编码索引, 即为该 item 所对应的 SID (Semantic ID) $(s_1, s_2, \ldots, s_K)$.

- (**问题**) 残差量化虽然在形式上非常匹配生成式推荐, 但是存在两个核心问题:
    1. **层次性:** 生成式推荐普遍采用残差量化, 是希望实现"编码信息由粗到细"的愿景, 然而残差量化的机制并不能给出理论保证.
    2. **稳定性:** 作者在复现 RQ-VAE 及其变种时发现, 残差量化方法由于其本身的离散特性, 训练不够稳定, 表现为对初始化极度敏感, 且往往需要大量迭代才能收敛.

- (**Dirichlet Energy**) 作者首先希望找到一个工具来刻画量化过程中的编码粒度. 对于推荐而言, 粒度的概念应该是跨 item 的, 一般来说, 我们希望 $(s_1, s_2, s_3, \textcolor{red}{s_4})$ 和 $(s_1, s_2, s_3, \textcolor{blue}{s_4'})$ 代表两个极为相似的 items, 因为它们共享了较长的前缀. 换言之, 我们希望"相似"的 items 的残差向量应该彼此更为接近, 从而编码更为接近. 利用 Dirichlet Energy 可以刻画:

    $$
    \tag{2}
    \mathcal{E}(\mathbf{X}) := \text{Tr}(\mathbf{X}^T \tilde{\mathbf{L}} \mathbf{X}) =\frac{1}{2} \sum_{i, j \in \mathcal{V}} w_{ij} \left\|\frac{\bm{x}_i}{\sqrt{d_i}} - \frac{\bm{x}_j}{\sqrt{d_j}} \right\|_2^2.
    $$

    $\mathcal{E}(\mathbf{X})$ 越**小**, 则表示相似的 items 的向量表示越**接近**. 
    
- (**能量的操纵**) [Graph Diffusion](/posts/grand/) 是图社区中广为使用的一项技术, 通过下列前向 (反向) 扩散可以促使 $\mathcal{E}$ 降低 (恢复):

    $$
    \begin{align*}
    \text{Forward:}\: & \mathbf{X}(t_1) = \Phi_{t_0 \rightarrow t_1} (\mathbf{X}(t_0)) := \mathbf{X}(t_0) - \int_{t_0}^{t_1} \tilde{\mathbf{L}} \mathbf{X}(\tau) \mathrm{d}\tau, \\
    \text{Backward:}\: & \mathbf{X}(t_0) = \Phi_{t_1 \rightarrow t_0} (\mathbf{X}(t_1)) := \mathbf{X}(t_1) + \int_{t_0}^{t_1} \tilde{\mathbf{L}} \mathbf{X}(\tau) \mathrm{d}\tau.
    \end{align*}
    $$

- (**Structure Diffusion Quantization (SDQ)**) 如上图所示, SDQ 希望在残差向量 $\mathbf{R}_k \in \mathbb{R}^{|\mathcal{V}| \times d}$ 的基础上 (相当于在 $t_0$ 时刻), 先前向扩散至 $t_1$ 时刻的空间, 再进行量化, 随后通过反向扩散恢复所表征的信息, 并更新残差. 需要注意的是, 扩散的时间 $t_1$ 随着阶段 $k = 1,2, \ldots, K$ 的推进逐步减少, 从而在机制上保证"编码粒度从粗到细". 具体而言, 在第 $k$ 个量化阶段:
    1. **前向扩散 ($t_0 = 0 \rightarrow t_1 = K - k$):** 从普通向量空间转移到图扩散空间

        $$
        \mathbf{R}_k \rightarrow \Phi_{t_0 \rightarrow t_1} (\mathbf{R}_k);
        $$

    2. **向量量化:** 对 $\Phi_{t_0 \rightarrow t_1} (\mathbf{R}_k)$ 的每一个行向量分别进行向量量化 $\Pi \circ \Phi_{t_0 \rightarrow t_1} (\mathbf{R}_k)$;

    3. **反向还原 ($t_1 = K - k \rightarrow  t_0 = 0$):** 从图扩散空间还原至普通向量空间:

        $$
        \Phi_{t_1 \rightarrow t_0} \circ \Pi \circ \Phi_{t_0 \rightarrow t_1} (\mathbf{R}_k);
        $$

    4. **残差更新:**

        $$
        \mathbf{R}_{k+1} = \mathbf{R}_k - \Phi_{t_1 \rightarrow t_0} \circ \Pi \circ \Phi_{t_0 \rightarrow t_1} (\mathbf{R}_k).
        $$

- (**连续视角 $\rightarrow$ 离散实现**) 通过上述连续视角, 我们可以更为直观地理解 SDQ 的理论内核, 但在实际实现中, 需要通过数值离散化近似连续扩散. 作者建议采用 DOPRI5 (Dormand–Prince 5(4) method) 这一自适应步长的离散格式, 以尽可能减小近似误差.

![20260913154742](https://raw.githubusercontent.com/MTandHJ/blog_source/master/images/20260913154742.png)

- (**应用: SDQ-KMeans & SDQ-VAE**) 根据 $\mathbf{C}_k, k=1,2,\ldots, K$ 的获取方式, 可以得到如下两种算法:
    - **SDQ-KMeans:** 如上图所示, SDQ-KMeans 以 $\mathbf{X} = \mathbf{H}$ 为输入, 每一阶段的码本通过 KMeans 得到.
    - **SDQ-VAE:** SDQ-VAE 和 RQ-VAE 一样采用可学习的 Encoder-Decoder 架构, 并利用 STE 来规避由于离散量化所导致的梯度传播问题.

- (**稳定性**) 作者在理论分析部分, 着重分析了为什么 SDQ 相较于 RQ 能够更加稳定: RQ 本质是一对一的, 使码本 $\mathbf{C}$ 内部各码向量的更新在梯度层面上相互独立, 而 SDQ 利用了 item-item 间的关系先验, 巧妙地搭建起了 $\mathbf{C}$ 内部的梯度联系, 从而让整个更新更加稳定和一致 (理论请回看原文).

## 关键洞察

- (**子图采样**) 推荐系统中节点数量众多, $|\mathcal{V}|$ 过大可能导致图扩散难以进行, 作者在 SDQ-VAE 的训练阶段通过采样用户序列构造子图以加速训练. SDQ-KMeans 以及 SDQ-VAE 的推理阶段依然使用完整图.

- (**RQ 为 SDQ 的特例**) 当舍弃结构先验时, 即 $\mathbf{A} = \mathbf{I}$, 此时 $\Phi$ 退化为恒等映射, 因此

    $$
    \mathbf{R}_{k+1} = \mathbf{R}_k - \Pi (\mathbf{R}_k).
    $$

    故而 RQ 也可以纳入 SDQ 的框架之下, 体现 SDQ 的可拓展性.

## 继往开来

- SDQ 通过 [Graph Diffusion](/posts/grand/) 的思想继承并发扬了 [RQ-VAE](/posts/rq-vae/), 不仅在很大程度上缓解了不稳定性, 还首次明确了用于定义层次性的理论工具, 从而为未来的发展奠定了基础.

## 附录

### 离散化

- 对于线性系统 $\dot{\mathbf{X}}(t) = -\tilde{\mathbf{L}} \mathbf{X}(t)$, 以步长 $\Delta t$ 进行近似, 不同离散格式的区别在于所采用的多项式:

    $$
    p_{\text{Euler}} (\mathbf{Z}) = \mathbf{I} + \mathbf{Z}, \\
    p_{\text{RK4}} (\mathbf{Z}) = \mathbf{I} + \mathbf{Z} + \frac{\mathbf{Z}^2}{2} + \frac{\mathbf{Z}^3}{6} + \frac{\mathbf{Z}^4}{24}, \\
    p_{\text{DOPRI5}} (\mathbf{Z}) = \mathbf{I} + \mathbf{Z} + \frac{\mathbf{Z}^2}{2} + \frac{\mathbf{Z}^3}{6} + \frac{\mathbf{Z}^4}{24} + \frac{\mathbf{Z}^5}{120} + \frac{\mathbf{Z}^6}{600}.
    $$

- 具体而言:
    - **Euler:** 欧拉迭代是最为快速和简单的离散方式, 以 $\Delta t = (t_1 - t_0) / N$ 的步长:

        $$
        \hat{\Phi}_{t_0 \rightarrow t_1}^{\text{Euler}} (\mathbf{X}) = p_{\text{Euler}} (-\Delta t \tilde{\mathbf{L}})^N \mathbf{X} = (\mathbf{I} - \Delta t \tilde{\mathbf{L}})^N \mathbf{X}, \\
        \hat{\Phi}_{t_1 \rightarrow t_0}^{\text{Euler}} (\mathbf{X}) = p_{\text{Euler}} (+\Delta t \tilde{\mathbf{L}})^N \mathbf{X} = (\mathbf{I} + \Delta t \tilde{\mathbf{L}})^N \mathbf{X}.
        $$

    - **RK4:** RK4 采用与 Euler 相同的固定步长, 但使用更高阶的近似:

        $$
        \hat{\Phi}_{t_0 \rightarrow t_1}^{\text{RK4}} (\mathbf{X}) = p_{\text{RK4}} (-\Delta t \tilde{\mathbf{L}})^N \mathbf{X}, \quad
        \hat{\Phi}_{t_1 \rightarrow t_0}^{\text{RK4}} (\mathbf{X}) = p_{\text{RK4}} (+\Delta t \tilde{\mathbf{L}})^N \mathbf{X}.
        $$

    - **DOPRI5:** DOPRI5 在高阶近似的基础上, 采用自适应步长, 通过付出更多计算成本换取更小的近似误差:

        $$
        \hat{\Phi}_{t_0 \rightarrow t_1}^{\text{DOPRI5}} (\mathbf{X}) = \prod_{s=1}^{N^f} p_{\text{DOPRI5}} (-\Delta t_s^f \tilde{\mathbf{L}}) \mathbf{X}, \quad
        \hat{\Phi}_{t_1 \rightarrow t_0}^{\text{DOPRI5}} (\mathbf{X}) = \prod_{s=1}^{N^b} p_{\text{DOPRI5}} (+\Delta t_s^b \tilde{\mathbf{L}}) \mathbf{X}.
        $$

- 此外, $\Phi$ 具有显式表达式, 记录于此:

    $$
    \Phi_{t_0 \rightarrow t_1} (\mathbf{X}) = \exp(-(t_1 - t_0)\tilde{\mathbf{L}}) \mathbf{X}, \quad
    \Phi_{t_1 \rightarrow t_0} (\mathbf{X}) = \exp((t_1 - t_0)\tilde{\mathbf{L}}) \mathbf{X}.
    $$

### 能量的单调性

- 在图扩散方程 $\dot{\mathbf{X}}(t) = -\tilde{\mathbf{L}} \mathbf{X}(t)$ 下, $\mathcal{E}(\mathbf{X}(t))$ 是非增的 (注意 $\tilde{\mathbf{L}}$ 是对称的):

    $$
    \frac{\mathrm{d}}{\mathrm{d}t} \mathcal{E}(\mathbf{X}(t)) 
    =\frac{\mathrm{d}}{\mathrm{d}t} \text{Tr} \left( \mathbf{X}^{\top}(t) \tilde{\mathbf{L}} \mathbf{X}(t) \right)
    =2\text{Tr}\left( \mathbf{X}^{\top}(t) \tilde{\mathbf{L}} \dot{\mathbf{X}}(t) \right)
    =-2\text{Tr}\left( \mathbf{X}^{\top}(t) \tilde{\mathbf{L}}^2 \mathbf{X}(t) \right)
    =-2\|\tilde{\mathbf{L}} \mathbf{X}(t)\|_F^2 \le 0.
    $$


## 参考文献

<ol class="reference">
  <li>
    Xu C., Liao Z., Wei L., Wang J. and Zhang W.
    <u>Structure Diffusion Quantization: Learning Stable Coarse-to-Fine Semantic IDs for Generative Recommendation.</u>
    <i>arXiv</i>, 2026.
    <a href="" style="color: #007acc; font-weight: bold; text-decoration: none;">[PDF]</a>
    <a href="https://anonymous.4open.science/r/SDQ-403" style="color: #007acc; font-weight: bold; text-decoration: none;">[Code]</a>
  </li>
</ol>
```
