# Vortex CPM — Official Downloads & Update Log

Standalone **Windows 10 / 11 (64-bit)** desktop installer for **Vortex CPM — Project Controls & Cost Engineering Suite**.

> **Zero setup prerequisites:** No Python installation, no `.venv`, and no manual dependencies required. Everything is bundled inside a single installer.

---

## Latest Release — `v2.0.0` (2026-12-26)

- **Download Installer:** [`VortexCPM_Setup_v2.0.0.exe`](https://github.com/NoTime325/vortex-cpm-releases/releases/latest) (`46.16 MB`)
- **Update Log:** [CHANGELOG.md](./CHANGELOG.md)
- **Update Feed:** [latest.json](./latest.json)
- **SHA-256 Checksum:** [SHA256SUMS.txt](./SHA256SUMS.txt)

```text
c57e6bfb99c444af523135bd28b1fbe88f64a6a2ff25afd44afb4a86d162b22e  VortexCPM_Setup_v2.0.0.exe
```

### Verify Download Integrity (PowerShell)
```powershell
Get-FileHash .\VortexCPM_Setup_v2.0.0.exe -Algorithm SHA256
```

---

## System Requirements
- **OS:** Windows 10 or Windows 11 (64-bit)
- **Disk Space:** ~250 MB free
- **Internet:** Required for initial cloud license activation and periodic checks (10-day offline grace window)

---

## Installation
1. Download **`VortexCPM_Setup_v2.0.0.exe`** from [Releases](https://github.com/NoTime325/vortex-cpm-releases/releases/latest).
2. Run the installer (choose **Per-User** or **All Users**).
3. Launch **Vortex CPM** from the Start Menu or Desktop shortcut.
4. Enter your **`VCRM-CLOUD-XXXX-XXXX-XXXX`** license key to activate.
   - Your project database (`%LOCALAPPDATA%\VortexCPM\vortex_controls.db`) and license state (`%APPDATA%\VortexCRM\`) are preserved across upgrades and uninstalls.
