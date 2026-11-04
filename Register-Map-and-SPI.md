# Register map and SPI

Only in the full build (`TELEMETRY_EN = 1`). The source of truth is `rtl-systemverilog/telemetry/spi_slave.sv` and `reg_file.sv`. If this page and the RTL ever disagree, the RTL wins.

## SPI protocol

- **Mode 0** (CPOL = 0, CPHA = 0), MSB first, 4-wire: `SCK`, `CS_n`, `MOSI`, `MISO`.
- **Half duplex.** The slave never sends while it receives.
- SCK, CS and MOSI are sampled and filtered in the supervisor's clock domain, so SCK must be well below the supervisor clock. All three lines use the same filter, so their relative timing is preserved.
- **Command byte:** bit 7 = read (1) or write (0), bits 6:0 = start address.
- **Burst access:** the address auto-increments after each data byte. A burst read wraps from `0x7F` to `0x00`.

| Frame | Bytes |
|---|---|
| Write | `[cmd] [data …] [CRC]` |
| Read | `[cmd] [turnaround] [data …]` |

- **Writes are protected by CRC-8.** Polynomial `0x07`, initial value `0x00`, computed over every bit after CS falls, the command byte included. A write commits only if the frame has a valid length and the CRC checks. Otherwise nothing is written and the bus-error counter advances.
- **The turnaround byte** on reads exists because MCU SPI peripherals clock whole bytes and cannot produce a single extra clock.
- **Robustness:** CS rising mid-frame aborts the transaction, an SCK silence of 2 ms with CS low aborts it too, and an illegal internal state recovers on its own.

## Address map

| Range | Group | Access |
|---|---|---|
| `0x00–0x0F` | Identity | read; `SCRATCH` read/write |
| `0x10–0x3F` | Telemetry | read only |
| `0x40–0x4F` | Control | write with a key |
| `0x50–0x6F` | Thresholds | write only after unlocking |

### Identity

| Addr | Name | Value / meaning |
|---|---|---|
| `0x00` | `PMIC_ID` | `0xB5`, so the host knows it is talking to this device |
| `0x01` | `VERSION` | register-map version `{major, minor}`, currently `0x01` |
| `0x02` | `CAPABILITY` | which optional blocks are built in: [0] pwm_stats, [2] writable thresholds, [3] fault record, [4] timestamp, [5] bus-error counter |
| `0x03` | `SCRATCH` | read/write byte with no effect, for a bus loop-back test |

### Telemetry

| Addr | Name | Content |
|---|---|---|
| `0x10` | `STATUS` | [7] last write rejected, [6] disable armed, [5] SPI enable, [4] switch enable, [3] latch, [2] power-good, [1:0] state (`00` OFF, `01` SS, `10` RUN, `11` HICCUP) |
| `0x11` | `FAULT_FLAGS` | [2] overcurrent, [1] OTP, [0] UVLO (live) |
| `0x12` | `STRIKE_LEVEL` | present strike count |
| `0x13` | `DUTY_COUNT` | last on-time, in clocks |
| `0x14` | `PREV_PERIOD` | last switching period, in clocks |
| `0x15` / `0x16` | `FCOUNT_RUN` / `FCOUNT_SS` | faulted cycles in each overcurrent window |
| `0x18–0x1A` | `TIME` | 24-bit millisecond timestamp, snapshotted on the first byte of a read, so a burst read is coherent across a carry |
| `0x1B–0x1C` | `BUS_ERR` | 16-bit count of rejected transactions |
| `0x1D` | `FAULT_CAUSE` | causes of the current fault episode: [4] OVP, [3] latch, [2] OTP, [1] UVLO, [0] overcurrent |
| `0x1E–0x20` | `FTIME` | timestamp of the start of that episode |

**Read the fault record as one burst** from `0x1D` to `0x20`. It clears only when the read leaves `0x20`, so a partial read cannot destroy a record the host has not fully received.

### Control

| Addr | Name | Use |
|---|---|---|
| `0x40` | `DISABLE_KEY` | write `0xD1` to arm a host disable |
| `0x41` | `CONTROL` | write to change the SPI enable; reads back [3] watchdog restored, [2] enable pending, [1] disable armed, [0] SPI enable (live) |
| `0x4F` | `WRITE_KEY` | write `0xA7` to unlock the threshold bank |

The keys sit next to what they unlock, so the key and the write go in one burst under one CRC. An armed key expires if nothing follows it. If the host goes silent for 5 s after disabling the converter, a watchdog gives the enable back, so an unattended board recovers.

### Thresholds (unlock with `WRITE_KEY` first)

| Addr | Name | Default | Notes |
|---|---|---|---|
| `0x50` | `TRIP_RUN` | 12 | faulted cycles of 16 that trip in S_RUN |
| `0x51` | `TRIP_SS` | 28 | faulted cycles of 32 that trip in S_SS |
| `0x52` | `MAX_STRIKES` | 3 | hiccups before the latch trips |
| `0x53` | `MAX_ON` | 75 % duty in clocks | on-time ceiling |
| `0x54–0x56` | `HICCUP_BASE` | 5 ms in clocks | written only in S_OFF |
| `0x57` | `CYCLES_PER_STEP` | 16 | soft-start ramp rate; written only in S_OFF |
| `0x58–0x5A` | `CLEAN_RUN` | 1 s in cycles | clean run that clears the strikes; written only in S_OFF |

Written values are clamped to legal ranges (for example a trip count of at least 1). A refused write (locked, or out of state) sets `STATUS[7]`.
