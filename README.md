# Al-Mumtaz Group of Electronics — GitHub Pages clone

Static clone of https://almumtaz2.vercel.app/ (Next.js / Turbopack single-page
site), adapted to run under the `/bilal-almumtaz/` subpath so it can be hosted
on GitHub Pages from this repo.

Live URL once Pages is enabled: https://bilal-ahmad-official.github.io/bilal-almumtaz/

## Enable GitHub Pages (one-time, in the browser)

Repo → **Settings → Pages → Build and deployment → Source: Deploy from a
branch → Branch: `main`, folder: `/` (root) → Save.**
`.nojekyll` is included so the `_next/` folders are served.

## Local preview (subpath, exactly like Pages)

`D:\Almumtaz\preview-root` contains a directory junction
`bilal-almumtaz → D:\Almumtaz\almumtaz-clone`, so serving that folder
reproduces the Pages URL layout:

```bash
python -m http.server 4174 --directory D:/Almumtaz/preview-root
```

Open http://127.0.0.1:4174/bilal-almumtaz/ — verified in Chrome via REA:
115 requests, all under the subpath, no off-site requests, no JS errors.

To preview at the domain root instead, use `D:\Almumtaz\orig-clone` (the
unprefixed original):

```bash
python -m http.server 4173 --directory D:/Almumtaz/orig-clone
```

## What the subpath adaptation changed

- All root-absolute asset paths (`/_next/`, `/assets/`, `/external/`,
  `/icon.png`) are prefixed with `/bilal-almumtaz/` in HTML, CSS, JS and JSON.
- `index.html` needed special care: the embedded Next.js **RSC flight payload**
  length-prefixes its text segments (`<id>:T<hexlen>,<content>`, UTF-8 bytes,
  including the trailing newline). `clone-tools/fix-rsc-paths.mjs` rewrites the
  payload and recomputes those lengths; naive search/replace corrupts it
  (React error #412 "Connection closed.").
- The turbopack runtime's chunk base path is `/bilal-almumtaz/_next/`.
- `aux.webp` was renamed to `aux-logo.webp` because `AUX` is a reserved device
  name on Windows and git cannot read the file otherwise.

**Windows / Git Bash note:** run the rewrite scripts with `MSYS_NO_PATHCONV=1`,
otherwise Git Bash rewrites the `/bilal-almumtaz` argument into
`D:/git/Git/bilal-almumtaz` and breaks the build.

## Rebuilding after a re-mirror

```bash
node D:/Almumtaz/clone-tools/mirror.mjs https://almumtaz2.vercel.app D:/Almumtaz/almumtaz-clone D:/Almumtaz/clone-tools/all-extra-urls.txt
MSYS_NO_PATHCONV=1 node D:/Almumtaz/clone-tools/prefix-paths.mjs D:/Almumtaz/almumtaz-clone /bilal-almumtaz
MSYS_NO_PATHCONV=1 node D:/Almumtaz/clone-tools/fix-rsc-paths.mjs D:/Almumtaz/orig-clone/index.html D:/Almumtaz/almumtaz-clone/index.html /bilal-almumtaz
```

`orig-clone/index.html` is the pristine original used as the payload source;
keep it untouched.

## Notes

- Everything loads locally: no requests to the live site or Google servers.
  Google Fonts (Poppins, Fraunces, JetBrains Mono, Noto Nastaliq Urdu) are
  self-hosted under `/external/`.
- `aw-07.jpg`, `aw-23.jpg` (awards) and `/favicon.ico` return 404 on the live
  site too, so they are absent here as well.
- Links to https://www.almumtaz.com.pk/ and WhatsApp/contact actions still go
  to the real external services.
- The THREE.js "double precision" console warning also appears on the live site.
