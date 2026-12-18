# QA Bug Reporting — Assignment No. 3

**Program:** Shine 10Pearls QA Internship (Manual + Automation)  
**Intern:** Muhammad Tayyab (`tayyab007-dot`)  
**Submission Date:** December 18, 2026  
**Test Environment:** Windows 10 (64-bit) — Microsoft Edge (Desktop)

---

## Overview

This repository contains the completed **Bug Reporting** deliverable for **Assignment No. 3** (`QA_Bug_Reporting_Assignment_3.xlsx`), documenting **10 verified defects** captured during exploratory manual testing across **4 target web applications** (14 of 40 checklist items executed; OpenCart Demo was not tested in this pass).

---

## Key Files

| File / Folder | Description |
| :--- | :--- |
| `QA_Bug_Reporting_Assignment_3.xlsx` | Complete workbook containing the **Release Notes & Dashboard** (live KPIs, summary tables, 3 charts, release recommendation), **Bug Reports** log (`BUG-001`–`BUG-010`), **Site Exploration Checklist**, **Sample Format Examples**, and **Severity & Priority Guide**. |
| `screenshots/` | Captured evidence screenshots matching the filenames referenced in Column N of the `Bug Reports` sheet. |
| `README.md` | Assignment summary, bug overview, and key findings. |

---

## Bug Summary

* **Total Bugs Logged:** **10**
* **By Severity:** 2 Critical | 1 High | 2 Medium | 5 Low
* **By Priority:** 2 Urgent (P1) | 1 High (P2) | 2 Medium (P3) | 5 Low (P4)
* **By Bug Type:** 5 UI / Visual | 2 Validation | 2 Functional | 1 Usability
* **By Application:** ParaBank (4) | TutorialsNinja Demo (3) | Buggy Cars Rating (2) | OrangeHRM Demo (1) | OpenCart Demo (0 — Not Tested)
* **Release Readiness Recommendation:** **Do Not Release (Critical Blockers)** — driven by critical financial input-validation failures and self-transfer handling on ParaBank.

---

## Logged Defects (`BUG-001` – `BUG-010`)

| Bug ID | Application | Module / Page | Title / Summary | Type | Severity | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `BUG-001` | Buggy Cars Rating | Profile | Duplicate 'Additional Info' heading displayed on Change Password card | UI / Visual | Low | Low (P4) |
| `BUG-002` | Buggy Cars Rating | Model Details / Comments | Combining Unicode (Zalgo) text in comments overflows and overlaps adjacent rows | UI / Visual | Medium | Medium (P3) |
| `BUG-003` | ParaBank | Transfer Funds | Transfer Funds accepts negative transfer amount (`-$9898.00`) | Validation | Critical | Urgent (P1) |
| `BUG-004` | ParaBank | Transfer Funds | Transfer Funds allows transferring money to the same account (`#20448` to `#20448`) | Functional | High | High (P2) |
| `BUG-005` | ParaBank | Bill Pay | Bill Pay accepts negative payment amount (`$-9898.00`) | Validation | Critical | Urgent (P1) |
| `BUG-006` | ParaBank | Transfer Funds / Bill Pay | Inconsistent currency sign and account number formatting across payment pages | UI / Visual | Low | Low (P4) |
| `BUG-007` | TutorialsNinja Demo | Shopping Cart | Unavailable / out-of-stock products allowed into Shopping Cart at quantity 1 | Usability | Medium | Medium (P3) |
| `BUG-008` | TutorialsNinja Demo | Shopping Cart | Alert banner `!` icon touches text with no spacing and close `×` sits at right edge | UI / Visual | Low | Low (P4) |
| `BUG-009` | TutorialsNinja Demo | Shopping Cart | Shopping Cart header displays `(0.00kg)` despite containing three physical devices ($941.99 subtotal) | Functional | Low | Low (P4) |
| `BUG-010` | OrangeHRM Demo | Leave / Assign Leave | Confirm Leave Assignment modal uses inconsistent casing (`OK` vs `Ok`) | UI / Visual | Low | Low (P4) |

---

## Key Observations & Scope Notes

* **Highest Risk Area — ParaBank:** Both **Transfer Funds** (`BUG-003`) and **Bill Pay** (`BUG-005`) accept negative amounts (`-9898.00`), and **Transfer Funds** allows same-account transfers (`BUG-004`). Formatting across both confirmation pages is also inconsistent (`BUG-006`).
* **Positive Checks Verified:**
  * On **Buggy Cars Rating**, the Profile form (`Age`, `Gender`, `Change Password`) properly rejected invalid manual test inputs, and `<img>` in Comments rendered safely as literal text (no markup injection observed).
  * On **OrangeHRM Demo**, sidebar navigation loaded cleanly and the insufficient leave balance confirmation dialog was clear and actionable.
* **Additional Minor Observations:**
  * On **Buggy Cars Rating** (`Profile` — Change Password card), a minor typo **`New Pasword`** appears in the password label (visible in `BUG-001_profile_duplicate_heading.png`).
  * On **OrangeHRM Demo** (`Dashboard`), `Punched Out: Mar 29th at 01:19 PM (GMT 7)` is missing the `+` sign before `7`.
* **Not Tested:** **OpenCart Demo** (`https://demo.opencart.com/`) was not tested during this pass.

---

## Screenshots Included (`screenshots/`)

* `BUG-001_profile_duplicate_heading.png`
* `BUG-002_comments_unicode_overlap.png`
* `BUG-003_parabank_negative_transfer.png` *(also covers `BUG-004` and part of `BUG-006`)*
* `BUG-005_parabank_negative_billpay.png` *(also covers part of `BUG-006`)*
* `BUG-007_tutorialsninja_out_of_stock_cart.png` *(also covers `BUG-008` and `BUG-009`)*
* `BUG-010_orangehrm_ok_casing.png`