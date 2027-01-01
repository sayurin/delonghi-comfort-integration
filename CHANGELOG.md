# Changelog

## [0.2.2](https://github.com/sayurin/delonghi-comfort-integration/compare/v0.2.1...v0.2.2) (2027-01-01)


### Bug Fixes

* **deps:** mitigate orjson vulnerabilities in development ([#33](https://github.com/sayurin/delonghi-comfort-integration/issues/33)) ([61e88e3](https://github.com/sayurin/delonghi-comfort-integration/commit/61e88e34b5ac1d2faea8220ca6dae663f851d8bb))
* migrate climate service argument to enum ([#46](https://github.com/sayurin/delonghi-comfort-integration/issues/46)) ([c9e0b22](https://github.com/sayurin/delonghi-comfort-integration/commit/c9e0b222b2b80846b1fb58cb02a1b59376e3bf49))

## [0.2.1](https://github.com/sayurin/delonghi-comfort-integration/compare/v0.2.0...v0.2.1) (2026-11-22)


### Bug Fixes

* **polling:** use a 60-second default ([#10](https://github.com/sayurin/delonghi-comfort-integration/issues/10)) ([8b4c768](https://github.com/sayurin/delonghi-comfort-integration/commit/8b4c768f8e7a5104394de799315d80fb4532533e))

## [0.2.0](https://github.com/sayurin/delonghi-comfort-integration/compare/v0.1.1...v0.2.0) (2026-11-11)


### ⚠ BREAKING CHANGES

* Support is limited to DL-heater devices on Home Assistant 2026.11.0 or later. Climate preset and fan values are normalized; update automations using the old values. Raw climate extra attributes are replaced by downloadable diagnostics.

### Features

* add account and device diagnostics, Japanese translations and sanitized heater fixtures ([d7403d0](https://github.com/sayurin/delonghi-comfort-integration/commit/d7403d0db585ccf930a6371f01e140060130e2d2))


### Bug Fixes

* repair consent parsing, token refresh, reauthentication and cloud failure handling ([d7403d0](https://github.com/sayurin/delonghi-comfort-integration/commit/d7403d0db585ccf930a6371f01e140060130e2d2))
* validate heater telemetry, commands and half-degree setpoints while preserving device identifiers ([d7403d0](https://github.com/sayurin/delonghi-comfort-integration/commit/d7403d0db585ccf930a6371f01e140060130e2d2))
