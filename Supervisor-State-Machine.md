# Supervisor state machine

`rtl-systemverilog/supervisor.sv` decides when the power stage may switch.

```mermaid
stateDiagram-v2
    [*] --> S_OFF : reset
    S_OFF --> S_SS : enabled and no fault
    S_SS --> S_RUN : SS_done
    S_SS --> S_HICCUP : window_trip_SS
    S_RUN --> S_HICCUP : window_trip
    S_HICCUP --> S_SS : hiccup_done
    S_SS --> S_OFF : hard fault or disable
    S_RUN --> S_OFF : hard fault or disable
    S_HICCUP --> S_OFF : hard fault or disable
```

| State | Gate drive | Leaves when |
|---|---|---|
| `S_OFF` | off | enabled by both the switch and the host, and no fault → `S_SS` |
| `S_SS` | on, ramping | overcurrent window → `S_HICCUP`; ramp complete → `S_RUN` |
| `S_RUN` | on, regulating | overcurrent window → `S_HICCUP` |
| `S_HICCUP` | off | cool-down over → `S_SS` |

A **hard fault** is any of: over-temperature, undervoltage, the latch read back high, the strike counter tripping the latch, or losing either enable. A hard fault forces `S_OFF` from every state.

## Priorities

Inside each state the conditions are tested in a fixed order:

1. **Hard faults first.** No sequencing condition can outrank a shutdown.
2. **Then the overcurrent window.** In `S_SS`, `window_trip_SS` beats `SS_done`, so a ramp that is both finished and faulted goes to hiccup.
3. **Then the state's own exit** (`SS_done`, `hiccup_done`).
4. Otherwise the state holds.

An illegal state encoding turns the converter off.

## Rules worth knowing

- **A retry always re-ramps.** `S_HICCUP` never returns straight to `S_RUN`. Re-enabling at full duty into an unresolved fault is how hiccup mode turns into a destructive oscillation.
- **`En` is gated combinationally.** The LM5106 enable is `g_en & en_from_state & ~OTP & ~UVLO & ~latch_state & ~latch_assert`. A fault pulls the gate drive low on the same clock, not one clock later when the state register catches up.
- **`latch_assert` also blocks start-up.** A converter latched by the strike counter cannot restart before the latch read-back confirms it.
- **Each state looks only at its own trip.** `S_RUN` ignores `window_trip_SS`, and `S_SS` ignores `window_trip`.

## Same-edge behaviour

The state register and the fault counters update on the same clock edge. So a soft-start fault sample that lands on the very edge where `SS_done` moves the FSM to `S_RUN` is not seen in `S_SS`. The FSM is already in `S_RUN` when the count reaches the threshold:

| | before edge N | after edge N |
|---|---|---|
| state | S_SS | S_RUN |
| soft-start count | trip − 1 | trip |
| `window_trip_SS` | 0 → the FSM picks S_RUN | (would be 1) |

This is ordinary synchronous behaviour, and the fault is not lost: the run window starts from zero and trips at its own threshold if the overcurrent continues. What was wrong was that `fault_arbiter` kept that late soft-start trip high for the whole run, and `fault_cause` logged a phantom overcurrent. Each trip is now gated by its own state. The `fault_arbiter` testbench found the bug and is now its regression test. See [Known issues and roadmap](Known-Issues-and-Roadmap).

## Outputs

| Output | Meaning |
|---|---|
| `en` | LM5106 enable |
| `ss_active`, `run_active`, `hiccup_active` | one-hot state decode for the blocks that act in one state only |
| `state_out` | the present state, for telemetry (`STATUS[1:0]`) |
