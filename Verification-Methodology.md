# Verification methodology

Every module is verified the same way: **write the contract first, state it as bound SVA, drive it with a directed testbench, and prove every assertion can fail.** Everything runs on open-source tools: Verilator, sv2v and Yosys.

## The layers

| Layer | What it proves | Where |
|---|---|---|
| **Lint** | Verilator `-Wall`, warnings are errors, both builds | `make lint_all` |
| **Unit testbenches with bound SVA checkers** | each module meets its written contract | `sva/<group>/<m>_sva.sv`, `tb/<group>/<m>_tb.sv` |
| **Integration testbench** | the whole chip, through its pins and SPI, with two scoreboards and 86 coverage bins | `tb/pmic_top_tb.v` |
| **Conversion equivalence** | every testbench passes on the sv2v-converted Verilog too, and `rtl-verilog/` is code-identical to fresh sv2v output | `make equiv`, `make verilog_check` |
| **Formal equivalence for refactors** | a restyled module is proven equivalent to the old one with Yosys (`equiv_make` / `equiv_simple` / `equiv_induct`) | used for the `supervisor.sv` restyle |
| **CI** | all of the above on every pull request | `.github/workflows/` |

## The method, per module

1. **Write the contract from the intent, not the code.** Read the file header, port comments and Purpose blocks, and write numbered English claims. A checker derived from the RTL body repeats its bugs and cancels them out.
2. **Tag each claim:**
   - **I – invariant.** Checked on every clock. SVA alone is complete.
   - **E – event.** Needs a trigger that the stimulus must create.
   - **M – model.** The expected value has to be computed. A reference model in the testbench checks it.
3. **Make a scenario list** from the E and M claims, plus three every module gets: parameter boundaries at N−1 / N / N+1, reset in the middle of operation, and degenerate input (no edges, stuck input, zero length).
4. **Write the checker first.** Stating the contract formally shows exactly which triggers the testbench owes.
5. **Add covers:** one per property antecedent and one per directed scenario. A property whose antecedent never fired proved nothing, which is why a run with an unhit cover reads INCONCLUSIVE, not PASS.
6. **Write the testbench** from the template. Override parameters down to the smallest values that keep the structure, and keep one instance at the real package values as a scaling check.
7. **Prove each assertion can fail.** Break it (invert a consequent, or patch the DUT in a scratch copy), confirm it reports with its own label, then restore it.

## Rules that keep the checkers honest

- **Sampling:** properties read the value from just before the clock edge. Values printed in failure messages are wrapped in `$past()` when they belong to an earlier edge.
- **Implication:** a value at the selected edges uses `|->`; a change leaving them uses `|=>`. A property whose antecedent is always true is written as a plain Boolean.
- **Reset:** a property *about* reset has no `disable iff`. Properties spanning several edges are guarded by an `out_of_reset` flag, so a reset in mid-cycle cannot fire them on correct hardware.
- **Completeness:** a property that says how a signal moves must list every way it can move: normal steps, saturation, the clear path and reset.
- **Bounds:** lower and upper bounds are separate properties. Either one alone passes a DUT whose output never moves.
- **Input contracts:** assumptions about the environment are written as assertions labelled INPUT CONTRACT, naming the module that owns the promise, so a failure points at the right place.

## What it has found

Real RTL bugs found by this flow, each fixed and kept as a regression test:

| Module | Bug | Found by |
|---|---|---|
| `soft_start` | lowering `MAX_ON` during soft start was missed by an equality compare; also the limit = floor corner | the `soft_start` checker |
| `strike_counter` | lowering `MAX_STRIKES` below the current count wrapped the 2-bit counter and tripped the latch up to four hiccups late | the `strike_counter` checker |
| `fault_arbiter` | the soft-start trip could stay high through the whole of S_RUN, and `fault_cause` logged a phantom overcurrent | `fault_arbiter_tb` group 6 |
| `spi_slave`, `reg_file` | SDIO not driven for the whole read phase; write address incremented too early; fault log cleared on the wrong read | found while building the integration testbench |

## Reading a result

A run passes only when no assertion fails, no procedural check fails, and every cover has fired. The cover table shows how often each scenario actually happened. A cover hit only 1–9 times is flagged as thinly exercised, a hint that the stimulus barely reached that case.

See [Writing a testbench](Writing-a-Testbench) for the practical side.
