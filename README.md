# Averaged energy in conformal field theories with a moduli space of vacua: a conditional theorem

**Arhan Canli** (Quantavane). Preprint, December 2026: [`paper/main.pdf`](paper/main.pdf). Not peer reviewed.

## What was known before
- **C. J. Fewster and L. W. Osterbrink** ([arXiv:0708.2450](https://arxiv.org/abs/0708.2450)) proved that averages of the energy density of the free scalar field with non-minimal coupling are unbounded from below, and gave explicit states of finite total energy for the massless field in four dimensions. They expected the same for generic interacting fields, as K. D. Olum and N. Graham ([arXiv:gr-qc/0205134](https://arxiv.org/abs/gr-qc/0205134)) had argued for a particular model.
- **J. R. Fliss, B. Freivogel, E.-A. Kontou and D. Pardo Santos** ([SciPost Phys. 19, 087](https://doi.org/10.21468/SciPostPhys.19.4.087), [arXiv:2412.10618](https://arxiv.org/abs/2412.10618)) conjectured that all interacting conformal field theories obey a state-independent bound on the smeared null energy. They name interactions that preserve conformal invariance as an obvious way in which this could fail.
- **A. Amelkovich** (alphaXiv, 22 December 2026) gave a conditional disproof for N = 4 super-Yang-Mills theory with gauge group SU(2), under six hypotheses, with states in the Hilbert space of the conformal vacuum. Our proof was written on 23 December 2026 without knowledge of it; we found it on the same day. We have read its statements and have not checked its proof.
- **K. Farnsworth, M. A. Luty and V. Prilepina** ([arXiv:1512.01592](https://arxiv.org/abs/1512.01592)) proposed, with an argument and not as a theorem, that the energy density averaged over a region of size L is at least -C/L⁴ in every consistent theory in four dimensions.

## What this paper adds
1. **Moduli spaces.** Under three stated hypotheses, a conformal field theory in dimension d ≥ 3 with a moduli space of vacua has no lower bound on its smeared null energy or energy density that is uniform over its vacua.
2. **One vacuum, all sizes.** Under the same hypotheses, over one fixed vacuum with broken scale invariance there is no bound -C/L^d that holds for all sizes L.
3. **A simple state.** That the bound -C/L⁴ does not hold for the free massless scalar field with the traceless energy-momentum tensor follows from the states of Fewster and Osterbrink. We give a short version with a coherent state of positive total energy.

## Limits
- The hypotheses are physical input and are not proved for any interacting theory.
- The states lie over vacua with broken scale invariance. The Hilbert space of the conformal vacuum is not treated, so the conjecture of Fliss and coauthors is not refuted if it is meant for that space only.
- Nothing is said about theories without a moduli space of vacua.
- The averaged null energy condition is not affected.

## Programs
Python 3.9 or newer; the second program needs numpy. Each takes less than a second and ends with one line `RESULT ALL CHECKS PASSED`. No proof depends on a program. Details are in `programs/README.txt`.

| Program | What it does |
|---|---|
| `coherent_state.py` | the coherent state, exactly: wave equation, conservation, trace, energy density |
| `one_particle.py` | the fixed functionals of the null rotations for d = 3 to 8, exactly; the free field as an example of the theorem, in floating point |

A separate paper from the same work: *Sharp quantum energy inequalities for free massless fields: stationary worldlines and Lorentzian sampling*, repository [quantavane-sharp-energy-inequalities](https://github.com/arhancanli/quantavane-sharp-energy-inequalities).

## Status
Not peer reviewed, and nobody outside the project has checked it. The proofs have not been formalized in a proof assistant. AI tools were used for assistance in all parts of this work: finding and writing the proofs, the programs, the literature search, the internal checks and the text. The author takes responsibility for the content.

## Licence
Copyright (c) 2026 Arhan Canli (Quantavane). Text: CC BY 4.0 (`LICENSE`). Programs: MIT (`LICENSE-CODE`).
