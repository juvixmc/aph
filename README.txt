APH STUDIO — PROFESSIONAL IMAGE WORKSPACE
========================================

PROJECT STRUCTURE
-----------------
index.html                 Studio homepage and tool directory
converter.html             Batch image format converter
cropper.html               Crop editor with aspect presets and rotation
resizer.html               Dimension and proportional resizer
rotator.html               Rotation and flip editor
watermark.html             Text/image watermark workspace
color-picker.html          Pixel color sampler and palette
metadata.html              Basic image/file metadata inspector
favicon.html               PNG favicon size-set generator
passport-photo.html        Portrait background and composition workspace
assets/aph.css             Shared responsive design system
assets/aph.js              Shared browser-side editing engine
assets/icons/              Reserved for optional local icon assets

FUNCTIONALITY & LIMITATIONS
---------------------------
All processing is performed in the browser. The converter handles batches and
exports PNG/JPEG/WebP when supported by the browser. Canvas export of animated
GIF or other animated inputs produces a still image. Crop, resize, rotate/flip,
watermark text, color sampling, basic metadata, favicon PNG generation and
portrait background composition are implemented with browser Canvas APIs.

Browser-exposed metadata includes filename, MIME type, size, dimensions,
aspect ratio, pixel count and last-modified time. Full EXIF parsing (camera,
GPS, date taken and orientation) is not bundled, so those fields are not
claimed as detected. Favicon exports are PNG files; ICO is not generated.
Portrait positioning is manual and no automatic background segmentation or
passport-compliance guarantee is provided. Requirements vary by authority.

UPLOAD TO GITHUB / CLOUDFLARE
-----------------------------
1. Extract APH_Professional_Studio_FINAL.zip.
2. Open your existing GitHub repository's main branch.
3. Upload the CONTENTS of the extracted folder to the repository root, not
   the enclosing APH_Professional_Studio folder.
4. Preserve assets/aph.css and assets/aph.js paths exactly.
5. Commit to main. Your existing GitHub-to-Cloudflare deployment integration
   should deploy the change automatically; no new build step is required.
6. Visit the production homepage and open each tool from its card.

DIRECT TOOL URLS
----------------
https://aph.payoneerpro2026.workers.dev/converter.html
https://aph.payoneerpro2026.workers.dev/cropper.html
https://aph.payoneerpro2026.workers.dev/resizer.html
https://aph.payoneerpro2026.workers.dev/rotator.html
https://aph.payoneerpro2026.workers.dev/watermark.html
https://aph.payoneerpro2026.workers.dev/color-picker.html
https://aph.payoneerpro2026.workers.dev/metadata.html
https://aph.payoneerpro2026.workers.dev/favicon.html
https://aph.payoneerpro2026.workers.dev/passport-photo.html

TESTING
-------
Package checks performed before delivery: required file presence, HTML page
count, shared asset references, homepage tool hrefs, and JavaScript syntax
check. No live browser automation or Cloudflare deployment was available in
this build environment; interactive behavior should be smoke-tested in the
target browsers after upload.

COMPATIBILITY
-------------
Use a recent desktop or mobile version of Chrome, Edge, Firefox or Safari.
Image decoding/encoding support varies by browser. Clipboard access may require
HTTPS. Very large images may exceed available browser memory. The Google Fonts
stylesheet is optional; system sans-serif fallbacks are included. Core editor
logic does not require a build system or runtime CDN dependency.
