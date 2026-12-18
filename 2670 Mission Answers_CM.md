# ISA Design Project - M-12

**Student Name:** Christian Miles  
**GitHub Username:** christianmiles9812  
**Repository:** https://github.com/christianmiles9812/2670_Mission  
**Semester:** Fall 2026

---

# Mission 01 - The Contract

**Date completed:** December 18, 2026

## Deliverables

### 1. M-12 Design Brief

The M-12 is a computer with 12-bit instructions and 12-bit signed data values using two's complement. It must have between 4 and 8 general-purpose registers and at least 256 memory addresses. It must be able to find the larger of two numbers, add 8 values in an array, count down from 7 to 0, and find the absolute value of a signed number.

### 2. ISA vs. Implementation

An ISA is the set of instructions and rules that a computer follows. It explains what instructions do without describing exactly how the hardware is built. An implementation is the actual hardware design that carries out those instructions. For example, two different processors can use the same ISA but have different internal designs, speeds, and performance.

### 3. Target Program Capabilities

| Target program | Required capabilities |
|---|---|
| max(a, b) | Compare two values and choose the larger one. |
| sum_array | Read memory, add values, and repeat the process using a loop. |
| countdown | Subtract one, check the value, and use a loop. |
| abs_value | Check whether a number is negative and change its sign if needed. |

## Experiment - Constraint Change

**What changed:** The instruction word shrinks from 12 bits to 8 bits.

**What I expected:**

I expected reducing the instruction size from 12 bits to 8 bits to make the design more limited. There would be less room for operation codes, registers, and memory addresses.

**What actually happened:**

The smaller instruction size made programs harder to design. The sum_array program would be especially difficult because it needs memory access, addition, and looping. Some instructions would not have enough bits to hold all the information they need.

**What I changed / interpretation:**

I would keep the 12-bit instruction size because it gives the machine more room for different operations and addresses. This shows why choosing a word size is important when designing a computer.

## Comprehension Questions

**1. Why does the ISA deliberately leave out how the hardware works?**

It leaves out hardware details so different computers can follow the same instructions even if they are built differently.

**2. Can two different instruction sets run on the same physical machine? Explain.**

Yes. A physical machine can support different instruction sets through different processors, software translation, or emulation.

**3. What is the most demanding capability in the four target programs, and why?**

I think sum_array is the most demanding because it needs to access multiple memory locations, add the values together, and repeat the process using a loop.

---

# Mission 02 - Choose Your Operand Style

**Date completed:** December 18, 2026

## Deliverables

### 1. Operand Style Chosen

I chose the **two-address operand style** for the M-12.

### 2. Show `c = a + b`

```asm
LOAD R0, [a]
LOAD R1, [b]
ADD R0, R1
STORE [c], R0
```

R0 holds the value of a, R1 holds the value of b, and the result is stored in c.

### 3. max(a, b) Program

```asm
LOAD R0, [a]
LOAD R1, [b]
CMP R0, R1
JGE A_WINS
MOV R0, R1
JMP DONE

A_WINS:
; R0 already contains the larger value

DONE:
STORE [result], R0
```

### 4. Operand Style Table

| Operand style I chose | Why |
|---|---|
| Two-address | It gives me a good balance between instruction size and the number of instructions needed. It works well with the 12-bit instruction limit and makes arithmetic and comparisons easier to write. |

## Experiment - Constraint Change

**What changed:** I had to use the opposite operand style, which is three-address load/store.

**What I expected:**

I expected three-address instructions to make programs shorter because they can use separate destination and source registers. However, I thought they might need more bits to encode each instruction.

**What actually happened:**

Using three-address instructions, `max(a, b)` becomes:

```asm
LOAD R0, [a]
LOAD R1, [b]
CMP R2, R0, R1
MOV R3, R0
JLT CHECK_B
MOV R3, R1

CHECK_B:
STORE [result], R3
```

Three-address instructions make operations more flexible, but they require more register fields and encoding space than two-address instructions.

**My interpretation:**

If the instruction word were only 8 bits, I would choose two-address instructions. They require fewer bits to identify the operands, leaving more room for the operation itself.

## Comprehension Questions

**1. Why do fewer operands mean shorter instructions but more instructions per program?**

