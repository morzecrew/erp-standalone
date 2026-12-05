# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

The first `erp` bundle. Everything below is what `erp-standalone` carries at the
head of `main`; the first tagged release seals this section under its version.

### Added

- A `telemetry` parameter: `prometheus` has the backend serve its metrics,
  every API worker in one scrape, at `/metrics` on the loopback health port.
  Off by default
- A generated `state_mac_key`, which signs the session states the backend
  caches in Valkey: a request's session is checked there instead of in
  Postgres. `morzer update` generates it on an existing machine
- The `erp` release bundle — a morzer `application-release`
  (`selfhost/v1alpha1`, morzer 0.8.0 or later) that deploys the whole ERP on one
  Linux machine: `erp-backend` (API and worker), `erp-frontend`, Postgres 18.6
  behind PgBouncer 1.26.1, Valkey 9.1, RustFS 1.0.4 and one Caddy 2.11.7 edge.
- One origin. The edge routes `/v1`, `/v1/*`, `/mcp`, `/mcp/*`, `/health` and
  the protected-resource metadata to the backend and everything else to the
  frontend, so there is no CORS to configure and no cookie domain to widen.
- Secrets as files, never as variables: each service reads what it needs
  through `*_FILE` from `/run/secrets`. Every infrastructure secret — the
  database password, the S3 key and the key material — is generated at `init`
  with one declaration and one owner, so the operator sets only
  `admin_password`.
- A durable Valkey (`aof`, `noeviction`), which holds the login lockouts and
  the realtime stream.
- `apply` and every update migrate before the services start: flyway from the
  migrations image mounted read-only at `/flyway/sql`, then the backend's
  `bootstrap`, which keeps the catalogs and the first administrator that
  already exist.
- A post-apply smoke test on the edge's loopback health port, covering the
  edge, the backend, the API schema and the frontend.
- Backups of the database, the files, the configuration, the encrypted secret
  state and the project's volumes.
- Attachments up to 50 MiB through the edge (413 past 51 MiB), with the WAF in
  detection only — it logs what it would refuse and blocks nothing.
- A pipeline that pins the components' digests, smoke-tests every bundle on a
  fresh install and on an update, signs it with minisign and publishes it to
  `ghcr.io/morzecrew/erp-standalone` behind a rolling `:main` dev channel and
  immutable `X.Y.Z` releases on a rolling `:stable` channel. A release is a tag
  here: it ships the component images a dev build pinned and the dev VM ran,
  and tags each `bundle-X.Y.Z` so the components' retention keeps it.
- The «Ассистент» chat can be turned on. It is off by default; the operator
  sets `assistant_api_key` and `assistant_enabled=true`, and
  `assistant_base_url` and `assistant_model` choose the endpoint.
- The backend and the frontend report their health, so `morzer status` shows
  them healthy or unhealthy rather than only running.
- Tasks an operator runs by name: `morzer task run seed -- --size s` fills an
  empty database with demo data on a dev machine and is refused on a
  production one, and `morzer task run repair` gives back to free stock what
  closed or deleted plans still hold.
- The frontend's sidebar names the release a machine runs, for example
  `v0.0.1-dev.37.g311d7ec`, with the frontend's and the backend's builds in its
  tooltip.
- A `reset` task for a dev machine: `morzer task run reset` drops the database
  and makes it again, deletes Valkey's keys but the realtime stream, then
  migrates and bootstraps, without reinstalling, and leaves it empty but for the
  catalogs and the admin; `morzer task run seed -- --size m` fills it with demo
  data. The secrets, the settings, the certificates and RustFS's files stay

### Changed

- A backup dumps the database with `pg_dump` instead of copying Postgres's
  data directory, and a restore loads the dump with `pg_restore`, on an empty
  volume too. The database's part of a backup went from about 979 MiB, nearly
  all of it the zeros PGroonga preallocates for its indexes, to 1.4–2.3 MB,
  and Postgres keeps serving while it is taken. Valkey and RustFS are copied
  seconds after the dump, never before it; the `number_id` counters are in
  Postgres, in the dump. A backup taken before this restores as it did
- The edge is capped at 1 GiB of memory, and hands back what a burst of open
  screens or uploads took once it ends: caddy sets its Go memory limit from
  the container's
- The edge holds much less memory per open screen: it no longer compresses the
  live event stream, and a `GET` to `/v1/realtime/events` skips the WAF (caddy
  2.11.8). Each open screen held about 1 MB at the edge, and 2,000 of them
  1.5–2.6 GB
- Postgres hands memory back once a query frees it, and PgBouncer keeps 20
  server connections, not 30: both are the re-pinned images' defaults now. Under
  a steady load on a 4 vCPU, 4 GiB host, Postgres's private memory went from
  6.4–7.3 GiB to 2.1–2.3 GiB at the same throughput
- The bundle needs morzer 0.8.0 or later: a machine on an older manager refuses
  it, naming the version it needs.
- Between two releases on one schema, `morzer rollback` returns to the previous
  release: dev builds declare `rollback_safe: true` (a release declares what
  `components.yaml` says), and migrate now reports the database's schema, so
  `rollback`, the update's compatibility check and the unattended gate judge
  against it instead of warning that it is unknown.
- An update that fails after its migrations, on a schema that did not move,
  recovers by itself: the manager returns to the release that was running and
  exits 11, with nothing asked of the operator. A failure in the migrations, or
  after the schema moved, still stops for a person (exit 12), and the way back
  is restoring the pre-update backup.
- The dev channel's version names the last commit that changed `bundle/`, so
  `:main` moves only when `bundle/` changes. A merge that ships nothing new no
  longer publishes a new `*-dev.*` version.

### Fixed

- An update could fail at `bootstrap` right after its pre-update backup and
  stop for a person: PgBouncer refused clients for up to half a minute after
  Postgres restarted. It now retries the login, and looks Postgres up again,
  after one second.
- A restore's smoke test gave up while the backend was still starting. It now
  waits up to 90 s for each path.

### Security

- Every bundle is signed and verified against a trusted key; a machine with
  `--require-signature` refuses anything else.