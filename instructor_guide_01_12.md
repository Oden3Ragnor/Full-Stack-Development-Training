# Instructor Guide — Lesson 1.12: RAM and Memory Addresses

## Purpose
Build a correct beginner mental model of addressed working memory while explicitly marking where the model simplifies modern managed runtimes and virtual-memory systems.

## Prerequisites
Lessons 1.1–1.11, especially bits/bytes, CPU components, and machine instructions.

## Suggested pacing
- Concept instruction: 90–120 minutes
- Interactive laboratories: 45–60 minutes
- Windows observation: 25–35 minutes
- Practice and quiz: 30–45 minutes
- Assignment: 3–5 hours

## Required mastery evidence
The learner must distinguish value/name/address/reference; calculate byte ranges and array addresses; encode a 32-bit value in both endian orders; explain stack versus heap as qualified models; and distinguish virtual from physical addressing.

## Misconceptions to diagnose
1. A source variable always has one stable physical address.
2. Endianness reverses bits.
3. A page fault always means a bug or disk access.
4. Garbage collection prevents every memory leak.
5. High memory usage alone proves a leak.
6. Virtual memory is merely “extra RAM on disk.”

## Assignment scoring
Use the embedded 100-point rubric. Scores below 80 require revision. A submission with incorrect byte-order or array-range reasoning cannot pass until corrected, even if the numerical total would otherwise reach 80.

## Answer indicators
- 0xA1B2C3D4: little-endian D4 C3 B2 A1; big-endian A1 B2 C3 D4.
- Base 4096, width 8, index 13: start 4200, end 4207.
- Same virtual address in two processes can map through different page tables to different frames.
- Strong Node.js memory analysis separates managed heap, external buffers, RSS, workload growth, and retained references.

## Remediation
Return to a hand-drawn 16-byte memory table. Practice one-byte writes, four-byte values, and array address calculation before reintroducing virtual pages and process regions.

## Extension
Have advanced learners compare ArrayBuffer/DataView, Node Buffer, PostgreSQL binary protocol fields, and WebAssembly linear memory. Require explicit bounds and endian contracts.
