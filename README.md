# Keshu AI — Deployment Monitor

Public static dashboard for the private `harimarar128/personal-ai-assistant` repository.

## Privacy
This repository and its Pages site are public. Publish only safe operational metadata. Never publish source files, secrets, user data, conversations, prompts, or private configuration. Commit messages appear publicly; keep them safe for public display. Source commit links remain access-controlled by GitHub.

## GitHub Pages
In **Settings → Pages**, choose **GitHub Actions** as the publishing source.

## Required Actions secrets
- `SOURCE_REPO_TOKEN`: fine-grained PAT with read-only Contents access to `harimarar128/personal-ai-assistant`.
- `CLOUDFLARE_API_TOKEN`: Cloudflare API token with read access to Pages projects/deployments.
- `CLOUDFLARE_ACCOUNT_ID`: Cloudflare account ID.
- `CF_PAGES_PROJECT_NAME`: exact Cloudflare Pages project name.

The workflow will refresh every 10 minutes and can be run manually. It matches Cloudflare deployments to source commit SHAs. Milestone labels default to `Milestone TBD` until a mapping is added.
