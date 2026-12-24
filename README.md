# Harshit Kumar — Portfolio

Personal portfolio website for **Harshit Kumar**, a Mathematics & Computing undergraduate at Delhi Technological University.

The site presents a curated selection of public engineering projects across machine learning, full-stack development, mobile applications, algorithms and developer tools. It intentionally excludes private repositories and unfinished work that is not ready to represent publicly.

## Live site

[https://harshit2k9.github.io/](https://harshit2k9.github.io/)

## Local preview

This is a static HTML/CSS/JavaScript site with no package installation or build step.

```bash
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000).

## Deployment

The `.github/workflows/pages.yml` workflow publishes the repository root to GitHub Pages when a commit reaches `main`, or when manually dispatched from GitHub Actions.

In repository settings, configure **Settings → Pages → Build and deployment → Source → GitHub Actions**. The workflow uses GitHub Pages deployment actions and does not require application secrets.

## Content standards

- Feature projects only when their purpose and implementation can be explained and demonstrated.
- Keep descriptions aligned with the current source code.
- Distinguish research experiments and prototypes from production-ready systems.
- Scope benchmark claims to the dataset and evaluation method that produced them.
- Link only to public repositories and verified live demonstrations.
- Do not publish credentials, private user data, confidential documents or unverified claims.
- Review keyboard navigation, responsive layouts and external links before deployment.

## Maintenance

Update the project data in `index.html` when a project is added, removed, renamed or materially changed. Keep the profile README in [the profile repository](https://github.com/harshit2k9/harshit2k9) consistent with the featured projects on this site.
