# Instructor Guide — Lesson 1.14: Caches and the Memory Hierarchy

## Purpose
Build a first-principles model of locality, hardware cache organization, and caching as a cross-layer systems pattern. Students must distinguish performance copies from authoritative state.

## Recommended pacing
- Concepts and worked traces: 90 minutes
- Interactive laboratory: 60 minutes
- Windows observation and discussion: 30–45 minutes
- Practice and quiz: 45 minutes
- Assignment: 3–5 hours

## Required mastery
- Quiz: at least 80%
- Assignment: at least 80/100
- No critical tenant-isolation or source-of-truth error
- Can manually trace tag/index/offset and calculate simplified AMAT

## Key answer indicators
- Addresses 0,1,2,8,0 with 2 sets and 4-byte lines: miss, hit, hit, miss, miss.
- AMAT practice: 2 + 0.08 × 70 = 7.6 ns.
- Faster second database execution is consistent with warmed caches but does not prove one cause.
- TLB caches address translations; it is not an ordinary data cache.
- Hardware coherence does not replace synchronization or transactions.

## Common misconceptions
1. High hit rate alone proves a useful cache.
2. A cache is a safe source of truth.
3. “Clear the cache” is a general diagnostic method.
4. Memoization is free.
5. Coherent caches eliminate data races.

## Assignment grading notes
Require distinct policies for product descriptions, inventory, and user-specific pricing. Reject product-only keys for user-specific results. Strong submissions define cold/warm tests, stampede mitigation, outage behavior, metrics, and rollback.

## Remediation
Use a four-line paper cache. Have the learner compute block, set, tag, and offset before each access. Then transfer the pattern to an application cache by naming key, value, source, validity, capacity, and failure behavior.

## Safety
Students should not disable paging, purge system caches, install cache cleaners, or alter firmware. Windows work is observation-only.
