# Instructor Guide — Lesson 1.5: Bytes and Storage Units

## Purpose
Establish exact quantitative language for storage, memory, files, and network transfer before learners encounter text encodings, media, HTTP payloads, Node.js buffers, PostgreSQL sizing, and production monitoring.

## Prerequisites
Learners should explain bits, powers of two, unsigned binary place value, and fixed-width range from Lesson 1.4.

## Suggested pacing
- Reading and guided examples: 75–100 minutes
- Interactive laboratory: 45–60 minutes
- Windows observation and deliberate practice: 45–60 minutes
- Assessment and assignment: 90–150 minutes

## Non-negotiable outcomes
The learner must distinguish bit from byte, rate from quantity, decimal from binary prefixes, logical size from allocated size, and compressed file size from decoded memory use.

## Teaching cautions
Do not teach “1 KB always equals 1024 bytes.” Explain historical ambiguity and require explicit units. Treat the allocation calculator as a simplified model, not a universal filesystem guarantee. Require labels on every calculation.

## Formative prompts
1. Why is an 80 Mb/s link not 80 MB/s?
2. Why can a one-byte file consume 4 KiB on disk?
3. Why can a 700 kB image occupy several MiB in memory?
4. What exactly does a 500 GB manufacturer claim mean?

## Assignment answer indicators
Maximum photos: 400,000. Originals: 1.4 TB decimal. Two thumbnails per photo at 180 kB each: 144 GB decimal. Metadata: 819,200,000 bytes, about 819.2 MB or 781.25 MiB. Decoded thumbnail: 1,920,000 bytes. Ideal upload time: 1.4 seconds. Learners should add the stated 25% after clearly identifying the subtotal and may discuss whether replicas/backups belong outside that allowance.

## Mastery and remediation
Require 80% on both quiz and assignment. For remediation, have learners write conversion factors as fractions, cancel units, estimate the order of magnitude, and then calculate. Reassess with new values rather than identical questions.
