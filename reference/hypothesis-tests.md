# Discriminating tests for physics hypotheses (test notes + catalogue)

**Gate:** the user proposes an interpretation of ARPES data ("is this a second
order?", "is this multi-domain?", "is the CDW strong or weak coupling?", "is it
a surface state?", "would a referee buy this?") and asks to check it. Not for
routine fitting: the fits come from the other recipes; this file decides
**what to test** and **how to report** the verdict.

Capabilities: `hypothesis_note`, `periodicity_test`, `domain_test`,
`coupling_regime_tests`, `surface_vs_bulk_test`, `model_robustness` —
`backend-capability-map.md`.

Material-agnostic. Thresholds below are the textbook ones; numbers in examples
are illustrations.

---

## 1. The note (one per question)

Write one Markdown note per question next to its scripts
(`analysis/<question>/NOTE_<question>.md`), in this order:

1. **Question** in the user's words, with the date.
2. **Answer in one line**: supported / not supported / open, plus the one
   residual that survives.
3. **Signature table**: what the hypothesis **requires** vs what is observed,
   one row per independent test, with the file that produced it:

   | Test | Hypothesis requires | Alternative requires | Observed | File |
   |------|---------------------|----------------------|----------|------|

4. **Residuals**: what is not explained by either reading, stated plainly, with
   the trivial explanation next to the interesting one.
5. **Literature frame**: only papers actually read (DOI / arXiv id); say what
   each one measured (spot size, T, photon energy, sample treatment), not only
   its claim.
6. **What would settle it**: concrete measurements or calculations, ranked by
   cost.
7. **Defensible wording**: the sentence that can go in a paper, and the
   stronger sentence that cannot.

Rules: a hypothesis needs **at least two independent tests** that separate it
from the alternative; absence of a contradiction is not support; keep every
test that failed in the table.

---

## 2. Catalogue

### A. A new periodicity (second order, surface reconstruction, superlattice)

| Test | A new period q_s requires |
|------|---------------------------|
| Replicas | Sharp features reappear at k + q_s; points that become superlattice Γ look alike (compare full maps) |
| Shifted copies | Cross-correlation of the low-T excess (I_low − I_high, same cleave) with the high-T map peaks at a q ≠ 0 |
| Gap at its own k_F | A gap of order 2Δ ≳ 3.5 k_B T_c at the Fermi crossing of the band it removes (leading-edge midpoint vs a metal reference) |
| Energy follows the order | A gap-induced state shifts as Δ(T) falls; a state pinned in energy while it fades does not |
| Replica velocity | A folded copy has the parent's velocity and is displaced by q_s, not centred on a symmetry point |
| T dependence | BCS-like (flat below ~T_c/2, collapse at T_c) vs a smooth coherence loss (e.g. Γ₀/(Γ₀ + aT) at the measured e-ph rate). Fit both; compare χ² |
| Real space | STM / LEED superstructure on the same kind of surface |
| Needed at all? | Does a calculation **without** the new order (bulk structure, relaxed slab) already give the feature? |

### B. Single domain vs domain mixture

| Test | Mixture requires |
|------|------------------|
| Symmetry-equivalent points | Points related by the lost rotation (e.g. three equivalent zone boundaries) look identical if domains are averaged; a difference there proves one dominant domain |
| Rotational self-correlation | Correlation of the E_F map with its own rotations rises toward the parent-lattice value. **Caveat:** gap filling or broadening at high T raises it too; this test alone cannot decide |
| Mixture models | Fit the suspect spectrum with (i) a domain average of the low-T data, (ii) a two-phase mix, (iii) one thermally broadened single-domain spectrum; compare unexplained variance and the features each predicts (e.g. a sharp E_F crossing that is absent) |
| Beam vs domain size | From a domain map (Laue, LEED, spatial ARPES): probability that a disc of the beam diameter sits ≥ 90 % on one domain, slid over the map; report vs beam size and after thermal cycling |
| Literature | Before citing "multi-domain" data: spot size, T, photon source and whether the sample was strained / detwinned |

### C. Coupling regime of a CDW (weak / displacive vs strong / order–disorder)

| Test | Weak coupling (displacive) | Strong coupling (order–disorder) |
|------|----------------------------|----------------------------------|
| Gap ratio 2Δ/k_B T_c | ≈ 3.5 | ≫ 3.5. With only the occupied side, the edge gives a **lower bound**; a symmetric-gap estimate is an upper reading — quote both |
| Lattice distortion | Small bond change (≲ 1–2 %) | Large (several %), from diffraction |
| Energy range of reconstruction | Near E_F only | Bands reconstructed far below E_F |
| Gap vs T | Closes: peak moves toward E_F as Δ_BCS(T) | Fills: peak stays, weight appears at E_F (compare the BCS-predicted peak shift with the measured one) |
| Lindemann-like ratio | — | rms displacement / static distortion approaches ~0.3–0.5 near T_c (use measured U_eq; state the extrapolation) |
| Gapless features | — | Lose coherence at the e-ph (lattice-entropy) rate far below T_c |

### D. Surface state vs bulk state

| Test | Surface state requires |
|------|------------------------|
| k_z | No dispersion with photon energy (check over ≥ one bulk period, with V₀ stated) |
| Slab calculation | Weight concentrated in the top layer(s); absent from the bulk calculation at any k_z |
| Surface sensitivity | Changes with surface ageing, dosing or cleave; reproduce the energy across several cleaves and quote the spread |
| Termination | Present for the expected termination of the bulk structure (no reconstruction needed) |

### E. Robustness against model choice (referee-style)

- **Add the competing component** (e.g. an extra peak a referee suspects) and
  measure how much the quoted quantity moves; report both.
- **Sensitivity scans** over windows, caps, background order, component count;
  quote ranges across defensible choices, not one value.
- **Published vs refit** table whenever an input changes (`resolution.md` §
  Resolution inside fits, refit audit).
- Distinguish "changes the number" from "changes the conclusion".

---

## Report

The one-line answer, the signature table, residuals, and the defensible wording.
Ask before running anything expensive (calculations, large batches;
`token-usage.md`).

## Do not

- Report support from one test, or from the absence of a contradiction.
- Drop tests that failed or were inconclusive from the table.
- Cite a paper's conclusion without its measurement conditions.
- Use rotational symmetry of a map alone to decide domain mixing.
- Quote a gap ratio from the occupied side as an exact value.
- Write the stronger sentence when only the weaker one is supported.

## Checklist

1. Question and both readings stated; signature table before computing.
2. ≥ 2 independent discriminating tests; each with a file.
3. Residuals with trivial and interesting explanations.
4. Literature with measurement conditions; what would settle it.
5. One-line answer + defensible wording.
