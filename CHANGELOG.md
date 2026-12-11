# Changelog


## [0.5.17] - 2026-12-11

### Fixed
- **The test server could wedge until restarted** (it did on 2026-12-11). With
  only `WEB_CONCURRENCY` × `PUMA_MAX_THREADS` slots (2 × 3 by default), and
  Puma's `worker_timeout` unable to free a single stuck thread, a few requests
  that never finish block every slot.
  - **Per-request time limit, now actually active**: `rack-timeout` (0.7)
    on `ApplicationController`, 180 s by default
    (`RACK_TIMEOUT_SERVICE_TIMEOUT`); its per-request INFO logging is reduced
    to warnings. The limit was written before, but inside
    `if defined?(Rack::Timeout)` with the gem never installed, so it never ran.
    New `spec/request_timeout_spec.rb`; verified that a request sleeping 5 s is
    cut off at the limit (1 s in the check) while ordinary requests are
    unaffected.
  - **`fair_champion_harvester` 0.1.20** (was 0.1.19): time limits on the two
    external steps that had none — Kellogg's Distiller (`timeout`, 30 s,
    `DISTILLER_TIMEOUT_SECONDS`) and the Apache Tika call (`curl --max-time`,
    60 s, `TIKA_TIMEOUT_SECONDS`). Test results now report `Hvst-0.1.20`.

Diagnosed with the project lead after he restarted the wedged
tests.ostrails.eu container; he asked for both fixes.

## [0.5.16] - 2026-10-13

### Added
`test_FM_I3_M_RRO` (`Tst-1.0.0`), the test for the new `FM_I3_M_RRO` metric
("Contains Qualified Links to Related Research Objects"). It is a near-copy of
`test_FM_I3_M_QualRef`, except that the referenced IRI is NOT required to be on
a different host from the metadata, so cross-references between records in the
same database (domain) count towards a pass.

## [0.5.15] - 2026-10-05

### Fixed
`fc_grounded_metadata` and `fc_metadata_uses_fair_vocabularies` pointed their
`metric:` at `FM_I2_M_FAIRVocabSyntax`, which was removed in 0.5.14. They now
point at `FM_I2_M_ResolvabilityOfTerms`. Bumped `Tst-2.0.1` to `Tst-2.0.2` on both.


## [0.5.14] - 2026-10-05

### Added
- `test_FM_I2_M_ResolvabilityOfValues` (FM_I2_M_ResolvabilityOfValues): passes if
  at least one http(s) URI found among the metadata values resolves; fails if URIs
  are present but none resolve; indeterminate if there are no URIs.
- `test_FM_I2_M_ResolvabilityOfTerms` (FM_I2_M_ResolvabilityOfTerms): same logic
  applied to the property terms (predicates). Structural predicates (RDF, RDFS, OWL,
  XHTML vocab, RDFa/XHV) are skipped so that only the vocabularies chosen by the
  provider are assessed.

### Removed
- `test_FM_I2_M_FAIRVocabSyntax`, superseded by the two tests above.


## [0.5.12] - 2026-09-30

### Bump harvester gem
0.1.18 which now has OAI-PMH support and issues a specific user agent header 
to be allowed in to blocked websites



## [0.5.12] - 2026-09-11

### Fixed
`fc_metadata_identifier_in_metadata` and `test_FM_F3_M_MetaIdent` required an
exact string match between the starting GUID and the identifiers found in the
metadata record. For DOIs this meant a bare form (`10.1234/abd.234`) and a
resolver-URL form (`https://doi.org/10.1234/abd.234`) were treated as
different identifiers, so a record correctly self-identifying with one form
failed the test if the assessment was started with the other. Both tests now
accept either DOI form as a match. Bumped `Tst-2.0.0` to `Tst-2.0.1` on
`fc_metadata_identifier_in_metadata` and `Tst-4.0.0` to `Tst-4.0.1` on
`test_FM_F3_M_MetaIdent`.

## [0.5.11] - 2026-09-03

### Fixed
`fc_grounded_metadata` and `fc_metadata_uses_fair_vocabularies` pointed
their `metric:` field at `https://w3id.org/fair-metrics/general/FM_I2_M_FAIRVocab`,
which has never had a TTL file published anywhere in the `FAIRMetrics/Metrics`
repo (confirmed via its GitHub file tree, not just the redirect) — the PURL
303-redirected correctly but the target 404'd. `test_FM_I2_M_FAIRVocabSyntax`
had the same problem pointing at `FM_I2_M_FAIRVocabSyntax`, whose TTL existed
locally but had never been committed to the `Metrics` repo.

