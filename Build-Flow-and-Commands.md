# Build flow and commands

All commands run from `sim/`. `make help` lists every target, and [`COMMANDS.md`](https://github.com/Hrishikesh-Acharyya/Synchronous_buck_PMIC/blob/main/COMMANDS.md) has every one with examples. This page explains how the pieces fit.

## The flow

```mermaid
flowchart LR
    SV[rtl-systemverilog/] -- make convert --> FULL[Build/pmic_full.v]
    SV -- make split --> RAW[Build/split_raw/]
    RAW -- make verilog<br/>keeps comments --> V[rtl-verilog/]
    V -- make verilog_check --> OK{code-identical?}
    SV -- make tb_* --> TB[testbenches]
    FULL -- make equiv_* --> TB
    V -- make equiv SPLIT=1 --> TB
    FULL -- make syn --> SYN[yosys]
```

- **`rtl-systemverilog/` is the source of truth.** Edit only there.
- **`Build/pmic_full.v`** is the whole design converted to Verilog-2005 by sv2v in one file. Equivalence runs and synthesis use it.
- **`rtl-verilog/`** is a per-module Verilog-2005 copy with the comments carried over. `make verilog` regenerates it. It changes only numbers and strings automatically, and refuses structural changes, which you then merge by hand. `make verilog_check` proves the copy is code-identical to fresh sv2v output.

After any RTL change:

```bash
make -B convert
make verilog          # or hand-merge what it refuses, then:
make verilog_check
```

## Everyday targets

| Target | What it does |
|---|---|
| `make lint` / `lint_all` | strict lint, full build / both builds |
| `make tb_<m>` | one module testbench on the source |
| `make equiv_<m>` | the same testbench on the converted Verilog |
| `make -j8 tb_all` | every testbench on the source, then a table |
| `make -j8 equiv_all` | source and converted, one parallel run (what CI runs) |
| `make tb_top` | the integration testbench |
| `make report` | reprint the last result tables |
| `make ci` | lint, script check, conversion, Verilog sync, full regression |
| `make ci_notel` | the same for the SPI-less build |
| `make syn` / `syn_area` | Yosys cell counts / SKY130 area |
| `make doctor` | which tools are installed, and where |

## Options

| Option | Effect |
|---|---|
| `QUIET=1` | one status line per testbench |
| `STRICT=1` | a cover that never fired fails the run (CI uses this) |
| `NOFAIL=1` | single runs always exit 0; the suite table decides |
| `WAVES=1` | dump a VCD |
| `SPLIT=1` | run the equivalence flows on `rtl-verilog/` instead of `Build/pmic_full.v` |
| `RAW=1` | stream the simulator output unfiltered |
| `FAIL_SHOW=n` | repeated failure lines shown before folding (default 5) |
| `THIN=n` | covers hit fewer times are marked thin (default 10) |
| `COLOR=0` | plain text |
| `TBBUILD=` | where builds go (default `~/build/sync_buck`, outside the repo) |

## CI

Three GitHub Actions workflows:

| Workflow | When | Runs |
|---|---|---|
| **RTL** (`rtl.yml`) | every push and pull request | lint of both builds, script check, conversion, `verilog_check`, every testbench on source and converted Verilog with `STRICT=1`, and `ci_notel` |
| **Full regression** (`full.yml`) | weekly, or by hand | `make ci`, the integration testbench in all three flows for both builds (including Icarus), and the bundles |
| **Synthesis trend** (`synth.yml`) | every pull request | Yosys cell counts of the branch against its base |

To check before pushing, run `make -j8 ci` locally: it does what the RTL workflow does.
