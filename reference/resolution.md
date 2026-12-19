# Experimental resolution estimates

**Gate:** user asks resolution / broadening budget, soft X-ray / near-EF needs
a stated width, or FD / EF fits need σ — **not** default overview.

**Docs:** `arpes.analysis.resolution` —
`total_resolution_estimate`, `thermal_broadening_estimate`,
`analyzer_resolution_estimate`, `beamline_resolution_estimate`

Capabilities: `resolution_total`, `resolution_parts`, `resolution_in_fits`,
`refit_audit` — `backend-capability-map.md`.

Fits that **use** a resolution (Voigt Gaussian, FD broadening, forward
convolution) and the audit after a resolution change → § Resolution inside fits.

---

## Package reality

- **`total_resolution_estimate`**: quadrature sum of beamline + analyzer
  (+ optional thermal).  
- **Thermal:** from `S.temp` via `thermal_broadening_estimate` — works when T
  is on the data.  
- **Analyzer / beamline tables:** stock PyARPES calibrations are **endstation-
  specific** (notably MERLIN / BL403). Other endstations (MAESTRO, ANTARES, …)
  often **KeyError** / `NotImplementedError` — **do not invent** pass-energy
  formulas. State failure; **ask** user widths or skip that part.

ANTARES: slit is **horizontal, fixed** (`beamline-geometry.md`) — do not assume
rotatable slit settings in resolution discussion.

---

## Recipe

1. Try package helpers; catch missing endstation tables.  
2. Report a **table** of what succeeded:

| Part | API | If missing |
|------|-----|------------|
| Thermal | `thermal_broadening_estimate` | Ask T or skip |
| Analyzer | `analyzer_resolution_estimate` | Ask / skip — no invent |
| Beamline | `beamline_resolution_estimate` | Ask / skip — no invent |
| Total | `total_resolution_estimate` | Only if parts available, or report partial |

3. State units (**eV** vs **meV** — package `meV=` flag).  
4. If used for FD / EF / near-EF (`near-ef-gap.md`): echo which estimate (or
   user σ) entered the fit.  
5. Optional: `include_thermal_broadening=True` on total — **state** on/off.

```python
from arpes.analysis.resolution import (
    total_resolution_estimate,
    thermal_broadening_estimate,
    analyzer_resolution_estimate,
    beamline_resolution_estimate,
)

# Prefer meV=True for readable numbers; state units
# try:
#     dE_th = thermal_broadening_estimate(data, meV=True)
#     dE_an = analyzer_resolution_estimate(data, meV=True)  # may fail
#     dE_bl = beamline_resolution_estimate(data, meV=True)  # may fail
#     dE = total_resolution_estimate(data, include_thermal_broadening=True, meV=True)
# except (KeyError, NotImplementedError, AttributeError) as e:
#     # report which part failed; ask user or use thermal-only
```

---

## Resolution inside fits

**Gate:** any EDC / MDC / FD fit whose lineshape contains an instrumental
Gaussian, or the user asks "are the widths deconvolved?", or a resolution
value changes after results were quoted.

### 1. Which number is the total

- A header field called "energy resolution" (or similar) is often **one
  contribution** (beamline / monochromator only, or analyzer only). Read its
  name and the facility documentation; never assume it is the total.
- **Measure the total** from a Fermi-edge fit: a polycrystalline metal
  reference, or the sample edge at a known T, fitted with FD(T) ⊗ Gaussian
  (`near-ef-gap.md`). Report σ and FWHM, and which T entered the FD.
- If the edge gives a much larger width than the header value, the header value
  is a part, not the total. If the edge width suggests a higher T than the
  label, say so (the T label or the thermal contact may be wrong).
- Energy-summing an MDC over n pixels adds a box of width n·ΔE_pix
  (σ ≈ n·ΔE_pix/√12) in quadrature; state it or show it is negligible.

### 2. Energy → momentum Gaussian (MDC)

The momentum Gaussian of a band is **not** one number for the whole cut:

`FWHM_k = sqrt( Δk_ang² + (ΔE_tot / v)² )`

