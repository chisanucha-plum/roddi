# roddi-

Safety-first OBD-II diagnostic code dataset for everyday drivers, separated into a language-neutral core and standalone Thai (`th`) and English (`en`) locale packs.

## What is included

- `data/core/safety_rules.json`: deterministic severity rules covering flashing MIL, high-voltage EV/hybrid faults, oil pressure loss, overheating, high fuel pressure, timing sync, brakes/ABS, airbags/SRS, and CAN bus errors.
- `data/core/dtc_generic_sae.json`: 9,533 SAE J2012 generic OBD-II codes (`P0`, `P2`, `P34`, `B0`, `C0`, `U0`, `U3`) mapped to `system_group`.
- `data/core/dtc_curated.json`: safety metadata for 44 common trouble codes.
- `data/core/dtc_oem.json`: make-scoped safety metadata for 22 manufacturer-specific codes across 8 brands (`ford`, `hyundai`, `kia`, `isuzu`, `mitsubishi`, `nissan`, `toyota`, `mg`).
- `data/core/vehicles.json`: 21-brand vehicle catalog with model years and powertrains.
- `data/i18n/th/` and `data/i18n/en/`: plain-language explanations, safe check steps, offline templates, and DIY guardrail terms. Each locale contains only its own language and shares the same keys.

## Safety tiers

Every code evaluates to one of four ordered tiers:

1. `DIY_SAFE`: minor check a driver can handle safely (for example, a loose fuel cap).
2. `SELF_CHECK_FIRST`: basic visual check allowed when flagged safe; visit a shop if the light stays on.
3. `VISIT_SERVICE`: drive with caution for a short distance and have a mechanic inspect the car. DIY is disabled.
4. `STOP_IMMEDIATELY`: pull over, shut off the engine, and call a tow truck. DIY is disabled.

## Data sources and license

Original data, rules, and localized copy in this repository are licensed under the [MIT License](LICENSE).

Generic SAE J2012 code descriptions in `data/core/dtc_generic_sae.json` come from [foerbsnavi/OBDex](https://github.com/foerbsnavi/OBDex) (`CC0 1.0 Universal`). Full attribution is in [data/SOURCES.md](data/SOURCES.md).
