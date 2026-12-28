# CMOS AND gate

Kaushik N designed this two-input AND gate in Cadence Virtuoso and simulated it in Spectre. The output goes high only when both inputs are high.

| A | B | Output |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

## Schematic

![Transistor schematic](and_Gate/and_schematic.png)

## Simulation

Compare the output trace against the two inputs and the truth table above.

![Spectre waveform](and_Gate/and_output.png)

## Layout

The original design notes report passing design rule checks (DRC) and a matching layout versus schematic (LVS) result. The figures document the design. The editable Virtuoso cell and process library are required to repeat verification.

![Physical layout](and_Gate/and_layout.png)

## License

[MIT](LICENSE)
