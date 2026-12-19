# Failure modes

Common agent mistakes in ARPES analysis and the correct behavior. Cross-check against
`SKILL.md` hard rules before reporting results.

| Failure | Correct |
|---------|---------|
| Plot angle axis labeled as k | Convert first with `convert_to_kspace`, or label axes in **degrees** (°). Hot path: `scripts/load_qc.py` + `scripts/overview_plots.py` (`hot-paths.md`) |
| Rewrite load / overview / one-peak fit / in-plane k / folder manifest as new code | Run the matching script under `scripts/`. `mcp_arpes` only wraps those functions |
| hv scan plotted as kz without V₀ | Set or ask for `inner_potential`; state uncertainty if V₀ unknown |
| Silent V₀ = 10 eV (or any guess) | Ask / lit / viewer `scan_inner_potential` / mark relative (`k-and-kz-conversion.md`) |
| User unsure how to pick V₀ → invent / silent 10 eV | Spell V₀ handoff checklist (`k-and-kz-conversion.md` § V₀ handoff); paste format or scan→accept; confirm before convert |
| Treat scan `best` as exact truth | Echo `uncertainty()`; settle by eye vs BZ; user accept/edit |
| Invent lattice `spacing` for V₀ scan | Ask user / cell (Å along normal) |
| DIY period-vs-V₀ loop on `pyarpes` | No invent; user/lit or A/B/C/**D** |
| Report a separate “V₀ skill” | One skill: k/kz conversion (V₀ step) |
| Swap binding ↔ kinetic | Check PyARPES convention (binding often ≤0 below EF); state which is used |
| Invent MAESTRO motor names | Read coords/attrs from file — never guess `phi`, `theta`, etc. |
| "Γ is at image center" | No — state method to find Γ (manual pick, fit, symmetry, model) |
| Fit without lineshape | Name Gaussian, Lorentzian, or Voigt (+ background if used) |
| Core fit without ROI / invent Doniach–Šunjić | Shirley + package peaks; ask if exotic model missing (`edc-mdc-fitting.md`) |
| Broadcast fit with no E vs k / width follow-up plots | Save default derived curves (`edc-mdc-fitting.md`) |
| Quote vF / m* without band model or k window | Linear/Quadratic on centers; state units + window; prefer k-space |
| Invent peak count N | Propose mid-cut MDC → confirm; or multi-band handoff A–E |
| T labels from `Temperature.Sample` sensor; exposure from the comment time | T from scan comment / contact thermometer (+ edge width); exposure = header sweeps×frames, validated by a same-T control pair (`temperature-series.md`) |
| Compare six-band low-T areas with two-band high-T areas silently | Fit the high-T sub-model at every T on one crop; say when models differ (`temperature-series.md`) |
| Widths at the cap quoted as physical; λ or MFL from one energy | Flag cap-limited pairs; λ(E) over a grid with one v and two T ranges (`temperature-series.md`) |
| DW with in-plane k as \|G\|; DW claimed from peak heights; one Θ_D for a compound | \|G\| = photoelectron momentum with V₀ stated; fit areas and heights separately; controls, excluded T, Θ_D per sublattice mass or 2σ bound (`debye-waller.md`) |
| Header "energy resolution" used as the total; one momentum Gaussian for all bands; near-E_F EDC fit with no resolution | Total ΔE from a Fermi-edge fit; Gaussian per band from its v; Voigt + FD ⊗ same ΔE (`resolution.md`) |
| Refit overwrites published outputs; no reproduction run | Suffixed copies; old-settings run reproduces the archive; old-vs-new table of quoted numbers (`resolution.md`) |
| "Weight transferred to band B" from fitted areas alone | Sum rule per window, diff maps, fixed-k apex, pinned vs free, model-free lobe check (`spectral-weight-redistribution.md`) |
| Interpretation reported from one test, or from no contradiction | Signature table with ≥ 2 discriminating tests, residuals, defensible wording (`hypothesis-tests.md`) |
| Rotational symmetry of a warm Fermi map read as a domain mixture | Compare symmetry-equivalent points; mixture models; beam vs domain size (`hypothesis-tests.md` B) |
| Calculation compared at a drawn / nominal k; Im Σ quoted as FWHM; bands rescaled to match | Locate the cut in a map; quote FWHM = 2\|Im Σ\|; triage before any physical, approved correction (`data-vs-calculation.md`) |
| DIY nearest-center unswap | Package only; else “may swap” + A/B/C/D |
| User stuck on multi-band → invent | Spell multi-band handoff (`edc-mdc-fitting.md`) |
| Multi-band Σ without ask | Single-band ROI only (`self-energy.md`) |
| Collapse multi-peak to one E(k) track | Per-prefix centers + plots |
| Report a separate “multi-band skill” | One skill: EDC/MDC fit (multi-band step) |
| Treat core-as-2D as valence EDC/MDC broadcast | Angle-integrate; core section first; no default k-convert |
| Use TensorSpec APIs in v1 | Defer; use PyARPES for load, reduce, fit, and k/kz |
| XY spatial overview = one random mid pixel only | Spatial set: \(I_R\) map, hot-spot, mean (`spatial-xy-scans.md`) |
| XY map with no stated spectroscopic ROI \(R\) | Echo default or user box (E ± φ/ψ); rebuild if \(R\) changes |
| Auto broadcast fit every XY pixel | Hot-spot kind analysis first; broadcast only if asked + token note |
| k/kz whole spatial hypercube by default | Reduce ROI / hot spot / spatial mean first |
| Treat hot spot as Γ or EF | Anti-claim; run EF/Γ workflows separately if needed |
| Treat polarization as ordinary intensity for fits/k | State channel; usually fit up/down or total I (`spin-arpes.md`) |
| Invent Sherman function / DIY P formula | Package `to_intensity_polarization`; **ask** if Sherman missing |
| Claim SARPES live-tested with no user file | No spin `example_data`; say untested until user provides data |
| Call ring `beam_current` sample transport I | Confirm meaning; ring ≠ sample (`in-operando-param-scans.md`) |
| Assume `volts` = gate / invent dose coverage math | Ask units/meaning; no DIY calibration formulas |
| Param series overview with no \(P\) meaning stated | Confirm \(P\); mid \(P^*\) or ask if stepped plateaus |
| Treat pump–probe `delay` as generic \(P\) only | Use `tr-arpes.md` (t0 + Δ maps), not only in-operando |
| Invent t0 or mix fs/ps without stating | attrs/`find_t0`/ask; echo units |
| ΔI without pre-t0 reference / buffer stated | `relative_change` / normalized; state t0 + buffer |
| DIY Σ from FWHM / invent k-dependent Σ | Package `to_self_energy` / `fit_for_self_energy`; k-independent only (`self-energy.md`) |
| Σ on multi-band without asking | Single-peak preflight; stop + ask |
| Quote lifetime / mfp in default Σ report | Ask first; state formula + units |
| Silent bare-band choice for ReΣ | Echo `ransac_linear` / `linear` / user |
| Replace intensity with curvature / claim peaks from MG | Both maps; state derived; fits elsewhere (`band-enhance.md`) |
| Enhance full 3D volume by default | Reduce to 2D cut first |
| DIY pocket centroid / silent multi-pocket | User center or `pocket_parameters` if one clear sheet (`fs-pocket.md`) |
| Pocket center = Γ without ask | Γ workflow separate; ask before offsets |
| Auto-deconvolve / invent PSF | Smooth ≠ deconvolve; PSF required (`smooth-deconvolve.md`) |
| Silent swap raw → smoothed for fits | Echo which array; opt-in |
| Launch QtTool as only path | Prefer scripted PyARPES + matplotlib; GUIs are optional |
| PyARPES missing → silent xarray fallback | **STOP**; discover/offer shared env; if declined → user-map then inspect-only |
| New `.venv-arpes` every project when shared exists | Reuse conda `arpes38` / `~/arpes-py38-venv` (`pyarpes-env.md`) |
| Call user functions without confirmed map | Propose map; wait (`backend-capability-map.md`) |
| New skill workflow without capability row | Same-change update to `backend-capability-map.md` |
| Install PyARPES without asking | Ask first; install only if the user says yes |
| `pip install arpes` on Python 3.9+ / default env | Refuse; shared 3.8 env (`reference/pyarpes-env.md`) |
| Bare `pip install arpes` hangs on PyQt / qmake | Use conda `pyqt=5` first, then `pip install arpes --no-deps` |
| Loader complains about **h5** / **fits** | Install **h5py** (HDF5 `.h5`) and **astropy** (FITS `.fits`) — not peak-fitting |
| Dump full arrays / whole beamtime into chat | Warn (token note); write scripts + files under `analysis/` instead |
| Cut overview = 1D line / Fermi or hv = single edge frame | Use `default-overview-plots.md`: cut=1; Fermi trio; hv/kz trio (isoenergy + photon-axis dispersion) |
| Silent custom loader when PyARPES fails | Stop; report error; ask before new code (`package-first.md`) |
| Only try MH1 `.h5` when sibling `.fits` exists | Prefer `.fits` + `load_data(..., location='MAESTRO')` first (`formats-and-axes.md`) |
| Blind `S.spectra[0]` / first spectrum var | Skip `*num*`; pick largest `spectrum-*` intensity image |
| Invent `rot90` / rename axes to match another format | Trust loaded coords; ask if display orientation is wrong |
| Trust log “EPH/Cut” over dims for overview kind | **Dims win**; log is comment only (`default-overview-plots.md`) |
| Report omits overview assumptions | Echo defaults + anti-claims (Γ / k / EF / kz) in report header |
| Mid pixel / mid ψ claimed as Γ or E=0 as calibrated EF | Anti-claims in `default-overview-plots.md` assumptions section |
| `convert_to_kspace` during quick-report trios | Quick = angle-space only; k/kz = analysis / user ask (`k-and-kz-conversion.md`) |
| Invent absolute KE matrix when EF-aligned `eV` + `hv` exist | Use PyARPES convention; WF only for EF calibration if needed |
| Γ claimed with no method / ignore user offset | Label provisional heuristic; **user offset wins**; persist in npz |
| User unsure how to give Γ / offsets → invent center | Spell handoff checklist (`k-and-kz-conversion.md` § Offset / Γ handoff); paste format or GUI→`S.offsets`/save |
| Reuse stale k npz after Γ / V₀ / grid change | Recompute and overwrite (or version); meta must match |
| Skip energy-axis notice on load | Always state Ek / Eb / E−EF / ambiguous |
| Convert cut to k without PyARPES EF finder | Fit edge first; report EF_fit + meV from 0; shift EF→0 |
| Mean-only EF when edge bows vs φ (slit bend) | Quadratic / `fs_correction` along slit (`k-and-kz-conversion.md`) |
| Confuse slit bend with hv EF align | φ-dependent vs hv-dependent |
| Confuse slit bend with band-enhance curvature | Different (`band-enhance.md`) |
| Report a separate “FS bend skill” | One skill: k/kz (slit-bend step) |
| Claimed E−EF/Eb but \|EF_fit\| > 50 meV, no note | Warn **possible charging**; still print deviation |
| Invent k formula or auto-Γ / FS-center finder | `convert_to_kspace` + `apply_offsets` only; Fermi: ask if no package path |
| Fermi map → k without EF finder | Same energy rules as cut (`k-and-kz-conversion.md`) |
| hv stack → kz without per-hv EF align | Backend path in `k-and-kz-conversion.md`: `pyarpes` angle-sum + `shift_by`; viewer `kz_map` → `process_kz_map` |
| Treat `tools.kzmap` prep as kz conversion | Prep ≠ Å⁻¹; still need V₀ + `kzconv` / `convert_to_kspace` |
| Mid-φ / single-pixel EDC as default hv EF fit | `pyarpes`: sum/mean over φ; viewer: ask/state **index box** (same indices all hv) |
| Norm viewer kz_map before align | Only after align+crop (`normalise_totals`) |
| Report a separate “kz-map skill” | One skill: k/kz conversion (viewer prep subsection) |
| Mean-only EF report for hv stack | Report **per-hv** EF_fit + meV from 0; plot EF_fit vs hv |
| Skip EF QC / post-shift then claim kz FS | Hard-stop on junk/pinned/stderr; verify ≈0 at low/mid/high hv |
| hv npz with only scalar `ef_fit_eV` | Require `ef_fit_per_hv` (+ optional plot path) |
| broadcast_model broken → mid-φ fallback | Loop **summed-φ** EDCs + `AffineBroadenedFD`; ask if still fails |
| Slit offset from high-hv soft X-ray slice only | Prefer **lowest-hv** slice after EF align |
| Invent photon-momentum / incidence angles | Use `beamline-geometry.md`; MAESTRO / ALBA **55°**; ANTARES **45°** + fixed H slit; ask; SLS postponed |
| Assume ANTARES slit rotatable / vertical | Fixed **horizontal**, not rotatable |
| Invent analyzer/beamline ΔE when tables missing | Package estimates or **ask** (`resolution.md`); no DIY pass-energy math |
| Apply MERLIN resolution tables to ANTARES/MAESTRO | Endstation-specific; report failure |
| Shirley default on valence / hull on core | Path B: core→Shirley; valence→hull (`backgrounds.md`) |
| Auto incoherent-above-EF on every cut | Only if asked; edge heuristic warned |
| Silent swap raw → bg-subtracted | Echo method; before/after |
| Invent a₀ / BZ for unnamed crystal | User cell or graphene/ws2/wse2→`wwe2` only (`bz-overlay.md`) |
| Invent moiré twist / layer a₀ | Ask both lattices (`bz-overlay.md`) |
| `hex_moire_lattice_fast` past 30° without fold | Fold θ↔60−θ or use `moire_reciprocal_vectors` |
| DIY moiré G / mini-BZ polygon | `tools.moire` on `arpes_viewer`; else A/B/C/**D** |
| Report a separate “moiré skill” | Same BZ overlay skill |
| Moiré on `pyarpes` silently DIY | Stop; **D** / user cell / ask |
| Claim data-on-3D-BZ / DIY hexagon | Package 2D `plot_data_to_bz` / `bz_plot` only; 3D data N/I |
| Silent missing `ase` for BZ | Report optional dep; ask install or user cell |
| DIY rebin / silent normalize before fits | Package `rebin` / `normalize_dim`; echo product (`axis-prep.md`) |
| Confuse axis symmetrize with gap EDC symmetrize | `symmetrize_axis` vs `gap.symmetrize` (`axis-prep.md`, `near-ef-gap.md`) |
| Invent polygon / silent full-frame mask | User vertices or boolean; echo; package `apply_mask` (`masks.md`) |
| Confuse spatial spectroscopic ROI with polygon mask | ROI = `spatial-xy-scans.md`; polygon = `masks.md` |
| DIY correlate / silent apply align offset | Package `align`; ask before apply (`align.md`) |
| Invent mosaic stitch from align | Offset only; no invent stitch (`align.md`) |
| DIY sklearn decomp / silent NMF on negatives | Package `*_along`; NMF non-neg warn (`decomposition.md`) |
| DIY waterfall / invent σ for ToF plots | Package stack / `plot_with_std` (`stack-plots.md`) |
| DIY k-path / invent angular high-sym for forward cut | Package `convert_through_angular_*` (`forward-k.md`) |
| Subtract CP−CM without null-ROI scale / invent null | Scale first; user ROI (`dichroism.md`) |
| Dichroism via SARPES polarization helpers | Different physics; use `dichroism.md` |
| Sequential / jet cmap for dichroism | Red+/blue− diverging; echo clim (`dichroism.md`) |
| Invent KE cube when `eV`+`hv` present | Use EF-aligned `eV` + `hv`; no invented matrix |
| Long swept “Cut” treated as valence only | Check core-as-2D heuristics; report image + angle-integrated EDC (`default-overview-plots.md`) |
| Valence k-conversion on suspected core-as-2D | Stop / ask; user must override science kind |
| Re-walk folder / paste full catalog every turn | Build `analysis/manifest.json`; recall later (`folder-manifest.md`) |
| Folder map uses full `load_data` / spectrum | Peek only (astropy/h5py or viewer `list_entries`); full load at overview/analysis (`folder-manifest.md`) |
| Force PyARPES on ANTARES `.nxs` without ask | Route B → `arpes_viewer` or ask (`arpes-viewer-backend.md`) |
| Force viewer on MAESTRO FITS without ask | Route B → `pyarpes` or ask |
| PCA / decomp on `arpes_viewer` stem silently DIY | Stop; offer **D** (switch to `pyarpes`) / B / C (`package-first.md`) |
| Silent `NxsScan` ↔ xarray bridge | Forbidden; ask **D** or user export |
| Install viewer deps into PyARPES 3.8 env | Separate env (`arpes-viewer-env.md`) |
| De-grid after k / FS bend / kz-align / smooth | Refuse; `not_pixel_locked` (`degrid.md`) — do first |
| DIY FFT / Wiener “degrid” | `tools.degrid` on `arpes_viewer` only; else A/B/C/**D** |
| Silent `degrid_cut_notch` without PE-loss warn | Warn; prefer map `[grid]` + `degrid_cut_with_grid` |
| De-grid on `pyarpes` stem without ask | Stop; offer **D** / B / C (`degrid.md`) |
| Use figure composer for default overview | Overview = `default-overview-plots.md`; composer = user-asked pub layout (`figure-layout.md`) |
| Invent journal column mm / font when package present | Read `JOURNAL_PRESETS`; if missing → ask or echo 89/183 fallback (`figure-layout.md`) |
| Raster-composite publication PDF (PNG crops / imshow) | Vector place via PDF page/clip (`figure_vector_extend` / `figure-layout.md`) |
| Overwrite sole figure PDF with no versioned snapshot | Copy to `*_vN.pdf` first; keep working name unversioned |
| Comparable panels with silent mismatched clim | Set/echo `shared_levels` / `shared_ranges` |
| DIY full journal composer on `pyarpes` | Simple GridSpec OK; full presets → A/B/C/**D** |
| Ignore stale manifest after files change | Refresh rows when mtime/hash differs |
| Treat log “Cut” as kind without dims/heuristics | Dims + core-as-2D rules; log → `log_comment` only |
| Copy CSV **Measurement Type** into manifest `kind` | Pass A keeps `kind=unknown` until peek; `maestro_log.meas_type_log` only (`maestro-measurement-log.md`) |
| Log only `.h5` when sibling `.fits` exists | FITS-first `File Name`; parse rich columns from sibling `.h5` (`maestro-measurement-log.md`) |
| Paste full `MAESTRO_Measurement_Log.csv` into chat | Row count + brief sample; CSV on disk (`token-usage.md`) |
| Reimplement fit / k-conversion by hand | Use active-backend APIs; ask A/B/C/**D** if unavailable |
| Near-EF FD divide without resolution | Always convolve FD with resolution (`near-ef-gap.md`) |
| Symmetrize every EDC by default | Only for gap/pseudogap (or explicit ask); state p–h symmetry |
| DIY symmetrize / invent gap Δ fitter | `arpes.analysis.gap.symmetrize`; ask before custom Δ |
| Metal EF / gap workflow in quick report | User-asked cut analysis only (`near-ef-gap.md`) |
| Quote a beamline "incidence angle" without asking if it is from the surface or the normal | Ask; check the sign with the Γ drift vs hν (`beamline-geometry.md`) |
| Pick V₀ that lands features on supercell quarter points and call them Z̄/Γ | Label with the period the data show; unfolded calc; show V₀ alternatives (`k-and-kz-conversion.md`) |
| Stack an old fixed energy shift on data already referenced to its own E_F | One reference per panel, recorded; no legacy shifts (`paper-campaign.md` § 3) |
| State a physical conclusion from one fitting pipeline (e.g. "not a Dirac point") | Second estimator first; if it changes, "not resolved / not established" (`paper-campaign.md` § 1–2) |
| Call a finite-energy half-separation k_F | Label the energy; extrapolated k_F only with its window (`data-vs-calculation.md` § 9) |
| Convert one pocket cross-section into "electrons donated" | Conditional estimate with g, circular, 2D stated; supplement only |
| Call fit-window / background ranges error bars or confidence intervals | "Fit-sensitivity range" |
| Label dose steps by nominal time as if calibrated | Nominal time + measured proxy (core-level ratio); note intervening tests |
| Build a dichroism figure from a stretched colour scale | Check intensity artefact and geometric antisymmetry first (`dichroism.md`) |
| Compare folded supercell bands or a U-inflated calculation without comment | Unfold; check moment and lattice vs measurement (`data-vs-calculation.md` § 8) |
| Redesign a whole figure when one panel was asked to change | Swap that panel in the existing assembly; checkpoint first (`paper-campaign.md` § 4) |
| Digitise a collaborator's slide into a data panel | Labelled placeholder until original data arrive |
| Add manuscript prose or claims unasked | List stale text; write only on request (`paper-campaign.md` § 5) |
| Send an email or overwrite submission files from an agent handoff without approval | Draft only; submission files change only after the user approves |

## Additional guidance

- **Angle vs momentum:** detector or manipulator angles are in degrees until
  `convert_to_kspace` produces k coordinates. See `reference/k-and-kz-conversion.md`.
- **Inner potential:** absolute kz from hv scans requires a **resolved** V₀
  (`attrs["inner_potential"]` or `to_kz_cube(..., inner_potential=)`). Sources:
  user/lit, viewer `scan_inner_potential` (with uncertainty), or mark relative.
  See `reference/k-and-kz-conversion.md`. If user cannot report V₀ → spell
  **V₀ handoff** (paths + paste); never silent 10 eV / invent `spacing`.
- **Γ (gamma point):** for **overview** plots, mid-frame ≠ Γ. For **k conversion**,
  use provisional heuristic labeled as such, or user offset (wins). Never claim
  Γ without method. See `reference/k-and-kz-conversion.md`.
- **k/kz:** analysis mode only; cache under `analysis/kspace/*.npz`. Quick
  report must not convert.
- **Folder inventory:** multi-file work starts with `analysis/manifest.json`
  via **peek** (`folder-manifest.md`); record `backend` per row; recall
  instead of re-cataloging; no full spectrum load for first map.
- **Fits:** every reported fit must name the lineshape and any background model. See
  `reference/edc-mdc-fitting.md`.
- **Self-energy:** single-band; package `to_self_energy` / `fit_for_self_energy`;
  state bare band; no default lifetime (`self-energy.md`).
- **Band enhance:** both curvature + min-gradient; not intensity; no EF/centers
  from these alone (`band-enhance.md`).
- **FS pocket:** one sheet; user or package center; not auto-Γ (`fs-pocket.md`).
- **Smooth / deconvolve:** gaussian for noise; RL only if asked + PSF
  (`smooth-deconvolve.md`).
- **Resolution:** package estimates; ask if tables missing (`resolution.md`).
- **Backgrounds:** Shirley core / hull valence / incoherent ask (`backgrounds.md`).
- **BZ overlay:** user cell wins; named library only; ase optional; no invent
  lattice; no 3D data-on-BZ (`bz-overlay.md`).
- **Axis prep:** package rebin/symmetrize/normalize/sort/condense; echo dims;
  no silent normalize (`axis-prep.md`).
- **Masks:** boolean or package polygon; GUI ask; no invent outline (`masks.md`).
- **Align:** package correlation offset; ask before apply; not stitch (`align.md`).
- **Decomposition:** package `*_along`; echo axes/n_components; NMF non-neg
  (`decomposition.md`).
- **Stack plots:** package helpers; no invent σ (`stack-plots.md`).
- **Forward k:** package through-point/pair / coord_forward; user points
  (`forward-k.md`).
- **Dichroism:** null-ROI scale then D+A; red+/blue−; not SARPES (`dichroism.md`).
- **Stack policy:** prefer PyARPES; if missing, offer venv then **user-map**
  (`backend-capability-map.md`); inspect-only last. TensorSpec deferred.
  New workflows must update the capability inventory (living list).

When in doubt, read the matching `reference/` file and ask the user one sharp question
rather than inventing axes, units, or physics assumptions.
