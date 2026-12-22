# Gear60_Hub Hardware Design Specification

## 1. Goal & Scope
Modify the copied **Gear60 Hotswap** KiCad 9.0 project (`gear60_hub.kicad_pro`, `gear60_hub.kicad_sch`) to add an onboard **4-port USB 2.0 High-Speed Hub** and an **external USB-to-UART bridge** while keeping the existing Gear60 RP2040 keyboard matrix, flash, crystal, and switch/stabilizer layout intact.

**Primary Deliverable for this phase:**
1. Clean, ERC-verified **KiCad 9.0 schematic** (`gear60_hub.kicad_sch` + recommended hierarchical sub-sheet `usb_hub_uart.kicad_sch`).
2. Updated **KiCad 9.0 project design rules** (`gear60_hub.kicad_pro`) configured for **JLCPCB 4-layer PCB (`JLC04161H-7628`)** with 90 Ω USB 2.0 differential pair rules.
3. Updated **JLCPCB SMT BOM** (`BOM_Gear60_Hub.md`) listing every added/modified component with Designator, Value, Footprint, and LCSC Part #.
4. **Do NOT corrupt or overwrite** the existing routed switch matrix in `gear60_hub.kicad_pcb` (PCB layout update will be done in a separate phase after schematic review).

---

## 2. System Architecture

```text
[Host USB-C (J1, Upstream)]
   │ 5.1kΩ CC1/CC2 pull-downs (existing), F1 upgraded to 1.5A PTC, U2 upgraded to USBLC6-2SC6
   ▼
[4-Port USB 2.0 HS Hub IC: FE1.1s (SSOP-28)]
   ├── Downstream Port 1 (Internal) ──► Existing R7/R8 (27Ω) ──► RP2040 (U4) [Existing Keyboard]
   ├── Downstream Port 2 (Internal) ──► CP2102N (QFN-20) ──► 330Ω series + ESD ──► External UART Header (JST-SH 4-pin)
   ├── Downstream Port 3 (External) ──► TPS2051CDBV (500mA limit) + ~100µF low-profile bulk cap + USBLC6-2SC6 ──► USB-A #1
   └── Downstream Port 4 (External) ──► TPS2051CDBV (500mA limit) + ~100µF low-profile bulk cap + USBLC6-2SC6 ──► USB-A #2
```

---

## 3. Verified KiCad 9.0 Library & BOM Reference

