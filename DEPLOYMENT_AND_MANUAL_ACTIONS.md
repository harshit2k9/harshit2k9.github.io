# Repository Deployment & Manual Operations Guide

Last reviewed: 24 December 2026

This guide accompanies the central portfolio: https://harshit2k9.github.io/

## 1. What has already been committed and pushed

The following six public repositories now contain `.github/workflows/pages.yml`. Each workflow deploys the repository root to GitHub Pages when `main` changes and can also be started manually.

| Repository | Workflow commit | First run result | Next action |
|---|---|---|---|
| [Chatoid](https://github.com/harshit2k9/Chatoid-Real-Time-Communication-Hub) | `924595d` | Success | Verify Firebase runtime configuration and access rules. |
| [MaskChecker](https://github.com/harshit2k9/MaskChecker) | `1da4706` | Failed at Configure GitHub Pages | Enable Pages in Settings, then rerun. |
| [Monty Hall Simulator](https://github.com/harshit2k9/Monty-Hall-Paradox-Simulator) | `b864ee9` | Success | Open the published site and test it. |
| [Tic-Tac-Toe AI Engine](https://github.com/harshit2k9/Tic-Tac-Toe-AI-Engine) | `48a2b79` | Success | Open the published site and test the AI. |
| [Typing Speed Test](https://github.com/harshit2k9/TypingSpeedTest) | `79c95d4` | Success | Open the published site and test typing/session reset. |
| [UnSearch](https://github.com/harshit2k9/Unsearch) | `b0718d1` | Failed at Configure GitHub Pages | Enable Pages in Settings, then rerun. |

The portfolio catalogue now shows a **Live demo** link only for workflows that completed successfully. MaskChecker and UnSearch show **Enable Pages** until their setup is completed.

The portfolio itself was updated in commits `4d29ff1`, `5733106`, `2542857`, `006cf9a` and `50ad8af`. Its Pages workflow was already present and had previously deployed successfully. The latest content commits did not return a new workflow run through the connected GitHub integration, so manually dispatch the portfolio workflow after these commits: open the portfolio repository → **Actions** → **Deploy portfolio to GitHub Pages** → **Run workflow** → select `main` → **Run workflow**. Wait for green status, then visit `https://harshit2k9.github.io/` and confirm the latest catalogue changes appear.

### GitHub profile README — `harshit2k9`

1. Open [the profile repository](https://github.com/harshit2k9/harshit2k9).
2. Edit only `README.md`; GitHub renders it on your profile.
3. Keep the headline, selected projects, technical toolkit and current learning section aligned with work you can demonstrate.
4. Check every project link and remove outdated or unsupported claims.
5. Do not add private repository details, credentials, personal data or unverified achievements.
6. Commit the README update to `main`; no Pages deployment is needed for a profile README.

## 2. Finish the two blocked Pages projects

Do this separately for **MaskChecker** and **UnSearch**:

1. Open the repository on GitHub.
2. Select **Settings**.
3. In the left sidebar, open **Pages** (under Code and automation).
4. Under **Build and deployment**, set **Source** to **GitHub Actions**.
5. Save if GitHub presents a Save button.
6. Open the **Actions** tab.
7. Select **Deploy static site to GitHub Pages**.
8. Open the latest failed run and choose **Re-run all jobs**.
9. Wait until the run is green.
10. Return to **Settings → Pages** and click **Visit site**.
11. Test the page on desktop and mobile. Check browser-console errors and any external model/API requests.

The first failures occurred at the Configure GitHub Pages step, before the upload/deploy steps. This is a Pages setup issue, not evidence that the app source failed to build.

For each of the five successful workflows, still open **Settings → Pages → Visit site** and verify the actual page. A green workflow confirms deployment, not that every external API or application feature works.

Official GitHub instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## 3. Private repositories containing static websites

These repositories were not automatically made public and were not deployed from their private source:

- `Christmas`
- `calcprivacypolicy`
- `NotesOfTomorrow`
- `RockPaperScissors`
- `tictactoe`
- `StudNote`
- `shopinone`
- `Harshit-Kumar` (Astro/Starlight workspace)
- `harshitkumar` (app catalogue)
- `myappstore` (contains APK release files)

For each one:

1. Open the repository → **Settings → Pages**.
2. Check whether GitHub offers **GitHub Actions** as a source for this repository.
3. If your GitHub plan permits Pages from private repositories, enable GitHub Actions and add a Pages workflow only after checking the complete repository for secrets, private data, unlicensed assets and unintended files.
4. If the plan does not permit it, keep the original repository private. Create a separate public deployment repository containing only the reviewed static website files, not the original repository history or private assets.
5. Add the same Pages workflow used by the seven public projects.
6. Verify **Actions → latest run → Settings → Pages → Visit site**.

Important: a published Pages site is publicly accessible. Do not assume a private source repository makes the deployed website private. Do not publish `myappstore` APKs until you have verified ownership, redistribution rights, signing provenance and that the files are safe to distribute.

For `calcprivacypolicy`, compare every privacy statement with the actual shipped calculator app, analytics SDKs and data flows before publishing the policy.

For `Harshit-Kumar`, replace starter documentation content and verify the Astro build before treating it as a finished public site.

## 4. Frontend applications that need a backend or build configuration

### FundMF Web Client — `fundmf-website`

1. Open the repository → **Settings → Secrets and variables → Actions**.
2. Add only the Firebase/public client configuration variables actually referenced by the Vite source (names must match the source code).
3. Confirm the production Firebase project and authorized domains in Firebase Console.
4. Check the API base URL points to the deployed backend, not localhost.
5. Add a CI workflow that runs `npm ci` and `npm run build`.
6. Publish the generated `dist/` directory with GitHub Pages.
7. Test sign-in, refresh/deep links, API calls and error states.

Never put Firebase Admin credentials, service-account JSON, private API keys or backend secrets in Vite variables. Anything prefixed with `VITE_` is exposed to browser users.

### Chatoid — `Chatoid-Real-Time-Communication-Hub`

1. Open Firebase Console → project used by the app.
2. Verify the web app configuration is the intended public client configuration.
3. Configure Authentication providers if the app uses authentication.
4. Review Firestore Security Rules so users cannot read or modify rooms/messages they are not authorized to access.
5. Enable required Firebase products and authorized domains.
6. Test room creation, joining, sending, refreshing and unauthorized access.
7. Do not describe the app as production-secure until authentication and server-enforced authorization are implemented and tested.

### Newszzz — `Newszzz`

1. Rotate any NewsAPI key that was previously committed or exposed.
2. In the backend host, open **Environment / Variables**.
3. Add `NEWS_API_KEY` as a server-side secret.
4. Set the frontend API base URL to the deployed backend.
5. Deploy the Node/Express service.
6. Test search, empty results, rate limits, provider errors and CORS.
7. Confirm the key is not present in browser source, build output or Git history.

### Find Movies — `findmovies` (private)

1. Rotate the exposed TMDB key if it was committed.
2. Add `TMDB_API_KEY` to the backend host's environment variables.
3. Deploy the Node.js proxy/API.
4. Configure the frontend's backend URL.
5. Test search, invalid titles, provider failures and rate limits.
6. Keep the repository private unless it has been reviewed for secrets and is intended to be public.

### CurrencyChange — `currencychange` (private)

1. Rotate the exposed currency-provider key.
2. Add the replacement key as a backend environment secret.
3. Deploy the Express service.
4. Configure the frontend API URL and CORS allowlist.
5. Test supported currencies, invalid currency codes, provider failures and rate limits.
6. Do not place provider secrets in browser JavaScript.

### Weatheroni — `weatheroni` (private)

1. Rotate the previously exposed RapidAPI key.
2. Add `RAPIDAPI_KEY` to the backend host's environment variables.
3. Deploy the Node/Express backend.
4. Set the frontend API base URL.
5. Test valid/invalid locations, provider failures, CORS and rate limits.

### Real-Time-Weather-App

This repository is Python-based. GitHub Pages cannot execute a Python server. First determine whether the current entry point is a command-line script, desktop app or web server. If it is a web server, deploy the Python backend to a Python-capable host and keep only a static frontend on Pages. If it is a CLI/desktop project, document local installation and usage rather than adding Pages.

## 5. Backend, mobile and data projects

### Padhora

1. Open Supabase Dashboard → project → **Edge Functions → Secrets**.
2. Add `PUSH_WEBHOOK_SECRET`.
3. Configure the same secret in the trusted webhook sender.
4. Deploy the Edge Function.
5. Open Supabase → **Database → Policies** and review `profiles_read` and `points_events`.
6. Restrict reads/writes to the authenticated user's permitted records.
7. Test notification delivery, invalid signatures and duplicate webhook requests.
8. Build and test the Flutter app separately; GitHub Pages does not host a Flutter backend.

### FundMF — `fundmf`

1. Open the Render dashboard for the web service and cron service.
2. Add `ALLOWED_ORIGINS` with the exact production frontend origin(s).
3. Add `CAMS_ZIP_PASSWORD` and `KFINTECH_ZIP_PASSWORD` as secrets if the ingestion flow requires them.
4. Add required variables to both services where they are used.
5. Redeploy both services.
6. Test statement upload, invalid archives, NAV refresh and cron execution.
7. Never commit real investor statements, passwords, service credentials or customer data.

### Doc-Vault

1. Open Supabase Dashboard → **Authentication → Users**.
2. Remove seeded demo accounts that must not exist in production.
3. Rotate any shared demo credentials and remove them from documentation.
4. Review Storage policies, database RLS policies and role checks.
5. Verify that case files and evidence are accessible only to authorized roles.
6. Test upload/download authorization with separate test accounts.
7. Do not use real legal or personal documents during development without an approved data-handling process.

### Shinakht — `Shinakht_An_Identity` and `shinakht_test_app`

1. Keep development data synthetic; do not upload real patient records.
2. In Firebase Console → **Firestore Database → Rules**, review every collection rule.
3. Implement pairing-code creation with a short expiry and sufficient randomness.
4. Make code consumption atomic and single-use on the server.
5. Add rate limiting and abuse monitoring.
6. Test expired, reused, guessed and cross-user pairing attempts.
7. Build/test the Flutter client separately.
8. Do not present this as a clinical/medical device or production patient-data platform.

### Campus-Eco

The previous CI run identified a missing `server/data/campus.ts` import from `server/seed.ts`. The repository was not present in the latest owner-repository listing, so verify its current owner/location before changing it.

Once located:
1. Restore the intended seed module or correct the import.
2. Run the package's TypeScript/build scripts locally.
3. Separate simulated demo readings from real meter readings.
4. Add provenance and timestamps to real telemetry.
5. Rerun CI before merging the held change.

### Nimbora

1. Confirm the data source licences and station identifiers.
2. Verify chronological train/validation/test splits to prevent leakage.
3. Re-run the documented evaluation pipeline from a clean environment.
4. Keep model/data artefacts separate from secrets and private datasets.
5. If deploying Streamlit, configure the required environment variables in the hosting service, not in source.
6. Verify the app's forecast horizon, station coverage and model limitations in the UI.

### LightEngine-AI

1. Create a clean Python environment.
2. Install the documented dependencies.
3. Run the dataset generation and training/evaluation scripts.
4. Reproduce reported metrics on the synthetic four-class shape dataset.
5. Keep benchmark claims scoped to that dataset.
6. If deploying Flask, use a Python-capable host; Pages cannot run the Flask server.

### MaskChecker

1. Complete the Pages steps in section 2.
2. Verify the hosted Teachable Machine model URL is still valid.
3. Test camera permissions and image-upload fallback.
4. Add clear privacy notice if images are processed or transmitted.
5. Test in browsers that block camera access by default.

## 6. Developer tools, learning repositories and prototypes

| Repository | Manual steps |
|---|---|
| `AudioBook-Python` | Create a virtual environment; install pinned requirements; test PDF extraction and page ranges; disclose that gTTS sends text to an external service. |
| `DSA_Practice` | Keep problem statements attributed; add compiler standard and run instructions; organize solutions by topic; run sample tests. |
| `QRCodeGeneratorPython` | Install requirements in a virtual environment; test PNG/SVG output, invalid input and output-directory permissions. |
| `PassX` | Do not use for real passwords. Replace plaintext localStorage with a secure design or retain only as a clearly labelled educational demo. |
| `Christmas` | Check embedded Scratch project availability and asset licensing; because source is private, follow section 3 before public hosting. |
| `RockPaperScissors` | Test all three outcomes, reset and responsive layout; follow section 3 before public hosting. |
| `tictactoe` | Test both players' wins, draw, occupied cells, terminal-state lock and reset; follow section 3 before public hosting. |
| `StudNote` | Test all subject links and contact form submission; verify Netlify form settings; follow section 3 before public hosting. |
| `NotesOfTomorrow` | Check every subject/topic link and mobile layout; follow section 3 before public hosting. |
| `shopinone` | It is a UI placeholder, not an e-commerce platform. Either label it as a prototype or complete cart, checkout, payment and security design before claiming commerce functionality. |
| `harshitkumar` | Verify app catalogue content, screenshots and outbound links; follow section 3 before public hosting. |
| `myappstore` | Verify APK ownership, signing, malware scanning, versions and redistribution permissions; do not publish APKs before review. Follow section 3 for the static catalogue. |
| `Harshit-Kumar` | Replace starter docs, run the Astro/Starlight build locally, fix broken links and follow section 3 before public hosting. |
| `studyapp` | Repository is empty in the current inventory. Add a project description, source, license and run instructions before deployment. |
| `TypingSpeedTest` | Verify the deployed page, timer accuracy, WPM calculation, punctuation handling and reset. |
| `Monty-Hall-Paradox-Simulator` | Verify stay/switch logic and compare large-run empirical outcomes with theoretical probabilities. |
| `Tic-Tac-Toe-AI-Engine` | Test minimax decisions, terminal states, draws and mobile input. |
| `Unsearch` | Complete Pages setup; verify Unsplash key restrictions, pagination, loading states and API errors. |
| `MaskChecker` | Complete Pages setup; verify model loading, camera permission and image-upload behaviour. |
| `Chatoid-Real-Time-Communication-Hub` | Verify Firebase config, Authentication, Firestore Rules, room membership and authorization. |

## 7. Collaborator repositories (not owned)

- [Fly High Local](https://github.com/flyhighlocal/flyhighlocal): coordinate deployment and secrets with repository maintainers; do not change ownership settings or publish client data without authorization.
- [DementiaModel VX 26](https://github.com/anish-kumar007/DementiaModel_VX_26): coordinate tests, dataset licensing, model documentation and deployment with the repository owner.

## 8. How to verify every deployment

For every Pages-enabled repository:

1. Open **Actions**.
2. Select the latest Pages workflow.
3. Confirm the workflow run is green.
4. Open **Settings → Pages → Visit site**.
5. Check the browser console and network requests.
6. Test all navigation links and interactive flows.
7. Test mobile viewport and keyboard navigation.
8. Confirm no API secrets or private data appear in page source or network responses.
9. Add the verified URL to the central portfolio only after the site works.

## 9. Important platform limitations

- GitHub Pages serves static files. It does not execute Python, Node.js, PHP or other server-side applications.
- A React/Vite frontend can be hosted on Pages after building it, but its backend must be deployed separately.
- Public Pages sites are publicly accessible. A private source repository does not make the published site private.
- For project sites, the default URL pattern is `https://<owner>.github.io/<repository>/`. Test paths and asset references under that subpath.
- GitHub Pages requires the repository's publishing source to be configured. For a custom Actions workflow, choose **GitHub Actions** under **Settings → Pages → Build and deployment → Source**.

## 10. Scope and exclusions

The current connected owner inventory returned 38 repositories. The separate collaborator inventory and repositories contributed to are not treated as owned. DTU Riders remains excluded as requested. Campus-Eco was mentioned in earlier work but did not appear in the latest owner inventory; verify its current location before acting on it.


## 11. Professional visibility recommendation (38 owned repositories)

**Portfolio curation decision:** `DSA_Practice`, `fundmf-website`, and `fundmf` have been removed from the public portfolio catalogue. This does not delete any repository or change its GitHub visibility.

### Keep private — current recommendation

| Repository | Professional rationale |
|---|---|
| `fundmf` | Company-specific product and financial-data workflows. Keep private unless the company gives written authorization to publish the code and all related IP. |
| `fundmf-website` | Company-specific client application. Keep private and do not showcase source or screenshots without written company approval. |
| `DSA_Practice` | Personal practice repository; excluded from the curated portfolio. Private is reasonable. It may be public if it contains only original code and properly attributed material, but it is not a priority showcase. |
| `PassX` | Password-manager prototype with plaintext browser storage. Keep private and do not represent it as safe for real credentials. |
| `myappstore` | APK distribution repository. Keep private until ownership, signing provenance, licensing and distribution rights are confirmed. |
| `shinakht_test_app` | Identity/pairing-related client app. Keep private until ownership permission, data handling and security are reviewed. |
| `Shinakht_An_Identity` | Keep private unless independent ownership and publication permission are confirmed; identity-related data and security need careful review. |
| `AudioBook-Python` | Keep private if any private PDFs or extracted text are committed. Public source is possible after sample/data review and a clear note about external text-to-speech processing. |
| `calcprivacypolicy` | Keep private until ownership and policy accuracy against the shipped app are verified. |
| `Christmas` | Private is reasonable for a small personal experiment; public is optional after asset/licence checks. |
| `NotesOfTomorrow` | Keep private until content ownership, permissions and linked learning material are checked. |
| `shopinone` | Unfinished commerce UI prototype; keep private or clearly label as a non-production prototype. |
| `studyapp` | Empty repository; keep private or archive until populated. |
| `Harshit-Kumar` | Keep private until starter content is replaced and the docs site is reviewed. |
| `harshitkumar` | Keep private until the app catalogue and linked apps/assets are approved for publication. |
| `StudNote` | Keep private until contact-form handling, personal information and content licensing are reviewed. |
| `tictactoe` | Keep private until polished; can be public after basic test and documentation. |
| `RockPaperScissors` | Same: public is fine after polishing and documentation. |
| `findmovies` | Keep private until exposed API keys are rotated and source/history are reviewed. |
| `currencychange` | Keep private until exposed provider keys are rotated and configuration/history are cleaned. |
| `weatheroni` | Keep private until exposed provider keys are rotated and configuration/history are cleaned. |
| `webgazette` | Keep private until API credentials, source terms and deployment configuration are reviewed. |
| `Doc-Vault` | It is currently public, but should be switched to private if seeded credentials, sample personal data or weak database access rules remain. Reopen public visibility only after remediation. |
| `Chatoid-Real-Time-Communication-Hub` | It is currently public, but should be switched to private if real chat data or unauthorized room/message access is possible. Reopen only after authorization rules are verified. |
| `Padhora` | Public only if independently owned, no private user data/secrets are committed, and database policies are verified; otherwise private until approved. |

### Public portfolio candidates

Public is professionally appropriate for these independently owned projects after a final scan for secrets, private data and unlicensed assets:

- `harshit2k9` — profile README.
- `harshit2k9.github.io` — central portfolio.
- `LightEngine-AI` — ML engineering and reproducibility.
- `Nimbora` — ML forecasting/research; clearly state your individual contribution versus collaborators.
- `Monty-Hall-Paradox-Simulator` — probability simulation.
- `Tic-Tac-Toe-AI-Engine` — algorithmic game AI.
- `TypingSpeedTest` — frontend interaction and measurement.
- `MaskChecker` — browser ML demo; disclose image/camera processing and verify model/assets licensing.
- `Unsearch` — frontend/API integration; keep API credentials out of client code.
- `Real-Time-Weather-App` — public if credentials are not embedded and runtime requirements are documented.
- `QRCodeGeneratorPython` — public after dependency and input/output review.
- `Newszzz` — public only after exposed API keys are rotated and secrets are removed from current files and history.
- `Shoot-The-Enemy-2D-Game-Collision-Engine` — public if all code/assets are yours or appropriately licensed.

### Collaborator repositories

- `flyhighlocal/flyhighlocal` and `anish-kumar007/DementiaModel_VX_26`: do not change visibility; the repository owners decide. Describe only your contribution in your portfolio.

### Before changing visibility

Review the entire Git history, not just current files. Rotate exposed credentials; deleting a secret from the latest commit does not invalidate it or erase earlier history. Check company contracts/IP, datasets, sample records, API terms, licences and third-party assets. GitHub confirms that public repositories are accessible to everyone, and visibility changes can affect forks, Pages, Actions logs, stars and watchers.

- [About repository visibility](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories)
- [Setting repository visibility](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/setting-repository-visibility)
- [Repository security best practices](https://docs.github.com/en/repositories/creating-and-managing-repositories/best-practices-for-repositories)
