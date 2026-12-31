---
type: Service
id: https://w3id.org/lmodel/in-toto/knowledge/workflows/upstream-watch
genre: reference
title: Upstream watch (upstream-watch.yaml)
description: "The Upstream watch workflow, `.github/workflows/upstream-watch.yaml`: every Monday at 07:00 UTC and by hand, its attestation-copy job runs `scripts/check_upstream_release.py` against in-toto/attestation's releases; on a finding it opens, updates or, once the check passes again, closes the issue titled Upstream watch: the in-toto Attestation Framework has changed, and fails the run on an unanswered source only when the week before met the same."
resource: .github/workflows/upstream-watch.yaml
sources:
  - id: upstream-watch.yaml
    resource: .github/workflows/upstream-watch.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2026-12-31T13:22:31Z"
status: draft
relatedTo:
  - https://w3id.org/lmodel/in-toto/knowledge/playbooks/update-upstream-pins
---

# Upstream watch (upstream-watch.yaml)

`.github/workflows/upstream-watch.yaml` is the workflow named "Upstream watch". It runs every Monday at 07:00 UTC and by hand, since nothing in a pull request can change what it checks.[^upstream-watch.yaml] Its one job, `attestation-copy`, reads the checkout and holds `issues: write` and `actions: read`. It runs `scripts/check_upstream_release.py` on the runner's Python, which exits 1 on a finding and 2 when nothing else needs a person but a source did not answer. `.github/scripts/report-issue.sh` then opens the issue titled "Upstream watch: the in-toto Attestation Framework has changed" or comments on the open one for a finding, closes it once the check passes again, and fails the run on an unanswered source only when last week's scheduled run met the same. [Update the upstream pins](../playbooks/update-upstream-pins.md) says what each finding asks for.

[^upstream-watch.yaml]: .github/workflows/upstream-watch.yaml, the header comment, the on key and the jobs
