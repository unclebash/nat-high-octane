# Natalie Stavola Website V3 — Developer Notes & Discoveries

This document logs critical discoveries and setup requirements made during the build and migration process of the Natalie Stavola V3 high-ticket website.

---

## 1. Video Asset Deployment & Playback

### The Hotlinking & CORS Discovery
* **Issue**: We initially attempted to stream the video directly from Squarespace's native CDN link (`video.squarespace-cdn.com/.../playlist.m3u8`).
* **Root Cause**: Squarespace implements strict origin-based hotlinking protection and rotates signed stream tokens. Any request for the video stream originating from outside a verified Squarespace editor session (such as `localhost`, `file://`, or a `github.io` domain) is blocked by the CDN (returning a `403/404` error and HTML5 Video Error Code 4 `MEDIA_ERR_SRC_NOT_SUPPORTED`).
* **Resolution**: Serve the video natively as a local relative asset for previews, and swap in the permanent domain-authorized link only when compiling code directly inside the Squarespace environment.

### Video Formats (MP4 vs. MOV)
* **Discovery**: Google Chrome and other Chromium-based desktop browsers do not support native playback of Apple QuickTime `.mov` files, resulting in a silent black box playback crash. Safari supports it natively.
* **Resolution**: Always use the **`.mp4`** format (`Video_banner universal.mp4`) to guarantee hardware-accelerated playback across Chrome, Safari, Firefox, iOS, and Android.

### Local Server Scope & URL Encoding
* **Discovery**: When testing the site locally on a dev server, the server root is typically set to the `v3/` folder. The browser cannot access files outside this root (like a parent `../assets/` folder), resulting in a `404 File Not Found` error.
* **Resolution**: Keep the video file inside the active server scope at `v3/assets/Video_banner universal.mp4`.
* **Space Characters in URLs**: In HTML, spaces in media source paths must be URL-encoded as `%20` (e.g. `assets/Video_banner%20universal.mp4`) to prevent local web server path parsing failures.

---

## 2. Dynamic Layouts & Typography

* **Fluid Scaling Headers**: To prevent hyphens and container clipping on mobile screens while maintaining huge brutalist text on desktop, headers use the CSS `clamp()` function.
* **Parallax Landing Effect**: Section 4 (`#bio`) uses a fixed-height layout with the background image anchored at `object-[center_15%]` to keep Natalie's head/face perfectly framed on all screen sizes, while the overlay quote block uses a scroll-driven translate listener to slide down and "land" cleanly at the bottom.
