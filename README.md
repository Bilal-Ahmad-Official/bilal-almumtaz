# Al-Mumtaz Group of Electronics — GitHub Pages clone

Static clone of https://almumtaz2.vercel.app/ (Next.js / Turbopack single-page
site), including the newer 3D awards section and updated footer assets.
Adapted to run under `/bilal-almumtaz/` for GitHub Pages.

Live: https://bilal-ahmad-official.github.io/bilal-almumtaz/

## Local preview (same subpath as Pages)

```bash
python -m http.server 4174 --directory D:/Almumtaz/preview-root
```

Open http://127.0.0.1:4174/bilal-almumtaz/ — verified in Chrome via REA:
117 requests, all under the subpath, no off-site requests, no JS errors.
`preview-root/bilal-almumtaz` is a junction to this folder.

`orig-clone/` holds the pristine, unprefixed mirror used as the payload source.

## Rebuilding after the live site changes

```bash
# Capture the live page in Chrome via REA to discover runtime assets, save
# their URLs (one per line) to clone-tools/updated-runtime-urls.txt, then:
node D:/Almumtaz/clone-tools/mirror.mjs https://almumtaz2.vercel.app D:/Almumtaz/almumtaz-clone D:/Almumtaz/clone-tools/updated-runtime-urls.txt
robocopy D:\Almumtaz\almumtaz-clone D:\Almumtaz\orig-clone //E //XD .git
MSYS_NO_PATHCONV=1 node D:/Almumtaz/clone-tools/prefix-paths.mjs D:/Almumtaz/almumtaz-clone /bilal-almumtaz
MSYS_NO_PATHCONV=1 node D:/Almumtaz/clone-tools/fix-rsc-paths.mjs D:/Almumtaz/orig-clone/index.html D:/Almumtaz/almumtaz-clone/index.html /bilal-almumtaz
```

Then `git add -A && git commit && git push`.

## Important implementation notes

- All root-absolute paths are prefixed with `/bilal-almumtaz/`.
- `fix-rsc-paths.mjs` rebuilds `index.html` while recomputing the Next.js RSC
  flight payload's `<id>:T<hexlen>,` byte-length prefixes. Plain search/replace
  corrupts that payload (React error #412).
- `MSYS_NO_PATHCONV=1` is required on Git Bash, or `/bilal-almumtaz` is
  rewritten to `D:/git/Git/bilal-almumtaz`.
- `aux-logo.webp` is named `aux-logo.webp` because `AUX` is a reserved Windows name.
- `.nojekyll` keeps `_next/` assets served by GitHub Pages.
- `aw-07.jpg`, `aw-23.jpg` and `/favicon.ico` are also missing on the live site.
- Links to https://www.almumtaz.com.pk/ and WhatsApp/contact actions still go
  to the real external services. The THREE.js precision warning is original.
