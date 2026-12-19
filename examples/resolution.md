# Example: resolution estimates

Follow `reference/resolution.md`.

```python
from arpes.analysis.resolution import (
    total_resolution_estimate,
    thermal_broadening_estimate,
    analyzer_resolution_estimate,
    beamline_resolution_estimate,
)

# Thermal often works if S.temp present:
# dE_th = thermal_broadening_estimate(data, meV=True)

# Analyzer / beamline need endstation calibration tables (e.g. MERLIN).
# On ANTARES / MAESTRO these may raise — catch, ask user, do not invent.
# try:
#     dE_an = analyzer_resolution_estimate(data, meV=True)
#     dE_bl = beamline_resolution_estimate(data, meV=True)
#     dE = total_resolution_estimate(
#         data, include_thermal_broadening=True, meV=True
#     )
# except (KeyError, NotImplementedError, AttributeError) as e:
#     print("partial only:", e)

# ANTARES: fixed horizontal slit — see beamline-geometry.md
```

**Report:** parts + units; which failed; what entered FD/EF if used.

## Resolution inside fits (`reference/resolution.md` § Resolution inside fits)

```python
import numpy as np

# One config module, imported by every fit and FD step. EXAMPLE values only.
DE_TOT = 0.020      # eV, total FWHM from a Fermi-edge fit (FD(T) x Gaussian), NOT a header part
DK_ANG = 0.010      # 1/A, angular resolution at this kinetic energy
V_BAND = {"outer": 1.6, "inner": 1.0}   # eV*A, one velocity per band / pair (from the dispersion fit)

def gauss_k(pair):
    """Momentum Gaussian FWHM for one band: sqrt(dk_ang^2 + (dE/v)^2)."""
    return np.hypot(DK_ANG, DE_TOT / V_BAND[pair])

# MDC multi-band: Voigt per pair with its own fixed Gaussian
# for pair in V_BAND: params[f"{pair}_sigma"].set(value=gauss_k(pair) / 2.3548, vary=False)

# EDC near E_F: Voigt (Gaussian FWHM = DE_TOT) times FD(T) convolved with the same Gaussian
# Width cap on the apparent FWHM (Voigt), not on the Lorentzian part:
def voigt_fwhm(fl, fg):  # Olivero approximation
    return 0.5346 * fl + np.sqrt(0.2166 * fl**2 + fg**2)

# Refit audit: RES_MODE = "new" | "old"; run "old" first and assert it reproduces the archived output
# assert np.allclose(new_old_mode["width"], archived["width"], rtol=0, atol=1e-12)
# then write quoted_numbers.json: {name: {old, new, err, moved: abs(new-old) > err}}
```

**Report:** ΔE_tot and its source (edge fit, T used), Δk_ang, v per band and the
resulting Gaussian per band; caps hit before/after; for a refit, the
reproduction check and the old-vs-new table.
