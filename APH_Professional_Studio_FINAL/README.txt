APH STUDIO — UPDATED PROFESSIONAL BUILD

PROJECT CONTENTS
- index.html: studio homepage
- converter.html: batch image conversion
- cropper.html: crop workspace
- resizer.html: dimension and scale workspace
- rotator.html: rotation and flip workspace
- watermark.html: text/logo watermark workspace
- color-picker.html: pixel color sampler
- metadata.html: image information inspector
- favicon.html: favicon PNG generator
- passport-photo.html: portrait composition workspace
- assets/aph.css: shared design system with tool-specific visual themes
- assets/aph.js: browser-side editing and export logic

INSTALL / GITHUB
1. Extract the ZIP.
2. Upload the CONTENTS of this folder to the root of the existing GitHub repository (not the enclosing folder).
3. Preserve the assets folder so the paths remain assets/aph.css and assets/aph.js.
4. Commit to main and wait for the connected Cloudflare deployment to finish.
5. Open the homepage and test each tool.

IMAGE FORMAT COMPATIBILITY
The tools decode images locally using the browser's native image decoder. The loader no longer rejects files merely because the operating system/browser reports an empty or unusual MIME type; it checks common image extensions and attempts to decode the actual file. Common formats such as JPEG, PNG, WebP, GIF, BMP, AVIF and SVG are generally supported in current Chromium browsers, subject to browser/version and SVG security/content restrictions. Animated images may be flattened to a still frame on canvas export. HEIC/HEIF and TIFF are not consistently decoded by browsers and may require conversion to PNG/JPEG before editing. No browser-only website can promise every proprietary RAW or image format without shipping dedicated codecs.

PRIVACY
Core image editing runs in the browser. The project does not intentionally upload selected images to a server.

LIMITATIONS / HONEST NOTES
- Browser decoding and canvas export support vary by browser and format.
- EXIF/GPS parsing is not included in this build; unavailable fields are not fabricated.
- Passport/visa photo rules vary by authority; the tool does not certify compliance or remove backgrounds automatically.
- ICO binary export is not included; favicon output is a set of PNG files.
- Some advanced operations may be limited by browser memory for very large images.

DIRECT TOOL URLS
/converter.html
/cropper.html
/resizer.html
/rotator.html
/watermark.html
/color-picker.html
/metadata.html
/favicon.html
/passport-photo.html

TESTING
This package has been checked for required files, relative asset references, HTML structure, and JavaScript syntax. Full interactive browser testing against your Cloudflare deployment has not been performed from this environment. After deployment, test by uploading a small JPG and PNG to each relevant tool, editing, exporting, and opening the downloaded output.
