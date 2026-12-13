# Continuous reachability · Research record 001

**A polynomial counterexample to Coron's conjecture on continuous reachability**

This record states the claims of the first manuscript for independent examination. It does not certify the proof or establish originality.

## Question

For a system analytic near the origin, does small-time local controllability imply local continuous reachability of the origin in small time? See [Coron, Control and Nonlinearity, Open Problem 11.25](https://www.ljll.fr/~coron/Documents/Coron-book.pdf#page=316) and the conjecture following [Definition 1.1 in the 1995 article](https://www.ljll.fr/~coron/Documents/1995siamarticle.pdf#page=2).

## Proposed counterexample

The manuscript gives a polynomial control-affine system on ℝ¹² with five real inputs. Its main theorem combines two assertions about this same system.

1. For every prescribed positive time T, state bound and control bound, all sufficiently small ordered pairs of endpoints can be joined in exactly time T within both bounds. The controls admit a smooth local choice into the space of continuous functions with its uniform norm. At the zero pair this choice uses a nonzero return control.
2. Write eᵧ for the last coordinate unit vector. For every T > 0 and r > 0 there is no continuous map from [0,r] into strong L¹(0,T; ℝ⁵) assigning zero control to 0 and sending each initial state ηeᵧ to the origin at time T.

The obstruction is a sequence of positive levels tending to zero that the maximum of the first coordinate cannot attain on the relevant null trajectories. The proof at fixed time is separate from the long-time comparison used for the periodic feedback claim. That claim concerns jointly continuous feedback of the current state and requires local asymptotic stability for all maximal forward classical solutions. Discontinuous feedback and sampled measurements are outside its scope.

## Provenance and file identity

[spikeyang1030-maker](https://github.com/spikeyang1030-maker) initiated and directed this project. ChatGPT and Codex generated the main construction, arguments, checks and exposition. Independent human mathematical review is pending. No Lean verification is claimed for this manuscript.

The SHA-256 digest of the [original v1 checksum manifest](https://github.com/spikeyang1030-maker/Coron-Conjecture/blob/fec531cce8101a7d0828330db07d4843504f8841/SHA256SUMS.txt) for the PDF, TeX source and repository README is

    bc0892cdcecc7d4d24a3be052b94ea9ac15f0bf1619d83596756f87f5bc5270a

The digest above identifies the first release. The [current manifest](SHA256SUMS.txt) follows the new layout in [paper/](paper/). The PDF and TeX source are byte-identical to v1.

[Return to MathDiscovery](https://github.com/spikeyang1030-maker/MathDiscovery)
