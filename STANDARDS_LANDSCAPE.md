# Existing Standards Landscape — Working Note

**Status:** Initial map  
**Purpose:** Identify what EPS should reuse, extend, reverse, replace, or investigate before drafting new requirements.

This document is deliberately incomplete. It is a research map, not a normative specification.

## Classification

- **Reuse** — requirement or architecture may apply without material change.
- **Extend** — existing requirement is useful but EPS needs additional requirements.
- **Reverse** — same interface area exists, but assumptions may change because the vessel/mobile asset is the source rather than the load.
- **Replace** — existing approach is likely unsuitable for EPS.
- **Unknown** — requires detailed engineering review or testing.

## Initial map

| Existing area | Existing reference | Existing direction / purpose | Initial EPS classification | Why it matters |
|---|---|---|---|---|
| HV shore connection architecture | IEC/IEEE 80005-1 | Shore supplies ship | Extend / Reverse | Closest system-level precedent for ship–shore HV electrical interoperability |
| Shore/ship interface equipment | IEC/IEEE 80005-1 | Shore-to-ship connection | Reuse / Extend | Physical and functional boundary may provide reusable concepts |
| Control, monitoring, interlocking, power management | IEC/IEEE 80005-1 | Safe shore supply to ship | Extend / Reverse | Source authority and operating states may change when mobile generation exports to shore |
| Data communication | IEC/IEEE 80005-2 | Monitoring/control communication | Reuse / Extend | Existing data models and sequences should be reviewed before inventing EPS protocols |
| HV plugs, socket-outlets and ship couplers | IEC 62613-1 | HV shore connection accessories up to 12 kV, 500 A | Unknown | Existing hardware may be relevant but EPS power classes may exceed its practical envelope |
| Protection coordination | IEC/IEEE 80005-1 + local grid requirements | Protect shore-fed ship connection | Reverse / Extend | Generator fault contribution and shore-grid protection responsibilities differ |
| Synchronization | IEC/IEEE 80005-1 + grid requirements | Connect ship distribution to shore supply | Reverse / Extend | EPS must identify synchronization authority and acceptable grid-forming/grid-following modes |
| Grounding / earthing | IEC/IEEE 80005-1 + project rules | Safe shore connection | Extend / Reverse | Source configuration and fault paths require explicit review |
| Active/reactive power control | Shore connection + grid-code requirements | Primarily ship as load | Reverse / Extend | Mobile generator becomes controllable source participating in local grid operation |
| Metering / settlement | Port/utility practice | Consumption from shore | Reverse / Extend | EPS may require generation export metering and commercial boundary |
| Emergency isolation | Shore connection standards | Safe disconnection | Reuse / Extend | Functional principle likely reusable; triggers and authority require review |
| Grid-code compliance | Local/national grid codes | Generator or load connection | Extend | EPS cannot replace jurisdiction-specific grid-code studies but may standardize evidence/interface requirements |

## Important scope distinction

Existing shore-power standards demonstrate that maritime electrical interfaces can be standardized across ships and ports.

They do **not** establish that a shore-power connection can simply be run backwards.

EPS must test, rather than assume, equivalence in:

- fault behaviour;
- synchronization;
- source authority;
- grid-forming / grid-following behaviour;
- protection;
- grounding;
- active/reactive control;
- black-start capability;
- islanding;
- metering and settlement;
- emergency shutdown;
- grid-code compliance;
- power levels and physical connection architecture.

## Next standards to investigate

- IEC/IEEE 80005 series;
- IEC 62613 series;
- IEC 61850 where relevant to communications/control;
- IEC 62786 and related DER connection requirements;
- relevant IEEE interconnection standards;
- IACS and classification-society rules;
- national and regional grid codes;
- port-specific OPS requirements;
- cybersecurity standards applicable to maritime and power-system interfaces.

## Primary references

- IEC/IEEE 80005-1:2019 — https://webstore.iec.ch/en/publication/29485
- IEC/IEEE 80005-2:2016 — https://standards.ieee.org/ieee/80005-2/5349/
- IEC 62613-1:2019 — https://webstore.iec.ch/en/publication/59924
