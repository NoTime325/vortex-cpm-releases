# Vortex CPM — Update Log (Changelog)

All notable releases, features, and fixes published for **Vortex CPM**.

---

## v2.0.0 (2026-12-26)
**Installer:** `VortexCPM_Setup_v2.0.0.exe` (`46.16 MB` / `48,398,637` bytes)  
**SHA-256:** `c57e6bfb99c444af523135bd28b1fbe88f64a6a2ff25afd44afb4a86d162b22e`

### Highlights
- **Standalone Windows Installer:** Native GPU-accelerated Rust UI (`vortex-ui.exe`) paired with a compiled Python engine (`engine\vortex-engine.exe`) — zero Python required on user PCs and zero raw `.py` source files shipped.
- **Startup Hub & Dual Workspaces (`Planning` | `Cost Control`):** Clean animated startup hub with **Recent Projects** session resume and two-way opt-in **Linked Crossover Sync** between Planning and Cost Control.
- **Planning & Primavera P6 CPM Fidelity:**
  - Calendar-aware F9 forward/backward pass (`DaysOfWeek` shifts + holiday exceptions), Retained Logic & Progress Override, Finish Milestone same-day handling, negative float under `Must-Finish-By`.
  - **BOQ Baseline Builder** (multi-file EN/AR/CSV + Excel activity lists) and **Master Plan (Tender Baseline)** with zero-error `BAC` conservation.
  - **DCMA 14-Point Schedule Quality Audit** & **Out-of-Sequence (OOS) Remediation** with controlled Logic Change Log.
  - **Variation Orders (VOs)**, **Revised Baselines** (2-part `TK_Active` split at Cut-Off Date), **Delay Analysis** (APAB / Windows / IAP / CAB), **TIA Claims**, and **Schedule Recovery** solver.
  - **4-Signal Site-Engineer Progress Reconciliation:** Automatically repairs forgotten statuses, Start+Finish rows with `% < 100%`, and `100%` rows without dates (English & Arabic).
- **Cost Control & Egyptian Construction Controls:**
  - 12-Column Monthly Cost Report (`MCR`), Commitments & `VOWD` Accruals, Zero-Sum budget transfers, 4 PMI `EAC` formulas, `TCPI`, Earned Schedule (`ES`, `SPI(t)`, `IEAC(t)`), Cash Flow & Peak Funding, and 10-Point MCR Audit Gate.
  - Egypt statutory IPC waterfall (**14% Law 157/2025 VAT** & **5% Legacy Contracting Tax**), WHT, NOSI, 75% MOS cap, CAPMAS / FIDIC 13.8 escalation, Subcontractor IPCs & back-charges, MOS waste norms, and Labor OT/Ramadan forecasting.
  - **Egypt Contractor Monthly Cost Report Studio:** 68 8-digit Arabic CSI codes, dual Client vs. Internal invoice `EV`, unit-rate resource breakdown cards, indirect + fixed assets depreciation, 6-deduction waste report, 15-line Fees & Sponsorship (`FS-01..FS-15`), 4-tier CPI RAG, Loss Report, Cost Index trend chart, 6-trap audit gate, Blank Input Template `.XLSX`, legacy Ehab-Nabil `.XLSX` importer, and 11-sheet live-formula Excel export.
- **Full Arabic RTL Reading, Writing & Export Support:** Connected contextual Arabic shaping and BiDi reordering inside `egui`, live RTL preview while typing, ReportLab PDF, Matplotlib, Excel, PowerPoint, and HTML5 parity.
- **Cloud Licensing v3.2:** Zero-secrets Supabase client integration (`vortex_crm`), blocking activation dialog, real-time presence heartbeats, offline grace window, and **Settings > License** (`Re-Verify Online` / `Deactivate This PC`).
- **Live 60 FPS GPU Execution Animations:** Counter-rotating Vortex spinner, 3px sweeping top energy ribbon, `Recalculating...` active button state, footer live elapsed timer, floating activity HUD, and green completion pulse (`0%` idle CPU).
- **Executive Exporters:** PDF, Excel (`.xlsx` live formulas), 16:9 PowerPoint (`.pptx`), interactive HTML5 Dashboard, Primavera P6 `.XER`, Markdown, 3-Tab Mapping Sheet, and 11-Sheet Egypt Monthly Cost Report.

### Quality & Audit Fixes (v2.0.0)
- Fixed `export_3tab_mapping_sheet()` leaking `"Contract NTP"` start milestones without a `boq_line_id` into `Schedule_Mapping`.
- Fixed Smart Arabic breakdown `is_qty_driver` quantity allocation to preserve `0.00` variance on 3-Tab Mapping round-trips.
- Implemented missing `RevisedBaselineEngine.export_revised_report()` 3-tab live-formula Excel exporter.
- Guarded `vo_engine._ensure_vo_rsrc()` against `.XER` files omitting the optional `rsrc_short_name` column.
- Fixed Activation modal layering (`Order::Middle` backdrop strictly below `Order::Foreground` dialog) and natural height sizing.
- Redirected frozen/installed SQLite storage automatically to `%LOCALAPPDATA%\VortexCPM\vortex_controls.db`.
