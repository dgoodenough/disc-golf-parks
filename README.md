# Disc Golf Host Park Rankings: where a metro major could plant a flag

The USDGC has lived at Winthrop forever, and as disc golf keeps growing I kept
wondering where a big-spectator, metro major could actually work. A scored ranking
felt like a good way to compare parks on the things that matter for spectators, and,
just as much, to learn about strong candidates I'd never have thought of on my own.
So I built one.

**160 candidate parks across 48 metros**, each scored on an eight-dimension rubric.
Mostly it did the job I wanted: St. Louis and Fort Worth both landed higher than my gut
expected.

There's no live site. To explore the map, download the repo and open `parks_viz.html` in a browser
(it needs a connection for the map tiles).

## What it does

- **Two rankings**, Blue Sky and Classic, of parks that could host a **USDGC-equivalent
  major**: a metro-based, large-spectator event, distinct from the smaller-town majors
  (DDO/Emporia, etc.).
- **An interactive Leaflet map** with a table you can sort and explore (`parks_viz.html`).
- **A formatted Excel workbook** (`Disc Golf Tournament Parks - 2026 Refresh.xlsx`) with six
  sheets:

| Sheet | What's in it |
|---|---|
| **README** | What the workbook is and how to read it |
| **Blue Sky Rankings** | The primary ranking |
| **Classic Rankings** | The same parks, with the penalty for a weak local scene kept |
| **By Metro** | Within-metro comparison |
| **Criteria** | The rubric reference |
| **Reference Anchors** | Winthrop / EO / DDO, for sanity-checking the scale |

## Key decisions

- **Blue Sky vs. Classic, because the obvious metric punished the right answer.** The
  original methodology penalized a weak local disc golf scene, which dragged down
  exactly the big markets (LA, NYC, Miami) where a major would *plant a flag* rather
  than follow existing turnout. So the primary ranking (Blue Sky) removes that
  penalty while keeping the positive bonuses. The Classic ranking keeps it, for
  contrast.
- **Accessibility without double-counting or bias.** Parking and centrality each pull
  their own weight without stacking on top of one another, and I was deliberate about
  not letting my own pro-transit leanings tip the scale, so a good transit story
  helps a park but doesn't quietly inflate it.
- **Anchor the scale so scores mean something.** Winthrop/USDGC is pinned at 8 (what a
  good major looks like) and the European Open at 7, so any park's total is readable
  against a known reference instead of floating in the abstract.
- **Small-town majors score negative on purpose.** The rubric targets metro events, so
  DDO/Emporia and Harmony Bends intentionally land below zero. That's the scope
  working as intended, not a bug.

## The rubric

Each dimension scores −3 to +3; the dimensions are summed for the Total.

| Dimension | What it measures |
|---|---|
| **Size** | Park acreage (`<50` → `140+`) |
| **Amenities** | Paths → bathrooms → buildings → notable / large structures |
| **Centrality** | Straight-line distance to downtown, with manual transit overrides |
| **Parking** | None → players-only → VIP fans → GA fans |
| **DG Community** | Metro UDisc Health (higher of Variety or Availability) |
| **Population** | People in counties whose centroid is within 100 mi of the park |
| **History** | Narrative hook / age (+) vs. contaminated land, cemetery (−) |
| **Beauty** | Waterfront, tree variety, vistas (+) vs. highway-adjacent, golf course (−) |

## How it works

| File | Role |
|---|---|
| `candidates.py` | 160 parks (metro, name, lat/lng, acres, notes) + metro downtown coords |
| `rubric.py` | Scoring logic, per-metro `DG_COMMUNITY`, `PARK_OVERRIDES` |
| `pop_within_radius.py` | Population within a radius via county centroids (2024 Census) |
| `score_parks.py` | Quick scorer → `data/parks_with_pop.csv` |
| `build.py` | Builds the ranked Excel workbook |
| `build_viz.py` | Builds `parks.json` + `parks_viz.html` (Leaflet map + sortable table) |

```bash
pip install -r requirements.txt
python build.py        # → "Disc Golf Tournament Parks - 2026 Refresh.xlsx"
python build_viz.py    # → parks.json + parks_viz.html
```

## Data sources and caveats

- **This is a blue-sky score, not advice.** The PDGA and DGPT are already talking to
  cities and parks departments about exactly this, and those conversations weigh far more
  than a score can.
- **Population:** U.S. Census Bureau 2024 county population estimates
  (`co-est2024-alldata`) + 2024 county Gazetteer centroids. Both public domain.
- **Acreage:** city park systems, Wikipedia, TPL ParkServe. Cross-check before any
  serious use.
- **Amenities / History / Beauty** are hand-scored judgment calls. Treat scores as starting
  points, not gospel. If I came back to it, richer park metadata to firm up those three
  axes is the highest-value change.
- **Centrality** uses straight-line distance with manual overrides; it doesn't fully
  capture last-mile transit quality.

## License

[MIT](LICENSE).
