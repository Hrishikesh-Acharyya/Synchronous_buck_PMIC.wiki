# Tapeout: Silicluster v3

The supervisor was submitted to the **Silicluster v3** open shuttle on SkyWater **SKY130**. The submitted state is tagged [`silicluster-v3-submission`](https://github.com/Hrishikesh-Acharyya/Synchronous_buck_PMIC/tree/silicluster-v3-submission), and the work is on the `silicluster-v3` branch.

## What the shuttle asked for

- A digital slot of **180 µm × 115 µm**.
- A clock of **10 MHz** at most.
- The fit check is left to the designer: synthesis gives only cell area, so whether a block fits is decided by actually placing and routing it.

## What changed for the submission

| Change | Why |
|---|---|
| `CLK_HZ` 50 MHz → 10 MHz | the shuttle's clock limit. Every delay is derived from the clock, so timing in milliseconds is unchanged. |
| Minimum-time conversions round up | so the LM5106 minimum pulse still holds at the coarser clock |
| Soft-start step 16 → 64 cycles | restores the ramp length at the new clock |
| `TELEMETRY_EN` parameter | the reduced build drops SPI, the register map, the fault log and PWM statistics, so the protection core fits the slot |
| SDIO split into separate MOSI and MISO pins | a bidirectional pad is avoided; the host protocol is unchanged |

## Place and route: does it fit?

OpenROAD with `sky130_fd_sc_hd`, typical corner: placement, clock tree, setup and hold repair, global and detailed routing, then timing on extracted parasitics.

### Reduced build (`TELEMETRY_EN = 0`): fits

| Die (µm) | Utilisation | Result | Setup / hold slack at 10 MHz |
|---|---|---|---|
| 180 × 115 (the slot), 2 µm margin | 66 % | routed, 0 DRC violations | +97.0 / +0.35 ns |
| 180 × 115, 10 µm margin | 84 % | routed, 0 DRC violations | +97.0 / +0.32 ns |
| 180 × 90 (78 % of the slot) | 84 % | routed, 0 DRC violations | +97.0 / +0.34 ns |
| 180 × 80 | 96 % | global routing fails | – |

### Full build (`TELEMETRY_EN = 1`): does not fit the slot

| Die (µm) | Result |
|---|---|
| 180 × 115 | cells do not fit (163 % utilisation) |
| 180 × 288 (2.5× the slot) | smallest that routes, 0 DRC violations |
| 180 × 345 (3×) | routes comfortably |

Timing is no constraint at 10 MHz: the longest register-to-register path is about 2.8 ns in the reduced build and 5.6 ns in the full one.

![Reduced build routed in the 180 × 115 µm slot](https://raw.githubusercontent.com/Hrishikesh-Acharyya/Synchronous_buck_PMIC/silicluster-v3/pnr/results/images/reduced_180x115_border2um.png)

## What this is, and is not

This was a **fit check**, not a full sign-off. Silicluster integrates designs with its own flow, so pin positions, power grid and settings may differ. Not done here:

- GDS stream-out
- full DRC (Magic or KLayout) and LVS
- antenna checks
- timing across process corners
- gate-level simulation with back-annotated delays

Those are the next steps for a design going to silicon on its own. OpenLane 2 bundles all of them.

## Reproducing

The scripts are in `pnr/` on the `silicluster-v3` branch: `fetch_platform.sh`, `synth.sh`, `run_pnr.sh` and `summarize.py`. The `pnr/README.md` there has the exact commands. A reduced-build run takes about two minutes.
