# Workout Data Normalizer for AiTrainingPlan

A validation tool that catches the silent data quality issues that break AI coaching.

## The Problem

AiTrainingPlan ingests data from Strava, Garmin, Apple Health, Intervals.icu, and Zwift. Each source returns different formats, units, time zones, and often duplicates the same workout. If this data isn't normalized before it reaches the AI layer, every downstream calculation (CTL, ATL, TSB, ACWR) is wrong.

## What This Does

Detects and fixes common data quality issues:

1. **Duplicate Detection** — Same workout logged from multiple sources (fuzzy matching on time, duration, distance)
2. **Timezone Inconsistency** — Workouts with conflicting time zones
3. **Unit Standardization** — Mixed metric/imperial data
4. **Missing Fields** — Critical fields absent (duration, distance, type)
5. **Training Zone Validation** — Zones that don't match sport type
6. **Training Load Recalculation** — Verifies CTL/ATL/TSB calculations

## Why This Matters

The product's differentiator is the "adaptive" coaching loop. But that loop depends entirely on data quality:

- Duplicate workouts → double training load → false overtraining alerts
- Wrong zones → wrong intensity → ineffective training
- Missing fields → broken calculations → bad coaching advice

This is the invisible infrastructure that makes the AI actually work.

## Deploy

```bash
# Option 1: GitHub Pages
# Push to GitHub, enable Pages in repo settings

# Option 2: Any static host
# Just serve index.html
```

## Architecture

Pure client-side JavaScript. No backend required. No API keys. No dependencies.

The validation logic is deterministic and testable — the same approach a production system would use.
