# Product Vision and High-Level Architecture

**Project:** Forma  
**Status:** Initial architectural direction  
**Document type:** Product vision and technology overview  
**Audience:** Product and engineering  
**Last updated:** 2026-12-06

---

## 1. Purpose

Forma is a self-hostable, multi-user application for maintaining structured information and turning selected portions of that information into polished documents.

The immediate motivation is a practical document-generation workflow: maintain a curated library of professional experience, skills, projects, and supporting details; select the material relevant to a particular opportunity; and generate a well-presented resume or related document.

The product should not, however, be constrained to resumes. The underlying problem is more general:

1. Maintain a body of structured, reusable information.
2. Organize that information for a particular purpose.
3. Select and arrange the relevant material for a specific output.
4. Combine the selected material with identity and presentation settings.
5. Generate, retain, and retrieve a finished document.

Resumes are the first application of this workflow, not the definition of the platform.

The project has two complementary objectives:

- **Product objective:** Build a useful application that replaces a collection of local files and scripts with a centralized, browser-accessible content and document-generation service.
- **Engineering objective:** Build and operate a complete full-stack application that demonstrates sound domain modelling, REST API design, frontend engineering, relational persistence, containerization, automated testing, and CI/CD.

## 2. Product vision

The platform should give each user a dependable place to maintain distinct bodies of information and produce documents from them.

A user may have several professional or personal contexts that should remain separate. For example, a person pursuing software engineering work and freelance graphic-design work should be able to maintain separate workspaces for those activities. Their respective content libraries should not bleed into one another during document creation.

A workspace is therefore the primary organizational boundary for a particular purpose. It owns or contains a content library and generated documents. Profiles are owned by users and can be explicitly associated with multiple workspaces owned by the same user.

The platform should make it straightforward to:

- Create and manage workspaces.
- Curate structured content within each workspace.
- Maintain profiles containing identity and presentation information.
- Select and organize content for a particular document.
- Generate and retrieve finished documents.
- Import and export portable representations of workspace content. Workspace exports do not include profiles or profile-workspace associations; users associate profiles with workspaces separately.

The experience should be useful without requiring an AI service. Matching, filtering, selection, validation, and document generation should have deterministic application-level behaviour. AI-assisted workflows may be integrated as optional clients or capabilities, but should not become a prerequisite for the core product.

### Initial user and stakeholder boundary

The primary product user is a **content owner/user** who maintains source information and creates documents from it. The first release must support multiple authenticated accounts on one self-hosted instance, with each user's data isolated from other users.

The **instance administrator/operator** is responsible for operating the application and its environment, including deployment, account administration, configuration, and data recovery. These are distinct responsibilities, but may belong to the same person; the initial product does not require separate administrator and operator personas or complex organizational roles.

People who read generated documents are not application users. Their needs may inform output requirements such as readability, layout, and supported formats, but they do not need accounts or direct interaction with the product.

AI agents and other future automated clients are not initial user types or requirements. The documented REST API should remain a client-independent boundary for application capabilities so that other authorized clients can be added later without bypassing backend validation or authorization.

## 3. Product principles

### 3.1 Separation of concerns

Content, identity, document structure, and visual presentation are related but distinct concerns.

- A **content library** stores reusable information.
- A **profile** stores user-owned identity and presentation details and may be associated with multiple workspaces owned by that user.
- A **document template** defines a document's layout and visual presentation independently of its source content. Templates are a distinct design concern, without requiring user-authored templates or a plugin system in the initial release.
- A **document-generation request** specifies which content and profile to use, along with relevant output settings.
- A **renderer** turns validated input into a finished artifact.

This separation should make it possible to reuse content in different document types and presentation styles without duplicating the underlying information.

### 3.2 Workspace isolation

A workspace represents a distinct purpose or body of information. Content selection and document generation must operate within an explicitly identified workspace.

The application must enforce ownership and access rules in the backend. A user interface that merely hides other users' data is not an adequate security boundary.

### 3.3 Curated, trustworthy content

The platform should preserve the distinction between source information and generated output. In the initial resume use case, the content library is curated by the user. Automated matching or selection may recommend existing content, but must not silently invent qualifications, experience, or other factual claims.

The rendered document is the durable product; the process that produced it is ephemeral. The initial release retains the output and only the metadata needed to own, secure, retrieve, and manage the artifact. It does not retain source snapshots, selection manifests, or a replayable generation recipe, and it does not promise exact regeneration after the source content or presentation changes.

### 3.4 Portability

