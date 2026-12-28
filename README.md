# Dragon Ball Wallpapers

Curated, deduplicated, and richly labeled collection of **610 Dragon Ball wallpapers** (`414.58 MB`) with searchable JSON metadata for app integration.

## Repository Structure

```
dragonball-wallpapers/
├── wallpapers/          # 610 original-quality wallpapers with clean descriptive filenames
├── wallpapers.json      # Full searchable catalog (characters, forms, series, styles, colors, tags, URLs)
├── characters.json      # Fast character filter index (slug -> name, aliases, count, wallpaper IDs)
└── README.md
```

## Collection Summary

- **Total wallpapers:** 610 (348 initial + 138 batch 2 + 124 batch 3; exact duplicate & near-duplicate excluded)
- **Total size:** 414.58 MB
- **Breakdown:** 454 solo · 94 duo (2 characters) · 57 group (3+ characters) · 5 scenery/objects/unconfirmed
- **Unique characters/subjects:** 84

### Series Breakdown
- **DBZ**: 241
- **DBS**: 114
- **MOVIES**: 98
- **MANGA**: 65
- **DB**: 35
- **DAIMA**: 33
- **DBGT**: 22
- **HEROES**: 1
- **UNKNOWN**: 1

### Top Characters

| Slug | Name | Wallpapers |
|------|------|------------|
| `goku` | Goku | 232 |
| `gohan` | Gohan | 91 |
| `vegeta` | Vegeta | 88 |
| `gogeta` | Gogeta | 35 |
| `piccolo` | Piccolo | 31 |
| `goku-black` | Goku Black | 27 |
| `frieza` | Frieza | 26 |
| `bardock` | Bardock | 24 |
| `krillin` | Krillin | 24 |
| `broly` | Broly | 23 |
| `vegito` | Vegito | 21 |
| `future-trunks` | Future Trunks | 20 |
| `shenron` | Shenron | 16 |
| `bulma` | Bulma | 15 |
| `cell` | Cell | 14 |
| `kid-trunks` | Kid Trunks | 14 |
| `android-18` | Android 18 | 13 |
| `master-roshi` | Master Roshi | 13 |
| `android-17` | Android 17 | 11 |
| `beerus` | Beerus | 11 |
| `goten` | Goten | 10 |
| `chi-chi` | Chi-Chi | 7 |
| `jiren` | Jiren | 7 |
| `kid-buu` | Kid Buu | 7 |
| `whis` | Whis | 7 |

*(Full list of all 84 slugs lives in [`characters.json`](characters.json).)*

## How Search & Multi-Character Tagging Works

- Every recognizable character in an image is listed in its `characters` array.
  - **Example:** A wallpaper featuring both Goku and Vegeta has `characters: ["goku", "vegeta"]` and appears when searching **either** `"goku"` or `"vegeta"`.
- Images with **3+ distinct characters** tag every identifiable character **and** include `"is_group": true` and `"group"` in `tags` — so they appear for any character actually in the image and for `"group"` searches, without polluting unrelated searches (e.g., searching `"broly"` will not return a Buu Saga family image).
- Each entry also ships a pre-built `search_text` string with aliases (e.g., `kakarot`, `super saiyan blue`, `ssb`, `ssgss`, `mui`, `ultra instinct`, `freeza`, `shenlong`).

## Fetching in Your App

- **Catalog JSON:** `https://raw.githubusercontent.com/KamehamehaCoder/dragonball-wallpapers/main/wallpapers.json`
- **Character Index:** `https://raw.githubusercontent.com/KamehamehaCoder/dragonball-wallpapers/main/characters.json`
- **Direct Image URL:** Every item includes its ready-to-use `url` field (`https://raw.githubusercontent.com/KamehamehaCoder/dragonball-wallpapers/main/wallpapers/<filename>`).

### Quick Search Example (JavaScript)

```js
const res = await fetch("https://raw.githubusercontent.com/KamehamehaCoder/dragonball-wallpapers/main/wallpapers.json");
const data = await res.json();

function searchWallpapers(query) {
  const terms = query.toLowerCase().trim().split(/\s+/);
  return data.wallpapers.filter(w =>
    terms.every(term => w.search_text.includes(term))
  );
}

// Returns solo Goku + Goku/Vegeta duos + group art featuring Goku
const gokuWalls = searchWallpapers("goku");
// Returns wallpapers with BOTH Goku and Vegeta
const duoWalls = searchWallpapers("goku vegeta");
// Returns all SSJ4 wallpapers
const ssj4Walls = searchWallpapers("ssj4");
```

### Quick Character Filter (Kotlin)

```kotlin
fun byCharacter(wallpapers: List<Wallpaper>, slug: String) =
    wallpapers.filter { slug.lowercase() in it.characters }

fun byGroup(wallpapers: List<Wallpaper>) =
    wallpapers.filter { it.isGroup }
```
