# Test plan

**Status:** Planned tests only. Add results only after performing each test.

| Test ID | Test | Setup | Pass condition | Status |
|---|---|---|---|---|
| T-001 | IMU data sanity | Board on stable bench | Readings change plausibly with orientation; no unexplained dropouts | Not run |
| T-002 | Sensor noise baseline | Board stationary | Noise recorded over a defined sample duration | Not run |
| T-003 | Gesture repeatability | Wearable prototype | Each gesture has measured true / false detections | Not run |
| T-004 | Command timeout | Bench link, props removed | Receiver enters documented safe state after timeout | Not run |
| T-005 | Manual override | Flight controller / RC, props removed | Manual input overrides companion commands | Not run |
| T-006 | Low-battery behavior | Safe bench simulation | Warning / safe state occurs at defined threshold | Not run |
| T-007 | Simulation scenarios | Simulator | Defined scenarios complete without safety-critical failures | Not run |

## Test record template
For every test, record:
- Date and location
- Hardware / firmware versions
- Exact setup and procedure
- Expected result
- Actual observations and raw data
- Pass / fail / inconclusive
- Photos, logs, and relevant commit
- Follow-up action

Do not mark a test as passed without evidence.
