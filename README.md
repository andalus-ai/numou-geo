# Numou Geo → Idrisi Java SDK

This repository is in a staged transition from the legacy Numou Geo domain capability to the official Java client SDK for [Idrisi](https://github.com/andalus-ai/idrisi).

**Repository identity remains `numou-geo` during migration.** The planned future repository name is `idrisi-sdk`; do not assume the rename or Maven coordinate migration has happened yet.

## Target responsibility

Idrisi is the canonical geospatial platform and source of truth. It owns geospatial APIs, contracts, data, provider integrations, and authoritative behavior. This repository will provide Java client libraries for consuming those APIs.

The Java SDK is responsible for HTTP transport, authentication configuration, serialization, timeouts, safe retries, cancellation, pagination, typed errors, and ergonomic Java service facades. It must not become a parallel geospatial engine or duplicate Idrisi service implementations.

## Current contents

The repository currently publishes the `tech.kayys.numou:numou-geo-domain` artifact. It provides provider-neutral Java geographic primitives:

- validated WGS84 points in decimal degrees (`GeoPoint`);
- great-circle distance and path-length estimates in metres (`GeoDistance`);
- inclusive geographic bounds, including antimeridian-crossing bounds (`GeoBounds`);
- an exact spherical-radius predicate (`GeoRadius`) using canonical distance semantics;
- configurable angular grid bucketing (`GeoGrid`, `GeoGridCell`);
- a provider-neutral precision-5 encoded-polyline codec (`GeoPolylineCodec`).

These are legacy/local domain utilities during the transition. They are not an Idrisi service client, do not provide road routing or stored-location search, and must not be treated as authoritative replacements for Idrisi APIs. See [Spatial Query Contract M7](docs/SPATIAL-QUERY-CONTRACT-M7.md).

## SDK direction

The intended modular SDK boundaries and migration gates are documented in [Idrisi Java SDK transition](docs/IDRISI-SDK-TRANSITION.md). Modules will be introduced incrementally, only when backed by a reviewed Idrisi API contract and a real consumer need.

The contract-first rule is important: Idrisi owns canonical, versioned API schemas. This repository consumes those contracts and isolates generated code behind a stable Java facade. It must not invent endpoints or maintain a competing API schema.

## Ownership boundaries

- **Idrisi:** geospatial API semantics, spatial data, routing, geocoding, map/tile catalog, datasets, offline packages, and provider integrations.
- **Idrisi Java SDK (this repository's target):** Java transport/client behavior and ergonomic client facade.
- **Numou capabilities:** business workflows, tenancy, authorization, consent, retention, and business policy.
- **Legacy `numou-geo-domain`:** temporary compatibility primitives pending consumer migration.

## Build and verification

This repository inherits the repository-neutral `numou-parent` and imports the `numou-bom` published by the Core repository. The checked-in `.mvn/settings.xml` resolves these artifacts from GitHub Packages.

Set `GITHUB_ACTOR` to a GitHub username and `GITHUB_TOKEN` to a token with read access to the `andalus-ai/numu` packages before running Maven:

```sh
mvn -s .mvn/settings.xml -B -ntp -Dstyle.color=never verify
```

The focused legacy Geo reactor can be verified with:

```sh
mvn -s .mvn/settings.xml -B -ntp -f geo-domain/pom.xml verify
```

Do not commit credentials. CI should use the minimum required `packages: read` permission.

## Migration status

- [x] Decision: Idrisi is the single geospatial source of truth.
- [x] Decision: retain this repository during the transition.
- [x] Define Java SDK ownership and target module boundaries.
- [ ] Publish reviewed, versioned Idrisi API contracts for the first Java SDK use case.
- [ ] Implement SDK core transport and typed error handling.
- [ ] Add the first service facade and contract tests.
- [ ] Migrate Numou consumers incrementally.
- [ ] Retire legacy primitives after consumer audit.
- [ ] Rename repository to `idrisi-sdk` after migration gates pass.

## License

A repository license has not yet been selected. Do not assume code or bundled data is licensed for unrestricted reuse until a license file and dataset-specific notices are added.
