# Wearable firmware

First target: read an IMU and stream timestamped sensor data over USB serial.

Planned steps:
1. Confirm the exact development board and IMU.
2. Record board pinout and sensor bus (I2C / SPI).
3. Capture stationary baseline data.
4. Capture labeled movements.
5. Implement a small deterministic gesture state machine.
6. Add debounce, neutral state, and command timeout.

No board or sensor is selected yet. Firmware will be added after the actual lab inventory is confirmed.
