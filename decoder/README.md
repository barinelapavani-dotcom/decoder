# 2-to-4 Decoder

## Description
A 2-to-4 decoder is a combinational circuit that converts
2 input bits into 4 output lines.

## Inputs
- A[1:0] - 2-bit input

## Outputs
- Y[3:0] - 4-bit output

## Truth Table

| A1 | A0 | Y3 | Y2 | Y1 | Y0 |
|----|----|----|----|----|----|
| 0  | 0  | 0  | 0  | 0  | 1  |
| 0  | 1  | 0  | 0  | 1  | 0  |
| 1  | 0  | 0  | 1  | 0  | 0  |
| 1  | 1  | 1  | 0  | 0  | 0  |

## Software
- VS Code
- Icarus Verilog

## Run Commands

iverilog -o decoder_sim decoder.v decoder_tb.v
vvp decoder_sim