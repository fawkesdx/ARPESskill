# Example: PEEM / XMCD domain FOV

Follow `reference/peem.md`. Needs paired CP/CM image stacks (or a stated
single-pol fallback) and a user ROI.

```python
import numpy as np
# from skimage.registration import phase_cross_correlation  # if used — echo

# cp[t, y, x], cm[t, y, x] = load paired stacks (drop unpaired)
# shift = phase_cross_correlation(cp[t0], cm[t0], upsample_factor=10)
# cm_al = shift_array(cm, shift)   # ask before permanent write

# xmcd = (cp - cm_al) / (cp + cm_al + eps)   # or lab ratio; echo formula

# points = [(x0, y0), (x1, y1), ...]  # lasso / polygon in crop pixels
# mask = point_in_polygon_mask(xmcd.shape[-2:], points)
# pix = xmcd[t, mask]
# mean, std = float(pix.mean()), float(pix.std())
# p10, p90 = np.percentile(pix, [10, 90])
# contrast = float(p90 - p10)

# export JSON: points_crop + points_full (if crop offset known)
```

**Figure:** optical context + stable XMCD + short T strip; strip UI chrome;
Nature-like width / house font via `figure-layout.md`. Keep azimuth / k·m
out of this figure unless the user merges stories.

**Report:** pairing, registration, ROI vertices, mean / σ / p90−p10, clim /
flatten method, output paths under `analysis/` (no private roots).
