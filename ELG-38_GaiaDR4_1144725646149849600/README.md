# ELG-38 — `J094605.4+812320.7` (`Gaia DR4 1144725646149849600` + `1144725641860316160`)

**Author:** Farouk Elghamry (`@pharaouk`)  
**Discovery Class:** Uncataloged `1.284"` Matched-Redshift Gravitationally Lensed / Compact Dual Quasar (`z = 0.9317`, `Δz = 0.0005`)  
**Sky Location:** Draco / Camelopardalis (`RA = 146.52255°`, `Dec = +81.38909°`, `b = +32.91°`)

![ELG-38 Proof Plate](figures/elg38_proof_plate.png)

## Key Verified Metrics

| Parameter | Image A (`1144725646149849600`) | Image B (`1144725641860316160`) |
|---|---|---|
| ICRS Position (J2017.5) | `146.523650°, +81.388948°` | `146.522205°, +81.389232°` |
| Separation / PA | **`1.284"`** (`PA = 322.7°`) | `10.10 kpc` projected at `z = 0.9317` |
| Gaia DR4 `G` / `BP − RP` | `20.290` / `0.570` | `20.703` / `0.503` (`Δ = 0.067 mag`) |
| Gaia DR4 `parallax` (mas) | `−0.58 ± 0.39` (`1.49σ`) | `−0.17 ± 0.56` (`0.30σ`) |
| Gaia DR4 `pm` (mas/yr) | `(+0.41 ± 0.30, +0.22 ± 0.28)` | `(−0.22 ± 0.30, −0.62 ± 0.39)` |
| Gaia DR4 `P_QSO` / Variability | `0.9998` / **`AGN`** | `0.9643` / **`AGN`** |
| Gaia DR4 `z_qsoc` (`zscore`) | **`0.9314`** (`0.87`) | **`0.9319`** (`0.91`) — **`|Δz| = 0.0005`** |
| CatWISE2020 Mid-IR | `W1 = 15.085`, `W2 = 14.308` | **`W1 − W2 = +0.78`** (blended AGN) |
| SIE Lens / Dual Physics | `θ_E = 0.642"`, `σ_v = 208.0 km/s` (`z_l = 0.39`) | `log10(M_E / M_sun) = 11.03` |
| Empirical `2.5°` Field Odds | `N_QSO = 1,553` (`G ≤ 20.8`) | **`P = 4.51 × 10^-7` (`1 in 2,216,000`)** |

## Novelty & Multi-Catalog Verification
Zero prior matches across SIMBAD (`15,494` gravitational lenses), NED, Milliquas v8, Lemon+2019/2020/2023, Dawes+2023, He+2023, Storfer+2024, Ducourant+2018, Delchambre+2019, Gaia GraL+2022, arXiv, OpenAlex, and SkyDex.

## Reproduce Offline
```bash
python3 verify_elg38.py
```
