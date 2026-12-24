# Project requirements

**Status:** Draft — requirements to be validated through research and testing.

## User-facing goals
- Wearable form factor (ring or bracelet) with motion sensing.
- Deliberate gestures for a small set of commands.
- Drone follows at a lateral or rear offset, never directly above the wearer.
- Conventional manual radio control remains available.
- Voice assistant uses a phone as the network / AI gateway.
- Future obstacle awareness and navigation, only after safety and feasibility review.

## Functional requirements

| ID | Requirement | Verification |
|---|---|---|
| FR-01 | Wearable samples motion-sensor data. | Log timestamped sensor readings. |
| FR-02 | Gesture classifier distinguishes a small, documented gesture set. | Confusion matrix over repeated trials. |
| FR-03 | Commands include explicit neutral / stop behavior. | Bench test and recorded command trace. |
| FR-04 | Communication loss leads to a pre-defined safe state. | Controlled bench test; no propellers. |
| FR-05 | Pilot can override all companion commands. | Verify using the selected radio / flight controller. |
| FR-06 | Flight stabilization is performed by a dedicated flight controller. | Architecture review and configuration inspection. |
| FR-07 | Voice assistant cannot issue direct motor outputs. | Software boundary review. |

## Non-functional requirements
- Low latency and predictable behavior for control signals.
- Clear status indication for connection, battery, and mode.
- Replaceable / serviceable wearable enclosure.
- Safe behavior on low battery, sensor faults, or stale commands.
- Components and total cost documented before purchases.

## Open questions
- Which board and IMU are actually available in the school lab?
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
