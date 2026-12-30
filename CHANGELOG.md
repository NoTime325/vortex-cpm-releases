# Vortex CPM — Update Log (Changelog)

All notable releases, features, and fixes published for **Vortex CPM**.

---

## v2.3.0 (2026-12-30)
**Installer:** `VortexCPM_Setup_v2.3.0.exe` (`46.71 MB` / `48,973,953` bytes)  
**SHA-256:** `f7e8796103eeb14d44cce005dc23564e2074d4318a5f3cee396b4ac057fae571`

### Highlights
- **Manpower & Equipment Resource Loading (302 Civil + MEP Productivity Norms):** Embedded PyInstaller-safe catalog (`178` Civil across 15 sections + `124` MEP across 4 sections, `12` `RT_Labor` trades, `9` `RT_Equip` types) with bilingual EN/AR matching, `ton ↔ kg × 1000` conversion, zero-BAC-drift Units-Only P6 `.XER` export (`unit_id = ""`, per-row crew rates preserved), live-formula 4-sheet `Manpower_Loading_Report.xlsx`, **Load Manpower** toggles across Baseline Modes 0/1/2, new **Manpower & Crew Loader** tab in XER Tools, and **Dashboard Manpower Histogram & Trade Breakdown** card.
- **Recurring Update Notifications Until Downloaded:** Automatic startup check + periodic 15-minute live poll + recurring **10-minute reminder toast** (`Reminder #N` badge) and persistent top-bar `Update v2.3.0` button until downloaded.
- **BOQ Reading Restored (`Qty × Rate ≈ Amount`):** Restored exact algebraic verification/swap/fallback with optional `Map` sheet/column override panel.
- **Export Studio Layout Overhaul:** Fixed vertical stretch bug on `segmented_group` inside top-down panels while preserving LTR order in RTL toolbars; equal-height twin PPTX wells and aligned PDF/Excel/HTML and XER/Markdown export rows.
- **Core CPM & Baseline Fixes:** Persisted `driving_path_flag` and CPM `TASK` columns on `.XER` export; fixed `"ratio"` substring collision with `"Duration"` in Excel activity column inference; restored closing `:FF` tie on WBS `3.0 → 4.0` in Tender Master Plan.
- **Verified Quality Gate:** **22/22** Python test suites PASS (`152/152` RPCs, L1–L8), **21/21** Rust tests PASS, `0` Clippy warnings, real `Basement_G8_BOQ.xlsx` Mode 2 + Manpower (`BAC = 103,524,141.74 EGP`, `DCMA = 100.0%`, `BAC drift = 0.00`).

---

## v2.2.1 (2026-12-29)
**Installer:** `VortexCPM_Setup_v2.2.1.exe` (`46.61 MB` / `48,875,441` bytes)  
**SHA-256:** `bcb35496df02f2bab7e2f67f4b8c7d8d4e98851e322f4b345efb951b9efe1cf0`

### Highlights
- **XER Logic & ID Tools (new `Baseline Studio` tab):** *Auto-Link Relations Only* completes or rebuilds `TASKPRED` on an existing full `.XER` while preserving every Activity ID, name, WBS, duration, actual and cost (`0.00` BAC drift, `0` dangles, DCMA float tightening); *Rename Activity IDs* safely renames `task_code` / Project ID on approved `.XER` files (Prefix+Renumber, Find & Replace, Prefix/Suffix, Mapping File, inline edits) with a duplicate / >40-char validation gate and live-formula `ID_Crosswalk_Log.xlsx`.
- **BOQ-to-Schedule Cost Loader (.XER):** dynamic BOQ header detection, 3-tier matching (Exact / >=85% Fuzzy / Human Review), Many-to-1 & 1-to-Many splits, `Unmatched_Review.xlsx` round-trip, and a mandatory `±0.01` financial reconciliation gate.
- **Correct BOQ Cost Reading:** the BOQ total amount column (e.g. `PDF Amount الإجمالي`) is now read directly (no `Qty × Rate` recomputation), subtotal rows are excluded to prevent double counting, and costs load as P6 Pro 23 compliant `RT_Mat` material resources.
- **Floor-Matrix Mapping Sheet:** layout, codes, and styling now follow the provided sample workbook; Arabic MEP/ELV items no longer leak into Masonry.
- **DCMA 14-Point Compliance:** automatic High Float tightening keeps generated baselines at Grade A; fixed a crash when opening *Affected Activities*.
- **UI Polish:** Baseline Studio header no longer overlaps; XER tools use balanced, equal-size cards.
- **Verified Quality Gate:** `148/148` RPC 8-layer audit PASS, `18/18` Rust tests, `0` Clippy warnings.

