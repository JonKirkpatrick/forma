# Product Requirements

**Status:** First draft  
**Purpose:** Translate the initial user scenarios and product vision into prioritized, testable requirements for Forma's first release.

This is a working baseline, not an implementation specification. Priorities and requirements marked provisional need review. Scenario references point to [User Scenarios](./user-scenarios.md).

## Priority definitions

- **Must:** Required for the initial release to meet its product and security goals.
- **Should:** Expected for the initial release, but may be deferred with an explicit scope decision.
- **Deferred:** Not required for the initial release.
- **TBD:** The requirement or its priority is deliberately unresolved.
- **Provisional:** The direction is supported by the current product vision, but its scope or acceptance criteria still need confirmation.

## Functional requirements

| ID | Priority | Requirement | Traceability / status |
|---|---|---|---|
| FR-01 | Must | On a fresh instance, the operator can create the initial administrator through a protected setup flow. Setup is available only until an administrator exists, then it is disabled. | S1; setup mechanism TBD |
| FR-02 | Must | A visitor who can reach the instance can register an ordinary account and sign in. Email verification is not required initially, and registration cannot grant administrator privileges. | S1; account-recovery design deferred |
| FR-03 | Must | Every user-owned workspace, profile, content item, document, generated file, import, and export is authorized server-side. A user cannot read or change another account's data. | S1-S8; cross-account tests are release gates |
| FR-04 | Must | A user can create multiple workspaces and manage structured content in their own workspaces. | S2; exact content types and fields TBD |
| FR-05 | Must | A user owns profiles and can explicitly associate a profile with multiple workspaces they own. The user can create, edit, and delete profiles, and associate or unassociate a profile within a workspace. Deleting an associated profile warns the user and lists its associated workspaces; confirmation deletes the profile and all its associations, while cancellation leaves them unchanged. Unassociation removes only the selected workspace link. Profile changes affect future generation only; existing generated artifacts remain unchanged. | S3, S8 |
| FR-06 | Must | A user can request a document using selected content from a workspace and the applicable profile and template. Forma validates the request, generates the configured output, and reports failures clearly. | S3; initial output is PDF |
| FR-07 | Must | A generated document is presented for human review and is not treated as final until the user approves it. Factual claims must be grounded in user-curated source content; Forma must not silently invent or add factual claims. | S3; review/approval interaction TBD |
| FR-08 | Must | A user can find and retrieve their previously generated documents while those artifacts remain available under the retention policy. | S4; retention policy TBD |
| FR-09 | Must (provisional) | A user can request account deletion, review the stated consequences, and confirm or cancel. Confirmed deletion invalidates the user's active sessions. | S5; effects on owned data and backups TBD |
| FR-10 | Must | A user can export supported content from one owned workspace in a documented portable format. The export includes a format/schema version and excludes data from other workspaces and accounts. It does not include profile data or profile-workspace associations. | S6; YAML proposed |
| FR-11 | Must | A user can import a supported portable file into an owned workspace. The importer requires and validates its schema version, validates content and references before applying changes, and clearly reports missing, unsupported, or invalid input. Profile data and profile-workspace associations are not imported; the user associates profiles separately. | S7; partial-import and duplicate handling TBD |
| FR-12 | Must | The browser application uses a documented REST-oriented API for application capabilities. The API enforces the same validation and authorization rules as the browser-facing workflows. | Cross-cutting; exact routes and contracts TBD |

## Quality and operational requirements

