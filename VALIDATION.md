# Validation: Guitar String Tension & Gauge Reference v1.0.0
Checked Dec 17, 2026 (evening, CT) by Sandy Music Lab. Script: `validate.py`; raw results: `validation.json` (kept with the build files). Sources: live pages saved Dec 17, 2026 ~6:21 PM CT: /guitar-string-tension-calculator/, /guitar-string-gauge-chart/, /tools/string-gauge-finder/ (all HTTP 200).

## Integrity
| Check | Result |
|---|---|
| File | data.csv, 266572 bytes, UTF-8 without BOM: yes, SHA-256 c21594b95914eaa411d30958f03af4bfdaaa9f97bf123657a1cc4570f5452ce8 |
| Rows | 1800 data rows (+ header) = 8 electric sets x 6 strings x 10 tunings x 3 scales (1,440) + 3 acoustic sets x 6 strings x 10 tunings x 2 scales (360) |
| Columns | 17 |
| Ragged rows | 0 |
| Empty / NaN / null cells | 0 |
| Leading/trailing whitespace | 0 |
| Duplicate rows | 0 |
| Duplicate primary keys | 0 |
| Non-numeric or non-finite numeric cells | 0 |
| Zero or negative numeric cells | 0 |
| pandas read | (1800, 17), 0 NA values |

## Source agreement
| Check | Result |
|---|---|
| Unit weight and maker code equal the live calculator dropdown for every row | mismatches: 0 |
| unit_weights.csv equals the live dropdown (41 entries) | yes |
| Gauge per set and string equals the live gauge chart tables | mismatches: 0 |
| Note equals the live finder tuning list for that string position | mismatches: 0 |
| Material rule (plain = plain steel; wound electric = nickel wound; wound acoustic = phosphor bronze) | violations: 0 |
| frequency_hz recomputed from note | mismatches: 0 |
| tension_lb recomputed from unit weight, scale and frequency | mismatches: 0 |
| tension_kg and tension_n consistent with tension_lb | mismatches: 0 / 0 |

## Cross-check against the published tables on the tension calculator page
48 of 48 published values agree: all 24 per-string cells of the "Guitar String Tension Chart" (within 0.05 lb), the set totals in "What is the ideal string tension" and "How much tension do you lose when you tune down" (within 1 lb, page values are rounded "about" figures), and the 3 Drop D low-string pairs (within 0.05 lb). The page's "12-53 acoustic on 24.75 in: about 154 lb" was not compared because acoustic sets are only computed at 25.4 and 25.5 in.

## License and citation
- LICENSE states CC BY 4.0: yes
- CITATION.cff parses as YAML: yes; license CC-BY-4.0, version 1.0.0

## Notes
- Calculator page table 1 cites the D'Addario EXL110 tension chart: .010 16.22, .013 15.39, .017 16.58, .026 18.38, .036 19.04, .046 16.91. Computed values here follow the dropdown unit weights and differ from that maker chart by up to about 0.6 lb on the wound .036 and .046 strings.
- Electric 8-38 and acoustic 10-47 were left out because the calculator dropdown has no published unit weight for .021w nickel wound, .023w or .039w phosphor bronze.
- Nothing was published or uploaded; this package is local only.