Fewer operands mean less information needs to fit into each instruction. However, the program may need extra instructions to move values around and complete operations.

**2. Why do three-address machines usually separate load/store from arithmetic?**

It keeps arithmetic operations focused on registers instead of memory. This makes instructions easier to organize and allows the processor to handle memory separately.

**3. Which operand style would make sum_array most painful, and why?**

Stack-based instructions would make sum_array more difficult because values must be pushed and popped in the correct order. This can make tracking array values and the running total harder.

---

# Mission 03 - The Encoding Budget

**Date completed:** December 18, 2026

## Deliverables

### 1. Instruction Formats

The M-12 uses 12-bit instruction words. It uses different formats depending on the instruction.

**Register Format (R-type)**

```text
Bits:   11-8    7-6    5-4    3-0
        Opcode  Rdest  Rsrc   Unused
        4 bits  2 bits 2 bits 4 bits
```

This format is used for register operations such as ADD, SUB, CMP, and MOV.

**Immediate Format (I-type)**

```text
Bits:   11-8    7-6    5-0
        Opcode  Reg    Immediate
        4 bits  2 bits 6 bits
```

This format allows a register to use a small immediate value from -32 to 31.

**Memory Format (M-type)**

```text
First word:
Bits:   11-8    7-6    5-0
        Opcode  Reg    Extension marker

Second word:
Bits:   11-8    7-0
        Unused  Address
        4 bits  8 bits
```

This format uses two 12-bit words so the machine can access all 

# Mission 03 - The Encoding Budget

**Date completed:** December 18, 2026

## Deliverables

### 1. Instruction Formats

The M-12 uses 12-bit instruction words. It uses different formats depending on the instruction.

**Register Format (R-type)**

```text
Bits:   11-8    7-6    5-4    3-0
        Opcode  Rdest  Rsrc   Unused
        4 bits  2 bits 2 bits 4 bits
```

This format is used for register operations such as ADD, SUB, CMP, and MOV.

**Immediate Format (I-type)**

```text
Bits:   11-8    7-6    5-0
        Opcode  Reg    Immediate
        4 bits  2 bits 6 bits
```

This format allows a register to use a small immediate value from -32 to 31.

**Memory Format (M-type)**

```text
First word:
Bits:   11-8    7-6    5-0
        Opcode  Reg    Extension marker

Second word:
Bits:   11-8    7-0
        Unused  Address
        4 bits  8 bits
```

This format uses two 12-bit words so the machine can access all 256 memory addresses.

**Jump Format (J-type)**

```text
First word:
Bits:   11-8    7-0
        Opcode  Unused

Second word:
Bits:   11-8    7-0
        Unused  Address
```

This format allows jumps to any of the 256 memory addresses.

### 2. Opcode Table

| Mnemonic | Operation | Format | Opcode (binary) | Notes |
|---|---|---|---|---|
| ADD | Add source to destination | R | 0000 | Rdest = Rdest + Rsrc |
| SUB | Subtract source from destination | R | 0001 | Rdest = Rdest - Rsrc |
| CMP | Compare two registers | R | 0010 | Updates comparison flags |
| MOV | Copy one register to another | R | 0011 | Rdest = Rsrc |
| LOADI | Load immediate value | I | 0100 | Loads a small value |
| LOAD | Load from memory | M | 0101 | Uses an 8-bit address |
| STORE | Store to memory | M | 0110 | Uses an 8-bit address |
| JMP | Jump to address | J | 0111 | Unconditional jump |
| JGE | Jump if greater or equal | J | 1000 | Uses comparison flags |
| JLT | Jump if less than | J | 1001 | Uses comparison flags |
| HALT | Stop execution | R | 1010 | Stops the program |

### 3. Encoding Questions

**a. What is the largest immediate value your format can encode?**

The immediate format uses 6 bits, so it can represent signed values from -32 to 31.

**b. How many operations could you support if you removed one register bit? Why did you choose the split you chose?**

The 4-bit opcode supports 16 different operations. Removing one register bit would give another bit to the opcode, allowing 32 possible operations. I chose the current split because four registers are enough for the M-12 and the 4-bit opcode gives room for different instructions.

**c. Did Mission 02's operand decision have to change to fit 12 bits? What changed and why?**

