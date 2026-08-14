# Architecture

## Current implementation

Granthalay is currently a fully client-side SvelteKit application:

```mermaid
flowchart LR
  EPUB[EPUB file] --> Engine[EpubEngine]
  Engine --> Safe[Sanitized chapters]
  Engine --> Assets[Blob asset URLs]
  EPUB --> DB[(IndexedDB)]
  Safe --> Reader[Reader and pagination]
  Reader --> DB
  Worker[Service worker] --> Cache[(Cache Storage)]
```

- `src/lib/epub/engine.ts` owns ZIP, OPF, navigation, CSS, resources, and sanitization.
- `src/lib/db.ts` owns native IndexedDB access.
- Library, details, and reader routes own their corresponding UI workflows.
- `src/service-worker.ts` owns application caching and navigation fallback.

## Planned evolution

Granthalay will evolve in this repository into one modular monolith. Planned modules include
Reader, Library, Identity, Catalog, Commerce, Entitlements, Content, Notification, Publisher,
Administration, and Audit.

The first server version should remain one deployable application and one database. Each module
owns its tables and exposes explicit APIs; modules must not write each other's tables. In-process
events and a transactional outbox should precede external message brokers. Payment, email, and
object-storage providers belong behind replaceable adapters.

Anonymous local importing and reading remain permanent capabilities. The server transition is
future work represented by milestones `v1.1.0` through `v1.4.0`.
