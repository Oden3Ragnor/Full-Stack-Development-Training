# Instructor Guide — Lesson 1.16: Operating-System Responsibilities

## Purpose
Build a systems mental model before the learner studies processes in depth. The learner should stop treating Windows as only a graphical interface and should be able to assign responsibilities across application, runtime, operating system, driver, and hardware layers.

## Suggested delivery
- 75–100 minutes: concepts and diagrams
- 45–60 minutes: interactive laboratories
- 30–45 minutes: Windows observation
- 60–90 minutes: deliberate practice and knowledge check
- 2–3 hours: assignment

## Essential evidence
A proficient learner can:
1. distinguish OS, kernel, shell, service, driver, and application;
2. trace a protected request through a system-call boundary;
3. explain runnable, running, and waiting thread states;
4. explain virtual address isolation without calling paging “extra RAM”;
5. distinguish authentication from authorization;
6. diagnose errors without defaulting to administrative elevation.

## Misconceptions to correct
- The desktop is the entire operating system.
- Every process executes continuously until it finishes.
- Virtual memory creates unlimited RAM.
- A system call is simply any function call.
- Administrator privileges are a harmless debugging tool.
- A returned write always proves durable media persistence.
- A container normally includes an independent kernel.

## Assignment scoring notes
Require diagrams that show ownership and boundaries, not decorative boxes. Deduct substantially if the student assigns all behavior to “the CPU,” “Windows,” or “Node.” A passing security section must propose a dedicated least-privilege identity and must not recommend permanent administrator execution.

## Answer indicators
Quiz: 1-B, 2-A, 3-B, 4-B, 5-B, 6-B, 7-B, 8-B, 9-A, 10-B.

## Remediation
1. Trace one file read across five boxes.
2. Add a permission decision.
3. Add a wait and scheduler transition.
4. Add a virtual-to-physical mapping.
5. Repeat with a network socket.

## Mastery rule
At least 80% on the quiz, 80/100 on the assignment, all evidence checks, and no major privilege, isolation, or responsibility misconception.
