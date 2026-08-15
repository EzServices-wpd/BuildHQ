BuildHq FULL v0.6.4-fix2

FIXES THIS BUILD ERROR:
  ./src/lib/forge/catalog.ts
  Property 'metalness' is missing ... but required in type CatalogItem

WHAT CHANGED
  metalness / roughness / color are optional on catalog rows
  (defaults applied when rendering)

HOW TO UPLOAD
  1. Unzip this package
  2. On GitHub repo BuildHQ1 (or BuildHQ):
     Replace ALL files at repo ROOT with these contents
     (package.json + src/ + configs at top level)
  3. In Vercel project "1111" (or rebuildhq): Redeploy / push
  4. Wait for READY

Root Directory on Vercel: leave EMPTY (.)
Framework: Next.js
