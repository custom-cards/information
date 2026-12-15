# Information - custom-cards

This organisation is a shared space for community-made custom cards for Home Assistant.

It is **not** a store, and it is not a replacement for the official Home Assistant documentation. Cards are discovered and installed through the **Marketplace** - HACS, built into Home Assistant since 2026.11 - which reads the catalog in [hacs/default](https://github.com/hacs/default).

## What lives here

- Card repositories. Each repository is one item of type `plugin` for the Marketplace and HACS.
- [boilerplate-card](https://github.com/custom-cards/boilerplate-card) - the reference template for a new card.
- [custom-card-helpers](https://github.com/custom-cards/custom-card-helpers) - helper library for card authors. Not installable.
- [custom-card-devcontainer](https://github.com/custom-cards/custom-card-devcontainer) - development environment. Not installable.

## Index

[INDEX.md](INDEX.md) lists every repository with its catalog status, latest release, last push, topics and whether it has a `hacs.json`. [repos.json](repos.json) holds the same data for machines. Both are generated:

```bash
GITHUB_TOKEN=... python3 scripts/generate_index.py
```

A scheduled workflow regenerates them. Do not edit them by hand.

## How a card reaches the Marketplace

There is no organisation-wide entry. The catalog lists repositories one by one, and a repository holds exactly one item of one type, so every card needs its own entry. The pull request has to come from the repository owner or a major contributor, from a personal GitHub account - not from this organisation.

Per repository, the Marketplace and the catalog expect:

- a public GitHub repository with a `hacs.json` in the root that has at least `name`;
- a JavaScript file named after the repository (`<name>.js`, `<name>.umd.js` or `<name>-bundle.js`), or `filename` in `hacs.json`;
- the built file attached to the latest GitHub release, or in the repository root, or in `dist`;
- a description, topics, issues enabled, and a README with images;
- at least one published GitHub release - a tag alone is not enough;
- `.github/workflows/validate.yaml` running `hacs/action` with `category: "plugin"`, passing without `ignore`.

See the [Marketplace publishing documentation](https://contributors.home-assistant.io/marketplace/) for the full rules.

## Adding a card to this organisation

- Name the repository `name-card`, for example `weather-card`.
- Include the built `.js` file and a README with usage instructions and a configuration example.
- Give the repository a description, topics and issues.
- Contact one of the organisation owners for access.

## History

The previous `repos.json` was an index for the old custom_updater tracker, read by `tracker-card` (archived in 2019). It is kept in [legacy/tracker-repos.json](legacy/tracker-repos.json) and is no longer maintained.
