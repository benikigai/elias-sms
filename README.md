# elias-sms

Static legal pages (privacy policy and terms and conditions) for the SMS channel of Elias, Ben's personal AI assistant. US carriers require public, stable URLs for these pages before they approve an A2P 10DLC messaging campaign, and this repo serves them through GitHub Pages at <https://benikigai.github.io/elias-sms/>.

**Status:** Reference. Pages are live; content last updated 2026-03-01. Change it only when the SMS program's data handling or opt-in flow changes.

## Where it fits

- The SMS relay and agent that use these terms live in Ben's private Elias repos. This repo holds only the public pages.
- The URLs are registered with the messaging provider's A2P campaign. **Do not rename, move, archive-and-unpublish, or delete this repo** without first updating the campaign registration, or carrier approval can lapse.
- Related public write-up: [`benikigai/elias`](https://github.com/benikigai/elias).

## Layout

```text
index.html                  landing page linking both documents
privacy-policy.html         SMS privacy policy (data collected, retention, opt-out, contact)
terms-and-conditions.html   SMS terms (program description, STOP/HELP keywords, rates)
.github/workflows/pages.yml deploys the repo root to GitHub Pages on push to main
```

## How to update

1. Edit the HTML directly. No build step and no dependencies.
2. Update the "Last updated" date in the page you changed.
3. Push to `main` (or merge a PR). The Pages workflow redeploys within a few minutes.
4. Check the live URLs, then tell the messaging provider if the opt-in or data-use language changed materially.

## Config and secrets

None. The pages are static and public. Do not add account IDs, API keys, or personal contact details beyond the published program contact the carrier registration requires.

## Ownership

Owner: Ben. Expected to change rarely. Open PR #1 (documentation CI, April 2026) can be closed; it adds nothing these pages need.
