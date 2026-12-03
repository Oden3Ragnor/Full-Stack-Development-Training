# Instructor Guide — Lesson 2.4: Plain Text, Rich Text, and File Formats

## Purpose
Build a durable model of files as bytes interpreted through encoding and format contracts. Prevent extension-based reasoning before later filesystem, web, API, and upload work.

## Prerequisites
Lessons 1.1–1.20 and 2.1–2.3, especially bytes, Unicode, storage, Windows controls, and text editing.

## Suggested delivery
- 45 min: bytes, encoding, plain text, binary, formats
- 40 min: markup, schemas, media types, containers
- 45 min: compatibility, preservation, security
- 60 min: Windows and browser laboratories
- 30 min: knowledge check and review
- independent assignment: 3–5 hours

## Required mastery evidence
1. Explains that extensions label; they do not convert bytes.
2. Distinguishes decoder, parser, model, and renderer.
3. Recognizes HTML/Markdown as plain-text representations capable of rich output.
4. Chooses formats from requirements rather than habit.
5. Defines preservation checks for a round trip.
6. Uses layered upload validation and bounded processing.

## Misconceptions to correct
- “Binary files do not contain bytes like text files.” All files contain bytes.
- “Plain text has no structure.” Syntax can make plain text highly structured.
- “DOCX is one stream of formatted text.” It is a package of related parts.
- “If it opens, it is valid and safe.” Opening is not complete validation or trust.
- “PDF is always accessible or immutable.” Both claims require qualification and testing.

## Assignment scoring
Use the embedded 100-point rubric. Require reproducible evidence from files the student created. A screenshot alone does not establish encoding, structure, or preservation.

## Remediation
Have the learner create one sentence as TXT, HTML, Markdown, DOCX/RTF, and PDF. For each, identify bytes, encoding, syntax/structure, parser, renderer, visible result, editability, and security concerns.