The database is the authoritative working store, but the user's information should not be trapped in a proprietary database schema. Documented import and export formats—initially YAML—should provide a human-readable way to move and inspect content.

### 3.5 Practical self-hosting

The application should be straightforward to run on a personal server or other Docker-capable host. Application code and persistent user data must have separate lifecycles so that updating the application does not overwrite user content or generated documents.

## 4. Conceptual domain model

The following entities provide the initial conceptual model. Their exact attributes, cardinalities, and constraints will be established in a dedicated domain-model document before implementation is considered complete.

### User

An authenticated person who can access the application. A user owns workspaces and must only be able to access resources for which they are authorized.

### Workspace

A purpose-specific container owned by a user. A workspace provides the boundary for a distinct content library and its associated document-generation activity.

A user may own multiple workspaces. Examples might include software engineering, graphic design, consulting, or another document-oriented use case.

A workspace may be associated with multiple profiles owned by the same user. A profile may be associated with multiple workspaces owned by that user; association makes it available for document generation without copying or transferring the profile.

### Content library

A structured collection of reusable information belonging to a workspace. In the initial resume-oriented use case, this may include summaries, sections, entries, bullets, tags, and related metadata.

The content model should avoid unnecessary assumptions that all future content will be employment history or resume-specific material. Specialized document types may interpret or organize general content in different ways.

### Profile

A set of identity and presentation details owned by a user and used when generating a document. Profiles are distinct from content libraries: a profile may provide contact information, a name or wordmark, links, typography preferences, and other presentation configuration, while the workspace library supplies the substantive content.

A user may associate a profile with one or more of their workspaces. The association makes the profile available for that workspace's document generation; it does not copy or transfer the profile. Changes to a profile are shared by its associated workspaces for future document generation. Unassociating a profile removes only that workspace's association. Deleting a profile warns the user and lists its associated workspaces; upon confirmation, the profile and all its workspace associations are removed. Existing generated artifacts remain unchanged.

### Document

A generated output artifact, together with the minimum metadata needed to establish ownership, enforce access, retrieve it, and manage its lifecycle. The initial release does not retain a source snapshot, selection manifest, or replayable generation recipe. The artifact remains the historical output even if its source content, profile, or template later changes.

## 5. High-level system architecture

The application will use a browser-based frontend, a backend API, a relational database, and a server-side document-rendering process.

### 5.1 Frontend

The frontend will provide the primary user interface for authentication, workspace selection, content management, profile management, and document generation.

It will communicate with the backend exclusively through the API. API request and response contracts should be represented with TypeScript types, and frontend components should be organized around clear responsibilities rather than tightly coupled to backend persistence details.

### 5.2 Backend API

The backend will own application rules, validation, authorization, persistence, and document-generation orchestration.

The API should expose resource-oriented REST endpoints for ordinary operations and explicit action endpoints for capabilities such as matching content, analysing gaps, and generating documents.

The backend must enforce user and workspace access on every relevant operation. Authorization should not depend on client-supplied ownership claims.

### 5.3 Database

The relational database will be the authoritative working repository for users, workspaces, profiles, content, document metadata, and other application state.

The schema should express important relationships and integrity constraints. Database changes will be managed through versioned migrations.

The application should access persistence through a defined data-access boundary. Business logic and document rendering should consume validated application data rather than depend directly on YAML files or database-specific details.

### 5.4 Document rendering

Document generation will run on the server. The client will submit a validated generation request; the backend will gather the appropriate workspace content and profile, prepare renderer input, invoke the rendering process, and record the result.

LuaLaTeX is the initial rendering technology because it provides precise typographic control and is already used by the existing resume-generation workflow.

The renderer should be treated as a distinct subsystem with explicit inputs, outputs, error handling, and resource requirements. It may initially run inside the API container. A separate rendering service should only be introduced if workload, isolation, or scaling requirements justify it.

### 5.5 File and artifact storage

The relational database should store document metadata and relationships. Generated PDF files and other binary artifacts should be stored in persistent file storage, with references recorded in the database.

User data, database files, generated documents, and other persistent configuration must survive container replacement and application upgrades.

## 6. Planned technology stack and rationale

The following stack is the intended starting point. Specific libraries and versions will be selected and recorded in engineering documentation as implementation begins.

