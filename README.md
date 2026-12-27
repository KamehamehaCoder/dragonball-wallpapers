# Dragon Ball Wallpapers

Curated, deduplicated, and richly labeled collection of **486 Dragon Ball wallpapers** (`345.05 MB`) with searchable JSON metadata for app integration.

## Repository Structure

```
dragonball-wallpapers/
├── wallpapers/          # 486 original-quality wallpapers with clean descriptive filenames
├── wallpapers.json      # Full searchable catalog (characters, forms, series, styles, colors, tags, URLs)
├── characters.json      # Fast character filter index (slug -> name, aliases, count, wallpaper IDs)
└── README.md
```

## Collection Summary

- **Total wallpapers:** 486 (348 initial + 138 added from batch 2; exact duplicate & near-duplicate excluded)
- **Total size:** 345.05 MB
- **Breakdown:** 367 solo · 76 duo (2 characters) · 38 group (3+ characters) · 5 scenery/objects/unconfirmed
- **Unique characters/subjects:** 76

### Series Breakdown
- **DBZ**: 195
- **DBS**: 89
- **MOVIES**: 74
- **MANGA**: 43
- **DB**: 34
- **DAIMA**: 31
- **DBGT**: 18
- **HEROES**: 1
- **UNKNOWN**: 1

### Top Characters

| Slug | Name | Wallpapers |
|------|------|------------|
| `goku` | Goku | 187 |
| `gohan` | Gohan | 71 |
| `vegeta` | Vegeta | 64 |
| `gogeta` | Gogeta | 29 |
| `piccolo` | Piccolo | 28 |
| `krillin` | Krillin | 23 |
| `broly` | Broly | 21 |
| `bardock` | Bardock | 20 |
| `vegito` | Vegito | 20 |
| `frieza` | Frieza | 18 |
| `future-trunks` | Future Trunks | 18 |
| `bulma` | Bulma | 15 |
| `goku-black` | Goku Black | 15 |
| `shenron` | Shenron | 15 |
| `cell` | Cell | 14 |
| `android-18` | Android 18 | 13 |
| `master-roshi` | Master Roshi | 12 |
| `android-17` | Android 17 | 11 |
| `kid-trunks` | Kid Trunks | 10 |
| `beerus` | Beerus | 7 |
| `goten` | Goten | 7 |
| `chi-chi` | Chi-Chi | 6 |
| `dragon-balls` | Dragon Balls | 6 |
| `jiren` | Jiren | 6 |
| `kid-buu` | Kid Buu | 5 |

*(Full list of all 76 slugs lives in [`characters.json`](characters.json).)*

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
