# Dragon Ball Wallpapers

Curated, deduplicated, and richly labeled collection of **348 Dragon Ball wallpapers** (`218.32 MB`) with searchable JSON metadata for app integration.

## Repository Structure

```
dragonball-wallpapers/
├── wallpapers/          # 348 original-quality wallpapers with clean descriptive filenames
├── wallpapers.json      # Full searchable catalog (characters, forms, series, styles, colors, tags, URLs)
├── characters.json      # Fast character filter index (slug -> name, aliases, count, wallpaper IDs)
└── README.md
```

## Collection Summary

- **Total wallpapers:** 348 (deduplicated from 350 source files; 1 exact duplicate skipped, 1 non-Dragon Ball photo excluded)
- **Total size:** 218.32 MB
- **Breakdown:** 244 solo · 63 duo (2 characters) · 36 group (3+ characters) · 5 scenery/objects/unconfirmed
- **Unique characters/subjects:** 73

### Series Breakdown
- **DBZ**: 129
- **DBS**: 52
- **MOVIES**: 52
- **MANGA**: 41
- **DAIMA**: 31
- **DB**: 27
- **DBGT**: 14
- **HEROES**: 1
- **UNKNOWN**: 1

### Top Characters

| Slug | Name | Wallpapers |
|------|------|------------|
| `goku` | Goku | 160 |
| `gohan` | Gohan | 56 |
| `vegeta` | Vegeta | 51 |
| `gogeta` | Gogeta | 20 |
| `krillin` | Krillin | 20 |
| `piccolo` | Piccolo | 19 |
| `bardock` | Bardock | 18 |
| `vegito` | Vegito | 16 |
| `bulma` | Bulma | 14 |
| `broly` | Broly | 13 |
| `frieza` | Frieza | 12 |
| `future-trunks` | Future Trunks | 12 |
| `android-18` | Android 18 | 11 |
| `shenron` | Shenron | 11 |
| `master-roshi` | Master Roshi | 10 |
| `kid-trunks` | Kid Trunks | 8 |
| `cell` | Cell | 7 |
| `goku-black` | Goku Black | 7 |
| `android-17` | Android 17 | 6 |
| `goten` | Goten | 6 |
| `chi-chi` | Chi-Chi | 5 |
| `android-21` | Android 21 | 4 |
| `dragon-balls` | Dragon Balls | 4 |
| `oolong` | Oolong | 4 |
| `puar` | Puar | 4 |

*(Full list of all 73 slugs lives in [`characters.json`](characters.json).)*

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
