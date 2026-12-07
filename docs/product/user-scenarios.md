# User Scenarios

**Status:** First draft  
**Purpose:** Describe the primary user outcomes and workflows for Forma's initial release.

These scenarios capture product behavior, not finalized acceptance criteria or technical design. The flowcharts are intentionally high-level; unresolved policy and behavior are called out beneath the relevant scenario.

## Initial scope reflected here

- One self-hosted instance supports multiple authenticated accounts, with each user's data isolated from other users.
- A protected, one-time first-run workflow creates the initial administrator. Ordinary account registration is then available to people who can reach the instance.
- Email verification is not required for initial registration. The design should not rule out adding it later.
- Lost-credential recovery is intentionally deferred.
- Workspace exports include schema-version information, and imports require and validate it.
- Full-account backup and restore are separate future concerns, not part of workspace import/export.
- Collaboration and shared workspaces are outside the initial scope.

## Scenario index

| ID | Scenario | Primary actor |
|---|---|---|
| S1 | Create an account and initialize the instance | New user; instance operator |
| S2 | Add content to a workspace | Content owner/user |
| S3 | Generate a document | Content owner/user |
| S4 | Retrieve a previously generated document | Content owner/user |
| S5 | Delete an account | Content owner/user |
| S6 | Export workspace content | Content owner/user |
| S7 | Import content into a workspace | Content owner/user |
| S8 | Manage profiles and workspace associations | Content owner/user |
| S9 | Create an instance backup | Instance administrator/operator |
| S10 | Restore an instance backup | Instance administrator/operator |

## S1: Create an account and initialize the instance

**Goal:** A new user can register for an account, while the instance has a valid initial administrator before ordinary registration begins.

**Successful outcome:** The first administrator is created through a protected, one-time setup. After setup is complete, a visitor can register an ordinary account, sign in, and create or select a workspace. A newly registered account does not receive administrator privileges.

**Scope notes:** Registration does not require email verification in the initial release. The exact first-run setup mechanism is undecided. Lost-credential recovery is not covered by this workflow.

```mermaid
flowchart TD
    A[Fresh instance starts] --> B{Initial administrator exists?}
    B -- No --> C[Operator completes protected first-run setup]
    C --> D[Create initial administrator account]
    D --> E[Close first-run setup]
    E --> F[Allow ordinary account registration]
    B -- Yes --> F
    F --> G[Visitor submits account details]
    G --> H{Details valid and account available?}
    H -- No --> I[Explain the issue and allow correction]
    I --> G
    H -- Yes --> J[Create ordinary account without email verification]
    J --> K[User signs in]
    K --> L[User creates or selects a workspace]
```

## S2: Add content to a workspace

**Goal:** An authenticated user can add structured source information to a workspace and find it in that workspace later.

**Successful outcome:** Valid content is saved to the selected workspace and is available for future selection and document generation. The user can correct validation errors without losing the information already entered.

**Scope notes:** This scenario includes creating a workspace when the user does not yet have one. The exact content types and required fields will be established as the content model is developed.

```mermaid
flowchart TD
    A[User signs in] --> B{Workspace available?}
    B -- No --> C[Create a workspace]
    B -- Yes --> D[Select a workspace]
    C --> E[Enter structured content]
    D --> E
    E --> F{Content valid?}
    F -- No --> G[Show validation feedback]
    G --> E
    F -- Yes --> H[Save content to the workspace]
    H --> I[Show saved content in the workspace library]
```

## S3: Generate a document

**Goal:** An authenticated user with suitable source content can request a document tailored to a particular purpose.

**Successful outcome:** The user selects a workspace, the relevant content, a profile, and a document template. Forma renders a document for review and preserves the output as an artifact with only the metadata needed to manage and retrieve it. The generation inputs and process are not retained as a replayable recipe, so exact regeneration is not promised. Generated claims remain grounded in user-curated content.

**Alternate outcomes:** If required inputs are missing or the selected content is insufficient, Forma explains what needs attention rather than presenting an incomplete result as successful. If rendering fails, Forma reports the failure and does not present a success-shaped artifact.

**Open questions:** What makes content “sufficient” may depend on the document type and template; that rule is not defined here. Whether an unapproved rendered preview is retained or discarded remains to be decided.

```mermaid
flowchart TD
    A[User signs in] --> B[Select a workspace]
    B --> C[Select content, profile, and template]
    C --> D[Submit document-generation request]
    D --> E{Inputs and content sufficient?}
    E -- No --> F[Explain what is missing or needs attention]
    F --> C
    E -- Yes --> G[Render the document]
    G --> H{Rendering succeeds?}
    H -- No --> I[Report the failure]
    H -- Yes --> J[Preserve the output with minimal artifact metadata]
    J --> K[Preview or retrieve the generated document]
```

## S4: Retrieve a previously generated document

**Goal:** An authenticated user can find and retrieve a document they generated earlier.

**Successful outcome:** The user selects a prior document and receives the corresponding artifact, provided it is still available under the retention policy.

**Privacy outcome:** A user cannot retrieve another account's document, even if they know or guess its identifier.

