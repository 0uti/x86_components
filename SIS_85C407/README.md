# SiS 85C407 – Pinout & Functional Description (100-Pin PQFP)

Reverse-engineered pinout and functional documentation for the **SiS 85C407** companion IC, part of the **SiS 85C471 / 85C407** 486 VLB/ISA chipset. Since no official datasheet for the SiS 85C407 is publicly available, this documentation was reconstructed through hardware reverse engineering.

* **Chipset:** SiS 85C471 / 85C407 (486 VLB / ISA)
* **Package:** 100-Pin PQFP
* **Reference Board:** EPoX / ProNiX GXA486SG
* **Verification Method:** Continuity and diode testing on both the populated motherboard and a desoldered bare IC

---

## 1. Architecture & Function of the SiS 85C407

The **SiS 85C407** is the companion IC (Peripheral / Data Buffer & RTC Companion) to the **SiS 85C471** system controller and integrates the following functional blocks into a single package:

1. **8-Bit Data Bus Buffer (`HD0–7` ↔ `SD0–7` ↔ `XD0–7`):** Replaces discrete `74F245` bus transceivers for the lower data byte between the host bus, ISA bus, and peripheral bus (BIOS ROM, KBC). *(The upper byte `SD8–15` is routed through an external `74LS245`.)*
2. **Real-Time Clock & CMOS RAM (RTC):** Integrated MC146818-compatible RTC core with a `32.768 kHz` oscillator, `VBAT` backup, and internally wired `IRQ8`.
3. **3× 8-to-1 System Multiplexers (integrated `74F151` equivalents):** Bundles 23 external `IRQ`, `DRQ`, and system status lines along with the internal `IRQ8` signal via a synchronized 8-step counter (`MPXS0` & `MPXS2`) onto the three serial multiplex outputs `MPXI0`, `MPXI1`, and `MPXI2` toward the SiS 85C471.
4. **DMA Page & Address Buffer:** Buffers `HA16–HA23` onto `LA17–LA23` as well as `SA16–SA19`.
5. **Clock & Reset Conditioning:** Receives the `14.31818 MHz` reference clocks (`471REF` and `MPXS0`) and monitors the system reset and power-good signals (`PWRGOOD`, `/SYSRST`).

---

## 2. Complete Pin Table (Pins 1–100)

