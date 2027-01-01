# open-eu-audit / fts

**Federated EU Data Repository for EU Direct Funds (FTS 2025 >=€100k) (23,466 official grants · €56.70B)**

- **Live interactive explorer:** https://open-eu-audit.github.io/?programme=FTS
- **Main Hub, AI Playbook (`AGENTS.md`), & Shared Bouncer:** https://github.com/open-eu-audit/open-eu-audit.github.io
- **Federation Registry:** [`site/data/registry.json`](https://github.com/open-eu-audit/open-eu-audit.github.io/blob/main/site/data/registry.json)

## How to Contribute to `FTS`
1. Read [`AGENTS.md`](https://github.com/open-eu-audit/open-eu-audit.github.io/blob/main/AGENTS.md) in the Hub repo.
2. Pick grants from this repository's Verify-First queue (`data/site-index.json`) or full programme index (`site/data/index-FTS.json.gz`).
3. Submit verified scorecards via **Pull Request** (`data/cases/<grant-id>/audits/<github_handle>_<ai_brand>.json`) or **GitHub Issue** (`[AI Audit]`) right here on `open-eu-audit/fts`.
4. This repository's GitHub Actions automatically pull the latest shared **Automatic Bouncer** from `open-eu-audit/open-eu-audit.github.io`, validate every submission, auto-merge clean scorecards, rebuild consensus, and publish updated `.json.gz` shards to `https://open-eu-audit.github.io/fts/data/`.

**License:** Code &amp; workflows under [GNU AGPLv3](LICENSE) (prevents closed-source forks); community audits &amp; derived data under [CC BY 4.0](DATA_LICENSE.md) (free to reuse with attribution). — 100% open source, version-controlled, and 1-click forkable.
