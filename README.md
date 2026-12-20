# Dynamic Budgeting

A budgeting app for people whose income and real lives change. Traditional fixed-dollar budgets can become unrealistic when work hours, pay, opportunities, or unexpected expenses change. The goal is to help users make informed tradeoffs and stay engaged with a flexible plan instead of abandoning it when life changes.

**Status:** discovery and design. No application has been built in this repository. This document records the current vision and open questions, not a finished technical specification.

## Product vision

A visual, interactive budgeting portal supported by a conversational AI experience. The user can understand their current position, explore choices, and adjust a plan that responds to actual income, obligations, spending, and progress toward goals. The user wants ChatGPT to serve as the connection to their accounts and the system, ideally presenting one integration to the portal. Whether that architecture is technically possible and reliable remains to be validated.

## Desired behavior

- Record or obtain actual income and allocate available money dynamically using user-defined percentages, rather than relying only on fixed monthly dollar targets.
- Fund obligations first, including tithing, time-bound contractual payments, and essential living expenses, then apply the user's chosen percentages to money remaining. Define funding details with the user.
- Automatically move to the next phase's rules and goals when all goals in the current phase are reached. For example, a six-month reserve may be a milestone. If user-assigned accounts fall below required thresholds, support returning to an earlier phase, with ChatGPT helping communicate it. Percentages and benchmarks are configurable; timing, thresholds, and effects on previous allocations need clarification.
- Present cash, investing, lifestyle, categories, goals, progress, and remaining spending capacity in an understandable dashboard. Track liquid and non-liquid assets and liabilities separately from spendable cash.
- Record and correct transactions, distinguish posted from pending, identify internal transfers, carry category balances forward, retain change history, and show actuals separately from projections.
- Support real-life changes and overspending: show the impact of a choice and let the user decide which category can cover it.
- Explore contextual alerts, such as warning a user near a restaurant when the eating-out category is empty and suggesting a transfer between categories. Location access, timeliness, consent, and platform support are unresolved; this is an idea, not an implemented capability.
- Keep gift spending separate from dates and personal fun when configured by the user. Respect the user's own priorities rather than hard-coding personal amounts.
- Make financial information, calculations, assumptions, and the source and freshness of account data understandable; seek user confirmation for consequential actions.

## Budget flow (concept)

```mermaid
flowchart TD
    A[Actual available income] --> B[Fund user-defined obligations]
    B --> C[Calculate remaining amount]
    C --> D[Apply current phase percentages]
    D --> E[Cash and reserves]
    D --> F[Investing]
    D --> G[Lifestyle categories]
    E --> H[Check milestone rules]
    H --> I[Transition when all phase goals are met]
    G --> J[Review spending and tradeoffs]
```

Rules for shortfalls, allocation timing, percentage totals, reserve calculations, category transfers, and when a phase change takes effect need design and testing. One illustrative earlier allocation, 45% cash, 35% investing, and 20% lifestyle, totals 100%; different phases and real user settings must be explicitly defined. Other previously discussed example allocations do not always total 100%, so the unassigned remainder needs a deliberate rule.

## Local technology direction

The first working version is intended to run on the owner's laptop: Node.js, Express, EJS templates, HTML/CSS, Knex, and local PostgreSQL. EJS is preferred for familiarity; React is an option, not required. Use straightforward JavaScript and keep the design focused on the core purpose. GitHub provides version control. A future migration to Supabase or online hosting is only a possibility; it is outside the current work.

## Conceptual system and infrastructure

```mermaid
flowchart TD
    U[User] <--> B[Budget system and dashboard]
    B <--> D[Local PostgreSQL via Knex]
    B <-. desired single integration .-> C[ChatGPT integration layer]
    C <-. authorized financial tools .-> F[Financial accounts]
    B -. optional .-> N[Notifications and location]
```

Dashed links are aspirations or unresolved integrations. This is a conceptual diagram, not a deployment plan. The AI service is not assumed to provide persistent storage, background execution, account connectivity, location access, or a secure API until verified. The intended application and database run on the laptop; specific integration methods, permissions, privacy, security, reliability, and notification support still need decisions. The budget system owns persistent state and deterministic calculations. A standalone OpenAI API connection does not automatically provide access to financial connections in ChatGPT. Investigate a ChatGPT-native app and budget tools first; discuss alternatives with the user if the preferred approach is unsupported.

## Design inputs

See the [feature inventory](docs/FEATURE_INVENTORY.md) for the owner's current Must, Should, Could, and Won't priorities for the design sprint.

See [product and design context](docs/PRODUCT_AND_DESIGN_CONTEXT.md) for the full supplied handoff, including the agreed functional requirements, screen descriptions, data model, source sketches, and open questions.

The user supplied hand-drawn dashboard and architecture concepts in the **Budget Dashboard Design** conversation. The user authorized publishing these design references. The available source images are [IMG_7129.png](https://chatgpt.com/library?file_id=libfile_b90b02fa759081918b7556eb3175ff0f&account_id=personal) and [IMG_7131.png](https://chatgpt.com/library?file_id=libfile_c262ed23abc48191a91a5b34093db9e6&account_id=personal). These links point to Library and may require access; the image files have not yet been added to GitHub. The handoff identifies the first as the dashboard, projections, and goals mockups, and the second as the infrastructure sketch. The owner has supplied WebP versions in chat: [page mockups](https://chatgpt.com/library?file_id=libfile_57e86beb8b2c8191a8f63dbd0590c386&account_id=personal) and [system sketch](https://chatgpt.com/library?file_id=libfile_ebd68ba92cc88191a71385f76427ded2&account_id=personal). Their binary files could not be transferred to this workspace; Library links may require access.

## Delivery roadmap

1. **Discovery and architecture:** consolidate sketches, user journeys, requirements, diagrams, constraints, and open decisions with the user.
2. **Low-fidelity mockups:** map the key screens and flows using the supplied sketches; review and refine together.
3. **AI-generated visual mockup:** create a nonfunctional, non-stateful representation with sample data to explore the experience.
4. **Vertical slices:** agree on small end-to-end capabilities and implement, test, and review each slice until a working system emerges. Use the local-first stack described above; validate integrations before committing to them.

## Questions to resolve

- Review the supplied dashboard, projections, goals, and infrastructure sketches with the user, and continue reviewing the initial MoSCoW priorities recorded in the feature inventory.
- How are obligations and essentials funded across irregular paychecks? What happens when income cannot cover them?
- What counts toward each milestone, how are percentage remainders handled, and when are phase changes applied?
- What is the source of truth for balances, transactions, allocations, and user decisions? How are stale or inconsistent sources handled?
- What account and AI integrations can actually support the desired experience? What permissions, consent, security, and data retention are appropriate?
- What devices and platforms should the app support, and is location-based notification technically and personally acceptable?
- What should be included in the first low-fidelity screen set and eventual first vertical slice?

## Project management and documentation

[AGENTS.md](AGENTS.md) guides contributors and agents. Record meaningful decisions and changes here as the project evolves; Git history is the record of code changes. Do not present ideas, mockups, or unverified integrations as completed functionality. This public repository must not contain account details, real transactions, credentials, or other sensitive personal data.

## Local workspace

The `Code base` folder inside the Dynamic Budgeting Apps project folder is the designated local location for the repository and future application code. The current environment could not clone GitHub due to network/DNS restrictions; until a checkout is established, local files are copies and are not automatically synchronized or version controlled. GitHub remains the repository source of truth.
