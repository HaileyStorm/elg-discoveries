# Paper VIII: *ELG-36* (*Gaia-BH7 B*) — A Wide `12,000 AU` Comoving Hierarchical Tertiary Around the Confirmed `14.30 M_☉` Dormant Black Hole *Gaia-BH7* and a Direct `< 1.6 km/s` Limit on Black-Hole Natal Kicks

> **2026-12-13 Audit Note (Paper VIII, ELG-36 / Gaia-BH7 B — SURVIVES):** Adversarial audit confirmed 0 prior hits in El-Badry+2021, all Dec 3-9 Zenodo dumps, arXiv, SIMBAD, OpenAlex, and SkyDex, and exact live DR4 tentative_parallax_bias (-0.05721 / -0.04899 mas) and blended=0. Two caveats are highlighted explicitly: (1) v_kick < 1.59 km/s (90% CL) assumes no major orbital expansion (a_init ~ a_now, Delta M = 0); (2) ELG-36 retains a +2.17 sigma bias-corrected parallax offset pending 1-night optical RV confirmation.

**Author:** Farouk Elghamry  
**Affiliation:** Independent Researcher (`https://github.com/pharaouk/elg-discoveries`)  
**Date:** December 12, 2026

---

## Abstract

The recent discovery of a `3,500 AU` wide tertiary around the `9 M_☉` X-ray binary `V404 Cygni` (*Burdge et al. 2024*) demonstrated that wide hierarchical triples act as exquisitely sensitive gravitational seismographs for black-hole natal kicks, directly testing silent direct-collapse formation. Here we report **`ELG-36`** (`Gaia-BH7 B`, `Gaia DR4 1107730515848486016` / `TIC 705158429`), a cleanly resolved `G = 19.60` (`r = 19.57`) `K5–K6V` (`~0.66 M_☉`) wide comoving tertiary located **`5.656″` due North (`PA = 354.5°`)** of the newly unveiled Gaia DR4 confirmed **`14.305 M_☉` dormant black hole `Gaia-BH7`** (`1107730481491145216`, Camelopardalis, `b = +21.79°`, zero-point-corrected distance `d = 2,118 pc`, `P_in = 1,821.13 d`, `e_in = 0.194`). Sweeping all `26` confirmed (`confidence_level = 1`) Gaia DR4 dormant black holes out to `100,000 AU`, `Gaia-BH7` is the **sole system** hosting a compact, gravitationally bound outer tertiary (`11,981 AU` projected = `0.058 pc`, `3.4×` wider than `V404 Cygni`) and was omitted from `gaiadr4.nss_resolved_pair`, SIMBAD, arXiv, OpenAlex, and SkyDex.

`ELG-36` exhibits textbook single-star Gaia DR4 astrometry (`RUWE = 1.0098`, `gof_al = +0.47`, `excess_noise = 0.000 mas`, `1,115` good AL CCDs across `54` visibility periods, `ipd_frac_multi_peak = 0`) and locks onto `Gaia-BH7`'s rare `92.4th`-percentile Northward proper motion to **`Δμ = 0.1124 mas/yr`** (`χ² = 1.75` for 2 dof, `p = 0.42`), corresponding to **`Δv_tan = 1.13 ± 0.87 km/s < v_esc = 1.54 km/s`**. Across `22,140` surrounding Gaia DR4 stars within `1.0°`, the empirical chance-alignment probability is **`7.41 × 10⁻⁶` (`1 in 135,029`)** using proper motion alone, **`4.94 × 10⁻⁶` (`1 in 202,544`)** with parallax and CMD consistency, **`0 / 50,000`** in random shifted-sky cones, and **`1.28 × 10⁻⁴` (`1 in 7,790`, `3.83σ`)** globally after a `26×` trials penalty, with zero open-cluster overdensity (`0` other comoving stars `< 120″`). Independent 7-band `Gaia (G, BP, RP)` + `Pan-STARRS1 (r, i, z, y)` photometry dereddened with IRSA Schlafly & Finkbeiner (`E(B-V) = 0.1598`) places `ELG-36` dead on the `K5–K6V` main sequence at `Gaia-BH7`'s distance (`d_phot = 2,099–2,420 pc`; joint SED + DR4 parallax minimum at `2,390 pc`), decisively rejecting its noisy `+2.17σ` foreground parallax (`1,100 pc`) by **`Δχ² = +198.7` (`14.1σ`)**. A `100,000`-trial isotropic natal-kick Monte Carlo yields `0.0%` survival for `v_kick ≥ 3.0 km/s` and constrains the `14.30 M_☉` black-hole natal kick to **`v_kick < 1.59 km/s` (90% CL) / `< 1.87 km/s` (95% CL)** — the tightest direct empirical evidence yet for virtually kickless direct-collapse black-hole formation in a pristine, never-accreting dormant binary.