| Pin | Signal | Type | Function / Interconnection (Reference: GXA486SG) |
|---:|---|---|---|
| **1** | `IRQ10` | Input | Interrupt Request 10 (ISA slot B3 → MUX `MPXI2` Ch. 5) |
| **2** | `IRQ11` | Input | Interrupt Request 11 (ISA slot B4 → MUX `MPXI2` Ch. 6) |
| **3** | `IRQ14` | Input | Interrupt Request 14 (ISA slot B7 → MUX `MPXI2` Ch. 7) |
| **4** | `/IOCHCK` | Input | ISA I/O Channel Check / NMI trigger (ISA slot A1 → MUX `MPXI0` Ch. 0) |
| **5** | `WIRQ` | Input | FPU / Weitek Coprocessor Interrupt (→ MUX `MPXI0` Ch. 1) |
| **6** | `RC` | Output | Keyboard Controller Reset Output (→ MUX `MPXI0` Ch. 2; pulled down to GND on board via 1k resistor) |
| **7** | `DE-TURBO` | Input | Front-panel Turbo switch / De-Turbo (→ MUX `MPXI0` Ch. 3) |
| **8** | `DRQ0` | Input | DMA Request 0 (ISA slot B20 → MUX `MPXI0` Ch. 4) |
| **9** | `DRQ1` | Input | DMA Request 1 (ISA slot B18 → MUX `MPXI0` Ch. 5) |
| **10** | `DRQ2` | Input | DMA Request 2 / Floppy (ISA slot B6 → MUX `MPXI0` Ch. 6) |
| **11** | `DRQ3` | Input | DMA Request 3 (ISA slot B16 → MUX `MPXI0` Ch. 7) |
| **12** | `LA23` | I/O | Unlatched ISA Address Bit 23 (ISA slot C2) |
| **13** | `LA22` | I/O | Unlatched ISA Address Bit 22 (ISA slot C3) |
| **14** | `LA21` | I/O | Unlatched ISA Address Bit 21 (ISA slot C4) |
| **15** | `LA20` | I/O | Unlatched ISA Address Bit 20 (ISA slot C5) |
| **16** | `GND` | Power | Ground |
| **17** | `VCC` | Power | +5V Supply Voltage |
| **18** | `CFG0` * | Input | Configuration / strapping input *(isolated from internal VCC on bare IC; hardwired to VCC in PCB layout — see notes below)* |
| **19** | `LA19` | I/O | Unlatched ISA Address Bit 19 (ISA slot C6) |
| **20** | `LA18` | I/O | Unlatched ISA Address Bit 18 (ISA slot C7) |
| **21** | `LA17` | I/O | Unlatched ISA Address Bit 17 (ISA slot C8) |
| **22** | `SA16` | I/O | System ISA Address Bit 16 (ISA slot A15) |
| **23** | `GND` | Power | Ground |
| **24** | `SA17` | I/O | System ISA Address Bit 17 (ISA slot A14) |
| **25** | `SA18` | I/O | System ISA Address Bit 18 (ISA slot A13) |
| **26** | `SA19` | I/O | System ISA Address Bit 19 (ISA slot A12) |
| **27** | `GND` | Power | Ground |
| **28** | `471REF` | Input | 14.31818 MHz Reference Clock Input (from clock generator MX8315 Pin 4 `XCK`) |
| **29** | `/MASTER` | Input | ISA Bus Master Request (ISA slot D17) |
| **30** | `/REF` * | Input | Reference / Configuration input *(routed exclusively to a 1k pull-up resistor to VCC, no other board connections — see notes below)* |
| **31** | `HA23` | Input | Host Address Bus Bit 23 (486 CPU socket) |
| **32** | `HA22` | Input | Host Address Bus Bit 22 (486 CPU socket) |
| **33** | `HA21` | Input | Host Address Bus Bit 21 (486 CPU socket) |
| **34** | `HA20` | Input | Host Address Bus Bit 20 (486 CPU socket) |
| **35** | `GND` | Power | Ground (nibble separator) |
| **36** | `HA19` | Input | Host Address Bus Bit 19 (486 CPU socket) |
| **37** | `HA18` | Input | Host Address Bus Bit 18 (486 CPU socket) |
| **38** | `HA17` | Input | Host Address Bus Bit 17 (486 CPU socket) |
| **39** | `HA16` | Input | Host Address Bus Bit 16 (486 CPU socket; buffered to `SA16`) |
| **40** | `VCC` | Power | +5V Supply Voltage |
| **41** | `HD7` | I/O | Host Data Bus Bit 7 (486 CPU socket) |
| **42** | `HD6` | I/O | Host Data Bus Bit 6 (486 CPU socket) |
| **43** | `HD5` | I/O | Host Data Bus Bit 5 (486 CPU socket) |
| **44** | `HD4` | I/O | Host Data Bus Bit 4 (486 CPU socket) |
| **45** | `GND` | Power | Ground (nibble separator) |
| **46** | `HD3` | I/O | Host Data Bus Bit 3 (486 CPU socket) |
| **47** | `HD2` | I/O | Host Data Bus Bit 2 (486 CPU socket) |
| **48** | `HD1` | I/O | Host Data Bus Bit 1 (486 CPU socket) |
| **49** | `HD0` | I/O | Host Data Bus Bit 0 (486 CPU socket) |
| **50** | `/LDEN` | Input | Local Data Buffer Enable (from SiS 85C471) |
| **51** | `BDIR` | Input | Bus Data Direction (from SiS 85C471 pin) |
| **52** | `SDIR` | Input | System Data Bus Direction (from SiS 85C471) |
| **53** | `XD7` | I/O | Peripheral Data Bus Bit 7 (BIOS ROM / KBC) |
| **54** | `XD6` | I/O | Peripheral Data Bus Bit 6 (BIOS ROM / KBC) |
| **55** | `XD5` | I/O | Peripheral Data Bus Bit 5 (BIOS ROM / KBC) |
| **56** | `XD4` | I/O | Peripheral Data Bus Bit 4 (BIOS ROM / KBC) |
| **57** | `GND` | Power | Ground (nibble separator) |
| **58** | `XD3` | I/O | Peripheral Data Bus Bit 3 (BIOS ROM / KBC) |
| **59** | `XD2` | I/O | Peripheral Data Bus Bit 2 (BIOS ROM / KBC) |
| **60** | `XD1` | I/O | Peripheral Data Bus Bit 1 (BIOS ROM / KBC) |
| **61** | `XD0` | I/O | Peripheral Data Bus Bit 0 (BIOS ROM / KBC) |
| **62** | `GND` | Power | Ground |
| **63** | `GND` | Power | Ground |
| **64** | `VCC` | Power | +5V Supply Voltage |
| **65** | `SD0` | I/O | System ISA Data Bus Bit 0 (ISA slot A9) |
| **66** | `SD1` | I/O | System ISA Data Bus Bit 1 (ISA slot A8) |
| **67** | `SD2` | I/O | System ISA Data Bus Bit 2 (ISA slot A7) |
| **68** | `SD3` | I/O | System ISA Data Bus Bit 3 (ISA slot A6) |
| **69** | `GND` | Power | Ground (nibble separator) |
| **70** | `VCC` | Power | +5V Supply Voltage (nibble separator) |
| **71** | `SD4` | I/O | System ISA Data Bus Bit 4 (ISA slot A5) |
| **72** | `SD5` | I/O | System ISA Data Bus Bit 5 (ISA slot A4) |
| **73** | `SD6` | I/O | System ISA Data Bus Bit 6 (ISA slot A3) |
| **74** | `SD7` | I/O | System ISA Data Bus Bit 7 (ISA slot A2) |
| **75** | `MPXI1` | Output | Multiplexed Peripheral/Interrupt Bus 1 (to SiS 85C471) |
| **76** | `MPXI2` | Output | Multiplexed Peripheral/Interrupt Bus 2 (to SiS 85C471) |
| **77** | `MPXI0` | Output | Multiplexed Peripheral/Interrupt Bus 0 (to SiS 85C471) |
| **78** | `PWRGOOD` | Input | PSU Power-Good & front-panel Reset button (via 2.2k resistor) |
| **79** | `/DRRTC` | Input | RTC Data Read Strobe (from SiS 85C471, Port 71h) |
| **80** | `/DWRTC` | Input | RTC Data Write Strobe (from SiS 85C471, Port 71h) |
| **81** | `/ASRTC` | Input | RTC Address Strobe (from SiS 85C471, Port 70h) |
| **82** | `PSTRB` | Input | Power Strobe / Power-On Reset timing input (via 2N3904/2N3906 RC voltage-monitoring circuit) |
| **83** | `GND` | Power | Ground (shielding for watch crystal) |
| **84** | `RTC_X1` | Analog | 32.768 kHz Watch Crystal Terminal 1 |
| **85** | `RTC_X2` | Analog | 32.768 kHz Watch Crystal Terminal 2 |
| **86** | `VBAT` | Power | CMOS Battery Input (+3.6V / +3V) |
| **87** | `MPXS2` | Input | Multiplex Bus Sync/Select MSB (from SiS 85C471; syncs internal 3-bit counter) |
| **88** | `MPXS0` | Input | Multiplex Bus Select LSB / 14.31818 MHz Reference Clock (shared with SiS 85C471 from clock IC MX8315) |
| **89** | `DRQ5` | Input | 16-Bit DMA Request 5 (ISA slot D10 → MUX `MPXI1` Ch. 0) |
| **90** | `DRQ6` | Input | 16-Bit DMA Request 6 (ISA slot D12 → MUX `MPXI1` Ch. 1) |
| **91** | `DRQ7` | Input | 16-Bit DMA Request 7 (ISA slot D14 → MUX `MPXI1` Ch. 2) |
| **92** | `IRQ3` | Input | Interrupt Request 3 / COM2 (ISA slot B25 → MUX `MPXI1` Ch. 3) |
| **93** | `IRQ7` | Input | Interrupt Request 7 / LPT1 (ISA slot B21 → MUX `MPXI1` Ch. 4) |
| **94** | `IRQ12` | Input | Interrupt Request 12 / PS/2 Mouse (ISA slot D5 → MUX `MPXI1` Ch. 6) |
| **95** | `IRQ15` | Input | Interrupt Request 15 / Secondary IDE (ISA slot D6 → MUX `MPXI1` Ch. 7) |
| **96** | `IRQ1` | Input | Interrupt Request 1 / Keyboard (ASII KB-200 Pin 35 → MUX `MPXI2` Ch. 0) |
| **97** | `IRQ4` | Input | Interrupt Request 4 / COM1 (ISA slot B24 → MUX `MPXI2` Ch. 1) |
| **98** | `IRQ5` | Input | Interrupt Request 5 / LPT2 / Sound (ISA slot B23 → MUX `MPXI2` Ch. 2) |
| **99** | `IRQ6` | Input | Interrupt Request 6 / Floppy (ISA slot B22 → MUX `MPXI2` Ch. 3) |
| **100** | `IRQ9` | Input | Interrupt Request 9 / Cascade IRQ2 (ISA slot B4 → MUX `MPXI2` Ch. 4) |