No, I kept the two-address style. I used different instruction formats to fit register operations, immediate values, and memory addresses into the 12-bit instruction size.

## Experiment - Constraint Change

**What changed:** The register field grows from 2 bits to 3 bits.

**What I expected:**

I expected the larger register field to reduce the space available for the opcode or immediate values.

**What actually happened:**

The register format would need 3 bits for the destination and another 3 bits for the source. This uses 2 more bits than before, leaving fewer bits for other information.

**My interpretation:**

Encoding is a trade-off because every bit has a purpose. Giving more bits to registers means fewer bits are available for operations, addresses, or immediate values.

## Comprehension Questions

**1. Why do real ISAs use multiple instruction formats instead of one?**

Different instructions need different information. Multiple formats allow instructions to use the bits they need without wasting space.

**2. What is the advantage of keeping fields in the same bit position in every format?**

It makes instructions easier for the processor to decode because it can find important information in predictable locations.

**3. Why would fixed-length instructions be easier to fetch and decode than variable-length ones?**

Fixed-length instructions are easier to fetch because the processor knows exactly how many bits to read for each instruction.

# Mission 04 - Registers

**Date completed:** December 18, 2026

## Deliverables

### 1. Register Table

| Number | Name | Purpose | Special behavior |
|---|---|---|---|
| 0 | R0 | General calculations and results | None |
| 1 | R1 | Holds values for calculations | None |
| 2 | R2 | Holds memory addresses and counters | None |
| 3 | R3 | Temporary storage | None |

### 2. Register Count

The M-12 has 4 general-purpose registers. I chose 4 because the instruction format uses 2 bits to identify a register, which supports exactly four registers. This keeps the instruction format simple while meeting the project requirements.

### 3. Hard-Wired Zero Register

The M-12 does not have a hard-wired zero register. All four registers can be used for normal calculations. A zero value can be loaded when needed using an immediate instruction.

### 4. Special-Purpose Registers

| Register | Purpose |
|---|---|
| PC (Program Counter) | Holds the address of the next instruction. |
| IR (Instruction Register) | Holds the instruction currently being executed. |
| MAR (Memory Address Register) | Holds the memory address being accessed. |
| MDR (Memory Data Register) | Holds data being read from or written to memory. |
| FLAGS | Stores comparison results used by conditional branches. |

The PC and FLAGS are important for loops and conditional instructions. The M-12 does not need a stack pointer or link register because the required programs do not need subroutine calls.

## Experiment - Constraint Change

**What changed:** The register count drops to 4.

**What I expected:**

I expected having fewer registers to make programs
What actually happened:

The M-12 already uses four general-purpose registers, so the design did not need to change. However, programs like sum_array may need to reuse registers more often to keep track of the array address, counter, and running total.

My interpretation:

Four registers are enough for the required programs, but having more registers would make some operations easier. Modern CPUs use more registers because they help programs work with more values without constantly accessing memory.

Comprehension Questions

1. Why does "move" become "add with zero" if you have a zero register?

If a machine has a register that always contains zero, it can copy a value by adding that zero to the source register.

2. Why must the program counter be accessible to the control-flow instructions?

The program counter tells the computer which instruction comes next. Branches and jumps need to change it so the program can move to a different instruction.

3. What is the cost of saving many registers during a subroutine call?

Saving many registers takes extra instructions and memory space. It can also make the program slower because the registers must be restored when the subroutine finishes.


# Mission 05 - Addressing Modes

**Date completed:** December 18, 2026

## Deliverables

### 1. Addressing Modes

| Mode | Syntax example | Effective address calculation | Used for |
|---|---|---|---|
| Direct | `LOAD R0, [100]` | Uses the memory address written in the instruction's extension word. | Accessing a known memory location. |
| Register-indirect | `LOADR R0, [R1+0]` | Adds the signed offset to the address stored in R1. | Accessing arrays and moving through memory. |

Register-indirect offsets are 6-bit signed values. The resulting memory address is 8 bits, allowing access to all 256 memory locations.

### 2. Accessing an Array

If an array starts at address stored in R1, the M-12 can access its elements using register-indirect addressing.

Example instructions for adding 8 values:

