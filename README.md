# 32-Bit MAC Unit in Microwind (5 nm, 7 nm, 10 nm)

Design and comparative study of a 32-bit Multiply-Accumulate (MAC) unit across three technology nodes. **Status: work in progress.**

**Author:** M. Shanmukh Prabhath, B.Tech ECE (VLSI), KITSW, Warangal
**Faculty guide:** [Name]

## Objective

Design a 32-bit MAC unit and compare its power, delay and area at 5 nm, 7 nm and 10 nm.

## Architecture

A MAC unit computes `Accumulator = Accumulator + (A × B)`.

| Block | Implementation |
|---|---|
| Logic style | [e.g. CMOS] |
| Multiplier | [architecture] |
| Adder | [architecture] |
| Accumulator | [register type and width] |

## Repository structure

```
layouts/     Microwind .msk files
waveforms/   Simulation screenshots
docs/        Notes and reports
```

## How to run

1. Install Microwind (version [x.x]).
2. Load the rule file for the target technology node.
3. Open a `.msk` file from `layouts/`.
4. Run DRC, then start the simulation.

## Results

| Node | Power | Delay | PDP | Area |
|---|---|---|---|---|
| 5 nm | TBD | TBD | TBD | TBD |
| 7 nm | TBD | TBD | TBD | TBD |
| 10 nm | TBD | TBD | TBD | TBD |

Test conditions: supply voltage [ ], input pattern [ ], load [ ], temperature [ ].

## Roadmap

- [ ] Verify basic gates and adder cells
- [ ] Build and verify the multiplier
- [ ] Integrate the adder and accumulator
- [ ] Compare results across all three nodes
- [ ] Prepare the conference paper

## License

MIT. See the `LICENSE` file.
