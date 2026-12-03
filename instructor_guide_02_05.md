# Instructor Guide — Lesson 2.5: Files, Folders, Drives, and Volumes

## Purpose
Establish a precise Windows storage vocabulary before path navigation and command-line file operations. Learners must stop using disk, drive, partition, volume, filesystem, folder, and file as synonyms.

## Recommended sequence
1. Ask learners to draw where a saved text file “lives.” Preserve the first drawing.
2. Teach the six-layer storage model.
3. Complete the interactive tree and allocation labs.
4. Conduct the Windows observation lab only in the learner-created folder.
5. Redraw the original model and explain corrections.
6. Complete the assignment and knowledge check.

## Essential evidence
- Correct device/partition/volume/filesystem/directory/file distinctions.
- Recognition that a drive letter is an access point, not proof of a physical device.
- Correct rename/move/copy/shortcut/sync/backup distinctions.
- Safe handling of uploaded filenames and permissions.
- Calculations show whole allocation units and state simplifications.

## Answer indicators
- 4,096-byte units: 1 byte → 4,096; 4,097 → 8,192; 10,000 → 12,288.
- Hard-coded user paths fail across usernames, service identities, machines, containers, and deployment environments.
- Hidden is a presentation attribute, not encryption or authorization.
- Synchronization can propagate loss; backup requires recoverable history and tested restoration.

## Critical misconceptions
Do not award mastery if a learner:
- claims each drive letter is a physical disk;
- treats extension changes as format conversion;
- recommends storing raw upload names as server paths;
- treats a synchronized copy as guaranteed backup;
- responds to all access problems by elevating privileges.

## Remediation
Use concrete nested diagrams and one learner-created file. Require the learner to point to the physical-device layer, logical-volume layer, filesystem namespace, directory entries, file metadata, and content bytes separately.

## Grading
Use the embedded 100-point rubric. Require 80/100, 80% on the quiz, and correction of every critical misconception before progression.
