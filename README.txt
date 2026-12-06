APH PROFESSIONAL STUDIO
=======================

PACKAGE CONTENTS
----------------
converter.html       Batch image format conversion (PNG, JPEG, WebP)
cropper.html         Interactive crop frame with eight draggable handles, ratio presets, rotation and flips
rotator.html         Rotation, straightening and horizontal/vertical flips
watermark.html       Movable text or logo watermark, opacity, font, rotation and tiled text option
color-picker.html    Pixel sampling with HEX, RGB, HSL, history and saved palette
metadata.html        Multi-file image dimensions, MIME, file size, timestamps and JSON reports
favicon.html         Square icon generator with transparent/solid background and padding
passport-photo.html Portrait crop/background editor with configurable output ratio and width
resizer.html         Dimension resizer with aspect lock, presets and output formats
assets/aph.css       Shared responsive dark APH interface styles
assets/aph.js        Shared browser-side editor and image processing engine
README.txt           This guide

WHAT EACH TOOL DOES
-------------------
All nine pages run as static HTML and process images locally in the browser. Upload a supported image by dropping it into the upload area or selecting it. The canvas preview is the actual decoded image; export is generated from canvas pixel data.

The converter accepts multiple files and converts each decodable image to PNG, JPEG or WebP using browser codecs. It downloads each result separately. Browsers do not decode every image format; unsupported formats are reported rather than silently treated as converted.

The crop editor provides a movable crop rectangle and eight circular handles. Rotation and flips affect exported pixels. The rotator provides 90-degree shortcuts, fine rotation and flips. Perspective correction is not offered because this package does not include a true projective transform.

The watermark editor supports movable text and uploaded logo images. Text can be tiled. The color picker samples decoded source pixels. Metadata reports only browser-provided file data and image dimensions; EXIF camera/GPS parsing is not implemented and is not fabricated. Favicon and passport-photo exports are canvas-generated. The passport tool is not a certification of official photo compliance.

GITHUB UPLOAD / DEPLOYMENT
-------------------------
1. Open https://github.com/juvixmc/aph and select the main branch.
2. Upload the nine HTML files into the repository root, replacing the existing files with the same names.
3. Upload the complete assets folder (aph.css and aph.js) into the repository root. Keep the folder name exactly `assets`.
4. Do NOT upload or replace index.html as part of this package. The homepage is intentionally unchanged.
5. Commit the changes to main. Your existing GitHub-to-Cloudflare deployment should publish the updated static files automatically.
6. No build step, package manager, local server, account, API key or additional external asset is required.

TEST AFTER DEPLOYMENT
---------------------
Open each URL directly on your deployed domain:
/converter.html
/cropper.html
/rotator.html
/watermark.html
/color-picker.html
/metadata.html
/favicon.html
/passport-photo.html
/resizer.html

For each page, upload a small JPG or PNG and check the preview. Test the page's specific controls, then export and open the downloaded file to confirm the pixels and dimensions. Test drag-and-drop as well as the file picker. On touch devices, use a finger to drag the crop handles or watermark. Also test a WebP export in a modern browser.

BROWSER / LIMITATIONS
---------------------
- Core processing uses the browser's Canvas API and image decoder. Supported input formats depend on the browser.
- JPEG and WebP quality controls are browser encoder settings; PNG is lossless and does not use the quality slider.
- Very large images can exhaust browser memory. The tools reject source files larger than 80 MB and cap resizer output at 12,000 px per side, but device limits vary.
- Browser security may restrict clipboard access unless the page is served over HTTPS.
- EXIF camera/GPS metadata is not parsed by this release. The metadata page clearly identifies these fields as unavailable/not parsed.
- Passport and visa photo rules vary. This editor does not verify official compliance.
- Perspective correction, AI background removal, AI upscaling and generative editing are not included.
- Browser output encoders may reject a requested format on some devices. The tool reports the failure; PNG is a useful fallback.

PRIVACY
-------
Images are processed locally in the browser. They are not sent to an APH server by these pages. Downloaded files are created from the browser canvas.

IMPLEMENTATION STATUS NOTES
---------------------------
This package is a browser-only first implementation, not yet a verified release against every acceptance criterion in the project brief. In particular:
- EXIF parsing (including camera and GPS tags) is not implemented.
- Perspective correction is intentionally omitted.
- The color picker samples exact pixels but does not yet render a magnifying loupe.
- Passport-photo composition currently centers the source image automatically; it does not yet provide a direct drag-to-reposition portrait crop.
- Converter batch export works, but per-file before/after size estimates and compression percentages are not currently displayed.
- The resizer updates target dimensions and exports them; its stage border is a visual guide rather than a full eight-handle transform overlay.
- The watermark editor supports text/logo placement; logo resizing and advanced text alignment are not yet at desktop-editor parity.

Validation performed for this package: JavaScript syntax check (`node --check`), duplicate HTML ID scan, and ZIP integrity check (`unzip -t`). A full automated browser interaction pass was not completed in this environment. Please test with the checklist above before treating it as production-ready.
