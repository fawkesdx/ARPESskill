# Comparing ARPES data with calculations (bulk, slab, tight-binding, one-step)

**Gate:** the user compares measured cuts / maps with a calculation (DFT bands,
Wannier / tight-binding spectral functions with matrix elements, slab
calculations, one-step photoemission such as KKR), or asks why the calculation
shows something the data do not (or the reverse). Which panels to show is
`figure-gallery.md` (data vs calculation archetype); this recipe makes the
comparison **physically fair** and decides what a mismatch means.

Capabilities: `calc_same_cut`, `calc_broadening`, `calc_mismatch_triage`,
`calc_physical_fit`, `calc_geometry_ratios`, `frozen_phonon_ensemble` —
`backend-capability-map.md`.

Material- and code-agnostic. Numbers below are illustrations.

---

## 0. Same cut, same frame (hard)

Before comparing any feature:

1. **Where is the measured cut?** Correlate the cut's E_F MDC (or the whole cut)
   with every column / row of a Fermi map of the same cleave and report the
   best-matching position. A guide line drawn on a figure, a logbook angle or a
   nominal deflector value can be off by a large fraction of the zone.
2. **Relative positions:** absolute k can differ between maps (each map has its
   own angle-to-k calibration, Γ offset, V₀). Quote cut positions **relative to
   a symmetry line found in the same map** (mirror line, zone boundary).
3. **Same k in the calculation:** convert the measured angles with the same hν,
   work function, V₀ and geometry the simulator uses; check that the calculated
   path really is that k (state the calculation frame and its k vector).
4. **Sign and mirror conventions:** compare an asymmetric feature (left/right
   intensity ratio) between data and model. A mirror of the model axis is only
   allowed if the mirror is a symmetry of the surface; state it in the caption.
5. **Same k_z:** V₀ consistent between data conversion and calculation; if the
   inner potential is uncertain (often ± a few eV), show what that moves.

## 1. Energy reference

- E_F of both: data from an edge fit; calculation from its own E_F. Any rigid
  shift is stated with its size and why. Do not shift to make one band match.
- Compare several features at once (band bottoms, crossings, apexes): a
  **momentum- or band-dependent** mismatch is not fixed by a shift.

## 2. Broadening: match it, and know what the parameter means

1. Read what the simulator's width parameter is: a constant Im Σ is a
   **half-width** (FWHM = 2 |Im Σ|); a "linewidth" may already be FWHM. Always
   quote FWHM in captions and methods.
2. Default: broaden the calculation with a **width model fitted to the data**
   on a reference band that both share, e.g. `Γ(ω) = Γ₀ + α|ω|`, plus the
   measured resolution (`resolution.md`). Not an arbitrary round number.
3. Show the feature in question at **sharp and data-like widths** side by side.
   A sharp structure in the model that is absent in the data can be washed out
   by realistic broadening; or it can be a real model–data difference. Only the
   width series decides which.
4. Use one width for cuts and maps of the same calculation, or say why not.

## 3. Slab artefacts

- A finite slab has quantised subbands. At small widths they show as ladders of
  parallel contours or concentric rings that the data do not have; a "single"
  band may be several near-degenerate subbands.
- Project weight per layer (top-layer / depth-weighted spectral function) to
  tell surface states from slab subbands; state the depth weighting used.

## 4. Triage of a mismatch (before any correction)

| Observation | First check | Then |
|-------------|-------------|------|
| One feature off, others fine | Cut position (§ 0), k_z / V₀ | Surface potential / termination (slab) |
| All bands below some energy too deep / shallow | k_z at this hν; same in bulk calc at every k_z? | Self-energy kink Re Σ (Z, ω_c) — test whether one Z fits **all** bands |
| Mismatch depends on k (one region only) | Not k_z (bulk calc at all k_z) | Functional limitation (DFT+U, hybrid); state it |
| Model feature absent in data | Broadening series (§ 2) | Matrix elements / final state (§ 6) |
| Data feature absent in model | Surface vs bulk (`hypothesis-tests.md` D) | Structure (T-dependent structure, relaxation) |

**Rule:** no rescaling, rigid shift or renormalisation of calculated bands unless
it is a physical, stated correction that the user approves. A uniform factor
that fixes one band and breaks another is rejected. Keep a record of physical
models tried and **not adopted**, with the reason.

## 5. Fitting a physical model to the data (user-asked)

When the user wants the simulation "as close as possible" to argue physics:

1. List every knob with its physical meaning (Re Σ kink: Z, ω_c; bulk width
   Γ_b(ω); surface width Γ_s(ω); top-layer potential V_s; …).
2. Fix the **bulk** knobs on features **independent** of the one to be
   explained (e.g. an outer band), then fit only the surface knobs.
3. Per-state widths may interpolate by layer weight:
   `Γ_n = Γ_b + t_n (Γ_s − Γ_b)`, t_n = top-layer weight of state n.
4. Metric: image correlation r (same window, same colour normalisation) and
   specific quantities (apex energy, k_F, ratios). Report r before / after.
5. **Validate by prediction:** apply the fitted model, without refitting, to
   another geometry or dataset and report r there.
6. Present it as a model, with knobs in the methods; the user decides whether
   it goes in the paper.

## 6. Matrix elements, geometry and final state

- Compare **intensity ratios**, not raw intensities: left/right asymmetry per
  geometry, and the **double ratio** (L/R)_geom1 / (L/R)_geom2, which cancels
  factors common to both geometries. Use band-tracking windows (k_band ± δ).
