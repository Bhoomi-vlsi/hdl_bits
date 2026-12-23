# HDLBits Verilog Solutions

A comprehensive collection of synthesizable Verilog RTL designs and testbenches solving the [HDLBits](https://hdlbits.01xz.net/wiki/Main_Page) problem sets, organized by topic from basic logic gates to sequential circuits, finite state machines, and verification testbenches.

---

## Repository Structure

```text
├── Getting_Started/
├── Verilog_Language/
│   ├── Basics/
│   ├── Vectors/
│   ├── Modules_Hierarchy/
│   ├── Procedures/
│   └── More_Verilog_Features/
├── Circuits/
│   ├── Combinational_Logic/
│   │   ├── Basic_Gates/
│   │   ├── Multiplexers/
│   │   ├── Arithmetic_Circuits/
│   │   └── Karnaugh_Map_to_Circuit/
│   └── Sequential_Logic/
│       ├── Latches_and_Flip_Flops/
│       ├── Counters/
│       ├── Shift_Registers/
│       └── Finite_State_Machines/
└── Verification_Writing_Testbenches/
```

---

## 1. Getting Started (2 Problems)

| Problem | Module Name | Description |
| :--- | :--- | :--- |
| Step one | `step_one` | Drives a constant logic high (`1'b1`) output |
| Output zero | `zero` | Drives a constant logic low (`1'b0`) output |

---

## 2. Verilog Language (41 Problems)

### Basics (8 Problems)
| Problem | Module Name | Description |
| :--- | :--- | :--- |
| Simple wire | `wire` | Direct continuous assignment from input to output |
| Four wires | `wire4` | Multi-wire continuous routing |
| Inverter | `notgate` | Bitwise NOT gate implementation |
| AND gate | `andgate` | 2-input AND gate |
| NOR gate | `norgate` | 2-input NOR gate |
| XNOR gate | `xnorgate` | 2-input XNOR gate |
| Declaring wires | `wire_decl` | Intermediate `wire` declarations for multi-level logic |
| 7458 chip | `7458` | Behavioral model of the 7458 dual AND-OR IC |

### Vectors (9 Problems)
| Problem | Module Name | Description |
| :--- | :--- | :--- |
| Vectors | `vector0` | 3-bit vector slicing and assignment |
| Vectors in more detail | `vector1` | Splitting a 16-bit half-word into upper and lower bytes |
| Vector part select | `vector2` | 32-bit byte-order (endianness) reversal |
| Bitwise operators | `vectorgates` | Bitwise OR, logical OR, and vector inversion |
| Four-input gates | `gates4` | Reduction AND, OR, and XOR on a 4-bit bus |
| Vector concatenation operator | `vector3` | Concatenating multiple bit-vectors with `{}` |
| Vector reversal 1 | `vectorr` | Reversing bit order of an 8-bit vector |
| Replication operator | `vector4` | Sign-extending an 8-bit signed value to 32 bits |
| More replication | `vector5` | Pairwise XNOR comparisons using replication |

### Modules: Hierarchy (9 Problems)
| Problem | Module Name | Description |
| :--- | :--- | :--- |
| Modules | `module` | Basic submodule instantiation |
| Connecting ports by position | `module_pos` | Positional port mapping |
| Connecting ports by name | `module_name` | Named port mapping (`.port(signal)`) |
| Three modules | `module_shift` | 3-stage D flip-flop shift register hierarchy |
| Modules and vectors | `module_shift8` | 8-bit 3-stage pipeline with 4-to-1 output mux |
| Adder 1 | `module_add` | 32-bit ripple-carry adder built from two `add16` blocks |
| Adder 2 | `module_fadd` | Hierarchical 32-bit adder with custom 1-bit `add1` module |
| Carry-select adder | `module_cseladd` | 32-bit carry-select adder reducing upper-half carry delay |
| Adder-subtractor | `module_addsub` | 32-bit configurable adder/subtractor using two's complement |

### Procedures (8 Problems)
| Problem | Module Name | Description |
| :--- | :--- | :--- |
| Always blocks (combinational) | `alwaysblock1` | Comparing `assign` vs. `always @(*)` |
| Always blocks (clocked) | `alwaysblock2` | Combinational vs. clocked `always @(posedge clk)` blocks |
| If statement | `always_if` | 2-to-1 mux using `if-else` inside combinational `always` |
| If statement latches | `always_if2` | Eliminating unintended latches in incomplete `if` statements |
| Case statement | `always_case` | 6-to-1 multiplexer using `case` |
| Priority encoder | `always_case2` | 4-bit priority encoder |
| Priority encoder with casez | `always_casez` | 8-bit priority encoder using don't-care `z` matching |
| Avoiding latches | `always_nolatches` | PS/2 arrow key decoder with default assignments |

### More Verilog Features (7 Problems)
| Problem | Module Name | Description |
| :--- | :--- | :--- |
| Conditional ternary operator | `conditional` | Minimum of four 8-bit unsigned numbers |
| Reduction operators | `reduction` | Even parity bit generator using unary `^` |
| Reduction: Even wider gates | `gates100` | 100-bit reduction AND, OR, and XOR |
| Combinational for-loop: Vector reversal 2 | `vector100r` | 100-bit vector reversal using a `for` loop |
| Combinational for-loop: 255-bit popcount | `popcount255` | Counting set bits (`1`s) in a 255-bit input |
| Generate for-loop: 100-bit binary adder 2 | `adder100i` | 100-bit ripple-carry adder using `generate` |
| Generate for-loop: 100-digit BCD adder | `bcdadd100` | 100-digit BCD ripple-carry adder using `bcd_fadd` |

---

## 3. Circuits — Combinational Logic (37 Problems)

### Basic Gates (17 Problems)
| Problem | Module Name | Description |
| :--- | :--- | :--- |
| Wire | `Exams/m2014 q4h` | Single-bit wire connection |
| GND | `Exams/m2014 q4i` | Ground (`1'b0`) driver |
| NOR | `Exams/m2014 q4e` | 2-input NOR gate |
| Another gate | `Exams/m2014 q4f` | `in1 & ~in2` logic gate |
| Two gates | `Exams/m2014 q4g` | Cascaded XNOR and XOR gates |
| More logic gates | `gates` | 7 fundamental 2-input logic functions |
| 7420 chip | `7420` | Dual 4-input NAND gate IC |
| Truth tables | `truthtable1` | Sum-of-products implementation from a 3-input truth table |
| Two-bit equality | `mt2015 eq2` | 2-bit comparator |
| Simple circuit A | `mt2015 q4a` | Boolean function `z = (x ^ y) & x` |
| Simple circuit B | `mt2015 q4b` | XNOR waveform logic |
| Combine circuits A and B | `mt2015 q4` | Hierarchical combination of modules A and B |
| Ring or vibrate? | `ringer` | Phone ringer/motor control logic |
| Thermostat | `thermostat` | Heating, cooling, and fan control logic |
| 3-bit population count | `popcount3` | 3-bit ones counter |
| Gates and vectors | `gatesv` | Neighboring bit comparisons on a 4-bit vector |
| Even longer vectors | `gatesv100` | Neighboring bit comparisons on a 100-bit vector |

### Multiplexers (5 Problems)
| Problem | Module Name | Description |
| :--- | :--- | :--- |
| 2-to-1 multiplexer | `mux2to1` | 1-bit 2-to-1 mux |
| 2-to-1 bus multiplexer | `mux2to1v` | 100-bit wide 2-to-1 mux |
| 9-to-1 multiplexer | `mux9to1v` | 16-bit wide 9-to-1 mux with default output |

### Arithmetic Circuits (7 Problems)
| Problem | Module Name | Description |
| :--- | :--- | :--- |
| Half adder | `hadd` | 1-bit half adder |
| Full adder | `fadd` | 1-bit full adder |
| 3-bit binary adder | `adder3` | 3-bit ripple-carry adder with carry-out vector |
| Adder | `Exams/m2014 q4j` | 4-bit binary adder with 5-bit sum |
| Signed addition overflow | `Exams/ece241 2014 q1c` | 8-bit two's complement adder with overflow detection |
| 100-bit binary adder | `adder100` | 100-bit binary adder with carry-in and carry-out |
| 4-digit BCD adder | `bcdadd4` | 4-digit BCD adder instantiating `bcd_fadd` |

### Karnaugh Map to Circuit (8 Problems)
| Problem | Module Name | Description |
| :--- | :--- | :--- |
| 3-variable | `kmap1` | Simplified 3-variable OR expression |
| 4-variable | `kmap2` | Minimized 4-variable SOP logic |
| 4-variable | `kmap3` | 4-variable K-map with don't-care conditions |
| 4-variable | `kmap4` | 4-variable checkerboard XOR parity function |
| Minimum SOP and POS | `Exams/ece241 2013 q2` | Dual minimal SOP and POS forms with don't-cares |
| Karnaugh map | `Exams/m2014 q3` | 4-variable K-map simplification |
| Karnaugh map | `Exams/2012 q1g` | 4-variable K-map simplification |
| K-map implemented with a multiplexer | `Exams/ece241 2014 q3` | 4-to-1 multiplexer data inputs derived from K-map |

---

## 4. Circuits — Sequential Logic (49 Problems Covered)

### Latches and Flip-Flops (18 Problems)
| Problem | Module Name | Description |
| :--- | :--- | :--- |
| D flip-flop | `dff` | Positive-edge-triggered 1-bit DFF |
| D flip-flops | `dff8` | 8-bit positive-edge-triggered register |
| DFF with reset | `dff8r` | 8-bit DFF with active-high synchronous reset |
| DFF with reset value | `dff8p` | Negative-edge DFF resetting to `8'h34` |
| DFF with asynchronous reset | `dff8ar` | 8-bit DFF with active-high asynchronous reset |
| DFF with byte enable | `dff16e` | 16-bit DFF with active-low sync reset and byte enables |
| D Latch | `Exams/m2014 q4a` | Level-sensitive transparent D latch |
| DFF | `Exams/m2014 q4b` | DFF with asynchronous reset |
| DFF | `Exams/m2014 q4c` | DFF with synchronous reset |
| DFF+gate | `Exams/m2014 q4d` | DFF with XOR feedback |
| Mux and DFF | `Mt2015 muxdff` | Single-bit LFSR/shift register stage |
| Mux and DFF | `Exams/2014 q4a` | Shift register stage with load and enable |
| DFFs and gates | `Exams/ece241 2014 q4` | Three-DFF sequential logic circuit |
| Create circuit from truth table | `Exams/ece241 2013 q7` | JK flip-flop behavioral implementation |
| Detect an edge | `edgedetect` | 8-bit positive-edge detector |
| Detect both edges | `edgedetect2` | 8-bit dual-edge detector |
| Edge capture register | `edgecapture` | 32-bit sticky negative-edge capture register |
| Dual-edge triggered flip-flop | `dualedge` | Synthesizable dual-edge DFF using two flip-flops |

### Counters (8 Problems)
| Problem | Module Name | Description |
| :--- | :--- | :--- |
| Four-bit binary counter | `count15` | 4-bit free-running binary counter (0–15) |
| Decade counter | `count10` | Modulo-10 BCD counter (0–9) |
| Decade counter again | `count1to10` | Decade counter counting from 1 to 10 |
| Slow decade counter | `countslow` | Decade counter with `slowena` clock enable |
| Counter 1-12 | `Exams/ece241 2014 q7a` | 1-to-12 counter built around `count4` |
| Counter 1000 | `Exams/ece241 2014 q7b` | 1 Hz pulse divider from 1 kHz clock using `bcdcount` |
| 4-digit decimal counter | `countbcd` | 4-digit (0000–9999) BCD counter with carry enables |
| 12-hour clock | `count_clock` | BCD 12-hour AM/PM clock (`hh:mm:ss`) |

### Shift Registers (8 Problems Covered)
| Problem | Module Name | Description |
| :--- | :--- | :--- |
| 4-bit shift register | `shift4` | Right-shift register with async reset, load, and enable |
| Left/right rotator | `rotate100` | 100-bit bidirectional barrel rotator |
| Left/right arithmetic shift by 1 or 8 | `shift18` | 64-bit arithmetic/logical shifter |
| 5-bit LFSR | `lfsr5` | 5-bit Galois LFSR with taps at bits 5 and 3 |
| 3-bit LFSR | `Mt2015 lfsr` | 3-bit Fibonacci/Galois LFSR with load control |
| 32-bit LFSR | `lfsr32` | 32-bit maximal-length Galois LFSR |
| Shift register | `Exams/m2014 q4k` | 4-bit serial-in serial-out shift register |
| Shift register | `Exams/2014 q4b` | 4-bit universal shift register using `MUXDFF` |

### Finite State Machines (15 Problems Covered)
| Problem | Module Name | Description |
| :--- | :--- | :--- |
| Simple FSM 1 (async reset) | `fsm1` | 2-state Moore machine with asynchronous reset |
| Simple FSM 1 (sync reset) | `fsm1s` | 2-state Moore machine with synchronous reset |
| Simple FSM 2 (async reset) | `fsm2` | 2-state JK-style Moore FSM with async reset |
| Simple FSM 2 (sync reset) | `fsm2s` | 2-state JK-style Moore FSM with sync reset |
| Simple state transitions 3 | `fsm3comb` | Combinational next-state logic for 4-state Moore FSM |
| Simple one-hot state transitions 3 | `fsm3onehot` | One-hot combinational transition equations |
| Simple FSM 3 (async reset) | `fsm3` | Complete 4-state Moore FSM with async reset |
| Simple FSM 3 (sync reset) | `fsm3s` | Complete 4-state Moore FSM with sync reset |
| Design a Mealy FSM | `Exams/ece241 2013 q8` | Overlapping `101` serial sequence detector |
| Serial two's complementer (Mealy) | `Exams/ece241 2014 q5b` | LSB-first serial two's complementer |
| Lemmings 1 | `lemmings1` | 2-state left/right walking controller |
| Lemmings 2 | `lemmings2` | 4-state walking and falling controller |
| Lemmings 3 | `lemmings3` | 6-state walking, falling, and digging controller |
| Lemmings 4 | `lemmings4` | 7-state controller with 20-cycle fall splatter state |
| One-hot FSM | `fsm_onehot` | 10-state one-hot next-state and output logic |

---

## 5. Verification: Writing Testbenches (5 Problems)

| Problem | Module Name | Description |
| :--- | :--- | :--- |
| Clock | `Tb/clock` | Generates a 10 ps period clock (`#5` half-period) |
| Testbench1 | `Tb/tb1` | Generates timed stimulus pulses on outputs `A` and `B` |
| AND gate | `Tb/and` | Exhaustive 2-bit input stimulus (`00` to `11`) for `andgate` |
| Testbench2 | `Tb/tb2` | Clocked stimulus generator for module `q7` |
| T flip-flop | `Tb/tff` | Reset sequence and toggle verification for `tff` |

---

## Tools & Compatibility

* **HDL Standard:** Verilog-2001 (`IEEE 1364-2001`)
* **Simulators:** Verified for compatibility with HDLBits online judge, Vivado Simulator (XSim), Icarus Verilog (`iverilog`), and ModelSim/QuestaSim.
