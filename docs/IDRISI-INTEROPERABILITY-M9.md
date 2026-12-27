# M9 — Idrisi interoperability contract

**Status:** Proposed; contract and design only. No runtime dependency or spatial-query implementation is implied.

## Decision

Numou Geo remains a provider-neutral Java capability for shared geographic primitives and deterministic semantics. Idrisi remains an independently deployable Rust geospatial platform that owns operational spatial APIs, datasets, storage, ingestion, rendering, geocoding, routing, and offline distribution.

The projects interoperate through documented, versioned wire contracts and conformance fixtures. Idrisi MUST NOT depend on Numou Geo's Java artifacts, and Numou Geo MUST NOT depend on Idrisi services, schemas, or engine SDKs.

## Responsibility split

| Concern | Owner |
|---|---|
| WGS84 point/bounds primitives, canonical units, spherical distance semantics, polyline codec | Numou Geo |
| HTTP APIs, authentication integration, quotas, spatial persistence and query execution | Idrisi |
| Dataset registry, provenance, ingestion, publication, tiles and offline packages | Idrisi |
| Road routing, route matrices, traffic-aware ETA and provider integration | Idrisi |
| Geocoding and address search | Idrisi |
| Tenant ownership, authorization, retention, consent and business eligibility | Consuming Numou capability |
| Cross-language examples and conformance vectors | Shared contract, maintained in both repositories with one canonical specification |

## Interoperability rules

1. Wire contracts are language-neutral (OpenAPI/JSON and, only where justified, protobuf). Rust and Java types are implementation details.
2. Use WGS84 / EPSG:4326 for the default geographic interchange CRS. GeoJSON positions are [longitude, latitude]; named fields and internal GeoPoint constructors must document latitude/longitude order explicitly.
3. Distances and radii crossing an API boundary are expressed in metres. Never infer units from field names or magnitude.
4. Identify the distance model in contract metadata. Numou Geo's current great-circle calculation is a spherical approximation. Idrisi may use a different engine/model for spatial queries; it must not claim numerical equivalence unless conformance tolerances and behavior are demonstrated.
5. Bounds are inclusive. Antimeridian-crossing bounds are represented explicitly and must not be normalized into an ordinary west-less-than-east interval.
6. Coordinate validation rejects non-finite values and out-of-range latitude/longitude. CRS transformations must be real transformations, never relabeling.
7. Precision is preserved at the wire boundary as decimal JSON numbers; consumers must not silently rewrite precision-sensitive persisted values. Encoded polylines are quantized transport data, not archival coordinates.
8. Candidate retrieval and exact predicates are distinct. An index/bounding-box candidate set is never advertised as an exact radius result without a final exact predicate and a completeness guarantee.
9. Routing distance/time is not interchangeable with straight-line distance. Route responses identify the routing profile and graph/dataset version where applicable.
10. API errors distinguish invalid input, unsupported operation, no result, quota/limit, provider unavailable, and internal failure without leaking provider internals.

## Privacy and tenancy

Idrisi authenticates requests through its deployment boundary and enforces resource-level authorization in its services. A tenant identifier supplied by an untrusted client is not proof of tenant membership. Consumers remain responsible for purpose limitation, consent, retention, and whether a location may be disclosed.

Precise coordinates, location histories, and sensitive geometry are excluded from default logs, traces, metric labels, and exception messages. Cross-tenant access must fail closed.

## Conformance fixtures

Maintain shared, language-neutral fixtures for:
- valid and invalid WGS84 coordinates, including non-finite values;
- longitude +180/-180 equivalence;
- inclusive bounds and antimeridian-crossing bounds;
- zero radius, exact boundary, just-inside and just-outside points;
- high-latitude and polar behavior;
- coordinate order in GeoJSON;
- metre conversions and documented distance-model tolerances;
- polyline precision/round-trip expectations (with quantization explicitly allowed).

Each implementation may add tests, but must not weaken shared expectations. Where algorithms intentionally differ, fixtures specify the allowed tolerance or separate named semantics rather than pretending the results are identical.

## Rollout sequence

1. Review this contract in both repositories.
2. Add shared fixture files and cross-language tests without introducing runtime coupling.
3. Publish Idrisi's versioned spatial API contract and document its distance model.
4. Select one concrete consumer (for example Mobility's stored driver-location query) and prove candidate completeness, tenancy isolation, bounded query cost, and exact result semantics.
5. Add a client adapter only when a real consumer needs it; keep Idrisi optional and replaceable.

## Explicit non-goals

- A mandatory Numou Geo service or Idrisi deployment for every Numou consumer.
- A Java dependency inside Idrisi or a Rust dependency inside Numou Geo.
- A universal Location aggregate or shared tenant/authorization model.
- Duplicating geocoding, routing, map tiles, datasets, or PostGIS in Numou Geo.
- Moving Mobility dispatch, driver indexing policy, service coverage, or retention rules into Geo or Idrisi.
