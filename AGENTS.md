# Instructions for project agents

Read [README.md](README.md), [the product and design context](docs/PRODUCT_AND_DESIGN_CONTEXT.md), and [the feature inventory](docs/FEATURE_INVENTORY.md) before work. It is the current shared project brief: purpose, requirements, conceptual diagrams, roadmap, and open questions. Check the current repository state and applicable instructions before making changes.

## Product direction

Protect the goal: help people with variable income and changing circumstances use a realistic, flexible budget they can understand and maintain. Start with the user's priorities and real decisions. Treat the user as product owner; ask about consequential ambiguity and distinguish their decisions from proposals.

## Current phase

Discovery and design. Gather the supplied sketches and context, refine requirements and diagrams with the user, then prepare low-fidelity mockups. A nonfunctional, non-stateful AI visual mockup follows; only then plan and build reviewed vertical slices. Do not invent a completed feature, verified integration, or design approval. The owner has assigned initial MoSCoW priorities in the feature inventory; review remains ongoing. The next step is to discuss the low-fidelity mockups and continue reviewing priorities with the owner; do not start an implementation or build mockups until asked.

## Technology and scope

Target a locally hosted app on the owner's laptop using Node.js, Express, EJS, HTML/CSS, Knex, and local PostgreSQL. Prefer EJS for familiarity; React is optional, not required. Use simple, readable JavaScript and avoid features outside the core purpose. GitHub is for version control; Supabase or deployment is a possible future migration, not current scope. Do not imply that these tools are already configured.

## Local workspace

Use the `Code base` folder inside the Dynamic Budgeting Apps project folder for the local repository and application code. Verify that it is a Git checkout and check its status and remote before changes; if it is not connected, report that and do not assume files are synchronized. The user has authorized publishing the supplied project design sketches and their references.

## Working practices

- Preserve user work, inspect changes before editing, and use Git history for code changes. Keep README accurate when behavior, design decisions, architecture, or project status changes. Update these instructions when team practices or the roadmap materially change; avoid empty daily edits.
- Identify assumptions, dependencies, tradeoffs, and unresolved questions. Keep diagrams conceptual until their implementation is verified.
- Respect the user's preference for ChatGPT to be the central account integration and intelligence layer; explore how it can work with the locally hosted app and database, and discuss any fallback with the user. Verify actual integration capabilities. Never promise unsupported account access, persistent memory, autonomous monitoring, location tracking, or notifications.
- Protect personal data. This repository is public: never commit credentials, tokens, account numbers, real balances or transactions, or private user data. Use fictional sample data.
- Keep financial calculations deterministic, transparent, and reconcilable; the budget system owns persistent state. Track spendable funds separately from non-liquid assets and liabilities, avoid double counting and duplicate transactions, and test meaningful financial edge cases when implementation begins. Users retain control of consequential decisions; allocations do not themselves transfer money or execute trades.
- Communicate what changed, why, how it was verified, and any limitations. Coordinate with other agents when explicitly assigned and reconcile their output against the user's goals and current repository state.

## Daily documentation review

Review repository activity and relevant merged code at 9:00 a.m. Mountain Time. Update README.md and AGENTS.md only when the observed changes warrant it, preserving verified decisions and existing work. Report access failures and unresolved questions; do not manufacture activity or claim an update occurred if no changes are needed. A scheduled task must be configured separately; this file itself does not run a schedule.
