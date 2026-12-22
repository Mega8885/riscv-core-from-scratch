# Full Subtractor Circuit

A full subtractor circuit subtracts one bit (`B`) and an incoming borrow (`Bin`) from another bit (`A`), and outputs the difference (`Diff`) and outgoing borrow (`Bout`). It is called a full subtractor because, in addition to half-subtractor functionality, it accepts a borrow-in bit and includes it in the subtraction (`A - B - Bin`).

## Truth Table

Where `A`, `B`, and `Bin` denote the inputs, and `Diff` and `Bout` denote the outputs:

| A | B | Bin | Diff | Bout |
|---|---|---|------|------|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 |

## Logic Equations

Using K-Maps to simplify the truth table gives:

- **Diff:** `A XOR B XOR Bin`
- **Bout:** `(NOT A AND B) OR (Bin AND NOT(A XOR B))`

*(Equivalent expanded form: `(NOT A AND B) OR (NOT A AND Bin) OR (B AND Bin)`)*

## Components Used

- Half breadboard
- ~35 jumper wires
- 3× 10kΩ resistors (pull-down resistors for the inputs)
- 6× LEDs (1 for power indicator, 3 for inputs, 2 for outputs)
- Current-limiting resistors (220–330Ω)
- 3.3V power supply
- 74HC series ICs:
  - XOR gate IC (`74HC86`)
  - AND gate IC (`74HC08`)
  - OR gate IC (`74HC32`)
  - NOT gate IC (`74HC04`)

## Things Learnt

- Realized that the main output bit of the subtractor and the adder are same, but the inputs are from different sides. 
