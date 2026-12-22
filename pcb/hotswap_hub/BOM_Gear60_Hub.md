# Gear60 Hub · Assembly changes

This change list covers 52 new designators on the USB sheet and 10 upgraded or reconnected designators on the keyboard sheet. Quantities are per keyboard. Order the unchanged keyboard parts separately.

## Keyboard sheet

| Designator | Qty | Value | Footprint | LCSC Part # |
|---|---:|---|---|---|
| J1 | 1 | TYPE-C-31-M-12 · USB-C | `Connector_USB:USB_C_Receptacle_HRO_TYPE-C-31-M-12` | [C165948](https://jlcpcb.com/partdetail/C165948) |
| F1 | 1 | SL1206150 · 1.5 A hold, 6 V resettable fuse | `Fuse:Fuse_1206_3216Metric` | [C70165](https://jlcpcb.com/partdetail/C70165) |
| U1 | 1 | AP2112K-3.3TRG1 · 600 mA LDO | `Package_TO_SOT_SMD:SOT-23-5` | [C51118](https://jlcpcb.com/partdetail/C51118) |
| U2 | 1 | USBLC6-2SC6 · host ESD | `Package_TO_SOT_SMD:SOT-23-6` | [C7519](https://jlcpcb.com/partdetail/C7519) |
| C1, C2 | 2 | 1 µF · 25 V X5R | `Capacitor_SMD:C_0402_1005Metric` | [C52923](https://jlcpcb.com/partdetail/C52923) |
| R1, R2 | 2 | 5.1 kΩ · 1% CC pull-downs | `Resistor_SMD:R_0402_1005Metric` | [C25905](https://jlcpcb.com/partdetail/C25905) |
| R7, R8 | 2 | 27 Ω · 1% RP2040 D+ and D− | `Resistor_SMD:R_0402_1005Metric` | [C25100](https://jlcpcb.com/partdetail/C25100) |

F1, U1 and U2 replace the original parts. J1, C1, C2, R1, R2, R7 and R8 retain their original electrical values. The order codes above match the schematic footprints, including the 0402 LDO capacitors.

## USB hub, bridge and external ports

| Designator | Qty | Value | Footprint | LCSC Part # |
|---|---:|---|---|---|
| U5 | 1 | FE1.1S-BSOP28BCN · four-port hub | `Package_SO:SSOP-28_3.9x9.9mm_P0.635mm` | [C9359](https://jlcpcb.com/partdetail/C9359) |
| Y2 | 1 | TAXM12M4RLBDDT2T · 12 MHz, 20 pF, 50 Ω ESR | `Crystal:Crystal_SMD_3225-4Pin_3.2x2.5mm` | [C133334](https://jlcpcb.com/partdetail/C133334) |
| U6 | 1 | CP2102N-A02-GQFN20R · USB to UART | `Package_DFN_QFN:SiliconLabs_QFN-20-1EP_3x3mm_P0.5mm_EP1.8x1.8mm` | [C969913](https://jlcpcb.com/partdetail/C969913) |
| U7, U8 | 2 | TPS2051CDBVR · active-high, 500 mA | `Package_TO_SOT_SMD:SOT-23-5` | [C129581](https://jlcpcb.com/partdetail/C129581) |
| U9, U10, U11 | 3 | USBLC6-2SC6 · USB-A and UART ESD | `Package_TO_SOT_SMD:SOT-23-6` | [C7519](https://jlcpcb.com/partdetail/C7519) |
| U12 | 1 | SN74LVC1G04DBVR · port enable inverter | `Package_TO_SOT_SMD:SOT-23-5` | [C7827](https://jlcpcb.com/partdetail/C7827) |
| J2, J4 | 2 | [Würth 614004134726](https://www.we-online.com/components/products/datasheet/614004134726.pdf) · USB-A 2.0, through-hole | `Connector_USB:USB_A_Wuerth_614004134726_Horizontal` | — · source separately |
| J5 | 1 | JST SM04B-SRSS-TB(LF)(SN) · 1 mm | `Connector_JST:JST_SH_SM04B-SRSS-TB_1x04-1MP_P1.00mm_Horizontal` | [C160404](https://jlcpcb.com/partdetail/C160404) |
| JP1 | 1 | Normally open · leave unbridged | `Jumper:SolderJumper-2_P1.3mm_Open_RoundedPad1.0x1.5mm` | — · bare pads |
| D80, D81 | 2 | KT-0603R · red TX and RX indicators | `LED_SMD:LED_0603_1608Metric` | [C2286](https://jlcpcb.com/partdetail/C2286) |

## USB sheet passives

| Designator | Qty | Value | Footprint | LCSC Part # |
|---|---:|---|---|---|
| R10 | 1 | 100 kΩ · 1% VBUSM | `Resistor_SMD:R_0603_1608Metric` | [C25803](https://jlcpcb.com/partdetail/C25803) |
| R11, R12, R14, R18 | 4 | 10 kΩ · 1% | `Resistor_SMD:R_0603_1608Metric` | [C25804](https://jlcpcb.com/partdetail/C25804) |
| R13 | 1 | 2.7 kΩ · 1% REXT | `Resistor_SMD:R_0603_1608Metric` | [C13167](https://jlcpcb.com/partdetail/C13167) |
| R15, R21, R22 | 3 | 1 kΩ · 1% | `Resistor_SMD:R_0603_1608Metric` | [C21190](https://jlcpcb.com/partdetail/C21190) |
| R16 | 1 | 22.1 kΩ · 1% VBUS upper leg | `Resistor_SMD:R_0603_1608Metric` | [C2838732](https://jlcpcb.com/partdetail/C2838732) |
| R17 | 1 | 47.5 kΩ · 1% VBUS lower leg | `Resistor_SMD:R_0603_1608Metric` | [C137715](https://jlcpcb.com/partdetail/C137715) |
| R19, R20 | 2 | 330 Ω · 1% UART series | `Resistor_SMD:R_0603_1608Metric` | [C23138](https://jlcpcb.com/partdetail/C23138) |
| C17, C31, C36 | 3 | 1 µF · 50 V X5R | `Capacitor_SMD:C_0603_1608Metric` | [C15849](https://jlcpcb.com/partdetail/C15849) |
| C18, C20, C22, C23, C26, C28, C30, C32, C35, C37, C40 | 11 | 100 nF · 50 V X7R | `Capacitor_SMD:C_0603_1608Metric` | [C14663](https://jlcpcb.com/partdetail/C14663) |
| C19, C21 | 2 | 10 µF · 10 V X5R | `Capacitor_SMD:C_0603_1608Metric` | [C19702](https://jlcpcb.com/partdetail/C19702) |
| C24, C25 | 2 | 22 pF · C0G, 1% | `Capacitor_SMD:C_0603_1608Metric` | [C2311930](https://jlcpcb.com/partdetail/C2311930) |
| C27, C29 | 2 | 4.7 µF · 16 V X5R | `Capacitor_SMD:C_0603_1608Metric` | [C19666](https://jlcpcb.com/partdetail/C19666) |
| C33, C34, C38, C39 | 4 | 100 µF · 10 V polarized tantalum, case B, 1.9 mm | `Capacitor_Tantalum_SMD:CP_EIA-3528-21_Kemet-B` | [C38416016](https://jlcpcb.com/partdetail/C38416016) |

## Assembly and bring-up

- **J2 and J4** use the specified upright Würth footprint. No matching LCSC order code was verified. Procure the exact through-hole part separately and check enclosure clearance before layout.
- **J5** carries ground, TX out, RX in and optional 3.3 V on pins 1 through 4. Keep JP1 open for a separately powered target. Closing it connects keyboard 3.3 V directly to pin 4.
- **U6** uses the [Silicon Labs QFN20 land pattern](https://www.silabs.com/documents/public/data-sheets/cp2102n-datasheet.pdf) with 0.50 mm pitch and a grounded 1.8 mm center pad. Select TXT on GPIO.2 and RXT on GPIO.3 for the active-low LEDs. The VBUS divider gives 3.41 V nominal at 5.00 V.
- **U5** uses the [original SSOP-28 rail connections](https://cdn-shop.adafruit.com/product-files/2991/FE1.1s%20Data%20Sheet%20%28Rev.%201.0%29.pdf) specified for the KiCad symbol. Confirm the silicon revision before assembly. The [Rev. B datasheet](https://datasheet.lcsc.com/lcsc/1811021220_Terminus-Tech-FE1-1S_C9359.pdf) permits backward compatibility and recommends leaving pins 12 and 28 open for B-only designs. TESTJ stays open for normal operation. Keep the hub rails and UART VDD separate from keyboard 3.3 V.
- **Y2** meets the hub’s 50 Ω ESR limit. Check the 22 pF load capacitors against the assembled oscillator’s stray and internal capacitance.
- **Port power** uses [TPS2051C](https://www.ti.com/lit/ds/symlink/tps2051c.pdf) switches with common fault reporting and inverted PWRJ. Fit two 100 µF capacitors per port with positive terminals toward switched VBUS. Budget 100 mA per downstream device in bus-powered mode. Verify total host current and startup inrush before production.
- **Routing** targets JLC04161H-7628 with 0.23 mm traces, 0.14 mm pair gap and 0.15 mm clearance. Confirm the physical stackup and impedance during PCB layout. Route through each ESD array using pads 1–6 and 3–4 for the two signal paths.
