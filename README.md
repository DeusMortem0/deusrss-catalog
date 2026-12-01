# Deus RSS — Community Feed Catalog

Open-source, multi-language RSS & Atom source catalog for **Deus RSS**.

## Structure

```text
catalog/
├── manifest.json   # Supported languages and file mapping
├── tr.json         # Turkish RSS/Atom sources (125 curated feeds)
└── en.json         # English RSS/Atom sources (130 curated feeds)
```

## Entry Schema

Each file inside `catalog/` contains an array of feed objects:

```json
{
  "id": "tr-evrim-agaci",
  "title": "Evrim Ağacı",
  "url": "https://evrimagaci.org/rss.xml",
  "siteUrl": "https://evrimagaci.org",
  "description": "Popüler bilim, evrim, fizik, uzay ve doğa üzerine kapsamlı içerikler.",
  "categories": ["SCIENCE", "CULTURE"],
  "tags": ["bilim", "evrim", "uzay"]
}
```

### Supported Categories
- `NEWS` — News / Gündem
- `TECH` — Technology / Teknoloji
- `SCIENCE` — Science / Bilim
- `ECONOMY` — Economy / Ekonomi
- `CULTURE` — Culture / Kültür
- `GAMING` — Gaming / Oyun

## Contributing
1. Fork this repository.
2. Add your verified RSS/Atom feed to the matching `catalog/<lang>.json` file (one feed can belong to multiple categories).
3. Ensure `url` is unique and points to a valid RSS 2.0 / Atom XML feed.
4. Open a Pull Request — the GitHub Actions workflow validates JSON schema and duplicate URLs automatically.
