# Instructor Guide — Lesson 1.6: Text Encoding and Unicode

## Purpose
This lesson replaces the false beginner model “one character equals one byte” with a layered model: grapheme, code point, code unit, encoded bytes, and glyph. Require students to name the unit whenever they use the word *length*.

## Recommended delivery
- 45 minutes: text representation, ASCII, Unicode, and code points
- 45 minutes: UTF-8 and worked byte examples
- 40 minutes: JavaScript UTF-16, surrogate pairs, graphemes
- 35 minutes: normalization, mojibake, malformed input, line endings
- 45–75 minutes: interactive and Windows laboratories
- 30 minutes: quiz and review
- Assignment: 3–5 hours

## Critical outcomes
A passing student can explain why `"😀".length` is 2, why its UTF-8 encoding is 4 bytes, and why both facts can coexist. The student can also explain why precomposed and decomposed é may display alike but compare unequal before normalization.

## Demonstration values
- `A`: 1 code point, 1 UTF-16 unit, 1 UTF-8 byte.
- `é` (U+00E9): 1 code point, 1 UTF-16 unit, 2 UTF-8 bytes.
- `中`: 1 code point, 1 UTF-16 unit, 3 UTF-8 bytes.
- `😀` (U+1F600): 1 code point, 2 UTF-16 units, 4 UTF-8 bytes.
- `e` + U+0301: 2 code points, 2 UTF-16 units, 3 UTF-8 bytes, usually 1 grapheme.
- `Aé中😀`: 4 code points, 5 UTF-16 units, 10 UTF-8 bytes.

## Misconceptions to diagnose
1. Unicode is a font.
2. Unicode and UTF-8 are synonyms.
3. JavaScript length counts visible characters.
4. Normalization is translation or case folding.
5. Replacement characters preserve the lost original.
6. Any corrupted display can be repaired by search-and-replace.

## Assignment grading
Use the embedded 100-point rubric. An otherwise polished design cannot pass with an ambiguous “50 characters” rule. Require a declared counting unit, normalization boundary, byte budget, malformed-input response, and repeatable tests.

## Remediation
1. Start with ASCII A and trace A → U+0041 → UTF-8 byte 41.
2. Repeat with é and physically write C3 A9.
3. Compare precomposed and decomposed é.
4. Compare `length`, spread iteration, TextEncoder byte count, and Intl.Segmenter count.
5. Have the student repair a design document by replacing every ambiguous use of *character* with the intended unit.

## Standards note
Validate production guidance against the current Unicode Standard, Unicode Standard Annex #15 (Normalization), Unicode Standard Annex #29 (Text Boundaries), and the WHATWG Encoding Standard. Standards and runtime support evolve.
