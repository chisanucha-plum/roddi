# DTC Data Sources and Licensing

- `core/safety_rules.json`, `core/dtc_curated.json`, `core/dtc_oem.json`, `core/vehicles.json`: Original in-house deterministic safety rules, metadata, and vehicle catalog authored for this project from public recalls, NHTSA/manufacturer TSB references, and documented automotive service terminology.
- `core/dtc_generic_sae.json`: 9,533 SAE J2012 generic OBD-II code descriptions imported from [`foerbsnavi/OBDex`](https://github.com/foerbsnavi/OBDex) (`generic.min.json`, pinned commit `9ba1ffa095f3140d9e21b985b322ddea3134bb60`), licensed under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) (`LICENSE-DATA`), paired with original in-house `system_group` classification for deterministic safety evaluation.
- `i18n/th/*`: Original in-house Thai explanations, safe inspection steps, templates, and guardrail terms.
- `i18n/en/*`: Original in-house English explanations, safe inspection steps, templates, and guardrail terms.
- No data in this repository was extracted from or copied from any third-party commercial application.
