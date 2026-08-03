# anchorsec.github.io

Source for [anchorsec.org](https://anchorsec.org), a GitHub Pages site built with Jekyll and the `jekyll-theme-hacker` theme.

## Structure

- `index.md` — homepage
- `_config.yml` — site title, description, theme
- `CNAME` — custom domain (`anchorsec.org`) — **do not remove or change**
- `projects/<slug>/index.md` — individual project pages, served at `/projects/<slug>/`

## Adding a project page

Create `projects/<slug>/index.md` with front matter:

```yaml
---
layout: default
title: Project Title
---
```

Link to it from `index.md` under the `## Projects` section.

## Local preview

This site uses GitHub Pages' default build (no custom plugins or workflow). To preview locally with Jekyll/Bundler installed:

```
bundle exec jekyll serve
```

## Data handling

This is a public repository. Never commit credentials, API keys, private telemetry, precise location data, or other non-public information.
