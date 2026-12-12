# ELG-39 through ELG-45 — Seven Uncataloged Gaia DR4 Matched-Redshift Lensed / Dual Quasar Candidates

> **[AUDITED CANDIDATES — 2026-12-13]** — All 7 pairs (`2.41"–5.16"`) lie strictly **outside Gaia's `2.1"` AC `G`-band window** (`14/14` unblended `G`-band AGN variability `0.21–1.02 mag`), `6/6` northern pairs are resolved in MAST PS1 DR2, and `0/7` match any published lens catalog. Updated with `C`-excess, look-elsewhere, `Milliquas v8` (`ELG-45` A), and CatWISE neighbor fixes.

**Author:** Farouk Elghamry (`@pharaouk`)  
**Batch Count:** 7 (each carrying its own unique sequential designation `ELG-39`–`ELG-45`)

![ELG-39 to ELG-45 Audited Proof Plate](figures/elg39_45_proof_plate.png)

## Audited Catalog Summary (2026-12-13)

| ID | Designation | Sep | `z_qsoc` (A, B) | Gaia `C` (A, B) | Unblended `rangeG` (A, B) | MAST PS1 `g-r` (`iPSF-iK`) | Pair CatWISE `W1-W2` | Single-Trial `P_z` | Audit Notes |
|---|---|---:|---|---|---|---|---|---:|---|
| **ELG-39** | `J221149.2-290858.8` | `5.16"` | `2.6339, 2.6342` (`Δz=0.0003`) | `1.28, 1.32` (CLEAN) | `0.21m, 0.25m` | `+0.43/-0.15`, `+0.06/-0.09` | `+1.00`, `+0.85` | `6.68e-06` | **Strongest (`>3.5"` unblended); `41 kpc` dual QSO or group lens** |
| **ELG-40** | `J000416.5-262831.0` | `2.41"` | `1.7848, 1.8039` (`Δz=0.0190`) | `1.39, 1.30` (CLEAN B) | `0.32m, 0.43m` | `-0.03/+0.05`, `+0.23/-0.18` | `+0.94` | `1.42e-06` | Dual pure PSFs; B is dust-reddened (`BP-RP=1.07`) |
| **ELG-41** | `J234558.2-090806.7` | `2.59"` | `1.9356, 1.9252` (`Δz=0.0105`) | `1.43, 1.10` (CLEAN B) | `0.52m, 0.41m` | `-0.19/-0.05`, `+0.23/-0.06` | `+1.03`, `+0.73` | `1.60e-06` | Dual pure PSFs + dual resolved CatWISE AGN |
| **ELG-42** | `J034227.9-060615.3` | `2.67"` | `1.5290, 1.5170` (`Δz=0.0120`) | `1.38, 1.26` (CLEAN) | `0.33m, 0.58m` | **`+0.16/-0.06`, `+0.17/-0.05`** | `+1.19` | `1.62e-06` | **Top lens candidate (`g-r` identical to `0.01m`!)** |
| **ELG-43** | `J115804.7-350550.8` | `2.74"` | `0.8047, 0.7825` (`Δz=0.0223`) | `1.65, 1.55` (EXCESS) | **`1.00m, 1.02m`** | *Outside PS1 (`-35.1°`)* | `+0.89` | `1.88e-06` | Twin `1.0m` `G` var; elevated `C` (host light at `z=0.79` or wing) |
| **ELG-44** | `J151416.6-185702.7` | `3.06"` | `1.7456, 1.7692` (`Δz=0.0236`) | `0.94, 0.63` (FAINT BP) | `0.47m, 0.51m` | `-0.12/+0.21`, `+0.45/+0.55` | `+1.02` | `2.11e-06` | Lower-confidence: faint-`BP` `C=0.63` & slightly extended B |
| **ELG-45** | `J133615.1+030823.4` | `3.15"` | `0.9452, 0.9329` (`Δz=0.0123`) | `1.39, 1.41` (HOST) | `0.53m, 0.68m` | `+0.10/+0.17`, `+0.33/+0.08` | `+0.81`, `+0.80` | `2.54e-06` | **Image A in `Milliquas v8`**; pair/companion B newly matched |

## Audit Status & Corrections (2026-12-13)
- **Look-elsewhere context:** `P_z` values (`1.42e-6` to `6.68e-6`) are **single-trial local `2.5°` density benchmarks**, NOT all-sky trials-corrected significances (across `~2.3–3.1M` Gaia DR4 quasars all-sky, `0.5 × N × P_z` predicts `~2–10` random pairs at `|Δz| ≤ 0.02`, dropping to `~0.15` for `ELG-39`'s `|Δz| = 0.0003` and `~0.5–1` for the `AGN`-variable subset).
- **Prior single-object listings:** In each pair, one component appeared as a single QSO candidate in Gaia DR3 `I/356/qsocand` (mostly with discordant DR3 redshifts); **`ELG-45` Image A is also in `Milliquas v8`**. Zero pairs appear in any published lens/dual catalog (`Lemon+19/20/23`, `Dawes+23`, `He+23`, `Storfer+24`, `Ducourant+18`, `Delchambre+19`, `Gaia GraL+22`, `Chen+22`, SIMBAD, NED, SkyDex).
- **Cleaned CatWISE & figure artifacts:** Removed unrelated offset neighbor stars (`6.4"` `+0.34` on `ELG-42`, `7.9"` `+-0.33` typo on `ELG-44`), cropped the bottom cutout edge bar on `ELG-44`, noted `ELG-40` B is reddened (not blue-violet), and added MAST PS1 DR2 + Gaia `C` + unblended `G`-variability verification.

## Reproduce Offline
```bash
python3 verify_elg39_45.py
```
