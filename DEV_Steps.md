Developer Quick Steps (Windows PowerShell)

1) Install dependencies (run from repo root):

```powershell
npm install
npm install -D @types/react
```

2) Run a TypeScript check (no emit):

```powershell
npx tsc -p . --noEmit
```

3) Start the frontend dev server (Vite):

```powershell
npm run dev:frontend
```

Tips:
- If Vite reports port 5173 in use it will pick a different port; check the terminal output (Local: http://localhost:5174/).
- To force a full restart and clear Vite cache:

```powershell
# stop processes using ports 5173/5174 (requires admin for some actions)
Get-NetTCPConnection -LocalPort 5173,5174 | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
# remove vite cache
Remove-Item -Recurse -Force node_modules\.vite
# then restart dev server
npm run dev:frontend
```

4) Git rollback (local-only):

```powershell
# create a backup branch first
git checkout -b backup-before-revert
# list recent commits in the last 4 hours
git log --since='4 hours ago' --oneline
# revert specific commits (one by one) or reset to a known commit
git revert <commit-hash>
# or, to hard reset to an older commit (destructive):
# git reset --hard <commit-hash>
```

5) Quick checks after reload:
- Open the Local URL printed by Vite (e.g., `http://localhost:5174/`).
- Verify pages: `فواتير العملاء`, `فواتير الموردين`, `المصاريف`, `التحصيلات`.
- On each list, confirm each row has a three-dot actions toggle that opens a small menu with `تعديل` and `حذف` and that the toggle uses a light-blue background and subtle scale motion.

If something breaks, copy the terminal output and send it here and I'll help fix it.