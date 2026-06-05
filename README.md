# Food Explorer Agent

A **partially observable** restaurant exploration challenge: an agent walks an 80×80 grid world, discovers venues step by step, balances **information gathering** against a **time budget**, and must **`enter`** one restaurant before time runs out.

Data comes from **OpenStreetMap** (live) or a bundled **offline JSON** sample. Agents can be **rule-based** or **LLM-augmented** (OpenAI-compatible API). Each run can export an interactive **HTML map replay**.

---

## 1. Project overview

| Item | Description |
|------|-------------|
| **Goal** | Find and enter the best-matching restaurant under user preferences and a time limit |
| **Observation** | Agent never sees the full map — only what `observe` / `search` reveal |
| **Constraint** | `max_time_minutes` (default 60) — no step cap; simulation ends on `enter` or timeout |
| **Data** | Nominatim geocoding + Overpass API, or `data/restaurants.json` offline |
| **Output** | Console trace + `output/food-map.html` + `output/last-run.json` |

---

## 2. Core idea

```mermaid
flowchart LR
    P[User preferences] --> A[Agent]
    W[Partial world view] --> A
    T[Time budget] --> A
    A --> O[observe]
    A --> S[search]
    A --> M[move]
    A --> C[choose]
    A --> E[enter]
    O --> W
    S --> W
    E --> Done[Simulation ends]
```

1. **Partial observability** — restaurants exist on the map, but the agent only learns names/locations through `observe`, and ratings/prices through `search`.
2. **Time budget** — every action costs minutes; the agent must decide when to keep exploring vs. commit to a venue.
3. **Exploration policy** — carpet zigzag sweep (observe → batch search → move), with LLM involved for choose/enter and late-stage decisions.
4. **Fallback** — if time is low, navigate to the best **already searched** option (cuisine-weight boosted, travel time reserved).

---

## 3. Environment

### Virtual world

| Property | Default |
|----------|---------|
| Grid | 80 × 80 cells |
| Real-world span | ~1 km × 1 km (scales with radius) |
| OSM search radius | **500 m** (`--radius`) |
| Meters per cell | **~12.5 m** (auto-scaled with radius) |
| Observation radius | **~100 m** (~8 cells) |
| Start time | Monday evening (6:00 PM) |

### Data sources

- **Live** (`python main.py --llm`): Nominatim origin + Overpass food POIs (restaurant, café, fast food, food court). Responses cached in `.cache/`.
- **Offline** (`python main.py --offline`): `data/restaurants.json` — 7 Oxford sample venues; agent starts near the cluster centroid.

### Agent types

| Mode | Flag | API needed? |
|------|------|-------------|
| Rule-based | default / `--agent rule` | No |
| LLM (live) | `--llm` | Yes (`OPENAI_API_KEY`) |
| LLM (easy) | `--llm --easy-mode` | No (rule fallback inside LLM shell) |

---

## 4. Actions

| Action | What it does | Time cost |
|--------|--------------|-----------|
| **`observe`** | Scan up to 20 nearest venues; register in `known_restaurants` (name, category, rough position) | 1 min |
| **`search`** | Fetch full details for up to **10** known venues in one batch (rating, price, hours, etc.) | 2 min |
| **`move`** | Explore: **5 cells**/step; navigate to chosen target: **1 cell**/step | 1 min |
| **`choose`** | Lock a target restaurant (must be searched first) | 0.5 min |
| **`enter`** | Arrive at chosen venue → **simulation ends** | 0.5 min |

The agent maintains **memory** of prior search results, passed to the LLM each step.

---

## 5. How to run

### Setup

```bash
pip install -r requirements.txt
cp .env.example .env    # Windows: copy .env.example .env
# Edit .env — set OPENAI_API_KEY for live LLM runs
```

### One-click commands (required entry points)

```bash
# Offline demo — no network, rule agent, exports map replay
python main.py --offline --export-html --no-prefs-prompt

# Live LLM agent — auto-exports output/food-map.html + output/last-run.json
python main.py --llm --prefs-local --prefs-text "Chinese, rating 4+, 40 min" --location "Chinatown, London"

# Rebuild HTML from saved JSON (no re-simulation)
python main.py --from-json output/last-run.json
```

### More examples

```bash
# Rule agent, live OSM
python main.py --agent rule --no-prefs-prompt --location "Paddington, London"

# LLM without API (rule fallback)
python main.py --llm --easy-mode --offline --no-prefs-prompt

# Manual preferences (skip interactive prompt)
python main.py --llm --no-prefs-prompt --cuisines Italian Japanese --max-time 45 --location "Oxford, UK"

# Fresh OSM data (ignore cache)
python main.py --llm --no-cache --location "Chinatown, London"
```

### Smoke tests (stdlib, no extra deps)

```bash
python -m unittest discover -s tests -q
```

### Common flags

