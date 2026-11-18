---
name: calibration
description: Architecture of the Wi-Fi calibration wizard (/calibrate, /api/cal/*, CalibrationPaths, CalibrationStore, CalibrationService, tools/cal_wizard.py). Use when changing or debugging tester calibration.
---

# Calibration over Wi-Fi

See `docs/CALIBRATION_API.md`. The tester serves a step-by-step wizard at
`/calibrate` (source `web/calibrate.html`; `extra_script.py` gzips it into the
generated `src/calibrate_html.h` on every build — edit the HTML, never the
header). Resistor sets and run history live in the operator's browser.

- **`CalibrationPaths.h`** — all 15 connections with drive configuration,
  ADC channels and physical end points (`from`/`to`, e.g. "B bottom", "A top"),
  `CalPathIndex`, and `defaultPathCorrection()`: per connection
  `R = scale * R(A-A model) + offset` (hw_rev3 table from two testers;
  identity elsewhere). `Cl-Cr` (socket A top to bottom) is the calibrated
  path. The calibration also measures B-B and C-C and stores the tester's own
  corrections for them (`CalibrationStore::saveCorrection`).
- **`CalibrationStore`** — NVS `cal_store`: model per path + previous (undo),
  ring of 6 run records. Model type `divider-ri` (M2) is current;
  `empirical-bidir` (Rs + c/R) is converted on load (`Ri = -c/Rs`);
  `empirical-v1` (forward-only readings) is ignored as outdated.
- **`CalibrationService`** — `/api/cal/*` handlers (async_tcp task) only
  request; the tester task's `Calibrating` state owns the hardware, samples
  continuously, applies saved models, mirrors progress on the LED matrix and
  ends after 5 min without API calls. Wi-Fi is locked on during a session.
- **`tools/cal_wizard.py`** — same flow from a terminal (Python stdlib).