---

## v2.2.0 (2026-12-26)
**Installer:** `VortexCPM_Setup_v2.2.0.exe` (`46.46 MB` / `48,713,958` bytes)  
**SHA-256:** `3f6badcab8331770dc97e25d632135124323c8d87ed0f7eb3a4061978880ae4e`

### Highlights
- **BOQ Floor-Matrix (7+1 Tab) & 6-Level WBS Baseline Studio (`Create Baseline → Mode 2`):**
  - Upload any bilingual Arabic/English or multi-building BOQ (`.xlsx`) with automatic building splitting (`Qty / N`), strict Rate/Amount filtering for **`فئة فقط` (`Rate Only`)** and **`محمل على البند` (`Included in Item`)** (zero false positives on Arabic specification text), and optional **Smart MEP Consolidation** with weighted-average LOA rates and exact **`0.00` BAC residual absorption**.
  - Export a zero-error **7+1 Tab Excel Mapping Workbook** (`<Model>-BOQ Loading`, `<Model> Loading`, `WBS` 6-level `L0..L5`, `Cost Loading`, `BOQ-Activity Loading`, `Activity List`, `Master ID`, and automated `Reconciliation_Audit`) with live formulas (`SUM`, `SUMIFS`, `INDEX/MATCH`, `COUNTIF`, `IFERROR`) and logical UTF-8 Arabic.
  - **Existing 7-Tab Repair Mode:** Import existing floor-matrix workbooks to automatically detect and repair duplicate `Item #` Cartesian join inflation, duplicate `Activity Name` `VLOOKUP` collisions, WBS typos, and flag scope-to-floor sanity anomalies before exporting a clean 8-tab `.xlsx` and fully linked `.XER`.
  - **Complete 6-Level WBS (`L0..L5`) + 5 `L1` Phases + 2D Line-of-Balance Crew-Wave CPM `.XER`:** Replaces unlinked `5d` skeletons with productivity-sized durations, `Key Dates` / `Engineering` / `Procurement` / `Construction` / `T&C` phases, zero-dangle floor-by-floor trade logic, and 100% BAC `TASKRSRC` cost loading achieving **100.0% DCMA 14-Point compliance (`BaselinePass = True`)**.
- **Weekly Site Photos (`.RAR` / `.ZIP` / `.7z`) & Company Logo Branding:**
  - Upload weekly site photo archives (native `.rar`, `.zip`, `.7z`, or loose images) with EXIF auto-orientation, subfolder discipline tagging, Zip-Slip protection, and SQLite persistence.
  - Upload a company logo and render both logo and weekly site photo galleries seamlessly across the native GPU Dashboard, offline base64 **HTML5 Dashboard**, **Executive `.PPTX` decks**, and **ReportLab `.PDF` reports** (with clean appendix page breaks).
- **PowerPoint Presentation Engine Overhaul:**
  - Upgraded custom sample theme/master cloning with crisp card grids, clean chart rendering, zero text overlap/clipping, dynamic per-project pagination, and 5-gate post-export verification.
- **Quality & Verification Gate:**
  - Passed full 8-layer audit (**`136/136` RPC endpoints, `100.00%`**), `15/15` Rust unit tests, `0` Clippy warnings (`-D warnings`), silent install test (`0` raw `.py` files), and verified end-to-end against real multi-building BOQ & 7-tab mapping workbooks.

---

## v2.1.0 (2026-12-26)
**Installer:** `VortexCPM_Setup_v2.1.0.exe` (`46.28 MB` / `48,531,904` bytes)  
**SHA-256:** `f16e9ef9b2bd1c26ec24cf05605b595aed4b58239e6f98304892ebe45b82a23a`

### Highlights
- **Logical Milestone Progress Derivation:**
  - Start / Commencement milestones (`TT_Mile`) with active or completed reachable downstream activities (or root commencement milestones on active schedules) now automatically resolve to **`100%` (`Completed`)** in both `.XER` updates and directly loaded schedules — even when a site Excel sheet accidentally left `0%` (emitting an audit warning).
  - Finish / Section milestones (`TT_FinMile`) remain strictly binary (`0%`/`100%`) in Primavera P6 `.XER`, while displaying **weighted upstream linked predecessor readiness `%`** (capped at `99.0%`, `"In Progress (Linked)"` / `"Behind (Linked)"`) with color coding and hover tooltips on the Dashboard.
  - Pure `0%` baselines remain completely untouched (`0%` / `Baseline`).