> **\* Technical Note on Pins 18 & 30 (`CFG0` / `/REF`):**
> * **Pin 18 (`CFG0`):** Verified on a desoldered IC to have no internal continuity to the `VCC` power rail, confirming it is a genuine logic input. On the GXA486SG PCB, it is hardwired directly to `+5V` (`VCC`).
> * **Pin 30 (`/REF`):** Connected exclusively to a `1 kΩ` pull-up resistor to `+5V` (`VCC`), with no traces leading to other ICs, slots, or jumpers. Because it is active-low and pulled high, this function is disabled on the GXA486SG.
> * **Likely Function:** One of these two strapping/configuration inputs very likely acts as an **internal RTC enable/disable pin (`/RTCEN` or `RTCDIS`)** or clock/reference mode selector, allowing motherboard manufacturers to disable the integrated MC146818 RTC core (freeing ports `70h`/`71h` and `IRQ8`) when using an external Dallas/Odin RTC module. Since the GXA486SG uses the internal RTC, both inputs are tied high. Contributions or measurements from other SiS 85C407 motherboards (especially boards fitted with an external Dallas RTC) are welcome via Issues or Pull Requests.

---

## 3. Internal Multiplex Mapping (`MPXI0` – `MPXI2`)

The three integrated 8-to-1 multiplexers (equivalent to the three external `74F151` encoders in the SiS 85C471 reference design) are synchronized via `MPXS0` (Pin 88, LSB/Clock) and `MPXS2` (Pin 87, MSB):

