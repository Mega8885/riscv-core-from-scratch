Full Adder Circuit

A full adder circuit adds two number, takes the carry and outputs the sum and the carry(output carry).
It is called a full adder, because including a half adder functionality it also inputs a carry bit and makes use of that.
The truth table of the full-adder is as follows; where A, B and Cin denote the inputs and Cout and Sum denotes the outputs.

| A | B | Cin | Sum | Cout |

|---|---|---|-----|------|

| 0 | 0 | 0 | 0 | 0 |

| 0 | 0 | 1 | 1 | 0 |

| 0 | 1 | 0 | 1 | 0 |

| 0 | 1 | 1 | 0 | 1 |

| 1 | 0 | 0 | 1 | 0 |

| 1 | 0 | 1 | 0 | 1 |

| 1 | 1 | 0 | 0 | 1 |

| 1 | 1 | 1 | 1 | 1 |

Based on the truth table, the Sum is 'A XOR B XOR Cin' and the carry is '(A AND B)OR(Cin AND (A XOR B))'. We can get this by simplifying the results, K-Maps were used to get these results.

Things learnt while making this circuit.

While powering the circuit, even though our power supply was powered through a USB-B cable using the laptop with 5V, with a linear voltage regulator, we see that we get huge voltage spikes when touching the pins barefeet, this was because the ground for the laptop and the ground were different, and absolute potential isn't defined.

Half breadboard
35~ jumper wires
Pull down resistors(I didn't tell this in the things learnt since I found this out later on). 3x 10k ohm resistors
6 leds (One to check power, 3 for input 2 for output )
Current limiting resistors (220-330ohms)
Power supply (3.3V)
AND gate IC, OR gate IC and XOR gate IC, I used the 74HC series chips.
There is only schematics but no png of this, as I did not made an exclusive 1 bit adder, I made this as part of the 2 bit adder.
