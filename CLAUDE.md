# Notes for Claude

This repo is Padmanabhan Jagan's personal site, deployed by GitHub Pages from `main` (root).
Live: https://padmanabhanjagan.github.io/Jagan_Padmanabhan/

## Standing task: Study bookmarks
Whenever Jagan pastes study resources (links, videos, courses, docs) in chat, add each one to
`study.json`, commit and push to `main` so it appears on `study.html`. Then reply with the
saved items as a short bookmark list.

Each entry:
```json
{
  "title": "Readable title of the resource",
  "url": "https://...",
  "category": "Python | Excel | SQL | Power BI | Statistics | Machine Learning | Career | General ...",
  "tags": ["optional", "keywords"],
  "note": "One line on what it is / why it's useful",
  "added": "YYYY-MM-DD"
}
```
- Fetch the page title when possible; don't invent content about a link you couldn't open.
- Skip duplicates (same URL already in `study.json`).
- Keep `study.json` valid JSON (a single array).
