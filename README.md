# Spotify Listening Analytics — Power BI Dashboard

An end-to-end Power BI project that transforms 10+ years of personal Spotify listening history (~149K rows) into a three-page interactive dashboard covering executive KPIs, behavioral patterns, and album-level drill-downs.

---

## Project Overview

This dashboard turns raw Spotify streaming history into a structured analytics product. Rather than simply reporting totals, the design emphasizes **performance movement, trend direction, and behavioral patterns**, supporting both quick executive scanning and deep exploratory analysis.

The objective was to demonstrate the full BI workflow:
- Data modeling and time-intelligence calculations
- KPI design with year-over-year comparisons
- Behavioral segmentation through visual analytics
- Scalable, drill-through reporting

---

## Dataset

**Source file:** `spotify_history.csv` (extended Spotify streaming history export)
**Records:** ~149,861 listening events
**Date range:** July 2013 – 2024

| Column | Description |
|---|---|
| `spotify_track_uri` | Unique Spotify track identifier |
| `ts` | Timestamp of when the track was played |
| `platform` | Device used (android, iOS, mac, windows, web player, cast to device) |
| `ms_played` | Milliseconds the track was played |
| `track_name` | Title of the track |
| `artist_name` | Artist name |
| `album_name` | Album name |
| `reason_start` | Why the track started (e.g. trackdone, clickrow, autoplay) |
| `reason_end` | Why the track ended |
| `shuffle` | Whether shuffle mode was active (TRUE/FALSE) |
| `skipped` | Whether the track was skipped (TRUE/FALSE) |

---

## Tools & Techniques

- **Power BI Desktop** — modeling, DAX, visuals
- **Power Query (M)** — data cleaning and transformation
- **DAX** — measures, time intelligence, parameters
- **Data modeling** — Date table relationship for time-based analysis
- **What-if parameters** — dynamic filters for the scatter analysis

---

## Dashboard Pages

### Page 1 — Executive Performance Snapshot

A high-level KPI view consolidating album, artist, and track metrics with year-over-year context.

**Visuals:**
- KPI cards: **7,907 Albums**, **4,112 Artists**, **13,665 Tracks** played all-time
- Trend lines (2014–2024) showing listening growth trajectory
- Latest Year vs Previous Year comparison cards with % variance
- Weekday vs Weekend donut charts for each metric
- Top 5 Albums, Top 5 Artists, Top 5 Tracks bar charts
- Slicers: Platform, Is Shuffled?, Is Skipped?

**Purpose:** Quick, insight-driven decision support through clean KPI presentation and clear visual hierarchy.

### Page 2 — Listening Patterns (Behavioral Analytics)

Shifts from reporting to behavioral exploration.

**Visuals:**
- **Hour × Day heatmap** (24 hours × 7 days) — identifies peak engagement windows
- **Scatter plot** — Average Listening Time (min) vs Track Frequency
- What-if parameters for dynamic threshold filtering
- Slicers: Year, Is Shuffled?, Is Skipped?

**Purpose:** Pattern recognition around listening habits and outlier detection in replay vs. engagement behavior.

### Page 3 — Details Dashboard

Album-level drill-down view for granular analysis.

**Visuals:**
- Matrix table grouped by Album with: No. of Albums, No. of Tracks, No. of Artists, Total Milliseconds Played, Average Listening Time (min)
- Totals row aggregating across all albums
- Album name slicer for filtered analysis

**Purpose:** Comparative evaluation across content categories with consistent metric definitions aligned to the executive layer.

---

## Key Insights

| Finding | Detail |
|---|---|
| **Dominant artist** | The Beatles lead with 13.6K plays — 4 of the Top 5 albums are theirs (The Beatles, Past Masters, Abbey Road, Revolver) |
| **Peak listening era** | Listening volume peaked around 2020–2022 across all metrics |
| **Year-over-year decline** | Latest year vs prior: Albums −22%, Artists −26%, Tracks −11% |
| **Late-night listener** | Heatmap peaks at midnight (4,015 plays) and 1 AM (3,985); lowest activity 11 AM–noon |
| **Engagement depth** | Average listening time per track is 2.14 minutes, suggesting frequent sampling/skipping |
| **Total engagement** | 19.2 billion milliseconds played (~5,341 hours / ~222 days) |

---

## Sample DAX Measures

```DAX
PY and YoY tracks KPI = 

Var _latest = [LatestYearTracks]

Var _Previous = [PreviousYearTracks]

Var _YoY = IF(NOT(ISBLANK(_Previous)), DIVIDE(_latest - _Previous, _Previous, 0) ,
                BLANK())

RETURN

IF(NOT(ISBLANK(_Previous)),
    "Vs PY: " & FORMAT(_Previous, "#,##0") & " (" & FORMAT(_YoY, "0,00%") & ")", 
    "NO Data")
```

---

## What This Project Demonstrates

- Designing scalable reporting frameworks with consistent metric layering
- Implementing time-intelligence calculations (YoY, rolling trends)
- Translating raw interaction data into structured decision-support analytics
- Balancing executive KPI views with exploratory behavioral analysis
- Building drill-through hierarchies from summary to detail

---

## Author

**Keerthana Bejgama**

If you found this useful, ⭐ the repo!

