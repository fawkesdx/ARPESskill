# Beamline geometry defaults (photon incidence)

Curated **defaults** for soft X-ray / photon-momentum discussions during
**hv → kz** conversion. Always **ask the user** before treating numbers as
final. Prefer values from beamline staff / experiment notes over this table.

See `reference/k-and-kz-conversion.md` § Photon momentum.

## How agents use this

1. Identify beamline / endstation from path, attrs, log, or user.  
2. Look up the row below (or say *unknown beamline*).  
3. If hv ≳ **100 eV** (or user says soft X-ray): warn that photon momentum may
   matter; show the default notes; **ask** accept / edit / ignore.  
4. Do **not** invent incidence angles. If the cell says *unverified*, ask.  
5. Do **not** write a custom photon-momentum corrector unless the user chooses
   package-first option (C) after A/B fail.

**Angle reference (hard):** always ask whether a quoted incidence angle is
measured from the **surface normal** or from the **sample surface** — beamline
pages often quote one without saying. Prefer a geometry sketch or beamline
staff. Then check the sign of the photon-momentum term with the data: the
analyser angle of Γ (k∥ = 0) drifts with hν by about k_ph·sin(θ_normal)/K
(K = 0.5123·√E_kin); the observed drift direction fixes the sign.

## Active curated entries

### ALS MAESTRO (BL 7.0.2)

| Field | microARPES (7.0.2.1) | nanoARPES (7.0.2.2) |
|-------|----------------------|---------------------|
| Facility | ALS | ALS |
| Photon energy range (facility) | ~20–1000 eV (EPU7) | ~20–1000 eV (EPU7) |
| Analyzer (typical) | Scienta-family / deflector setup | R4000 with deflectors (beamline notes) |
| Photon incidence (normal emission) | **55°** (skill default — ask before use) | **55°** (skill default — ask before use) |
| Photon-momentum in stock PyARPES | Not a documented one-click switch | Same |
| Skill default action | At soft X-ray hv: propose **55°**; **ask** accept / edit / ignore | Same |

Facility pages confirm endstations and hv range. Incidence **55°** is the
skill default for both micro and nano (user-confirmed); still **ask** before
treating as final, and prefer staff / experiment notes if they disagree.
Record the chosen value in the project manifest / npz `assumptions`.

### ALBA LOREA (BL20) — soft X-ray ARPES active

| Field | Value |
|-------|--------|
| Facility | ALBA Synchrotron |
| Endstation | BL20 LOREA |
| Photon energy range | ~10–1000 eV (VUV + soft X-ray ARPES feasible ~200–600 eV per beamline notes) |
| Analyzer (typical) | Hemispherical (MBS A-1 / LOREA endstation docs) |
| Photon incidence (normal emission) | **35° from the surface normal = 55° from the sample surface.** The beamline table's “Incidence angle for normal emission = 55 deg” is measured **from the surface** (confirmed with a beamline geometry sketch). Using 55° from the normal swaps the in-plane and out-of-plane photon-momentum components (k_z error of a few 0.01 Å⁻¹ at 140–500 eV). |
| Source | [ALBA LOREA sample environments](https://www.cells.es/en/instruments/beamlines/bl20-lorea/sample-environments-preparation); overview [BL20 LOREA](https://www.cells.es/en/instruments/beamlines/bl20-lorea) |
| Photon-momentum in stock PyARPES | Not a documented one-click switch — still **ask** before any custom correction |
| Skill default action | At soft X-ray hv: propose **35° from the normal** (55° from the surface); **ask** accept / edit / ignore |

### SOLEIL ANTARES — nanoARPES

| Field | Value |
|-------|--------|
| Facility | SOLEIL Synchrotron |
| Endstation | ANTARES (nanoARPES) |
| Photon incidence (normal emission) | **45°** (skill default — user-confirmed; still **ask** before use) |
| Analyzer slit | **Horizontal**, **not rotatable** (fixed orientation) |
| PyARPES plugin | `arpes.endstations.plugin.ANTARES.ANTARESEndstation` |
| Source | User-confirmed skill default (prefer staff / experiment notes if they disagree) |
| Photon-momentum in stock PyARPES | Not a documented one-click switch — still **ask** before any custom correction |
| Skill default action | At soft X-ray hv: propose **45°**; echo **fixed horizontal slit**; **ask** accept / edit / ignore |

Do **not** invent slit rotation or vertical-slit geometry for ANTARES.

## Postponed

### SLS soft X-ray ARPES

**Status:** postponed — facility / soft X-ray ARPES in **dark time** (do not
curate incidence defaults until operations resume and numbers are confirmed).

If user data are from SLS soft X-ray ARPES now: say postponed; **ask** for
incidence / geometry from their experiment notes; do not invent SLS angles.

## Adding another beamline

Append a section with: facility, endstation, hv range, analyzer, incidence
(with **source citation**), and whether PyARPES plugin exists. Never copy
angles from an unrelated beamline.
