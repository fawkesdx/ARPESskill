# Paper campaign: from analysis to submitted figures

**Gate:** the user is turning ARPES results into a paper (figures, captions,
manuscript text, collaborator data, several agents or sessions). Not needed for a
one-off quick report.

This file is about **how to work**, not about a single analysis recipe. The
physics recipes stay in their own references; this file says how to decide what
goes into a figure, how to keep files and claims straight over weeks, and how to
work with the user, collaborators and other agents.

---

## 1. How to think before a figure

1. **Ask what the figure must show, then check the data shows it.** A panel is
   built only after the signal is confirmed numerically (e.g. a dichroism
   asymmetry above the normalisation artefact, a replica above the control
   correlations). If the user says "I don't see it", check numerically and say so
   plainly; drop the panel rather than decorate noise.
2. **Show alternatives side by side before a choice that changes labels.**
   V₀, Γ position, cut direction, energy reference: render both options at the
   same scale and let the user pick (`k-and-kz-conversion.md` § Supercell vs
   observed periodicity). Record the decision and the rejected value.
3. **Every derived claim gets a second estimator.** Before a sentence like "X does
   not follow the band" or "no crossing", rerun the quantity with a second fitting
   pipeline (other background, window, reduction). If the conclusion changes,
   downgrade it to "not resolved / not established". See
   `hypothesis-tests.md` § E and § 4 below.
4. **Keep the main figure for robust results.** Move phenomenological or
   model-dependent diagnostics (width minima, conditional counts, fit sensitivity
   studies) to a supplementary figure with their assumptions printed on it.
5. **Prefer one documented method per published number.** If two extraction
   methods exist (e.g. a finite-energy radius vs an extrapolated k_F), pick one for
   the main panel, label it exactly, and keep the other in the supplement.

## 2. Wording rules for results

| Situation | Write | Not |
|-----------|-------|-----|
| Feature not seen | "not resolved in these data" | "absent", "removed" |
| Hypothesis not supported | "no resolved crossing is demonstrated" | "not a Dirac point" (unless excluded by a real test) |
| Range over fit windows / backgrounds | "fit-sensitivity range" | "error bar", "confidence interval" |
| Radius measured at E − E_F = −δ | "(k_R − k_L)/2 at −δ" | "k_F" |
| Linear extrapolation to E_F | "extrapolated k_F (window …)" | "k_F" without method |
| Area → carriers | "conditional estimate, one circular non-degenerate 2D pocket, per surface cell" | "electrons donated" |
| Dosing time with gaps / tests in between | "nominal time" + measured proxy (core-level ratio) | calibrated dose |
| Γ/A from a chosen V₀ | "plane assignment within the V₀ = … model" | "measured Γ / A" |
| Common energy shift that superposes one band | "this band shifts by ΔE" | "rigid band shift" of all bands |
| Fit nuisance parameter (k-origin, scale) | "fit nuisance parameter" | a physical displacement |

Novelty: check the literature boundary before writing "first". Earlier work may
contain the same measurement in its supplement. State what is new as the
combination (sample regime + energy range + quantified response), not as a
first.

## 3. Calibration provenance (per panel)

- Record for every panel: data file / scan, reduction (detector-curvature
  correction or not, which Fermi-edge reference), energy and k windows, colour
  limits, V₀ and work function, Γ convention.
- Never stack a legacy fixed shift (e.g. an old "+N meV" correction of a
  previous reduction) on data that is already referenced to its own Fermi edge.
- When two reductions coexist, say which panel uses which. Name analysis
  pipelines by their reduction and fit choices ("Cu-corrected, linear
  background"), never by software or agent names.
- A geometry number from a web page is checked against the beamline sketch or
  staff (`beamline-geometry.md`: angle from surface vs from normal).

## 4. Figure workflow

- **Working file has no suffix** (`FigureN.pdf`); before any change copy it to
  the next free `FigureN_vM.pdf`. Never overwrite the only copy.
- **Clean submission folder**: only the manuscript source, bibliography and the
  final figure files; no checkpoints, scripts or previews. When a working figure
  changes and the user approves, copy it there and update its caption.
- **Change only what was asked.** "Replace panel c, keep the rest" means rebuild
  from the existing assembly with one panel swapped, not a redesign.
- **Revert fast.** When the user rejects a trial ("looks bad, revert"), restore
  the last accepted version exactly, from the checkpoint or saved script.
- **Placeholders** for data not yet supplied are empty, labelled axes marked
  PLACEHOLDER. Never digitise someone else's slide or report image into a
  data panel; a reference image may sit in a separate, clearly labelled file.
- **Drafts from another agent's handoff** go to a draft folder first; they do
  not replace submission files until the user approves.
- Check every figure at print size (letters, smallest text, overlaps,
  colour-key collisions) before showing it.
- Keep the production script next to the data products and make it rerunnable;
  record inputs in a short provenance table (panel → file → processing).

House style defaults are in `figure-layout.md` § House style.

## 5. Manuscript text

- Do not add or rewrite manuscript prose unless the user asks. Small
  caption edits that keep a caption in step with an approved figure change are
  allowed; say exactly what changed and keep a backup of the source.
- When text is out of date with the figures, list the stale passages for the
  user instead of silently rewriting them.
- Captions state: photon energy, polarization, temperature, integration windows,
  colour scaling (shared or per panel), V₀ and Γ convention, fit model, what
  bars mean, and nominal vs measured quantities. Unknown metadata stays an
  explicit TODO, never an invented value.

## 6. Calculations from collaborators

- Identify each calculation (code, functional, U, SOC, magnetic state, cell,
  lattice constants) before using it; never mix two calculations in one panel.
- Compare the calculated magnetic moment (and lattice) with measurement as a
  sanity check on U and structure; report a mismatch as a limitation.
- If a rerun is needed, ask for the minimum that changes the comparison (e.g.
  one parameter changed, same cell and Wannier setup so existing unfolding
  scripts still work) before asking for a full parameter scan.
- Folded supercell bands are not compared with ARPES without unfolding
  (`data-vs-calculation.md`).

## 7. Collaborators, data ownership, authorship

- Characterization data from another group may be destined for their own paper:
  ask before using it, keep our use minimal, plan mutual citation.
- Confirm sample provenance (growth batch) before writing "same crystal".
- Author list, order, contributions and acknowledgements come from the user;
  disambiguate clashing initials by adding the next letter of the surname to
  each, and ask before
  inventing a contribution.
- Emails: draft only; send only when the user explicitly says send. Keep
  requests to collaborators short and prioritised.

## 8. Several agents, several sessions

- Exchange work through **handoff files** in the project, not chat memory. A
  handoff states: goal, files and their roles, what is settled (do not change),
  what is stale, current numbers with their estimator, claim boundaries
  (supported / conditional / not established), pending inputs, and whether the
  next agent may touch submission files.
- When another agent's audit corrects your earlier claim, acknowledge it,
  adopt the safer statement and record the change in the provenance note.
- Before writing a file another process may have touched, check its timestamp
  and content; do not overwrite blindly.
- Keep a short project note per figure (decisions, numbers, open items) so a new
  session can resume without re-deriving them.

## Checklist

- [ ] Signal confirmed numerically before building the panel
- [ ] Alternatives shown before a label-changing choice; decision recorded
- [ ] Derived claims checked with a second estimator; wording from § 2
- [ ] Per-panel calibration provenance written down; no stacked legacy shifts
- [ ] Checkpoint `_vM` made; submission folder clean; caption updated
- [ ] Print-size check done; colour scaling stated
- [ ] No manuscript text added unasked; stale text listed
- [ ] Collaborator data / emails handled per § 7
