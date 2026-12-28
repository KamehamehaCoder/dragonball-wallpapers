# Dragon Ball Wallpapers

Curated, deduplicated, and richly labeled collection of **686 Dragon Ball wallpapers** (`465.39 MB`) with searchable JSON metadata for app integration.

## Repository Structure

```
dragonball-wallpapers/
├── wallpapers/          # 686 original-quality wallpapers with clean descriptive filenames
├── wallpapers.json      # Full searchable catalog (characters, forms, series, styles, colors, tags, URLs)
├── characters.json      # Fast character filter index (slug -> name, aliases, count, wallpaper IDs)
└── README.md
```

## Collection Summary

- **Total wallpapers:** 686 (348 initial + 138 batch 2 + 124 batch 3 + 76 batch 4; exact duplicate & near-duplicate excluded)
- **Total size:** 465.39 MB
- **Breakdown:** 521 solo · 100 duo (2 characters) · 60 group (3+ characters) · 5 scenery/objects/unconfirmed
- **Unique characters/subjects:** 85

### Series Breakdown
- **DBZ**: 260
- **DBS**: 140
- **MOVIES**: 112
- **MANGA**: 76
- **DAIMA**: 37
- **DB**: 35
- **DBGT**: 24
- **HEROES**: 1
- **UNKNOWN**: 1

### Top Characters

| Slug | Name | Wallpapers |
|------|------|------------|
| `goku` | Goku | 256 |
| `vegeta` | Vegeta | 102 |
| `gohan` | Gohan | 99 |
| `gogeta` | Gogeta | 40 |
| `goku-black` | Goku Black | 36 |
| `piccolo` | Piccolo | 32 |
| `broly` | Broly | 28 |
| `frieza` | Frieza | 27 |
| `krillin` | Krillin | 26 |
| `future-trunks` | Future Trunks | 25 |
| `vegito` | Vegito | 25 |
| `bardock` | Bardock | 24 |
| `android-18` | Android 18 | 16 |
| `bulma` | Bulma | 16 |
| `shenron` | Shenron | 16 |
| `cell` | Cell | 15 |
| `kid-trunks` | Kid Trunks | 15 |
| `master-roshi` | Master Roshi | 14 |
| `beerus` | Beerus | 12 |
| `goten` | Goten | 12 |
| `android-17` | Android 17 | 11 |
| `chi-chi` | Chi-Chi | 8 |
| `kid-buu` | Kid Buu | 8 |
| `jiren` | Jiren | 7 |
| `tien` | Tien | 7 |

*(Full list of all 85 slugs lives in [`characters.json`](characters.json).)*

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
