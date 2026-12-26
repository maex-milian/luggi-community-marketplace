# Luggi Community Marketplace

Community-curated OpenAPI specifications ready for one-click setup in [Luggi](https://github.com/maex-milian/luggi).

## Structure

- `v1/marketplace.json` — Marketplace manifest (schema version 1)
- `v1/guides/` — Optional Markdown setup guides referenced by `setupGuideURL`

## Raw Manifest URL

```text
https://raw.githubusercontent.com/maex-milian/luggi-community-marketplace/main/v1/marketplace.json
```

## Contributing

To propose a new connector, open a pull request adding an entry to `v1/marketplace.json` and, optionally, a setup guide in `v1/guides/<id>.md`. Never include secrets, tokens, or client IDs in marketplace entries.
