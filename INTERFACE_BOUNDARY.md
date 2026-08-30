# Interface Boundary — Working Draft

**Status:** Technical working draft

The purpose of this document is to separate two categories:

1. requirements that may be standardized across Energy Ports and compatible generators;
2. engineering that must remain site-specific.

## Candidate standardized boundary

| Area | Candidate EPS role | Status |
|---|---|---|
| Electrical connection | Define interface parameters and responsibilities | Hypothesis |
| Voltage/frequency compatibility | Define supported classes/ranges | Hypothesis |
| Protection | Define coordination boundary and minimum signals | Hypothesis |
| Synchronization | Define functional requirements | Hypothesis |
| Active/reactive control | Define control interface | Hypothesis |
| Metering | Define measurement/settlement boundary | Hypothesis |
| Communications | Define required data and protocol principles | Hypothesis |
| SCADA | Define integration boundary | Hypothesis |
| Cybersecurity | Define minimum interface requirements | Hypothesis |
| Emergency isolation | Define command/status boundary | Hypothesis |
| Compatibility evidence | Define documentation/test requirements | Hypothesis |

## Site-specific engineering expected to remain

- local grid studies;
- short-circuit studies;
- detailed protection settings;
- civil works;
- marine works;
- mooring and berth engineering;
- dredging;
- environmental design;
- site-specific cable routing;
- local permitting;
- jurisdiction-specific code compliance;
- load-specific operating strategy;
- site-specific redundancy and resilience design.

## Relationship to existing shore-power standards

EPS does not start from a blank sheet.

IEC/IEEE 80005-1 already defines general requirements for high-voltage shore connection (HVSC) systems used to supply ships with electrical power from shore. Its published scope includes HV shore distribution, shore-to-ship interface equipment, transformers/reactors, frequency conversion, ship distribution, and control, monitoring, interlocking and power-management systems.

IEC/IEEE 80005-2 addresses data interfaces and communication for monitoring and control in shore-connection systems. IEC 62613-1 covers plugs, socket-outlets and ship couplers for HV shore connection systems, including accessories up to 12 kV and 500 A.

These standards are direct technical precedents, but their stated architecture is primarily **shore source → ship load**. EPS investigates a different operating case: **mobile generator → shore grid / local load**.

The current EPS task is therefore not to duplicate shore-power standards. It is to determine, layer by layer, what can be:

- **Reuse** — applicable without material change;
- **Extend** — useful but requiring additional EPS requirements;
- **Reverse** — technically related, but assumptions change when power flow and source responsibility reverse;
- **Replace** — not suitable for the EPS operating case;
- **Unknown** — requires engineering review or testing.

Initial questions include protection coordination, synchronization authority, fault contribution, grounding/earthing, active/reactive power control, emergency isolation, metering/settlement, and responsibility for grid-code compliance.

See [STANDARDS_LANDSCAPE.md](STANDARDS_LANDSCAPE.md) for the first comparison map.

## Key question

Where can EPS draw a boundary that is technically meaningful, commercially useful, compatible with existing standards, and acceptable to engineers, utilities, generator operators and regulators?

## Primary references

- IEC/IEEE 80005-1:2019 — https://webstore.iec.ch/en/publication/29485
- IEC/IEEE 80005-2:2016 — https://standards.ieee.org/ieee/80005-2/5349/
- IEC 62613-1:2019 — https://webstore.iec.ch/en/publication/59924
