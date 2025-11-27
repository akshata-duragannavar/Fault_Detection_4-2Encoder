# Fault_Detection_4-2Encoder
The design checks whether a priority encoder is working correctly by comparing it with a fault-free (golden) reference encoder.  Both encoders receive the same 4-bit input.  The golden encoder produces the correct expected output.  The faulty encoder is the circuit under test—it may contain injected faults (like stuck-at-0, stuck-at-1 etc)

Internal Logic of a Priority Encoder
A priority encoder takes multiple inputs and outputs the binary code of the highest-priority active input.
For a 4-to-2 priority encoder, we have:

Inputs:
D3 (highest priority)
D2
D1
D0 (lowest priority)

Outputs:
Y1 (MSB)
Y0 (LSB)

Logic Behavior:
If D3 = 1, output must be 11
Else if D2 = 1, output must be 10
Else if D1 = 1, output must be 01
Else if D0 = 1, output must be 00

If no input is 1 → output is 00 by default

 Priority Concept:
 
Even if multiple inputs are 1, only the highest-numbered input matters.
Example:
Inputs (D3 D2 D1 D0)	Valid Input	Output (Y1Y0)
1000	D3	11
1100	D3 wins	11
0101	D2 wins	10
0011	D1 wins	01
0001	D0	00

How We Inject Faults in Verilog
Uses two encoders:

One correct (golden model)

One faulty (inject fault manually)

Fault-Free (Golden Encoder)

Produces correct output:

casez (D)
    4'b1???: Y = 2'b11;
    4'b01??: Y = 2'b10;
    4'b001?: Y = 2'b01;
    4'b0001: Y = 2'b00;
endcase

Faulty Encoder – Example Fault Injection

force Y1 stuck-at-0:
Y[1] = 1'b0;   // stuck-at-0 fault
Y[0] = temp[0];


We can also change the fault type:

Stuck-at-1:
Y[1] = 1'b1;

Invert bit:
Y[1] = ~temp[1];

Make encoder always output wrong code:
Y = 2'b00; // no matter the input

2.3 Fault Detection Mechanism
The top module compares:
fault_detected = (Y != Y_golden);

Meaning:
If both outputs match →  circuit is correct
If they differ →  fault detected

0101	D2 wins	10
0011	D1 wins	01
0001	D0	00