**Lifecycle note:** The retrieved artifact is the original output, not a document regenerated from current workspace, profile, or template data.

**Open question:** Document retention and behavior for artifacts that are no longer available remain to be decided.

```mermaid
flowchart TD
    A[User signs in] --> B[Open generated-document history]
    B --> C[Select a document]
    C --> D{Document belongs to user and is available?}
    D -- Yes --> E[Provide the document]
    D -- No --> F[Explain that the document is unavailable]
```

## S5: Delete an account

**Goal:** An authenticated user can request deletion of their account and understand the consequences before confirming.

**Successful outcome:** After explicit confirmation, Forma applies the account and data deletion policy, invalidates the user's active sessions, and reports the result.

**Open questions:** The policy must define what happens to workspaces, source content, generated documents, and backups. This scenario does not prescribe permanent deletion, a retention period, or recovery behavior.

```mermaid
flowchart TD
    A[User signs in] --> B[Request account deletion]
    B --> C[Show affected data and deletion consequences]
    C --> D{User confirms?}
    D -- No --> E[Keep the account and data unchanged]
    D -- Yes --> F[Apply the agreed deletion and retention policy]
    F --> G[Invalidate the user's active sessions]
    G --> H[Confirm the outcome]
```

## S6: Export workspace content

**Goal:** An authenticated user can export the content of a selected workspace in a portable, human-readable format.

**Successful outcome:** Forma provides an export containing the selected workspace's supported content and references, without including data from other workspaces or accounts.

**Versioning requirement:** Every export includes its format schema version. YAML is the current proposed format.

**Profile boundary:** The export includes workspace content and its supported references, but excludes profile data and the workspace's profile associations. After importing, the user associates any desired user-owned profiles separately. This intentionally does not reconstruct the profile associations from export time, avoiding stale links or implying that a later import should restore an earlier profile configuration.

**Open question:** The exact export schema and compatibility policy still need to be specified.

```mermaid
flowchart TD
    A[User signs in] --> B[Select a workspace]
    B --> C[Request a workspace export]
    C --> D{User owns the workspace?}
    D -- No --> E[Deny access]
    D -- Yes --> F[Build the export in the supported format]
    F --> G{Export succeeds?}
    G -- No --> H[Report the export failure]
    G -- Yes --> I[Provide the export for download]
```

## S7: Import content into a workspace

**Goal:** An authenticated user can bring supported content from an existing portable file into a workspace.

**Successful outcome:** Forma validates the selected file, explains any issues, and imports supported content into the user's chosen workspace.

**Versioning requirement:** Imports require a schema version and validate that the version is supported before applying changes. Missing or unsupported versions should produce a clear explanation.

**Profile boundary:** Imports do not create profiles or restore profile-workspace associations. After import, the user can associate suitable profiles they own with the destination workspace.

**Open questions:** The initial format is expected to align with the export format. The exact preview, duplicate handling, and partial-import behavior are not decided; the flow assumes validation happens before changes are applied.

```mermaid
flowchart TD
    A[User signs in] --> B[Select or create a destination workspace]
    B --> C[Choose a supported content file]
    C --> D[Validate the file and its references]
    D --> E{File can be imported?}
    E -- No --> F[Explain validation issues]
    F --> C
    E -- Yes --> G[Show an import summary]
    G --> H{User confirms import?}
    H -- No --> I[Leave the workspace unchanged]
    H -- Yes --> J[Import supported content]
    J --> K{Associate profiles now?}
    K -- Yes --> L[Associate desired profiles separately]
    K -- No --> M[Leave profiles unassociated]
    L --> N[Report the import outcome]
    M --> N
```

## S8: Manage profiles and workspace associations

**Goal:** A user can maintain reusable profiles and control which of their workspaces can use each profile for future document generation.

**Successful outcome:** A user can create and edit profiles. Editing a profile affects future generation in every associated workspace; it does not change previously generated artifacts.

**Workspace-scoped action:** The user can associate one of their profiles with a workspace or remove that workspace's association. Unassociating a profile does not delete it or affect its associations with other workspaces.

**Profile-scoped deletion:** Before deleting a profile, Forma warns the user and lists every workspace currently associated with it. If confirmed, Forma deletes the profile and removes its associations from all listed workspaces. If canceled, the profile and associations remain unchanged. Previously generated artifacts are unaffected.

```mermaid
flowchart TD
    A[User signs in] --> B{Choose management scope}
    B -- Profile management --> C[Create, edit, or delete a profile]
    C --> D{Delete profile?}
    D -- No --> E[Save profile changes]
    D -- Yes --> F[Show associated workspaces and deletion warning]
    F --> G{User confirms deletion?}
    G -- No --> H[Keep profile and associations]
    G -- Yes --> I[Delete profile and remove all its workspace associations]
    B -- Workspace management --> J[Select a workspace]
    J --> K[Associate a profile or remove its association]
    K --> L[Keep the profile; change only this workspace association]
    E --> M[Previously generated artifacts remain unchanged]
    H --> M
    I --> M
    L --> M
```

## S9: Create an instance backup

**Goal:** The instance administrator/operator can create a consistent backup of the self-hosted Forma instance.