| Area | Planned technology | Rationale |
|---|---|---|
| Frontend framework | React | Widely used component-based framework; appropriate for a multi-page, interactive application and valuable experience for full-stack roles. |
| Frontend language | TypeScript | Static typing for application state, API contracts, and component interfaces; helps catch integration errors during development. |
| Backend language | Python | Builds on the existing implementation and provides a productive environment for application logic, validation, and document-generation orchestration. |
| API framework | FastAPI | Supports typed request/response models, validation, asynchronous endpoints where appropriate, and generated OpenAPI documentation. |
| Relational database | PostgreSQL | A mature relational database suited to multi-user data, transactional updates, referential integrity, and future growth. |
| ORM | SQLAlchemy | Provides a structured Python persistence layer while allowing explicit SQL where needed. |
| Database migrations | Alembic | Tracks and applies schema changes as the application evolves. |
| Document rendering | LuaLaTeX | Reuses the proven PDF-generation approach and provides fine control over typography and layout. |
| Containerization | Docker | Packages application components and their runtime dependencies into reproducible images. |
| Local orchestration | Docker Compose | Defines and runs the frontend, API, and database as a coordinated application during development and initial deployment. |
| Backend testing | Pytest | Supports unit, integration, and API-level tests for backend behaviour. |
| Frontend testing | Vitest and React Testing Library (proposed) | Supports component and frontend logic tests in the React/TypeScript environment. |
| API integration | HTTPX (proposed) | Provides an effective client for automated tests against FastAPI endpoints. |
| CI/CD | GitHub Actions | Automates validation, frontend and backend builds, container image creation, and release workflows. |
| Image registry | GitHub Container Registry | Stores versioned container images for repeatable deployment. |

### 6.1 Why PostgreSQL rather than YAML as the working store?

The current application uses YAML files effectively because its content is curated locally and the data model is relatively simple.

The planned application has different requirements: multiple users, multiple workspaces, relationships between entities, concurrent browser sessions, authentication, and document history. These requirements make a relational database a more appropriate authoritative store.

YAML will remain useful as an import/export representation. It should not be treated as a second live source of truth that can drift from the database.

### 6.2 Why keep LuaLaTeX?

The existing workflow already demonstrates that LuaLaTeX can produce the required document output. Replacing a working renderer would add risk without advancing the central full-stack objectives.

The new architecture should isolate the renderer behind a well-defined interface. This preserves the option to introduce additional output formats or rendering engines later.

### 6.3 Why Docker and Compose?

Containerization makes the application and its runtime dependencies reproducible across development and deployment environments. Compose provides a practical way to operate the initial multi-service application without introducing a more complex orchestration platform.

The deployment should use persistent volumes for database and generated-file storage. Replacing an application container must not replace user data.

### 6.4 Why GitHub Actions?

The project should demonstrate a repeatable path from source code to deployable artifacts.

The CI workflow will validate changes before they are merged. Release workflows will build and publish versioned container images. Deployment to the self-hosted environment can initially remain a deliberate manual step, using the published images and a controlled Compose configuration.

## 7. API direction

The backend API is a client-independent boundary for application capabilities. The browser frontend will use it, and future authorized clients may use it without connecting directly to the database or bypassing backend validation and authorization. The API will expose resources and operations through versionable, documented HTTP endpoints.

Likely resource families include:

- Authentication and user account operations.
- Workspaces.
- Profiles.
- Content-library items and their relationships.
- Documents and document metadata.

Operations such as content matching, gap analysis, and document generation are better represented as explicit application actions than disguised as ordinary record updates.

All resource operations must validate input, enforce authorization, and return consistent error responses. The API's OpenAPI description should be treated as a useful engineering artifact and a source of truth for client integration.

Exact route names, payload shapes, pagination conventions, error formats, and API versioning policy belong in a separate API specification.

## 8. Security and privacy direction

The application will store personal information and potentially sensitive professional material. Security must be part of the initial architecture.

The initial deployment is expected to be self-hosted and accessible over a trusted local network. This does not remove the need for authentication or authorization.

The implementation should include:

- Secure password handling using a well-established password-hashing mechanism.
- A deliberate session or token strategy, with appropriate protection against common web attacks.
- Backend authorization checks for every user-owned resource.
- Workspace-level isolation enforced by server-side queries and domain rules.
- Protection for generated documents and file-download endpoints.
- Secret management outside source control and container images.
- Input validation and safe handling of uploaded or imported data.
- Database backups and a tested restoration procedure.
- HTTPS where appropriate for the deployment environment.

The application should not be exposed directly to the public internet as part of the initial deployment. Any future remote-access design should be considered separately, including its authentication, transport security, and operational implications.

## 9. Testing and quality strategy

