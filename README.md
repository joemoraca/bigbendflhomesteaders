# Big Bend FL Homesteaders (Hugo)

Static site about homesteading near Madison and Lee, Florida. Built with [Hugo](https://gohugo.io). **No Node.js, npm, or theme pipeline.**

- Pinned Hugo version: **0.171.0** (`.hugo-version`; set `HUGO_VERSION=0.171.0` in Cloudflare Pages)
- Content: Markdown in `content/` (`orchard.md`, `propagation.md`, `solar.md`, `garden.md`, `wild-plants.md`, `about.md`, home text in `_index.md`)
- Yellow "Draft for Joe to fill in" boxes mark starter text to replace
- Look: `assets/css/main.css`; templates in `layouts/`; home topic cards in `data/topics.yaml`; nav in `hugo.toml`

## Preview / build
```
hugo server        # live preview at http://localhost:1313
hugo --minify      # build into public/
```

## Cloudflare Pages (Git-connected)
Build command `hugo --minify`, output directory `public`, env var `HUGO_VERSION=0.171.0`.

## Custom domain
Pages project -> Custom domains -> add `bigbendflhomesteaders.com` and `www`. Easiest from Cosmotown: change the domain's nameservers to the two Cloudflare ones shown after adding the site to Cloudflare (apex domains need Cloudflare DNS). Then update `baseURL` in `hugo.toml`.
