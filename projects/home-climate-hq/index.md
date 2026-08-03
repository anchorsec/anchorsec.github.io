---
layout: default
title: Home Climate HQ
---

# Home Climate HQ

*Local-first climate intelligence for a naturally ventilated tropical home*

**Status: Active private prototype**

Architecture notes and selected reusable components may be published later. The application source, home telemetry, device configuration, and precise location remain private.

[← Back to AnchorSec](/)

---

## Problem Statement

Home Climate HQ explores how to make better comfort and moisture-control decisions in a warm, humid, naturally ventilated home where conventional HVAC options are constrained. Relative humidity, dew point, and airflow interact in ways that generic comfort advice doesn't capture well — especially in a home that relies on natural ventilation rather than central air conditioning.

This is an applied local-first data and decision-support system, not a commercial HVAC product.

---

## Current Implementation Concept

High-level architecture, with status labels reflecting real progress rather than aspiration:

- **Backend:** Python — *Implemented*
- **Frontend:** React + TypeScript — *In progress*
- **Persistence:** Local SQLite — *Implemented*
- **Indoor and outdoor environmental sensors** — *Implemented*
- **Durable polling and provenance records** — *Implemented*
- **Temperature and relative-humidity measurements** — *Implemented*
- **Derived psychrometric metrics** — *In progress*
  - Dew point
  - Absolute humidity
  - Vapor-pressure deficit
  - Heat-related metrics where applicable
- **Named rooms and physical openings** — *Implemented*
- **Manually recorded equipment and opening states** — *Implemented*
- **Deterministic climate insights** — *In progress*
- **Historical trends** — *Implemented*
- **Backup and data-custody controls** — *Implemented*
- **National Weather Service observations, forecasts, alerts, and wind context** — *In progress*
- **Detection of significant indoor temperature and moisture excursions** — *Planned*

---

## Design Principles

**Local first**
Sensor history and application state remain on the homeowner's own system.

**Explainable recommendations**
Recommendations are based on transparent calculations and evidence rather than opaque generated text.

**Moisture-aware reasoning**
Relative humidity is not treated as the only moisture metric. Dew point and other temperature-independent or psychrometric metrics are used to distinguish actual moisture changes from temperature-driven RH changes.

**Privacy by design**
Precise location, home telemetry, device identifiers, and occupancy context are excluded from public materials.

**Human in the loop**
The system provides recommendations, alerts, and experiments but does not autonomously control climate equipment.

**Longitudinal evidence**
The project is intended to learn what actually works for the individual home over time rather than relying only on generic advice.

---

## Current Architecture

```text
Indoor / Outdoor Sensors
          |
          v
Local Polling + Provenance
          |
          v
SQLite Historical Record
          |
          +--> Psychrometric Calculations
          |
          +--> Equipment / Opening Events
          |
          +--> NWS Weather Context
          |
          v
Deterministic Insight Engine
          |
          v
Dashboard, Alerts, Trends, and Experiments
```

---

## Current Capabilities

- Multi-room temperature and humidity history
- Indoor versus outdoor comparisons
- Dew-point-based ventilation guidance
- Room and opening identity
- Equipment and opening event tracking
- Poll-health and data provenance
- Verified local backups
- NWS weather context
- Rolling climate-excursion detection
- Responsive local dashboard

---

## Roadmap

### Near Term

- Complete NWS weather and forecast integration
- Validate indoor climate-excursion alerts
- Compare official observations with home outdoor sensors
- Add comfort observations
- Add recommendation outcome tracking
- Add HOA-aware strategy constraints
- Add equipment lifecycle and operating eras

### Later

- Open-Meteo model comparison (treated as model output, distinct from physical station observations and physical home sensors)
- Forecast accuracy scoring against physical outdoor sensors
- LiDAR-derived floor plan
- Draggable sensor placement
- Room-aware heat and moisture maps
- Ventilation-path experiments
- Professional climate consultation exports
- Privacy-controlled AI analysis bundles
- Selected reusable open-source components

---

## Research Questions

- When does natural ventilation cool the home without creating an unacceptable moisture penalty?
- When can moving air improve comfort even if outdoor air is not materially drier?
- Which openings and fan configurations create useful airflow?
- How do results vary by season, time of day, and wind direction?
- Can local sensor history outperform generic comfort advice?
- Which forecast provider best predicts the actual conditions measured at the home?

---

## Technology Summary

| Layer | Technology |
|---|---|
| Backend | Python |
| Frontend | React + TypeScript |
| Storage | SQLite |
| Weather | National Weather Service API |
| Sensors | Consumer environmental sensors |
| Deployment | Private/local |
| Public release | Not yet — scope and licensing under evaluation |

---

## Disclaimer

Home Climate HQ is an experimental personal decision-support project. It is not a substitute for professional HVAC, building-science, mold, electrical, structural, or medical advice.
