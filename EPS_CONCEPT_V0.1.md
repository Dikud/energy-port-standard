# Energy Port Standard — Concept v0.1

**Status:** Working draft  
**Purpose:** Technical discussion and early review  
**Maturity:** Pre-standardization concept

## 1. Purpose

Energy Port Standard (EPS) is a proposal for a repeatable interface between **mobile generation** and **coastal/local power demand**.

The working hypothesis is that generation mobility has limited market value if every new connection requires a substantially bespoke shore-side integration project.

EPS therefore focuses on one question:

> What must be standardized so that compatible generating assets can connect to multiple sites without redesigning the complete interface from first principles every time?

## 2. System idea

A conventional energy chain may look like:

Fuel extraction → maritime transport → unloading → inland transport → fixed generation → transmission/distribution → consumer.

A mobile-generation architecture may allow another chain:

Mobile generation → maritime relocation → coastal connection → local grid / Energy District → consumer.

EPS does not assume that the second architecture is always cheaper or preferable. The economic result depends on location, load profile, connection delay, grid reinforcement cost, fuel logistics, generator technology, regulation, financing, and operating model.

The role of EPS is to make the alternative architecture **comparable and repeatable enough to evaluate and deploy**.

## 3. Core concepts

### 3.1 The Plug

The **Plug** is a compatible mobile generating asset.

Potential implementations may include:

- floating thermal generation;
- floating nuclear generation;
- modular generating units;
- battery or hybrid systems;
- future mobile generation technologies.

EPS should remain technology-neutral wherever practical.

### 3.2 The Socket

The **Socket** is the shore-side standardized interface through which a compatible generating asset connects to the local energy system.

The Socket is not merely a cable. It may include defined boundaries for:

- electrical connection;
- protection;
- synchronization;
- control;
- communications;
- metering;
- cybersecurity;
- operational responsibility;
- conformity documentation.

### 3.3 Energy Port

An **Energy Port** is a shore-side infrastructure system capable of receiving power from compatible mobile generation.

It may include marine, electrical, control, protection, metering, communications and operational layers.

The exact site design remains site-specific.

### 3.4 Energy District

An **Energy District** is a reference concept for the local load-side system served through an Energy Port.

It may include industrial sites, ports, infrastructure clusters, data centers, mines, construction projects, remote settlements, or other concentrated loads.

These are areas for investigation, not confirmed target markets.

## 4. Proposed scope of standardization

EPS may ultimately define requirements for:

1. electrical interface boundary;
2. nominal voltage classes and allowable ranges;
3. frequency and synchronization requirements;
4. protection coordination principles;
5. fault contribution and fault handling requirements;
6. grounding / earthing boundary principles;
7. active and reactive power control interfaces;
8. communications protocols and minimum data set;
9. SCADA integration boundary;
10. metering and settlement boundary;
11. cybersecurity minimum requirements;
12. operational states and connection/disconnection procedure;
13. emergency shutdown and isolation interface;
14. compatibility documentation;
15. testing and conformity evidence;
16. roles and responsibilities at the generator/shore boundary.

This list is preliminary.

## 5. Explicitly outside the initial scope

EPS should not attempt to standardize the complete design of:

- the generating unit;
- the vessel or barge;
- the complete port;
- the complete local grid;
- marine structures;
- all civil works;
- all environmental controls;
- site-specific grid studies;
- jurisdiction-specific permitting;
- the complete safety case of any generating technology.

## 6. Design principle

**Standardized engineering, not no engineering.**

A real Energy Port will still require engineering for its location, power system, marine conditions, environmental conditions, load characteristics and regulatory environment.

The objective is to standardize repeatable boundaries, requirements and documentation so that each project does not begin from a blank sheet.

### 6.1 Existing precedent: shore power

Maritime electrical interoperability already has an important precedent.

IEC/IEEE 80005-1 defines high-voltage shore connection systems used to supply ships with electrical power from shore. Its scope includes shore distribution, interface equipment, conversion equipment, ship distribution, and control, monitoring, interlocking and power-management systems. IEC/IEEE 80005-2 addresses monitoring and control data interfaces, while IEC 62613-1 defines requirements for high-voltage plugs, socket-outlets and ship couplers.

This is **evidence that repeatable ship–shore electrical interfaces are technically meaningful**, but it is not evidence that EPS itself is solved.

The existing standards are primarily built around **shore source → ship load**. EPS investigates **mobile generator → shore grid / local load**, where protection, synchronization, fault contribution, active/reactive control, grounding, metering, grid-code responsibility and operating authority may differ materially.

Therefore the current technical task is to map existing requirements as **Reuse / Extend / Reverse / Replace / Unknown** rather than create a new interface from first principles.

See [STANDARDS_LANDSCAPE.md](STANDARDS_LANDSCAPE.md).

## 7. Interoperability hypothesis

The market-forming hypothesis is:

- one compatible generator should be able to connect to more than one Energy Port;
- one Energy Port should be able to accept more than one compatible generator type;
- compatibility should be demonstrated using repeatable requirements and evidence;
- the interface should survive changes in generation technology wherever possible.

If this is achievable, infrastructure and generating assets could become less tightly coupled than in conventional bespoke projects.

This remains a hypothesis to be tested.

## 8. Open-standard principle

The technical specification should be open enough to allow participation by:

- generator manufacturers and operators;
- utilities;
- ports;
- EPC companies;
- equipment vendors;
- classification bodies;
- regulators;
- engineering organizations;
- infrastructure developers.

An open specification does not prevent commercial activity around implementation, engineering, reference designs, conformity assessment, certification, software or operational tools.

The boundary between open specification and proprietary/commercial tooling is still to be defined.

## 9. Evidence needed before v1

Before a credible EPS v1 specification can exist, the initiative should obtain evidence in at least five areas:

### Problem evidence

Does the shore-side interface repeatedly create avoidable bespoke engineering, cost, schedule and risk?

### Technical evidence

Can a useful interface boundary be standardized without oversimplifying real power-system and marine engineering?

### Demand evidence

Are there real loads for which mobile generation is economically or strategically competitive with grid reinforcement or fixed local generation?

### Supply evidence

Are generator manufacturers/operators willing and technically able to design to a common interface?

### Commercial evidence

Is there a party willing to pay for analysis, engineering, conformity, infrastructure or related services around such an interface?

## 10. Current non-goals

EPS v0.1 is not trying to produce:

- a complete international standard;
- a certification scheme;
- a final voltage architecture;
- a final business model;
- a universal shore design;
- a universal generator design;
- a claim that mobile generation always beats the grid.

## 11. Next steps

The immediate work should be:

1. expand the adjacent-standards map and classify relevant requirements as Reuse / Extend / Reverse / Replace / Unknown;
2. define Interface Boundary v0.1;
3. collect real demand cases;
4. map generator-side requirements;
5. identify incompatibilities between generator classes;
6. create an initial decision-economics model;
7. obtain expert review;
8. identify a first plausible pilot or pre-pilot use case;
9. revise this document based on evidence.

## 12. Invitation to review

The most valuable feedback is feedback that can falsify the concept.

Reviewers are encouraged to identify:

- requirements that cannot be standardized;
- existing standards that make EPS redundant;
- missing safety or power-system constraints;
- generator incompatibilities;
- classification issues;
- regulatory barriers;
- real projects where the concept could be tested.

## Primary references

- IEC/IEEE 80005-1:2019 — https://webstore.iec.ch/en/publication/29485
- IEC/IEEE 80005-2:2016 — https://standards.ieee.org/ieee/80005-2/5349/
- IEC 62613-1:2019 — https://webstore.iec.ch/en/publication/59924
