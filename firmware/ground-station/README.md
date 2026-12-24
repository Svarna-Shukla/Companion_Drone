# Ground station / phone gateway

The phone is intended to handle voice input, user interface, and optional cloud-AI requests. It must not be responsible for flight stabilization or direct motor control.

Initial work:
- Define a small, explicit command schema.
- Separate informational assistant features from flight-control commands.
- Require deliberate user confirmation for any high-level action.
- Log connection state and command timestamps.
