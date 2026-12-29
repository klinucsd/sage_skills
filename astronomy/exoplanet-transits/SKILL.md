---
name: exoplanet-transits
description: "Exoplanet transit data from NASA. Use when the user wants to: fetch transiting exoplanet metadata from the NASA Exoplanet Archive; download TESS or Kepler photometry from NASA MAST; phase-fold a light curve to reveal a transit; analyze transit depth, duration, or radius ratio; produce a transit summary plot. Pure data skill — Python functions only, no UI."
---

# exoplanet-transits — Data Skill

This skill provides **data only** — fetching from NASA APIs, processing photometry,
and computing transit parameters. It contains no UI logic and has no agent-runtime
dependencies — usable from any Python environment.

## Dependencies

```
pip install lightkurve astropy requests
```

(Some hosts pre-install `requests`; `lightkurve` and `astropy` are typically not.)

---

## Execution rules — read before writing any code

- Save every script to a `.py` file, then run it with `python /path/to/script.py`. Never use heredoc (`python << 'EOF'`). Never chain commands with `&&`.
- Never call `plt.show()` in scripts. Save to a PNG with `plt.savefig(...)` and print the path.
- Steps 2-4 below each have an "Inputs" section listing the values they need (planet name, period, etc.). Set those values at the top of your script — either by combining all steps into one script (simplest), or by carrying values across separate scripts via your framework's variable-passing mechanism.

---

## Step 1 — Fetch the transiting-exoplanet catalog

Pure data step. Produces one kernel variable:

| Variable  | Type            | Contents |
|-----------|-----------------|----------|
| `planets` | list of dicts   | Each dict has the NASA Exoplanet Archive fields below |

Each item has these keys: `pl_name`, `hostname`, `pl_orbper` (orbital period, days),
`pl_trandep` (transit depth, **percent**: 1.5 means 1.5%), `pl_tranmid` (time of one
transit center, BJD), `pl_trandur` (transit duration, hours), `pl_rade` (planet radius, R⊕),
`pl_bmasse` (planet mass, M⊕), `sy_vmag` (host star V magnitude),
`st_teff` (host star Teff, K), `st_rad` (host star radius, R☉). Any field except the name,
period, radius and magnitude can be missing (`None`) for some planets.

Items are sorted alphabetically by `pl_name`.

