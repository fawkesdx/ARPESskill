# Example: does a fading feature merge, smear, or leave the window?

Follow `reference/spectral-weight-redistribution.md`. Inputs: one normalised,
FD-corrected 2D cut per parameter step (`temperature-series.md` § 3), same crop.

```python
import numpy as np
from scipy.optimize import curve_fit

# maps[P] : array (E, k), counts per sweep x frame, already divided by FD(T) x Gaussian(dE_tot)
# E, k     : axes (eV, 1/A).  EXAMPLE windows below; choose them from the data.
E_WINDOWS = {"near_EF": (-0.03, 0.0), "feature": (-0.06, -0.03), "deeper": (-0.15, -0.10), "all": (-0.25, 0.0)}
K_BINS = {"centre": (0.0, 0.05), "band": (0.05, 0.15), "outside": (0.15, 0.35)}
K_MAX = 0.35

def window_sum(m, e_lo, e_hi, k_lo=0.0, k_hi=K_MAX):
    se = (E >= e_lo) & (E <= e_hi); sk = (np.abs(k) >= k_lo) & (np.abs(k) <= k_hi)
    return m[np.ix_(se, sk)].sum()

# 1. sum rule: per E window and per k bin, every step; the total must stay flat
sumrule = {P: {w: window_sum(m, *E_WINDOWS[w]) for w in E_WINDOWS} for P, m in maps.items()}
kbins = {P: {b: window_sum(m, *E_WINDOWS["all"], *K_BINS[b]) for b in K_BINS} for P, m in maps.items()}

# 2. difference maps: against a reference and successive (look for dipoles = motion)
steps = sorted(maps); ref = steps[-1]
diff_ref = {P: maps[P] - maps[ref] for P in steps}
diff_succ = {(a, b): maps[b] - maps[a] for a, b in zip(steps, steps[1:])}

# 3. fixed-k apex: EDC at k0 (+- a few pixels), Voigt with the fixed resolution
#    -> energy, height, width, area vs P (same k => same matrix element)

# 4. pinned vs free: neighbour pair + feature pair on one crop / one E window
#    pinned: feature centres in [c_lowP - delta, c_lowP + delta]
#    free:   feature centres anywhere in [c_lowP_inner_edge, c_neighbour]
#    report: feature area, neighbour area, their sum vs window_sum() of the same box,
#            chi2(neighbour only) vs chi2(pinned) vs chi2(free)

# 5. moments per side, including a control energy where the feature is absent
def lobe_moments(mdc, side):
    s = (k < 0) if side == "L" else (k > 0)
    y = mdc[s] - np.linspace(mdc[s][0], mdc[s][-1], s.sum())   # edge background
    a = y.sum(); c = (y * k[s]).sum() / a; w = np.sqrt((y * (k[s] - c) ** 2).sum() / a)
    return a, c, w
```

**Report:** verdict line; table "test | merge expects | smear expects | observed | file";
the total over the window per step; caveats (window edges, FD near E_F,
decomposition ambiguity, P-label source).
