# Backend capability map

Skill = **workflow + physics**. Backend = **capability ID → callable**.

**Backends:** `pyarpes` (default recipes documented here first) |
`arpes_viewer` ([ARPES-data-browser](https://github.com/DingPei1995/ARPES-data-browser)
`loader`/`tools` — Browser column) | confirmed **user-map** | `inspect-only`
last resort.  
Load routing: `arpes-viewer-backend.md` (Route B). Envs: `pyarpes-env.md` /
`arpes-viewer-env.md` (never mix).  
**Future:** TensorSpec / others — deferred.  
**Optional third backend (map only):** [peaks-arpes](https://pypi.org/project/peaks-arpes/)
(`import peaks as pks`, Python ≥3.11, **own env** — never the PyARPES 3.8 env
or the viewer env). No callable is filled in below. Do not route a recipe to
peaks until a session checks the installed tree and records real symbols.
Do not invent peaks function names.

---

## Living-list rule (hard)

When adding **any** new analysis workflow to this skill (discuss → approve →
implement):

1. Write the recipe from the **PyARPES perspective first** (`reference/*.md`).
2. In the **same change**, add/update row(s) in the [Capability inventory](#capability-inventory)
   below — fill **PyARPES default**; fill **Browser default** when
   `arpes_viewer` has a callable, else leave blank (= N/A → missing menu /
   prefer **D**); leave **User (session)** blank.
3. Point the new reference doc at the capability ID(s).
4. Do not ship a callable analysis step that has no inventory row.

Later users (or sessions) map their own replacements into the user column /
`analysis/backend_map.json` without redesigning the skill.

---

## Stack resolution order

1. **Resolve backend** for this stem: user override, else Route B sniff
   (`arpes-viewer-backend.md`). Ambiguous → ask.
2. For that backend, **discover / offer env** (do not silent-skip):
   - `pyarpes` → Python **3.8** (`pyarpes-env.md`)
   - `arpes_viewer` → Python **≥3.9** + `PYTHONPATH` to `ARPES_viewer`
     (`arpes-viewer-env.md`) — never install into the PyARPES 3.8 env
3. If user **declines** env (or chooses project code) → **project map path**
   ([Discovery](#discovery--confirm)).
4. If neither package backend nor a confirmed `load_spectrum` (etc.) →
   **xarray/h5py inspect-only** only (`formats-and-axes.md`); no fit / k /
   kz / gap claims.
5. Always state active path: `pyarpes` | `arpes_viewer` | `user-map` |
   `inspect-only`.
6. Empty **Browser default** cell = N/A on `arpes_viewer` → if that ID is
   asked while active backend is viewer → stop; A/B/C/**D**
   (`package-first.md`). Prefer **D** when PyARPES has the callable (e.g.
   `decomp_pca`).

Do **not** silently skip the venv offer. Do **not** call user code before
confirm. Do **not** silently convert `NxsScan` ↔ xarray.

---

## Capability inventory

Update this table whenever workflows grow. IDs are stable; symbols may change
with package versions — check the **installed** PyARPES or ARPES_viewer tree
before claiming exact names. Blank Browser cell = N/A on `arpes_viewer`.

| ID | Meaning | PyARPES default | Browser default | User (session) | Reference |
|----|---------|-----------------|-----------------|----------------|-----------|
| `load_spectrum` | Open cut / map / hv stack | `arpes.io.load_data` (+ `location=`) / project loader if already preferred. Agent entry: `scripts/load_qc.py` | `loader.registry.load` / soleil / cassiopee / cassiopee_spin |  | `formats-and-axes.md`, `hot-paths.md` |
| `state_axes` | Dims, units, energy convention | `.dims` / `.coords` / `.attrs`. Agent entry: `scripts/load_qc.py` | `NxsScan` kind + axes / `info` / labels |  | `formats-and-axes.md`, `hot-paths.md` |
| `folder_manifest` | Multi-file inventory | `scripts/folder_manifest.py` → `analysis/manifest.json` | `scripts/folder_manifest.py` → `analysis/manifest.json` |  | `folder-manifest.md`, `hot-paths.md` |
| `folder_header_peek` | Header/attrs only for catalog | `astropy.io.fits.getheader` / `h5py` shapes — **not** `load_data` | `loader.registry.list_entries` / `detect` — not full cube |  | `folder-manifest.md` |
| `maestro_measurement_log` | Write `MAESTRO_Measurement_Log.csv` | `scripts/maestro_measurement_log.py` | `scripts/maestro_measurement_log.py` |  | `maestro-measurement-log.md` |
| `maestro_log_to_manifest` | Pass A CSV → manifest | `scripts/merge_maestro_log_to_manifest.py` | `scripts/merge_maestro_log_to_manifest.py` |  | `folder-manifest.md` |
| `overview_plot` | Quick-report figures | `scripts/overview_plots.py` (angle space; matplotlib) | matplotlib / viewer export helpers; GUI on ask. Script is xarray/pyarpes shaped; viewer `NxsScan` is not bridged |  | `default-overview-plots.md`, `spatial-xy-scans.md`, `hot-paths.md` |
| `spatial_overview` | XY map + hot spot + mean | `sum`/`mean`/`sel` + optional `arpes.plotting.spatial`; hot spot = argmax of \(I_R\) | `spem_*` kinds / ROI — see upstream; else N/A → D |  | `spatial-xy-scans.md` |
| `spatial_roi_reduce` | Reduce x,y ROI → kind recipe | `sel` / `where` / mean over spatial dims | truncate / sel-style via `tools.dataops` when applicable |  | `spatial-xy-scans.md` |
| `pca_spatial` | PCA along x,y (optional) | `arpes.analysis.decomposition.pca_along` — ask before large runs; full decomp recipe `decomposition.md` |  |  | `spatial-xy-scans.md`, `decomposition.md` |
| `fit_fermi_edge` | Metal / EF edge fit | `AffineBroadenedFD` / FD models + `guess_fit` / `broadcast_model`; **hv stacks:** angle-summed near-EF then vs `hv` + QC; **slit bend:** broadcast vs `phi` (`k-and-kz-conversion.md`) | `tools.fermi.fit_fermi_edge` / `fit_channels`; **kz_map:** `tools.kzmap.fit_levels` / `process_kz_map` |  | `k-and-kz-conversion.md`, `near-ef-gap.md` |
| `shift_energy` | Align EF → 0 | `G.shift_by` (uniform, per-hv, or **per-φ** edge curve) + post-shift verify | `tools.fermi` / `tools.kzmap.align` / `process_kz_map` / `tools.analysis.fs_correction` |  | `k-and-kz-conversion.md`, `near-ef-gap.md` |
| `extract_edc_mdc` | EDC / MDC extraction | `sel` / `isel` / package helpers | cursor / curve extract + `tools.curves` |  | `safe-reduction.md`, `edc-mdc-fitting.md` |
| `fit_peak` | Single-curve peak fit | `scripts/fit_edc.py` → `GaussianModel` / `LorentzianModel` / `VoigtModel` + `guess_fit`. N=1 only | `tools.peaks` + curve-fit path |  | `edc-mdc-fitting.md`, `hot-paths.md` |
| `fit_core` | Core / XPS-style fit | Shirley + multi-peak package models | curve fit + Shirley (`tools.curves` / peaks) |  | `edc-mdc-fitting.md` |
| `broadcast_fit` | Fit along dim(s) | `arpes.fits.utilities.broadcast_model` | MDC/EDC fit across cut (viewer fit path) — check install |  | `edc-mdc-fitting.md` — multi-peak → `multi_band_fit` step |
| `band_vf_mstar` | vF / m* on E(k) | `LinearModel` / `QuadraticModel` on centers | `tools.dispersion.fit_dispersion` |  | `edc-mdc-fitting.md` |
| `multi_band_fit` | Multi-peak MDC track (N>1) | Prefixed models + `broadcast_model`; propose N→confirm; continuity **N/A** unless verified helper | `tools.peaks` / cut fit + `tools.dispersion.fit_dispersion` if mapped |  | `edc-mdc-fitting.md` |
| `convert_k` | Angle → in-plane k | `scripts/convert_k.py` → `convert_to_kspace` + `S.apply_offsets`. No k formula in the script | `tools.kspace.convert_map` / `tools.cutk.convert_cut` |  | `k-and-kz-conversion.md`, `hot-paths.md` |
| `convert_kz` | hv → kz | `convert_to_kspace` / kz path + **resolved** V₀ | `tools.kzconv.to_kz_cube` after V₀ resolve |  | `k-and-kz-conversion.md`, `beamline-geometry.md` |
| `kz_map_align` | hv-stack EF prep (step) | N/A — use angle-summed EF + `shift_by` under `fit_fermi_edge` / `shift_energy` | `tools.kzmap.process_kz_map` (box → fit → align → crop → optional norm) |  | `k-and-kz-conversion.md` |
| `scan_inner_potential` | V₀ from kz periodicity (step) | N/A — user/lit V₀ or mark relative; no DIY scan | `tools.kzconv.scan_inner_potential` → `PeriodScan` (ask `spacing`; report uncertainty; user accept) |  | `k-and-kz-conversion.md` |
| `fs_bend_correct` | Straighten EF bend vs slit φ (step) | `broadcast_model` vs `phi` + `QuadraticModel` + `G.shift_by(edge)` ([Fermi edge corrections](https://arpes.readthedocs.io/en/latest/notebooks/fermi-edge-correction.html)) | `tools.analysis.fs_correction`; check `tools.kzconv.edge_flatness` |  | `k-and-kz-conversion.md` |
| `fd_broadened` | Resolution-broadened FD | package gap helper if present (check install); else ask | `tools.fermi` models |  | `near-ef-gap.md` |
| `symmetrize_edc` | Symmetrize about EF | `arpes.analysis.gap.symmetrize` | `tools.process` symmetrise when present — else ask |  | `near-ef-gap.md` |
| `gap_delta_fit` | Quantify gap Δ | package models only; **ask** if missing |  |  | `near-ef-gap.md` |
| `spin_detect` | Recognize SARPES channels | `up`/`down` or `intensity`+`polarization` / spin attrs | MBS `spin_edc` / `info` spin channels |  | `spin-arpes.md` |
| `spin_to_IP` | up/down ↔ I+P | `arpes.analysis.sarpes.to_intensity_polarization` / `to_up_down` | `tools.spin` (P / I↑I↓) — check API |  | `spin-arpes.md` |
| `spin_normalize_pc` | Match up/down photocurrent | `normalize_sarpes_photocurrent` — ask (alters counts) |  |  | `spin-arpes.md` |
| `spin_plot` | Spin-EDC / polarized plots | `arpes.plotting.spin.*` | `tools.spin` + curve/figure export |  | `spin-arpes.md` |
| `param_scan_detect` | Find external \(P\) dims | Dims minus spectroscopic/spatial/`hv`; **ask** meaning/units if unclear | `axis0.role` (T/V/delay/…) at load |  | `in-operando-param-scans.md` |
| `param_overview` | I vs \(P\) + slice at \(P^*\) | `sel`/`sum`/`mean`; mid \(P^*\) or ask if stepped | role-aware map view — refuse k if not angle |  | `in-operando-param-scans.md` |
| `param_slice_reduce` | Reduce to one \(P\) → kind recipe | `sel` / `isel` along \(P\) | slice along axis0 when role matches |  | `in-operando-param-scans.md` |
| `tr_detect` | Recognize pump–probe delay | `delay` dim / loader alias; confirm units | `axis0.role=delay` / delay dim in info |  | `tr-arpes.md` |
| `tr_find_t0` | Resolve pump–probe t0 | user / attrs / `S.t0` / `find_t0` / ask |  |  | `tr-arpes.md` |
| `tr_relative_change` | ΔI or ΔI/I vs delay | `relative_change` / `normalized_relative_change` |  |  | `tr-arpes.md` |
| `tr_overview` | Delay-set quick report | I vs delay + slice at delay\* ≥ t0 + Δ map |  |  | `tr-arpes.md` |
| `self_energy_fit` | Fit single-band cut → Σ | `fit_for_self_energy` (MDC Lorentzian+affine default) | `tools.dispersion.self_energy` |  | `self-energy.md` |
| `self_energy_from_mdc` | Σ from existing MDC broadcast | `to_self_energy` | `tools.dispersion` from fit series |  | `self-energy.md` |
| `estimate_bare_band` | Bare E(k) for ReΣ / vF | `estimate_bare_band` (`ransac_linear` default) | `tools.dispersion.bare_band_from_anchors` |  | `self-energy.md` |
| `qp_lifetime` | Quasiparticle lifetime / mfp | `quasiparticle_lifetime` (+ vF×τ if asked) — **ask** before default report | dispersion / lifetime helpers — ask |  | `self-energy.md` |
| `tdep_metadata` | Per-scan T source, sweeps×frames exposure, constant optics, common crop | `load_data` attrs + header peek (astropy / h5py) | `loader` + `tools.system` |  | `temperature-series.md` |
| `tdep_common_model` | Same high-T sub-model at every T on one crop; onset χ² vs T | `broadcast_model` (prefixed models, `params=`) | `tools.peaks.fit_series` |  | `temperature-series.md` |
| `tdep_constrained_track` | Phase 1 width cap (one width per pair) → phase 2 shared-slope lines, X crossing, ±δ centres | lmfit `min`/`max`/`expr` only; centre window ≠ seed width + width cap = **user-map** | `fit_series` `share_width`; no cap / window → **user-map** |  | `temperature-series.md` |
| `tdep_normalize` | Per sweep×frame (validated by control pair), deep reference, FD⊗Gaussian | numpy on fit products; FD helper | `tools.fermi.fermi_function` |  | `temperature-series.md` |
| `tdep_weight_test` | Area / FWHM / height per side vs T; L/R asymmetry; fixed-k ratios | numpy on fit products | same |  | `temperature-series.md` |
| `linewidth_vs_T_lambda` | Γ(E,T) = Γ₀ + 2πλk_BT per E with one v; MFL check | numpy lstsq on widths | same |  | `temperature-series.md` |
| `debye_waller_fit` | ln I = ln I₀ − ⟨u²⟩\|G\|² with photoelectron \|G\|; area vs height; controls; k-test; Θ_D per mass | `curve_fit` + lstsq on one-feature intensities (one model at every T) | `tools.peaks.fit_line` + same | | `debye-waller.md` |
| `band_curvature` | Curvature band enhance | `arpes.analysis.derivative.curvature` | `tools.process` curvature/derivatives |  | `band-enhance.md` |
| `band_min_gradient` | Minimum-gradient enhance | `arpes.analysis.derivative.minimum_gradient` |  |  | `band-enhance.md` |
| `band_derivative` | 1st/2nd deriv along axis | `d1_along_axis` / `d2_along_axis` / `dn_along_axis` — **ask** | `tools.process` derivatives — ask |  | `band-enhance.md` |
| `pocket_params` | Pocket center / anisotropy | `pocket_parameters` (user center wins; else one clear pocket) |  |  | `fs-pocket.md` |
| `pocket_curves` | Radial cuts around pocket | `curves_along_pocket` |  |  | `fs-pocket.md` |
| `pocket_edcs` | EDCs around / along pocket ray | `edcs_along_pocket` / `radial_edcs_along_pocket` — **ask** |  |  | `fs-pocket.md` |
| `smooth_gaussian` | Gaussian denoise | `gaussian_filter_arr` — state σ | `tools.process` smooth |  | `smooth-deconvolve.md` |
| `smooth_other` | Boxcar / Savitzky–Golay | `boxcar_filter_arr` / `savitzky_golay` — **ask** | `tools.process` — ask |  | `smooth-deconvolve.md` |
| `deconvolve_psf` | Build / accept PSF | `make_psf1d` or user PSF — required before RL/ICE |  |  | `smooth-deconvolve.md` |
| `deconvolve_rl` | Richardson–Lucy / ICE | `deconvolve_rl` default; `deconvolve_ice` if asked — **never auto** |  |  | `smooth-deconvolve.md` |
| `resolution_total` | Quadrature total ΔE | `total_resolution_estimate` (thermal optional) |  |  | `resolution.md` |
| `resolution_parts` | Thermal / analyzer / beamline parts | `thermal_` / `analyzer_` / `beamline_resolution_estimate` — ask if tables missing |  |  | `resolution.md` |
| `resolution_in_fits` | Total ΔE from edge fit; per-band k Gaussian sqrt(Δk_ang² + (ΔE/v)²); same ΔE in FD; caps on Voigt FWHM | lmfit `VoigtModel` with fixed `sigma`; FD helper | `tools.peaks` (Voigt if the installed version has it — check); `tools.fermi.fermi_function` |  | `resolution.md` |
| `refit_audit` | Reproduction run at old settings; old-vs-new table of quoted numbers; moved = > error | numpy / json on fit products | same |  | `resolution.md` |
| `weight_sum_rule` | k-integrated weight per E / k sub-window + total vs parameter | xarray `.sel` / `.sum` | numpy on arrays |  | `spectral-weight-redistribution.md` |
| `weight_diff_maps` | Reference and successive difference maps (dipole = motion) | xarray arithmetic | numpy |  | `spectral-weight-redistribution.md` |
| `fixedk_apex_track` | Fixed-k EDC Voigt + FD: energy / height / width / area vs parameter | lmfit `VoigtModel` | `tools.peaks.fit_line` |  | `spectral-weight-redistribution.md` |
| `pinned_vs_free_component` | Feature centres pinned to low-P lines vs free toward the neighbour | `broadcast_model` `params=` min/max; per-centre windows = **user-map** | `tools.peaks.fit_series` |  | `spectral-weight-redistribution.md` |
| `weight_moments` | Per-side lobe area / centroid / rms vs parameter, incl. control energy | numpy | same |  | `spectral-weight-redistribution.md` |
| `hypothesis_note` | Note template: one-line answer, signature table with files, residuals, wording | — (Markdown) | — |  | `hypothesis-tests.md` |
| `periodicity_test` | Replicas, shifted-copy correlation, gap at own k_F, energy vs order, BCS vs e-ph T law | numpy / scipy on maps and fit products | same |  | `hypothesis-tests.md` |
| `domain_test` | Symmetry-equivalent points, rotational correlation (caveat), mixture models, beam-vs-domain probability | numpy / scipy | same |  | `hypothesis-tests.md` |
| `coupling_regime_tests` | Gap ratio bounds, bond change, gap fills vs closes, Lindemann-like ratio | numpy on fit products + user structure data | same |  | `hypothesis-tests.md` |
| `surface_vs_bulk_test` | k_z independence, slab layer weight, cleave reproducibility | k/kz recipes + user calc | same |  | `hypothesis-tests.md` |
| `model_robustness` | Added competing component, sensitivity ranges, published vs refit | lmfit / numpy | same |  | `hypothesis-tests.md` |
| `calc_same_cut` | Locate measured cut in a map (correlation); positions vs symmetry line; same k / k_z in calc | xarray correlation; `convert_to_kspace` conventions | `tools.kspace` |  | `data-vs-calculation.md` |
| `calc_broadening` | Width model from data (Γ₀ + α\|ω\|) + resolution; FWHM vs Im Σ; sharp vs broadened | numpy | same |  | `data-vs-calculation.md` |
| `calc_mismatch_triage` | k_z → Re Σ (one Z for all bands?) → functional; no unphysical rescaling | numpy + user calc | same |  | `data-vs-calculation.md` |
| `calc_physical_fit` | Bulk knobs on independent features, then surface knobs; r before/after; validate by prediction | scipy optimise on **user-map** simulator output | same |  | `data-vs-calculation.md` |
| `calc_geometry_ratios` | L/R and double ratios between geometries in band-tracking windows | numpy | same |  | `data-vs-calculation.md` |
| `frozen_phonon_ensemble` | U_eq displacements, t·exp(−qΔd/d), supercell + unfold, control band | **user-map** (external TB model) | same |  | `data-vs-calculation.md` |
| `bg_shirley` | Shirley bg (core) | `remove_shirley_background` | `tools.curves.subtract_background` Shirley |  | `backgrounds.md`, `edc-mdc-fitting.md` |
| `bg_hull` | Convex-hull bg (valence default) | `remove_background_hull` / `calculate_background_hull` |  |  | `backgrounds.md` |
| `bg_incoherent` | Above-EF incoherent bg | `remove_incoherent_background` — **ask** |  |  | `backgrounds.md` |
| `bz_plot` | Draw BZ from ASE cell | `arpes.plotting.bz.bz_plot` / `bz2d_plot` | `tools.bz2d` / `tools.bz3d` / `tools.lattice` |  | `bz-overlay.md` |
| `bz_overplot_standard` | Named-material BZ overlay | `overplot_standard` (`graphene`/`ws2`/`wwe2` for WSe2) |  |  | `bz-overlay.md` |
| `bz_annotate_path` | High-symmetry path labels | `annotate_special_paths` | BZ overlay path helpers — check |  | `bz-overlay.md` |
| `bz_data_on_zone` | Plot k-data onto 2D BZ | `plot_data_to_bz` (2D only; 3D N/I) | contour + BZ overlay (2D) |  | `bz-overlay.md` |
| `bz_moire` | Moiré / mini-BZ (bilayer) | N/A — user moiré cell into `bz_plot` or **D** | `tools.moire.moire_bz` / `moire_reciprocal_vectors` (prefer); optional `hex_moire_lattice_fast` |  | `bz-overlay.md` |
| `rebin` | Downsample by chunk integrate | `arpes.analysis.general.rebin` | `tools.dataops.compress` / `tools.curves.rebin` |  | `axis-prep.md` |
| `symmetrize_axis` | Mirror+combine about axis | `symmetrize_axis` | `tools.process` symmetrise — ask |  | `axis-prep.md` |
| `normalize_dim` | Equalize intensity along dim(s) | `arpes.preparation.normalize_dim` | `tools.dataops.self_normalize` / curves normalise |  | `axis-prep.md` |
| `sort_axis` | Sort coords along axis | `arpes.preparation.sort_axis` |  |  | `axis-prep.md` |
| `condense` | Clip low-weight margins | `arpes.analysis.general.condense` | `tools.dataops.truncate` |  | `axis-prep.md` |
| `mask_boolean` | Boolean / threshold keep-region | `DataArray.where` (+ logical ops) |  |  | `masks.md` |
| `mask_polygon` | Polygon → mask def | `raw_poly_to_mask` / `polys_to_mask` |  |  | `masks.md` |
| `mask_apply` | Apply polygon mask to data | `apply_mask` / `apply_mask_to_coords` |  |  | `masks.md` |
| `align_offset` | Unitful offset b in a | `arpes.analysis.align.align` / `align1d` / `align2d` |  |  | `align.md` |
| `align_apply` | Apply measured offset | package `shift_by` / coord shift — **ask** before permanent |  |  | `align.md` |
| `decomp_pca` | PCA along observation axes | `pca_along` |  |  | `decomposition.md`, `spatial-xy-scans.md` |
| `decomp_nmf` | NMF (non-negative) | `nmf_along` |  |  | `decomposition.md` |
| `decomp_ica` | ICA | `ica_along` |  |  | `decomposition.md` |
| `decomp_factor` | Factor analysis | `factor_analysis_along` |  |  | `decomposition.md` |
| `plot_stack` | Offset waterfall stack | `stack_dispersion_plot` | curve offset / stack — list + figure |  | `stack-plots.md` |
| `plot_flat_stack` | Color-coded flat stack | `flat_stack_plot` |  |  | `stack-plots.md` |
| `plot_false_color` | RGB false-color spectrum | `false_color_plot` |  |  | `stack-plots.md` |
| `plot_tof_std` | Line/scatter ±σ | `plot_with_std` / `scatter_with_std` | σ channels in curves |  | `stack-plots.md` |
| `k_through_point` | k-cut through angle point | `convert_through_angular_point` | `tools.analysis.arbitrary_cut` / cutk |  | `forward-k.md` |
| `k_through_pair` | k-cut through angle pair | `convert_through_angular_pair` | `tools.analysis.arbitrary_cut` |  | `forward-k.md` |
| `k_coord_forward` | Angle point → k (volumetric-consistent) | `convert_coordinate_forward` |  |  | `forward-k.md` |
| `dichro_load` | Resolve CP + CM channels | load / data_vars / pol dim — echo labels | two cuts → `tools.cutops` |  | `dichroism.md` |
| `dichro_null_scale` | Match intensity on null-dichroism ROI | user ROI mean (or sum); scale one channel | `tools.cutops.combine` scale-to-region |  | `dichroism.md` |
| `dichro_diff` | Scaled difference | `CP′ − CM′` (xarray) | `cutops` LD / custom A−B |  | `dichroism.md` |
| `dichro_asym` | Asymmetry | `(CP′−CM′)/(CP′+CM′)` with denom floor | `cutops` CD / asymmetry preset |  | `dichroism.md` |
| `dichro_plot` | Diverging red+/blue− maps | matplotlib/`RdBu_r`; echo clim/offset | figure / matplotlib diverging |  | `dichroism.md` |
| `degrid_pixel_lock` | Refuse de-grid if not on detector pixels | | `tools.degrid.not_pixel_locked` |  | `degrid.md` |
| `degrid_map` | Remove MCP/mesh grid from map / kz_map | | `tools.degrid.degrid_map` |  | `degrid.md` |
| `degrid_cut` | Cut de-grid with map grid or notch | | `degrid_cut_with_grid` / `degrid_cut_notch` |  | `degrid.md` |
| `figure_compose` | Multi-panel publication figure | matplotlib `GridSpec` (simple); full composer → D | `tools.output.figure.Figure` / `Panel` / `FigureStyle` + `ui.panels.figure.write_figure` (older: `tools.figure`) |  | `figure-layout.md` |
| `figure_journal_preset` | Journal column width / font | N/A — user mm or D; if viewer missing → ask / 89·183 fallback | `tools.output.figure.JOURNAL_PRESETS` |  | `figure-layout.md` |
| `figure_vector_extend` | Keep vector PDF/AI export; add layer without raster bake | PyMuPDF `show_pdf_page` + matplotlib vector layer | same pattern; viewer export optional |  | `figure-layout.md` |
| `figure_arrange` | Align / distribute / match panels; aligned letters | matplotlib `GridSpec` / manual axes positions | `Figure.align_panels` / `distribute_panels` / `match_size` / `letter_panels` |  | `figure-layout.md` |
| `figure_save_editable` | Re-editable figure + per-panel data folder | N/A — save arrays + script next to PDF | `tools.output.figfile.save` / `write_data_folder` (`.afig`) |  | `figure-layout.md` |
| `figure_gallery` | Choose panel archetypes for a paper figure | matplotlib per archetype | viewer builders per archetype |  | `figure-gallery.md` |
| `plot_notched_cube` | 3-D cube with a corner removed | matplotlib `plot_surface` on faces | `tools.processing.volume.notched_box` + 3-D view → composer |  | `figure-gallery.md` |
| `plot_stacked_slices` | CEC / cuts stacked in 3-D | matplotlib 3-D `plot_surface` per layer | `tools.processing.volume.stack_faces` + 3-D view → composer |  | `figure-gallery.md` |
| `plot_calc_overlay` | Calculated bands / contours over data (Z, shift) | user calc arrays + matplotlib; fit → D | `tools.crystal.bandfiles.read` / `bands.bands_along_cut` / `contours` / `follow_band` / `fit_alignment` |  | `figure-gallery.md` |
| `plot_crystal_bz` | Crystal render + BZ with data on planes | `ase.visualize.plot.plot_atoms`; `bz_plot` (no data planes) | `tools.crystal.structure.read_cif` / `bz3d` + viewer crystal window |  | `figure-gallery.md` |
| `band_crossing_fit` | Crossing of two fitted straight branches ± σ | user-map (two linear fits) | `tools.spectra.dispersion.line_crossing` |  | `figure-gallery.md` |

**User (session)** column: fill only after [confirm](#discovery--confirm). Not
committed into the skill repo for a specific user — persist in the **user
project** if needed.

---

## Discovery + confirm

When on the **user-map** path (or user asks to map their code while PyARPES
exists):

1. Search the project for loaders, EF/edge fits, k/kz convert, peak fit, gap /
   symmetrize, overview plotting.
2. Propose a filled map: `ID → module:callable` + one-line why each match.
3. **Wait for user confirm** (all or per-ID).
4. Optional: write confirmed map to the project’s
   `analysis/backend_map.json`, e.g.:

```json
{
  "backend": "user-map",
  "confirmed": true,
  "map": {
    "load_spectrum": "mypkg.io.load_arpes",
    "convert_k": "mypkg.kspace.to_k"
  }
}
```

5. Recall from that file on later turns; refresh if paths break.
6. Unmapped ID needed for the asked task → **ask** or skip with reason.
   Do not reimplement package APIs under `analysis/` without package-first
   A/B/C/**D**.

---

## Reporting

Every analysis report states:

- Backend: `pyarpes` | `arpes_viewer` | `user-map` | `inspect-only`
- If `user-map`: which IDs were used (and that they were confirmed)
- Physics assumptions still required (EF, Γ, V₀, T, resolution, p–h, …) —
  backend choice does not waive them

---

## Do not

- Call unconfirmed user functions.  
- Treat xarray inspect-only as a full analysis backend.  
- Add a new skill workflow without updating this inventory (living-list rule).  
- Claim TensorSpec is wired — still deferred.  
- Assume user callable ≡ PyARPES scientifically without stating assumptions.  
- Silently bridge `NxsScan` ↔ xarray or mix viewer deps into the PyARPES 3.8 env.  
- DIY a missing Browser/PyARPES callable — offer A/B/C/**D** instead.