```python
import requests

# Fallback list of well-known bright transiting exoplanets, used if the NASA
# Exoplanet Archive API is slow / unreachable. Each dict has the same keys as
# the live API.
_FALLBACK_PLANETS = [
    {"pl_name": "HD 209458 b",  "hostname": "HD 209458",  "pl_orbper": 3.52474859,  "pl_trandep": 1.5, "pl_tranmid": 2451659.93742, "pl_trandur": 3.072, "pl_rade": 15.59, "pl_bmasse": 219.5, "sy_vmag": 7.65,  "st_teff": 6117.0, "st_rad": 1.20},
    {"pl_name": "HAT-P-11 b",   "hostname": "HAT-P-11",   "pl_orbper": 4.888,  "pl_trandep": 0.4342, "pl_tranmid": 2454957.8132067, "pl_trandur": 2.356, "pl_rade":  4.36, "pl_bmasse":  26.0, "sy_vmag": 9.47,  "st_teff": 4780.0, "st_rad": 0.75},
    {"pl_name": "WASP-18 b",    "hostname": "WASP-18",    "pl_orbper": 0.94145223,  "pl_trandep": 1.041, "pl_tranmid": 2456740.8056, "pl_trandur": 2.21, "pl_rade": 13.40, "pl_bmasse": 3260.0,"sy_vmag": 9.29,  "st_teff": 6400.0, "st_rad": 1.24},
    {"pl_name": "WASP-76 b",    "hostname": "WASP-76",    "pl_orbper": 1.80988198,  "pl_trandep": 1.178, "pl_tranmid": 2458080.626165, "pl_trandur": 3.8, "pl_rade": 21.40, "pl_bmasse": 617.0, "sy_vmag": 9.52,  "st_teff": 6250.0, "st_rad": 1.76},
    {"pl_name": "WASP-121 b",   "hostname": "WASP-121",   "pl_orbper": 1.27492504,  "pl_trandep": 1.5018, "pl_tranmid": 2460245.02038, "pl_trandur": 2.905, "pl_rade": 19.54, "pl_bmasse": 557.0, "sy_vmag": 10.44, "st_teff": 6460.0, "st_rad": 1.46},
    {"pl_name": "HAT-P-7 b",    "hostname": "HAT-P-7",    "pl_orbper": 2.20474,  "pl_trandep": 0.6, "pl_tranmid": 2454954.358572, "pl_trandur": 3.882, "pl_rade": 15.97, "pl_bmasse": 510.0, "sy_vmag": 10.46, "st_teff": 6350.0, "st_rad": 1.84},
    {"pl_name": "GJ 436 b",     "hostname": "GJ 436",     "pl_orbper": 2.64388312,  "pl_trandep": 0.6819, "pl_tranmid": 2454510.80162, "pl_trandur": 1.005, "pl_rade":  4.22, "pl_bmasse":  22.4, "sy_vmag": 10.61, "st_teff": 3416.0, "st_rad": 0.46},
    {"pl_name": "WASP-12 b",    "hostname": "WASP-12",    "pl_orbper": 1.091418901,  "pl_trandep": 1.5378, "pl_tranmid": 2457607.519305, "pl_trandur": 3.001, "pl_rade": 19.40, "pl_bmasse": 447.0, "sy_vmag": 11.69, "st_teff": 6300.0, "st_rad": 1.60},
    {"pl_name": "WASP-39 b",    "hostname": "WASP-39",    "pl_orbper": 4.0552941,  "pl_trandep": 2.3435, "pl_tranmid": 2455342.96913, "pl_trandur": 2.803, "pl_rade": 14.17, "pl_bmasse":  90.0, "sy_vmag": 12.09, "st_teff": 5400.0, "st_rad": 0.90},
    {"pl_name": "WASP-6 b",     "hostname": "WASP-6",     "pl_orbper": 3.3610026,  "pl_trandep": 2.4082, "pl_tranmid": 2454596.4326, "pl_trandur": 2.569, "pl_rade": 13.39, "pl_bmasse": 171.0, "sy_vmag": 11.90, "st_teff": 5450.0, "st_rad": 0.87},
    {"pl_name": "WASP-17 b",    "hostname": "WASP-17",    "pl_orbper": 3.73543,  "pl_trandep": 1.7, "pl_tranmid": 2454592.80154, "pl_trandur": 4.423, "pl_rade": 21.44, "pl_bmasse": 159.0, "sy_vmag": 11.60, "st_teff": 6650.0, "st_rad": 1.58},
    {"pl_name": "GJ 3470 b",    "hostname": "GJ 3470",    "pl_orbper": 3.3366496,  "pl_trandep": 0.6766, "pl_tranmid": 2455983.70421, "pl_trandur": 1.898, "pl_rade":  4.75, "pl_bmasse":  14.0, "sy_vmag": 12.27, "st_teff": 3600.0, "st_rad": 0.48},
]

planets = []
print("Fetching transiting exoplanets from NASA Exoplanet Archive...")
try:
    url = "https://exoplanetarchive.ipac.caltech.edu/TAP/sync"
    query = (
        "SELECT pl_name, hostname, pl_orbper, pl_trandep, pl_tranmid, pl_trandur, pl_rade, pl_bmasse, "
        "sy_vmag, st_teff, st_rad, ra, dec "
        "FROM pscomppars "
        "WHERE tran_flag=1 AND sy_vmag < 12.5 AND pl_orbper < 15 "
        "AND pl_orbper IS NOT NULL AND pl_rade IS NOT NULL AND sy_vmag IS NOT NULL "
        "ORDER BY pl_name ASC"
    )
    resp = requests.get(url, params={"query": query, "format": "json"}, timeout=60)
    resp.raise_for_status()
    rows = resp.json()
    planets = [p for p in rows if p.get("pl_orbper") and p.get("sy_vmag")]
    print(f"Got {len(planets)} planets from NASA Exoplanet Archive.")
except Exception as e:
    print(f"NASA Exoplanet Archive unavailable ({e}). Using built-in fallback list.")
    planets = list(_FALLBACK_PLANETS)

planets = sorted(planets, key=lambda p: p["pl_name"])
print(f"Catalog ready: {len(planets)} entries (sorted by planet name).")
```

After this script runs, `planets` holds the catalog. Pick a planet (interactively,
by name, or by index) and extract the fields Steps 2-4 need:

```python
chosen = planets[0]                       # or whichever row matches the user's choice
target_planet  = chosen["pl_name"]        # planet name
target_star    = chosen["hostname"]       # host star name
orbital_period = chosen["pl_orbper"]      # orbital period in days
planet_data    = chosen                   # full record, used in the summary card
```