```asm
LOADI R0, 0       ; Running total
LOADI R1, 100     ; Array starting address
LOADI R2, 8       ; Number of values

LOOP:
LOADR R3, [R1+0]  ; Read current array value
ADD R0, R3        ; Add it to the total
ADDI R1, 1        ; Move to next memory address
ADDI R2, -1       ; Decrease counter
CMP R2, R2        ; Check counter against zero
JGT LOOP          ; Repeat while counter is positive

STORE [200], R0   ; Save final total
```

### 3. Why I Did Not Choose Other Modes

I chose direct and register-indirect addressing because they cover both fixed memory locations and arrays. Immediate addressing is useful for small values, but it does not access memory. More complicated addressing modes would use extra instruction bits and make the design harder to manage.

### 4. Adding 8 Values

The M-12 supports a loop over memory, so it does not need eight separate copies of the same instructions. Register-indirect addressing allows the program to move through consecutive memory locations while keeping a running total.

## Experiment - Constraint Change

**What changed:** The only addressing mode becomes direct addressing.

**What I expected:**

I expected accessing individual memory locations to remain possible, but working with arrays would become more difficult.

**What actually happened:**

The sum_array program became harder because each memory address would need to be written directly into an instruction. The program could not easily move through consecutive addresses using a register.

**My interpretation:**

Direct addressing is useful for fixed locations, but register-indirect addressing is better for arrays and loops. It allows the program to calculate memory locations instead of needing a separate instruction for every address.

## Comprehension Questions

**1. What is the difference between immediate and direct addressing?**

Immediate addressing puts the actual value inside the instruction. Direct addressing gives the memory address where the value is stored.

**2. Why is register-indirect addressing useful for arrays?**

It allows a register to hold the starting address and then access different array elements by changing the offset or register value.

**3. Why is PC-relative addressing important for code that can be loaded anywhere in memory?**

It allows branches to use an address relative to the current program counter. This means the program can be loaded into different memory locations without changing every branch address.

# Mission 06 - Control Flow

**Date completed:** December 18, 2026

## Deliverables

### 1. Branch Mechanism

The M-12 uses flags set by the ALU after a comparison. The CMP instruction compares two registers and updates the FLAGS register. Conditional branch instructions check those flags to decide whether to jump.

The main flags are:
- Z (Zero): Set when the compared values are equal.
- N (Negative): Set when the result is negative.
- P (Positive): Set when the result is positive.

### 2. Control-Flow Instruction Table

| Mnemonic | Operation | Format | Opcode | Condition |
|---|---|---|---|---|
| JMP | Jump to an address | J | 0111 | Always |
| JGE | Jump to an address | J | 1000 | Negative flag is clear |
| JLT | Jump to an address | J | 1001 | Negative flag is set |
| HALT | Stop execution | R | 1010 | Always |

### 3. Countdown Program

This program starts at 7 and counts down to 0. It uses R0 for the counter, R1 for zero, and R2 for one.

```asm
LOADI R0, 7
LOADI R1, 0
LOADI R2, 1

LOOP:
STORE [200], R0
SUB R0, R2
CMP R0, R1
JGE LOOP

HALT
```

The program stores each countdown value at memory address 200. After reaching zero, it subtracts one more time, checks the result, and exits when the value becomes negative.

### 4. Subroutine Calls

The M-12 does not currently support subroutine calls. The four required programs can be completed using normal instructions, loops, and branches, so a link register is not necessary.

## Experiment - Constraint Change

**What changed:** The branch mechanism changes from ALU flags to comparing two registers directly inside the branch instruction.

**What I expected:**

I expected direct register comparisons to make branch instructions easier to understand because the comparison would happen inside the branch itself.

**What actually happened:**

The branch instruction would need to identify two registers in addition to the destination address. This would require more bits and make the 12-bit instruction format harder to manage.

**My interpretation:**

Using ALU flags keeps branch instructions smaller because the comparison happens separately. This saves instruction space, although it requires the FLAGS register to store the comparison results.

## Comprehension Questions

**1. Why does a loop require at least one backward branch?**

A loop needs a backward branch so the computer can return to an earlier instruction and repeat the same operations.

**2. What is the difference between a jump and a branch?**

A jump always changes the program counter to another address. A branch only changes the program counter when a certain condition is true.

