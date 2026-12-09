# IN718 engine case with DED-grown bosses (CONCEPT-GOC-001)

![Sheet 1](Concept_Case_DED_Bosses_Sheet1.png)

Full drawing set: [PDF, 2 sheets](Concept_Case_DED_Bosses.pdf). 3D preview: [STL](Concept_Case_DED_Bosses_preview.stl) (GitHub shows it in the browser).

## Background

Fabricated engine cases usually get their instrumentation bosses as separate machined inserts. The shell is cut, the insert is fitted and welded in, and every one of those welds has to be radiographed. This drawing looks at growing the four bosses directly on the shell with laser-wire directed energy deposition (DED), then machining them to size.

The part is generic: a 600 mm diameter, 300 mm long shell rolled from 3.2 mm Inconel 718 sheet (AMS 5596), two machined ring flanges (AMS 5662), and bosses deposited from IN718 wire (AMS 5832). Calculated mass is about 23.5 kg.

## Welded inserts vs. DED bosses

| | Welded inserts (baseline) | DED bosses |
|---|---|---|
| Detail parts | 7 (shell, 2 flanges, 4 inserts) | 3, plus the deposit |
| Welds to radiograph | 7 | 3 (seam and 2 flanges) |
| Boss material | Bar stock | IN718 wire, AMS 5832 |
| Boss repair | Cut out insert, fit a new one, re-weld, RT | Machine out, re-deposit, re-machine, FPI/CT |
| Main open issue | Established process | No published material allowables for DED 718 yet |

## Notes on the design

- The datums follow how the case sits in the engine. A is the aft flange face it bolts to, B is the 610 mm pilot bore that centers it, and C is the 8 mm slot that clocks it. The shell is thin, so it's inspected restrained, with one circularity check in the free state.
- The GD&T covers profile, position at MMC, projected tolerance zones on the boss threads, and total runout on the forward register.
- Heat from the deposit will pull the shell out of round. The bosses go on in opposite pairs (D1 and D3, then D2 and D4) over a chilled backing mandrel. With equal pairs, the second pair's two-lobe distortion cancels the first, and a thin-ring calculation puts the leftover four-lobe shape at roughly 1/12 of what one pair causes alone. The shell gets 3D scanned after each pair to check this.
- After welding and deposition the part is solution treated and double aged (AMS 2774). Inspection is FPI (ASTM E1417), CT of the DED zones (ASTM E1570), and an AS9102 first article.
- The same deposition parameters could later be used to repair worn boss faces and threads, under approved repair data.

## Files

- `Concept_Case_DED_Bosses_Sheet1.png`: sheet 1, views, sections, details, GD&T, notes
- `Concept_Case_DED_Bosses_Sheet2.png`: sheet 2, weld/DED/inspection zone map, deposition sequence, build setup, process route, qualification plan
- `Concept_Case_DED_Bosses.pdf`: both sheets, ANSI D (34 x 22 in)
- `Concept_Case_DED_Bosses_preview.stl`: rough mesh for the GitHub 3D viewer (mm), not a CAD model

The sheets were drawn with a Python script (matplotlib) instead of a CAD package. Dimensions are representative. The mass and ring-distortion numbers are calculated in the script.

## References

- EU FP7 MERLIN project, IN718 boss-on-case DED demonstrator: [CORDIS](https://cordis.europa.eu/project/id/266271/reporting)
- FAA AC 33.15-3 (covers powder bed fusion only): [FAA](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_33.15-3.pdf)
- AIA, Considerations for the Use of Additive Manufacturing in the MRO Space (Dec 2025): [PDF](https://www.aia-aerospace.org/wp-content/uploads/Considerations-for-the-Use-of-Additive-Manufacturing-in-the-MRO-Space-Dec-2025.pdf)
- SAE AMS7010, laser DED process: [ANSI webstore](https://webstore.ansi.org/standards/sae/saeams70102020)
- In-situ DIC measurement of weld distortion: [PMC](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6337268/)

Portfolio concept made from public information only. Dimensions and tolerances are my estimates, not taken from any manufacturer's drawing. Not for manufacture. No export-controlled data.
