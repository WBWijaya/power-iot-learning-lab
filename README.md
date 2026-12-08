# power-iot-learning-lab

Structured engineering notebook and open-source study lab for **Power System Analysis**, **High & Low Voltage Engineering**, **Solar PV / Renewable Energy (EBT)**, and **IoT Instrumentation**.

Maintained by [Wisnu Budi Wijaya](https://wbwijaya.my.id) · [GitHub Profile](https://github.com/WBWijaya) · [LinkedIn](https://www.linkedin.com/in/wbwijaya/)

---

### `01` Directory Structure

```text
power-iot-learning-lab/
├── 00_templates/
│   └── repo-study-template.md      # Standard template for dissecting open-source repos
├── 01_power_analysis_hv/           # Load flow, short-circuit, protection, HV fundamentals
├── 02_renewable_energy_pv/         # Solar PV sizing, irradiance & yield modeling
└── 03_low_voltage_iot_rnd/         # Power metering, ESP32, MQTT, Modbus prototypes
```

---

### `02` Curated Open-Source Reference Index

| Track | Repository | Focus | Status |
| :--- | :--- | :--- | :--- |
| `01` Power Analysis | [e2nIEE/pandapower](https://github.com/e2nIEE/pandapower) | Python power flow, optimal power flow, short-circuit | `Queued` |
| `01` Power Analysis | [PyPSA/PyPSA](https://github.com/PyPSA/PyPSA) | Power system & energy sector coupling simulation | `Queued` |
| `01` Power Analysis | [SanPen/VeraGrid](https://github.com/SanPen/VeraGrid) | Cross-platform grid modeling & contingency analysis | `Queued` |
| `02` Solar PV / EBT | [pvlib/pvlib-python](https://github.com/pvlib/pvlib-python) | Solar irradiance, PV array & inverter performance modeling | `Queued` |
| `02` Solar PV / EBT | [NREL/SAM](https://github.com/NREL/SAM) | System Advisor Model for techno-economic renewable analysis | `Queued` |
| `03` LV & IoT R&D | [openenergymonitor/EmonLib](https://github.com/openenergymonitor/EmonLib) | AC voltage, current, RMS & real power sensing library | `Queued` |
| `03` LV & IoT R&D | [esphome/esphome](https://github.com/esphome/esphome) | Declarative ESP32/ESP8266 telemetry & sensor firmware | `Queued` |

---

### `03` Study Method

Every repository studied in this lab follows a repeatable 4-step workflow using [`00_templates/repo-study-template.md`](./00_templates/repo-study-template.md):

1. **Architecture & Scope:** Map the problem solved, assumptions, and mathematical or hardware model.
2. **Local Reproduction:** Run a minimal working example locally and log inputs, outputs, and edge cases.
3. **Engineering Benchmark:** Cross-check results against standard tools (`ETAP`, `PSIM`, `AutoCAD`, or bench hardware).
4. **Applied Extension:** Extract reusable scripts, schematics, or modules for standalone portfolio projects.
