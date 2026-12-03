# Instructor Guide — Lesson 1.7: Representing Images, Audio, and Video

## Purpose
Establish a quantitative and conceptual media model before students use HTML media elements, browser APIs, upload services, or transcoding systems.

## Prerequisites
Lessons 1.4–1.6: binary, bytes/units, and encoding contracts.

## Recommended pacing
- 45 min: raster images, color, raw size, raster/vector
- 45 min: audio sampling, quantization, PCM, bitrate
- 40 min: video, frames, compression, codec/container
- 30 min: accessibility, security, and full-stack pipeline
- 45–60 min: laboratories and calculations
- 90+ min: assignment

## Required mastery evidence
1. Quiz score of at least 80%.
2. Correct calculations with units and assumptions.
3. Completion of the Windows observation lab.
4. Media-pipeline assignment score of at least 80/100.
5. No major confusion among resolution, sample rate, bit depth, bitrate, codec, container, and extension.

## Answer indicators
- Halving width and height produces one quarter of the pixels.
- 48 kHz, 24-bit stereo PCM for 300 seconds = 86,400,000 bytes.
- 8 Mb/s video + 192 kb/s audio for 3600 seconds ≈ 3,686,400,000 bytes before overhead.
- Strong upload designs validate server-side, limit encoded and decoded size, isolate transforms, authorize retrieval, and record metrics.
- Strong accessibility answers address purpose-specific alt text, captions, transcripts, keyboard controls, and user control of playback/motion.

## Misconceptions to correct
- A pixel is not a universal physical square.
- More resolution is not synonymous with more quality.
- Sample rate is not bitrate.
- MP4 is not one codec.
- Compressed size is not decoded memory size.
- A filename extension does not prove format or safety.

## Assignment scoring
Use the embedded 100-point rubric. Return for revision if calculations omit units, browser validation is treated as authoritative security, or accessibility is reduced to “add alt text.”

## Remediation
Trace one photograph end to end: scene → sensor samples → RGB values → compressed file → upload → decode → pixel buffer → display. Then repeat the same reasoning over time for audio and video.
