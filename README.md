# Al-Mumtaz Group of Electronics — local clone

Static clone of https://almumtaz2.vercel.app/ (Next.js / Turbopack single-page site).
Captured with REA MCP browser tools; assets mirrored and URLs rewritten so the
page runs entirely offline.

## Run

From `D:\Almumtaz` (or any directory):

```bash
python -m http.server 4173 --directory D:/Almumtaz/almumtaz-clone
```

Then open http://localhost:4173/

The site uses root-absolute asset paths (`/_next/...`, `/assets/...`), so serve
this folder as the web root. Opening `index.html` via `file://` will not work.

## What's included

- `index.html` — original markup; Google Fonts and other external asset URLs
  rewritten to local copies (including the `\u0026`-escaped copies inside the
  Next.js flight data, so React hydration matches).
- `/_next/...` — original JS/CSS chunks, byte-identical.
- `/assets/...` — all runtime-loaded images and JSON data (brands, branches,
  admins, awards, chapter images, globe/city/province JSON, etc.) discovered via
  a REA network capture of the live page.
- `/external/...` — Google Fonts CSS + all woff2 files (Poppins, Fraunces,
  JetBrains Mono, Noto Nastaliq Urdu), self-hosted.

## Notes

- Everything loads locally: no requests to the live site or Google servers.
- `aw-07.jpg` and `aw-23.jpg` (awards) and `/favicon.ico` return 404 on the live
  site too, so they are absent here as well.
- Links to https://www.almumtaz.com.pk/ and WhatsApp/contact actions still go to
  the real external services.
- The THREE.js "double precision" console warning also appears on the live site.

## Re-mirror

Scripts live in `D:\Almumtaz\clone-tools`:

```bash
node D:/Almumtaz/clone-tools/mirror.mjs https://almumtaz2.vercel.app D:/Almumtaz/almumtaz-clone D:/Almumtaz/clone-tools/all-extra-urls.txt
```

The third argument is an optional seed list of runtime URLs (one per line) taken
from a REA browser capture, so lazy-loaded assets are included.
