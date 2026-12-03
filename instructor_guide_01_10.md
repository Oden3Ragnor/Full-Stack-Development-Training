# Instructor Guide — Lesson 1.10: The Fetch–Decode–Execute Cycle

## Purpose
Students move from naming CPU components to tracing processor-visible state. The lesson uses a deliberately small teaching ISA so learners can reason precisely before encountering real architectures.

## Recommended sequence
1. Review PC, registers, ALU, flags, and memory from Lesson 1.9.
2. Trace the sequential program one micro-step at a time.
3. Require a written before/after table before using Run.
4. Add the countdown program and focus on CMP, Z, JZ, and JMP.
5. Discuss pipelines only after the sequential architectural model is stable.

## Important qualifications
- The instruction register and five phases are pedagogical abstractions.
- Real CPUs use caches, queues, prediction, speculative execution, variable latencies, and implementation-specific pipelines.
- Assembly syntax and flag behavior differ by ISA.
- Do not imply that every instruction accesses RAM or takes one clock.

## Assessment indicators
A mastery-level response identifies exact state changes, distinguishes execute from commit/write-back, and treats the PC as controlled state rather than a counter that always increments. The student must state assumptions about instruction size and branch semantics.

## Assignment answer outline
With memory[20]=memory[21], CMP produces zero, Z becomes 1, JZ transfers to address 6, and ADD/STORE are skipped. With unequal inputs, Z remains 0, execution falls through to ADD and STORE. Accept other initial values when the trace is internally consistent.

## Remediation
Use only `LOAD R0,[20]`, `ADD R0,3`, `STORE [21],R0`, `HALT`. Ask after each phase: What was read? What was interpreted? What changed? What did not change? What address is next?

## Extension
Ask advanced students to compare architectural state with speculative microarchitectural state and explain why precise exceptions require controlled retirement.
