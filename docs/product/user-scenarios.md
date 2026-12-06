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

## Items to resolve during requirements work

These are known workflow gaps to address before the requirements baseline is finalized. Their details are not yet settled.

### Profile management

Profiles are user-owned and may be associated with multiple workspaces owned by the same user. Changes to a profile are shared by its associated workspaces for future document generation. The scenarios cover selecting an associated profile during document generation, but not the full profile lifecycle. Define create, edit, delete, associate, and disassociate workflows, and clarify how profile edits or deletion affect existing artifacts.

### Operator backup and restore

The product vision calls for backups and tested restoration, but no operator workflow has been documented yet. Define what must be backed up and restored, including the database and generated files, how consistency is ensured, who can perform the operation, and what restoration verification is required. This is distinct from workspace import/export and future user-initiated full-account backup.