# balancing-cart
# ME360 Vehicle Motion Controller (V5.2)

An Arduino sketch that drives a wheeled vehicle 10 feet forward, pauses, and returns to its starting point using encoder feedback and smooth, acceleration-limited velocity ramps to avoid tipping. It then reports cycle time, position errors, and a pass/fail result.

## Features

- **Automatic start** about 1 second after reset (send `s` over serial to abort)
- **Tip-safe motion planning:** acceleration is capped at 60% of the computed tipping acceleration, and braking is capped at a fixed 8 in/s²
- **Smooth velocity profiles** using cubic smoothstep ramps with both acceleration and jerk limits
- **Automatic peak-speed planning** via binary search, so the ramp-up and braking always fit within the available distance
- **Closed-loop speed control** combining feedforward and proportional correction, with PWM slew-rate limiting
- **Built-in safety faults** for stalls, timeouts, timing errors, and unsafe endpoint speeds
- **Serial Plotter-friendly output** during motion and a full summary report at completion

## Hardware

| Component | Details |
|---|---|
| Microcontroller | Arduino with external interrupt on pin 2 |
| Motor driver | H-bridge on pins `IN1` = 9, `IN2` = 10 (PWM) |
| Encoder | Quadrature encoder on pins `ENC_A` = 2, `ENC_B` = 3 |
| Wheel diameter | 4 in |
| Encoder resolution | 244.4 counts per revolution |

## How It Works

1. **Planning:** `beginLeg()` finds the highest peak velocity that fits an acceleration ramp and a braking ramp within the leg distance.
2. **Motion phases:** each leg runs through four phases:
   - `RAMP_UP`: smooth acceleration to peak velocity
   - `CRUISE`: constant speed until the remaining distance equals the braking distance
   - `RAMP_DOWN`: smooth deceleration to the approach speed
   - `APPROACH`: slow creep to the endpoint
3. **Control:** every 50 ms, the encoder is read and speed is estimated (low-pass filtered). The PWM command is feedforward (`Kff` × target RPM) plus proportional correction (`Kp` × error), slew-limited to 200 PWM units/s.
4. **Endpoint:** the drive fades out (`END_RAMP`) at `STOP_OFFSET` before the target, then waits for the encoder to go quiet (`SETTLING`).
5. **Return:** after the outbound leg, the vehicle reverses and repeats the process back to the start.

### State Machine

`WAITING` → `MOVING` → `END_RAMP` → `SETTLING` → (reverse, repeat) → `FINISHED`

Any fault transitions to `FAULT`.

## Configuration

Key tunable constants at the top of the sketch:

| Constant | Default | Description |
|---|---|---|
| `DISTANCE_FT` | 10.0 | Travel distance (ft) |
| `SAFETY_FACTOR` | 0.60 | Fraction of tipping acceleration used as the acceleration limit |
| `FORWARD_BRAKE` / `RETURN_BRAKE` | 8.0 | Braking deceleration (in/s²) |
| `MAX_JERK` | 30.0 | Jerk limit (in/s³) |
| `MAX_RPM` | 240.0 | Maximum wheel speed |
| `MIN_APPROACH_RPM` | 40.0 | Slow approach speed near the endpoint |
| `POSITION_TOL` | 0.5 | Pass/fail position tolerance (in) |
| `STOP_OFFSET` | 1.25 | Early-stop compensation for coasting (in) |
| `PWM_SLEW` | 200.0 | Maximum PWM change rate (units/s) |
| `Kp` / `Kff` | 1.0 / 0.93 | Proportional and feedforward gains |
| `TIPPING_ALPHA` | 917.0 | Tipping angular acceleration (deg/s²) |

## Usage

1. Wire the motor driver and encoder to the pins listed above.
2. Open the sketch in the Arduino IDE and upload it.
3. Open the Serial Monitor or Serial Plotter at **115200 baud**.
4. The run starts automatically 1 second after reset. Send `s` to abort at any time.

## Serial Output

**During motion** (tab-separated, compatible with the Serial Plotter):

```
Target_RPM  Actual_RPM  PWM  Position_in  Actual_Accel
```

**At completion:**

- Cycle time
- Target, outbound, and final distances
- Outbound and return errors
- Final encoder count
- Peak estimated absolute acceleration
- Position tolerance result (`PASS` / `FAIL`)

## Safety Faults

| Fault | Trigger |
|---|---|
| `INVALID SETTINGS` | Configuration constants fail validation at startup |
| `ENDPOINT SPEED FAULT` | Vehicle reaches the endpoint while still moving too fast |
| `STALL: no encoder movement` | No encoder movement for 1 s despite significant PWM |
| `TIMEOUT` | A leg takes longer than 30 s |
| `CONTROL TIMING FAULT` | A loop iteration takes longer than 0.25 s |
| `TEST ABORTED` | Manual abort via serial (`s`) |

## Notes

- The end-of-travel PWM fade is not a guaranteed physical jerk limit.
- Settings such as `STOP_OFFSET`, `Kff`, and `Kp` may need retuning for different vehicles or surfaces.

## Course

Developed for ME360.