All required symbols are built into **KiCad 9.0** (`E:\Programs\KiCad\9.0\share\kicad\symbols\`) and footprints into `E:\Programs\KiCad\9.0\share\kicad\footprints\`:

| Role | Reference | KiCad 9.0 Symbol | KiCad 9.0 Footprint | LCSC # (Ref) | Notes |
|---|---|---|---|---|---|
| Upstream Fuse (upgrade `F1`) | `F1` | `Device:Polyfuse_Small` (keep/update `F1`) | `Fuse:Fuse_1206_3216Metric` | `1.5A` PTC | Upgrade from 500 mA to **1.5 A** hold current |
| 3.3V LDO (upgrade `U1`) | `U1` | `Regulator_Linear:AP2112K-3.3` | `Package_TO_SOT_SMD:SOT-23-5` | `C51118` | Upgrade from 200 mA `XC6206` to **600 mA** `AP2112K-3.3` (connect EN to +5V, 1 µF in/out caps) |
| Upstream ESD (upgrade `U2`) | `U2` | `Power_Protection:USBLC6-2SC6` | `Package_TO_SOT_SMD:SOT-23-6` | `C7519` | Low-capacitance USB 2.0 HS (480 Mbps) ESD protection |
| 4-Port USB 2.0 Hub | `U5` | `Interface_USB:FE1.1s` | `Package_SO:SSOP-28_3.9x9.9mm_P0.635mm` | `C9359` | SSOP-28, Bus-Powered, 12 MHz crystal (`Y2`), 2.7 kΩ `REXT` (1%) |
| Hub Crystal | `Y2` | `Device:Crystal_GND24` | `Crystal:Crystal_SMD_3225-4Pin_3.2x2.5mm` | `C9002` | 12 MHz crystal + matching load caps (`22 pF` × 2) |
| USB-to-UART Bridge | `U6` | `Interface_USB:CP2102N-Axx-xQFN20` | `Package_DFN_QFN:QFN-20-1EP_3x3mm_P0.4mm_EP1.65x1.65mm` | `C969913` | Crystal-less, 3.3V logic, TX/RX LEDs on GPIO0/GPIO1 |
| Port 3 & 4 Power Switches | `U7`, `U8` | `Power_Management:TPS2051CDBV` | `Package_TO_SOT_SMD:SOT-23-5` | `C15149` / `C470687` | 500 mA current-limited USB power switch with soft-start & active-low `~{OC}` flag |
| Port 3, 4 & UART ESD | `U9`, `U10`, `U11` | `Power_Protection:USBLC6-2SC6` | `Package_TO_SOT_SMD:SOT-23-6` | `C7519` | Place immediately adjacent to `J2`, `J4`, and UART connector `J5` |
| Downstream USB-A #1 & #2 | `J2`, `J4` | `Connector:USB_A` | `Connector_USB:USB_A_Wuerth_614004134726_Horizontal` | THT USB-A 2.0 | Low-power peripherals (mouse, wireless dongle) |
| External UART Connector | `J5` | `Connector_Generic:Conn_01x04` | `Connector_JST:JST_SH_SM04B-SRSS-TB_1x04-1MP_P1.00mm_Horizontal` | `C160404` | Pinout: `1: GND`, `2: UART_TX_OUT`, `3: UART_RX_IN`, `4: UART_3V3_OPT` (via normally-open solder jumper `JP1`!) |
| UART 3.3V Isolation Jumper | `JP1` | `Jumper:SolderJumper_2_Open` | `Jumper:SolderJumper-2_P1.3mm_Open_RoundedPad1.0x1.5mm` | — | **OPEN by default** so external powered boards do not back-power or short keyboard `+3V3` |

---

## 4. Detailed Electrical Requirements (Verify Against Official Datasheets!)

1. **Preserve Existing Gear60 Circuitry:**
   - Do **NOT** disturb the switch matrix (`MX1..MX79`, `D*`, `ROW0..4`, `COL0..14`), RP2040 (`U4`), W25Q128 (`U3`), 12 MHz crystal (`Y1`), `BOOT1`, `RESET1`, or SWD header (`J3`).
   - Keep `R7`, `R8` (27 Ω series resistors) **strictly on RP2040's USB D+/D- lines** (`DS1` -> `R7/R8` -> `U4`).
   - Do **NOT** place 27 Ω series resistors on `FE1.1s` Upstream, Port 2 (`CP2102N`), Port 3 (`USB-A #1`), or Port 4 (`USB-A #2`) — `FE1.1s` and `CP2102N` have integrated USB termination.

2. **`FE1.1s` (`U5`, SSOP-28) Configuration & Power:**
   - Inspect the exact pinout of `Interface_USB:FE1.1s` in `E:\Programs\KiCad\9.0\share\kicad\symbols\Interface_USB.kicad_sym` before wiring!
   - **Bus-Powered mode**: Connect `VBUSM` through proper voltage divider / pull-up to `+5V` per FE1.1s datasheet (check `VBUSM` voltage rating: 3.3V sensing via resistor divider or 100 kΩ from VBUS, verify exact datasheet convention!).
   - **`REXT`**: Connect `2.7 kΩ` (1% precision) resistor to `GND`.
   - **Internal Regulators**: Bypass `VD33` (`3.3V` internal reg output) and `VD18` (`1.8V` internal reg output) with `10 µF` + `100 nF` decoupling caps to `GND` (do **NOT** short `FE1.1s`'s internal `VD33` rail directly to `U1`'s `+3V3` rail — keep `VD33` local to `FE1.1s`!).
   - **`XRSTJ` (Reset)**: Connect RC power-on reset (`10 kΩ` to `VD33` + `100 nF` or `1 µF` to `GND`, or follow FE1.1s reference).
   - **`OVCJ` (Overcurrent Input)**: Tie active-low `~{OC}` outputs from `U7` and `U8` (`TPS2051CDBV`, open-drain) together with a `10 kΩ` pull-up to `VD33` into `FE1.1s` `OVCJ` (and connect `PWRJ` / `EN` appropriately so `FE1.1s` or `+5V` cleanly enables `U7`/`U8` — note polarity: `TPS2051CDBV` has active-HIGH `EN`, whereas `TPS2052`/`TPS2041` is active-LOW; verify `FE1.1s` `PWRJ` polarity vs `TPS2051CDBV` `EN` polarity!).
   - **`TESTJ`**: Pull low to `GND` (normal operation, check FE1.1s pin name/polarity!).
   - **Downstream Mapping:**
     - `DM1` / `DP1` -> `RP2040_DM` / `RP2040_DP` (to existing `R7`/`R8` -> `U4`)
     - `DM2` / `DP2` -> `UART_DM` / `UART_DP` (to `U6` `CP2102N`)
     - `DM3` / `DP3` -> `USBA1_DM` / `USBA1_DP` (through `U9` `USBLC6-2SC6` to `J2`)
     - `DM4` / `DP4` -> `USBA2_DM` / `USBA2_DP` (through `U10` `USBLC6-2SC6` to `J4`)

3. **`CP2102N-Axx-xQFN20` (`U6`, Downstream 2 -> External UART):**
   - Inspect exact pinout in `Interface_USB.kicad_sym`.
   - Bus-powered 5V -> `VREGIN`, `VDD` bypassed (`4.7 µF` + `100 nF`) — keep `CP2102N`'s internal 3.3V `VDD` isolated from main `+3V3` (or power `VREGIN` & `VDD` cleanly per Silicon Labs AN976 / CP2102N datasheet!).
   - **`VBUS` sense pin**: **CRITICAL Silicon Labs CP2102N errata/datasheet requirement!** `VBUS` pin MUST be connected to `+5V` through a **22.1 kΩ (top) / 47.5 kΩ (bottom) voltage divider** (keeps VBUS sense ≤ 3.4V and prevents chip damage!).
   - **`~{RSTb}`**: Pull-up `1 kΩ` (or `10 kΩ`) to `VDD` (internal 3.3V).
   - **TX / RX External Protection**:
     - `TXD` -> `330 Ω` series resistor -> `U11` (`USBLC6-2SC6`) -> `J5` Pin 2 (`UART_TX_OUT`)
     - `RXD` -> `330 Ω` series resistor -> `U11` (`USBLC6-2SC6`) -> `J5` Pin 3 (`UART_RX_IN`)
     - Optional: 2 small `0603` status LEDs (`TX_LED`, `RX_LED`) with `1 kΩ` current-limiting resistors on `GPIO.0/TXT` and `GPIO.1/RXT` (active-low to `VDD`).
   - **`J5` Pin 4 (`UART_3V3_OPT`)**: Connected to `+3V3` **ONLY through `JP1` (`SolderJumper_2_Open`)** so external target boards do not conflict with keyboard power by default.

4. **Downstream USB-A Ports 3 & 4 (`J2`, `J4`):**
   - Each port gets its own `TPS2051CDBV` (`U7` for `J2`, `U8` for `J4`):
     - Input: `+5V` with `1 µF` + `100 nF` decoupling.
     - Output (`VBUS_P3`, `VBUS_P4`): **Low-profile bulk capacitance ≥ 100 µF** (e.g., `5 × 22 µF` 0805 MLCCs in parallel + `100 nF`) to prevent hot-plug voltage droop!
     - `USBLC6-2SC6` (`U9` for `J2`, `U10` for `J4`) on `D+`/`D-` and `VBUS_P3`/`VBUS_P4`.
     - USB-A shield (`SHIELD` pin) connected to `GND` (or via RC/0Ω option).

5. **4-Layer PCB Project Rules (`gear60_hub.kicad_pro`):**
   - Add a `USB_90OHM` netclass in `gear60_hub.kicad_pro` for JLCPCB `JLC04161H-7628` 4-layer stackup (`diff_pair_width: 0.23 mm`, `diff_pair_gap: 0.14 mm`, `track_width: 0.23 mm`, `clearance: 0.15 mm`).
   - Assign `USB_90OHM` netclass pattern for USB differential nets (`*DP*`, `*DM*`, `*D+*`, `*D-*`).

6. **Schematic Quality & Verification:**
   - Draw clean, readable, **orthogonally wired** schematic (no disconnected "net-label soup", no overlapping labels/wires, clean visual grouping of Hub / UART / Port 3 / Port 4).
   - Use a hierarchical sub-sheet (`usb_hub_uart.kicad_sch`) referenced from `gear60_hub.kicad_sch` so the root schematic stays tidy and maintainable.
   - Add `PWR_FLAG` where appropriate so new power rails don't introduce new `power_pin_not_driven` ERC errors!
   - **Verify before finishing using KiCad 9.0 CLI:**
     ```powershell
     & "E:\Programs\KiCad\9.0\bin\kicad-cli.exe" sch erc --output erc_report.rpt gear60_hub.kicad_sch
     & "E:\Programs\KiCad\9.0\bin\kicad-cli.exe" sch export svg --output svg_preview gear60_hub.kicad_sch
     ```
   - Ensure **ZERO new ERC errors** in the newly added Hub / UART / USB-A / Power circuitry, and inspect exported SVGs to confirm clean layout with zero overlapping text or disconnected pins.
