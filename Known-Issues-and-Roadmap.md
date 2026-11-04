# Known issues and roadmap

## Status

| Area | State |
|---|---|
| Analog design and LTspice models | done, simulated |
| Component selection (MOSFET pipeline, capacitors) | done |
| Supervisor RTL | every block written |
| Unit testbenches | 14 of 16 modules |
| Integration testbench | passing, full and SPI-less builds |
| Silicluster v3 submission | submitted (reduced build fits the slot) |
| PCB | in progress (Altium) |
| Hardware bring-up | not started |

## Known issues

| Issue | Impact | Status |
|---|---|---|
| The fault log's LATCH bit is never set in the full design | none in practice: the latch and the log clear only on the same reset, and a latch trip shows through `STATUS[3]` and `Red_LED1` | accepted |
| No minimum pulse width in `S_RUN` | a very short pulse from the analog modulator is passed through | open |
| The Silicluster submission predates the `fault_arbiter` trip-gate fix | the fault log could record a phantom overcurrent; protection itself is unaffected | fixed on `main` |

## Fixed (kept as regression tests)

- `soft_start`: lowering `MAX_ON` during soft start, and the limit = floor case.
- `strike_counter`: lowering `MAX_STRIKES` below the present count.
- `fault_arbiter`: the soft-start trip standing high through `S_RUN`.
- `spi_slave` / `reg_file`: the read data phase drive, the write-address increment, and the fault-log clear condition.

## Roadmap

1. **Unit testbenches for `spi_slave` and `reg_file`**, the two most complex blocks. They need protocol-level stimulus and a scoreboard.
2. **Closed-loop co-simulation:** the supervisor RTL (Verilator) inside an ngspice model of the power stage, to check blanking, response time and loop interaction against real waveforms.
3. **Board-level checks:** level translation between the logic and the 5 V comparators and driver, and the effect on the analog loop of re-timing the PWM through the supervisor's clock.
4. **FPGA bring-up** (PYNQ / Quartus projects in the repository), then hardware-in-the-loop with the power board.
5. **Full sign-off** of a silicon version: DRC, LVS, multi-corner timing and gate-level simulation.
