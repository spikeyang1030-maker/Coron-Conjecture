# A polynomial counterexample to Coron's conjecture on continuous reachability

**MathDiscovery 001** · Nonlinear control · Research manuscript v1 · Independent review pending

[Read the report (PDF)](main.pdf) · [LaTeX source](main.tex) · [Checksums](SHA256SUMS.txt) · [Research index](https://github.com/spikeyang1030-maker/MathDiscovery)

Can a system admit arbitrarily small controls joining all nearby states, yet fail to admit a continuous choice of controls that drives nearby states to the origin and assigns zero control to the origin itself?

The manuscript proposes a twelve-dimensional polynomial system with five inputs as a counterexample to [Open Problem 11.25 in Coron's *Control and Nonlinearity*](https://www.ljll.fr/~coron/Documents/Coron-book.pdf#page=316). It also addresses the conjecture following [Definition 1.1 in Coron's 1995 paper](https://www.ljll.fr/~coron/Documents/1995siamarticle.pdf#page=2).

## Reading guide

| Claim in the manuscript | Where to check it |
| --- | --- |
| For each positive time and each pair of state and input bounds there is a smooth local steering map. Its value at the zero pair is a nonzero return control. | Theorem 1(i), Sections 2–4 |
| Even on one initial ray, a fixed-time null selection through the zero control cannot be continuous in strong L¹. The maximum of one coordinate must avoid a sequence of positive values tending to zero. | Theorem 1(ii), Sections 5–6 |
| A separate estimate uniform in the time horizon rules out local asymptotic stabilization by continuous periodic feedback of the current state, with stability and attraction required for all maximal forward classical solutions. | Theorem 9, Sections 7–8 |

The feedback argument allows nonuniqueness. It leaves discontinuous feedback, sampled control, and rules selecting a single solution open. The fixed-time claim stands independently of this argument.

## Status and attribution

[spikeyang1030-maker](https://github.com/spikeyang1030-maker) initiated the project, selected the problem and guided the research. ChatGPT and Codex generated the main construction, arguments, checks and manuscript. The initiator has not independently verified the mathematics. Independent human review and a comprehensive search for prior work remain pending. This release makes no priority claim.

**This report has no Lean verification.** Project 002 studies a separate general theorem. Its verification does not establish any claim in this paper.

## Rebuild

The bibliography is embedded in the source. With Tectonic 0.17.0 and standard LaTeX resources available, run the following in a clean copy. Check the supplied files before rebuilding.

```sh
sha256sum -c SHA256SUMS.txt
SOURCE_DATE_EPOCH=1797120000 tectonic main.tex
```

The build used the cached bundle with `--only-cached`. Different bundles may change pagination or the PDF hash. The first 15 pages contain the mathematical text and references. Page 16 records contributions and review status.

## 中文说明

本文提出一个十二维、五输入的多项式反例，研究小控制局部可控性是否推出经过零控制的连续归零选择。固定时长的结论与周期反馈的结论分别论证。反馈部分要求当前状态反馈连续，并对所有极大前向经典解成立。

项目发起人负责选题与研究指导。主要构造、证明和写作由 AI 完成，尚待独立人工审查。本文未经 Lean 形式化验证。