As an interim fix (a more specific "groundedness" metric is planned),
retargeted all three tests' `metric:` field at
`https://w3id.org/fair-metrics/general/FM_I2_M_FAIRVocabSyntax`, now
committed and pushed (`FAIRMetrics/Metrics@c30feeb`) and confirmed live,
content-negotiating correctly to `text/turtle`. Bumped `Tst-2.0.0` to
`Tst-2.0.1` on the two retargeted tests.

## [0.5.10] - 2026-09-03

### Fixed
`fc_metadata_persistence`'s `metric:` field pointed at
`https://doi.org/10.25504/FAIRsharing.lEZbPK`, which now 404s (the
FAIRsharing record no longer exists) instead of resolving to the metric's
TTL definition, as the FAIR Champion infrastructure expects. Replaced with
`https://w3id.org/fair-metrics/general/FM_A2_M_MetaLong`, confirmed live
and correctly content-negotiating to `text/turtle`; that metric's own TTL
declares `dqv:inDimension <https://doi.org/10.25504/FAIRsharing.7c4d7f>`,
the exact same FAIRsharing indicator this test already cites in its
`indicators:` field, confirming it's the right match. Bumped `Tst-2.0.1`
to `Tst-2.0.2`.


## [0.5.9] - 2026-08-11

### Fixed
https://github.com/wilkinsonlab/FAIR-Core-Tests/issues/20
https://github.com/wilkinsonlab/FAIR-Core-Tests/issues/19
https://github.com/wilkinsonlab/FAIR-Core-Tests/issues/16


## [0.5.8] - 2026-08-11

### Fixed

- Bumped `fair_champion_harvester` to `~> 0.1.17`, which adds a TTL and a `Cache.purge` method to the harvester's `/tmp` file cache. Previously that cache never expired — once a record was written under `/tmp`, it was returned forever, since `/tmp` inside the container isn't a persistent volume and the only way to clear a stale entry was a full container restart or manually deleting files over SSH. Default TTL is 5 minutes (`CACHE_TTL` env var), short by design since harvested DCAT/TTL records under test change frequently and testers need to see edits reflected quickly.

## [0.5.7] - 2026-08-06

### Fixed

- `fc_searchable`'s "keywords in graph" block fired one SearXNG query per individual keyword triple instead of one combined query for all of them — for a resource with many `keyword`-like triples (e.g. a taxonomy/citation record with a dozen-plus subject terms), this meant a dozen-plus sequential SearXNG searches (each fanning out to every configured search engine) for a single test run. Observed contributing to sustained load on `tests.ostrails.eu`. Now collects all distinct keyword values first and searches them as one joined phrase, matching the pattern already used correctly by the "hash keywords" block earlier in the same file and by `test_FM_F4_M_MetaIndexed` (`fc_searchable`'s intended eventual replacement), which already batched this correctly. Bumped `fc_searchable`'s own `testversion` tag `Tst-3.1.0` → `Tst-3.1.1`.

## [0.5.6] - 2026-08-05

### Fixed

- Bumped `fair_champion_harvester` to `~> 0.1.16`. 0.1.15 adds a hard timeout to the external `extruct` subprocess `Extruct.do_extruct` shells out to: without it, a request whose content-type/magic-bytes didn't get caught as binary (unreliable headers, or just very large/slow HTML) could block a Puma worker thread — and leak an orphaned Python process — indefinitely, since `worker_timeout` only restarts a worker whose *every* thread has stopped responding. This was the primary driver of repeated multi-hour outages on this server (load average 40-50, multiple runaway `python3 extruct` processes, 68 zombie processes observed during one incident). 0.1.16 additionally syncs the `HARVESTER_VERSION` string embedded in every test's `testversion` output, which had drifted out of sync with the gem version.

## [0.5.5] - 2026-07-24

### Fixed

- `config.ru` ran `Sinatra::Application` instead of `ApplicationController`. All routes are registered via `set_routes` inside `class ApplicationController < Sinatra::Application`, which — because each Sinatra::Base subclass keeps its own independent route table — registers them on `ApplicationController`, not on the parent `Sinatra::Application` class. `config.ru` had carried the wrong class since it was written, but the bug was invisible because the container always booted via `run.rb` (`ApplicationController.run!`), never through `config.ru`; switching to `bundle exec puma -C config/puma.rb` in 0.5.0 made Puma load `config.ru` for the first time and exposed it as a 404 on every route. Verified by loading the app and comparing route tables: `Sinatra::Application.routes` was empty; `ApplicationController.routes['POST']` correctly listed `/tests/assess/test/:id`, etc.

## [0.5.4] - 2026-07-24

### Fixed

