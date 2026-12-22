# AICONTEXT — Gear60_Hub Project Guide for AI Agents & Setup

This document gives any AI agent (or human setting up a fresh machine) the exact environment, KiCad library setup, gotchas, hardware design context, and verification commands needed to work on this repository.

---

## 1. Repository Structure & Current Status

- `pcb/hotswap/`, `pcb/solder/`, `pcb/solder_rp2040zero/`: Original upstream **Gear60** (`cosmosalad/Gear60`) PCB files. **Keep untouched as reference.**
- `pcb/hotswap_hub/`: **Active custom fork project (`Gear60_Hub`)** — Gear60 hotswap base + onboard **4-port USB 2.0 High-Speed Hub** + **external USB-to-UART bridge** + **2× external USB-A 2.0 ports**.
  - `gear60_hub.kicad_pro`: KiCad 9.0 project with JLCPCB 4-layer `JLC04161H-7628` `USB_90OHM` diff-pair rules.
  - `gear60_hub.kicad_sch`: Root schematic (updated upstream USB-C `F1`/`U1`/`U2` + hierarchical `USB_Hub` sheet block; original RP2040 & switch matrix preserved).
  - `usb_hub_uart.kicad_sch`: Hierarchical sub-sheet (`/USB_Hub/`) containing `FE1.1s`, `CP2102N`, `TPS2051CDBV` ×2, `SN74LVC1G04`, `USBLC6-2SC6` ×3, USB-A ×2, JST-SH 4-pin UART header, and passive/power circuits.
  - `gear60_hub.kicad_pcb`: **Not yet updated** (currently untouched 2-layer Gear60 hotswap baseline). Next major task is upgrading this to 4-layer and laying out/routing the new hub/UART/USB-A circuitry.
  - `DESIGN_SPEC.md`: Full hardware specification.
  - `BOM_Gear60_Hub.md`: Added/changed BOM with LCSC part numbers and bring-up notes.
  - `erc_report.rpt` & `svg_preview/`: Latest ERC verification report (**0 errors**, **0 warnings on `/USB_Hub/`**) and exported SVGs.

---

## 2. Required Toolchain: KiCad 9.0.x

Target version: **KiCad 9.0.x** (verified with **9.0.8**). Do **not** silently upgrade to KiCad 10.x unless intentionally migrating formats and third-party libraries.

### Windows Installation (`winget`, custom path example on E: drive)
```powershell
winget install --id KiCad.KiCad --version 9.0.8 --exact --override "/currentuser /S /D=E:\Programs\KiCad\9.0" --accept-package-agreements --accept-source-agreements
```
*(NSIS rule: `/S` is case-sensitive and `/D=...` must be the last argument without quotes around the path.)*

---

## 3. Required KiCad Libraries & Setup Instructions

### A. Built-in KiCad 9.0 Standard Libraries (Bundled with KiCad 9.0)
All newly added Hub / UART / power / ESD / connector parts use standard KiCad 9.0 symbols & footprints:
- `Interface_USB:FE1.1s` (`Package_SO:SSOP-28_3.9x9.9mm_P0.635mm`)
- `Interface_USB:CP2102N-Axx-xQFN20` (`Package_DFN_QFN:SiliconLabs_QFN-20-1EP_3x3mm_P0.5mm_EP1.8x1.8mm`)
- `Power_Management:TPS2051CDBV` (`Package_TO_SOT_SMD:SOT-23-5`)
- `Power_Protection:USBLC6-2SC6` (`Package_TO_SOT_SMD:SOT-23-6`)
- `Regulator_Linear:AP2112K-3.3` (`Package_TO_SOT_SMD:SOT-23-5`)
- `74xGxx:74LVC1G04` / `SN74LVC1G04` (`Package_TO_SOT_SMD:SOT-23-5`)
- `Connector:USB_A` (`Connector_USB:USB_A_Wuerth_614004134726_Horizontal`)
- `Connector_Generic:Conn_01x04` (`Connector_JST:JST_SH_SM04B-SRSS-TB_1x04-1MP_P1.00mm_Horizontal`)
- `Jumper:SolderJumper_2_Open`

### B. `marbastlib` (`ebastler/marbastlib`) — **REQUIRED**
Used by all Gear60 PCBs for MX hotswap switch footprints, stabilizers, and Kailh 3D models (`PCM_marbastlib-mx`, `PCM_marbastlib-various`).