Use these variable names in Steps 2-4 below, or rename them and update the
references consistently.

---

## Step 2 — Download a TESS / Kepler light curve

**Inputs** (set at top of script, from Step 1):
- `target_star` — host star name (e.g. `"HD 209458"`)
- `target_planet` — planet name for plot titles (e.g. `"HD 209458 b"`)

**Outputs:** `lc` (lightkurve `LightCurve`), `lc_mission` (str). Saves `lc_raw.csv`
(columns `time_bjd`, `flux`, `flux_err`) and `lc_raw.png`.

MAST often does not know the component letter of a double star ("DS Tuc A"), so the
script also tries the name without it, and stops at the first name that has data.
Each search can take a minute: do not test a longer list of names.

```python
import re
import lightkurve as lk
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import warnings
warnings.filterwarnings("ignore")

# Set from your Step 1 selection
target_star   = "HD 209458"
target_planet = "HD 209458 b"

names = [target_star]
system_name = re.sub(r"\s+[A-C]$", "", target_star)
if system_name != target_star:
    names.append(system_name)

result, lc_mission, search_name = [], None, None
for options, label in [({"mission": "TESS", "exptime": "short"}, "TESS"),
                       ({"mission": "Kepler", "exptime": "short"}, "Kepler"),
                       ({}, "any")]:
    for name in names:
        print(f"Searching NASA MAST for {name} ({label})...")
        result = lk.search_lightcurve(name, **options)
        if len(result) > 0:
            lc_mission, search_name = label, name
            break
    if len(result) > 0:
        break
if len(result) == 0:
    raise RuntimeError(f"No light curves found for {target_star} on NASA MAST")
print(f"Found {len(result)} light curve(s) under '{search_name}' — mission: {lc_mission}")

n_dl = min(3, len(result))
lc = result[:n_dl].download_all().stitch().normalize()
# Clip only upward spikes (flares, cosmic rays). Clipping downward would delete the transit.
lc = lc.remove_nans().remove_outliers(sigma_lower=float("inf"), sigma_upper=5)

t_bjd = np.asarray(lc.time.jd, dtype=float)
flux  = np.ma.filled(np.ma.asarray(lc.flux.value, dtype=float), np.nan)
err   = np.ma.filled(np.ma.asarray(lc.flux_err.value, dtype=float), np.nan)
print(f"Light curve: {len(lc):,} points from {n_dl} of {len(result)} light curve(s), "
      f"spanning {t_bjd[-1] - t_bjd[0]:.1f} days")

pd.DataFrame({"time_bjd": t_bjd, "flux": flux, "flux_err": err}).to_csv(
    "lc_raw.csv", index=False, float_format="%.8f")
print("Saved raw light curve → lc_raw.csv")

fig, ax = plt.subplots(figsize=(12, 3))
ax.plot(t_bjd - 2457000, flux, "k.", ms=0.8, alpha=0.35, rasterized=True)
ax.set_xlabel("Time (BJD − 2457000, days)")
ax.set_ylabel("Normalized Flux")
ax.set_title(f"{target_planet} — Raw {lc_mission} Light Curve ({len(lc):,} points)")
plt.tight_layout()
plt.savefig("lc_raw.png", dpi=150, bbox_inches="tight")
plt.close()
print("Saved plot → lc_raw.png")
```

`lc_raw.csv` is how the light curve is passed to Step 3. Do not use `lc.write(...)` with
`lk.read(...)`: files written that way cannot be read back.

---

## Step 3 — Phase-fold the light curve

**Inputs** (set at top of script):
- `lc_raw.csv` from Step 2
- `target_planet` — for plot titles
- `planet_data` — the record from Step 1 (`pl_orbper`, `pl_tranmid`, `pl_trandur`,
  `pl_trandep`, `st_rad`)

**Outputs:** `transit_depth` (fraction), `transit_duration` (days), `rp_rs`, and the
folded arrays. Saves `lc_folded.png`, `transit_fit.json` and `folded_data.npz`.

The script handles what a plain fold gets wrong, so run it as it is:
- **Transit center.** `lc.fold(period=...)` alone puts phase 0 at the first data point, not
  at the transit. The script passes the published transit time as `epoch_time`.
- **Drift.** A published period is rounded, and over years of orbits the predicted transits
  drift by hours. The script corrects the period slightly if that lines the transits up.
