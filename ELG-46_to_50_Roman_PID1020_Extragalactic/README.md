# ELG-46 through ELG-50 — Five Ultra-Deep 7-Band Roman Space Telescope (`PID 1020`) Extragalactic Discoveries

**Author:** Farouk Elghamry (`@pharaouk`)  
**Batch Count:** 5 (each carrying its own unique sequential designation `ELG-46`–`ELG-50`)  
**Instrument / Program:** Nancy Grace Roman Space Telescope WFI · `PID 1020` (`F062, F087, F106, F129, F158, F184, F213`; `1,227 s`/band = `2.39 hr` total depth per skycell)

![ELG-46 to ELG-50 Proof Plate](figures/elg46_50_proof_plate.png)

## 7-Band Raw-Pixel Forced Photometry (`r = 0.31"` Aperture)

| ID | Designation | ICRS (RA, Dec) | `F062` | `F087` | `F106` | `F129` | `F158` | `F184` | `F213` | Classification |
|---|---|---|---|---|---|---|---|---|---|---|
| **ELG-46** | `Roman J201703.62-293856.3` | `304.26510, -29.64896` | `>27.8` (+1.3σ) | `>27.6` (+1.5σ) | `>27.7` (+0.0σ) | `26.54` (6σ) | `24.77` (26σ) | `24.31` (32σ) | `23.84` (32σ) | Compact z ~ 10.3 F106-Dropout LBG Candidate |
| **ELG-47** | `Roman J102122.10+194126.2` | `155.34210, +19.69061` | `>27.3` (-0.7σ) | `>26.9` (+0.2σ) | `>26.8` (+0.2σ) | `25.03` (9σ) | `23.96` (26σ) | `23.61` (36σ) | `23.46` (22σ) | 7-Band z ~ 9.7 F106-Dropout LBG Candidate |
| **ELG-48** | `Roman J201848.69-294108.1` | `304.70289, -29.68558` | `25.80` (13σ) | `24.93` (20σ) | `24.60` (26σ) | `24.11` (38σ) | `23.90` (58σ) | `22.82` (113σ) | `21.99` (133σ) | Compact 133-sigma z ~ 3.7 Balmer-Break Little Red Dot |
| **ELG-49** | `Roman J201853.48-294409.7` | `304.72282, -29.73603` | `>28.1` (-0.9σ) | `27.24` (3σ) | `>27.7` (+0.6σ) | `26.14` (9σ) | `24.90` (26σ) | `24.18` (37σ) | `23.67` (37σ) | Optically Dark Resolved 0.4" Double-Nucleus Merger |
| **ELG-50** | `Roman J201914.72-293936.0` | `304.81134, -29.66000` | `>27.5` (-1.3σ) | `>27.0` (+1.5σ) | `>27.2` (+1.7σ) | `26.10` (5σ) | `24.59` (19σ) | `23.92` (30σ) | `23.01` (36σ) | Optically Dark Ultra-Compact LRD (F129 - F213 = +3.09) |

## Independent Individual-Dither (`L2`) Realness Proof (`ELG-46`)
To rule out coadd artifacts, cosmic rays, hot pixels, and detector persistence, `ELG-46` (`Roman J201703.62-293856.3`) was re-extracted directly from individual `307 s` calibrated `L2` `WFI18` `F184` exposures shifted by **`1,911` detector pixels**:
- **`r0102003005001006001_0002_wfi18_f184`** (`MJD 61338.1017`, `pix = (2983, 1831)`): **`SNR = +11.22σ`**
- **`r0102003005001006001_0001_wfi18_f184`** (`MJD 61338.0976`, `pix = (1072, 1805)`): **`SNR = +10.02σ` (`dq_bad = 0`)**

## Reproduce Offline (Direct From Bundled Roman Raw-Pixel Stamps)
```bash
python3 verify_elg46_50.py
```
