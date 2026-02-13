# CLAUDE.md

## Project Overview

This is a **GitHub Pages personal website** for Zach Fels, served at [www.zfels.com](http://www.zfels.com). It is an intentionally minimal static site with no build system, framework, or dependencies.

## Repository Structure

```
zfels.github.io/
├── CNAME        # Custom domain configuration (www.zfels.com)
├── CLAUDE.md    # This file
└── index.html   # The entire website (single HTML page)
```

## Tech Stack

- **Plain HTML** — no CSS frameworks, JavaScript, or templating engines
- **GitHub Pages** — static hosting, deployed automatically on push to `master`
- **Custom domain** — configured via CNAME file pointing to `www.zfels.com`

## Development Workflow

### Making Changes

1. Edit `index.html` directly
2. Commit and push to `master`
3. GitHub Pages automatically deploys the update

### No Build Step

There is no build system, bundler, or preprocessing. Files are served as-is by GitHub Pages.

### No Dependencies

There are no package managers (npm, pip, gem, etc.) or external dependencies to install.

### No CI/CD

There are no GitHub Actions workflows or other CI/CD pipelines configured.

## Deployment

- **Branch:** `master` is the deploy branch
- **Hosting:** GitHub Pages
- **Domain:** `www.zfels.com` (configured in `CNAME`)
- Pushing to `master` triggers an automatic GitHub Pages deployment

## Conventions

- Keep the site minimal — this is a simple personal landing page
- Use plain, valid HTML
- No external dependencies unless explicitly needed
- The `CNAME` file must remain to preserve custom domain routing

## Git Info

- **Primary branch:** `master`
- **Remote:** `origin` → GitHub (`zfels/zfels.github.io`)
