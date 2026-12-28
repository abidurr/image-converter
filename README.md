# Pixelpress image converter

A no-build, static image converter. Open `index.html` directly in a modern browser, or serve this folder with any static file host.

## Current features

- Convert JPG, PNG, and WebP images to JPG, PNG, or WebP.
- Optionally adjust JPG/WebP output quality to reduce file size.
- Preview the result, compare file sizes, and download the converted image.
- Process images locally in the browser; image contents are not uploaded.

PNG uses the browser's lossless encoder, so re-encoding may not reduce its size. SVG and HEIC support are planned for the next build.

## Notes

The browser's Canvas API performs conversion. Output format availability depends on browser support; unsupported exports are reported instead of silently renamed.