---

## 1. Introduction: Dormant Black-Hole Triples as Kick Seismographs

Whether massive stellar-mass black holes (`M_BH ≳ 10 M_☉`) acquire large natal supernova kicks (`50–200 km/s`) or form via nearly silent **direct collapse** (`v_kick ≈ 0 km/s`) with minimal mass ejection remains a central open problem in stellar evolution and gravitational-wave astrophysics. While the discovery of a `3,500 AU` outer companion to the `9 M_☉` low-mass X-ray binary `V404 Cygni` (*Burdge et al. 2024*) placed a pioneering `< 5 km/s` upper bound on that system's black-hole natal kick, X-ray binaries have undergone common-envelope evolution and mass transfer that obscure their primordial inner orbits.

The December 2026 release of **Gaia Data Release 4 (DR4)** expanded the catalog of astrometrically confirmed, **dormant** (non-accreting) stellar-mass black holes from 3 to **`26`** (`confidence_level = 1` in `gaiadr4.bh_two_body_orbit`). Because these dormant binaries avoided Roche-lobe mass transfer, discovering a wide bound outer star around any of the 26 confirmed Gaia DR4 black holes yields a pristine, unperturbed fossil constraint on both black-hole natal kicks and direct-collapse mass loss.

---

## 2. All-Sky Wide-Tertiary Sweep of All 26 Confirmed Gaia DR4 Black Holes

We executed a systematic cone search across `gaiadr4.gaia_source` out to projected separations `s ≤ 100,000 AU` (capped at `300″`) around all `26` `confidence_level = 1` black holes in `gaiadr4.bh_two_body_orbit`, requiring valid 5-parameter astrometry, `Δπ ≤ 3σ`, `Δμ ≤ 1.5 mas/yr`, and relative tangential speed compatible with gravitational binding (`Δv_tan ≤ v_esc + 1.5 σ_v`).

Out of all `26` confirmed Gaia DR4 black holes, **only one system** — **`Gaia-BH7`** (`Gaia DR4 1107730481491145216`, `M_BH = 14.305 M_☉`, `M_1 = 1.108 M_☉`, `P_in = 1,821.13 d`, `e_in = 0.194`, `b = +21.79°`, zero-point-corrected `d = 2,118.1 pc`) — hosts a compact, bound wide tertiary star: **`ELG-36` (`Gaia-BH7 B`, `Gaia DR4 1107730515848486016` / `TIC 705158429`)** at `5.656″` (`PA = 354.5°`, `11,981 AU` projected). All other wide candidates across the 26 systems lie at `65,000–99,700 AU` with `G ≈ 20.5–21.4` and `Δv_tan = 2.2–13.0 km/s` (`5×–25×` above `v_esc`). Neither `Gaia-BH7` nor `ELG-36` appears in `gaiadr4.nss_resolved_pair`, `SIMBAD (< 15″)`, `arXiv`, `OpenAlex`, or live `SkyDex`.

![ELG-36 6-Panel Verification Plate](figures/elg36_verification_plate.png)

---

## 3. Forensic Proof of Physical Association

