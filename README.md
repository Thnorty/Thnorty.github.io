# Thnorty.github.io

Central static site & app-policy hub for projects by **Thnorty** (`https://thnorty.github.io/`).

## Directory Structure
- `app-ads.txt` — Shared root authorized digital sellers file (`https://thnorty.github.io/app-ads.txt`). Keep at root for AdMob / AppLovin / store crawlers.
- `index.html` — Developer hub linking all published apps and contact info.
- `assets/site.css` — Shared responsive stylesheet used by all project & legal pages.
- `_templates/` — Starter HTML templates for adding legal/landing pages to new projects.
- `purrveyor/` — **Purrveyor** (`https://thnorty.github.io/purrveyor/`)
  - `privacy-policy.html` — `https://thnorty.github.io/purrveyor/privacy-policy.html`
  - `terms-of-service.html` — `https://thnorty.github.io/purrveyor/terms-of-service.html`
- `slot-match/` — **Slot Match** (`https://thnorty.github.io/slot-match/`), preserving existing links to `https://thnorty.github.io/SlotMatchGodot/privacy-policy.html`.

## Adding a New Project
1. Create a lowercase folder `<app-slug>/` (for example `my-next-game/`).
2. Copy the files from `_templates/` into `<app-slug>/` and replace the bracketed placeholders.
3. Add a project card to the root `index.html`.
4. Append any network/publisher authorization lines to the root `app-ads.txt` without removing existing app entries.
