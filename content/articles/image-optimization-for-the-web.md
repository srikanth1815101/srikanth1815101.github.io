---
title: "Image Optimisation for the Web: Formats, Compression and Resizing Explained"
seoTitle: "Image Optimisation for the Web: Formats, Compression, Resizing"
description: "When to use WebP, PNG, JPEG or SVG, how lossy and lossless compression differ, how to size images for real screens, and a simple workflow for faster pages."
date: 2026-12-11
weight: 21
category: "Web Performance"
thumbnail: "/images/articles/image-optimization-for-the-web.svg"
icon: "image"
area: "tools"
author: "Srikanth"
---

Images are usually the heaviest part of a web page. On many sites they account for more bytes than all the HTML, CSS and JavaScript combined. The good news is that image optimisation is one of the easiest performance wins available: a few minutes of work per image can cut page weight dramatically, improve load times on mobile networks, and help your Core Web Vitals scores.

This guide covers the three decisions that matter: **format**, **dimensions**, and **compression**.

## Decision 1: choose the right format

### JPEG

JPEG is designed for photographs and other images with smooth gradients and millions of colours. It uses **lossy** compression, discarding detail the eye is unlikely to notice. JPEG does not support transparency and handles sharp edges and text poorly, which show up as fuzzy "artifacts".

**Use for:** photos where WebP is not an option.

### PNG

PNG uses **lossless** compression: every pixel is preserved exactly. It supports full transparency, which makes it ideal for logos, interface screenshots, diagrams and anything with text or hard edges. The downside is size: a photograph saved as PNG can be five to ten times larger than the same image as JPEG.

**Use for:** screenshots, graphics with text, images that need transparency, and source files you will edit again.

### WebP

WebP is a modern format supported by all current major browsers. It offers both lossy and lossless modes and supports transparency. Lossy WebP is typically noticeably smaller than a JPEG of similar visual quality, and lossless WebP is usually smaller than the equivalent PNG.

**Use for:** almost every image on a modern website. Keep a JPEG or PNG fallback only if you must support very old browsers or software that cannot open WebP.

### SVG

SVG is not a pixel format at all. It describes shapes with XML, so it stays perfectly sharp at any size and is often tiny.

**Use for:** logos, icons and simple illustrations. Do not use it for photographs.

### Quick format chooser

| Image type | Best choice | Fallback |
|---|---|---|
| Photograph | WebP (lossy) | JPEG |
| Screenshot or text-heavy graphic | WebP (lossless) or PNG | PNG |
| Logo or icon | SVG | PNG |
| Needs transparency | WebP or PNG | PNG |
| Simple animation | Short video or animated WebP | GIF |

## Decision 2: resize to the size it is displayed

The single most common mistake is uploading a 4000-pixel-wide photo straight from a phone and displaying it in a 600-pixel-wide column. The browser downloads every one of those pixels and then throws most of them away.

A practical rule: make the image **about twice the width it is displayed at** in CSS pixels, so it still looks sharp on high-density "retina" screens, and no larger.

- Blog content column 700px wide → export around 1400px wide.
- Card thumbnail 300px wide → export around 600px wide.
- Full-width hero → export versions at roughly 1280, 1920 and 2560px, and let the browser choose with `srcset`.

```html
<img
  src="hero-1280.webp"
  srcset="hero-1280.webp 1280w, hero-1920.webp 1920w, hero-2560.webp 2560w"
  sizes="100vw"
  width="1280" height="720"
  alt="Developer workspace with a laptop showing code">
```

Always include `width` and `height` attributes (or an equivalent CSS aspect ratio). They let the browser reserve space before the image arrives, which prevents layout shift.

You can resize and crop images directly in your browser with the [Image Resizer](https://tools.csrgo.com/tools/image-resizer/) and [Image Cropper](https://tools.csrgo.com/tools/image-cropper/).

## Decision 3: compress sensibly

### Lossy compression and the quality setting

Lossy encoders expose a quality setting, usually from 0 to 100. The relationship between quality and file size is not linear: dropping from 100 to around 80 often cuts size dramatically with little visible change, while going much lower starts to produce blocky artifacts.

A reasonable starting point for photos is a quality of **75–85**. Compare the result side by side with the original at the size it will actually be displayed, not zoomed to 400%.

### Lossless compression

Lossless optimisation removes redundancy and unnecessary data without changing any pixels. It is safe for screenshots and graphics. Savings are smaller than lossy compression but completely free in terms of quality.

### Strip metadata

Photos from cameras and phones carry EXIF metadata: camera model, settings, and sometimes **GPS location**. Removing it saves bytes and protects privacy. Many compressors strip it automatically; check before publishing personal photos.

Try the [Image Compressor](https://tools.csrgo.com/tools/image-compressor/) to reduce PNG and JPEG files, and the [WebP to PNG converter](https://tools.csrgo.com/tools/convert-webp-to-png/) or [Image to PNG converter](https://tools.csrgo.com/tools/image-to-png-converter/) when you need a specific format. These tools process images locally in your browser, so the files are not uploaded to a server.

## Loading images efficiently

Optimised files are only half the story. How the page loads them matters too.

- **Lazy-load below-the-fold images** with `loading="lazy"` so they download only when the user scrolls near them.
- **Do not lazy-load the main hero image.** It is often the Largest Contentful Paint element; load it eagerly, and consider `fetchpriority="high"`.
- **Write meaningful `alt` text.** It is essential for screen-reader users, appears when images fail to load, and helps search engines understand the image.
- **Serve images through a CDN** with long cache lifetimes, and change the file name when the image changes.

## A simple workflow for every image

1. **Pick the format** using the table above.
2. **Resize** to roughly twice the displayed width.
3. **Compress**: lossy around 80 quality for photos, lossless for graphics.
4. **Check visually** at the real display size.
5. **Add `width`, `height` and `alt`**, and lazy-load it if it is below the fold.

Following these five steps on every image is often enough to reduce total image weight by more than half. On a slow mobile connection, that can be the difference between a page that feels instant and one that people leave before it finishes loading.
