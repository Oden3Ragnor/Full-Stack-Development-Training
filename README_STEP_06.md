# Step 06 Integration — Lesson 1.6

Copy these files into the same course directory that already contains `app.html` and `styles.css`:

- `lesson_01_06_text_encoding_and_unicode.html`
- `lesson_01_06.js`
- `instructor_guide_01_06.md`

Do not create or replace `app.html`. The permanent course map already targets the lesson filename above.

## Navigation
- Previous: `lesson_01_05_bytes_and_storage_units.html`
- Next: `lesson_01_07_representing_images_audio_and_video.html` (planned until authored)
- Course home: `app.html`

## Local testing
Open the permanent `app.html`, select Lesson 1.6, and test the text inspector, encoding view, normalization comparison, mojibake simulation, byte budget, random challenges, quiz, and progress persistence.

The laboratory uses browser-native `TextEncoder`, `TextDecoder`, string normalization, and `Intl.Segmenter` when available. A fallback is disclosed if grapheme segmentation is unavailable.
