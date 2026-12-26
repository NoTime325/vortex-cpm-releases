# Vortex CPM — Update Log (Changelog)

All notable releases, features, and fixes published for **Vortex CPM**.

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
