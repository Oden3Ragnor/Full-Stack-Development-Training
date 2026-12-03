# Instructor Guide — Lesson 1.15: Input and Output

## Purpose
Build a boundary-based mental model of I/O before operating systems, networking, Node.js streams, and databases are taught in depth.

## Recommended pacing
- Concept instruction and worked trace: 90–120 minutes
- Interactive laboratory: 60–90 minutes
- Windows observation: 30–45 minutes
- Practice and knowledge check: 45–60 minutes
- Assignment: 3–5 hours

## Required mastery
- Knowledge check: at least 80%
- Assignment: at least 80/100
- No unbounded request buffering
- No blind retry of ambiguous non-idempotent operations
- Correctly states the boundary when classifying input/output

## Diagnostic misconceptions
1. Input means keyboard input only.
2. Asynchronous means parallel or automatically fast.
3. One write corresponds to one packet/read.
4. A timeout proves the remote operation failed.
5. Low CPU means a service is healthy.
6. Buffering can grow without consequence.

## Key calculations
A 20 MB/s producer and 5 MB/s consumer create a 15 MB/s deficit, or approximately 900 MB in 60 seconds before overhead.

## Assignment review priorities
Require explicit owners and limits at every boundary. Look for byte limits before decoding, bounded streaming, cancellation, cleanup of partial artifacts, idempotency/deduplication, accessible status, and evidence-driven observability.

## Remediation
Have the learner model one producer, one bounded queue, and one consumer. Add a timeout, then ask whether the operation might have completed. Finally require a retry decision and evidence plan.
