# Instructor Guide — Lesson 1.9: CPU Components

## Purpose
Build an accurate component-level CPU model before the next lesson introduces the fetch–decode–execute cycle. Require precise distinctions between package, core, logical processor, ISA, microarchitecture, cycle, and instruction.

## Recommended pacing
- Reading and diagrams: 75–100 minutes
- Interactive laboratory: 45–60 minutes
- Windows observation: 30–45 minutes
- Practice and quiz: 45–60 minutes
- Assignment: 3–5 hours

## Evidence of mastery
The learner can narrate a simplified register-to-ALU-to-register operation, explain the roles of control and cache, interpret Windows core/logical-processor counts, and reject clock frequency as a complete performance model.

## Frequent misconceptions
1. A processor package is one core.
2. A logical processor is a complete extra physical core.
3. One clock cycle always completes one instruction.
4. The ALU stores application files.
5. A CPU directly executes JavaScript source.
6. Total CPU percentage proves all cores are equally busy.
7. Carry and signed overflow mean the same thing.

## Answer indicators
Quiz: 1-B, 2-A, 3-C, 4-B, 5-C, 6-A, 7-B, 8-C, 9-B, 10-D.

Performance practice: under the stated ideal averages, 3 GHz × 1.5 IPC = 4.5 billion instructions/second and 2.5 GHz × 2 IPC = 5.0 billion. The comparison requires equal instruction count and stable averages.

## Rubric enforcement
A submission cannot receive mastery if it equates ISA with microarchitecture, counts SMT contexts as full cores, or states that GHz alone determines application speed. Require explicit limitations on the teaching trace.

## Remediation
1. Rebuild the component diagram using only registers, control, ALU, cache, MMU, and RAM.
2. Narrate one movement at a time: source, path, operation, destination.
3. Repeat the ALU workbench with normal, zero, carry, and signed-overflow examples.
4. Compare per-logical-processor and total Task Manager views.
5. Reattempt the quiz with explanations for each corrected response.