- `config/puma.rb` crash-looped on startup (`undefined method 'backlog'`): Puma has never had a standalone `backlog` DSL method — it's only settable as a query parameter on the `bind` URL. Also removed the redundant `port` directive, which combined with the explicit `bind` call to register the same address twice (`config.options[:binds]` showed `["tcp://0.0.0.0:8282", "tcp://0.0.0.0:8282"]`). Verified by loading the config directly through `Puma::Configuration` — single bind, correct worker/thread/timeout values.

## [0.5.3] - 2026-07-24

### Changed

- Renamed the `RAILS_MAX_THREADS` env var (introduced in 0.5.0) to `PUMA_MAX_THREADS` in `config/puma.rb` and `docker-compose.yml`. This is a plain Sinatra app with no Rails involved; the old name was copied from common Puma/Heroku boilerplate and was misleading about what actually reads it.

## [0.5.2] - 2026-07-24

### Changed

- Removed `startpage` from the SearXNG engine list (`searxng-config/settings.yml`): under real traffic it was the most frequent offender, getting fully CAPTCHA'd (locking it out for a full hour per SearXNG's own `suspended_time`) rather than just briefly rate-limited.
- `fc_searchable` and `test_FM_F4_M_MetaIndexed` now track which phrases they've already searched within a single test run and skip re-querying SearXNG for a duplicate (each query fans out to every configured engine, so a resource whose title/keywords/graph-title/graph-name/graph-keywords clauses overlap was generating several redundant outbound searches per single `assess/test` call). Both tests keep their own independent copy of this logic, consistent with their existing separate SearXNG clients/error classes.

## [0.5.1] - 2026-07-24

### Changed

- Tuned the resource limits and Puma concurrency added in 0.5.0 to the production host's actual capacity (4 cores / 7.8GB RAM, no swap): `tests` now gets `cpus: 2.0` / `mem_limit: 3g` with `WEB_CONCURRENCY: 3`, `tika` gets `cpus: 0.75`. Combined container limits leave roughly 0.75 core and 3.3GB for the host, `searxng`, and OS overhead so the host stays responsive under peak load.

## [0.5.0] - 2026-07-24

### Changed

- The container now runs `bundle exec puma -C config/puma.rb` instead of `ruby run.rb`, with worker/thread counts and a bounded connection backlog set explicitly (`config/puma.rb`). Previously concurrency was whatever Sinatra's/Puma's untuned defaults happened to be, with no cap on how many test executions could run at once.
- `docker-compose.yml` now sets `mem_limit`/`cpus` on `tests`, `searxng`, and `tika` (overridable via env vars) and `restart: unless-stopped` on `tests`. Under heavy legitimate load the container was able to consume all host CPU/memory, taking down the Docker host itself (including SSH access) rather than just failing its own requests.

## [0.4.1] - 2026-07-24

### Changed

- 'fc_data_identifier_in_metadat' changed to point to the correct metric (FM_F3_M_DataIdent)


## [0.4.0] - 2026-07-23

### Changed

- `fc_searchable` and `test_FM_F4_M_MetaIndexed` now query a self-hosted SearXNG metasearch instance instead of the paid Microsoft Bing Web Search API, removing per-query billing and the `BING_API` key requirement. `docker-compose.yml` now runs a `searxng` service alongside `tests`.
- Both tests now build the list of candidate resource URIs (`target_uris`) once from the harvested metadata plus the tested GUID, fixing a latent bug where an unassigned `finalURI` local variable would raise `NoMethodError` as soon as a search engine returned results.
- SearXNG request failures (unreachable service, non-2xx response, unparseable JSON) are now raised as `SearxngError` and caught around the whole search flow, so a backend outage now yields an `indeterminate` result instead of an unhandled 500.

### Removed

- The `BING_API` environment variable and the Bing-calling code paths (`callBing`/`callBing2`) are gone; `BING_API` is no longer read anywhere.

## [0.3.6] - 2026-06-30

### Changed

- Updated `fair_champion_harvester` dependency to `~> 0.1.14`, which fixes a critical cache collision bug: `Cache.checkRDFCache` was matching on byte-count instead of MD5 hash, causing wrong RDF graphs to be returned for unrelated resources after days of accumulated cache files. Symptom was completely incorrect metadata (from a different dataset) being returned, disappearing on service restart. Fixed by keying the cache lookup directly on `MD5(body)`, consistent with the write path.

## [0.3.5] - 2026-06-30

### Changed

- Updated `fair_champion_harvester` dependency to `~> 0.1.13`, which fixes JSON-LD context expansion: remote `@context` URLs (e.g. `http://schema.org`) are now resolved during parsing so that `@type: @id` coercions are applied correctly. Properties like `schema:license` now produce IRI resources rather than string literals, allowing FAIR license assessment tests to pass for datasets such as ESRF DOIs.

## [0.3.4] - 2026-05-27

- Previous release.
