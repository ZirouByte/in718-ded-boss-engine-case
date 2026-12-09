# IN718 Aero-Engine Case with Laser-Wire DED Bosses — Concept Drawing (`CONCEPT-GOC-001`)

![Sheet 1 — concept drawing](Concept_Case_DED_Bosses_Sheet1.png)

**[Download the full-resolution vector PDF (2 sheets)](Concept_Case_DED_Bosses.pdf)** · **[3D preview (STL)](Concept_Case_DED_Bosses_preview.stl)**

## What this is
A concept manufacturing drawing (ASME Y14.5-2018 conventions) and trade study for a fabricated Inconel 718 aero-engine case. The four instrumentation bosses are **grown in place by laser-wire directed energy deposition (DED)** and then machined, instead of being machined from bar stock, fitted into cut-outs and welded in.

The case is a generic part: Ø600 mm shell × 300 mm long, 3.2 mm IN718 sheet (AMS 5596), two machined ring flanges (AMS 5662), DED bosses from AMS 5832 wire. Calculated mass is about 23.5 kg.

## Trade-off summary

| | Baseline: welded inserts | Concept: DED grow-out |
|---|---|---|
| Detail parts | 7 (shell, 2 flanges, 4 inserts) | 3 + deposit |
| Weld joints to radiograph | 7 (seam, 2 flange, 4 insert) | 3 (seam, 2 flange) |
| Boss material | Bar stock, machined | IN718 wire (AMS 5832) |
| Boss repair | Cut out insert → new insert → re-weld → RT | Machine out → re-deposit → re-machine → FPI/CT |
| Main open issue | — | DED 718 allowables (no AMS material spec yet) |

## Engineering highlights
- **Datum reference frame tied to function:** A = aft flange mating face (seats the case), B = Ø610 pilot bore (centres it), C = 8.00 mm slot (clocks it). The thin shell is inspected restrained, with a free-state (Ⓕ) circularity check.
- **GD&T:** profile, position at MMC, projected tolerance zones on the boss threads, total runout on the forward register.
- **Distortion control:** opposed-pair deposition (D1 → D3 → D2 → D4) on a chilled backing mandrel, with 3D scan / stereo-DIC mapping after each pair. For equal pairs the second pair's 2-lobe ovality cancels the first; free-ring theory puts the leftover 4-lobe shape at about 1/12 of one pair's.
- **Process and NDT:** solution + double age (AMS 2774), 2.0 mm machining stock, FPI Level 3 / Level 4 in DED zones (ASTM E1417), CT of DED zones (ASTM E1570), AS9102 first article.
- **Repair loop:** the same frozen DED parameters can restore worn boss faces and threads, under approved repair data.

## Files
| File | Contents |
|---|---|
| `Concept_Case_DED_Bosses_Sheet1.png` | Sheet 1: views, sections, details, GD&T, notes, title block |
| `Concept_Case_DED_Bosses_Sheet2.png` | Sheet 2: weld/DED/inspection map, deposition sequence, build set-up, process route, qualification path |
| `Concept_Case_DED_Bosses.pdf` | Both sheets as vector PDF (ANSI D, 34 × 22 in) |
| `Concept_Case_DED_Bosses_preview.stl` | Visual mesh for GitHub's 3D viewer (mm). Not a CAD model |

## Method
Drawn programmatically in Python (matplotlib) from representative dimensions. Mass and the ring-distortion ratio are computed in code.

## Public sources behind the concept
- EU FP7 MERLIN research project: IN718 boss-on-case DED demonstrator — [CORDIS report](https://cordis.europa.eu/project/id/266271/reporting)
- FAA AC 33.15-3 (covers powder bed fusion only) — [FAA](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_33.15-3.pdf)
- Additive manufacturing in the MRO space, industry guidance (Dec 2025) — [AIA](https://www.aia-aerospace.org/wp-content/uploads/Considerations-for-the-Use-of-Additive-Manufacturing-in-the-MRO-Space-Dec-2025.pdf)
- SAE AMS7010 (laser DED process) — [ANSI webstore](https://webstore.ansi.org/standards/sae/saeams70102020)
- In-situ DIC measurement of weld distortion — [Materials (PMC)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6337268/)

## Disclaimer
Concept / portfolio piece built only from public information. All dimensions and tolerances are representative estimates and are **not** taken from any manufacturer's drawing. Not for manufacture. No export-controlled data.