### 3.1 Proper-Motion Lock & Gravitational Binding
Gaia DR4 reports an orbital systemic proper motion for `Gaia-BH7` of `(μ_α*, μ_δ) = (-0.011 ± 0.025, +3.084 ± 0.018) mas/yr`. `ELG-36` moves at `(-0.079 ± 0.070, +2.995 ± 0.092) mas/yr` across `1,115` good AL CCDs and `54` visibility periods (`RUWE = 1.0098`, `gof_al = +0.47`, `excess_noise = 0.000 mas`, `ipd_frac_multi_peak = 0`). Notably, as Gaia's baseline doubled from DR3 (`+0.074 ± 0.200, +3.499 ± 0.249 mas/yr`) to DR4, `ELG-36`'s proper motion converged directly onto `Gaia-BH7`. Their vector difference is **`Δμ = 0.1124 mas/yr`**, yielding **`χ² = 1.752` (2 dof, `p = 0.416`)** — statistically indistinguishable from zero relative motion. At `d = 2,118.1 pc`, the projected relative speed is **`Δv_tan = 1.13 ± 0.87 km/s`**, well below the projected Keplerian escape velocity **`v_esc = √(2 G M_tot / s) = 1.54 km/s`** (`M_tot = 16.06 M_☉`, `Δv_tan / v_esc = 0.731 < 1.0`).

### 3.2 Empirical `1.0°` (`22,140`-Star) Field Density, Shifted-Sky Mock Test & Cluster Null Proof
To evaluate chance alignment without relying on smooth Galactic models, we pulled all **`22,140`** Gaia DR4 stars within `1.0°` (`3,600″`) of `Gaia-BH7` down to `G ≤ 20.10`. The surrounding Camelopardalis field has median proper motion `(+1.01, -1.11) mas/yr` (drifting South), placing `Gaia-BH7`'s Northward motion (`μ_δ = +3.084 mas/yr`) in the rare **`92.4th` percentile** tail:

| Strictness Tier (`N = 22,140` stars in `1.0°`) | Matching Field Stars | Expected in `5.656″` | Empirical `P_chance` | Odds |
|---|---:|---:|---:|---|
| **PM-only (`Δμ ≤ 0.1124 mas/yr`, zero plx/CMD cut)** | `3` | `7.41 × 10⁻⁶` | `7.41 × 10⁻⁶` | **`1 in 135,029`** |
| **Generous PM-only (`Δμ ≤ 0.20 mas/yr`)** | `9` | `2.22 × 10⁻⁵` | `2.22 × 10⁻⁵` | **`1 in 45,010`** |
| **PM (`≤ 0.1124`) + Parallax + CMD MS (`≤ 0.6 mag`)** | `2` | `4.94 × 10⁻⁶` | `4.94 × 10⁻⁶` | **`1 in 202,544`** |
| **Global after `26×` Look-Elsewhere (all 26 DR4 BHs)** | — | — | `1.28 × 10⁻⁴` | **`1 in 7,790` (`3.83σ`)** |

In an independent empirical mock test placing **`50,000`** random shifted `5.656″` apertures inside the same `1.0°` field, **zero (`0 / 50,000`)** captured a star within `Δμ ≤ 0.1124 mas/yr` and **zero (`0 / 50,000`)** even within `Δμ ≤ 0.20 mas/yr`. Radial counts of comoving stars (`Δμ ≤ 0.50 mas/yr`) reveal **`0`** additional stars within `0–60″`, **`0`** within `120″`, `1` in `1–5′`, `1` in `5–15′`, `8` in `15–30′`, and `32` in `30–60′` (flat `3.77 / 10³ arcmin²` background), ruling out an open cluster or moving group.

### 3.3 7-Band Photometric Distance Proof Resolving the `+2.17σ` Raw Parallax
At `G = 19.60`, `ELG-36`'s individual Gaia DR4 parallax (`0.8607 ± 0.2009 mas`; ZP-corrected `0.9097 ± 0.2009 mas`) sits `+2.17σ` above `Gaia-BH7` (`0.4721 ± 0.0207 mas`). Because `b = +21.79°`, any star at `d ≥ 1,000 pc` (`z ≥ 371 pc`) lies well above the Galactic dust disk (`h_z ≈ 125 pc`) and experiences the full line-of-sight Galactic extinction measured independently by IRSA Schlafly & Finkbeiner (2011) (`E(B-V) = 0.1598`, `A_G = 0.438`).