- `Δk_ang`: angular resolution converted at the kinetic energy (state it).
- `ΔE_tot / v`: energy resolution projected through the band velocity
  `v = dE/dk` of **that** band. A slow band has a wider momentum Gaussian.
- In a multi-band MDC fit use **one Gaussian per band (or per L/R pair)** from
  its own velocity. A single Gaussian for all bands is acceptable only if the
  results do not change; check and report both.
- If `ΔE_tot / v` is computed with a partial ΔE (e.g. beamline only), the Voigt
  is in effect a pure Lorentzian and every quoted width is an **upper limit**.

### 3. EDC fits and the Fermi function

- EDC peak fits near E_F: Voigt with Gaussian FWHM = ΔE_tot, times
  FD(T) ⊗ Gaussian(ΔE_tot). A Lorentzian with no resolution reports
  Γ_Lorentz + resolution; say "apparent width" if you keep it.
- Every FD division / multiplication (weight tests, sum rules, symmetrisation)
  uses the **same** ΔE_tot as the peak fits. One resolution per dataset, one
  place in the code (a config module), echoed in every report.

### 4. Width caps and other rules that hide a resolution

Rules written for Lorentzian-only fits can break when a realistic Gaussian is
added. Example: "cap each Lorentzian at 1.5 × its value near E_F" pins every
point once the near-E_F Lorentzian of a resolution-limited band goes to ≈ 0.
Re-express such rules on the **apparent (Voigt) FWHM**; then they reduce to the
old rule when the Gaussian is negligible. Report how many points sit on a cap
before and after.

### 5. Refit audit after a resolution change

When the resolution in published or circulated fits turns out wrong:

1. **Copy, do not overwrite:** new scripts / outputs with a suffix
   (`*_res.*`); originals untouched.
2. **Reproduction mode:** the new code run with the **old** resolution must
   reproduce the old outputs (bit-identical, or state the tolerance). Only
   then are old → new differences attributable to the resolution alone.
3. **Every quoted number, old vs new**, in one table generated by a script
   (`quoted_numbers.json`), with a "moved?" column = |change| > quoted error.
4. Expect: **intercepts move, slopes rarely do.** Widths and Γ₀ shrink by
   about the resolution; dΓ/dT, λ, peak positions and area ratios are usually
   stable. Quantities built from an intercept (e.g. the T at which Γ(T) reaches
   a binding energy) can move far more than their inputs. Check those first.
5. If re-deriving a whole multi-step chain changes a result even at the old
   resolution, the result depends on an earlier step (seeds, line picks,
   caps), not on the resolution. Say so and confirm it with an independent
   method (e.g. a fixed-k EDC for a band apex) instead of trusting the chain.
6. List which conclusions change and which do not; draft replacement wording
   for the methods text, and leave applying it to the user.

---

## Default report

- Parts obtained + total (or partial).  
- Endstation / whether tables existed.  
- Link to geometry slit notes when relevant (e.g. ANTARES fixed horizontal).  
- No silent overwrite of a user-stated resolution.

---

## Do not

- Invent analyzer radius / slit / pass-energy math when package fails.  
- Claim MERLIN tables apply to ANTARES / MAESTRO.  
- Skip stating units.  
- Treat estimate as measured Fermi-edge width without saying so.
- Use a header resolution field as the total without checking it against a
  Fermi-edge fit.
- Use one momentum Gaussian for bands with very different velocities without
  showing it does not matter.
- Fit near-E_F EDC peaks with no resolution and quote the width as intrinsic.
- Overwrite published fit outputs when refitting; skip the reproduction run.

---

## Checklist

1. User asked or workflow needs a width.  
2. Tried package; failures stated per part.  
3. Units + thermal-in-total on/off echoed.  
4. Downstream FD/EF uses stated source (estimate vs user).
5. Fits: total ΔE from an edge fit; per-band momentum Gaussian from v;
   same ΔE in every FD step; caps on apparent FWHM.
6. After a resolution change: reproduction run, old-vs-new table of every
   quoted number, list of conclusions that change.
