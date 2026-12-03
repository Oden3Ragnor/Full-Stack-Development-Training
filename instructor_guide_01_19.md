# Instructor Guide — Lesson 1.19: Module Assessment

## Purpose
This is the summative assessment for Module 1. It measures integrated computer-systems reasoning across Lessons 1.1–1.18. It is not an accredited examination by itself; instructors should adapt identity, timing, accommodations, and academic-integrity procedures to their institution.

## Recommended administration
- Part A: 45 minutes, closed notes, 25 points.
- Part B: 60–90 minutes, three written responses, 30 points.
- Part C: 45–75 minutes, safe Windows observation, 20 points.
- Part D: 60 minutes, evidence-driven incident analysis, 25 points.
- Permit accessibility accommodations and additional time without lowering conceptual standards.

## Part A answer key
1 B, 2 B, 3 C, 4 D, 5 A, 6 A, 7 C, 8 B, 9 C, 10 A, 11 B, 12 A, 13 B, 14 B, 15 B, 16 A, 17 A, 18 C, 19 A, 20 B, 21 A, 22 B, 23 C, 24 A, 25 C.

## Constructed-response indicators
### B1
Strong work identifies U+0041 and U+2713 and UTF-8 bytes `41 E2 9C 93`; distinguishes abstract characters/code points from encoded bytes; explains that bytes occupy addressed memory while active and filesystem-backed storage after saving; notes encoding metadata/contract and possible failure.

### B2
Strong work orders fetch, decode, operand read, ALU execute, and write-back/retirement; explains PC and IR; mentions flags; distinguishes architectural state from pipeline, cache, prediction, or speculation.

### B3
Strong work traces upload chunks through buffers and write APIs; discusses bounded buffering/backpressure, partial writes, errors, synchronization/durability contracts, graceful shutdown, acknowledgement timing, storage capacity, backups, and restore evidence.

## Critical misconceptions
Do not award mastery when the learner materially asserts any of these without correction:
- RAM normally preserves active state after power loss.
- A filename or extension determines byte meaning by itself.
- A process is identical to its executable file.
- A successful buffered write proves durable media, replication, or backup completion.
- The CPU alone owns files, devices, permissions, and persistence.
- Retrying a non-idempotent operation is automatically safe.

## Practical investigation
Accept normal variation in process names, PIDs, memory values, allocation units, and Windows editions. Grade the interpretation, not exact numbers. A screenshot alone is not analysis. Do not require students to expose usernames or unrelated process details; allow redaction/minimization.

## Incident-analysis rubric
Award full credit when hypotheses span application, process/runtime, OS/I/O, storage, and recovery layers; each hypothesis includes discriminating evidence; containment avoids destructive actions; recovery protects evidence and verifies restored data; prevention addresses idempotency, bounded queues, durable acknowledgement contracts, storage monitoring, graceful shutdown, and tested backups.

## Mastery decision
Required: 80/100 overall, Part A ≥18, Part B ≥21, Part C ≥14, Part D ≥18, and no critical misconception. Record category weaknesses for Lesson 1.20. A learner who fails should receive a new equivalent assessment after remediation, not the same memorized objective items.
