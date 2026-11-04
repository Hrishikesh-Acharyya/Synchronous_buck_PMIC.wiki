# Architecture

## Split between analog and digital

| Stays analog | Moves into the digital supervisor |
|---|---|
| Error amplifier and Type III compensator | Soft start (the on-time ramp) |
| Ramp and PWM comparator | Per-cycle maximum on-time and the soft-start ceiling |
| Current-sense comparator (`CP_trig`) | Overcurrent decision over a rolling window of cycles |
| OTP, UVLO and OVP comparators | Hiccup retry, its timing and the strike limit |
| The shared protection latch | Sequencing, fault priority, power-good, fault log, telemetry |

The analog comparators stay because they are the fast path. The supervisor reads their outputs as trigger flags and owns every decision that needs memory, timing or priority.

## Signal flow

```mermaid
flowchart TB
    subgraph Analog
        EA[Error amp + Type III] --> CMP[PWM comparator]
        CS[Valley current comparator]
        PROT[OTP / UVLO comparators]
        OVP[OVP comparator] --> L[Shared latch]
    end
    subgraph Supervisor
        SYNC[Synchronisers and debounce]
        FA[fault_arbiter<br/>rolling windows]
        FSM[supervisor FSM]
        SS[soft_start]
        PM[pwm_mask]
        HT[hiccup_timer]
        SC[strike_counter]
        TEL[SPI, reg_file, fault log]
    end
    CMP -- Osc_in --> SYNC
    CS -- CP_trig --> SYNC
    PROT -- OTP_trig, UVLO_trig --> SYNC
    L -- latch_stat --> SYNC
    SYNC --> FA --> FSM
    SYNC --> FSM
    FSM --> SS --> PM
    FSM --> HT --> FSM
    FSM --> SC -- latch_out --> L
    PM -- PWM_out --> DRV[LM5106]
    FSM -- En --> DRV
    FSM --> TEL
```

1. **Every asynchronous pin** passes a two-flop synchroniser (`input_sync`). The slow fault flags (OTP, UVLO, the latch read-back, the enable switch) are also debounced (`input_debounce`): 1 ms to assert, 200 µs to release.
2. **The analog PWM** (`Osc_in`) passes through `pwm_mask`. It forwards each pulse but cuts it at the on-time ceiling: the soft-start ramp, then `MAX_ON` in regulation. It never lengthens a pulse, so the analog loop stays in control below the ceiling.
3. **Overcurrent** is judged by `fault_arbiter`. It samples `CP_trig` once per switching cycle at the inductor-current valley, and counts faulted cycles over the last 16 (S_RUN) or 32 (S_SS) cycles.
4. **The state machine** (`supervisor`) combines all of this into four states. See [Supervisor state machine](Supervisor-State-Machine).
5. **Retries** are timed by `hiccup_timer`. The cool-down doubles per strike. `strike_counter` trips the shared latch once the strike limit is reached, and clears the count after a long clean run.
6. **Telemetry**: `spi_slave` and `reg_file` give a host a register map with status, a fault log, statistics and key-locked thresholds. See [Register map and SPI](Register-Map-and-SPI).

## The shared protection latch

One latch, two trip sources, one observer:

- **The analog OVP comparator trips it directly.** This is the fast path, independent of the supervisor.
- **The supervisor can trip it** through `latch_out`, when the same fault keeps returning after every retry.
- **The supervisor reads it back** through `latch_stat`, so it knows when the latch has been cleared (by the reset button) and can restart.

There is no OVP input to the supervisor. An overvoltage trip shows up as `latch_stat` going high without the supervisor's own `latch_out`.

## Pins

| Direction | Pins |
|---|---|
| Clock, reset | `clk`, `rst_n_pin` |
| From the analog side | `Osc_in`, `CP_trig`, `OTP_trig`, `UVLO_trig`, `PGOOD_comp`, `latch_stat`, `en_from_switch` |
| SPI | `SCK`, `CS_n`, `MOSI` in, `MISO` out |
| To the power stage | `PWM_out`, `En`, `latch_out`, `switch_supply` |
| Status | `PGOOD`, `Green_LED`, `pgood_LED`, `Red_LED1`–`Red_LED3` |

## Two builds

`pmic_top` has a `TELEMETRY_EN` parameter:

| Build | Contents | Use |
|---|---|---|
| `TELEMETRY_EN = 1` | everything, including SPI, registers, fault log and PWM statistics | the full supervisor |
| `TELEMETRY_EN = 0` | protection and sequencing only; thresholds fixed at their defaults | the small build that fits the Silicluster slot |

## Timing constants

All timing comes from two constants in `pmic_types_pkg.sv`, the supervisor clock and the switching frequency. Every other delay is derived from them at elaboration time, so changing the clock is a single edit.

| Constant | Default |
|---|---|
| `CLK_HZ` | 50 MHz on `main` (10 MHz in the Silicluster build) |
| `CONVERTOR_HZ` | 450 kHz |
| Debounce | 1 ms assert, 200 µs release |
| Overcurrent windows | 12 of 16 cycles (S_RUN), 28 of 32 (S_SS) |
| Hiccup base | 5 ms, doubling per strike |
| Strike limit | 3 |
| Clean run that clears strikes | 1 s |
| Power-good delay | 9 ms |
| Maximum duty | 75 % |
