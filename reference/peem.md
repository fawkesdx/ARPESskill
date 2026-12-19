# PEEM / XMCD imaging (real-space domains)

**Gate:** user asks **PEEM**, **XMCD-PEEM**, magnetic **domain imaging**,
cleaved-surface FOV, real-space **T-series** of domains, PEEM ROI / lasso /
polygon on images, or PEEM publication panels. **Not** default ARPES spectral
overview (`default-overview-plots.md`). **Not** momentum dichroism alone
(`dichroism.md`) — that recipe is for CP/CM *spectra*; PEEM reuses the same
CP/CM hygiene on *images*.

**Backend:** usually **user-map** (lab PEEM pipeline / ImageJ exports /
matplotlib assemblers). Do not invent a PyARPES PEEM module. If the project
already has prepare/assemble scripts, prefer those (`package-first.md`).

**Related:** polygon masks on spectra → `masks.md`; CP/CM scale+diff →
`dichroism.md`; journal layout → `figure-layout.md`; archetypes →
`figure-gallery.md`; T on the same *k*-line → `temperature-series.md`
(spectra). This file is **real-space imaging**.

Capabilities (user-map): `peem_pair_cp_cm`, `peem_shift_correct`,
`peem_xmcd_ratio`, `peem_roi_shape`, `peem_tdep_stats`, `peem_figure_assemble`
— inventory in `backend-capability-map.md` when a confirmed callable exists;
otherwise ask A/B/C/**D**.

---

## How to think about the measurement

1. **Story order:** where on the crystal (optical / low-mag context) →
   **stable FOV** XMCD → how domains change with **temperature** (or other
   param). Do not dump every mode into one figure.
2. **Separate narratives:** T-dependent domain morphology is **not** the same
   story as azimuth / multipole-angle / k·m panels. Keep them in different
   figures unless the user explicitly merges them.
3. **Transient vs restabilized:** if a labyrinth / “worm” texture appears on
   cooling or warm-back, treat it as **transient** unless the user says
   otherwise. The main figure should show the **restabilized** FOV that later
   panels reuse — do not overclaim that domains stay broken.
4. **Primary contrast channel:** L-edge **XMCD** (usually L₃) for the T strip;
   companion edges (e.g. L₂) are optional, not the default T story.
5. **Fine structure matters:** maze walls, labeled walls, line closeups, and
   finer-domain mosaics are first-class — not only coarse domain maps.
6. **Spectra from images:** XAS/XMCD curves should come from a **chosen ROI**
   (often a dark / high-contrast region), never silent whole-field averages.

---

## Load and reduce (image stacks)

1. Prefer **raw intensity stacks** (CP and CM) → form ratio / asymmetry in
   code. Do not treat chrome-bearing screenshot ratios as the primary
   quantitative source when raw exists.
2. **Pair CP ↔ CM** by acquisition index / time. **Drop unpaired** frames —
   unpaired halves invent fake topography.
3. **Shift-correct** (register) CP and CM stacks before mean / asymmetry.
   Echo the method (edge / NCC / …) and the reference frame. Ask before a
   permanent write.
4. Shared **FOV crop** across a figure series: align drifted frames to one
   reference panel, then crop once. Echo crop box in **panel pixels** and,
   if known, in the full detector frame.
5. Slow illumination / vignette: flatten only with a stated method (e.g. divide
   by a large-σ Gaussian of the same frame). Echo σ / kernel.
6. Display stretch: percentile-based clim on a **center or ROI** subset is fine
   (echo percentiles). Do not invent FOV size or µm/px.
7. **Scale bar** only when FOV calibration is known; otherwise omit rather than
   guess.
8. Temperature / current / energy labels: prefer **sensor / log metadata** over
   slide text when logs exist. Echo the source.

---

## ROI and quantitative habits

| Prefer | Avoid |
|--------|--------|
| Freehand **lasso** or **click-polygon** for domain / wall / fine-structure ROIs | Defaulting to a rectangle when the feature is irregular |
| Same closed outline on every aligned T-series frame | Redrawing a new box per temperature without saying so |
| Masked stats: **mean**, **σ**, **p90−p10 contrast**, active-frame **histogram** | Reporting only a single max pixel or whole-FOV mean |
| Export vertices as JSON (crop coords **and** full-FOV coords when a crop exists) | One-off screenshot markers that scripts cannot reload |
| Rectangle OK for *optical FOV locator* or coarse context box | Using that same rectangle as the domain-science ROI |

- Polygon / lasso = **point-in-polygon** (or equivalent mask) over pixel
  centers — not “stats inside the bounding box.”
- Minimum area: reject tiny accidental strokes; ask if the outline looks
  unintended.
- Interactive ROI tools are welcome when the scientific choice of region
  matters; default publish/share of such tools is **private** unless the user
  asks otherwise.
- Spectroscopic null-ROI scaling for CP/CM still follows `dichroism.md` when
  forming asymmetry from paired images.

---

## Figure / panel preferences (PEEM)

Cross-apply `figure-layout.md` (journal mm, house font, vector PDF). PEEM-specific:

1. **One job per figure** — e.g. optical context + stable XMCD + short T strip.
   Do not pile azimuth, energy montage, and T strip into one panel farm.
2. Strip **acquisition UI chrome** (software menus, cursors, status bars) from
   every PEEM raster before assembly.
3. Greyscale XMCD is fine; diverging maps only when already standard for that
   product (and zero-centered when showing signed asymmetry).
4. Visual honesty: an optical FOV box must match the PEEM FOV scale class
   (µm-scale FOV on mm-scale crystal context) — no decorative mismatch.
5. T-strip continuity: end on the **same domain family / FOV** that later
   azimuth or fine-structure panels use.
6. Fine structure may be explored as mosaic / wall / strip **previews** before
   freezing the assembled PDF.
7. Keep a living **panel ↔ source ledger** (and a rejected / do-not-use list)
   so bad substitutions do not return.
8. Prefer rebuildable `prepare_*` → `assemble_*` scripts over collage as the
   final source of truth. PNG previews are for chat; judge publication on the
   **PDF**.
9. Ask once per paper set for house style (font family, min/max pt, panel-letter
   format such as `a.` vs `(a)`) and store in `style_dict` — see
   `figure-layout.md` House style. Typical PEEM paper sets use a Nature-like
   double-column width class (~183 mm) and a sans-serif stack (Arial /
   Helvetica) when the user has not stated otherwise — **echo**, do not invent
   a different journal silently.

---

## Caption / claim hygiene

- Label transient textures as transient.
- Do not claim “no domains at low T” from a single noisy frame if the rest of
  the series restabilizes — move weak frames to SI if the user wants them.
- State FOV, edge (L₃/L₂), pol pairing, registration, and ROI definition in
  methods-level notes when reporting numbers.
- Never invent µm/px, sample IDs, or beamtime folders.

---

## Privacy (skill + chat artifacts)

When writing PEEM notes into **this public skill** or any shared doc:

- No absolute paths, cloud-sync roots, Overleaf/project URLs, hostnames,
  logins, or e-mails.
- No personal names, private sample run IDs, or unpublished raw filenames as
  copy-paste literals.
- Prefer generic placeholders: `<data_root>/`, `CP_###`, `CM_###`,
  `analysis/figures/`.
- Project-specific ledgers stay in the **private** paper repo, not here.

---

## Hard rules

- No invent CP/CM pairing, FOV µm, or ROI vertices.
- Raw pair → register → ratio/asym when raw exists; screenshots are fallback.
- Domain science ROI = custom shape unless the user insists on a rectangle.
- Separate T-domain figures from azimuth / k·m figures by default.
- Publication PEEM figures follow `figure-layout.md` (vector-first, house style).
- Sterile exports only in this skill repo (`scripts/privacy_check.sh`).

---

## Checklist

1. User asked PEEM / XMCD imaging / domain FOV / PEEM T-series / PEEM ROI.  
2. CP/CM pairing + shift-correct echoed (or stated unavailable).  
3. ROI shape = lasso/polygon (or user-approved rectangle) with mask stats.  
4. Figure story single-purpose; chrome stripped; ledger updated if swapping sources.  
5. Numbers cite ROI def + clim/flatten method; no private paths in skill text.
