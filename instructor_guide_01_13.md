# Instructor Guide — Lesson 1.13: Persistent Storage

## Purpose
Build a correct beginner-to-professional model of nonvolatile storage, filesystems, durability, and recovery before databases and production deployment.

## Suggested schedule
- Concepts and worked trace: 75–90 minutes
- Interactive laboratories: 60–75 minutes
- Windows observation: 30–45 minutes
- Deliberate practice and quiz: 45 minutes
- Assignment: 3–5 hours

## Required distinctions
Students must distinguish persistence from durability, replication from backup, filesystem consistency from application correctness, and deletion from verified erasure.

## Assessment indicators
A passing submission traces all layers, states assumptions, defines RPO/RTO, handles disk-full and partial-write failures, and includes a restore test. Reject claims that RAID is backup or that a returned write always proves power-loss durability.

## Answer indicators
- 4 KiB allocation: 1→4096; 4096→4096; 4097→8192; 10000→12288 bytes, before metadata.
- A strong write trace names application, runtime, OS cache, filesystem, driver, controller, and medium.
- A strong recovery design separates failure domains and tests restoration, not merely backup creation.

## Remediation
1. Rebuild the seven-layer write diagram.
2. Inject failure after every boundary.
3. Calculate allocation overhead.
4. Compare backup, snapshot, replication, and RAID.
5. Reattempt the quiz and revise the assignment.

## Safety
Do not ask learners to format, partition, repair, encrypt, optimize, or securely erase a real drive. Use observation and disposable course files only.
