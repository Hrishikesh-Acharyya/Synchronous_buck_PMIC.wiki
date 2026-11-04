# Writing a testbench

How to add a unit testbench and checker for a module. The approach behind it is in [Verification methodology](Verification-Methodology).

## 1. Scaffold the files

```bash
cd sim
make new_sva M=protect/fault_arbiter
make new_tb  M=protect/fault_arbiter
```

- `new_sva` creates `sva/<group>/<m>_sva.sv` with the DUT's parameters and ports filled in from its RTL header, and prints the `bind` line to add to `sva/bind_sva.sv`.
- `new_tb` creates `tb/<group>/<m>_tb.sv` from `tb/template_tb.sv`, and prints the line to add to `TESTBENCHES` in `sim/Makefile`.
- A module with no group folder (like `supervisor.sv`) goes under `top/`. The Makefile only picks up checkers one folder down (`sva/*/*.sv`).

## 2. Register it

1. Add the `bind` line to `sva/bind_sva.sv`.
2. Add `<group>/<m>` to `TESTBENCHES` in `sim/Makefile`.
3. `make tb_<m>` now exists, along with `equiv_<m>`, `wave_<m>`, `view_<m>` and `cov_<m>`.

## 3. Checker layout

One *PAC group* (Property, Assertion, Cover) per claim or family of claims, each with a Purpose block that says:

- which claims it covers and their I/E/M tags;
- every way the signal can move, for "how it moves" properties;
- why each cover exists.

Failures call `sva_pkg::note_failure()` with a message naming the property and the values involved.

## 4. Testbench layout (from the template)

- **Two DUT instances:** one with parameters overridden small, one at package values.
- **A clocking block** for drives, so every input changes `DRIVE_OFFSET_NS` after the edge and never races the DUT.
- **`check()`** only for M claims, compared with `===` so an X fails.
- **A watchdog** derived from the clock period, so a hung testbench reports instead of hanging.
- **`finish_run()`** prints the verdict and then a machine-readable line, which the run script reads. Keep that line as it is; the banner above it can be worded however you like:
  ```
  tally: checks_run=… checks_failed=… sva_failures=… exit=…
  ```

## 5. Run and iterate

```bash
make tb_<m>          # build and run on the SystemVerilog source
make equiv_<m>       # the same testbench on the sv2v output
make cov_<m>         # the cover table of the last run, conditions in full
make wave_<m>        # with a VCD, opened in GTKWave
```

Done means: zero assertion failures, zero check failures, every cover hit, and the same result in both flows.

## Common pitfalls

| Symptom | Cause | Fix |
|---|---|---|
| A clocking-block output is reported as `UNUSEDSIGNAL` | Verilator does not count a clocking-block drive as a use | wrap only the clocking block in `/* verilator lint_off UNUSEDSIGNAL */ … lint_on` |
| `BADVLTPRAGMA` on a comment | a `/* … */` comment starting with the word "Verilator" is read as a directive | reword the comment |
| `EOFNEWLINE` breaks **every** testbench | a checker without a final newline; checkers are compiled into every testbench | add the newline |
| `WIDTHTRUNC` / `UNUSEDSIGNAL` on task arguments | `int` arguments | use sized arguments, e.g. `W_TB'(value)` |
| A count read procedurally is off by one | read in the same time step as the clock edge | add `#(SETTLE_NS)` before procedural reads |
| A cover never hits on a counter that clears asynchronously | it is read at the edge that clears it | use `$past()` or the sampled value |
| "Covers not recorded" on a failing run | coverage is written only at `$finish`; a failing run ends in `$stop` | expected; fix the failure first |
| Thousands of identical failure lines | one assertion failing every clock | only the first 5 are shown; all are in `run.log` |
