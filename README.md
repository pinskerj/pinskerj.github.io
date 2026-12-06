# pinskerj.github.io

Public static files served by GitHub Pages at https://pinskerj.github.io/. Nothing personal lives here.

## What it holds

| Path | What it is | Used by |
|---|---|---|
| `.well-known/appspecific/` | Tesla Fleet API public key | Tesla, to verify the app's requests |
| `status-match/RuleBook.json` | Rule book for the Status Match Mac app: loyalty programs, tiers, and the known status matches, challenges and partner links between them | Status Match downloads it at launch (https://pinskerj.github.io/status-match/RuleBook.json) |

## Notes

- The `.nojekyll` file is required: GitHub Pages runs Jekyll by default, which ignores
  dot-directories, so `.well-known/` would 404 without it.
- **Status Match rule book:** edit `status-match/RuleBook.json`, set `updated` to today's date
  (and bump `version`), then push. The app picks up the newer file on its next launch — no rebuild.
  Keep each link's `id` stable; the app's match log refers to them.
