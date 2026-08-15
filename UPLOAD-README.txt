BuildHq FULL v0.6.4-fix — COMPLETE clean app (use this to replace GitHub root)

WHY YOUR LAST DEPLOY FAILED
---------------------------
Vercel build log (dpl_3Eu23gLw9f8bpXzThzuVEBU8YLFr):

  Type error in app/workspace/page.tsx
  assumptions missing installMode + wallType
  Command "npm run build" exited with 1

Also: the GitHub repo has a messy mix of:
  - correct files under src/...
  - AND flattened duplicates at repo root (DesignSidebar.tsx, page.tsx, app/, etc.)
That happened from "Add files via upload" of partial zips. Next.js then type-checks the wrong/old paths.

HOW TO FIX (clean replace)
--------------------------
1. Download and unzip THIS package.
2. On GitHub → EzServices-wpd/BuildHQ:
   Option A (simplest for you):
     - Delete everything in the repo (or create a fresh empty repo)
     - Upload ONLY the contents of this zip at the ROOT
       (package.json, src/, next.config.ts, etc. — NOT nested inside another folder)
   Option B (CLI, cleaner):
     git clone the repo
     delete all files except .git
     copy this zip contents in
     git add -A && git commit -m "BuildHq v0.6.4-fix clean full app" && git push

3. Vercel will auto-deploy from main. Wait for READY (not ERROR).

4. Open https://buildhq-build-hq.vercel.app/workspace
   You should see Closet | Forge | Prompt in the sidebar.

DO NOT upload only a delta on top of the messy tree again.
