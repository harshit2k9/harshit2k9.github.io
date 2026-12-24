# Harshit Kumar — Portfolio

Personal portfolio website for **Harshit Kumar**, a Mathematics & Computing undergraduate at Delhi Technological University.

The site presents selected work and a searchable catalogue of public and private repositories across machine learning, full-stack engineering, mobile applications, developer tools and experiments. Private projects are identified as private and are not linked to inaccessible source code.

## Local preview

This is a static HTML/CSS/JavaScript site with no package installation or build step.

```bash
python -m http.server 8000
```

Open http://localhost:8000.

## Deployment

The `.github/workflows/pages.yml` workflow publishes the repository root to GitHub Pages whenever a commit reaches `main`, or when manually dispatched from GitHub Actions.

In repository settings, configure **Settings → Pages → Build and deployment → Source → GitHub Actions**. The workflow uses the official Pages artifact/deployment actions and does not require deployment secrets.

## Operations guide

See [DEPLOYMENT_AND_MANUAL_ACTIONS.md](DEPLOYMENT_AND_MANUAL_ACTIONS.md) for the repository-by-repository deployment status, manual GitHub Pages setup, backend configuration, security checks and verification steps.

## Content maintenance

- Keep project descriptions aligned with the current implementation and distinguish prototypes from production systems.
- Only public repositories receive source links; private projects are labelled without exposing their source.
- Verify external links, course claims, achievements, contact details and project status before publishing updates.
- Do not add credentials, private user data, API secrets or unpublished client information to the site.
- Review the page at mobile and desktop widths after changes.

## Scope

The catalogue represents owned project repositories, excluding the portfolio repository itself, the profile README repository, the empty `studyapp` repository and the DTU Rides backend. Separate collaborator repositories are shown in the collaborations section and are not represented as owned projects.
