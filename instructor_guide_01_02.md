# Instructor Guide — Lesson 1.2: Hardware and Software

## Purpose
This lesson separates physical machinery, encoded instructions, persistent representations, and running activity. It establishes the layer/interface model used later for browsers, APIs, databases, containers, and distributed systems.

## Prerequisite evidence
The learner should be able to define computer, data, instruction, state, input, output, and system boundary from Lesson 1.1.

## Recommended pacing
- Reading and layer explorer: 75–90 minutes
- Windows observation laboratory: 45–60 minutes
- Practice and debugging cases: 45 minutes
- Knowledge check: 20 minutes
- Assignment: 2–3 hours outside lesson time

## Non-negotiable concepts
1. Firmware is software; the label indicates placement and role.
2. CPU, RAM, and persistent storage have different responsibilities.
3. A stored executable, installed application, shortcut, and running process are not equivalent.
4. Drivers implement a controlled bridge between OS interfaces and hardware-specific behavior.
5. Abstractions hide detail but do not remove lower-layer dependencies.
6. Troubleshooting begins with evidence and boundaries, not destructive changes.

## Oral prompts
- Trace audio playback from an application to a speaker.
- Explain why deleting a shortcut normally does not uninstall software.
- Explain why a valid executable might fail on another Windows device.
- Give an example of output from one layer becoming input to another.

## Assignment scoring
Use the 100-point rubric in the lesson. Do not award mastery if the paper calls firmware hardware, treats RAM as persistent storage, or equates the executable file with the process without correction.

## Remediation
Have the learner sort examples into three dimensions: physical versus encoded; persistent versus active; general interface versus device-specific implementation. Then repeat the Notepad trace with one layer per index card.

## Safety
The laboratory is observational. Do not require driver, firmware, service, registry, startup, or Device Manager changes.