Testing should be layered so that important rules are verified at the level where they are implemented.

### Backend

- Unit tests for domain and application logic.
- API tests for request validation, response behaviour, and error handling.
- Authorization tests proving that one user cannot access another user's workspaces, profiles, content, documents, or generated files.
- Persistence tests for relationships, constraints, and transactional behaviour.
- Document-generation tests covering successful output and renderer failures.

### Frontend

- Tests for important components and user interactions.
- Tests for API-client behaviour and error states.
- Type checking and linting as part of continuous integration.

### Integration and deployment

- Tests that exercise the application with its database and other required services.
- Container image build checks.
- A deployment smoke test that verifies the application starts and can reach its dependencies.

The CI pipeline should make the main quality checks repeatable and visible on every proposed change.

## 10. Delivery and deployment direction

Development will take place in this repository, independently of the existing local resume-generation tool.

The intended lifecycle is:

1. Develop and test locally.
2. Run the application and its dependencies through Docker Compose.
3. Have GitHub Actions run automated checks on proposed changes.
4. Build and publish versioned container images for releases.
5. Deploy the selected release to a self-hosted server, initially TrueNAS SCALE.
6. Keep database and generated-document storage in persistent locations outside replaceable application containers.

The first deployment target is a centralized LAN-hosted instance. Browser clients on different machines will use the same service and data store; they will not maintain separate local copies of the content library or profile configuration.

## 11. Initial release scope

The initial release should demonstrate a complete and useful workflow without attempting to solve every future use case.

### Included

- Multiple authenticated accounts on one self-hosted instance, with user-owned data isolated between accounts.
- User-owned workspaces, profiles, content, and generated documents.
- Multiple workspaces per user.
- Workspace content-library CRUD operations.
- Multiple profiles and profile-management operations.
- A browser-based React/TypeScript application.
- A documented FastAPI REST API.
- PostgreSQL persistence and managed schema migrations.
- Server-side PDF generation using LuaLaTeX.
- Document metadata and generated-file retrieval.
- YAML import/export for supported workspace content. Workspace exports do not include profile data or profile-workspace associations; users associate profiles separately after an import.
- Docker Compose deployment.
- Automated backend and frontend tests.
- GitHub Actions validation and container-image release packaging.

### Deferred

- Shared workspaces and collaborative editing.
- Complex organizational roles and delegated administration.
- Public multi-tenant SaaS hosting.
- AWS deployment and cloud-specific infrastructure.
- Advanced document-template marketplaces or plugin systems.
- AI-generated or automatically authored source content.
- Distributed rendering or independent rendering workers.

These items may become useful later, but they are not necessary to validate the product's central model or achieve the initial engineering objectives.

## 12. Risks and design questions to resolve

The following questions should be addressed in focused engineering documents or implementation decisions:

1. **Profile fields and interactions:** Profile ownership, workspace association, deletion warnings, and the effects on existing generated artifacts are defined in the product requirements. Exact profile fields, validation, and detailed create/edit interactions remain to be specified.
2. **Artifact lifecycle:** What metadata is needed to retrieve and manage generated artifacts, and should an unapproved rendered preview be retained or discarded? The initial release does not retain a generation recipe or promise exact reproduction.
3. **Content extensibility:** How generic should the initial content model be, and where should document-type-specific structure begin?
4. **Authentication strategy:** Which session or token model best fits a browser-based application hosted on a private network?
5. **Artifact lifecycle:** How long should generated files be retained, and how should users delete or regenerate them?
6. **Import/export validation:** Workspace exports exclude profiles and profile-workspace associations. How should schema versions, invalid references, duplicate identifiers, and partial imports be handled?
7. **Backup and recovery:** How are the database snapshot and generated-artifact archive kept consistent, what compatibility metadata and migration paths are needed for restore, and how are staged restore, validation, and rollback handled? Backup storage, protection, and scheduling are the operator's responsibility.

These decisions should be made explicitly rather than allowed to emerge accidentally from early implementation shortcuts.

## 13. Longer-term direction

The long-term opportunity is a general-purpose structured-content-to-document platform.

The first release should remain grounded in the resume-generation use case. Nevertheless, the domain model and application boundaries should avoid unnecessary coupling to employment history or any single document category.

If the platform succeeds, additional document types could use the same fundamental capabilities: curated source data, purpose-specific organization, profile and presentation settings, selection, and rendering.

The measure of success is not the number of technologies used or features accumulated. It is a dependable application that solves a real problem, can be operated and maintained, and has an architecture that supports deliberate extension.
