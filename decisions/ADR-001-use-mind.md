# ADR-001: Use Mind for Knowledge Management

> This is an example decision record. Replace it with your own first real decision.

**Status:** Accepted
**Date:** 2026-01-01

## Context

Knowledge gets lost between AI sessions. Every conversation starts from zero. There's no persistent methodology or memory.

## Decision

Use Mind as the knowledge OS — a GitHub-backed repository that gives AI assistants persistent context, and gives humans a structured system for decisions, patterns, and learnings.

## Consequences

- All significant decisions get recorded as ADRs
- Learnings enter through `harvest/` and graduate to `patterns/` after 2+ validations
- AI sessions start by reading MIND.md + STATUS.md (< 150 lines) for instant orientation
- Knowledge compounds across sessions instead of resetting
