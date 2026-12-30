# Miniteca pad

A party soundboard, designed for iPhone.

## Publish on GitHub Pages

1. Create a new repository on GitHub. On the free plan it must be public to use Pages.
2. In the repository, go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Push this folder as is to the `main` branch: `public/`, `.github/` and this README.
4. GitHub runs the deployment automatically; you can follow it in the **Actions** tab. When it
   finishes (1-2 min), the address appears under **Settings → Pages**, something like
   `https://YOUR-USERNAME.github.io/miniteca-pad/`.

## Install on the iPhone

1. Open that address in Safari.
2. Share → "Add to Home Screen".
3. Open the app from its icon and load your sounds there.

## Update

In `public/sw.js`, change `VERSION` (for example to `miniteca-v4`), then push your changes to `main`.
Open the app twice while online so it picks up the new version.