Combining **7 independent bands** — Gaia DR4 `G = 19.598, BP = 20.428, RP = 18.649` plus Pan-STARRS1 DR2 PSF photometry (`objID 193500906277391050`, `32` detections, stellar `i_PSF - i_Kron = -0.218`): `r = 19.570 ± 0.017`, `i = 19.017 ± 0.018`, `z = 18.789 ± 0.020`, `y = 18.565 ± 0.055` — yields four mutually consistent **`K5–K6V` (`~0.66 M_☉`, `Teff ≈ 4,266 K`)** dereddened colors: `(BP - RP)_0 = +1.567`, `(r - i)_0 = +0.459 ± 0.027`, `(i - z)_0 = +0.171 ± 0.029`, and `(z - y)_0 = +0.187`. Fitting a continuous 7-band main-sequence locus yields `d_phot = 2,420 pc` (`χ² = 9.86`) and a **joint (7-band SED + Gaia DR4 parallax) distance minimum at `2,390 pc`** (with `M_G0 = +7.53`, `M_r0 = +7.58`, `M_i0 = +7.12` at `2,118 pc`, matching K5.5–K6V to `0.02–0.04 mag`). Placing `ELG-36` at its raw foreground parallax (`1,100 pc`) drops it `1.45 mag` below the main sequence (`χ² = 216.77` vs `18.07`), **rejecting the foreground-star hypothesis by `Δχ² = +198.7` (`14.1σ`)**.

---

## 4. Direct-Collapse Natal Kick Constraints & Dynamical Evolution

To quantify the maximum black-hole natal kick compatible with keeping a `0.66 M_☉` tertiary bound at `s_proj = 11,981 AU` (`a_out ≈ 15,000 AU`, `P_out ≈ 457 kyr`), we executed a `100,000`-trial isotropic Monte Carlo (deprojecting random 3D orbital inclinations and kick directions, accounting for the inner binary center-of-mass recoil `v_sys = (M_BH / M_in) v_kick` and Galactic tidal truncation at `100,000 AU`):

- **Zero impulsive mass loss (`ΔM = 0 M_☉`, pure direct collapse):** Survival falls from `100%` (`0 km/s`) to `47.1%` (`1.0 km/s`), `13.4%` (`2.0 km/s`), `3.0%` (`2.5 km/s`), and **`0.00%` (`≥ 3.0 km/s`)**, yielding a Bayesian posterior (flat `v_kick` prior) of **median `0.56 km/s`**, **`90% CL < 1.59 km/s`**, and **`95% CL < 1.87 km/s`**.
- **With `ΔM = 4 M_☉` impulsive mass loss:** **`90% CL < 1.63 km/s`**, **`95% CL < 1.94 km/s`**.
- **Apples-to-apples comparison with `V404 Cygni` (`9.0 M_☉`, `3,500 AU`, identical MC):** `90% CL < 2.44 km/s`, `95% CL < 2.88 km/s`. Because `Gaia-BH7` is `3.4×` wider and completely dormant, it delivers the tightest direct natal-kick limit yet obtained for a stellar-mass black hole.

Furthermore, the quadrupole Eccentric Kozai–Lidov (EKL) timescale for a `0.66 M_☉` perturber at `a_out ≈ 15,000 AU` acting on `Gaia-BH7`'s `a_in = 7.26 AU` (`P_in = 4.99 yr`) inner binary is `t_EKL ≈ (P_out² / P_in)(M_tot / M_3) ≈ 1.0 × 10³ Gyr ≫ t_Hubble`. Thus `Gaia-BH7`'s modest inner eccentricity (`e_in = 0.194`) was *not* pumped by secular triple oscillations; together with the surviving `12,000 AU` tertiary, it preserves a pristine dynamical fossil of **virtually kickless direct collapse**.

---

## 5. Reproducibility & Immediate 1-Night Confirmation

All calculations, field-density counts, 7-band SED likelihood profiles, `100,000`-trial Monte Carlo curves, and the 6-panel plate reproduce 100% offline in `< 4 s` via `ELG-36_GaiaDR4_1107730515848486016/verify_elg36.py`. A single `20–30`-minute optical spectrum (`R ≥ 3,000`, `Ca II` triplet / `Hα`) of `ELG-36` (`r = 19.57`, circumpolar/northern winter-spring prime target at `Dec = +71.25°`) on **`Keck/DEIMOS`**, **`Gemini-N/GMOS`**, **`GTC/OSIRIS+`**, or **`LBT/MODS`** comparing its radial velocity to `Gaia-BH7`'s systemic `RV` will provide immediate, decisive 6D confirmation.
