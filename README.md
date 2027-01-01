# x86_components

Reverse-engineered pinouts, functional descriptions, and hardware documentation for undocumented vintage x86 chipset and peripheral ICs.

All documentation in this repository is reconstructed via continuity testing, diode measurements, and circuit tracing on real vintage hardware where official datasheets are unavailable.

---

## Documented Components

| Manufacturer | Part Number | Package | Function / Role | Reference Hardware | Documentation |
|---|---|---|---|---|---|
| **SiS** (Silicon Integrated Systems) | **85C407** | 100-Pin PQFP | Peripheral / Data Buffer & RTC Companion (for SiS 85C471) | EPoX / ProNiX GXA486SG | [Pinout & Notes](SIS_85C407/README.md) |
| **IMI** (Integrated Microcircuits INC.) | **SC470** | 28-Pin SSOP | CMOS PLL Frequency Synthesizer with two independent clock buffers | | [Datasheet](IMI_SC470/IMISC470.pdf) |

---

## Repository Structure

```text
x86_components/
├── IMI_SC470/
│   └── README.md
├── SIS_85C407/
│   └── README.md
├── LICENSE.md
└── README.md
```

---

## Contributing & Verification

If you have a motherboard equipped with any of the listed ICs and can verify open pins, strapping options, or alternate configurations, feel free to open an **Issue** or submit a **Pull Request**.

## License

This repository is licensed under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE.md) license.
