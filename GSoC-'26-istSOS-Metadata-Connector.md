# istSOS Metadata Connector for Data Spaces and STAC

**GSoC 2026 · OSGeo / istSOS**

---

## Project metadata

| Field | Details |
|---|---|
| GSoC year | 2026 |
| Project size | Large (350 hours) |
| Status | Accepted |
| Coding period | May 25 - August 16, 2026 |
| Primary mentor | Claudio Primerano |
| Mentors | Massimiliano Cannata, Daniele Strigaro, Claudio Primerano |
| GSoC page | [summerofcode.withgoogle.com](https://summerofcode.withgoogle.com/programs/2026/projects/UmLEBaWM) |

## Student

| Field | Details |
|---|---|
| Name | Vishmayraj Zala |
| Email | zalavishmayraj@gmail.com |
| GitHub | [Vishmayraj](https://github.com/Vishmayraj) |
| University | Gujarat Technological University, Ahmedabad, India |
| Degree | B.E. Computer Engineering (Semester 5, 2024–2028) |

---

## Abstract

The OGC SensorThings API exposes rich environmental and IoT sensor data, but the metadata describing that data remains invisible to the broader data-sharing ecosystem. Researchers at other institutions, government data portals, and EU data space infrastructure have no standard way to discover what an istSOS4 deployment contains or what it measures.

This project builds a standalone metadata connector that bridges istSOS4 and two open catalog standards: STAC 1.0 for geospatial discovery, and DCAT-AP 3.0 for European data space interoperability. The connector harvests the STA entity graph, transforms it into both formats, and serves live queryable endpoints that any STAC browser or EU open data portal can point at directly, without requiring any changes to the istSOS4 instance itself.

---

## Deliverables

| # | Deliverable | Description |
|---|---|---|
| 1 | Harvesting layer | Paginated async STA client covering Things, Locations, Datastreams, and ObservedProperties with a TTL cache and structured fallback chains for missing spatial and temporal data |
| 2 | STAC transformation layer | Full STA-to-STAC 1.0 mapping: Thing becomes a Collection with spatial bbox and temporal extent, Datastream becomes an Item with assets pointing at the live observation feed |
| 3 | DCAT-AP 3.0 transformation layer | Full STA-to-DCAT-AP 3.0 mapping: Datastream becomes a `dcat:Dataset`, Thing becomes a `dcat:DatasetSeries`, output in JSON-LD, Turtle, and RDF-XML via content negotiation |
| 4 | REST API | FastAPI service exposing the full `/stac` and `/dcat` endpoint families, including a `/health` endpoint and cache management |
| 5 | Test suite | Unit and integration tests covering all mandatory DCAT-AP field mappings, all STAC object types, and edge cases including Things with no Location, Datastreams with no `phenomenonTime`, and open-ended temporal intervals |
| 6 | Deployment stack | Single-command Docker Compose setup bringing up istSOS4 and the connector together, with a deployment guide for operators |
| 7 | Mapping reference docs | Complete field-by-field STA-to-STAC and STA-to-DCAT-AP mapping references, finalized with real data from end-to-end validation |

---

## Pre-application contributions to istSOS4

All PRs are in [istSOS/istSOS4](https://github.com/istSOS/istSOS4).

| PR | Description | Area |
|---|---|---|
| [#34](https://github.com/istSOS/istSOS4/pull/34) | Simplified numeric type check and improved docs in `get_result_type_and_column` | Refactor |
| [#40](https://github.com/istSOS/istSOS4/pull/40) | Added `safe_parse_datetime()` and `extract_iot_id()` safe helpers; integrated them in datetime and association handling | Utils |
| [#69](https://github.com/istSOS/istSOS4/pull/69) | Tests for `get_result_type_and_column` | Testing |
| [#79](https://github.com/istSOS/istSOS4/pull/79) | Migrated unittest to pytest with parametrize for `sta2rest` | Testing |
| [#94](https://github.com/istSOS/istSOS4/pull/94) | Unit tests for `create/functions.py` | Testing |
| [#95](https://github.com/istSOS/istSOS4/pull/95) | Fixed geometry placeholder OR-to-AND condition in `create_entity()` | Bug fix |
| [#99](https://github.com/istSOS/istSOS4/pull/99) | Replaced raw `parser.parse()` calls with `safe_parse_datetime()` across codebase | Refactor |
| [#100](https://github.com/istSOS/istSOS4/pull/100) | Replaced manual `@iot.id` checks with `extract_iot_id()` across codebase | Refactor |
| [#101](https://github.com/istSOS/istSOS4/pull/101) | Added `build_self_link()` utility and refactored self-link construction in preparation for the connector | Feature |
| [#112](https://github.com/istSOS/istSOS4/pull/112) | Replaced deprecated `on_event` startup with lifespan context manager | Fix |
| [#137](https://github.com/istSOS/istSOS4/pull/137) | Comprehensive psycopg2 tests for `result()`, triggers, `selfLink`, and `expand()` | Testing |
| [#138](https://github.com/istSOS/istSOS4/pull/138) | Fixed HistoricalLocation cascade trigger using join table and multi-row handling | Bug fix |
| [#140](https://github.com/istSOS/istSOS4/pull/140) | Integration tests for schema versioning, history triggers, and traveltime views | Testing |
| [#141](https://github.com/istSOS/istSOS4/pull/141) | Fixed Datastream versioning trigger to handle mixed updates correctly | Bug fix |
| [#148](https://github.com/istSOS/istSOS4/pull/148) | Direct psycopg2 tests for `istsos_auth.sql` logic | Testing |
| [#149](https://github.com/istSOS/istSOS4/pull/149) | Stabilized RLS policy generation, safe handling of custom settings, consistent policy naming | Bug fix |
| [#158](https://github.com/istSOS/istSOS4/pull/158) | Consolidated shared database fixtures and removed duplicated setup logic | Refactor |
| [#159](https://github.com/istSOS/istSOS4/pull/159) | Improved test onboarding docs, env setup, and contributor workflow | Docs |

---

## Weekly reports

- [Weeks 1-2 Report](Weeks-1%E2%80%902-Report)
- [Week 3 Report](Weeks-3-Report)
- [Week 4 Report](Weeks-4-Report)

---

## Links

- Repository: [Vishmayraj/istSOS4](https://github.com/Vishmayraj/istSOS4)*
- GSoC project page: [summerofcode.withgoogle.com/programs/2026/projects/UmLEBaWM](https://summerofcode.withgoogle.com/programs/2026/projects/UmLEBaWM)
- OSGeo profile: [wiki.osgeo.org/wiki/User:Vishmayraj](https://wiki.osgeo.org/wiki/User:Vishmayraj)