# Deploy to GitHub Pages (repo: yeskalochka312/123)

This project is a Vite + React SPA. `index.html` looks minimal because React renders into `#root`.

## One-time setup
1. Push this project to your GitHub repo `yeskalochka312/123`.
2. Install dependencies:
   ```bash
   npm install
   ```

## Deploy
Run:
```bash
npm run deploy
```
This will:
- build the client into `dist/spa`
- create `dist/spa/404.html` (SPA refresh fix)
- publish `dist/spa` to the `gh-pages` branch

## Enable GitHub Pages
In your repo on GitHub:
- **Settings** -> **Pages**
- Source: **Deploy from a branch**
- Branch: **gh-pages**
- Folder: **/(root)**

Your site will be available at:
- `https://yeskalochka312.github.io/123/`

## If you rename the repo
Update `base` in `vite.config.ts`:
```ts
base: "/<new-repo-name>/",
```
then deploy again.
