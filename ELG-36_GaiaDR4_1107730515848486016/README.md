# ELG-36 (`Gaia-BH7 B` · `Gaia DR4 1107730515848486016` · `TIC 705158429`)

**Author:** Farouk Elghamry (`@pharaouk`)  
**Discovery Date:** December 12, 2026  
**Class:** Wide Comoving Hierarchical Tertiary Around a Confirmed Dormant Black Hole (`Gaia-BH7`, `14.30 M_☉`)

---

## Executive Summary

**`ELG-36`** (`Gaia DR4 1107730515848486016` / `TIC 705158429` / `PS1 objID 193500906277391050`) is a previously uncataloged, cleanly resolved **`K5–K6V` (`~0.66 M_☉`)** main-sequence star positioned **`5.656″` due North (`PA = 354.5°`)** of the newly released Gaia DR4 confirmed **`14.305 M_☉` dormant stellar-mass black hole `Gaia-BH7`** (`Gaia DR4 1107730481491145216` / `TIC 99543503`, `d = 2,118 pc` zero-point corrected, Camelopardalis, `b = +21.79°`). Omitted from Gaia DR4 `nss_resolved_pair`, the ESA Gaia DR4 black-hole catalog notes, SIMBAD, arXiv, OpenAlex, and SkyDex, `ELG-36` is the **sole bound wide tertiary candidate among all 26 confirmed (`confidence_level = 1`) Gaia DR4 dormant black holes** swept out to `100,000 AU`.

At a projected physical separation of **`11,981 AU` (`0.058 pc`)** — **`3.4×` wider than `V404 Cygni` (`3,500 AU`)** — `ELG-36` matches `Gaia-BH7`'s rare `92.4th`-percentile Northward proper motion to **`Δμ = 0.1124 mas/yr`** (`χ² = 1.75` for 2 dof, `p = 0.42`; `Δv_tan = 1.13 ± 0.87 km/s < v_esc = 1.54 km/s`). Across **`22,140`** surrounding Gaia DR4 field stars within `1.0°`, the empirical chance-alignment probability is **`1 in 135,029`** (`PM-only`), **`1 in 202,544`** (`PM + Plx + CMD`), **`0 / 50,000`** in random shifted-sky cones, and **`1 in 7,790` (`3.83σ`)** globally after a `26×` look-elsewhere penalty across all 26 confirmed Gaia DR4 black holes. A `100,000`-trial isotropic direct-collapse Monte Carlo constrains the `14.30 M_☉` black hole's natal kick to **`v_kick < 1.59 km/s` (90% CL) / `< 1.87 km/s` (95% CL)** (`0.0%` survival for `v_kick ≥ 3.0 km/s`).

![ELG-36 6-Panel Verification Plate](figures/elg36_verification_plate.png)

---

## Verified Parameters

| Parameter | Inner Binary (`Gaia-BH7`) | Outer Tertiary (`ELG-36` / `Gaia-BH7 B`) |
|---|---|---|
| **Gaia DR4 Source ID** | `1107730481491145216` (`TIC 99543503`) | `1107730515848486016` (`TIC 705158429`) |
| **ICRS Coordinates (J2017.5)** | `90.628368°, +71.248690°` (`b = +21.79°`) | `90.627902°, +71.250254°` (`5.656″` N, `PA = 354.5°`) |
| **Brightness & Color** | `G = 15.363`, `BP - RP = 0.842` (`F/G` turnoff) | `G = 19.598`, `BP - RP = 1.779` (`K5–K6V`) |
| **Pan-STARRS1 DR2 PSF** | `g=15.72, r=15.35, i=15.19, z=15.16, y=15.10` | `r=19.570, i=19.017, z=18.789, y=18.565` (`i_PSF - i_Kron = -0.218`) |
| **Parallax (ZP-corrected)** | `0.4721 ± 0.0207 mas` (`d = 2,118.1 pc`, raw `0.4149`) | `0.9097 ± 0.2009 mas` (`+2.17σ`, raw `0.8607`) |
| **Proper Motion (DR4)** | `(-0.011 ± 0.025, +3.084 ± 0.018) mas/yr` | `(-0.079 ± 0.070, +2.995 ± 0.092) mas/yr` |
| **Proper Motion (DR3)** | Perturbed by 5-yr BH orbit (`RUWE = 1.91`) | `(+0.074 ± 0.200, +3.499 ± 0.249) mas/yr` (converged onto BH7 in DR4!) |
| **Astrometric Quality** | `conf = 1`, `P = 1,821.13 d`, `e = 0.194` | `RUWE = 1.0098`, `gof_al = +0.47`, `excess_noise = 0.000`, `1,115` AL CCDs (`54` vis) |
| **Mass Estimate** | `M_BH = 14.305 M_☉`, `M_1 = 1.108 M_☉` | `M_3 ≈ 0.66 M_☉` (`Teff ≈ 4,266 K` at `2,118 pc`) |

---

## Independent Offline Verification

```bash
python3 verify_elg36.py
```

Reads strictly from the frozen local public archive bundle (`data/elg36_bundle.json`) and Pan-STARRS1 cutout (`assets/bh7_ps1_color.jpg`), recomputes every astrometric, field-density, 7-band SED, and `100,000`-trial Monte Carlo metric from first principles, executes hard numerical assertions, and regenerates `figures/elg36_verification_plate.png` in `< 4 s`.

---

## Decisive 1-Night Spectroscopic Confirmation

A single `20–30`-minute medium-resolution optical spectrum (`R ≥ 3,000`, `SNR ~ 10–15` at `Ca II` triplet `8498–8662 Å` or `Hα/Mg b`) of **`ELG-36` (`r = 19.57`)** with **`Keck/DEIMOS` or `LRIS`**, **`Gemini-N/GMOS`**, **`GTC/OSIRIS+`**, or **`LBT/MODS`** measuring its radial velocity to `±3 km/s` against `Gaia-BH7`'s systemic `RV` will confirm full 6D gravitational binding in one night.
