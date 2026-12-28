# Pixelpress image converter

A no-build, static image converter. Open `index.html` directly in a modern browser, or serve this folder with any static file host.

## Features

- Convert JPG, PNG, WebP, and SVG images to JPG, PNG, WebP, or SVG.
- Open HEIC/HEIF images and convert them to JPG, PNG, WebP, or SVG.
- Keep SVG vectors when converting SVG to SVG. SVG output for raster inputs embeds a PNG image; it does not vectorize the image.
- Optionally adjust JPG/WebP output quality to reduce file size.
- Preview the result, compare file sizes, and download the converted image.
- Process images locally in the browser; image contents are not uploaded.

PNG uses the browser's lossless encoder, so re-encoding may not reduce its size. HEIC export is not currently available in standard browsers, so HEIC is supported as an input format only.

## Notes

The browser's Canvas API performs raster conversion. Output format availability depends on browser support; unsupported exports are reported instead of silently renamed.

HEIC input uses the pinned `heic2any` 0.0.4 browser decoder ([MIT license](https://github.com/alexcorvi/heic2any)), loaded from jsDelivr only when a HEIC/HEIF file is opened. The image is decoded locally and is not sent to the CDN. Opening HEIC files requires an internet connection the first time the library is loaded.