| ID | Priority | Requirement | Traceability / status |
|---|---|---|---|
| QR-01 | Must | The system enforces account and workspace isolation in backend operations, including profile-workspace associations, document downloads, and import/export endpoints. User-interface filtering alone is insufficient. | Product vision; verify with negative authorization tests |
| QR-02 | Must | Forma does not transmit user content to an external AI or other third-party service by default. Any future Forma-provided integration that shares content must explain what will be sent, to whom, and why, and obtain the user's explicit consent before transmission. | Privacy boundary; external AI integration is not required for release |
| QR-03 | Must | Forma preserves the rendered document as a durable artifact and retains only the metadata needed to own, secure, retrieve, and manage it. The initial release does not retain source snapshots, selection manifests, per-item fingerprints, or a replayable generation recipe, and does not promise exact regeneration. Subsequent changes to or deletion of source content, profiles, profile associations, or templates do not alter previously generated artifacts. | S3-S4, S8; see [ADR-001](../decisions/adr-001-artifact-first-document-lifecycle.md) |
| QR-04 | Must | The operator can create a consistent backup set containing a database snapshot and generated artifacts stored outside the database. All write-capable services are quiesced while the database and artifacts are captured. The backup identifies the application/data-schema version needed for compatibility checks. Restore stages the database and associated artifacts as a separate instance generation, applies any supported migration to a working copy, and validates the pair before switching the active instance. The previous pair remains available for rollback until the restored instance passes its health check; restoration is tested. | S9-S10; migration and rollback-failure details TBD |
| QR-05 | Must | Workspace import/export is separate from operator-level instance backup/restore. User-initiated backup and restore of an entire account is not part of the initial release. | S6-S7; account backup is a future concern |
| QR-06 | Deferred | Exact regeneration from a prior generation is not part of the initial release. The original rendered artifact is preserved instead. | Artifact lifecycle decision; see [ADR-001](../decisions/adr-001-artifact-first-document-lifecycle.md) |
| QR-07 | Must | The application and its generated files are deployable in the planned self-hosted environment without losing persistent user data when application containers are replaced. | Product vision; Docker Compose deployment |

## Non-goals for the initial release

- Shared workspaces, collaborative editing, or delegated organizational roles.
- Public multi-tenant SaaS hosting or public-internet exposure as the planned deployment.
- Email verification during account registration. This may be considered later.
- A finalized lost-credential recovery workflow; this is intentionally deferred.
- Automatically authored factual source content or an AI service required for core workflows.
- Exact regeneration of a historical document from saved source snapshots or generation recipes.
- Advanced user-authored template systems, template marketplaces, or plugin infrastructure.
- User-initiated full-account backup and restore. This is distinct from workspace interchange and the provisional operator backup/restore requirement.
- Forma-managed backup scheduling, retention, storage, and protection policies; these are the operator's responsibility.
- Distributed document rendering or cloud-specific deployment.

## Open decisions and follow-up work

| ID | Item to resolve | Related requirements |
|---|---|---|
| TBD-01 | Define backup compatibility metadata and supported-version rules; decide whether and how incompatible backups can be migrated; specify backup-set integrity checks, staged and post-switch validation, and recovery if rollback fails; define handling for long-running writes. Backup storage, protection, and scheduling are operator responsibilities. | QR-04, QR-05 |
| TBD-02 | Define the first portable format contract, including format identifier, schema version representation, supported-version policy, and how future imports migrate older supported versions. | FR-10, FR-11 |
| TBD-03 | Define how the interface guides users to associate their own profiles after importing a workspace, since exports intentionally omit profile data and profile-workspace associations. | FR-05, FR-10, FR-11 |
| TBD-04 | Define the consequences of account deletion for workspaces, source content, generated documents, and backups. | FR-09, QR-04 |
| TBD-05 | Define what constitutes sufficient content for generation and how validation or template-specific requirements are communicated. | FR-06, FR-07 |
| TBD-06 | Specify duplicate handling, invalid references, and all-or-nothing versus partial import behavior. | FR-11 |
| TBD-07 | Define how long generated documents remain available and what users see after an artifact is removed. | FR-08 |
| TBD-08 | Choose authentication/session details and the exact first-administrator setup mechanism. Account recovery remains deferred. | FR-01, FR-02 |

## Future considerations

- Saved generation setups that preserve selected content references, ordering, profile, template, and settings for creating related document variants. This does not imply saving source-content snapshots.
- Workspace snapshots or regeneration recipes only if a later use case justifies the added persistence and compatibility requirements.

## Initial release acceptance themes

- A new account cannot access another account's data through any API, document, file, import, or export path.
- A user can move supported workspace content through a versioned export/import cycle without silently losing or mixing data.
- A user can generate a document from selected, validated content, review it, and retrieve the preserved output later; exact regeneration is not promised.
- Core workflows remain useful without an external AI service, and user content is not shared with one without explicit consent.
- The operator can recover the persistent instance data through a documented, tested backup/restore process, if QR-04 remains in initial scope.
