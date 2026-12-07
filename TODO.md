# TODO

Work still to do before and during implementation. Tick a task off when it is done, and add new tasks as they come up.

What to build is in [PRODUCT.md](docs/product/PRODUCT.md) and its [context cards](docs/product/contexts/). How it is built is in [ARCHITECTURE.md](docs/architecture/ARCHITECTURE.md) and [data-model.dbml](docs/architecture/data-model.dbml). How services are set up is in [SERVICE_SETUP.md](docs/development/SERVICE_SETUP.md).

## Next

- [ ] **Create high-fidelity designs**
  - Start from the v1 wireframes ([README](docs/design/wireframes/README.md), live canvas linked there).
  - Before drawing, settle the boxes marked **NEW** (not in PRODUCT.md yet) and **OPEN** (one of PRODUCT.md's open questions). Record each decision in PRODUCT.md and its cards (the `apply-spec-change` skill does this).
  - Set the visual identity first (colour, type, spacing, core components), then design every screen in the wireframes README on mobile and desktop, including empty, loading, error and blocked states.
  - Bring `M-Auth` onto the context-card ids (C01–C03) instead of the old SPEC.md ids.
  - Meet WCAG 2.1 AA: contrast, visible focus, touch targets, phones from 360 px wide.
  - Save them under `docs/design/` with a README listing each screen and the cards it covers, like the wireframes.
  - **Done when:** every v1 screen has a high-fidelity design that matches PRODUCT.md, with no open NEW or OPEN boxes.

- [ ] **Use Wayfinder to break down a full implementation plan into tasks**
  - Input: PRODUCT.md and its context cards, ARCHITECTURE.md, data-model.dbml, SERVICE_SETUP.md and the high-fidelity designs.
  - Output: an ordered list of implementation tasks, each small enough to review on its own, with what it depends on, the cards (C01–C25) and rules (R1–R23) it covers, and how to tell it is done.
  - Cover the foundation (workspace, database and roles, RLS, auth, job queue, CI, deployment) as well as every context card and screen.
  - The foundation is already planned in [INITIALIZATION_PLAN.md](docs/development/INITIALIZATION_PLAN.md), brought in line with PRODUCT.md on 7 Dec 2026, and does not wait for this breakdown. Start from its milestones and its module-to-card table; retire it once the tasks here cover it.
  - The foundation tasks need no designs; screen tasks wait for the high-fidelity designs.
  - **Done when:** every card and screen is covered by at least one task, and the tasks are added to this file or linked from it.
