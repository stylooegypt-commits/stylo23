How to publish this project to GitHub (PowerShell)

1) Ensure git is installed locally. On Windows, install Git for Windows: https://git-scm.com/download/win

2) From the project root run:

```powershell
git init
git add .
git commit -m "Initial import"
```

3) Create remote and push as described in `PUSH_INSTRUCTIONS.md`.

4) After push, verify GitHub Actions runs under the `Actions` tab.
How to publish this project to GitHub (PowerShell)

1) Create a local git repo and commit everything:

```powershell
# from repo root
git init
git add .
git commit -m "Initial import"
```

2) If you have GitHub CLI (`gh`) installed, create a remote repo and push:

```powershell
# create a repo under your GitHub account (private by default)
gh repo create <your-username>/<repo-name> --private --source=. --remote=origin --push
```

3) If you don't have `gh`, create a repo on github.com manually, then:

```powershell
# replace <url> with the repo url from GitHub
git remote add origin <url>
git branch -M main
git push -u origin main
```

4) Useful tips
- Add an appropriate `README.md` (the repo already contains one; update it).
- Verify `.gitignore` is correct; remove sensitive files from history if needed (use `git rm --cached`).
- If you accidentally committed `.env.local`, remove it from history:
  - `git filter-branch --force --index-filter "git rm --cached --ignore-unmatch .env.local" --prune-empty --tag-name-filter cat -- --all`

5) After push, enable GitHub Actions, branch protection, or add collaborators from the repo settings.
