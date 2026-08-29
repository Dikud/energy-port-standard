# Energy Port Standard (EPS)

**Stop moving joules. Deliver kilowatts.**

Energy Port Standard (EPS) is a working initiative to define an open infrastructure interface for connecting mobile generation to coastal power demand.

The core hypothesis is simple: if generation can become mobile, the shore-side connection should not have to be reinvented from scratch every time.

EPS does **not** attempt to standardize an entire port, power plant, or local grid. It focuses on the boundary between a compatible mobile generating asset and the shore-side energy system.

> Standardized engineering, not no engineering.

## Status

This repository contains an **early working concept**, not an adopted or certified industry standard.

Everything here should be read as one of three things:

- **Evidence** — something supported by observed practice, published requirements, or real cases;
- **Hypothesis** — something that needs to be tested;
- **Vision** — something that may become possible if interoperability works.

The purpose of publishing early is to invite technical criticism before the concept hardens into a specification.

## What EPS is trying to define

The proposed scope may include:

- interface boundaries;
- electrical compatibility requirements;
- protection and synchronization principles;
- control and communications interfaces;
- SCADA integration;
- metering and settlement boundaries;
- cybersecurity requirements;
- connection procedures;
- compatibility documentation;
- conformity and certification requirements.

## What EPS is not trying to define

EPS should not replace site-specific engineering. It should not prescribe:

- the entire port design;
- the complete generator design;
- the complete local grid;
- all civil and marine works;
- every environmental requirement;
- every jurisdiction-specific regulatory requirement.

Every real connection will still require engineering.

## Repository structure

- [`docs/EPS_CONCEPT_V0.1.md`](docs/EPS_CONCEPT_V0.1.md) — current working concept
- [`docs/INTERFACE_BOUNDARY.md`](docs/INTERFACE_BOUNDARY.md) — initial boundary between standardized and site-specific engineering
- [`docs/OPEN_QUESTIONS.md`](docs/OPEN_QUESTIONS.md) — questions that should be answered before a real specification exists
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — how to review and contribute
- [`GOVERNANCE.md`](GOVERNANCE.md) — temporary governance principles for the initiative
- [`CHANGELOG.md`](CHANGELOG.md) — public record of material changes

## Current work

The current work is focused on:

1. defining the interface boundary;
2. testing whether the problem repeats across real demand cases;
3. mapping generator-side compatibility requirements;
4. comparing mobile generation with grid reinforcement and fixed local generation;
5. identifying a plausible first use case;
6. gathering technical review from energy, maritime, grid, EPC and regulatory specialists.

## How to contribute

The most useful contribution at this stage is criticism.

Please open an Issue if you can identify:

- a technical assumption that is wrong;
- an existing standard that already solves part of the problem;
- a missing interface requirement;
- a regulatory or classification constraint;
- a real use case that would test the concept;
- a generator architecture that would be incompatible with the proposed boundary.

See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Publication

The reasoning behind EPS is being documented publicly in **Socket Matters**.

Website and publication links can be added here once the public URLs are finalized.

## Disclaimer

This repository is exploratory engineering work. It is not a binding technical standard, certification scheme, engineering design, safety case, regulatory approval, or investment solicitation.