**3. Why is a link register or return-address stack necessary for calls?**

A link register or return-address stack saves where the program should return after a subroutine finishes. Without it, the computer would not know where to continue.

# Mission 07 - The Assembler

**Date completed:** December 18, 2026

## Deliverables

### 1. Assembly Syntax Rules

| Element | Syntax rule | Example |
|---|---|---|
| Instructions | Use an uppercase mnemonic followed by operands separated by commas. | `ADD R0, R1` |
| Registers | General-purpose registers use R followed by a number from 0 to 3. | `R0` |
| Immediates | Immediate values use a number without brackets. | `LOADI R0, 7` |
| Labels | Labels use uppercase names followed by a colon. | `LOOP:` |
| Comments | Comments begin with a semicolon. | `; Count down` |

### 2. Data Directives

The assembler supports the `.WORD` directive. It places a 12-bit value into one memory location.

Example:

```asm
.WORD 7
.WORD -3
.WORD 25
```

Each value takes up one 12-bit memory word.

### 3. Two-Pass Assembler Algorithm

**Pass 1:**

The assembler reads the entire program and records every label and its memory address. It also keeps track of how much memory each instruction uses.

**Pass 2:**

The assembler reads the program again and converts each mnemonic into its correct binary instruction. It uses the label table to replace labels with their correct addresses. It then checks that the instructions and values fit within the allowed bit sizes.

### 4. Forward Reference Example

```asm
START:
LOADI R0, 7
CMP R0, R1
JGE FINISH
JMP START

FINISH:
HALT
```

The instruction `JGE FINISH` refers to a label that appears later in the program.

During Pass 1, the assembler records the address of `FINISH`. During Pass 2, it replaces `FINISH` with that address when encoding the branch instruction.

## Experiment - Constraint Change

**What changed:** The assembler becomes one-pass instead of two-pass.

**What I expected:**

I expected a one-pass assembler to be simpler and faster because it only reads the program once. However, I thought forward references would become more difficult.

**What actually happened:**

The assembler would not know the address of `FINISH` when it first encounters the branch. It would need to remember the unfinished instruction and return to fix its address later.

**My interpretation:**

Two-pass assembly makes label resolution easier because all labels are recorded before instructions are encoded. A one-pass assembler needs extra work to handle forward references.

## Comprehension Questions

**1. Why are two passes the classic solution for label resolution?**

Two passes allow the assembler to find every label first and then replace labels with their correct addresses when encoding instructions.

**2. What is the difference between an instruction mnemonic and a data directive?**

An instruction mnemonic tells the processor to perform an operation. A data directive tells the assembler to place data into memory.

**3. What should the assembler do when it sees an opcode that is not in your opcode table?**

It should report an error and stop assembling the program instead of creating an invalid machine instruction.

# Mission 08 - Validation

**Date completed:** December 18, 2026  
**Final checkpoint passed:** Yes

## Deliverables

### 1. Countdown Program

The countdown program starts at 7 and counts down to 0. It stores each value in memory address 200 and uses a conditional branch to repeat the loop.

```asm
LOADI R0, 7
LOADI R1, 0
LOADI R2, 1

LOOP:
STORE [200], R0
SUB R0, R2
CMP R0, R1
JGE LOOP
HALT
```

### 2. Hand Assembly

The program starts at memory address 0.

| Address | Assembly | Machine code (binary) | Machine code (hex) |
|---|---|---|---|
| 0 | LOADI R0, 7 | 010000000111 | 407 |
| 1 | LOADI R1, 0 | 010001000000 | 440 |
| 2 | LOADI R2, 1 | 010010000001 | 481 |
| 3 | STORE [200], R0 | 011000000000 | 600 |
| 4 | Address extension (200) | 000011001000 | 0C8 |
| 5 | SUB R0, R2 | 000100100000 | 120 |
| 6 | CMP R0, R1 | 001000010000 | 210 |
| 7 | JGE LOOP | 100000000000 | 800 |
| 8 | Address extension (3) | 000000000011 | 003 |
| 9 | HALT | 101000000000 | A00 |

The STORE and JGE instructions use a second 12-bit word to hold their full 8-bit memory address or branch target.

### 3. Hand Execution

The following table shows the first six instructions executed.

