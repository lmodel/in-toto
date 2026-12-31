# Change Log

## 2026-12-31

* **Changed**: the workflow's schedule fires daily at 05:17 UTC, not every Monday at 05:00 UTC, and a scheduled run goes ahead only on the one weekday `KNOWLEDGE_LIBRARIAN_DAY` or the repository's numeric ID names.
* **Changed**: added the `lock` job, which checks the sync patch and its lock against the index before `publish` runs; `.github/workflows/knowledge-sync.yaml` now has four jobs, not three.
* **Changed**: the trigger paths now also include an exhibit's card (`**/exhibit.json`); linked to Documentation site, which this workflow builds and publishes.
* **Changed**: the schedule moved to 06:17 UTC, away from the top of the hour, not 06:00; linked to in-toto LinkML schema, whose domain-schema copy the `validate` job checks the bundle against.
* **Changed**: linked to in-toto LinkML schema, whose domain-schema copy the `pack` job builds as `schema-<tag>-in-toto.yaml`.
* **Changed**: lychee now checks a failed link a second time a minute later and tolerates a repeated 503 from raw.githubusercontent.com as a warning; linked to Security policy, whose word budget the `word-budgets` job enforces.
* **Changed**: linked to The in-toto specification copy, whose files and licence this policy's second bullet covers.
* **Changed**: the job now also closes the issue once the check passes, holds `actions: read` too, and tolerates one week of an unanswered source as a warning rather than a failure, from `scripts/check_upstream_release.py`'s new exit code 2.
* **Changed**: `.github/dependabot.yml` now leaves the sidecar's `ktl` pin to the knowledge sync workflow instead of bumping it itself.
* **Changed**: `scripts/check_upstream_release.py` now exits 2, not 1, for a source that only refused, was busy or broke off, and the workflow fails on that only after a second week running.
* **Changed**: `tests/test_watch.py` also checks which failures `check_upstream_release.py` reads as a source that did not answer, from its new `_unanswered` helper.

## 2026-12-14

* **Changed**: the eight vetted predicates hold 22 classes, not 15, recounted from `src/in_toto_linkml/schema/in_toto_predicates.yaml`.
* **Changed**: README.md says a host imports the copy's shared in-toto layer or slsa v0.7.0's, not both merged into one namespace.
* **Changed**: README.md's Mappings section borrows SPDX 3.0.1, DCAT and EARL 1.0 terms; the schema does not borrow from no other vocabulary.
* **Changed**: `.github/workflows/` now holds eleven files; `codeql.yml` and `scorecard.yml` are standard security scanning with no concept of their own, added to exclusions.
* **Changed**: `website/README.md` also documents `scripts/build.sh preview`, which the concept left out.
* **Changed**: the workflow now has six jobs (earlier, refresh, apply, publish, record, keep); the skill install no longer pins `TRUST_LADDER_SKILLS_REF`, but installs from the `ktl` package `.lokf/pyproject.toml` pins.
* **Changed**: there is no `release` job; the tag check is a step of `pack`. `pack` also builds an evidence table, and `attach` attests build provenance; the Copilot skills step is gated by `KNOWLEDGE_M365_ENABLED`.
* **Changed**: the workflow runs every day at 04:10 UTC, not every Monday; there is no `review` job or `KNOWLEDGE_SYNC_REVIEW_ENVIRONMENT`, only an attached artifact for a person to apply by hand.
* **Changed**: `SPEC.md` is also a trigger path; the `just` step links the sidecar's pinned copy or falls back to its own install, not only a link.
* **Changed**: linked to the in-toto LinkML schema concept, which `lokf-adapt-check` holds `.lokf/schema/in-toto.yaml` to.
* **Changed**: linked to Knowledge Release and Cut a release, which the body already names.
* **Changed**: linked to Update the upstream pins, which the body already names.
* **Changed**: linked to the Knowledge Librarian workflow, which the covenant's four rules for the scheduled librarian describe.
* **Changed**: restored `SECURITY.md`'s citation of `AI_COVENANT.md` for the bundle's truthfulness, and linked the two policies.
* **Changed**: the `validate` job runs only `just lokf-check-refs`, not a separate `just lokf-validate`, and also checks run records.

## 2026-11-15

* **Changed**: sources and text follow the move of `.github/release` to `.release`.
* **Changed**: The concepts that state the project's Python floor or its test matrix say 3.11, since the project no longer supports Python 3.10.
* **Changed**: The generated artefacts no longer say the website builds `docs/elements/`, since the Hugo site writes its own schema pages.
* **Changed**: The knowledge website workflow, the documentation site and the security policy describe the Hugo build that replaced the Astro one.
* **Changed**: The concepts that cite the knowledge website describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-06

* **Changed**: `lokf.yaml` and `in-toto.yaml` moved into `.lokf/schema/`, where KTL v0.62.0 keeps a sidecar's schema files, and the concepts that name them follow.

## 2026-10-30

