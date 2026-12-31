---
type: Service
id: https://w3id.org/lmodel/in-toto/knowledge/workflows/knowledge-release
genre: reference
title: Knowledge Release (knowledge-release.yaml)
description: "The Knowledge Release workflow, `.github/workflows/knowledge-release.yaml`: dispatched with a release's tag, or started by a published release once `KNOWLEDGE_RELEASE_ENABLED` is true, its `pack` job builds the bundle zip, the domain schema as `schema-<tag>-in-toto.yaml`, an evidence table of every concept's `generated` and `verified` events, and, once `KNOWLEDGE_M365_ENABLED` is true, the Copilot skills, when the bundle or the schema changed or `force` is set; its `attach` job attests build provenance and uploads everything with its checksums."
resource: .github/workflows/knowledge-release.yaml
sources:
  - id: knowledge-release.yaml
    resource: .github/workflows/knowledge-release.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2026-12-31T13:22:31Z"
status: draft
verified:
  - by: process:ktl-librarian
    at: "2026-10-30T21:20:44Z"
dependsOn:
  - https://w3id.org/lmodel/in-toto/knowledge/datasets/in-toto-linkml-schema
---

# Knowledge Release (knowledge-release.yaml)

`.github/workflows/knowledge-release.yaml` is the workflow named "Knowledge Release", a copy of the ktl-sidecar template. It runs when dispatched by hand with a tag, and on each published release once the repository variable `KNOWLEDGE_RELEASE_ENABLED` is `true`.[^knowledge-release.yaml] Its `pack` job, under a read-only token, checks the tag is a release tag, validates the bundle against the domain schema, runs the conventions script, and builds:

- the bundle zip;
- the schema copy named `schema-<tag>-in-toto.yaml`, with its `.sha256`;
- the evidence table, `evidence-<tag>-in-toto.tsv`, one row per concept's `generated` record and `verified` event;
- one Copilot skill zip per instructions file under `.lokf/m365/`, once the repository variable `KNOWLEDGE_M365_ENABLED` is `true`.

The `pack` job skips a release whose bundle and schema match the last one released, unless `force` is set. Its `attach` job alone can write: it checks each file against its checksum, attests build provenance for the zip, the schema copy and the evidence table on a public repository (or any repository once `KNOWLEDGE_ATTEST_PRIVATE` is `true`), keeps that attestation beside the files as `provenance-<tag>-in-toto.intoto.jsonl`, and uploads everything to the release. `KNOWLEDGE_RELEASE_NAME` names the assets when the repository's name is not wanted.

[^knowledge-release.yaml]: .github/workflows/knowledge-release.yaml, the header comment, the on key and the jobs
