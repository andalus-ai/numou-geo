# Idrisi Java SDK transition

**Status:** Transition plan; implementation is intentionally incremental.

## Decision

The `andalus-ai/numou-geo` repository remains in place during migration. Its target is the official Java client SDK for the Idrisi platform. The repository will be renamed to `idrisi-sdk` only after the SDK is usable, consumers have migrated, and the old repository identity no longer creates dependency or documentation ambiguity.

Idrisi is the single source of truth for geospatial services, API contracts, geographic data, provider integrations, and authoritative geospatial behavior. This repository is a client of Idrisi; it is not a second geospatial platform.

## Why the transition is staged

The current repository contains the `numou-geo-domain` Maven artifact: provider-neutral Java geographic primitives and deterministic spherical calculations. Existing Numou consumers may already depend on it. Removing or silently redefining those APIs would create avoidable breakage.

During the transition:

- Keep the existing domain artifact available while consumers are inventoried and migrated.
- Add the Idrisi HTTP client as a distinct SDK capability; do not make the legacy domain artifact impersonate a remote service client.
- Do not duplicate routing, geocoding, spatial search, tile catalog, dataset, or offline-package implementations in Java.
- Keep temporary compatibility adapters explicit and testable.
- Deprecate and remove legacy primitives only after their consumers have moved to Idrisi contracts or have a documented reason to retain a local value type.

## Ownership boundary

| Concern | Owner |
|---|---|
| Public geospatial API semantics and compatibility | Idrisi |
| Routing, geocoding, spatial queries, tiles, datasets, offline packages | Idrisi services and their providers |
| API schemas and versioned HTTP contracts | Idrisi |
| Java HTTP transport, authentication configuration, serialization, timeouts, cancellation | Idrisi Java SDK |
| Java request/response facade and ergonomic builders | Idrisi Java SDK |
| Numou business workflows, tenant authorization, consent, retention, and policy | Consuming Numou capabilities |
| Temporary legacy geographic primitives | Existing `numou-geo-domain`, until migration is complete |

A Java convenience type may validate or construct a request, but it must not introduce competing authoritative semantics. For example, a local distance helper must not be presented as a replacement for Idrisi routing or server-side spatial search.

## Target Maven module layout

Introduce modules only when a corresponding Idrisi API contract and real consumer use case exist. The intended boundaries are:

- `idrisi-sdk-core`: configuration, shared errors, request context, and common transport abstractions.
- `idrisi-sdk-client`: client lifecycle, HTTP transport, authentication, timeouts, retries, and service discovery/configuration.
- `idrisi-sdk-spatial`: client facade for Idrisi spatial endpoints.
- `idrisi-sdk-maps`: tile, style, layer, and map-catalog client facade.
- `idrisi-sdk-geocoding`: forward, reverse, and autocomplete client facade.
- `idrisi-sdk-routing`: route and matrix client facade.
- `idrisi-sdk-data`: dataset and layer catalog client facade.
- `idrisi-sdk-offline`: offline package metadata and download client facade.
- `idrisi-sdk-spring-boot-starter`: optional Spring Boot auto-configuration, added only when core client APIs stabilize.

Do not create empty modules just to match this list. The first deliverable should be the smallest useful client for one stable Idrisi API.

## Contract-first generation

Idrisi owns the canonical OpenAPI documents. The Java SDK consumes a versioned, published contract or a pinned contract artifact from Idrisi; it must not maintain a hand-edited copy of the API schema.

Generated API/model code should be isolated from the hand-written facade. Keep generated sources reproducible and avoid editing generated files directly. The facade owns ergonomic naming, request builders, transport configuration, and stable exception mapping.

The current Idrisi repository has a TypeScript SDK directory, but a Java SDK must not assume that every Idrisi API is already fully specified or stable. Before generating a Java client, verify that the relevant endpoint has a reviewed contract, documented authentication, error envelope, pagination/limits, and compatibility policy.

## Client behavior requirements

The SDK must:

- Support an explicit base URL and deployment-specific path prefix.
- Support the authentication mechanism documented by Idrisi; never assume API keys, bearer tokens, or gateway headers without a contract.
- Use bounded connection and request timeouts.
- Make retries opt-in or narrowly safe by default; never retry non-idempotent operations blindly.
- Preserve server error codes and request/correlation identifiers in typed exceptions.
- Support cancellation and resource-safe client shutdown.
- Avoid logging credentials, raw sensitive coordinates, or full request bodies by default.
- Expose pagination and result truncation explicitly where the server contract defines them.
- Keep provider-specific details out of the public Java API unless Idrisi intentionally exposes them as contract data.
- Offer synchronous and asynchronous APIs only where the underlying transport and consumer requirements justify both.

## Migration phases

1. **Boundary and inventory:** document existing artifacts and consumers; freeze new platform-like features in this repository.
2. **Idrisi contract readiness:** publish reviewed, versioned OpenAPI contracts for the first SDK use case, including authentication and errors.
3. **SDK foundation:** add core client configuration, transport, error mapping, and contract tests against a test server.
4. **First service facade:** implement only the first stable service required by a real Numou consumer.
5. **Consumer migration:** migrate one Numou capability at a time; preserve compatibility facades where required and add integration tests.
6. **Legacy retirement:** deprecate unused local geographic functionality only after dependency and source audits.
7. **Repository rename:** rename this repository to `idrisi-sdk`, update Maven coordinates and all consumer references, then publish a migration guide.

## Release and compatibility policy

- SDK major/minor compatibility follows the published Idrisi API contract; the SDK version is independently versioned.
- Generated sources are pinned to a specific contract revision and generator version.
- A change to an Idrisi API contract that breaks a supported SDK operation requires an explicit compatibility review.
- Never infer that a server feature exists merely because a Java facade or generated model can be written.
- Keep a compatibility matrix documenting SDK version, supported Idrisi API versions, and supported Java runtime versions.

## Completion criteria for repository rename

Do not rename the repository until all are true:

1. The Java SDK has at least one production-usable service facade and documented configuration.
2. Maven coordinates and package names consistently identify Idrisi SDK rather than Numou Geo.
3. All active Numou consumers use the SDK where appropriate, with no accidental dependency on retired geospatial implementations.
4. CI, package publishing, documentation, badges, and repository references have been migrated.
5. The migration guide and compatibility matrix are published.
6. The old repository name can safely redirect without breaking package resolution or consumer builds.
