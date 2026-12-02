# OpenEmber Docs Website

This website is built using [Docusaurus](https://docusaurus.io/), a modern static website generator.

## Installation

```bash
yarn
```

## Local Development

```bash
yarn start
```

This command starts a local development server and opens up a browser window. Most changes are reflected live without having to restart the server.

## Build

```bash
yarn build
```

This command generates static content into the `build` directory and can be served using any static contents hosting service.

## Documentation navigation and translations

`sidebars.ts` defines eight task-based sections and their reading order. Document IDs and filenames remain stable so reorganizing navigation preserves existing URLs and cross-links. The message-package reference is generated from `docs/msgs/` and keeps each package's `sidebar_position`; other pages are explicitly listed in the sidebar rather than globally sorted by their frontmatter positions.

When adding a page, place it in the appropriate sidebar section and add its English counterpart under `i18n/en/docusaurus-plugin-content-docs/current/`. Category labels use stable `key` values, translated in `i18n/en/docusaurus-plugin-content-docs/current.json`. The Chinese and English introductions provide the same reading map. Keep all existing pages reachable when changing navigation, and run `yarn build` to verify both locales and internal links.

## Deployment

Using SSH:

```bash
USE_SSH=true yarn deploy
```

Not using SSH:

```bash
GIT_USER=<Your GitHub username> yarn deploy
```

If you are using GitHub pages for hosting, this command is a convenient way to build the website and push to the `gh-pages` branch.