> **CRITICAL VERSION PINNING:** Use **`2025.08.03`** — it is the latest release targeting **KiCad 9.0**. Releases `2026.03.22` and newer target **KiCad 10.0**!

- **PCM Repository URL (GUI):**
  `https://raw.githubusercontent.com/ebastler/ebastler-KiCad-repository/main/repository.json`
- **Direct KiCad 9.0 PCM ZIP Download:**
  - URL: `https://github.com/ebastler/marbastlib/releases/download/2025.08.03/KiCAD-PCM-2025.08.03.zip`
  - SHA256: `13b1912bd2235f386ac32cdb5ad1852e509456a8ad26db2ba1d1e3fe6ce5016d`
- **Install Directory (`${KICAD9_3RD_PARTY}`):**
  - Windows: `%USERPROFILE%\Documents\KiCad\9.0\3rdparty\`
  - Linux: `~/.local/share/kicad/9.0/3rdparty/`
  - Extract ZIP subfolders into:
    - `symbols/com_github_ebastler_marbastlib/`
    - `footprints/com_github_ebastler_marbastlib/`
    - `3dmodels/com_github_ebastler_marbastlib/`
- **Register in KiCad Global Library Tables:**
  - `%APPDATA%\kicad\9.0\sym-lib-table` (Linux: `~/.config/kicad/9.0/sym-lib-table`): register each `*.kicad_sym` under `symbols/com_github_ebastler_marbastlib/` with nickname `PCM_<basename>` (e.g. `PCM_marbastlib-mx`, `PCM_marbastlib-various`).
  - `%APPDATA%\kicad\9.0\fp-lib-table`: register each `*.pretty` under `footprints/com_github_ebastler_marbastlib/` with nickname `PCM_<basename>`.

#### Required Compatibility Aliases (Gear60 2023 → marbastlib 2025.08.03)
Between 2023 (when Gear60 was created) and `2025.08.03`, `marbastlib` renamed Kailh MX hotswap files to include part number `CPG151101S11`. To avoid missing footprints/3D models when opening Gear60 PCBs without modifying existing board files, create these aliases inside `${KICAD9_3RD_PARTY}`:

1. **3D Model Alias** (in `3dmodels/com_github_ebastler_marbastlib/`):
   - Copy `HS_CPG151101S11_MX.step` → `HS_Kailh_MX.step`
2. **Footprint Aliases** (in `footprints/com_github_ebastler_marbastlib/marbastlib-mx.pretty/`):
   - For each size in `1u`, `1.25u`, `1.5u`, `1.75u`, `1.75u_STP_1.25`:
     - Copy `SW_MX_HS_CPG151101S11_<size>.kicad_mod` → `SW_MX_HS_<size>.kicad_mod`
     - Replace internal `(footprint "SW_MX_HS_CPG151101S11_<size>"` with `(footprint "SW_MX_HS_<size>"`.

### C. `kleeb` (`crides/kleeb`) — Optional (only for `pcb/solder_rp2040zero`)
- Repo: `https://github.com/crides/kleeb`
- Clone into `${KICAD9_3RD_PARTY}/kleeb`
- Register `*.kicad_sym` as `kleeb_<basename>` (e.g. `kleeb_mcu`) in `sym-lib-table`, and `*.pretty` as `<basename>` (e.g. `mcu`) in `fp-lib-table`.

### D. Windows / PowerShell Gotcha (UTF-8 BOM)
> **CRITICAL:** Never write `sym-lib-table`, `fp-lib-table`, `.kicad_sym`, `.kicad_mod`, or `.kicad_sch` with a UTF-8 BOM! Windows PowerShell 5.1 `Set-Content -Encoding UTF8` adds a BOM (`EF BB BF`) which causes KiCad 9.0 to fail loading the library table. Always write **UTF-8 without BOM** (`[System.IO.File]::WriteAllText($path, $text, [System.Text.UTF8Encoding]::new($false))`).

---

## 4. Hardware Architecture & Constraints (`pcb/hotswap_hub/`)

- **Block Diagram:**
  - Upstream USB-C (`J1`, 5.1 kΩ CC1/CC2, 1.5 A PTC `F1`, `USBLC6-2SC6` `U2`) → **`FE1.1s`** (`U5`, SSOP-28, Bus-Powered, 12 MHz `Y2`, `TESTJ` open, local `HUB_3V3`/`HUB_1V8` isolated from keyboard `+3V3`).
  - **DS1 (Internal):** Existing `R7`/`R8` (27 Ω, RP2040-only) → `RP2040` (`U4`).
  - **DS2 (Internal):** `CP2102N-A02-GQFN20` (`U6`, 0.50 mm pitch, `VBUS` 22.1 kΩ/47.5 kΩ divider = 3.41 V, local `UART_VDD` isolated from `+3V3`) → `330 Ω` series resistors (`R19`, `R20`) + `USBLC6-2SC6` (`U11`) → `J5` (`JST-SH 4-pin`: `1:GND, 2:TX_OUT, 3:RX_IN, 4:3V3_OPT` behind normally-open `JP1`). `D80`/`D81` on `GPIO.2`/`GPIO.3` (configure `TXT`/`RXT` once via Simplicity Studio or `cp210x-cfg`).
  - **DS3 & DS4 (External USB-A 2.0 for mouse/dongle):** `J2`, `J4` with per-port `TPS2051CDBV` (`U7`, `U8`, 500 mA limit, active-high `EN` driven from `FE1.1s` `PWRJ` via `SN74LVC1G04` inverter `U12`, shared open-drain `OC_N` → `OVCJ`), 2× 100 µF low-profile (1.9 mm) tantalum bulk caps per port, and `USBLC6-2SC6` (`U9`, `U10`).
  - **3.3 V Rail (`U1`):** Upgraded from `XC6206` (200 mA) to `AP2112K-3.3` (600 mA).
- **Manufacturing & PCB Layout Target (Next Phase):**
  - **JLCPCB 4-layer Economic PCBA (`JLC04161H-7628`, 1.6 mm)**.
  - **Keep ALL SMD parts + hotswap sockets on `B.Cu` (single-sided SMT)** to stay in Economic PCBA pricing.
  - **Recommended layer stackup:** `L1 (F.Cu): Matrix/Signal` / `L2: PWR (+5V, +3V3)` / `L3: Unbroken GND` / `L4 (B.Cu): SMD Parts + USB 2.0 480 Mbps Diff Pairs` (gives unbroken GND reference directly beneath `B.Cu` high-speed pairs).
  - **`USB_90OHM` rules:** `0.23 mm` width, `0.14 mm` pair gap, `0.15 mm` clearance (confirm with JLCPCB Impedance Calculator before ordering).
  - **Pre-fab checks still needed:** Confirm exact physical USB-A receptacle (`J2`, `J4`) footprint/height vs 60% case clearance (Würth `614004134726` has no verified LCSC code; consider sourcing separately or switching to a low-profile/mid-mount LCSC USB-A part), and verify `FE1.1s` Rev.A vs Rev.B silicon revision on pins 12/28.

---

## 5. Verification Commands (`kicad-cli`)

Replace `kicad-cli` path as appropriate (Windows default on this PC: `E:\Programs\KiCad\9.0\bin\kicad-cli.exe`):

```powershell
# Schematic ERC (expect 0 errors, 0 warnings on /USB_Hub/)
& "E:\Programs\KiCad\9.0\bin\kicad-cli.exe" sch erc --output pcb/hotswap_hub/erc_report.rpt pcb/hotswap_hub/gear60_hub.kicad_sch

# Export schematic SVGs / PDF for visual inspection
& "E:\Programs\KiCad\9.0\bin\kicad-cli.exe" sch export svg --output pcb/hotswap_hub/svg_preview pcb/hotswap_hub/gear60_hub.kicad_sch
& "E:\Programs\KiCad\9.0\bin\kicad-cli.exe" sch export pdf --output gear60_hub_sch.pdf pcb/hotswap_hub/gear60_hub.kicad_sch

# PCB DRC & 3D render check (after PCB layout phase)
& "E:\Programs\KiCad\9.0\bin\kicad-cli.exe" pcb drc --output pcb/hotswap_hub/drc_report.rpt pcb/hotswap_hub/gear60_hub.kicad_pcb
& "E:\Programs\KiCad\9.0\bin\kicad-cli.exe" pcb render --output bottom_preview.png --width 1200 --height 600 --side bottom pcb/hotswap_hub/gear60_hub.kicad_pcb
```
