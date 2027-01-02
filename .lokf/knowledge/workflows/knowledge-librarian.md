---
type: Service
id: https://w3id.org/lmodel/capec/knowledge/workflows/knowledge-librarian
genre: reference
title: Knowledge librarian (knowledge-librarian.yaml)
description: The sidecar's scheduled agent run that keeps the bundle in step with the repository and opens a pull request for a person to review. It is inert until `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`.
resource: .github/workflows/knowledge-librarian.yaml
references:
  - https://w3id.org/lmodel/capec/knowledge/playbooks/knowledge-sources
sources:
  - id: knowledge-librarian.yaml
    resource: .github/workflows/knowledge-librarian.yaml
    title: the header comment
generated:
  by: process:ktl-librarian
  at: "2027-01-02T12:22:35Z"
status: draft
---

# Knowledge librarian (knowledge-librarian.yaml)

The workflow fires daily, and a scheduled run goes ahead on one weekday of the repository's own: `KNOWLEDGE_LIBRARIAN_DAY` when it is set, else the weekday the repository's numeric ID picks. A run started by hand goes ahead on any day. It does nothing until `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`.[^knowledge-librarian.yaml]

Six jobs, for least privilege. `earlier` reads what became of this workflow's earlier pull requests, with a read-only token, and runs no agent. `refresh` runs the agent with a read-only token and no git credentials, and skips the agent when nothing waits for it. `apply`, with no agent, applies the agent's patch file with the pen on a clean runner and validates the result. Only `publish` can push a branch and open the pull request, and it runs no agent code. `record` and `keep` write a run record and commit it to the `knowledge-run-records` branch; only `keep` holds a token that can write.[^knowledge-librarian.yaml]

A scheduled run opens no second pull request while an earlier one from this workflow is still open, and proposes nothing a person closed without merging, unless the source changes again or a reader asks again.[^knowledge-librarian.yaml]

[^knowledge-librarian.yaml]: .github/workflows/knowledge-librarian.yaml, the header comment
