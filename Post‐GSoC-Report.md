# Post-GSoC Report (August 22 - October 14, 2026)

After the coding period ended, I kept working on the connector. It had only been tested on generated data, so I wanted to see how it behaves on real SensorThings deployments and in real catalog software. This page covers that work.

**A fresh branch from main (istSOS4#233)**

- The four GSoC PRs (#195, #204, #208, #210) were closed. Three of them targeted the `STAC` branch, which by then was about four months and 150 commits behind `main`.
- I created `feat-connector` from current `main`, brought all the connector work over, checked that it runs and that the tests pass, and opened #233 against `main`.

**Snapshots of real servers**

- Wrote `sta_snapshot.py`. It downloads a public STA server and loads it into a separate istSOS4 database with the original ids.
- Fraunhofer IOSB air quality (FROST): 5,649 Things, 23,088 Datastreams, 39 reporting networks.
- City of Osnabrück: 760 Things, 2,510 Datastreams.
- To test Things that belong to several Networks, I also loaded the FROST snapshot with one Network per ObservedProperty. 4,673 of its 5,613 Things then belong to 2 to 9 Networks.

**DCAT-AP output did not conform on real data**

- Theme concepts had no `skos:prefLabel`. The generated data never reached this code path, because its ObservedProperty definitions are not URIs.
- A series without a Thing description had no `dct:description`.
- With only `DCAT_PUBLISHER_NAME` set, the publisher was never linked to the Catalog.
- Empty series were emitted, and the licence was also placed on Datasets.
- After the fixes, both snapshots conform to the DCAT-AP 3.0.0 shapes: 1.37M triples for FROST and 149k for Osnabrück. Before the fixes they had 9 and 21 violations. All 28,733 and 3,029 STAC documents validate.
- Ran negative controls (deliberately broken graphs) to make sure the SHACL check fails when it should.

**The DCAT catalog was unavailable for most of every cycle**

- The cache deleted the old catalog before writing the new one. On FROST, `/connector/dcat/*` returned 503 for 482 s of a 528 s cycle.
- Each catalog is now written as a new generation, and one pointer is flipped atomically at the end. A failed cycle leaves the previous catalog served.
- With a 2 Hz probe, every request during a cycle returned 200.
- Cache keys are namespaced per deployment (`CONNECTOR_KEY_PREFIX`), and the Redis host and port are configurable. Before this, two instances on one Redis served each other's catalogs.

**Turtle serialization was quadratic**

- Profiling showed that rdflib spends most of the Turtle serialization in prefix lookup, and rdflib 7.6.0 behaves the same (rdflib#2135).
- Wrote `serialization.py`, which looks up prefixes only for bound namespaces. At 2,000 Datastreams serialization drops from 24.8 s to 2.34 s, and at 11,200 it takes 14.8 s. The output parses back to the same graph.
- With both fixes, a full FROST cycle went from 528 s to 121 s. A 2x2 comparison separates the two effects: the cycle time comes from the serializer, and the outage from the cache.

**Harvest: database vs HTTP**

- Compared the connector's single PostgreSQL query with HTTP harvesting of the same snapshot:
  - PostgreSQL query: 0.31 s
  - one `$expand` + `$top` request: 37.7 s locally, 41 s against the FROST server
  - nextLink pagination: 78 s remote; 761 s and 835 s against istSOS4 (two runs, the second with the connector off)
- The slow pages in istSOS4 come from `$expand=Locations`. At `$skip=5600`, a page of 100 Things takes 0.02 s without it and 21 s with it.
- FROST's `@iot.count` is inexact: it reported 42,417 where enumeration found 23,088.

**Consumer side: pgSTAC and CKAN**

- **STAC.** Loaded the FROST catalog into pgSTAC with stac-fastapi and ran 69 spatial, temporal and property queries. Precision was 1.0 on all of them. Recall was 1.0, except for Datastreams that have no `phenomenonTime`, which a STAC Item cannot carry.
- **Live streams and Datastreams without observations.** A live stream used to be a single instant at its start, so queries for recent periods missed it. It now gets an interval up to build time. DCAT-AP no longer drops Datastreams without `phenomenonTime` (9.6% of Osnabrück). `owl:sameAs` was removed.
- **CKAN.** Set up CKAN 2.11 with ckanext-harvest and ckanext-dcat 2.4.4 and harvested the Osnabrück output.
  - With the default output CKAN imported nothing. ckanext-dcat reads `locn:geometry` only as a literal, while the DCAT-AP shapes require a node.
  - Added `DCAT_GEOMETRY_ENCODING=bbox`, which writes `dcat:bbox` and `dcat:centroid` literals. These conform to the shapes, and ckanext-dcat reads them.
  - CKAN then rejected 487 of the 2,510 records (19.4%), because Thing names such as "GWM Schule (Thiene)" become keywords, and CKAN tags can't contain parentheses. Added `DCAT_KEYWORD_NORMALIZATION=ckan`.
  - With both settings, the output still conforms, and CKAN imported all 2,510 records in 15 minutes. Every record kept its title, description, extents, licence and distributions, and keyword search had recall and precision of 1.0 for all 28 ObservedProperties.
  - Both settings are off by default, because they reduce geometries to bounding boxes and rewrite keywords.

**Tests**

- Added `tests/connector/test_review_fixes.py`, with regression tests for everything above.
- `pytest tests/connector --ignore=tests/connector/validate`: 57 passed. `pytest tests/connector/validate` against a running instance: 4 passed.

**Future work**

- In istSOS4 core:
  - `$expand=Locations` cost grows with `$skip`
  - `$top=0` returns a `nextLink` that loops
  - the Network navigation link is singular
  - `observationType` is limited to 100 characters, but Osnabrück has a 119-character value
  - the API can start before PostgreSQL is ready
- Testing the DCAT-AP output against other harvesters, such as data.europa.eu.
- Paging large STAC and DCAT-AP documents, and keeping catalog history.

**Details can be found in:**

- PR: istSOS/istSOS4 [#233](https://github.com/istSOS/istSOS4/pull/233), branch `feat-connector`
- Cache generations: `api/app/v1/connector/cache.py`
- Serializer: `api/app/v1/connector/serialization.py`
- DCAT-AP fixes and CKAN settings: `api/app/v1/connector/dcat_transformer.py`, `config.py`
- Tests: `tests/connector/test_review_fixes.py`, `tests/connector/validate/`
