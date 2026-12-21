# Keshu AI — Deployment Monitor

Public static dashboard for the private `harimarar128/personal-ai-assistant` repository.

## Phase 1: publish the dashboard (no Cloudflare needed)
1. Open **Settings → Pages**.
2. Under **Build and deployment**, select **GitHub Actions**.
3. The workflow in `.github/workflows/refresh-monitor.yml` publishes the site automatically on pushes and every 10 minutes.

## Phase 2: show private GitHub commit history
Add one Actions repository secret:
- `SOURCE_REPO_TOKEN`: a fine-grained GitHub personal access token with **read-only Contents** access to `harimarar128/personal-ai-assistant`.

Until this token is configured, the dashboard publishes with its empty starter feed. Once configured, the workflow refreshes commit IDs, safe commit-message summaries, and timestamps every 10 minutes.

## Phase 3: Cloudflare deployment status (later)
When Keshu AI is deployed to Cloudflare Pages, add a Cloudflare API token, account ID, and Pages project name, then extend the workflow to match production and preview deployments to source commit SHAs.

## Privacy
This repository and its Pages site are public. Publish only safe operational metadata. Never publish source files, secrets, user data, conversations, prompts, or private configuration. Commit messages appear publicly; keep them safe for public display. Links to private source commits remain access-controlled by GitHub.
