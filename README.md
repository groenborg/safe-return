# Safe Return

Equipment borrowing and returns for organizations. This repository will contain the full codebase alongside its product, design, architecture, and development documentation.

| Area | Purpose and starting points |
| --- | --- |
| [Product](docs/product/) | What the product does: [product outline](docs/product/PRODUCT.md) and [glossary](docs/product/GLOSSARY.md); the detailed [specification](docs/product/SPEC.md) is frozen as of 6 Dec 2026. |
| [Design](docs/design/) | How it looks and how people interact with it: [wireframes](docs/design/wireframes/README.md), with room for visual identity, high-fidelity mockups, and design specifications. |
| [Architecture](docs/architecture/) | How the system is structured: [technical architecture](docs/architecture/ARCHITECTURE.md) and [conceptual database model](docs/architecture/data-model.dbml). |
| [Development](docs/development/) | How to build and operate it: [initialization plan](docs/development/INITIALIZATION_PLAN.md) and [service setup and operations](docs/development/SERVICE_SETUP.md). |

During initialization, application code will go in `apps/{web,api,cli}/`, reusable packages in `packages/{db,shared}/`, and integration and end-to-end tests in `tests/`. Unit tests will live alongside their code. Executable database schema and migrations will belong in `packages/db/`; workspace and deployment configuration will live at the repository root.

Application packages and setup scripts have not been implemented yet. Commands in the initialization documents describe the intended setup once those milestones are completed.