| Flag | Description |
|------|-------------|
| `--offline` | Use `data/restaurants.json` |
| `--llm` | LLM agent (auto-exports HTML unless `--easy-mode` / `--no-export-html`) |
| `--export-html` | Write `output/food-map.html` + `output/last-run.json` after run |
| `--from-json PATH` | Rebuild HTML from saved run JSON |
| `--prefs-text` | Natural-language preferences |
| `--prefs-local` | Parse prefs locally (no API for parsing step) |
| `--no-prefs-prompt` | Skip interactive preference prompt |
| `--location` | Nominatim origin query |
| `--radius` | OSM radius in metres (default 500) |
| `--max-time` | Time budget in minutes (default 60) |
| `--easy-mode` | Rule-based logic inside LLM agent (no API calls) |
| `--no-cache` | Disable OSM response cache |

---

## 6. Demo

### Pre-built artifacts (included in submission)

| File | Purpose |
|------|---------|
| `output/food-map.html` | Open in any browser — timeline replay, zoom/pan, toggleable layers |
| `output/last-run.json` | Machine-readable run recording; feed to `--from-json` to rebuild HTML |
| `docs/SAMPLE_RUN_OUTPUT.txt` | Example console log from a successful live LLM run |

### Regenerate demo files

```bash
python main.py --offline --export-html --no-prefs-prompt
# → output/food-map.html, output/last-run.json

python main.py --from-json output/last-run.json
# → refreshes output/food-map.html from JSON
```

### Map replay features

- Timeline scrubber (Play / Prev / Next)
- Layers: chosen venue, preference matches, searched / observed only, dense clusters, explore sector, agent path
- Sidebar: clock, preferences, step reasoning, action history
- Click purple cluster badges for a zoomed venue list

---

## 7. Project structure

```
Food Explorer Agent/
├── main.py                 # CLI entry point
├── config.py               # Simulation tuning (time costs, exploration)
├── requirements.txt        # Runtime deps: openai, python-dotenv
├── .env.example            # Environment variable template
├── README.md
├── docs/
│   └── SAMPLE_RUN_OUTPUT.txt
├── output/
│   ├── food-map.html       # Demo replay (browser)
│   └── last-run.json       # Demo run recording
├── tests/
│   └── test_smoke.py       # Stdlib smoke tests
├── agent/                  # Rule + LLM agents, exploration, scoring
├── data/                   # OSM loader, geocoder, offline JSON, cache
├── environment/            # World builder, action handlers, cuisine match
├── integrations/           # LLM client, preference parser, evaluator
├── models/                 # Agent and world state dataclasses
├── perception/             # Observation radius logic
├── simulation/             # Session API, bootstrap, HTML export
└── utils/                  # Time clock, navigation, distance
```

---

## 8. Configuration (`.env`)

See `.env.example` for the full list. Key variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `OPENAI_API_KEY` | — | Required for live `--llm` |
| `OPENAI_MODEL` | `gpt-4o-mini` | Chat model |
| `OPENAI_BASE_URL` | — | Compatible API proxy |
| `OPENAI_REQUEST_TIMEOUT` | `30` | API timeout (seconds) |
| `NOMINATIM_USER_AGENT` | project default | Required by Nominatim policy |
| `DEFAULT_SEARCH_RADIUS_M` | `500` | OSM search radius |
| `METERS_PER_GRID_UNIT` | `12.5` | Grid scale (m/cell) |
| `SEARCH_BATCH_SIZE` | `10` | Venues per search action |
| `FALLBACK_TIME_BUFFER_MINUTES` | `2` | Start navigating before timeout |

---

## 9. Limitations

- **OSM data quality** — many venues lack cuisine tags or ratings; missing fields are synthesized for simulation.
- **LLM call frequency** — exploration is mostly policy-driven; API calls concentrate on choose/enter and late decisions.
- **Network dependency** — live runs need Nominatim + Overpass (+ OpenAI for full LLM); use `--offline` / `--prefs-local` when blocked.
- **Single-agent CLI** — no multi-user web server; replay is a static HTML file.
- **Time model** — Manhattan grid steps approximate walking; not a routing engine.

---

## 10. Troubleshooting

| Symptom | Fix |
|---------|-----|
| Stuck at “Calling LLM to parse preferences…” | Use `--prefs-local` or `--no-prefs-prompt` |
| `easy mode → rule fallback` | Set `OPENAI_API_KEY` and remove `--easy-mode` |
| Overpass timeout / 504 | Retry, reduce `--radius`, or set `OVERPASS_API_URLS` mirror in `.env` |
| Interactive prompt hangs | Press **Enter on blank line** after typing, or use `--prefs-text` |
| Empty offline map | Ensure `data/restaurants.json` is present; agent starts near sample venues |

---

## 11. Data attribution

- [Nominatim](https://nominatim.openstreetmap.org/) — geocoding
- [Overpass API](https://overpass-api.de/) — POI queries

University research / course demonstration project. Respect [Nominatim usage policy](https://operations.osmfoundation.org/policies/nominatim/) via `NOMINATIM_USER_AGENT`.
