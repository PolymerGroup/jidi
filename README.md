# Argolyn Bioscience Inc.

Static corporate and research-reference site for **Argolyn Bioscience Inc.**, a privately held biopharmaceutical company founded in 2002 and based in Durham, North Carolina, discovering peptide drug candidates through non-natural amino-acid substitution.

- Canonical domain: **https://argolyn.com**
- GitHub repository: **https://github.com/PolymerGroup/jidi**
- Cloudflare Worker: **`jidi`** — https://jidi.847563751-a0d.workers.dev
- Publish mode: static HTML, no build step
- Repository root is the asset directory
- Company profile, preclinical pipeline and research reference catalog
- 56 catalog pages / 148 pack configurations
- RP-HPLC, ESI-MS and batch-specific analytical documentation
- **For Laboratory Research Use Only. Not for Human or Veterinary Use.**

## Deployment

Deploy the repository root as static assets to the Cloudflare Worker `jidi`:

```powershell
wrangler deploy . --name jidi --compatibility-date 2026-11-23
```

When DNS is ready, attach `argolyn.com` as the Worker custom domain and redirect `www.argolyn.com` to `argolyn.com`.

## Verify after deployment

- `https://jidi.847563751-a0d.workers.dev/`
- `https://jidi.847563751-a0d.workers.dev/products/`
- `https://jidi.847563751-a0d.workers.dev/products/bpc-157.html`
- `https://jidi.847563751-a0d.workers.dev/sitemap.xml`
- `https://jidi.847563751-a0d.workers.dev/robots.txt`
- `https://jidi.847563751-a0d.workers.dev/llms.txt`

## Search engines and AI crawlers

- Canonical, sitemap and JSON-LD URLs use `https://argolyn.com`.
- `robots.txt` allows GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, anthropic-ai, PerplexityBot, Google-Extended, Applebot-Extended and CCBot.
- `llms.txt` is the company, pipeline and research-reference index for generative answer engines.

## Notes

- Argolyn Bioscience Inc. is a preclinical peptide discovery company. ABS201 and ABS212 are research programs, not approved medicines.
- Analytical traces shown on catalog pages are representative method illustrations; batch-specific data is reported separately.
- Catalog entries are supplied for laboratory research use only.
