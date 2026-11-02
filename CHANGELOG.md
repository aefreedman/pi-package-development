# Changelog

## Unreleased

## 0.6.2 - 2026-11-02

- Refresh the exact Pi development validation baseline to 1.5.0 without changing optional host peers.
- Verify compiled extension loading and host argument coercion/rejection with a local scripted model; reject invalid scaffold requests before dispatch.
- Prefer package-local Pi for owned evals and reject runtimes that differ from the manifest validation pin before trials.

## 0.6.1 - 2026-10-13

- Refresh exact Pi development dependencies to stable 1.2.0; derive validation expectations from package.json and retain strict installed-version checks.

## 0.6.0 - 2026-10-12

### Added

- Native skill-eval review/bootstrap contracts with bounded safe findings/plans, confirmation refusals, scaffold stage and rollback receipts. Keep successful review findings separate from execution failure.

- Versioned, producer-validated native session envelopes, exact opaque references, structured errors and independent 8 KiB direct / 32 KiB native budgets without reducing page capacity for duplicated channels.

### Changed

- Align development validation with Pi 1.1.0; consumer-managed Pi peers remain unchanged.
- Bound skill-eval adapter details to safe public projections instead of absolute package roots or raw config-bearing messages; keep producer result interfaces and scaffold effect uncertainty intact.

### Fixed

- Do not fail an otherwise successful trusted-publishing run while npm propagates metadata; keep the pre-publish identity guard.

## 0.5.4 - 2026-09-29

### Changed

- Pin TypeScript 7.0.2; align direct Node types with the runtime floor; require Node >=22.19.0 for the Pi runtime.
- Ship freshly compiled extension JavaScript without internal declarations or maps referencing omitted source; retain all skill-eval starter assets.

- Account for bounded Pi 0.99 nested tool-call metadata separately from top-level session totals. Query child observations with parent-result provenance, redacted argument shapes, recorded status/duration, and explicit incomplete coverage; no child results or semantic outcomes are inferred.
- Update the Pi SDK development and validation baseline to 0.99.1 (host peers remain wildcard).

## 0.5.3 - 2026-09-21

### Changed

- Update Pi development dependencies and validation baseline to 0.87.0.

## 0.5.2 - 2026-09-20

### Fixed

- Support Pi 0.86 transcript system patches and arbitrary usage entries, including cache warming, as non-observation metadata while preserving native tool-call ancestry. Disclose malformed recognized patch/accounting fields as incomplete coverage.

### Changed

- Update the development/test Pi baseline to 0.86.1; consumer-managed Pi hosts remain governed by the existing wildcard peer dependency.

## 0.5.1 - 2026-09-14

### Fixed

- Prioritize bounded recent-session scan candidates by observed file mtime while checking entry, deadline and cancellation bounds during streaming directory enumeration. Event timestamps remain the only event-selection clock; partial metadata traversal ranks only its observed subset and does not promise global deterministic newest-file coverage.
- Discard oversized JSONL records without retaining their bodies, resume at the next line, preserve physical locators, and disclose oversized-record omissions (also counted in unsupported records; do not sum those counters).

## 0.5.0 - 2026-09-10

### Security

- Update the development/test Pi baseline to 0.85.1 and refresh the lockfile to resolve patched `brace-expansion` 5.0.9 and `undici` 8.9.0. Consumer-managed Pi hosts must be updated separately; peer compatibility ranges are unchanged.

### Changed

- Replace diagnostic session ranking, inferred recovery/concurrency/corrections and source-marker “fixed” claims with unreviewed typed-signature leads. Preserve selection/time/native-call accounting; intentionally retire diagnostic knobs and outputs in evidence schema 2, with resume argument compatibility documented.

### Added

- Add `pi_query_session` for one-query lead resolution, exact report-local event/call/ancestry provenance, counterexample lookup and selector-bound pagination. Bound complete result serialization to 8 KiB, omit untrusted source text and identifiers, and retain only a bounded private memory index with 15-minute expiry, explicit release, shutdown cleanup and page-source staleness checks.
- Add deterministic registration-level retrieval, privacy, paging, lifetime, provenance and negative-control regression tests plus synthetic retrieval work/byte measurements; no model/provider efficiency claim.

### Fixed

- Make evidence follow-up actionable with vetted literal public tool labels and an explicitly opted-in exact event/call/context source-locator query. Default output still omits local paths and private names; local disclosure requires inspection authorization and retains byte, scope, freshness and expiry guards. Add an aggregate triage → locator → native read regression.
- Disclose unsupported or malformed role-specific content blocks without interpreting them as executions, and prevent supplied result IDs from binding internal missing-ID placeholders. Preserve valid sibling blocks, native states and explicit absent-ID legacy joins.
- Account for native session header identities, exact copied lineage history, unsupported containers, inclusive UTC event windows, and partial coverage with bounded cancellable JSONL scans.
- Integrate corpus accounting into session analysis, strictly join tool IDs within branch ancestry, support string/image user content and assistant terminal errors/aborts, and separate native/package outcomes from unverified text leads. Unknown formats, outcomes and incomplete joins remain explicit; message timing does not prove execution latency or timeout effects.

## 0.4.0 - 2026-08-09

### Added

- Merge the package-owned behavioral-eval workflow, starter assets, `building-skill-evals` skill, and `skill_eval_bootstrap`/`skill_eval_review` tools from `pi-skill-evals`.

## 0.3.0 - 2026-08-06

### Added

- Moved `pi_analyze_session`, `/analyze-session`, and their synthetic regression coverage from `pi-extras` into the package-development package.

## 0.2.0 - 2026-08-05

- Add the moved `streamlining-skills` skill with Pi-native discovery, frontmatter, and explicit on-demand reference guidance.
- Add the expected `.github/workflows/release.yml` trusted-publishing workflow with resumable npm/gitHead reconciliation and provenance.
- Require release preparation to separate public-repository content from npm consumer artifacts, justify each packed content class, detect local-link lockfiles and unpublished migration narratives, and avoid transient bootstrap documentation while preserving intentionally exported fixtures.
- Retire generic automatic guidance-assembly recommendations while retaining explicit package-reference guidance.
- Exclude development-only tests and behavioral evals from published npm artifacts.
- Add trusted-publishing, first-publication bootstrap, release-identity reconciliation, and partial-success recovery guidance to release preparation, with behavioral eval coverage.
- Updated the Pi development baseline to 0.83.0.

- Use skill-relative progressive disclosure for package-owned audit and release references while retaining public reference registration for independently installed consumers.
- Clarify that prompt ownership is not a smell when explicit invocation is the intentional activation boundary.
- Add `/prepare-package-release` as an explicit entry point for evidence-driven release preparation.
- Add `/package-status` for read-only package repository and publication-state checks.
- Add deterministic reference-registration lifecycle coverage.
- Add package-owned behavioral eval suites for package auditing and release preparation.
- Replace sibling-linked dependency lock entries with portable npm registry resolutions.

## 0.1.0 - 2026-07-28

- Add package-development reference publishing, package auditing guidance, and an `/audit-package` prompt.
- Add evidence-driven public npm release-readiness guidance and a release-preparation skill.
- Build the extension during package preparation and declare public npm access for eventual release.
