---
type: Service
id: https://w3id.org/lmodel/in-toto/knowledge/workflows/knowledge-librarian
genre: reference
title: Knowledge Librarian (knowledge-librarian.yaml)
description: "The Knowledge Librarian workflow, `.github/workflows/knowledge-librarian.yaml`: the schedule fires daily at 05:17 UTC and a scheduled run goes ahead on one weekday this repository picks, and also by hand at any time; once `KNOWLEDGE_LIBRARIAN_ENABLED` is true, it runs an agent with the ktl-librarian skill the `ktl` package pins in a read-only job, applies and validates the agent's patch on a clean checkout, and opens a review pull request and a run record from jobs that run no agent."
resource: .github/workflows/knowledge-librarian.yaml
sources:
  - id: knowledge-librarian.yaml
    resource: .github/workflows/knowledge-librarian.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2026-12-31T13:22:31Z"
status: draft
verified:
  - by: process:ktl-librarian
    at: "2026-10-30T21:20:44Z"
---

# Knowledge Librarian (knowledge-librarian.yaml)

`.github/workflows/knowledge-librarian.yaml` is the workflow named "Knowledge Librarian", a copy of the ktl-sidecar template. The schedule fires daily at 05:17 UTC, and a scheduled run goes ahead only on one weekday of this repository's own, set by `KNOWLEDGE_LIBRARIAN_DAY` or else picked by the repository's numeric ID; a run started by hand goes ahead on any day. It does nothing until the repository variable `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`.[^knowledge-librarian.yaml] Six jobs, for least privilege.

Its `earlier` job, read-only, finds a pull request it opened before that is still open, so a scheduled run opens no second one beside it, and the ten newest it closed without merging, each with the concepts that pull request touched, for the quiet check and the work list.

Its `refresh` job checks the repository out with `persist-credentials: false`, installs the ktl-librarian skill from the `ktl` package `.lokf/pyproject.toml` pins, decides from `knowledge-report.sh quiet` whether the week has anything waiting (a scheduled run with nothing waiting runs no agent, except in a month's first seven days), runs the agent through `.lokf/scripts/knowledge-librarian.sh`, and uploads the agent's raw patch file.

Its `apply` job, on a clean checkout under a read-only token, applies that patch with the pen, validates the bundle, runs the conventions script, and packages the resulting bundle change as a git patch for `publish`.

Its `publish` job runs no agent: it checks the patch is confined to the bundle, adds no `by: human:` claim and touches no person's record, applies it, commits, pushes a branch and opens the review pull request, with the hand-off the agent wrote and what became of the earlier pull requests.

Its `record` job, read-only, writes a run record naming the skill, model and harness, the commit, which checks ran and how the run ended, and `keep` adds it to one standing pull request of run records on the branch `knowledge-run-records`, which a person merges when they choose.

[^knowledge-librarian.yaml]: .github/workflows/knowledge-librarian.yaml, the header comment, the on key and the jobs
