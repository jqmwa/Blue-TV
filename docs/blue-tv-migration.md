# Blue-TV Migration Notes

This fork keeps AIRI as the upstream foundation and treats the previous
`Blue-TV` repository as a source of product intent, not as the codebase to
preserve verbatim.

## Why AIRI Became the Base

- AIRI already contains the monorepo shape Blue-TV was moving toward:
  `apps/`, `packages/`, `services/`, plugin infrastructure, and active memory
  and retrieval work.
- The previous Blue-TV checkout had already been reset away from its original
  governance-contract codebase and was mostly scaffolding plus design direction.
- Rebuilding memory, knowledge, and runtime plumbing from scratch would create
  unnecessary maintenance cost versus extending an active upstream.

## Blue-TV Concepts Worth Preserving

### Runtime intent

Blue-TV described a grounded commentary agent instead of a generic chat shell.
The core narration loop was:

`trigger -> capture -> classify -> retrieve -> speak`

This should remain the design constraint for gameplay commentary features.

### Memory shape

Blue-TV split memory by behavior:

- `working`: live session context and volatile runtime state
- `episodic`: timelines, notable events, and session summaries
- `semantic`: durable facts, preferences, and embeddings

That conceptual split is still useful even if the concrete storage lives inside
existing AIRI memory packages and services rather than filesystem folders.

### Knowledge ingestion

Blue-TV separated:

- raw source material
- ingestion and chunking
- indexed retrieval artifacts

Within AIRI, that should map onto existing RAG and memory infrastructure rather
than a standalone `knowledgebase/` top-level directory.

## Proposed Mapping Into AIRI

- Blue web shell intent -> `apps/stage-web` and related stage packages
- memory layers -> `packages/memory-pgvector` plus server runtime integration
- external knowledge ingestion -> AIRI retrieval and memory services
- connector fan-out -> existing plugin/service architecture
- OSRS observer -> a dedicated AIRI plugin or service with a narrow runtime API

## What Not To Port Directly

- placeholder workspace folders with no implementation behind them
- duplicate connector shells when AIRI already provides a richer extension model
- repo structure changes that fight upstream organization before feature work

## Immediate Next Steps

1. Build Blue as an AIRI persona or product layer instead of a separate
   platform skeleton.
2. Implement the OSRS observer as an isolated feature slice.
3. Reuse AIRI memory and retrieval primitives instead of inventing a second
   persistence model.

