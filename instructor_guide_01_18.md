# Instructor Guide — Lesson 1.18: Guided Computer-Systems Laboratory

## Purpose
This cumulative laboratory assesses whether students can integrate Lessons 1.1–1.17 into a causal system model. It is not primarily a recall exercise.

## Recommended schedule
- Preparation and predictions: 30–45 minutes
- Stations A–D: 90–120 minutes
- Stations E–H: 90–120 minutes
- Windows evidence collection: 45–60 minutes
- Report and revision: 90–150 minutes

## Required evidence
1. Boundary/data-flow diagram.
2. Correct UTF-8 analysis of the assigned text.
3. Volatile-to-persistent state timeline.
4. CPU abstraction labeled as simplified.
5. Cache and I/O experiments with controlled variables.
6. Windows commands, output, timestamps, and interpretation.
7. Incident hypotheses with discriminating evidence.
8. Limitations and unknowns.

## Scoring rules
Use the embedded 100-point rubric. Require 80 points, completion of every station, and 80% on the readiness check. Do not award mastery when a student fabricates observations, treats a successful save as proof of permanent safety, or assigns every action to the CPU.

## Key answer indicators
- Input/output depend on the selected boundary.
- Unicode code points and UTF-8 bytes are different layers of representation.
- `Hello, CPU ✓` contains a non-ASCII check mark represented by multiple UTF-8 bytes.
- Unsaved state is primarily volatile process state; buffers may exist at several layers during saving.
- Reopening is evidence for one path under observed conditions, not a complete durability or recovery proof.
- Exact instruction claims require architecture-specific evidence.
- Sequential access commonly benefits from spatial locality.
- Bounded queues/backpressure make overload explicit.
- Display replacement may arise from byte corruption, wrong decoding, conversion, or glyph rendering.

## Remediation
Have the student retrace one byte through one boundary at a time. For each transition require: representation, owner, precondition, possible failure, observable symptom, and evidence.

## Accessibility
Accept equivalent text descriptions for diagrams. Require keyboard-usable interactions, labeled screenshots, readable units, and text alternatives for visual evidence.
