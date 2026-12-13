[← MathDiscovery](https://github.com/spikeyang1030-maker/MathDiscovery)　**001**　·　Nonlinear control　·　[中文](#中文)

# A proposed counterexample to Coron's conjecture

**Our manuscript proposes a negative answer to Coron's Open Problem 11.25.** A polynomial system with 12 states and 5 inputs is small-time locally controllable, yet no continuous choice can steer nearby states to zero while assigning zero control at the origin.

**主要成果**　提出 Coron 猜想的十二维五输入多项式反例。即使初态只沿一条射线变化，也无法连续地选择在原点取零的归零控制。手稿待独立审查，未经 Lean 验证。

[**Read the paper**](paper/main.pdf)　·　[LaTeX](paper/main.tex)　·　[Precise claims](RECORD.md)　·　[First release](https://github.com/spikeyang1030-maker/Coron-Conjecture/releases/tag/v1)

> **Status**　AI-generated research manuscript. Independent mathematical review is pending. The Lean proof in [002](https://github.com/spikeyang1030-maker/Loop-Connectivity) covers a separate general theorem.

## Why does doing nothing matter?

[Coron asked in 1995](https://www.ljll.fr/~coron/Documents/1995siamarticle.pdf#page=2) whether local reachability with small controls implies a continuous choice for analytic systems. His book asks the corresponding question under small-time local controllability in [Open Problem 11.25](https://www.ljll.fr/~coron/Documents/Coron-book.pdf#page=316).

Fix a time and arbitrarily small bounds on both the state and the input. The construction gives a **smooth** choice of controls for all sufficiently small endpoint pairs. But for the trip from zero to zero it prescribes a nonzero round trip. Ask for zero input on that trip and even continuity along one ray of initial states becomes impossible.

![A peak moving continuously from zero to a positive value would have to cross forbidden levels.](paper/peaks.svg)

For starts on the positive last-coordinate ray, track the maximum of the first coordinate over the chosen time. Strong L¹ continuity of the input gives continuity of this maximum. It starts at zero and must become positive. Proposition 6 rules out a sequence of positive peak values converging to zero on the relevant small trajectories. The intermediate value theorem finishes the argument. The spacing above is schematic.

## Where to challenge the proof

| Claim | Key test | Source |
| :--- | :--- | :--- |
| **Theorem 1(i)** · controllability | Does the nonzero return give smooth steering of all small ordered pairs in each fixed time under both bounds? | [§§2–4](paper/main.tex#L179-L511) |
| **Theorem 1(ii)** · continuous selection fails | Can the final excursion reach a forbidden peak after arbitrarily many reversals? Check the comparison and the fixed-time estimate. | [§§5–6](paper/main.tex#L512-L816) |
| **Theorem 9** · periodic feedback | Does the estimate hold for arbitrary durations, and does the argument handle nonunique solutions? | [§§7–8](paper/main.tex#L817-L1099) |

Theorem 1 stands independently of Theorem 9. The feedback result addresses [Zuyev's 2017 question](https://mathoverflow.net/questions/302926/the-asymptotic-stability-of-a-control-system) for continuous coefficients and all maximal forward classical solutions. It rules out local asymptotic stabilization by jointly continuous periodic feedback of the current state for any fixed period. Discontinuous coefficients, sampled control and stability of only selected solutions lie outside the claim.

**What makes a continuous choice possible in other systems?** [002 gives a criterion using return controls →](https://github.com/spikeyang1030-maker/Loop-Connectivity)

## 中文

**对 Coron 猜想的一个候选反例。** 在这个十二维五输入多项式系统里，任给正的时长、状态界和控制界，都能用足够小的控制把任意两个充分靠近原点的状态连接起来。允许从原点出发再绕回原点，甚至可以光滑地选控制。只要要求原点配零控制，连沿一条射线连续地选归零控制都不可能。

图中每个橙色叉号代表一处被排除的峰值。手稿用趋向零的一列禁值证明连续选取失败。另一个独立的长时间估计处理 Zuyev 手稿中连续系数、当前状态反馈及全部经典解的版本。[阅读中文图解](https://github.com/spikeyang1030-maker/MathDiscovery/tree/main/stories/01-control#中文)

## Files and credit

[**paper/**](paper/) contains the manuscript, source, schematic and build instructions. Run `sha256sum -c SHA256SUMS.txt` from this directory for the current files. The [v1 snapshot](https://github.com/spikeyang1030-maker/Coron-Conjecture/tree/fec531cce8101a7d0828330db07d4843504f8841) preserves the original layout and checksums.

[spikeyang1030-maker](https://github.com/spikeyang1030-maker) selected the question and directed the research. ChatGPT and Codex generated the construction, arguments, checks and text. The initiator has not independently verified the mathematics. No Lean verification, priority or peer review is claimed for this manuscript.
