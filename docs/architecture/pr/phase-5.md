---
title: Phase 5 pull request description
scope: Architecture index, machine-readable model, and final consistency check
commit_sha: 76dc56d7b84dc4cfd8a41db3d08c17b89aae5210
related_documents:
  - ../00-index.md
  - ../architecture.yaml
---

## Scope

Adds the reading-order index and machine-readable architecture model for the same source commit; checks document IDs, references, dependencies, and model consistency.

## Key findings

- The model contains 27 entry points, 41 components, 22 containers, and 18 flows, using the IDs in the Markdown records.
- Every modeled source reference resolves to a unique reference in the documents.
- The index and model contain the same reading order; all documents use the recorded baseline SHA.

## Open unknowns

- The model preserves unknown DAG-to-runner, MongoDB code-content, and connector-registration relationships rather than inferring them.
- Deployment-only settings and behavior remain unknown as recorded in the gaps document.

## Corrections made

- Container links distinguish configured startup dependencies from runtime connections.
- The Kafka sink specification is represented as an unregistered asset, not an active Compose component.
- No source-code changes are included.