- **Active stars.** Starspots change the brightness by more than the transit does. The
  script divides out a smooth baseline fitted on both sides of each transit.

```python
import json
import lightkurve as lk
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from scipy.optimize import least_squares
import warnings
warnings.filterwarnings("ignore")

# Inputs — set from Step 1
target_planet = "HD 209458 b"
planet_data   = {"pl_orbper": 3.52474859, "pl_tranmid": 2451659.93742,
                 "pl_trandur": 3.072, "pl_trandep": 1.5, "st_rad": 1.19}

orbital_period = float(planet_data["pl_orbper"])
df = pd.read_csv("lc_raw.csv").dropna(subset=["time_bjd", "flux"])
t, f = df["time_bjd"].to_numpy(), df["flux"].to_numpy()

# Expected duration in days; estimated from the star's size if not published
if planet_data.get("pl_trandur"):
    dur = float(planet_data["pl_trandur"]) / 24
else:
    dur = 13 / 24 * (orbital_period / 365.25) ** (1 / 3) * float(planet_data.get("st_rad") or 1.0)
half_window = min(3 * dur, 0.45 * orbital_period)

def from_center(times, center, period):
    """Days from the nearest transit center."""
    return (times - center + 0.5 * period) % period - 0.5 * period

# --- 1. Transit center: published time and period, checked against the data ---
trend = pd.Series(f, index=pd.to_timedelta(t - t[0], unit="D")).rolling(
    pd.Timedelta(days=4 * dur), center=True, min_periods=10).median().to_numpy()
flat = f / trend
noise = 1.4826 * np.nanmedian(np.abs(flat - np.nanmedian(flat)))

def dip_strength(center, period):
    inside = np.abs(from_center(t, center, period)) < 0.4 * dur
    if inside.sum() < 10:
        return -np.inf
    return (1 - np.nanmean(flat[inside])) / noise * np.sqrt(inside.sum())

archive_period = orbital_period
if planet_data.get("pl_tranmid"):
    epoch = float(planet_data["pl_tranmid"])
    # try small period corrections that move the farthest transit by at most `reach`
    orbits = max(np.abs(t - epoch).max() / orbital_period, 1)
    reach = min(0.25 * orbital_period, max(2 * dur, 0.25))
    trials = orbital_period + np.arange(-reach, reach, dur / 20) / orbits
    strength = np.array([dip_strength(epoch, p) for p in trials])
    if strength.max() > 7 and strength.max() > 1.1 * dip_strength(epoch, orbital_period):
        orbital_period = float(trials[strength.argmax()])
    print(f"Transit center: published time; period {orbital_period:.6f} d (archive {archive_period} d)")
else:
    trials = np.median(t) + np.arange(-0.5, 0.5, dur / 20 / orbital_period) * orbital_period
    epoch = float(trials[np.argmax([dip_strength(c, orbital_period) for c in trials])])
    print(f"Transit center: no published time; found in the data at BJD {epoch:.4f}")

# --- 2. Flatten around each transit, then fold with lightkurve ---
number = np.round((t - epoch) / orbital_period).astype(int)
near = np.abs(from_center(t, epoch, orbital_period)) < half_window
seg_t, seg_f, transit_depths = [], [], []
for n in np.unique(number[near]):
    k = near & (number == n)
    x, y = t[k] - (epoch + n * orbital_period), f[k]
    outside, inside = np.abs(x) > 0.75 * dur, np.abs(x) < 0.35 * dur
    # need data in the transit and on both sides of it
    if inside.sum() < 5 or (outside & (x < 0)).sum() < 10 or (outside & (x > 0)).sum() < 10:
        continue
    y = y / np.polyval(np.polyfit(x[outside], y[outside], 2), x)
    seg_t.append(x + epoch + n * orbital_period)
    seg_f.append(y)
    transit_depths.append(float(1 - np.nanmedian(y[inside])))
if not seg_t:
    raise RuntimeError("No complete transit in the downloaded data")

flat_lc = lk.LightCurve(time=np.concatenate(seg_t), flux=np.concatenate(seg_f))
folded  = flat_lc.fold(period=orbital_period, epoch_time=epoch)
binned  = folded.bin(time_bin_size=dur / 20)
fold_time, fold_flux = np.asarray(folded.time.value, float), np.asarray(folded.flux.value, float)
time_arr, flux_arr   = np.asarray(binned.time.value, float), np.asarray(binned.flux.value, float)
good = np.isfinite(flux_arr)
time_arr, flux_arr = time_arr[good], flux_arr[good]

# --- 3. Measure depth and duration with a trapezoid ---
def trapezoid(x, depth, total, flat_part, base, middle):
    """total = whole duration; flat_part = share of it at full depth."""
    x, h1, h2 = np.abs(x - middle), total / 2, total * flat_part / 2
    return base - depth * np.clip((h1 - x) / max(h1 - h2, 1e-9), 0, 1)

fit = least_squares(lambda p: trapezoid(time_arr, *p) - flux_arr,
                    [max(np.median(transit_depths), 1e-5), dur, 0.7, 1.0, 0.0],
                    bounds=([0, 0.4 * dur, 0, 0.98, -0.5 * dur], [1, 1.8 * dur, 0.98, 1.02, 0.5 * dur]),
                    x_scale=[1e-3, dur, 1, 1e-3, dur], loss="soft_l1", f_scale=3 * noise / 5)
transit_depth, transit_duration = float(fit.x[0]), float(fit.x[1])
rp_rs = float(np.sqrt(transit_depth))
n_transits = len(transit_depths)
scatter  = 1.4826 * np.nanmedian(np.abs(fold_flux - trapezoid(fold_time, *fit.x)))
n_inside = int((np.abs(fold_time - fit.x[4]) < transit_duration / 2).sum())
depth_error = scatter / np.sqrt(max(n_inside, 1))
if n_transits > 2:   # differences between transits are the more honest error
    depth_error = max(depth_error, float(np.std(transit_depths, ddof=1)) / np.sqrt(n_transits))
detected = transit_depth > 5 * depth_error

print(f"Transits used:     {n_transits}")
print(f"Transit depth:     {transit_depth*100:.4f}% ± {depth_error*100:.4f}%"
      f"   (NASA archive: {planet_data.get('pl_trandep')}%)")
print(f"Transit duration:  {transit_duration*24:.2f} h   (NASA archive: {planet_data.get('pl_trandur')} h)")
print(f"Rp/Rs estimate:    {rp_rs:.4f}")
print("Transit clearly detected" if detected else "NO CLEAR TRANSIT in this data — say so in the answer")

# --- 4. Plot and save ---
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(14, 5))
ax1.plot(from_center(t, epoch, orbital_period), f, ".", ms=1.2, alpha=0.25, color="steelblue")
ax1.set_xlabel("Days from transit center")
ax1.set_ylabel("Normalized Flux")
ax1.set_title(f"{target_planet} — All Data, Folded")
ax2.plot(fold_time * 24, fold_flux, ".", ms=1.5, alpha=0.2, color="steelblue")
ax2.plot(time_arr * 24, flux_arr, "r.-", lw=1.5, ms=4, label="Binned")
xs = np.linspace(-half_window, half_window, 600)
ax2.plot(xs * 24, trapezoid(xs, *fit.x), "k--", lw=1.2, label=f"Fit: depth {transit_depth*100:.3f}%")
ax2.set_xlim(-half_window * 24, half_window * 24)
pad = max(1.5 * transit_depth, 4 * scatter)
ax2.set_ylim(1 - transit_depth - pad, 1 + pad)
ax2.set_xlabel("Hours from transit center")
ax2.set_ylabel("Flux, star's own variation removed")
ax2.set_title(f"Transit — depth {transit_depth*100:.3f}%, {transit_duration*24:.1f} h, {n_transits} transits")
ax2.legend(fontsize=8)
plt.tight_layout()
plt.savefig("lc_folded.png", dpi=150, bbox_inches="tight")
plt.close()
print("Saved plot → lc_folded.png")

np.savez("folded_data.npz", fold_time=fold_time, fold_flux=fold_flux,
         time_arr=time_arr, flux_arr=flux_arr)
with open("transit_fit.json", "w") as fh:
    json.dump({"transit_depth": transit_depth, "depth_error": depth_error,
               "transit_duration": transit_duration, "rp_rs": rp_rs, "scatter": float(scatter),
               "n_transits": n_transits, "detected": bool(detected), "epoch_bjd": epoch,
               "period_used": orbital_period}, fh, indent=2)
print("Saved → transit_fit.json, folded_data.npz")
```

