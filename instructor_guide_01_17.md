# Instructor Guide — Lesson 1.17: Processes and Running Programs

## Purpose
Move learners from an application-as-a-file model to a lifecycle-and-resource model suitable for backend, database, container, and production reasoning.

## Required mastery
Students must distinguish program/process/thread, trace states, explain isolation and IPC, and design bounded graceful shutdown. Passing requires 80% quiz and 80/100 assignment.

## High-value misconceptions
- A PID is permanent identity.
- Multiple processes share JavaScript variables.
- One process has exactly one thread.
- Forced termination guarantees cleanup.
- More workers always increase throughput.
- Local IPC needs no security or protocol contract.

## Laboratory review
Confirm students use only recognizable user processes. Do not instruct them to stop security, service, or system processes. Ask them to show evidence of two program instances, PIDs, thread counts, handles, normal exit, and exit status.

## Assignment rubric
- Process/thread/lifecycle accuracy: 20
- IPC and backpressure: 20
- Failure recovery/shutdown: 20
- Security/isolation: 15
- Observability/operations: 15
- Clarity/tradeoffs: 10

## Strong submission indicators
Bounded worker count; structured messages; no shell-string command construction; deadlines; cancellation propagation; idempotent jobs; unique temporary paths; exit-code validation; stderr capture; backoff; metrics for queue depth, duration, failures, restarts, and saturation.

## Remediation
1. Draw executable, process, and thread separately.
2. Act out Ready/Running/Waiting with learner role cards.
3. Demonstrate two separate counters in two process boxes.
4. Trace a full pipe and blocked writer.
5. Rewrite the worker design with explicit limits and failure paths.
