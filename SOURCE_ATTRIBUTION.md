# Source Attribution

## Primary provenance

This repository was derived from a local OpenClaw workspace memory-system enhancement effort completed on 2026-03-23.

The published package was manually curated and sanitized before release.

## Upstream conceptual and tooling influences

### 1. OpenClaw
- Upstream project: OpenClaw
- Role in this repository: execution environment, agent runtime conventions, workspace structure, tool-driven iteration context
- License reference: MIT
- Notes: this repository does not republish the full OpenClaw source tree; it publishes a design/spec package created around an OpenClaw-based workflow.

### 2. LanceDB-based memory usage in the originating workspace
- Role in this repository: long-term structured memory target in the bridge design
- Notes: this repository documents how LanceDB was treated as the existing structured memory layer in the design.

### 3. Surreal-inspired memory research
- Reference topic: surrealdb-knowledge-graph-memory style ideas
- Role in this repository: conceptual inspiration only
- Notes: this repository documents a pivot away from introducing a standalone parallel database runtime. No SurrealDB code is bundled here.

## What was written in this repository

The following publication-facing materials were newly written or heavily rewritten for release:
- README.md
- ANNOUNCEMENT.md
- NOTICE.md
- SOURCE_ATTRIBUTION.md
- THIRD_PARTY_NOTICES.md
- RISK_DISCLOSURE.md
- sanitized export structure and file selection

## AI-generation disclosure

This repository contains substantial AI-generated text and structure. All downstream adopters should perform human review before reuse.