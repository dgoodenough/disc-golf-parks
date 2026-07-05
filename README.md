# Disc Golf Host Park Rankings: where a metro major could plant a flag

A data-driven ranking of U.S. parks best positioned to host a **USDGC-equivalent
major**, a metro-based, large-spectator event, distinct from the smaller-town majors
(DDO/Emporia, etc.). It scores **103 candidate parks across 30 metros** on an
eight-dimension rubric and produces two rankings, an Excel workbook, and an
interactive Leaflet map.

## The problem

The USDGC has lived at Winthrop forever, and as disc golf keeps growing I kept
wondering where a big-spectator, metro major could actually work. A scored ranking
felt like a good way to compare parks on the things that matter for spectators, and,
just as much, to learn about strong candidates I'd never have thought of on my own.
So I built one.

## Who it's for

Mostly me, working out my own answer. The PDGA and DGPT are already talking to cities
and parks departments about exactly this, and those conversations weigh far more than
a blue-sky score can. This isn't trying to advise them. It's a framework for
exploring the question and surfacing non-obvious candidates.

## What I built

103 parks across 30 metros, each scored on an eight-axis rubric, producing two
rankings (Blue Sky and Classic), a formatted Excel workbook, and an interactive
Leaflet map you can sort and explore.

## Key product and technical decisions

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

## Impact

Mostly it did the job I wanted: it surfaced candidates I wouldn't have considered.
St. Louis, Fort Worth, and Boise all landed higher than my gut expected, which is
exactly the kind of "huh, I hadn't thought about that one" the ranking was built to
produce.

## V2 roadmap

Honestly, this one stays a fun blue-sky generator. I don't think it has the legs to
become something polished and professional, and that's fine. If I came back to it,
the highest-value change is **richer park metadata** to firm up the judgment-call
axes (amenities, history, beauty) that are hand-scored today.

## How it works

```
candidates.py        103 parks (metro, name, lat/lng, acres, notes) + metro downtown coords
rubric.py            scoring logic, per-metro DG_COMMUNITY, PARK_OVERRIDES
pop_within_radius.py population within a radius via county centroids (2024 Census)
score_parks.py       quick scorer → data/parks_with_pop.csv
build.py             builds the ranked Excel workbook (5 sheets)
build_viz.py         builds parks.json + parks_viz.html (Leaflet map + sortable table)
```

The workbook has five sheets: **Blue Sky Rankings**, **Classic Rankings**, **By
Metro** (within-metro comparison), **Criteria** (the rubric reference), and
**Reference Anchors** (Winthrop / EO / DDO, for sanity-checking the scale).

```bash
pip install -r requirements.txt
python build.py        # → "Disc Golf Tournament Parks - 2026 Refresh.xlsx"
python build_viz.py    # → parks.json + parks_viz.html
```

## Data sources and caveats

- **Population:** U.S. Census Bureau 2024 county population estimates
  (`co-est2024-alldata`) + 2024 county Gazetteer centroids. Both public domain.
- **Acreage:** city park systems, Wikipedia, TPL ParkServe. Cross-check before any
  serious use.
- **Amenities / History / Beauty** are judgment calls. Treat scores as starting
  points, not gospel.
- **Centrality** uses straight-line distance with manual overrides; it doesn't fully
  capture last-mile transit quality.

## License

[MIT](LICENSE).
