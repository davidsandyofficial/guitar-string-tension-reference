# Data dictionary: Guitar String Tension & Gauge Reference v1.0.0

File: `data.csv` (UTF-8 without BOM, comma-separated, header row, LF line endings), 1800 data rows, 17 columns. SHA-256 `c21594b95914eaa411d30958f03af4bfdaaa9f97bf123657a1cc4570f5452ce8`.
Primary key: instrument + set + string_number + tuning + scale_length_in.

| Column | Type | Required | Allowed values / notes |
|---|---|---|---|
| instrument | string | yes | electric (1,440 rows), acoustic (360 rows) |
| set | string | yes | electric: 9-42, 9-46, 10-46, 10-52, 11-49, 12-52, 12-56, 13-56; acoustic: 11-52, 12-53, 13-56 |
| set_name | string | yes | As listed on the gauge chart |
| string_number | integer | yes | 1 to 6 |
| gauge_in | number | yes | 0.009 to 0.056 |
| construction | string | yes | plain, wound |
| material | string | yes | Plain steel (plain strings), Nickel wound (wound electric), Phosphor bronze (wound acoustic) |
| maker_code | string | yes | D'Addario code, e.g. PL010, NW026, PB053 |
| unit_weight_lb_per_in | number | yes | Published unit weight from the calculator dropdown |
| tuning | string | yes | E standard, Eb standard, Drop D, D standard, Drop C#, C standard, Drop C, B standard, Drop B, Drop A |
| note | string | yes | Note + octave, sharps spelled with # (e.g. D#2) |
| frequency_hz | number | yes | 2 decimals |
| scale_length_in | number | yes | electric: 24.75, 25, 25.5; acoustic: 25.4, 25.5 |
| scale_label | string | yes | Scale length with description |
| tension_lb | number | yes | unit_weight x (2 x scale_length x frequency)^2 / 386.4, 2 decimals |
| tension_kg | number | yes | tension_lb x 0.45359237, 2 decimals |
| tension_n | number | yes | tension_lb x 4.4482216152605, 1 decimal |

Companion file: `unit_weights.csv`, 41 rows (material, gauge_in, maker_code, unit_weight_lb_per_in, dropdown_label), copied from the calculator's D'Addario dropdown.
