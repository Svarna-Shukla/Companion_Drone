# Companion Drone

An experimental wearable-controlled companion drone designed to follow its user at a safe offset, respond to gestures, and provide a voice-assistant interface through a connected phone.

> **Project status:** Planning / initial setup. No flight-capable hardware or tested autonomous-following system is claimed to exist yet. This repository will record verified progress as the project develops.

## Vision

Build the system in independently testable stages:
1. A wearable controller senses motion and recognizes deliberate gestures.
2. A communication link sends commands to a ground station / drone controller.
3. The aircraft supports conventional manual control and independently handles flight stabilization.
4. Later research explores safe person-following, obstacle detection, and navigation.
5. A phone acts as the voice-assistant gateway, keeping cloud AI and personal-service integrations off the flight-critical control loop.

## Core design principles
- **Safety before autonomy:** no autonomous flight until manual control, failsafes, and supervised testing are proven.
- **Flight controller owns stabilization:** AI or a phone must never be responsible for real-time attitude stabilization.
- **Manual override always available:** the pilot can immediately take control.
- **Incremental testing:** simulate first, test electronics without propellers, then progress only after each subsystem passes.
- **Evidence-based documentation:** record actual design decisions, test conditions, results, failures, and changes. Do not invent test results or hours.

## Current constraints
- Initial target budget: under US$80. This is a constraint to investigate, not a promise that a complete safe aircraft can be built for that amount.
- Available access: Windows laptop, USB-C cables, 3D-printer access, and a school engineering lab. Lab equipment is not assumed to be available for take-home use.
- Parts inventory and exact aircraft configuration are not yet confirmed.

## Planned milestones

| Milestone | Outcome | Status |
|---|---|---|
| 0. Project setup | Repository, requirements, risks, parts inventory | In progress |
| 1. Wearable prototype | Sensor data captured and gestures classified | Not started |
| 2. Communications | Reliable command link with defined loss-of-link behavior | Not started |
| 3. Simulation | Flight-control concepts tested in simulation | Not started |
| 4. Ground integration | Electronics integration and failsafe checks, props removed | Not started |
| 5. Manual flight | Supervised, legal, controlled flight with manual override | Not started |
| 6. Assisted following | Carefully bounded following experiments after safety review | Not started |
| 7. Voice assistant | Phone-based voice interface, isolated from flight-critical control | Not started |

## Repository map
- docs/ — requirements, architecture, safety, test plans, program notes
- hardware/ — component research, BOM, wiring and electronics
- firmware/wearable/ — wearable sensor and gesture-controller code
- firmware/ground-station/ — phone / computer gateway experiments
- firmware/flight-controller/ — integration notes and non-flight-critical experiments
- cad/ — original mechanical designs and exports
- simulation/ — simulation setup and results
- tests/ — test procedures and actual test records
- journal/ — dated engineering log

## Getting started
1. Read docs/requirements.md, docs/architecture.md, and docs/safety.md.
2. Inventory the school lab's available boards and sensors; record what can and cannot leave the lab.
3. Research compatible wearable sensors and flight-control options before buying anything.
4. Start with a wearable sensor prototype and simulated tests.

## Funding and program transparency
Program rules can differ. Before submitting the same project or hours to multiple programs, obtain written permission from each relevant organizer. Never duplicate time or expenses across claims. Follow each program's rules on AI assistance, authorship, public release, and evidence.

## License
No license has been selected yet. Until a license is added, all rights are reserved by the copyright holder. A license will be chosen once the project structure and any third-party dependencies are reviewed.
