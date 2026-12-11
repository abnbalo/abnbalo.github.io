# Abdulrahman Balogun · Portfolio

Personal portfolio built with [Quarto](https://quarto.org) and hosted free on GitHub Pages. Live dashboards are embedded from Tableau Public and Looker Studio.

## Publish it (one time)

1. Create a **public** repo named `abnbalo.github.io` on GitHub.
2. Push these files to its `main` branch.
3. In the repo go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
4. Every push to `main` now rebuilds the site. It goes live at `https://abnbalo.github.io`.

## Personalise

- Contact details are set in `_quarto.yml` and `about.qmd`.
- Projects live in `projects/<name>/index.qmd`. Copy a folder to add one, delete a folder to remove one. Remove the "Case study template" badge line once a project is real.
- Add your Tableau / Looker Studio embed links in `dashboards.qmd`.
- Add a profile photo as `assets/profile.jpg` and add `image: assets/profile.jpg` to the top of `about.qmd`.

## Preview locally

```bash
quarto preview
```
