# Instructor Guide — Lesson 1.8: Boolean Logic and Logic Gates

## Purpose
This lesson establishes formal two-valued reasoning before students encounter programming conditionals, authorization rules, database predicates, and CPU datapaths. Require explanation and exhaustive cases, not gate-name memorization.

## Estimated time
- Reading and worked examples: 75–100 minutes
- Interactive laboratory: 45–60 minutes
- Windows observation and deliberate practice: 45–60 minutes
- Assignment: 2–4 hours

## Prerequisite evidence
Students should understand bits as representations and transistors as controlled physical devices. Remediate those distinctions before logic algebra.

## Essential outcomes
A successful student can reproduce core truth tables, distinguish OR from XOR, apply both De Morgan laws, explain a half adder, translate prose into parenthesized expressions, and test a three-input rule exhaustively.

## Facilitation prompts
1. Is false an error, or can it be the correct output?
2. What requirement is hidden when someone says “admin or member and paid”?
3. Why can algebraically equivalent software differ when operands have side effects?
4. What additional concerns exist between an ideal gate table and physical hardware?
5. What should happen when an authorization input is missing?

## Common misconceptions
- OR means exactly one. Correct with the 1,1 row.
- Bits and Booleans are identical. Ask what 01000001 represents under different contracts.
- NOT distributes without changing AND/OR. Verify De Morgan row by row.
- Half-adder 1+1 equals 0. Require carry output.
- JavaScript && and || always return Boolean values. Demonstrate operand return and truthiness.

## Assignment indicators
Do not impose a single policy before requirements are declared. Grade internal consistency between prose, expressions, test matrix, and code. Any unintended access grant is a major conceptual error and blocks mastery even if the numeric score reaches 80.

## Sample policy approach
One defensible example (not the only answer):
- View: authenticated, not suspended, and either owner/admin or approved.
- Edit: authenticated, not suspended, not emergency mode, and owner/admin.
- Delete: authenticated, not suspended, not emergency mode, and admin; or a stricter policy.
Students must explicitly define whether administrators bypass approval or ownership and whether emergency mode permits viewing.

## Remediation
1. Use 0/1 cards and a lamp metaphor.
2. Complete one gate table at a time.
3. Contrast OR/XOR at row 1,1.
4. Verify De Morgan by enumeration before symbolic work.
5. Build the half adder.
6. Translate one two-input requirement, then three inputs.
7. Retest after adding explicit parentheses.

## Mastery
- Knowledge check: at least 80%
- Assignment: at least 80/100
- No unintended authorization grant
- Oral or written explanation of half-adder carry and one De Morgan law
