# RootMediaManager

Android root app: web scraper, media downloader & root file manager.

## Design language
This project must have a deliberate, distinct visual identity — never the
generic default Android/Material baseline look. Before building any UI, use the
**`design-language`** skill: render 4-5 visual preview images of candidate
directions, let the user choose, then lock the chosen tokens into
`ui/theme/` (`Color.kt`, `Type.kt`, `Shape.kt`) and build consistently.

Rendered candidate previews for this app live in `design-previews/`
(Editorial, Material Expressive, Neo-Brutalism, Retro/Terminal/Cyber). Given
this is a root / power-user file tool, Retro/Terminal/Cyber and Material
Expressive are strong fits — but the user picks.
