# System architecture

**Status:** Preliminary concept. This revision captures the intended two-mode wearable interaction; sensing and aircraft hardware remain unselected.

## Key design decision: separate following from gesture commands

The wearable has two distinct roles, and they must not be confused:

1. **Passive follow mode (default):** ordinary arm movement is ignored as a flight command. The drone estimates the wearer's position using a dedicated person-tracking / localization system and maintains a conservative, defined stand-off position. The wearable may provide an identity / presence beacon or mode status, but its arm swing must not steer the aircraft.
2. **Intentional gesture mode (button-gated):** the user deliberately presses and holds a physical button, performs a recognized wrist / arm gesture, and the wearable sends that explicit command. Releasing the button exits gesture mode. Gestures outside the button-gated window are ignored.

This avoids interpreting normal walking arm swings as navigation instructions.

## Important sensing distinction

An IMU on the wrist measures angular velocity and acceleration. It can estimate short-term orientation, but it cannot reliably provide the arm's absolute position in space over time: integrating acceleration drifts. Therefore:
- Use the wrist IMU primarily for deliberate gesture recognition.
- Do not treat raw wrist IMU data as a stable world-position tracker.
- Investigate a separate person-localization method for following (for example, camera-based person tracking or a suitable ranging / beacon system). Evaluate privacy, reliability, lighting, occlusion, latency, and safe failure behavior before choosing one.
- Do not assume the drone can safely infer a person's position from arm swinging.

## Proposed subsystem boundaries

    [Wearable button + IMU + MCU]
          |                         |
          | passive presence         | button held + recognized gesture
          | / identity beacon        | explicit high-level intent
          v                         v
    [Person localization]       [Command link]
          |                         |
          +------------+------------+
                       v
              [Safety / command supervisor]
                       |
              [Flight controller] <------ [Manual RC receiver]
                       |
                       v
                 [ESCs + motors]

    [Phone microphone / UI]
              |
              v
    [Phone assistant gateway] ----> [informational / non-flight-critical features]

The flight controller is the only subsystem responsible for real-time stabilization and motor mixing. The wearable sends high-level intent, not raw motor commands. The phone / AI assistant must not sit in the flight-control safety loop. A dedicated command supervisor must enforce command validity, limits, timeouts, and manual override.

## Mode behavior

| Mode | Input | Expected behavior |
|---|---|---|
| Passive follow | No gesture button pressed | Follow the wearer using the separate person-localization system; ignore normal wrist motion |
| Gesture capture | Button deliberately held | Recognize only the approved gesture vocabulary during the button hold |
| Button released | Button released at any time | End gesture capture and return to passive-follow behavior |
| Manual override | Pilot takes manual control | Manual pilot input has priority over wearable and assistant commands |
| Link / tracking lost | Stale commands or unreliable wearer position | Enter a pre-defined conservative safe state; do not guess the user's location |

Gesture recognition should include a short debounce / arming window and a clear neutral state to avoid accidental activation. The exact gesture set and behavior are not finalized.

## Relative position and flight envelope

The user initially described a drone slightly above the wearer. **Do not design the aircraft to hover directly over the user's head.** A future follow target should be a conservative lateral or rear offset, with altitude and distance limits chosen only after a safety review and controlled testing. If localization confidence falls, the aircraft must not chase a stale or guessed target.

## Proposed development order

1. Build a laptop-only gesture simulator with a button-gated capture state.
2. Validate the state machine against simulated ordinary walking / arm-swing data, confirming that no commands fire while the button is released.
3. Research person-localization options independently of the wrist IMU.
4. Validate wearable IMU readings on a bench once hardware is available.
5. Collect labeled gesture samples and measure false-positive / false-negative rates.
6. Define message freshness, sequence numbers, acknowledgements, and timeout behavior.
7. Simulate flight-control integration and loss-of-tracking scenarios.
8. Evaluate compatible flight-controller hardware and manual radio control.
9. Consider real-world following only after safe manual operation, failsafes, and localization have been validated.

## Decisions not yet made

No MCU, IMU, button, radio protocol, person-localization system, flight controller, ESC, motor, propeller, or battery has been selected. Record the reasoning and evidence in docs/decisions/ before locking choices.
