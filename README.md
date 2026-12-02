# Deus Feed — Community Feed Catalog

Open-source, multi-language RSS & Atom source catalog for **Deus Feed**.

## Structure

```text
catalog/
├── manifest.json   # Supported languages and file mapping
├── tr.json         # Turkish RSS/Atom sources (608 curated feeds)
└── en.json         # English RSS/Atom sources (703 curated feeds)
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
  "categories": ["SCIENCE"],
  "subcategories": ["POPULAR_SCIENCE"],
  "tags": ["popular_science", "science"]
}
```

### Supported Categories & Subcategories (20 Categories, 81 Subcategories)
- `NEWS` (`NATIONAL`, `WORLD`, `POLITICS`, `BREAKING`) — News / Gündem
- `SPORTS` (`FOOTBALL`, `BASKETBALL`, `VOLLEYBALL`, `MOTORSPORT`, `OTHER_SPORTS`) — Sports / Spor
- `TECH` (`CONSUMER_TECH`, `SOFTWARE_DEV`, `AI_DATA`, `CYBERSECURITY`) — Technology / Teknoloji
- `SCIENCE` (`SPACE`, `PHYSICS_NATURE`, `ARCHAEOLOGY`, `POPULAR_SCIENCE`) — Science / Bilim
- `ECONOMY` (`MACROECONOMY`, `BUSINESS`, `STARTUPS`, `MARKETS`) — Economy / Ekonomi
- `FINANCE` (`PERSONAL_FINANCE`, `STOCKS`, `CRYPTO`, `BANKING`) — Finance / Finans
- `GAMING` (`PC_CONSOLE`, `ESPORTS`, `MOBILE_GAMES`, `INDIE_RETRO`) — Gaming / Oyun
- `CULTURE` (`ARTS`, `PHOTOGRAPHY`, `THEATER_STAGE`, `MEDIA_POP`) — Culture & Arts / Kültür ve Sanat
- `CINEMA` (`MOVIES`, `TV_SERIES`, `REVIEWS`, `ANIMATION`) — Cinema & TV / Sinema ve Dizi
- `MUSIC` (`ROCK_INDIE`, `POP_CHARTS`, `ELECTRONIC`, `CLASSICAL_JAZZ`) — Music / Müzik
- `BOOKS` (`BOOK_REVIEWS`, `FICTION_POETRY`, `PUBLISHING`, `COMICS`) — Books & Literature / Edebiyat ve Kitap
- `HISTORY` (`ANCIENT_HISTORY`, `MODERN_HISTORY`, `CULTURAL_HERITAGE`, `MILITARY_HISTORY`) — History / Tarih
- `HEALTH` (`MEDICINE`, `FITNESS`, `MENTAL_HEALTH`, `PUBLIC_HEALTH`) — Health / Sağlık
- `EDUCATION` (`UNIVERSITY`, `EDTECH`, `CAREER`, `EXAMS_SCHOOL`) — Education / Eğitim
- `AUTOMOTIVE` (`CAR_REVIEWS`, `EV_MOBILITY`, `MOTORCYCLES`, `AUTO_INDUSTRY`) — Automotive / Otomotiv
- `ENVIRONMENT` (`CLIMATE`, `RENEWABLE`, `WILDLIFE`, `SUSTAINABILITY`) — Environment & Energy / Çevre ve Enerji
- `TRAVEL` (`DESTINATIONS`, `AVIATION_TRANSIT`, `OUTDOOR_ADVENTURE`, `BUDGET_TIPS`) — Travel / Seyahat
- `FOOD` (`RECIPES`, `RESTAURANTS`, `COFFEE_TEA`, `PASTRY_BAKING`) — Food & Drink / Yemek
- `DESIGN` (`ARCHITECTURE`, `INTERIOR`, `GRAPHIC_UI`, `INDUSTRIAL_DESIGN`) — Design & Architecture / Tasarım ve Mimarlık
- `LIFESTYLE` (`FAMILY_HOME`, `FASHION`, `HOBBIES`, `PETS`) — Lifestyle / Yaşam

## Contributing
1. Fork this repository.
2. Add your verified RSS/Atom feed to the matching `catalog/<lang>.json` file (one feed can belong to multiple categories and subcategories).
3. Ensure `url` is unique and points to a valid RSS 2.0 / Atom XML feed.
4. Open a Pull Request — the GitHub Actions workflow validates JSON schema, category minimums, and duplicate URLs automatically.
