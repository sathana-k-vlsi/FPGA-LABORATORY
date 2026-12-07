## vivado_8x1-using-2x1-mux
## REG NUM :212226370005
## NAME :SATHANA K  
## Design and Implementation of 8X1 Mux Using 2X1 Mux on Boolean Board (Spartan-7 FPGA)

## AIM
To design, simulate and implement an 8×1 multiplexer using 2×1 multiplexers in Verilog and verify its operation on the Boolean Board (Spartan-7).
## TOOLS REQUIRED
Vivado Design Suite 2023/2024 Boolean Board – Spartan-7 FPGA Computer with USB connection Micro USB cable
## THEORY
A multiplexer (MUX) is a combinational circuit that selects one input from multiple inputs and forwards it to the output. An 8×1 MUX selects one of 8 inputs using 3 select lines (S2 S1 S0).
## TRUTH TABLE CONCEPT:
```
S2 S1 S0	Output
0  0  0	I0
0  0  1	I1
0  1  0	I2
0  1  1	I3
1  0  0	I4
1  0  1	I5
1  1  0	I6
1  1  1	I7
```

To build an 8×1 MUX using 2×1 MUXes: First stage: 4 multiplexers → choose between pairs of inputs Second stage: 2 multiplexers → choose between outputs of previous stage Final stage: 1 multiplexer → final output Total used = 7 multiplexers of 2×1

## VERILOG PROGRAM
```
module mux2x1 (
    input  I0,
    input  I1,
    input S,
    output Y
);
    assign Y = S ? I1 : I0;
endmodule
module mux8x1 (
    input  [7:0] I,
    input  [2:0] S,
    output Y
);
    wire Y0, Y1, Y2, Y3;
    wire Y4, Y5;
    mux2x1 M1 (I[0], I[1], S[0], Y0);
    mux2x1 M2 (I[2], I[3], S[0], Y1);
    mux2x1 M3 (I[4], I[5], S[0], Y2);
    mux2x1 M4 (I[6], I[7], S[0], Y3);
    mux2x1 M5 (Y0, Y1, S[1], Y4);
    mux2x1 M6 (Y2, Y3, S[1], Y5);
    mux2x1 M7 (Y4, Y5, S[2], Y);
endmodule
```
## TESTBENCH
```
module tb_mux8x1;
    reg [7:0] I_tb;
    reg [2:0] S_tb;
    wire Y_tb;
    mux8x1 DUT (
    .I(I_tb), 
    .S(S_tb), 
    .Y(Y_tb)
    );
    initial 
       begin
        I_tb = 8'b10101010;
        S_tb = 3'b000; #100;
        S_tb = 3'b001; #100;
        S_tb = 3'b010; #100;
        S_tb = 3'b011; #100;
        S_tb = 3'b100; #100;
        S_tb = 3'b101; #100;
        S_tb = 3'b110; #100;
        S_tb = 3'b111; #100;
        I_tb = 8'b11001100; 
        S_tb = 3'b000; #100;
        S_tb = 3'b111; #100;
        I_tb = 8'b10110111;
        S_tb = 3'b001; #100;
    end
endmodule
```
## XDC FILE (Boolean Board – Spartan-7)

8 switches used for d[7:0] 3 switches used for sel[2:0] 1 LED used for output y
```
#Data Inputs d[7:0]
set_property -dict {PACKAGE_PIN V2 IOSTANDARD LVCMOS33} [get_ports {I[0]}]
set_property -dict {PACKAGE_PIN U2 IOSTANDARD LVCMOS33} [get_ports {I[1]}]
set_property -dict {PACKAGE_PIN U1 IOSTANDARD LVCMOS33} [get_ports {I[2]}]
set_property -dict {PACKAGE_PIN T2 IOSTANDARD LVCMOS33} [get_ports {I[3]}]
set_property -dict {PACKAGE_PIN T1 IOSTANDARD LVCMOS33} [get_ports {I[4]}]
set_property -dict {PACKAGE_PIN R2 IOSTANDARD LVCMOS33} [get_ports {I[5]}]
set_property -dict {PACKAGE_PIN R1 IOSTANDARD LVCMOS33} [get_ports {I[6]}]
set_property -dict {PACKAGE_PIN P2 IOSTANDARD LVCMOS33} [get_ports {I[7]}]

#Select Inputs
set_property -dict {PACKAGE_PIN N2 IOSTANDARD LVCMOS33} [get_ports {s[0]}]
set_property -dict {PACKAGE_PIN N1 IOSTANDARD LVCMOS33} [get_ports {s[1]}]
set_property -dict {PACKAGE_PIN M2 IOSTANDARD LVCMOS33} [get_ports {s[2]}]

#Output LED
set_property -dict {PACKAGE_PIN G1 IOSTANDARD LVCMOS33} [get_ports {y}]
```
## PROCEDURE

Open Vivado → Create New Project Add Verilog files (mux2x1.v, mux8x1.v, testbench) Set mux8x1 as Top Module Add XDC constraints file Run Behavioral Simulation Verify output waveforms Run Synthesis → Implementation → Generate Bitstream Program Boolean Board Change switches and verify LED output



## OUTPUT
<img width="1096" height="607" alt="image" src="https://github.com/user-attachments/assets/31c18a81-dc5a-42f3-9618-632ce079e04e" />

 

## RESULT
The 8×1 multiplexer was successfully designed using 2×1 multiplexers, simulated in Vivado, and implemented on the Boolean Board (Spartan-7). The output LED correctly displayed the selected input based on the select switch values.


    
The 8×1 multiplexer was successfully designed using 2×1 multiplexers, simulated in Vivado, and implemented on the Boolean Board (Spartan-7). The output LED correctly displayed the selected input based on the select switch values.



