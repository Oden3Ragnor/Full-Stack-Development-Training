# Instructor Guide — Lesson 1.4: Bits and Binary Numbers

## Purpose
Establish positional binary reasoning before bytes, encoding, memory, networking, or programming types. Require explanation, not calculator transcription.

## Recommended sequence
1. Review two-state physical interpretations from Lesson 1.3.
2. Rebuild decimal place value before introducing powers of two.
3. Use the 8-bit explorer and require learners to verbalize each contribution.
4. Teach both conversion algorithms, but permit either if reasoning is shown.
5. Introduce fixed width, ranges, addition, and overflow.
6. End with representation contracts: bits do not label their own meaning.

## Formative checks
- Ask why 8 bits provide 256 patterns but stop at 255.
- Ask a learner to prove that a binary number ending in 1 is odd.
- Show `01000001` and request three legitimate interpretations.
- Ask what assumption is required before saying appending zero doubles a value.

## Answer indicators
- `101011₂ = 43₁₀`; `11110000₂ = 240₁₀`; `10000001₂ = 129₁₀`.
- `18₁₀ = 00010010₂`; `73₁₀ = 01001001₂`; `200₁₀ = 11001000₂`.
- A three-bit field has eight patterns; reserving one leaves seven.
- 4-bit unsigned `1111 + 0001` mathematically equals `10000`; retaining four low bits yields `0000` with overflow.

## Assignment scoring cautions
Do not award full credit when examples are correct but the bit contract is ambiguous. A separate reader must be able to encode and decode values from the submitted specification alone.

## Remediation
Return to labeled bit boxes and physical counters. Avoid introducing signed arithmetic until unsigned position and range are stable. Require hand expansion, then use Calculator only for verification.

## Accessibility
The interactive lab uses native buttons, labels, keyboard focus, status regions, and text explanations. Accept paper tables or a text-only trace as an equivalent activity.
