# Digital Controller (Simulated): Verilog

VLSI Design Internship, Task 02: Write Verilog. Fictional practice case with synthetic data.
Builds on the Task 01 logic specification.

## Module

`rtl/controller.v`: `Q(next) = ~reset & enable & input_a & input_b`, registered on the rising edge of `clk`.

| Port | Direction | Meaning |
|---|---|---|
| clk | input | Clock |
| reset | input | Synchronous, active-high; priority over enable |
| enable | input | When 0, q becomes 0 |
| input_a, input_b | input | Data bits |
| q | output | Matches `expected_output` in the data |

## Assumptions and decisions

- The data has no clock, so a rising-edge registered output is a design choice.
- Synchronous reset is a design choice. q is unknown until the first clock edge.
- `enable=0` clears q rather than holding it.
- One `always` block with non-blocking assignment, to keep it synthesizable.
- The testbench rejects missing or non-binary values instead of filling them in.

## Run

Needs Icarus Verilog. On GitHub the `verify` workflow installs it and runs on every push.
Locally:

```
bash scripts/run_tests.sh
```

## Workflow: original to output

1. `data/`: supplied CSV files, unchanged.
2. `rtl/controller.v`: the design.
3. `tb/tb_controller.v`: drives each CSV row and compares q with `expected_output`.
4. `scripts/run_tests.sh`: writes `outputs/validation-results.csv` and `outputs/evidence/`.

`tests/inputs/` holds two synthetic bad-input files for T02 and T03.
T04 is an added timing test. Test IDs are separate from the data's `case_id` values.

## Validation status

**Not run yet.** `outputs/validation-results.csv` shows `NOT RUN` until the simulation is executed.
After a GitHub run, download the `validation-evidence` artifact and commit its contents to `outputs/`.

## Limitations

- No synthesis, timing analysis or hardware test has been done. "Synthesizable" rests on the coding style.
- Setup/hold violations and metastability are not modelled.
- The CSV reader is for simulation only and expects short, unquoted fields.
