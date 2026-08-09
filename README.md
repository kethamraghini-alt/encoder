# 4-to-2 Encoder

## Description

A 4-to-2 Encoder converts one of four active input signals into a 2-bit binary output.

## Features

* Designed using Verilog HDL
* 4 input lines
* 2 output lines
* Includes a testbench for simulation

## Truth Table

| Input  | Output |
| ------ | ------ |
| D0 = 1 | Y = 00 |
| D1 = 1 | Y = 01 |
| D2 = 1 | Y = 10 |
| D3 = 1 | Y = 11 |

## Files

* `encoder.v` – Verilog design code
* `encoder_tb.v` – Testbench
* `expected_output.txt` – Expected simulation output

## Tools

* Verilog HDL
* ModelSim / Vivado / Icarus Verilog

## Conclusion

The 4-to-2 Encoder successfully converts a single active input into its corresponding 2-bit binary code.
