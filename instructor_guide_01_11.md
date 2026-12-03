# Instructor Guide — Lesson 1.11: Machine Instructions and Programs

## Purpose
Move learners from the fetch–decode–execute cycle to a precise model of encoded instructions, assembly, translation tools, executable files, and running processes.

## Prerequisites
Lessons 1.1–1.10, especially binary, Boolean logic, CPU components, registers, flags, and the instruction cycle.

## Suggested pacing
- Concept instruction: 80–100 minutes
- Encoder/decoder and assembler lab: 60–80 minutes
- Windows observation and deliberate practice: 35–50 minutes
- Quiz: 15 minutes
- Assignment: 3–5 hours

## Non-negotiable distinctions
Students must distinguish:
1. ISA from microarchitecture.
2. Opcode from operand.
3. Value from address.
4. Source code from assembly and machine code.
5. Object file from executable.
6. Executable file from process.
7. Compiler, assembler, linker, loader, interpreter, and JIT.

## Teaching ISA limitations
The simulator has four 8-bit registers, 16-bit fixed instructions, direct 8-bit addresses, separate JavaScript-held program/data structures, simplified flags, no stack, no privilege modes, and a teaching OUT instruction. Do not imply that it duplicates x86-64 or Arm.

## Formative checks
Ask students to narrate each instruction using: operation, operand location, pre-state, post-state, flags, and next PC. Do not accept “the CPU understands the code” without naming the representation and translation boundary.

## Answer indicators
- `LDI R3,25` = `0001 11 00 00011001` = `0x1C19`.
- `ADD R2,R1` = `0011 10 01 00000000` = `0x3900`.
- MOV copies; it does not inherently clear the source.
- Undefined label is assembly/symbol resolution; missing external symbol can be a link failure.
- An infinite loop may be validly encoded but violate termination requirements.

## Mastery
Quiz at least 80%; assignment at least 80/100; every executed instruction correctly encoded; complete trace; no major representation-layer confusion.

## Remediation
Return to one instruction. Color fields, decode them, predict state, step once, and reconcile differences. Then use two instructions, a branch, and finally the complete program.

## Academic integrity
Students may compare traces, but submitted encodings, state tables, and explanations must be individually produced unless collaboration is explicitly assigned.
