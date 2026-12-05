# APH Tools Package

Upload these HTML files to the root of your GitHub repository (the same folder as index.html).

Included pages:
- converter.html
- cropper.html
- rotator.html
- watermark.html
- color-picker.html
- metadata.html
- favicon.html
- passport-photo.html

Your existing `index.html` and `resizer.html` are not replaced.

After upload, test each page using:
https://aph.payoneerpro2026.workers.dev/converter.html
(replace converter.html with the relevant filename).

Notes:
- These pages use browser Canvas APIs and process images locally.
- Supported input formats depend on the browser's ability to decode them.
- Animated images may be flattened to a still image when exported.
- Passport Photo Maker creates a basic centered square on white; it does not guarantee compliance with any institution or country's official photo rules.
- AI tools such as background removal, object removal, generative fill and upscaling require a suitable AI model/API backend and are intentionally not represented as working tools here.