* **Prose**: reworded 18 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Changed**: sentences this run lengthened are split, with no fact changed.
* **Changed**: the statement's predicate is `predicate` again, a slot the adapt copy renames `in_toto_linkml_predicate`, as `docs/about.md` now says.
* **Changed**: `InTotoStatement` holds the optional `predicate`, no longer `statement_predicate`.
* **Changed**: the core now holds the framework's three field types and the statement's `predicate` slot, and the timestamp type left the predicates module; the adapt copy renames `predicate`.
* **Changed**: the copy holds 31 files, with the pages of CycloneDX, SPDX 2, SPDX 3, SLSA Provenance and the Verification Summary, which give their type URIs.
* **Changed**: the counts of examples and counter-examples, the ten examples taken from the specification's pages, and the tests that hold them and the vetted type URIs to the pages.
* **Changed**: the page now says a file is written in the schema's keys, that the URI types check a lowercase scheme and authority, and that Pydantic checks no type's pattern.
* **Changed**: the watch now copies the five predicate pages it used to leave out, and the tests hold each vetted value to its page.
* **Changed**: the README now says the schema does not take an attestation's published JSON.
* **Added**: Build and test (main.yaml), from `.github/workflows/main.yaml`.
* **Added**: Lint & docs (lint-and-docs.yaml), from `.github/workflows/lint-and-docs.yaml`.
* **Added**: Semantic release (semantic-release.yml), from `.github/workflows/semantic-release.yml`.
* **Added**: Knowledge Librarian (knowledge-librarian.yaml), from `.github/workflows/knowledge-librarian.yaml`.
* **Added**: Knowledge Registrar (knowledge-registrar.yaml), from `.github/workflows/knowledge-registrar.yaml`.
* **Added**: Knowledge Release (knowledge-release.yaml), from `.github/workflows/knowledge-release.yaml`.
* **Added**: Knowledge sync (knowledge-sync.yaml), from `.github/workflows/knowledge-sync.yaml`.
* **Added**: Knowledge website (knowledge-website.yaml), from `.github/workflows/knowledge-website.yaml`.
* **Added**: Security policy, from `SECURITY.md`.
* **Added**: Cut a release, from `.releaserc.json`.
* **Added**: Upstream watch (upstream-watch.yaml), from `.github/workflows/upstream-watch.yaml`.
* **Added**: AI covenant, from `AI_COVENANT.md`.
* **Added**: License and attribution, from `NOTICE`.
* **Added**: Regenerate and test after a schema change, from `CONTRIBUTING.md`.
* **Added**: Update the upstream pins, from `scripts/check_upstream_release.py`.
* **Added**: Validate data against the schema, from `docs/index.md`.
* **Added**: Knowledge sources map, from `.`.
* **Added**: Documentation site, from `website`.
* **Added**: in-toto LinkML schema, from `src/in_toto_linkml/schema/in_toto_linkml.yaml`.
* **Added**: The in-toto specification copy, from `src/in_toto_linkml/schema/attestation`.
* **Added**: Generated artefacts, from `project`.
* **Added**: Test data and tests, from `tests`.
* **Added**: The in-toto Attestation Framework, from `src/in_toto_linkml/schema/attestation/spec/v1/README.md`.
* **Added**: The vetted predicates, from `src/in_toto_linkml/schema/attestation/spec/predicates/README.md`.
* **Added**: Scope, influences and mappings, from `README.md`.
* **Added**: Element names and the shared namespace, from `docs/about.md`.
* **Added**: Statement, from `src/in_toto_linkml/schema/attestation/spec/v1/statement.md`.
* **Added**: Resource descriptor, from `src/in_toto_linkml/schema/attestation/spec/v1/resource_descriptor.md`.
* **Added**: Digest set, from `src/in_toto_linkml/schema/attestation/spec/v1/digest_set.md`.
* **Added**: Predicate, from `src/in_toto_linkml/schema/attestation/spec/v1/predicate.md`.
* **Added**: Predicate type, from `src/in_toto_linkml/schema/attestation/spec/v1/field_types.md`.
* **Added**: Test Result, from `src/in_toto_linkml/schema/attestation/spec/predicates/test-result.md`.
* **Added**: Simple Verification Result, from `src/in_toto_linkml/schema/attestation/spec/predicates/svr.md`.
* **Added**: SCAI Report, from `src/in_toto_linkml/schema/attestation/spec/predicates/scai.md`.
* **Added**: Link, from `src/in_toto_linkml/schema/attestation/spec/predicates/link.md`.
* **Added**: Reference, from `src/in_toto_linkml/schema/attestation/spec/predicates/reference.md`.
* **Added**: Release, from `src/in_toto_linkml/schema/attestation/spec/predicates/release.md`.
* **Added**: Runtime Traces, from `src/in_toto_linkml/schema/attestation/spec/predicates/runtime-trace.md`.
* **Added**: VULNS, from `src/in_toto_linkml/schema/attestation/spec/predicates/vulns_02.md`.
* **Added**: SLSA Provenance, from `src/in_toto_linkml/schema/in_toto_predicates.yaml`.
* **Added**: SLSA Verification Summary, from `src/in_toto_linkml/schema/in_toto_predicates.yaml`.
* **Added**: CycloneDX, from `src/in_toto_linkml/schema/in_toto_predicates.yaml`.
* **Added**: SPDX2, from `src/in_toto_linkml/schema/in_toto_predicates.yaml`.
* **Added**: SPDX3, from `src/in_toto_linkml/schema/in_toto_predicates.yaml`.
* **Removal**: the sidecar's placeholder service, which the bootstrap replaces with the repository's own concepts.
* **Initialization**: Scaffolded the LOKF bundle for in-toto with placeholder
  services. Real concepts to follow.
