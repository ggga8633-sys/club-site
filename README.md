# My Cloud Portfolio

A personal portfolio website hosted on **GitHub Pages**. Every push to the `main` branch is built and published automatically by **GitHub Actions**.

**Live site:** https://ggga8633-sys.github.io/club-site/

## What is in this repository

| File | Purpose |
|------|---------|
| `index.html` | The website: About me, Projects and Contact sections |
| `architecture.svg` | Architecture sketch and the reasons for choosing GitHub Pages |
| `COST_NOTES.md` | Short note on cost and clean-up |
| `.github/workflows/deploy.yml` | Workflow that deploys the site on every push to `main` |

## How deployment works

1. I push a commit (or merge a pull request) into `main`.
2. The **Deploy site** workflow starts on an `ubuntu-latest` runner.
3. It checks out the code, confirms that `index.html` exists, uploads the site as an artifact and deploys it with `actions/deploy-pages`.
4. The new version is live on GitHub Pages in under a minute.

## Why GitHub Pages and not a VM

- The site is static, so it needs no server, operating system or runtime to patch.
- It is free for public repositories, while a VM is billed even when idle.
- Deployment is automatic and HTTPS is included, with no manual setup of a web server.

## Author

Abdelwhab Hassan, MCC HUE Cloud & DevOps, Session 3: Git and CI/CD.
