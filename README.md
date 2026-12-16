# 10-BIT-CARRY-SELECT-ADDER
## NAME : MOHAMMED HASAN M
## REG NUM: 26019632
## AIM
To design and implement a 10-bit Carry Select Adder (CSLA) using Verilog HDL and verify its functionality using Xilinx Vivado through simulation and synthesis.

## TOOLS REQUIRED
Xilinx Vivado (any version 2019+)
PC with Windows/Linux
Simulation Waveform Viewer (Vivado built-in)
FPGA board (optional for hardware demo)

## THEORY
A Carry Select Adder (CSLA) is a fast adder architecture that reduces propagation delay by pre-computing sum and carry for both cases:
carry-in = 0
Carry-in = 1
Then a multiplexer selects correct output based on actual carry input.
To build a 10-bit CSLA, bits are divided into blocks.
Example partition:
Block1 → bits [3:0]
Block2 → bits [7:4]
Block3 → bits [9:8]
Each block computes two results (Cin=0 & Cin=1) in parallel, and MUX chooses correct output.

## VERILOG CODE
 1) Ripple Carry Adder (Submodule)
```
module rca #(parameter N = 4)(
    input  [N-1:0] a, b,
    input cin,
    output [N-1:0] sum,
    output cout
);
    assign {cout, sum} = a + b + cin;
endmodule
```
10-bit Carry Select Adder
```
module csla_10bit (
    input  [9:0] a,
    input  [9:0] b,
    input        cin,
    output [9:0] sum,
    output       cout
);

    // Block 1: Bits 0–3
    wire c1_0, c1_1;
    wire [3:0] sum1_0, sum1_1;

    rca #(4) rca1_0(a[3:0], b[3:0], 1'b0, sum1_0, c1_0);
    rca #(4) rca1_1(a[3:0], b[3:0], 1'b1, sum1_1, c1_1);

    wire c1 = cin ? c1_1 : c1_0;
    assign sum[3:0] = cin ? sum1_1 : sum1_0;

    // Block 2: Bits 4–7
    wire c2_0, c2_1;
    wire [3:0] sum2_0, sum2_1;

    rca #(4) rca2_0(a[7:4], b[7:4], 1'b0, sum2_0, c2_0);
    rca #(4) rca2_1(a[7:4], b[7:4], 1'b1, sum2_1, c2_1);

    wire c2 = c1 ? c2_1 : c2_0;
    assign sum[7:4] = c1 ? sum2_1 : sum2_0;

    // Block 3: Bits 8–9
    wire c3_0, c3_1;
    wire [1:0] sum3_0, sum3_1;

    rca #(2) rca3_0(a[9:8], b[9:8], 1'b0, sum3_0, c3_0);
    rca #(2) rca3_1(a[9:8], b[9:8], 1'b1, sum3_1, c3_1);

    assign cout      = c2 ? c3_1 : c3_0;
    assign sum[9:8]  = c2 ? sum3_1 : sum3_0;

endmodule
```
## Testbench 
```
`timescale 1ns/1ps

module tb_csla_10bit;

    reg  [9:0] a, b;
    reg        cin;
    wire [9:0] sum;
    wire       cout;

    csla_10bit uut(a, b, cin, sum, cout);

    initial begin
        $monitor("Time=%0t A=%b B=%b Cin=%b | Sum=%b Cout=%b",
                 $time, a, b, cin, sum, cout);

        a=10'd10;  b=10'd5;   cin=0; #10;
        a=10'd120; b=10'd30;  cin=1; #10;
        a=10'd511; b=10'd60;  cin=0; #10;
        a=10'd800; b=10'd100; cin=1; #10;

        $stop;
    end

endmodule
```
## PROCEDURE
Open Vivado → Create New Project
Select RTL Project
Add Verilog source files:
rca.v
csla_10bit.v
tb_csla_10bit.v
Select device (e.g., XC7A35T)
Run Simulation → Run Behavioral Simulation
Observe waveforms:
Input A, B, Cin
Output Sum, Cout
Run Synthesis → Implementation
Generate Bitstream (optional if running on FPGA)

## Output 
<img width="587" height="326" alt="image" src="https://github.com/user-attachments/assets/f68a853e-74c9-4ec5-bc27-e0500417e152" />

## Result
A 10-bit Carry Select Adder (CSLA) was successfully designed using Verilog and simulated in Vivado. The results verify correct sum and carry generation, demonstrating performance enhancement compared to simple ripple-carry adder.

