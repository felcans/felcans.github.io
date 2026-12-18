# Forgebound GitHub Pages

This repository deploys the generated Forgebound site to [felcans.github.io](https://felcans.github.io/).
The publishable files are stored in `site/`; the app source of record remains in `felcans/forgebound`.

The Pages workflow publishes `site/` on pushes to `master`. To update the deployment, build Forgebound and replace the contents of `site/` with the generated `dist/` files before pushing.
