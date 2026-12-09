# NodeGraph Agent Requirement Document

**Decision in one line:** Draw relationships without making a measured result, published claim, and traversal look equally true.

**Evidence and status:** Code and repository evidence at [source baseline](https://github.com/HomenShum/NodeGraph/tree/b82983dd8c00eb9a29644326f791f4d875192ac3). This is a design and verification document, not release acceptance or approval. Items under proposed gates are not outcomes.

## 1. Business problem, current workflow and alternatives

A raw node-link picture gives every edge equal visual weight; reviewers can confuse visited paths with findings. A source table is a better default for tiny batches. Use a graph for multi-hop inspection only when the extra UI measurably improves reviewers' ability to identify claim type and provenance.

## 2. Scope, triggers and platform

The semantic TypeScript layer maps room-like artifacts, rows, notebook blocks, traces, evidence, proposals, sessions and people into a domain graph; adapters store and query it. The separate render package builds and patches an in-session graph and validates assertion receipts. The sample gallery is a visual fixture, and an optional bridge connects to a host agent without making this package a general-purpose agent.

### Dedicated renderer requirements and lineage

`GraphSession` bounds and deduplicates incoming events; exact replay is a no-op and an event ID reused with changed payload is rejected. A count measured for a conjunction of more than two entities must not become any pairwise measured evidence. `patchGraph` reconciles the mounted graph without a rebuild. Motion is restricted to real ingestion windows, suppressed by reduced-motion preferences, and does not encode magnitude. Position and drag are layout only, never semantic state. Use the browser-only React entry for the WebGL renderer.

[nodegraph-render archive](https://github.com/HomenShum/nodegraph-render) states that the renderer and its history moved into active [`render/`](../render/); [NodeGraph-Live archive](https://github.com/HomenShum/NodeGraph-Live) is the short-lived duplicate. Both frozen repos are represented here, not edited. TrialScope-specific manifest/trace parsing was not ported; its old captures illustrate source-product behavior, not proof that all host integrations or renderer revisions behave identically.

### System context (current)

```mermaid
flowchart LR
  S["Room artifacts and evidence payloads"] --> T["Semantic graph and adapters"]
  T --> R["Live graph session and renderer"]
  R --> V["Reviewer and detail panel"]
  H["Optional host agent bridge"] --> T
```

### Execution flow (current)

```mermaid
flowchart TD
  A["Load scenario or append host event"] --> V["Validate edge type and source"]
  V --> P["Build or patch graph"]
  P --> H["Render distinct edge types"]
  H --> D["Select entity or relationship"]
  D --> E["Read source and claim type"]
```

## 3. Guardrails, human review and governance

Only a measurement makes an `evidence` edge; it is the only edge type whose width encodes magnitude. An `assertion` is a curated source claim; require source, release, subject/object IDs and HTTP(S) URL, then disclose the release without treating it as a measured result. A `traversal` is local interaction history: constant width, not evidence. A missing count stays unknown, distinct from measured zero. The host must verify source truth and authorize external endpoints.

```mermaid
flowchart LR
  O["Observation or curated claim"] --> Q{"Relationship source?"}
  Q -->|Measured pair| M["Evidence: width from measured weight"]
  Q -->|Curated claim with receipt| C["Assertion: release badge, fixed width"]
  Q -->|Visited path| T["Traversal: local only, fixed width"]
  Q -->|No measurement| U["Unknown, distinct from measured zero"]
  Q -->|Missing assertion receipt or invalid edge type| R["Reject before drawing"]
```

## 4. Evaluation and acceptance

| Gate | Expected observable evidence |
| --- | --- |
| Semantic integrity | Filter, query paths and cluster without dropping provenance. |
| Trust grammar | Reject invalid or receiptless assertions; distinguish measured zero, unmeasured and traversal. |
| Presentation | Inspect a dense scenario and selected edge detail, and verify tiny screens keep the claim type legible. |
| Renderer fidelity | Require invalid batch rejection, bounded eviction without stale edges, duplicate no-op, divergent event rejection, no remount on ingest, no animation after the window, reduced motion, and drag leaving the meaning unchanged. |

Local replay/checks for reviewers (run in isolation):

```sh
npm run test:all
npm run verify:packages
npm run example:build
npm --prefix render run verify:demo
```

**Evidence limitations:** Repository includes a recorded gallery and test surfaces; these are not verification of any external source truth or package publication. The README documents the current vendoring/file-dependency path.

## 5. Ownership, rollout, risks and timeline

Graph/core maintainer owns schema and edge types; host owns source review, authorization and adapter controls. Begin with synthetic data and compare comprehension against a source table before expanding. Model and renderer versions should be pinned together during adoption. Revert to source table without losing stored evidence.

## 6. Evidence map

- [Semantic exports](../src/index.ts)
- [Renderer public surface](../render/src/index.ts)
- [Session model](../render/src/session.ts)
- [Graph and edge contracts](../render/src/graph-model.ts)
- [Guided walkthrough](START_HERE.md)
- [Live gallery clip](../render/media/gallery-clip.gif)
- [Renderer requirements and captures](../render/README.md)

Method reference: [Anthropic's agent delivery playbook](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents), adapted to the repository's actual role and evidence.
