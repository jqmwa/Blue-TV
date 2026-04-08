# Blue-TV OSRS Observer

This document preserves the main architecture idea from the previous Blue-TV
workspace for future implementation inside AIRI.

## Goal

Bridge RuneLite gameplay events into grounded commentary instead of improvising
from screenshots alone.

## Commentary Pipeline

1. Trigger detection
2. Screenshot or frame capture
3. Context classification
4. OSRS knowledge retrieval
5. Commentary generation
6. Speech and connector fan-out

Compact form:

`trigger -> capture -> classify -> retrieve -> speak`

## Intended Responsibilities

- receive trigger events from RuneLite or a helper process
- capture screenshots or frame references
- classify the gameplay scene
- retrieve grounded facts from OSRS wiki material
- emit structured narration events for downstream speech or connectors

## Suggested Trigger Set

- `level_up`
- `quest_complete`
- `loot_notable`
- `boss_kill`
- `region_change`
- `dialog_start`

## Data Shape

A raw trigger should not become speech directly. The observer should first
produce a structured scene envelope with:

- trigger metadata
- capture reference
- scene classification
- retrieval evidence
- final commentary prompt payload

## Implementation Direction Inside AIRI

- runtime endpoint: small service or plugin boundary that accepts gameplay
  events
- retrieval source: OSRS wiki corpus or curated game knowledge
- memory hook: optional storage of notable events into episodic memory
- output path: narration, stream overlay events, and chat connector fan-out

## Source Snapshot

These notes were imported from the local Blue-TV reset workspace on
2026-04-08, based on its `docs/architecture.md` and
`services/osrs-observer/blueprint.json`.
