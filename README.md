# Forma

A multi-user application for maintaining structured content, organizing it into purpose-specific workspaces, and generating polished documents from that content.

> **Project status:** Initial planning and architecture  
> **Working title:** Forma

## Overview

Forma is intended to turn curated information into reusable, purpose-built documents.

The first practical use case is resume and application-document generation. The underlying model is deliberately broader: users maintain independent workspaces, each containing a structured content library and one or more profiles. They can select and organize content, then generate documents using configurable presentation and rendering settings.

For example, one user might maintain separate workspaces for software engineering and graphic design. Each workspace has its own content library, preventing unrelated experience from being mixed into the wrong document. Multiple users can use the same application while their data remains isolated.

The application is being designed as a real, self-hostable full-stack product—not simply as a local script with a web interface.

## Product goals

- Support multiple authenticated users from the outset.
- Allow each user to create multiple independent workspaces.
- Keep each workspace's content library separate from other workspaces.
- Support multiple profiles and presentation configurations.
- Provide a browser-based interface for managing content and generating documents.
- Expose application capabilities through a documented REST API.
- Generate documents deterministically from selected, validated content.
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
- **Profiles** — identity and presentation information used when generating documents.
- **Documents** — generated artifacts and the information needed to manage them.

The database will be the authoritative working store. YAML will remain an important import/export format for portable, human-readable content and profile data. The API will exchange JSON with browser clients and other authorized consumers.

The frontend will communicate with the backend through the REST API. It will not connect directly to the database. Document generation will be performed server-side so clients do not need a local Python or LuaLaTeX installation.

## Development principles

1. **Keep content and presentation separate.** Curated information should not be entangled with the visual layout of a generated document.
2. **Preserve provenance.** Generated documents should be traceable to the workspace, profile, and selected content used to produce them.
3. **Make isolation structural.** User and workspace ownership must be enforced by the data model and API authorization, not merely by hiding interface elements.
4. **Prefer deterministic generation.** Given the same validated inputs and rendering configuration, document generation should produce a predictable result.
5. **Keep data portable.** Users should be able to export and import supported content in documented formats.
6. **Treat deployment as part of the product.** A clean installation should be reproducible from versioned application artifacts and persistent configuration/data.
7. **Build only the generality the product needs.** The underlying model should support more than resumes without attempting to anticipate every possible document type.

## Initial scope

The first release is intended to include:

- User authentication and user-level data isolation.
- Multiple workspaces per user.
- Workspace content-library management.
- Multiple profiles and profile management.
- Document generation and generated-document retrieval.
- A React/TypeScript browser interface.
- A FastAPI REST API backed by PostgreSQL.
- Docker Compose deployment.
- Automated tests and a GitHub Actions build/release pipeline.

Advanced collaboration, complex role hierarchies, cloud hosting, and AI-driven content authoring are outside the initial scope.

## Repository documentation

The architecture and product direction are being developed alongside the implementation. The initial high-level vision and technology rationale are documented separately:

- [`docs/architecture/PRODUCT_VISION_AND_TECHNOLOGY.md`](docs/architecture/PRODUCT_VISION_AND_TECHNOLOGY.md)

This document is expected to evolve. As the project matures, product vision, technical architecture, domain modelling, API contracts, deployment, and operational guidance should be split into focused documents.

## Status

This repository is being established as a new project so that development of the full-stack application can proceed independently of the existing local resume-generation tool. The existing tool is a source of requirements and proven functionality, but its current implementation is not assumed to be the final architecture.
