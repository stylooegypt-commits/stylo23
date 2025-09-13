How to publish this repo to GitHub (PowerShell)

1) Ensure git is installed locally. On Windows, install Git for Windows: https://git-scm.com/download/win

2) From the project root run:

```powershell
# initialize repo if not already
git init
# stage everything
git add .
# initial commit
git commit -m "Initial import"
```

3) Create remote and push

If you have the GitHub CLI `gh` installed and authenticated:

```powershell
gh auth login
gh repo create <user>/<repo> --private --source=. --remote=origin --push
```

If you don't have `gh`:

- create a repo on github.com manually, then:
```powershell
git remote add origin https://github.com/<user>/<repo>.git
git branch -M main
git push -u origin main
```

4) After push
- Verify GitHub Actions runs under the `Actions` tab. It will run the `CI` workflow (type-check + build).

Notes
- Do NOT commit `.env.local` or any secret files. If you did, remove them from history before pushing.
- If you need me to run the push steps from here, I can't create a remote under your GitHub account without credentials; I can run the local git init/commit and create the workflow file (done). Then you can run the `gh repo create` or `git remote add`+`git push` commands yourself.
How to publish this repo to GitHub (PowerShell)

1) Ensure git is installed locally. On Windows, install Git for Windows: https://git-scm.com/download/win

2) From the project root run:

```powershell
# initialize repo if not already
git init
# stage everything
git add .
# initial commit
git commit -m "Initial import"
```

3) Create remote and push

If you have the GitHub CLI `gh` installed and authenticated:

```powershell
gh auth login
gh repo create <user>/<repo> --private --source=. --remote=origin --push
```

If you don't have `gh`:

- create a repo on github.com manually, then:
```powershell
git remote add origin https://github.com/<user>/<repo>.git
git branch -M main
git push -u origin main
```

4) After push
- Verify GitHub Actions runs under the `Actions` tab. It will run the `CI` workflow (type-check + build).

Notes
- Do NOT commit `.env.local` or any secret files. If you did, remove them from history before pushing.
- If you need me to run the push steps from here, I can't create a remote under your GitHub account without credentials; I can run the local git init/commit and create the workflow file (done). Then you can run the `gh repo create` or `git remote add`+`git push` commands yourself.
