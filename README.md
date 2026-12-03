# Jalal Azmeh, portfolio site

A static website: plain HTML, CSS and JavaScript, no build step. It runs on GitHub Pages as is.

## What is in here

| Path | What it is |
| --- | --- |
| `index.html` | The whole site. Page content lives in two objects near the top of the script: `SITE` (name, email, links, education, experience, skills) and `PROJECTS` (one entry per project). |
| `img/` | Project photos and CAD images. |
| `assets/Jalal_Azmeh_Resume.pdf` | The resume behind the Download PDF button. |
| `favicon.svg` | Browser tab icon. |
| `404.html` | Shown for addresses that do not exist. |
| `.nojekyll` | Tells GitHub Pages to serve the files exactly as they are. |

## Updating the site

- **Resume:** upload a new PDF to `assets/` with the same name, `Jalal_Azmeh_Resume.pdf`. The button picks it up. If the page count or size changes, update `resumeMeta` in `SITE`.
- **Text:** edit `index.html` on GitHub (pencil icon) and commit. The site refreshes within a minute or two.
- **Photos:** add the file to `img/`, then reference it as `img/your-file.jpg` in the project's entry in `PROJECTS`. Save photos as JPEG at roughly 1600 px wide so pages stay fast, and blur license plates or faces first.

## Publishing on GitHub Pages

1. Create a **public** repository (free accounts need a public repo for Pages).
2. Put the contents of this folder at the **root** of the repo, so `index.html` is not inside a subfolder.
   - Browser: on the new repo page choose **uploading an existing file** and drag everything in.
   - Command line:
     ```
     git init -b main
     git add .
     git commit -m "Add portfolio site"
     git remote add origin https://github.com/USERNAME/REPO.git
     git push -u origin main
     ```
3. In the repo go to **Settings > Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to `main` and folder to `/ (root)`, then Save. The site appears at `https://USERNAME.github.io/REPO/` (or `https://USERNAME.github.io/` if the repo is named `USERNAME.github.io`).

## Using your own domain

1. In **Settings > Pages > Custom domain**, enter your domain (for example `jalalazmeh.com`) and Save. Do this first. GitHub adds a `CNAME` file to the repo by itself.
2. At your domain registrar's DNS settings, delete any parking or default records, then add:

   | Type | Host | Value |
   | --- | --- | --- |
   | A | `@` | `185.199.108.153` |
   | A | `@` | `185.199.109.153` |
   | A | `@` | `185.199.110.153` |
   | A | `@` | `185.199.111.153` |
   | CNAME | `www` | `USERNAME.github.io` |

   Optional IPv6 (AAAA records for `@`): `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`.
   The CNAME value is only your username plus `.github.io`, never the repo name. Do not use wildcard (`*`) records.
3. DNS can take up to 24 hours to update. When it has, go back to **Settings > Pages** and tick **Enforce HTTPS**. The option can take a while to appear.

With both the apex record and `www` set up, GitHub redirects one to the other automatically.

Docs: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
