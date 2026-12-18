---

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25363557.svg)](https://doi.org/10.5281/zenodo.25363557)

license: cc-by-4.0
language:
  - en
pretty_name: Guitar String Tension & Gauge Reference
tags:
  - guitar
  - music
  - tabular
  - string-tension
  - string-gauge
size_categories:
  - 1K<n<10K
configs:
  - config_name: default
    data_files:
      - split: train
        path: data.csv
---

# Guitar String Tension & Gauge Reference (v1.0.0)

Load with: `load_dataset("davidsandyofficial/guitar-string-tension-reference")`

Calculated tension of every string in **11 common 6-string guitar sets** (8 electric nickel-wound sets, 3 acoustic phosphor-bronze sets), across **10 standard and drop tunings** and the scale lengths offered by the Sandy Music Lab string tension calculator. **1800 rows**, one per set, string, tuning and scale length.

- String tension calculator (unit weights and formula): https://sandymusiclab.com/guitar-string-tension-calculator/
- String gauge chart (set gauges): https://sandymusiclab.com/guitar-string-gauge-chart/
- String gauge finder (tuning note lists): https://sandymusiclab.com/tools/string-gauge-finder/
- All free browser tools: https://sandymusiclab.com/tools/

## How the numbers were made
Every tension is calculated, not measured, with the formula used by the Sandy Music Lab string tension calculator:

`tension (lb) = unit weight (lb/in) x (2 x scale length (in) x frequency (Hz))^2 / 386.4`

- **Unit weights** are the published D'Addario unit weights listed in the calculator's "pick a D'Addario string" dropdown (41 strings: plain steel, nickel wound and phosphor bronze). They are copied in `unit_weights.csv`.
- **Gauges per set** come from the "Complete electric" and "Complete acoustic guitar string gauge chart (per string)" tables on the gauge chart page, which use D'Addario's published EXL / EJ gauges as the reference.
- **Tunings** are the 6-string standard and drop tunings from the string gauge finder: E standard, Eb standard, Drop D, D standard, Drop C#, C standard, Drop C, B standard, Drop B, Drop A. DADGAD and Open G are not included.
- **Scale lengths**: electric sets at 25.5 in (Fender-style), 24.75 in (Gibson-style) and 25 in (PRS-style); acoustic sets at 25.5 in and 25.4 in (typical steel-string acoustic).
- Plain strings use plain steel unit weights; wound electric strings use nickel wound; wound acoustic strings use phosphor bronze. Frequency is A4 = 440 Hz equal temperament.

## Sets included
Electric:
- 9-42 (Super light (EXL120)): .009 .011 .016 .024w .032w .042w
- 9-46 (Super light top, regular bottom (EXL125)): .009 .011 .016 .026w .036w .046w
- 10-46 (Regular light (EXL110)): .010 .013 .017 .026w .036w .046w
- 10-52 (Light top, heavy bottom (EXL140)): .010 .013 .017 .030w .042w .052w
- 11-49 (Medium (EXL115)): .011 .014 .018 .028w .038w .049w
- 12-52 (Heavy, plain G (EXL145)): .012 .016 .020 .032w .042w .052w
- 12-56 (Heavy (typical, e.g. Ernie Ball Not Even Slinky)): .012 .016 .024w .036w .046w .056w
- 13-56 (Jazz medium (typical flatwound)): .013 .017 .026w .036w .046w .056w

Acoustic:
- 11-52 (Custom light (EJ13)): .011 .015 .022w .032w .042w .052w
- 12-53 (Light (EJ16)): .012 .016 .024w .032w .042w .053w
- 13-56 (Medium (EJ17)): .013 .017 .026w .035w .045w .056w

## Sets left out
- Electric 8-38 (Extra super light (EXL130)): no published unit weight in the calculator dropdown for .021w (Nickel wound). Left out rather than estimated.
- Acoustic 10-47 (Extra light (EJ15)): no published unit weight in the calculator dropdown for .023w (Phosphor bronze), .039w (Phosphor bronze). Left out rather than estimated.
- 7-string, 8-string, baritone and bass sets: their low strings are heavier than the .056 maximum in the dropdown.

## Where this dataset is published
- Zenodo (DOI 10.5281/zenodo.25363557): https://zenodo.org/records/25363557
- Hugging Face: https://huggingface.co/datasets/davidsandyofficial/guitar-string-tension-reference
- GitHub: https://github.com/davidsandyofficial/guitar-string-tension-reference
- Source page: https://sandymusiclab.com/guitar-string-tension-calculator/

## Files
- `data.csv`: the reference table, 1800 data rows, 17 columns.
- `unit_weights.csv`: the 41 published unit weights used, as listed by the calculator.
- `datapackage.json`: Frictionless Data Package descriptor with the column schema.
- `DATA_DICTIONARY.md`: column definitions.
- `VALIDATION.md`: validation checks and cross-checks against the published page tables.
- `CITATION.cff`, `.zenodo.json`, `LICENSE`, `README_HF.md` (Hugging Face dataset card), `SHA256SUMS`.

## Data dictionary
| Column | Meaning |
|---|---|
| instrument | `electric` or `acoustic` (steel-string) |
| set | Set name by thinnest and thickest gauge, e.g. `10-46` |
| set_name | Set name as listed on the gauge chart |
| string_number | 1 = thinnest (high E in standard tuning) to 6 = thickest (low E) |
| gauge_in | String gauge in inches |
| construction | `plain` or `wound` |
| material | `Plain steel`, `Nickel wound` or `Phosphor bronze` |
| maker_code | D'Addario single-string code for that gauge and material, e.g. `NW026` |
| unit_weight_lb_per_in | Published unit weight used, lb per inch |
| tuning | Tuning name |
| note | Note and octave the string is tuned to in that tuning |
| frequency_hz | Frequency of that note, Hz, 2 decimals |
| scale_length_in | Scale length in inches |
| scale_label | Scale length with its common description |
| tension_lb | Calculated tension in pounds, 2 decimals |
| tension_kg | tension_lb x 0.45359237, 2 decimals |
| tension_n | tension_lb x 4.4482216152605, 1 decimal |

## Notes
- Tensions are calculated estimates from published unit weights. Real tension varies with string construction, maker and how the string is measured, so check against your string maker's published data for critical setups.
- The 12-56 and 13-56 electric rows use the gauge chart's "typical" gauges; the 13-56 row is described there as a typical flatwound set, but nickel-wound unit weights are used here.
- Other brands use the same set names with small gauge differences on the G, D and A strings.

## License
Creative Commons Attribution 4.0 International (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/

## How to cite
Sandy, D. (2026). *Guitar String Tension & Gauge Reference* (Version 1.0.0) [Data set]. Sandy Music Lab. https://sandymusiclab.com/guitar-string-tension-calculator/
