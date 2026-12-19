# Spectral-weight redistribution: where does a vanishing feature's weight go?

**Gate:** across a parameter series (T, dose, gate, field, delay, …) a feature
fades out (a sharp band, a fine structure, a replica, a peak) and the user asks
whether it **merges** into a neighbouring band, **smears out in place**, or
**leaves the window**. Also "is weight conserved?", "is the extra low-T peak new
weight?", "sum rule". Normalisation across the series (exposure, control pair,
deep reference, FD ⊗ ΔE) comes first and is in `temperature-series.md` § 3; this
recipe starts from normalised, FD-corrected maps.

Capabilities: `weight_sum_rule`, `weight_diff_maps`, `fixedk_apex_track`,
`pinned_vs_free_component`, `weight_moments` — `backend-capability-map.md`.

Material-agnostic. Window sizes and percentages below are examples.

---

## 0. Write the hypotheses down first

Before computing anything, state each reading and its **signature**, and echo the
table to the user:

| Hypothesis | Total weight in window | Where weight appears | Feature's own energy / k | Neighbour band |
|------------|------------------------|----------------------|--------------------------|----------------|
| **Merge** (feature renormalises into band B) | conserved | under band B | moves toward B before it vanishes | B area grows by what the feature lost |
| **Smear in place** (coherence loss) | conserved | broad, near the old position and in its tails | fixed until it vanishes | B area unchanged |
| **Leaves the window** | drops | outside the k / E window | — | B area unchanged |
| **Matrix-element / geometry change** | may change | anywhere | fixed | changes in step with the feature |

Each test below is chosen because it separates at least two rows.

---

## 1. Sum rule in sub-windows (model-free)

1. k-integrate over a stated window that contains the feature **and** its
   neighbours; FD-correct with the same ΔE as the fits (`resolution.md`).
2. Report the weight per E sub-window (e.g. near-E_F, feature, deeper) at every
   step of the series, plus the **total** over the whole window.
3. Total flat (within the normalisation error) → weight conserved inside the
   window; sub-windows that lose and gain show **where in energy** it went.
4. Optional "sharp fraction": weight above a k-smoothed baseline / total, as a
   one-number coherence measure.
5. Repeat with k bins instead of E bins (centre / band region / outside) to see
   **where in k** it went.
6. Caveat to state: weight pushed beyond the detector window looks like a loss;
   FD correction is unreliable within a few k_BT + ΔE of E_F.

## 2. Difference maps (model-free)

- `I(P) − I(P_ref)` against one reference, **and** successive differences
  `I(P_i) − I(P_{i−1})`.
- A peak that **moves** leaves a red/blue **dipole** in the successive
  differences. A feature that smears leaves a loss on the feature and a diffuse
  gain without a matching dipole.
- Successive differences also locate **between which steps** the change happens.

## 3. Fixed-k apex track

- At a fixed k on the feature (often a symmetry point or band apex), fit the
  EDC peak (Voigt with resolution, FD-corrected) at every step: energy, height,
  width, area.
- Same k ⇒ same matrix element at every step: height ratios are robust.
- **Energy fixed while the height falls** → no renormalisation toward the
  neighbour; supports smear / loss over merge. Energy moving toward band B
  before vanishing supports merge.

## 4. Pinned vs free component fits

Fit the neighbour band(s) plus the feature at every step, on one crop, one
lineshape, in an energy window where the feature is well separated:

- **Pinned:** feature centres bounded to their low-P positions ± a small δ →
  measures how much weight is left **at the old place**; the χ² gain over the
  neighbour-only model says whether the feature is still statistically present.
- **Free:** feature centres anywhere between the old position and the
  neighbour → tests whether it **travels** toward the neighbour before it
  vanishes.
- Read: feature area vs P; neighbour area vs P; feature + neighbour vs the raw
  k-integrated weight in the same box. If the neighbour does not inherit the
  lost area, merge is not supported.
- A free component with tiny area that lands next to the neighbour peak is a
  degenerate decomposition (two components sharing one lobe), not a peak that
  travelled. Do not report it as motion.
- A transient rise of the neighbour's fitted area while its width also grows may
  be the fit handing broadened tails to it. Check it against a model-free lobe
  height or area before calling it transfer.

## 5. Model-free moments per side

Per side of a symmetric cut: lobe area (edge background removed), centroid and
rms width vs P at several energies, **including one where the feature is
absent** (control). A whole lobe that shifts rigidly at every energy is the
neighbour's own dispersion change, not transfer. Two peaks collapsing into one
would **narrow** the lobe.

## 6. Tails vs real excess

If weight appears outside the neighbour band, check whether the neighbour's own
broadened lineshape tails plus background account for it (sum the fitted tails
in the outer bins). Only the excess over the tails can be attributed to the
vanished feature; a broad incoherent part degenerate with tails + background
cannot be proven or excluded. Say so.

---

## Report

One line verdict first ("smears in place; total conserved to x %; neighbour does
not inherit"), then a table per test:

| Test | Merge expects | Smear expects | Observed | File |
|------|---------------|---------------|----------|------|

plus caveats (window edges, FD near E_F, decomposition ambiguity on wider crops,
T / P labels and their source).

## Package map

| Step | PyARPES | ARPES-data-browser | Note |
|------|---------|--------------------|------|
| k-integrate, windows, diffs | xarray `.sel` / `.sum` / arithmetic | numpy on `NxsScan` arrays | same normalisation as `temperature-series.md` § 3 |
| FD correction | FD helper ⊗ Gaussian | `tools.fermi.fermi_function` | ΔE from `resolution.md` |
| Fixed-k EDC fit | `VoigtModel` + FD (lmfit) | `tools.peaks.fit_line` | resolution fixed |
| Pinned / free fits | `broadcast_model` with `params=` `min`/`max` | `tools.peaks.fit_series` | centre windows = **user-map** if the package has no per-centre bounds |

## Do not

- Call it "transfer" from fitted areas alone when a model-free check disagrees.
- Compare areas from different crops or different component counts silently.
- Read a free component with near-zero area as a moving peak.
- Claim weight left the window without checking the detector edges.
- Skip the control energy where the feature is absent.

## Checklist

1. Hypothesis table with signatures echoed before computing.
2. Normalised, FD-corrected maps (`temperature-series.md` § 3; ΔE from `resolution.md`).
3. Sum rule per E and k sub-window + total; difference maps (reference and successive).
4. Fixed-k apex: energy, height, width, area vs P.
5. Pinned vs free fits on one crop; neighbour area; model-free lobe check.
6. Tails vs excess; verdict line + test table + caveats.
