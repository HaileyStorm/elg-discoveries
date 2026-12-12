# ELG-39 through ELG-45 — Seven Uncataloged Gaia DR4 Matched-Redshift Lensed / Compact Dual Quasars

**Author:** Farouk Elghamry (`@pharaouk`)  
**Batch Count:** 7 (each carrying its own unique sequential designation `ELG-39`–`ELG-45`)

![ELG-39 to ELG-45 Proof Plate](figures/elg39_45_proof_plate.png)

## Catalog Summary

| ID | Designation | Center (RA, Dec) | Sep | `G` (A, B) | Gaia DR4 `z_qsoc` (A, B) | CatWISE `W1 − W2` | Empirical `P_z` |
|---|---|---|---:|---|---|---|---|
| **ELG-39** | `J221149.2-290858.8` | `332.95489, -29.14966` | `5.16"` | `19.38, 20.19` | `2.6339, 2.6342` (`Δz=0.0003`) | `+1.00`, `+0.85` | `6.68e-06` |
| **ELG-40** | `J000416.5-262831.0` | `1.06871, -26.47526` | `2.41"` | `20.03, 20.70` | `1.7848, 1.8039` (`Δz=0.0190`) | `+0.94` | `1.42e-06` |
| **ELG-41** | `J234558.2-090806.7` | `356.49270, -9.13520` | `2.59"` | `19.52, 20.36` | `1.9356, 1.9252` (`Δz=0.0105`) | `+1.03`, `+0.73` | `1.60e-06` |
| **ELG-42** | `J034227.9-060615.3` | `55.61638, -6.10425` | `2.67"` | `20.43, 20.64` | `1.5290, 1.5170` (`Δz=0.0120`) | `+1.19`, `+0.34` | `1.62e-06` |
| **ELG-43** | `J115804.7-350550.8` | `179.51974, -35.09745` | `2.74"` | `20.31, 20.32` | `0.8047, 0.7825` (`Δz=0.0223`) | `+0.89`, `+0.55` | `1.88e-06` |
| **ELG-44** | `J151416.6-185702.7` | `228.56926, -18.95074` | `3.06"` | `20.28, 20.46` | `1.7456, 1.7692` (`Δz=0.0236`) | `+1.02`, `+-0.33` | `2.11e-06` |
| **ELG-45** | `J133615.1+030823.4` | `204.06296, +3.13983` | `3.15"` | `19.54, 20.61` | `0.9452, 0.9329` (`Δz=0.0123`) | `+0.81`, `+0.80` | `2.54e-06` |

Every image across all 7 systems (`14/14` individual Gaia DR4 sources) is independently classified as `classlabel_dsc = quasar` (`P_QSO = 0.945–1.000`), `vari_best_class_name = AGN`, and astrometrically stationary (`< 3.2σ` proper motion & zero parallax). Zero matches across SIMBAD (`15,494` lenses), NED, Lemon+2019/2020/2023, Dawes+2023, He+2023, Storfer+2024, Ducourant+2018, Delchambre+2019, Gaia GraL+2022, arXiv, OpenAlex, and SkyDex.

## Reproduce Offline
```bash
python3 verify_elg39_45.py
```
