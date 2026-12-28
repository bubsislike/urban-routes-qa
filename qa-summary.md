# Urban Routes — Requirements, EP/BVA & Web UI QA Summary

* **QA Engineer:** Gregory Kaloyerakis
* **Metrics:** 4 Atomic Requirement Blocks | 20 EP/BVA Scenarios | 4 AeroTaxi Web UI Cases | 1 Blocker (`HS3-1` App Crash)

---

## 1. Requirements Scope (Atomic Blocks)

* **`FR-CS32` & `FR-CS34` (Card & CVV Entry):** 12-digit numeric card format (`nnnn nnnn nnnn`) with auto-spacing on blur, 2-digit CVV (`01`–`99`), `"Add"` button activation gates, displaying the last 4 digits of saved cards, and no limit on saved cards.
* **`FR-AT4` & `FR-AT6` (AeroTaxi Calculation):** Accurate calculation and display of total travel time (`Distance / Speed`) and travel cost.

---

## 2. Equivalence Partitioning & Boundary Value Matrix (20 Scenarios)

| Feature | Equivalence Class | Boundary Values | Sample Test Data | Result |
| :--- | :--- | :--- | :--- | :---: |
| Card Number | Valid numerical input | N/A | `0000`, `9999` | Pass |
| Card Number | Invalid input (letters) | N/A | `abcd efgh ijkl` | Fail |
| Card Number | Invalid special characters | N/A | `!@#$ %^&* ()_+` | Fail |
| Card Number | Valid length (12 chars) | `11`, `12`, `13` | `123456789012` | Pass |
| Card Number | Invalid length (< 12 chars) | `0`, `1`, `10`, `11`, `12` | `12345678901` | Fail |
| Card Number | Invalid length (> 12 chars) | `12`, `13`, `14` | `1234567890123` | Fail |
| Card Number | Spaces added automatically | `1234 5678 9012` | `123456789012` | Pass |
| Card Number | Invalid input with dashes | N/A | `---- ---- ----` | Fail |
| Card Number | Invalid input with periods | N/A | `.....` | Fail |
| Card Number | Segment boundaries (`0001`–`9999`) | `0000`, `0001`, `9998`, `9999` | `0000`, `9999` | Pass |
| CVV/CVC | Valid numerical input | N/A | `00`, `99` | Pass |
| CVV/CVC | Invalid input (letters) | N/A | `ab` | Fail |
| CVV/CVC | Invalid special characters | N/A | `!@` | Fail |
| CVV/CVC | Invalid input (dashes) | N/A | `---- ---- ----` | Review |
| CVV/CVC | Invalid input (periods) | N/A | `.....` | Fail |
| CVV/CVC | Invalid length (> 2 chars) | `2`, `3`, `4` | `12`, `123`, `1234` | Fail |
| CVV/CVC | `"Add"` button active (2 digits) | `2` | `12`, `99` | Pass |
| CVV/CVC | `"Add"` button inactive (< 2 digits) | `0`, `1`, `2` | `""`, `1`, `12` | Fail |
| CVV/CVC | Segment boundaries (`01`–`99`) | `00`, `01`, `98`, `99` | `01`, `99` | Pass |
| CVV/CVC | Valid leading zero | `01`, `09` | `00`, `09` | Pass |

---

## 3. AeroTaxi Web UI Execution (Windows 11 · Microsoft Edge)

| ID | Test Case | Test Data | Expected Result | Actual Result | Status | Jira |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| `t-1` | Travel time calculation (`FR-AT4`) | Dist: `100`, Speed: `50` | Calculates and displays travel time | Crash clicking Helicopter logo | Fail | [HS3-1](https://kaloyerakis.atlassian.net/browse/HS3-1) |
| `t-2` | Cost per unit distance input (`FR-AT4`) | `50` | Accepts positive input without error | Crash clicking Helicopter logo | Fail | [HS3-1](https://kaloyerakis.atlassian.net/browse/HS3-1) |
| `t-3` | Total travel time display (`FR-AT6`) | Dist: `100`, Speed: `50` | Displays correct total travel time | Crash clicking Helicopter logo | Fail | [HS3-1](https://kaloyerakis.atlassian.net/browse/HS3-1) |
| `t-4` | Cost per unit distance input (`FR-AT6`) | `2` | Accepts positive input without error | Crash clicking Helicopter logo | Fail | [HS3-1](https://kaloyerakis.atlassian.net/browse/HS3-1) |

> **QA Audit Notes:** Corrected header typo (`Equvilency` → `Equivalence`), corrected `l2345678901` → `12345678901` (leading digit `1`), clarified `t-1` expected result (travel time vs. distance), and flagged CVV dashes for re-check since it was marked Pass in the original sheet.
