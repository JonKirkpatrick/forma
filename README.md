# Forma

A multi-user application for maintaining structured content, organizing it into purpose-specific workspaces, and generating polished documents from that content.

> **Project status:** Initial planning and architecture  
> **Working title:** Forma

## Overview

Forma is intended to turn curated information into reusable, purpose-built documents.

The first practical use case is resume and application-document generation. The underlying model is deliberately broader: users maintain independent workspaces, each containing a structured content library. Profiles are owned by users and can be associated with multiple workspaces owned by the same user, allowing them to reuse identity and presentation details without duplication.

For example, one user might maintain separate workspaces for software engineering and graphic design. Each workspace has its own content library, preventing unrelated experience from being mixed into the wrong document. Multiple users can use the same application while their data remains isolated.

## Product goals

- Support multiple authenticated users from the outset.
- Allow each user to create multiple independent workspaces.
- Keep each workspace's content library separate from other workspaces.
- Support multiple profiles and presentation configurations.
- Provide a browser-based interface for managing content and generating documents.
- Expose application capabilities through a documented REST API.
- Generate documents from selected, validated content using predictable application behavior.
- Run as a containerized application that can be deployed on a local server.
- Establish automated testing, build, and release workflows.

## Planned technology

| Area | Planned technology | Role |
|---|---|---|
| Frontend | React + TypeScript | Browser-based application and typed client code |
| API | Python + FastAPI | REST API, validation, and application logic |
| Database | PostgreSQL | Authoritative relational data store |
| ORM and migrations | SQLAlchemy + Alembic | Database access and schema evolution |
| Document rendering | LuaLaTeX | PDF generation and typographic control |
| Packaging and deployment | Docker + Docker Compose | Reproducible multi-service deployment |
| Testing | Pytest and appropriate frontend test tooling | Automated backend and frontend verification |
| CI/CD | GitHub Actions | Continuous validation, image builds, and release packaging |
| Image distribution | GitHub Container Registry | Versioned container image publication |

These are planned choices, not claims about the current implementation. The architecture may be refined as requirements are validated.

## Architectural direction

The initial domain model is organized around:

- **Users** — authenticated application users.
- **Workspaces** — purpose-specific collections owned by users.
- **Content libraries** — structured, curated information belonging to a workspace.
- **Profiles** — user-owned identity and presentation information that can be associated with multiple workspaces owned by that user.
- **Documents** — durable generated artifacts with only the metadata needed to own, secure, retrieve, and manage them.

The database will be the authoritative working store. YAML is the proposed import/export format for portable, human-readable workspace content. Workspace exports do not include profile data or profile-workspace associations; users associate profiles with workspaces separately. The API will exchange JSON with browser clients and other authorized consumers.

The frontend will communicate with the backend through the REST API. It will not connect directly to the database. Document generation will be performed server-side so clients do not need a local Python or LuaLaTeX installation.

## Development principles

1. **Keep content and presentation separate.** Curated information should not be entangled with the visual layout of a generated document.
2. **Preserve the artifact, not the recipe.** The rendered document is durable; the generation inputs and process are ephemeral. Forma does not promise exact regeneration from historical source content.
3. **Make isolation structural.** User and workspace ownership must be enforced by the data model and API authorization, not merely by hiding interface elements.
4. **Keep generation request-scoped.** Generate each document from the user's current selections and settings without retaining a replayable generation recipe.
5. **Keep data portable.** Users should be able to export and import supported content in documented formats.
6. **Treat deployment as part of the product.** A clean installation should be reproducible from versioned application artifacts and persistent configuration/data.
7. **Build only the generality the product needs.** The underlying model should support more than resumes without attempting to anticipate every possible document type.

## Initial scope

The first release is intended to include:

- User authentication and user-level data isolation.
- Multiple workspaces per user.
- Workspace content-library management.
- Multiple user-owned profiles and profile management, with profiles associated with workspaces as needed.
- Document generation and generated-document retrieval.
- A React/TypeScript browser interface.
- A FastAPI REST API backed by PostgreSQL.
- Docker Compose deployment.
- Automated tests and a GitHub Actions build/release pipeline.

Advanced collaboration, complex role hierarchies, cloud hosting, and AI-driven content authoring are outside the initial scope.

## Repository documentation

The product and technical direction are being developed alongside the implementation:

- [Product vision and technology](docs/PRODUCT_VISION_AND_TECHNOLOGY.md)
- [User scenarios](docs/product/user-scenarios.md)
- [Product requirements](docs/product/requirements.md)
- [ADR-001: Preserve Generated Artifacts, Not Generation Recipes](docs/decisions/adr-001-artifact-first-document-lifecycle.md)

This document is expected to evolve. As the project matures, product vision, technical architecture, domain modelling, API contracts, deployment, and operational guidance should be split into focused documents.

## Status

This repository is being established as a new project so that development of the full-stack application can proceed independently of the existing local resume-generation tool. The existing tool is a source of requirements and proven functionality, but its current implementation is not assumed to be the final architecture.