**Comparing with the archive.** The measured depth often differs somewhat from
`pl_trandep`: other telescopes use other colors of light, neighboring stars are corrected
for differently, and starspots add scatter. Report both values. This script cannot tell
which of these causes a difference, so do not name one as the cause.

---

## Step 4 — Transit summary card

**Inputs** (set at top of script):
- `transit_fit.json` and `folded_data.npz` from Step 3 — the card shows these numbers as
  they are; do not fold or fit again
- `target_planet`, `target_star` — names for labels
- `orbital_period` — from Step 1
- `planet_data` — the full record from Step 1
- `lc_mission` — from Step 2 (e.g. "TESS", "Kepler")

```python
import json
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
import matplotlib.gridspec as gridspec
import numpy as np

# Inputs — carry from Steps 1 and 2
target_planet  = "HD 209458 b"
target_star    = "HD 209458"
orbital_period = 3.52474859
planet_data    = {}           # full row from Step 1
lc_mission     = "TESS"

with open("transit_fit.json") as fh:
    fit = json.load(fh)
transit_depth, transit_duration, rp_rs = fit["transit_depth"], fit["transit_duration"], fit["rp_rs"]
data = np.load("folded_data.npz")

fig = plt.figure(figsize=(14, 5))
gs  = gridspec.GridSpec(1, 2, width_ratios=[1.8, 1.0], wspace=0.38)

ax = fig.add_subplot(gs[0])
ax.plot(data["fold_time"] * 24, data["fold_flux"], ".", ms=1.2, alpha=0.2, color="steelblue")
ax.plot(data["time_arr"] * 24, data["flux_arr"], "r-", lw=2.0, zorder=5, label="Binned LC")
xlim_h = min(2 * transit_duration * 24, float(np.abs(data["fold_time"]).max()) * 24)
ax.set_xlim(-xlim_h, xlim_h)
pad = max(1.5 * transit_depth, 4 * fit["scatter"])
ax.set_ylim(1 - transit_depth - pad, 1 + pad)
ax.set_xlabel("Hours from Transit Center", fontsize=12)
ax.set_ylabel("Normalized Flux", fontsize=12)
ax.set_title(f"{target_planet} — Transit Light Curve", fontsize=13, fontweight="bold")
ax.axhline(1.0, color="gray", ls="--", lw=0.8)
ax.axhline(1.0 - transit_depth, color="orange", ls="--", lw=1.2,
           label=f"Depth = {transit_depth*100:.3f}%")
ax.legend(fontsize=9)

ax2 = fig.add_subplot(gs[1])
ax2.axis("off")
vmag_str  = f"{planet_data['sy_vmag']:.1f}"   if planet_data.get("sy_vmag") else "?"
teff_str  = f"{planet_data['st_teff']:.0f} K" if planet_data.get("st_teff") else "?"
rad_str   = f"{planet_data['pl_rade']:.2f} R⊕" if planet_data.get("pl_rade") else "?"
dep_str   = f"{planet_data['pl_trandep']:.3f}%" if planet_data.get("pl_trandep") else "?"
rows = [
    ("Planet",          target_planet),
    ("Host Star",       f"{target_star}  (V={vmag_str})"),
    ("Star T_eff",      teff_str),
    ("Orbital Period",  f"{orbital_period:.4f} days"),
    ("Transit Depth",   f"{transit_depth*100:.3f}% ± {fit['depth_error']*100:.3f}%"),
    ("Depth (archive)", dep_str),
    ("Duration (est.)", f"{transit_duration*24:.2f} h"),
    ("Rp/Rs (est.)",    f"{rp_rs:.4f}"),
    ("Rp (archive)",    rad_str),
    ("Data source",     f"{lc_mission}, {fit['n_transits']} transits"),
]
ax2.set_title("Transit Parameters", fontsize=12, fontweight="bold", pad=10)
for i, (k, v) in enumerate(rows):
    y = 0.95 - i * 0.095
    ax2.text(0.03, y, f"{k}:", fontsize=10, fontweight="bold",
             transform=ax2.transAxes, va="top")
    ax2.text(0.44, y, str(v), fontsize=10, transform=ax2.transAxes, va="top")

plt.suptitle("Exoplanet Transit Explorer", fontsize=9, color="#888", y=0.01)
plt.savefig("transit_summary.png", dpi=150, bbox_inches="tight")
plt.close()
print("Summary saved → transit_summary.png")
```

---

## Notes

- First-run install of `lightkurve` and `astropy` is ~60s; cached afterwards.
- TESS short-cadence downloads can be 50–200 MB per sector. The script caps at 3 sectors.
- The NASA Exoplanet Archive TAP API requires no API key.
- For data sources with no live API, this skill ships a built-in fallback list of 12 well-known transiting exoplanets so the catalog is always available.
