# Project requirements

**Status:** Draft — requirements to be validated through research and testing.

## User-facing goals
- Wearable form factor (initially compare bracelet and ring) with a motion sensor and deliberate command button.
- In normal use, the drone follows the wearer independently of ordinary arm movement.
- Wrist / arm gestures are interpreted only while the user deliberately holds the command button.
- The intended follow position is a safe lateral or rear offset, not directly above the user's head.
- Conventional manual radio control remains available and takes priority.
- Voice assistant uses a phone as the network / AI gateway.
- Future obstacle awareness and navigation, only after safety and feasibility review.

## Functional requirements

| ID | Requirement | Verification |
|---|---|---|
| FR-01 | Wearable samples motion-sensor data. | Log timestamped sensor readings. |
| FR-02 | Gesture recognition is enabled only while the deliberate command button is held. | Feed identical gesture / walking data with button released and held; no commands may be emitted while released. |
| FR-03 | Ordinary walking arm swings do not generate flight commands. | Test representative simulated and later measured walking-motion traces in passive mode. |
| FR-04 | Passive following uses a separate person-localization method, not integrated wrist-IMU acceleration as absolute position. | Architecture review and localization tests. |
| FR-05 | Commands include explicit neutral / stop behavior. | Bench test and recorded command trace. |
| FR-06 | Communication or person-tracking loss leads to a pre-defined safe state. | Controlled bench / simulation tests; no propellers. |
| FR-07 | Pilot can override all companion commands. | Verify using the selected radio / flight controller. |
| FR-08 | Flight stabilization is performed by a dedicated flight controller. | Architecture review and configuration inspection. |
| FR-09 | Voice assistant cannot issue direct motor outputs. | Software boundary review. |

## Non-functional requirements
- Low latency and predictable behavior for control signals.
- Clear status indication for connection, battery, mode, and tracking confidence.
- Replaceable / serviceable wearable enclosure.
- Safe behavior on low battery, sensor faults, stale commands, or loss of person tracking.
- Components and total cost documented before purchases.
- Person tracking should minimize unnecessary collection or storage of camera / identity data.

## Open questions
- Which board and IMU are actually available in the school lab?
- What physical button placement is easiest to press intentionally without accidental activation?
- Which person-localization method is feasible, reliable, and privacy-conscious?
- Which flight-controller ecosystem is suitable for the eventual aircraft?
- What is the realistic aircraft mass and propulsion budget?
- What radio link, failsafe behavior, and legal operating conditions apply?
- Is a ring practical, or is a bracelet safer and easier to prototype?
- What measurable stand-off distance and speed limits can be validated safely?

## Out of scope for the first prototype
- Fully autonomous outdoor following.
- AI-controlled stabilization or direct motor control.
- Flight over people, roads, crowds, or public events.
- Payload delivery or dropping objects.
