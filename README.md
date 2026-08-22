# deploy

```
git init
git add .
git commit -m "site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_USERNAME.github.io.git
git push -u origin main
```

Repo name must be exactly `YOUR_USERNAME.github.io`. Site goes live at `https://YOUR_USERNAME.github.io` within a minute or two, no extra config needed. `.nojekyll` is already in here so GitHub doesn't try to run Jekyll on it.

If you don't want the repo name to match your username, name it anything, then go to repo Settings → Pages → set source to the `main` branch. It'll live at `https://YOUR_USERNAME.github.io/REPO_NAME`.

# add a new post

1. Copy `blog/posts/_template.html` to `blog/posts/your-slug.html`
2. Fill in title, description, eyebrow number/year, heading, content
3. Add a `<li>` entry to `blog/index.html` and to the "Latest writing" list in `index.html`

# add a project

Copy one `.project` block in `index.html`, edit it.

# custom domain later

Buy a domain, add a `CNAME` file at the repo root containing just the domain, point the domain's DNS at GitHub's IPs (documented in GitHub Pages settings once you add the domain there).
