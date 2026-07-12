# PIRADSreport — Prostate MRI Structured Report · PI-RADS v2.1

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Single-file HTML tool for structured prostate MRI reporting. No server, no install, no dependencies — open the file in a browser and start reporting.

> **Disclaimer:** Research prototype; not for clinical use with real patient data pending institutional review.

---

## Tool

### Prostate MRI Structured Report · PI-RADS v2.1
**File:** `prostate_pirads_tool.html`

Automatic prostate MRI report generator based on PI-RADS v2.1.

**Features**
- **PI-RADS v2.1 38-sector map** — Base / Mid / Apex 3-panel layout, SVG axial diagram, anatomical orientation (Ant ↑ · Post ↓ · R ← → L), click to select multiple sectors
- **Zone color coding** — PZ (blue) · TZ (green) · CZ (purple) · AFS (gray)
- **Real-time Volume / PSAD auto-calculation** — Ellipsoid formula (L × W × H × 0.52 / 1000)
- **Manual PI-RADS score entry** (dropdown 1–5), EPE 3 levels (none / possible / definite)
- **Automatic index lesion selection** — descending PI-RADS score → ties broken by descending maximal length
- **One-click report generation** — 1:1 output in the hospital's standard report format (`prostate.txt`), copy to clipboard
- **Validation** — error dialogs for missing sector selection / missing score / missing length
- **localStorage persistence** (`prostateReport_v1`) · full restore after refresh
- **Dark / light theme** toggle (default: dark)
- **Mobile support** — viewport meta, touch targets ≥ 44 px, horizontally scrollable sector map

**Sections**
| Tab | Sections |
|-----|----------|
| Prostate | Clinical Information · Techniques · Measurements · PI-RADS Lesions |
| Other findings | SVI · Bladder · Adjacent organ · LN · Bone · Miscellaneous |

**Report format (example output)**
```
== Finding

<Clinical Information>
Previous biopsy history: yes
Prostate cancer: confirmed
 Biopsy results
  - Positive core(s): 3/12
  - Gleason score: 3+4
 Active surveillance: no

<Techniques>
Axial DWI, axial T1WI, T2WI (axial, sagittal, coronal), axial DCE MRI, axial contrast-enhanced T1WI
IV contrast media administration: yes

<Measurements>
PSA (ng/mL): 6.2
Estimated prostate volume (cc): 31.1 (45 × 38 × 35 mm)
PSAD (ng/mL/cc): 0.20
Membranous urethral length (mm): 14

<PIRADS>
Number of suspicious lesions: 1

 Abnormality No.1: located at Rt base PZpm, Rt base PZpl
 PIRADS score: 4
 Maximal tumor length (mm): 12
 Extraprostatic extension: none

<Other findings>
Seminal vesicle invasion: none
...

== Conclusion

Index lesion of PIRADS score 4 at Rt base PZpm, Rt base PZpl with no extra-prostatic extension.
```

---

## PI-RADS v2.1 Sector Map Structure

```
          ← R            L →
Ant ↑  [ AFS·R  ][ AFS·R  ][ AFS·L  ][ AFS·L  ]
       [ PZa·R  ][ TZa·R  ][ TZa·L  ][ PZa·L  ]
       [ PZpl·R ][ TZp·R  ][ TZp·L  ][ PZpl·L ]
(base) [        ][ CZ·R   ][ CZ·L   ][        ]
Post ↓ [  PZpm·R (×2)     ][  PZpm·L (×2)     ]
```

- **Base**: 14 sectors (PZa, PZpm, PZpl, TZa, TZp, CZ, AFS × R/L)
- **Mid**: 12 sectors (no CZ)
- **Apex**: 12 sectors (no CZ)
- **Total**: 38 prostate sectors

---

## Usage

```
# Open directly in a browser (no network required)
open prostate_pirads_tool.html
```

- **No** external CDN / framework — pure HTML + Vanilla JS/CSS
- Fully functional offline
- No PHI (patient information) sent to any server — all data is stored only in local `localStorage`

---

## Tech

| Item | Details |
|------|---------|
| Language | HTML5 · CSS3 · Vanilla JS (ES6+) |
| Dependencies | None (zero external dependencies) |
| Storage | localStorage (key: `prostateReport_v1`, `prostateTool_theme`) |
| Supported browsers | Chrome · Edge · Safari · Firefox (latest versions) |
| Mobile | iOS Safari · Android Chrome |

---

## Author

**Sungil Hwang, MD, PhD**  
Department of Radiology  

---

*Prostate MRI Structured Report · PI-RADS v2.1*
