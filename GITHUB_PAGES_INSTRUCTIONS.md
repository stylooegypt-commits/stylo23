How to publish to GitHub Pages using GitHub Actions

1) Make sure you have a GitHub repository created and your local repo has a remote named `origin` pointing to it.

2) Commit and push your changes (including `.github/workflows/pages-deploy.yml`):

```powershell
git add .
git commit -m "Add GitHub Pages deploy workflow"
git push origin main
```

3) After the push, go to the repository on GitHub and open the `Actions` tab. You should see the `Build and Deploy to GitHub Pages` workflow running. It will:
- Install dependencies
- Run `npm run build` to produce `dist/`
- Upload the `dist/` artifact and deploy it to GitHub Pages

4) Enable GitHub Pages in repository settings if needed (usually Pages is configured automatically by the `deploy-pages` action). The site will be available at `https://<your-username>.github.io/<repo>/` after the workflow completes.

Notes:
- If you want the site published to the repository root, ensure your `homepage` and routing are configured appropriately.
- You no longer need `gh-pages` locally for deploy; Actions handles the publish step.
How to publish to GitHub Pages using GitHub Actions

1) Make sure you have a GitHub repository created and your local repo has a remote named `origin` pointing to it.

2) Commit and push your changes (including `.github/workflows/pages-deploy.yml`):

```powershell
git add .
git commit -m "Add GitHub Pages deploy workflow"
git push origin main
```

3) After the push, go to the repository on GitHub and open the `Actions` tab. You should see the `Build and Deploy to GitHub Pages` workflow running. It will:
- Install dependencies
- Run `npm run build` to produce `dist/`
- Upload the `dist/` artifact and deploy it to GitHub Pages

4) Enable GitHub Pages in repository settings if needed (usually Pages is configured automatically by the `deploy-pages` action). The site will be available at `https://<your-username>.github.io/<repo>/` after the workflow completes.

Notes:
- If you want the site published to the repository root, ensure your `homepage` and routing are configured appropriately.
- You no longer need `gh-pages` locally for deploy; Actions handles the publish step.