**Proposed successful outcome:** The operator places the application in maintenance mode, stops new user activity, and waits for active writes and document generation to finish. With write-capable services quiesced, the operator snapshots the database, archives generated artifacts stored outside the database, and then brings the application back online. The resulting backup set contains the database snapshot and corresponding artifact archive.

**Consistency constraint:** Making only the browser interface unavailable is insufficient if API endpoints, background workers, or document-generation processes can still change persisted data. All write paths must be quiesced for the database and artifact archive to represent a consistent recovery point.

**Failure outcome:** If snapshot or archive creation fails, the operator is informed, the application is brought back online, and the incomplete backup is not reported as successful.

**Open questions:** How to handle long-running work that does not finish; what metadata identifies the application and database schema compatibility of a backup; how the backup set records and validates that its database and artifact parts belong together; and what completeness/integrity checks are required. The operator is responsible for where backups are stored, how they are protected, and when they are scheduled.

```mermaid
flowchart TD
    A[Operator initiates backup] --> B[Enter maintenance mode and stop new requests]
    B --> C[Quiesce write-capable services and drain active writes and rendering]
    C --> D{All writes quiesced?}
    D -- No --> P[Record backup failure]
    D -- Yes --> F[Snapshot the database]
    F --> G{Database snapshot succeeds?}
    G -- No --> P
    G -- Yes --> H[Archive generated artifacts outside the database]
    H --> I{Artifact archive succeeds?}
    I -- No --> P
    I -- Yes --> J[Assemble backup set]
    J --> N{Backup set complete and verified?}
    N -- No --> P
    N -- Yes --> Q[Mark backup set complete]
    Q --> L[Bring application services back online]
    P --> L
    L --> O[Report backup outcome]
```

## S10: Restore an instance backup

**Goal:** The instance administrator/operator can restore a Forma instance from a valid backup set.

**Proposed successful outcome:** Before replacing current instance data, Forma checks whether the installed application version is compatible with the backup's application and data-schema versions. Forma restores the database and associated artifact archive into a separate staged instance generation and validates them together without replacing the active instance. Any required migration is applied to a working copy of the backup. Once staging succeeds and the operator confirms replacement, Forma quiesces writes and switches the active instance to the staged database and artifact pair. The previous active pair remains available for rollback until the restored instance passes its post-switch health check.

**Incompatible backup:** If the installed version is not compatible, restoration can proceed only if a supported migration path exists to make the backup compatible. Whether such migrations will be needed, supported, or available for the initial release remains undecided. If no supported path exists, Forma must not report a successful restore.

**Failure outcome:** If backup validation, migration, staging, or staged validation fails, the active instance remains unchanged. If post-switch validation fails, Forma switches back to the previous database and artifact pair; if rollback cannot be validated, the service remains offline and recovery is reported as required. The previous pair can be garbage-collected after the restored instance passes its health check.

**Open questions:** What compatibility metadata the backup must include; whether and how to migrate an incompatible backup; what post-switch checks establish success; and what the operator recovery procedure is if rollback itself fails.

```mermaid
flowchart TD
    A[Operator selects a backup set] --> B[Validate backup completeness and integrity]
    B --> C{Backup set valid?}
    C -- No --> D[Report that backup cannot be restored]
    C -- Yes --> E[Check backup compatibility with installed application]
    E --> F{Compatible?}
    F -- Yes --> J[Stage database and artifacts as a new instance generation]
    F -- No --> G{Supported migration path available?}
    G -- No --> D
    G -- Yes --> H[Create a migrated working copy using supported path]
    H --> I{Migration succeeds and copy is compatible?}
    I -- No --> D
    I -- Yes --> J
    J --> T{Staged database and artifact pair validates?}
    T -- No --> D
    T -- Yes --> U[Request confirmation to replace current instance data]
    U --> K{Operator confirms replacement?}
    K -- No --> L[Leave current instance unchanged]
    K -- Yes --> M[Enter maintenance mode and quiesce write-capable services]
    M --> N[Switch active instance to staged database and artifact pair]
    N --> O{Restored instance passes health check?}
    O -- Yes --> Q[Bring restored instance online]
    Q --> V[Garbage-collect previous pair after successful validation]
    V --> R[Report successful restoration]
    O -- No --> W[Switch back to previous database and artifact pair]
    W --> X{Previous instance validates?}
    X -- Yes --> Y[Bring previous instance back online]
    Y --> Z[Report restore failure and rollback]
    X -- No --> P[Keep service offline and report recovery required]
```

## Items to resolve during requirements work

These are known workflow gaps to address before the requirements baseline is finalized. Their details are not yet settled.

### Profile management

S8 establishes profile ownership, association, and deletion behavior. Detailed profile fields, validation, and create/edit interactions remain to be specified.

### Operator backup and restore

S9 and S10 capture the proposed backup and restore sequences. Restore compatibility metadata, migration paths, and recovery behavior on failure remain to be defined. Backup storage, protection, and scheduling are operator responsibilities rather than Forma-managed policies. This is distinct from workspace import/export and future user-initiated full-account backup.