| Channel | `MPXI0` (Pin 77) | `MPXI1` (Pin 75) | `MPXI2` (Pin 76) |
|---:|---|---|---|
| **0** | `/IOCHCK` (Pin 4) | `DRQ5` (Pin 89) | `IRQ1` (Pin 96) |
| **1** | `WIRQ` (Pin 5) | `DRQ6` (Pin 90) | `IRQ4` (Pin 97) |
| **2** | `RC` (Pin 6) | `DRQ7` (Pin 91) | `IRQ5` (Pin 98) |
| **3** | `TURBO_SW` (Pin 7) | `IRQ3` (Pin 92) | `IRQ6` (Pin 99) |
| **4** | `DRQ0` (Pin 8) | `IRQ7` (Pin 93) | `IRQ9` (Pin 100) |
| **5** | `DRQ1` (Pin 9) | `IRQ8` *(internal RTC)* | `IRQ10` (Pin 1) |
| **6** | `DRQ2` (Pin 10) | `IRQ12` (Pin 94) | `IRQ11` (Pin 2) |
| **7** | `DRQ3` (Pin 11) | `IRQ15` (Pin 95) | `IRQ14` (Pin 3) |

---

## 4. Power Supply Overview

* **`GND` (10 Pins):** `16, 23, 27, 35, 45, 57, 62, 63, 69, 83`
* **`VCC` (+5V, 4 Pins):** `17, 40, 64, 70`
* **`VBAT` (+3.6V / +3V, 1 Pin):** `86`