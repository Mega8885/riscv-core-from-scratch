# Half Subtractor Circuit

A half subtractor circuit subtracts one bit (`B`) from another bit (`A`) and outputs the difference (`Diff`) and borrow (`Bout`). It is called a half subtractor because it does not accept an incoming borrow bit (`Bin`) from a previous stage.

## Truth Table

Where `A` and `B` denote the inputs, and `Diff` and `Bout` denote the outputs:

| A | B | Diff | Bout |
|---|---|------|------|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 |

## Logic Equations

Based on the truth table:

- **Diff:** `A XOR B`
- **Bout:** `(NOT A) AND B`

## Components Used

- Half breadboard
- ~20 jumper wires
- 2× 10kΩ resistors (pull-down resistors for the inputs)
- 5× LEDs (1 for power indicator, 2 for inputs, 2 for outputs)
- Current-limiting resistors (220–330Ω)
- 3.3V power supply
- 74HC series ICs:
  - XOR gate IC (`74HC86`)
  - AND gate IC (`74HC08`)
  - NOT gate IC (`74HC04`)

## Things Learnt

- Got better at remembering and wiring, earlier I used to forget which wires were input and output but now I lost that problem.
