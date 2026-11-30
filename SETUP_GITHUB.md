# Add Abacus to your GitHub account

This folder is ready to publish.

## Method 1 — GitHub website

1. Go to <https://github.com/new> and sign in.
2. Repository name: `abacus`.
3. Description: *"Abacus — a spreadsheet with a calculation engine written from scratch in plain JavaScript."*
4. Choose Public.
5. Do **not** tick "Add a README file".
6. Create the repository, then choose **uploading an existing file**.
7. Upload `index.html`, `styles.css`, `script.js`, `preview.png`, `README.md`, `LICENSE`, `.gitignore`, `SETUP_GITHUB.md`, and `setup-git.ps1`.
8. Commit.

For a live site, open **Settings → Pages**, choose **Deploy from a branch**, `main`, `/ (root)`. The site appears at `https://YOUR_USERNAME.github.io/abacus/`.

## Method 2 — Git and GitHub CLI

```powershell
.\setup-git.ps1
gh auth login
gh repo create abacus --public --source=. --remote=origin --push
gh api repos/YOUR_USERNAME/abacus/pages --method POST -f "source[branch]=main" -f "source[path]=/"
```

The author is already configured as **AYOMIDE ISIAKA** and `isiakaayomide24@gmail.com`.

## Notes

- No build step. The source that runs is the source you upload.
- The current sheet lives in the browser's `localStorage`; nothing is stored in the repository.
- To publish changes: `git add .`, `git commit -m "message"`, `git push`.