- Tight-binding + dipole matrix elements and one-step (final-state) theory can
  disagree on geometry effects; if only the one-step result reproduces a
  suppression, the effect is final-state.
- Sanity checks: s-polarised light (field in plane) should not depend on the
  incidence angle; symmetric geometries should give symmetric maps.
- Record photon energy, polarisation, incidence and light direction for each
  calculation; ask the provider when missing. Do not compare unmatched settings.

## 7. Thermal effects in a static calculation

Two separate checks; state which is which.

**(a) Add a measured thermal width.** Broaden the static calculation with the
measured Γ(T) (e.g. Γ₀ + 2πλk_BT from `temperature-series.md` § 4) and the FD at T.
If the data lose weight in a region where the broadened model only smears it,
broadening alone does not explain the data (area loss vs width).

**(b) Frozen-phonon ensemble.**
1. Independent Gaussian displacements per atom, variance from measured
   (diffraction) U_eq per species and T; state whether surface atoms get the
   bulk value or an enhanced one (an assumption).
2. Hopping scaling `t → t exp(−q Δd/d)` with atom-centre bond vectors (orbital
   Wannier centres of one atom can differ by ~0.1 Å); calibrate q per bond type
   from the model's own distance dependence, or bracket it.
3. Supercell along the relevant direction at the measured k; unfold to the
   primitive k; exact diagonalisation (or a projected window) per configuration;
   ensemble of tens of configurations; report the spread.
4. Compare widths vs T with the data **and with a control band** that should
   (or should not) broaden. Independent displacements overestimate bond
   fluctuations (no phonon correlation); give the range.
5. A model that reproduces the scale but not the selectivity (which band
   broadens) answers only the scale question; say so.

---

## 8. Sanity checks on the calculation itself

- **Identify the calculation** before use: code, functional, U, SOC, magnetic
  configuration (starting and converged), cell, lattice constants. Never mix two
  calculations in one comparison panel; never relabel a calculation's magnetic
  state as the measured ground state.
- **Magnetic moment check:** compare the converged moment per magnetic ion with
  neutron / magnetometry. A clearly larger moment (typical of a large U) means
  the exchange splitting and d-band positions are suspect; say so next to the
  band comparison and prefer a rerun with smaller U.
- **Lattice check:** a calculated cell a few % off the measured one shifts
  bandwidths; prefer the measured lattice for band comparison.
- **Minimal rerun request:** change one thing (e.g. U) and keep cell, Wannier
  projections and windows identical so the unfolding and plotting scripts are
  reused unchanged; extras (SOC, parameter scans) only if the comparison needs
  them.
- **Parent-cell calculations** of a self-intercalated or doped compound often
  need a large rigid shift to match; an intercalant-inclusive, unfolded
  calculation may not. A "no shift needed" statement is conditional on the
  calculation passing the checks above.

## 9. Derived quantities that are easy to over-read

| Quantity | Report as | Assumptions to print |
|----------|-----------|----------------------|
| Pocket size from one cut | half-separation (k_R − k_L)/2 at a stated energy, or extrapolated k_F with its window | which one; not interchangeable |
| Carrier change from pocket area | g·π(k_F0² − k_F²)/A_BZ per surface cell, **conditional** | circular contour, sheet degeneracy g, 2D (no k_z volume), other sheets not counted; not donated charge |
| Band shift under dosing / gating | shift of the identified band from a shared fit of both branches | one band only; not all bands rigid; k-origin is a nuisance parameter |
| Width minimum of a broad component | "fitted width minimum E_D" | not a band or crossing energy; pipeline-dependent |
| Sensitivity over windows / backgrounds | range | not a confidence interval |

## Report

Cut-position check (§ 0), energy reference, width model and FWHM, slab
artefacts seen, mismatch triage table, any correction with its physical
justification (or "none"), metrics (r, ratios), prediction vs fit.

## Package map

| Step | PyARPES | ARPES-data-browser | Note |
|------|---------|--------------------|------|
| Locate cut in a map | xarray correlation over columns | numpy on `NxsScan` | relative to a symmetry line |
| Angle → k for the calc | `convert_to_kspace` conventions (`k-and-kz-conversion.md`) | `tools.kspace` | same hν, work function, V₀ |
| Broaden calc | numpy convolution / Lorentzian per state | same | width model from data |
| Simulation itself | external code (TB+ME, slab, one-step) | same | **user-map**: never write a new simulator without asking |
| Image metrics | numpy corrcoef on common grid | same | same window and normalisation |

## Do not

- Compare a calculation at a nominal or drawn k without locating the measured cut.
- Quote "linewidth" without saying half-width or FWHM.
- Rescale, shift or renormalise calculated bands to match without a stated
  physical reason and user approval.
- Call a model–data difference physics before the broadening series.
- Mirror an axis without stating the symmetry that allows it.
- Fit surface knobs before the bulk knobs are fixed on independent features.

## Checklist

1. Measured cut located in a map; positions relative to a symmetry line; calc on the same k, k_z.
2. E_F of both; shifts stated (or none).
3. Width model from data; FWHM quoted; sharp vs broadened shown.
4. Slab artefacts checked (subbands, layer weights).
5. Mismatch triaged (k_z → Re Σ → functional); no unphysical rescaling.
6. Geometry: ratios / double ratios; settings matched.
7. Thermal: added-width test and/or frozen-phonon ensemble with a control band.