| Step | PC | Instruction executed | Registers changed | Memory changed | Notes |
|---|---|---|---|---|---|
| 1 | 0 | LOADI R0, 7 | R0 = 7 | None | Loads the starting value. |
| 2 | 1 | LOADI R1, 0 | R1 = 0 | None | Loads zero for comparison. |
| 3 | 2 | LOADI R2, 1 | R2 = 1 | None | Loads the decrement value. |
| 4 | 3 | STORE [200], R0 | None | Memory[200] = 7 | Stores the starting number. |
| 5 | 5 | SUB R0, R2 | R0 = 6 | None | Decreases the counter. |
| 6 | 6 | CMP R0, R1 | FLAGS = Positive | None | Compares 6 with 0. |

The program then executes JGE and jumps back to address 3 because the counter is still greater than or equal to zero. This repeats until the counter becomes negative.

### 4. Final Result

The program stores the countdown values from 7 through 0 in memory. After processing zero, the counter becomes negative, the branch condition fails, and the program reaches HALT. The final result matches the expected countdown behavior.

## Consistency Checklist

- [x] Every mnemonic used appears in the Mission 03 opcode table.
- [x] Every register used appears in the Mission 04 register table.
- [x] Every addressing mode used appears in the Mission 05 table.
- [x] Every branch condition used appears in the Mission 06 table.
- [x] Machine code follows the Mission 03 instruction formats.
- [x] The hand execution reaches the correct result.

## Experiment - Final Constraint Change

**What changed:** A fifth target program is added: `count_ones(x)`, which counts the number of 1 bits in a 12-bit value.

**What I expected:**

I expected the M-12 to need additional instructions to work with individual bits. It would need a way to check bits and shift values.

**What actually happened:**

The current instruction set does not include bitwise AND or shift instructions. I would need to add these operations to support an efficient count_ones program.

**My interpretation:**

Designing an instruction set before knowing every possible program showed me that computers need to grow over time. New instructions can be added when programs require capabilities that the original design did not include.

## Comprehension Questions

**1. Which target program came closest to being impossible in your ISA? Why?**

The sum_array program was the most difficult because it needed memory access, register management, and looping. Register-indirect addressing helped make it possible.

**2. What is the single decision you would change if you started over?**

I would plan the instruction formats more carefully so memory addresses, registers, and operations fit together more easily.

**3. What does Turing complete mean, and is the M-12 Turing complete?**

Turing complete means a system can perform any computation that can be described by an algorithm, given enough memory and time. The M-12 has limited memory, so the current design is not strictly Turing complete. With expandable memory and the right instruction support, it could be designed to support Turing-complete computation.



# Final Reflection

## Prompt 1 - The Trade-Off Spiral

One of the biggest things I learned from this project is that every decision affects something else. My biggest challenge was working with the 12-bit instruction limit. I wanted the M-12 to have enough registers, operations, and memory access without making the instructions too complicated. I chose a two-address operand style because it gave me a good balance between instruction size and the number of instructions needed. Later, when I worked on instruction formats and addressing modes, I realized how important it was to plan where each bit would go. I also had to think about how the machine would handle loops and memory access. This showed me why real instruction sets have so many design choices. A decision that makes one part of a computer easier can make another part more difficult.

## Prompt 2 - From Lecture to Design

Before this project, I understood that processors use instructions to perform operations, and that registers and memory are important parts of a computer. However, I did not realize how much planning goes into designing the instructions themselves. Knowing what an instruction does is different from deciding how to represent it using a limited number of bits. The register count, opcode size, addressing modes, and branch instructions all had to work together. I also learned that assembly language is only one part of the process. The assembler needs rules for turning instructions into machine code and resolving labels. This project helped me understand how the topics from class connect when building an actual instruction set.

## Prompt 3 - The Honest Limitation

Since I only designed the M-12 on paper, there could still be problems that I would not notice without testing it on real hardware or in a simulator. For example, some instruction formats might not work exactly as expected, or certain operations could create problems with memory access and program execution. A simulator would help identify errors in the instruction encoding, register behavior, and branching. Building the actual machine would also show how well the different parts work together and whether the design performs as expected. Even though I did not physically build the M-12, this project gave me a better understanding of how much planning goes into designing a processor and its instruction set.