# ELG-27 — `Gaia DR4 4757064961993784576`

> **[WITHDRAWN AS BLACK HOLE CANDIDATE (2026-12-13 — SCAN-LAW 1,363 d ALIAS & ampl35/err = 11.54)]** — See [`## Audit Status & Corrections (2026-12-13)`](#audit-status--corrections-2026-12-13) below. No prior data or scripts were deleted.

---

## Audit Status & Corrections (2026-12-13)

- **Lower-mass-gap black hole claim withdrawn in place (not deleted):**
- **Scan-law beat alias & ESA quality cut failure:** Live `gaiadr4.spurious_signal` gives `astro_scanangle_ampl35_over_error = 11.54` (exceeding ESA's recommended cut of `5` for `P < 1 yr`). Our own raw 618-CCD refit and **Rohan Bhatt's** SkyDex follow-up (`#902`) confirm that `89.54 d` (`~2.6 M_sun`) ties a **`1,363.4 d` alias (`M_2 ~ 0.19-0.21 M_sun` M-dwarf)** separated by Gaia's `96.1 d` scan-law beat (`Delta chi^2 = 0.39-0.68` unclipped on all 618 CCDs; `3 sigma` floor `0.11-0.16 M_sun`). Note that Rohan Bhatt found MAD outlier clipping shifts preference to `89.54 d` by `Delta chi^2 = +5.35` to `+7.67` (while adding 3rd/5th scan harmonics shifts `M_2` to `1.60 M_sun`) and proposed **three optical spectra ~4 weeks apart** (`K_1 ~ 33` vs `<= 4 km/s`) as the definitive test.
- **RVS smearing retracted & prior cautions credited:** All Gaia DR4 epoch RVs are invalid (`has_systemic_rv = False`; actual smearing `~2 sigma`, not `4.78 sigma`). Prior Zenodo deposits already excluded/flagged it: **Fowdar (`24819951`, Dec 5, excluded on `ampl35`)**, **ethanrjames3-afk (`24810179`)**, **Srivastava (`24886963`, Dec 6)**, and **Sean Russell (`25017586`, Dec 9, flagged `in_alias_band = True`)**.
