# ADR-001: Preserve Generated Artifacts, Not Generation Recipes

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decision scope:** Initial release

## Context

Forma generates documents from user-maintained workspace content, profiles, and templates. Persisting a complete, replayable record of every generation would require immutable source snapshots and versioned rendering inputs. It would increase implementation and data-lifecycle complexity before a concrete product need for exact regeneration has been established.

The primary user value is the finished document. A later generation may use current content and presentation settings and produce a different result.

## Decision

- Treat the rendered document as the durable product artifact.
- Retain only the metadata needed to establish artifact ownership, enforce access, retrieve it, and manage its lifecycle. The exact metadata fields remain a requirements detail.
- Treat the generation request and execution process as ephemeral. Do not persist source snapshots, selection manifests, per-item fingerprints, or a replayable generation recipe in the initial release.
- Do not promise that a historical document can be regenerated exactly. A new generation uses the then-current selected content, profile, and template and produces a new output.
- Keep saved generation setups and workspace snapshots out of the initial release. Saved setups are a future consideration for creating related document variants; they do not imply source snapshots.

## Consequences

### Benefits

- Avoids duplicating sensitive source content in immutable generation records.
- Keeps document generation loosely coupled to evolving content schemas, profiles, templates, and rendering technology.
- Reduces storage, migration, and renderer-versioning requirements.
- Gives users a stable output to retain even as their source content changes.

### Trade-offs

- Forma cannot reconstruct the exact source values or settings that produced an older artifact.
- Support and debugging cannot rely on a durable generation recipe.
- A user who wants a revised document must generate a new artifact from current inputs; the previous artifact remains the historical output.
- Retention, deletion, and backup policies must account for the generated artifacts themselves.

## Alternatives considered

1. **Persist complete source snapshots and renderer inputs.** Enables stronger reproduction, but adds storage, privacy, and compatibility costs.
2. **Persist IDs and content fingerprints.** Could detect drift, but cannot recover prior values or guarantee identical output.
3. **Persist reusable generation setups.** Supports repeated variants, but is a separate user feature and does not by itself preserve historical source values.

## Revisit when

Reconsider this decision if users need to reliably reproduce historical documents, audit the exact claims in a prior output, or repeatedly generate variants from a saved setup. Such a feature should be evaluated separately from artifact retention.

## Related requirements

- [Product requirements](../product/requirements.md): QR-03, QR-06, and future considerations.
- [User scenarios](../product/user-scenarios.md): S3 and S4.
