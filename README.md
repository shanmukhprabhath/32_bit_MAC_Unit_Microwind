# 32-Bit MAC Unit in Microwind (5 nm, 7 nm, 10 nm)

Design and comparative study of a 32-bit Multiply-Accumulate (MAC) unit across three technology nodes. **Status: work in progress.**

**Author:** M. Shanmukh Prabhath, B.Tech ECE (VLSI), KITSW, Warangal  
**Guidance:** Under faculty supervision

## Objective

Design a 32-bit MAC unit and compare its power, delay and area at 5 nm, 7 nm and 10 nm.

## Architecture

A MAC unit computes `Accumulator = Accumulator + (A × B)`.

The multiplier, adder and accumulator architectures for the 32-bit design are being finalised.

## Current layouts

| File | Cell |
|---|---|
| `notgate.MSK` | NOT gate |
| `andgate.MSK` | AND gate |
| `nandgate.MSK` | NAND gate |
| `norgate.MSK` | NOR gate |
| `xorgate.MSK` | XOR gate |
| `ha.MSK` | Half adder |
| `multiplier2bit.MSK` | 2-bit multiplier |

## How to run

1. Install Microwind.
2. Load the rule file for the target technology node.
3. Open one of the `.MSK` files.
4. Run DRC, then start the simulation.

## Results

| Node | Power | Delay | PDP | Area |
|---|---|---|---|---|
| 5 nm | TBD | TBD | TBD | TBD |
| 7 nm | TBD | TBD | TBD | TBD |
| 10 nm | TBD | TBD | TBD | TBD |

Test conditions will be listed with the results.

## Roadmap

- [ ] Verify basic gates and adder cells
- [ ] Build and verify the multiplier
- [ ] Integrate the adder and accumulator
- [ ] Compare results across all three nodes
- [ ] Prepare the conference paper

## License

MIT. See the `LICENSE` file.
