# System architecture

**Status:** Preliminary concept, not a finalized design.

## Proposed subsystem boundaries

    [Wearable IMU + MCU]
             |
             | gesture / intent messages
             v
       [Command link] ------> [Flight controller] <------ [Manual RC receiver]
                                      |
                                      v
                               [ESCs + motors]

    [Phone microphone / UI]
             |
             v
    [Phone assistant gateway] ----> [high-level status / non-flight-critical commands]

The flight controller is the only subsystem responsible for real-time stabilization and motor mixing. The wearable sends high-level intent, not raw motor commands. The phone / AI assistant is optional and must not sit in the flight-control safety loop.

## Proposed development order
1. Validate IMU readings on a bench.
2. Collect labeled gesture samples.
3. Implement simple threshold / state-machine recognition before considering machine learning.
4. Send commands over a wired or short-range bench link.
5. Define message freshness, sequence numbers, acknowledgements, and timeout behavior.
6. Simulate flight-control integration.
7. Evaluate compatible off-the-shelf flight-control hardware and manual radio control.
8. Add perception / following research only after safe manual operation is established.

## Decisions not yet made
No MCU, IMU, radio protocol, flight controller, ESC, motor, propeller, or battery has been selected. Record the reasoning and test evidence in docs/decisions/ before locking choices.
