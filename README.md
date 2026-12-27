# Omni Workspace documentation

The website: **https://spacetechbusiness.github.io/omniworkspace-docs/**

This repository only publishes the docs. They are written in the app's repository,
[spacetechbusiness/omniworkspace](https://github.com/spacetechbusiness/omniworkspace) (`README.md` and
`docs/*.md`), and turned into this website by its `scripts/build-docs.mjs`.

The workflow here checks out that repository, builds the site and publishes it to GitHub Pages:

- every 3 hours, only when the docs have changed since the last publish;
- at once, from **Actions → Docs website → Run workflow** (or `gh workflow run pages.yml -R spacetechbusiness/omniworkspace-docs`).

To change a page, edit the `.md` file in the app's repository, not here.
