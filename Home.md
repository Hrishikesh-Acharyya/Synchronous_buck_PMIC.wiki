# Synchronous Buck PMIC

A **5 V / 5 A discrete synchronous buck converter** (10.8–22 V in, 450 kHz) with an analog voltage loop, and a **digital protection supervisor** written in SystemVerilog, verified with bound SVA checkers and submitted to the Silicluster v3 SKY130 shuttle.

> **Status: work in progress.** The analog design is simulated in LTspice. Every supervisor block has RTL, 14 of 16 modules have unit testbenches, and the integration testbench passes. Nothing has run on hardware yet. See [Known issues and roadmap](Known-Issues-and-Roadmap).

## The project in one picture

```mermaid
flowchart LR
    VIN[10.8–22 V in] --> PS[Power stage<br/>HS/LS MOSFETs, L, C]
    PS --> VOUT[5 V / 5 A out]
    VOUT --> EA[Type III compensator<br/>analog]
    EA --> PWM[PWM comparator<br/>analog]
    PWM -- Osc_in --> SUP
    PS -- CP_trig, OTP, UVLO --> SUP[Digital supervisor<br/>SystemVerilog]
    SUP -- PWM_out, En --> DRV[LM5106 gate driver]
    DRV --> PS
    SUP <-- SPI --> HOST[Host MCU]
    SUP -- latch_out --> LATCH[Shared protection latch]
    LATCH -- latch_stat --> SUP
```

The fast inner loop stays analog. Sequencing, fault decisions and retries move into logic. The supervisor sits between the analog PWM and the gate driver, so it can mask or stop every pulse.

## Where to start

| If you want to… | Read |
|---|---|
| Run the tests on your machine | [Getting started](Getting-Started) |
| Understand the system | [Architecture](Architecture) |
| Understand the state machine | [Supervisor state machine](Supervisor-State-Machine) |
| Look up a block | [RTL modules](RTL-Modules) |
| Talk to the chip over SPI | [Register map and SPI](Register-Map-and-SPI) |
| See how it is verified | [Verification methodology](Verification-Methodology) |
| Write a new testbench | [Writing a testbench](Writing-a-Testbench) |
| Find a make target | [Build flow and commands](Build-Flow-and-Commands) |
| Read about the tapeout | [Tapeout: Silicluster v3](Tapeout-Silicluster-v3) |
| Know why it is built this way | [Design decisions](Design-Decisions) |

## Numbers at a glance

| | |
|---|---|
| Output | 5 V @ 5 A (25 W) |
| Input | 10.8–22 V |
| Switching frequency | 450 kHz |
| Control | voltage mode, analog Type III compensator, valley current sensing |
| Gate driver | TI LM5106 |
| Supervisor clock | 50 MHz on `main`; 10 MHz in the Silicluster build |
| Supervisor RTL | 17 modules and a package, SystemVerilog, with a commented Verilog-2005 copy |
| Verification | 15 self-checking testbenches with bound SVA checkers, run on the source and on the converted Verilog in CI |
| Silicon | place and route fits the 180 × 115 µm Silicluster slot (SKY130, reduced build) |

## Repository

Code, schematics and simulations live in the [repository](https://github.com/Hrishikesh-Acharyya/Synchronous_buck_PMIC). This wiki explains them. Reference material that has to match a specific code version (the command list, the README) stays in the repository.
