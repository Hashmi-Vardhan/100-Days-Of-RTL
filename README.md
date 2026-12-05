# 100 Days of RTL

A day-by-day design challenge exploring digital hardware using Verilog HDL, from fundamental logic and arithmetic circuits to finite state machines, memory and peripheral designs.

**Tools:** `Verilog HDL` `Quartus Prime 17.1` `ModelSim`

The original challenge timeline is preserved below. The repository documents Days 01–67; source folders are linked wherever available. Waveforms and logic designs were also shared on [LinkedIn](https://www.linkedin.com/in/hashmi-vardhan-kundrapu/).

---

## Design journey

- [Days 01–13 | Fundamentals and arithmetic circuits](#days-0113--fundamentals-and-arithmetic-circuits)
- [Days 14–24 | Combinational logic and code converters](#days-1424--combinational-logic-and-code-converters)
- [Days 25–26 | Advanced multipliers](#days-2526--advanced-multipliers)
- [Days 27–37 | Sequential logic and flip-flops](#days-2737--sequential-logic-and-flip-flops)
- [Days 38–46 | Counters](#days-3846--counters)
- [Days 47–52 | Shift registers](#days-4752--shift-registers)
- [Days 53–62 | Finite state machines](#days-5362--finite-state-machines)
- [Days 63–67 | ALU, memory and PWM](#days-6367--alu,-memory-and-pwm)

### Days 01–13 | Fundamentals and arithmetic circuits

| Day | Design | Source code |
| :---: | :--- | :--- |
| 01 | Modeling Styles in Verilog | [View code](./Modeling%20Styles%20in%20Verilog/) |
| 02 | Half Adder, Full Adder | [View code](./Half%20Adder%2C%20Full%20Adder%20using%20HA/) |
| 03 | Half Subtractor, Full Subtractor | [View code](./Half%20Subtractor%2C%20Full%20Subtractor/) |
| 04 | HA, FA, HS, FS using NAND Gate | [View code](./HA%2C%20FA%2C%20HS%2C%20FS%20using%20NAND%20Gate/) |
| 05 | HA, FA, HS, FS using NOR Gate | [View code](./HA%2C%20FA%2C%20HS%2C%20FS%20using%20NOR%20Gate/) |
| 06 | 4 Bit Parallel Adder | [View code](./4%20Bit%20Parallel%20Adder/) |
| 07 | 4 bit Adder-Subtractor | [View code](./4%20bit%20Adder%20Subtractor/) |
| 08 | Carry Look Ahead Adder (4-bit & 16-bit using 4-bit) | [View code](./Carry%20Look%20Ahead%20Adder/) |
| 09 | 4 bit Carry Select Adder | [View code](./4%20bit%20Carry%20Select%20Adder/) |
| 10 | 4 bit Carry Skip Adder | [View code](./4%20bit%20Carry%20Skip%20Adder/) |
| 11 | 4 bit Multiplier | [View code](./4%20bit%20Multiplier/) |
| 12 | 4 bit by 4 bit Divider | [View code](./4%20bit%20Divider/) |
| 13 | 2 bit Comparator | [View code](./2%20bit%20Comparator/) |

### Days 14–24 | Combinational logic and code converters

| Day | Design | Source code |
| :---: | :--- | :--- |
| 14 | 2x1 MUX and 4x1 MUX | [View code](./MUX/) |
| 15 | 8x1 MUX using 2x1 MUX | [View code](./8x1%20MUX%20using%202x1%20MUX/) |
| 16 | 1x2 Demux, 1x4 Demux | [View code](./DEMUX/) |
| 17 | Logic Gates using 2x1 MUX | [View code](./Logic%20Gates%20using%202x1%20MUX/) |
| 18 | 8:3 Encoder, Decimal to BCD Encoder, Hexadecimal to Binary Encoder | [View code](./Encoder/) |
| 19 | 8:3 Priority Encoder | [View code](./Priority%20Encoder/) |
| 20 | 3:8 Decoder | [View code](./Decoder/) |
| 21 | Binary to 2's Complement and BCD | [View code](./Binary%20to%202%27s%20Compliment%20and%20BCD/) |
| 22 | Binary to Gray code, Gray code to Binary Converter | [View code](./Binary%20to%20Gray%20code%2C%20Gray%20code%20to%20Binary%20Converter/) |
| 23 | BCD to Excess-3, Excess-3  to BCD Converter | [View code](./BCD%20to%20Excess-3%2C%20Excess-3%20%20to%20BCD%20Converter/) |
| 24 | BCD to 7-Segment Decoder | [View code](./BCD%20to%207-Segment%20Decoder/) |

### Days 25–26 | Advanced multipliers

| Day | Design | Source code |
| :---: | :--- | :--- |
| 25 | 4 bit Booths Multiplier Algorithm | [View code](./4%20bit%20Booths%20Multiplier%20Algorithm/) |
| 26 | 4 bit Vedic Multiplier | [View code](./4-bit%20Vedic%20Multiplier/) |

### Days 27–37 | Sequential logic and flip-flops

| Day | Design | Source code |
| :---: | :--- | :--- |
| 27 | Asynchronous and Synchronous Reset | [View code](./Async%20and%20Sync%20Reset/) |
| 28 | SR Latch | [View code](./SR%20Latch/) |
| 29 | S-R Flipflop with sync and async Resets | [View code](./SR%20FLIPFLOP/) |
| 30 | J-K Flip-Flop | [View code](./J-K%20Flip-Flop/) |
| 31 | Master Slave JK Flipflop | [View code](./Master%20Slave%20Flipflop/) |
| 32 | Rising Edge D Flip-Flop | [View code](./D%20Flip-Flop/) |
| 33 | Rising Edge T Flip-Flop | [View code](./T%20Flip-Flop/) |
| 34 | SR FF using D,JK,T FFs | [View code](./SR%20FF%20using%20D%2CJK%2CT%20FFs/) |
| 35 | JK FF using D, SR, T FFs | [View code](./JK%20FF%20using%20D%2C%20SR%2C%20T%20FFs/) |
| 36 | D FF using JK, SR, T FFs | [View code](./D%20FF%20using%20JK%2C%20SR%2C%20T%20FFs/) |
| 37 | T FF using D,JK,SR FFs | [View code](./T%20FF%20using%20D%2CJK%2CSR%20FFs/) |

### Days 38–46 | Counters

| Day | Design | Source code |
| :---: | :--- | :--- |
| 38 | Asynchronous Up Counter - 3bit & 4bit | [View code](./Asynchronous%20Up%20Counter/) |
| 39 | Asynchronous Down Counter - 3bit & 4bit | [View code](./Asynchronous%20Down%20Counter/) |
| 40 | 3 bit Asynchronous up-down Counter | [View code](./3%20bit%20Asynchronous%20up-down%20Counter/) |
| 41 | Async Decade Counter | [View code](./Async%20Decade%20Counter/) |
| 42 | Asynchronous Modulus 6 Counter | [View code](./Asynchronous%20Modulous%206%20Counter/) |
| 43 | 3 bit Synchronous Up Counter | [View code](./3%20bit%20Synchronous%20Up%20Counter/) |
| 44 | 3 bit Synchronous Up-Down Counter | [View code](./3%20bit%20Synchronous%20Up-Down%20Counter/) |
| 45 | RING COUNTER | [View code](./RING%20COUNTER/) |
| 46 | Johnson Counter | [View code](./Johnson%20Counter/) |

### Days 47–52 | Shift registers

| Day | Design | Source code |
| :---: | :--- | :--- |
| 47 | 4 Bit Serial In Serial Out Shift Register | [View code](./4%20Bit%20Serial%20In%20Serial%20Out%20Shift%20Register/) |
| 48 | 4 Bit Serial In Parallel Out Shift Register | [View code](./4%20Bit%20Serial%20In%20Parallel%20Out%20Shift%20Register/) |
| 49 | 4 Bit Parallel In Serial Out Shift Register | [View code](./4%20Bit%20Parallel%20In%20Serial%20Out%20Shift%20Register/) |
| 50 | 4 Bit Parallel In Parallel Out Shift Register | [View code](./4%20Bit%20Parallel%20In%20Parallel%20Out%20Shift%20Register/) |
| 51 | 4 bit Bidirectional Shift Register | [View code](./4%20bit%20Bidirectional%20Shift%20Register/) |
| 52 | 4 bit Universal Shift Register | [View code](./4%20bit%20Universal%20Shift%20Register/) |

### Days 53–62 | Finite state machines

| Day | Design | Source code |
| :---: | :--- | :--- |
| 53 | Moore FSM | [View code](./Moore%20FSM/) |
| 54 | Moore Sequence Detector (Non-Overlapping) | [View code](./Moore%20Sequence%20Detector%20%28Non-Overlapping%29/) |
| 55 | Moore Sequence Detector (Overlapping) | [View code](./Moore%20Sequence%20Detector%20%28Overlapping%29/) |
| 56 | Mealy Sequence Detector (Non-Overlapping) | [View code](./Mealy%20Sequence%20Detector%20%28Non-Overlapping%29/) |
| 57 | Mealy Sequence Detector (Overlapping) | [View code](./Mealy%20Sequence%20Detector%20%28Overlapping%29/) |
| 58 | FSM-Vending Machine | [View code](./Vending%20Machine%20using%20Mealy%20FSM/) |
| 59 | FSM-Traffic Light Controller | [View code](./Traffic%20Light%20Controller%20FSM/) |
| 60 | FSM-Washing Machine | Not present in repository |
| 61 | FSM-Alarm Clock | [View code](./Alarm%20Clock%20FSM/) |
| 62 | FSM-Elevator Controller | [View code](./Elevator%20FSM/) |

### Days 63–67 | ALU, memory and PWM

| Day | Design | Source code |
| :---: | :--- | :--- |
| 63 | Arithmetic Logic Unit | [View code](./Arithmetic%20Logic%20Unit/) |
| 64 | Single Port RAM | [View code](./Single%20Port%20RAM/) |
| 65 | Dual Port RAM | [View code](./Dual%20Port%20Ram/) |
| 66 | Read Only Memory (ROM) | [View code](./ROM/) |
| 67 | PWM Generator | [View code](./PWM%20Generator/) |

Day 60 is retained from the original challenge index, but its source folder is not currently present. Days 68–100 are not documented in this repository.

---

## Simulation and verification

The original toolchain is Quartus Prime 17.1 for synthesis and ModelSim for simulation. Designs are organized in individual folders, with testbenches where available.

For a design with a testbench:

1. Open ModelSim and create a working library (`vlib work`).
2. Compile the design source files and their dependencies using `vlog`, followed by the associated testbench.
3. Start simulation using `vsim work.<testbench_module>` (replace the placeholder with the actual module name).
4. Add relevant signals to the waveform viewer and run for the duration required by the testbench.
5. Inspect the outputs against the intended circuit behavior.

For synthesis, create a Quartus project, add only the synthesizable design files and select the appropriate top-level module and target device.

These are general instructions; individual designs may require additional source files or configuration. The designs have not been revalidated as part of this documentation update.

---

[Back to top](#100-days-of-rtl)
