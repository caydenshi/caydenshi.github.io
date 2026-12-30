# Cayden Shi — Engineering Portfolio

A responsive, framework-free site. `index.html` is the overview; `hab.html`, `hil.html`, and `early-work.html` are technical case studies. All twelve supplied project and aviation images are stored locally under `assets/`. No build step or asset migration is needed.

## Preview

Open `index.html` or run `python3 -m http.server 8000` in this folder and visit http://localhost:8000.

## Deploy

Create a public GitHub repository named `caydenshi.github.io` and upload the contents of this directory (including the complete `assets/` folder) to its root. Enable Pages under Settings → Pages → Deploy from a branch → main → / (root).

With authenticated GitHub CLI, for a new repository:

```sh
git init -b main
git add .
git commit -m "Launch engineering portfolio"
gh repo create caydenshi.github.io --public --source=. --remote=origin --push
```

If the repository already exists, use its existing checkout instead of recreating it.

## Notes before publication

- GitHub profile: https://github.com/caydenshi. The Cornell email and LinkedIn links are unchanged.
- The original FTC PDFs were not supplied; the Canva embeds and direct links are retained. The three HAB videos are still YouTube embeds. Those external services require internet access.
- A résumé PDF was not supplied; the résumé request remains an email link.
- The original project images are preserved in WebP format. The homepage cockpit photo is a personal aviation detail, not a claim of a specific pilot qualification.
- Confirm the Northrop Grumman Foundation HIP wording and the current Cornell Rocketry project status before publishing. No team-owned code is included.
- The original payload model drawing is retained as historical design evidence, including its original labels; the case-study text does not describe SD logging.