- **Sample-Driven Custom `.PPTX` Presentation Engine (`Planning → Reports`):**
  - Load any sample/reference `.pptx` deck (`tokenized` `{{...}}` template, untagged real client `sample_clone`, or 1–3 slide `theme_only` corporate master) with a live **Template Inspector Strip** (mode badge, aspect ratio, 5 painted RGB color swatches, slide flow, and warnings).
  - Dynamically adapts pagination, trades, baseline/completed/non-cost-loaded modes, and logical UTF-8 Arabic (`rtl="1"`), backed by relationship-safe OOXML cloning and a **5-gate post-export verifier** (zero leftover tokens, zero old-sample leaks, valid `rId`s).
  - Added **`Save Starter Token Template...`** to export an editable 7-slide corporate starter deck.
- **Multi-Project Schedule Update Hardening:**
  - Protects `TT_WBS` / `TT_LOE` from manual progress overwrites, computes true `TT_LOE` spans (`driving_path_flag = N`), and excludes `TT_LOE` from duration weighting (`Non-Cost-Loaded` badge).
  - Preserves real `TASKRSRC` actual costs by default (`preserve_actual_costs = True`), preventing `AC = EV` overwrites (`CPI == 1.00`), with an opt-out toggle.
  - Honors `sched_calendar_on_relationship_lag` (`pred`/`succ`/`24hr`/`proj`), `TT_Rsrc` driving resource calendars, `expect_end_date`, `resume_date`, `TASKPROC` step sync, and calendar-derived shift bounds.
  - Upgraded Excel/CSV ingestion with Arabic-Indic/Persian digits, P6 `*` markers, Excel error handling, soft-skipped summary tabs, 4-tier Activity ID matching (incl. leading-zero recovery), structured `Duplicate Activity ID Conflicts`, `Partial / Subcontractor` banner with one-click `Switch to Incremental Mode`, and true 3-way deltas (`BL-0` PV vs `Uₙ₋₁` weekly delta vs `Uₙ`) with dynamic disciplines.
- **WinUI 3 Mica UI, Animated Splash Screen & In-App Auto-Updater:**
  - Native Windows 11 DWM Mica, live Windows system accent & Dark/Light sync, 5 switchable themes, persistent rounded shell, drag-and-drop `.xer`/`.xlsx` loading, animated startup splash screen, and **Settings → Software Updates & Auto-Update** (live `latest.json` check + SHA-256 verified download).
- **Single-Source Versioning:** Rust UI version badges now read `CARGO_PKG_VERSION` directly (`v2.1.0`).

---

## v2.0.0 (2026-12-26)
**Installer:** `VortexCPM_Setup_v2.0.0.exe` (`46.16 MB` / `48,398,637` bytes)  
**SHA-256:** `c57e6bfb99c444af523135bd28b1fbe88f64a6a2ff25afd44afb4a86d162b22e`

### Highlights
- **Standalone Windows Installer:** Native GPU-accelerated Rust UI (`vortex-ui.exe`) paired with a compiled Python engine (`engine\vortex-engine.exe`) — zero Python required on user PCs and zero raw `.py` source files shipped.
- **Startup Hub & Dual Workspaces (`Planning` | `Cost Control`):** Clean animated startup hub with **Recent Projects** session resume and two-way opt-in **Linked Crossover Sync** between Planning and Cost Control.
- **Planning & Primavera P6 CPM Fidelity:** Calendar-aware F9 forward/backward pass, Retained Logic & Progress Override, Finish Milestone same-day handling, negative float under `Must-Finish-By`, BOQ Baseline Builder, Master Plan (Tender Baseline), DCMA 14-Point Audit, OOS Remediation, VOs, Revised Baselines (2-part `TK_Active` split), Delay Analysis, TIA Claims, Recovery solver, and 4-Signal Site-Engineer Progress Reconciliation.
- **Cost Control & Egyptian Construction Controls:** 12-Col MCR, Commitments & `VOWD` Accruals, Zero-Sum transfers, 4 PMI `EAC` formulas, `TCPI`, Earned Schedule, Cash Flow, 10-Point MCR Audit Gate, Egypt statutory IPC (`14%` Law 157/2025 VAT & `5%` Legacy), CAPMAS escalation, and **Egypt Contractor Monthly Cost Report Studio** (68 Arabic CSI codes, 6-deduction waste, 15-line `FS-01..FS-15`, 11-sheet live-formula `.XLSX`).
- **Full Arabic RTL Reading, Writing & Export Support** and **Cloud Licensing v3.2** (`vortex_crm`).
