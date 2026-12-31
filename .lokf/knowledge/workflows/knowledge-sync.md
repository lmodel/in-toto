---
type: Service
id: https://w3id.org/lmodel/in-toto/knowledge/workflows/knowledge-sync
genre: reference
title: Knowledge sync (knowledge-sync.yaml)
description: "The Knowledge sync workflow, `.github/workflows/knowledge-sync.yaml`: every day at 04:10 UTC and by hand, it moves the sidecar's copies and the skills pin to the newest Knowledge Trust Ladder release through one pull request, opened with the `KNOWLEDGE_SYNC_TOKEN` secret, and attaches any held workflow change as an artifact for a person to review and apply."
resource: .github/workflows/knowledge-sync.yaml
sources:
  - id: knowledge-sync.yaml
    resource: .github/workflows/knowledge-sync.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2026-12-31T13:22:31Z"
status: draft
verified:
  - by: process:ktl-librarian
    at: "2026-10-30T21:20:44Z"
---

# Knowledge sync (knowledge-sync.yaml)

`.github/workflows/knowledge-sync.yaml` is the workflow named "Knowledge sync", a copy of the ktl-sidecar template. It runs by hand, and every day at 04:10 UTC, so a release reaches this host within a day.[^knowledge-sync.yaml] Its `earlier` job finds a pull request it opened before. Its `sync` job reads the newest release of the skills repository through `.lokf/scripts/knowledge-sync.sh` and the release's `knowledge-sync.manifest`, and writes the copies that differ. Its `lock` job, read-only, checks that patch with the default branch's copy of the script and has uv resolve `.lokf/uv.lock` again from the index. Its `publish` job opens or refreshes one pull request from `.github/PULL_REQUEST_TEMPLATE/knowledge-sync.md` with the `KNOWLEDGE_SYNC_TOKEN` secret, which belongs in the `knowledge-sync` Environment. Without the secret, it attaches the patch to the run instead and opens nothing. When the release would change a workflow file itself, `publish` holds that change out of the pull request and attaches it as the `knowledge-sync-workflows` artifact, for a person to read and apply themselves.

[^knowledge-sync.yaml]: .github/workflows/knowledge-sync.yaml, the header comment, the on key and the jobs
