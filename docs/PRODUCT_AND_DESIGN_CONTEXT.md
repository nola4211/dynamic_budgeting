# Dynamic Budgeting — Product & Design Context
**Handoff date:** December 19, 2026
**Owner:** Nolan Ford
**Status:** Discovery / low-fidelity design; architecture feasibility not yet validated
**Repository:** https://github.com/nola4211/dynamic_budgeting

## Current local-first decisions and sprint direction

The owner wants the app and PostgreSQL to run locally on their laptop. Use Node.js, Express, EJS, plain HTML/CSS, Knex and PostgreSQL; EJS is preferred over React for familiarity. Keep code straightforward and feature scope centered on the main budgeting problem. GitHub provides version control. Supabase and hosted deployment are possibilities for a later migration, not the present goal. This technology direction does not mean the environment or application has been configured.

Current work is discovery and discussion of low-fidelity mockups based on the supplied sketches. The owner wants to collaboratively review the existing system requirements and classify them using MoSCoW (must, should, could, and won't for this design sprint). Initial priorities and subsequent owner decisions are recorded in [the feature inventory](FEATURE_INVENTORY.md). Do not build the app, functional prototype, or new mockups until requested. The later sequence remains a nonfunctional AI visual mockup followed by functional vertical slices.

The owner has supplied [page sketches](https://chatgpt.com/library?file_id=libfile_57e86beb8b2c8191a8f63dbd0590c386&account_id=personal) and a [system diagram](https://chatgpt.com/library?file_id=libfile_ebd68ba92cc88191a71385f76427ded2&account_id=personal). The visual design sketches are low fidelity; the technical arrows describe intent, not a verified integration. The image binaries are not yet stored in the repository because attachment transfer failed; the Library references may require access.

## 1. Instructions to the receiving agent
Use this document and the two original sketches as design context. Preserve the owner's purpose and decisions; do not substitute a conventional fixed-dollar budgeting application. Separate confirmed requirements, proposed implementation choices and unresolved questions. Ask before finalizing ambiguous business rules. Keep project documentation aligned with the repository's README and AGENTS.md; this handoff is design context, not a verified snapshot of the codebase. Do not assume any financial account credentials, current balances, or real transaction data are included here.

## 2. Purpose and problem
The user struggles to consistently follow budgets because:
- Income varies with hours worked, pay rates and timing.
- Opportunities and mistakes arise; rigid plans do not adapt well.
- Overly tight budgets are unrealistic and difficult to sustain.

The product should be an easy-to-use, visually appealing, clear financial decision system, not merely a transaction tracker. It should show how much money the user has, what every dollar is for, and how financial goals influence future allocations. The user can make informed changes without treating every deviation as failure.

**Design principle:** Every dollar has a purpose, but that purpose is allowed to change.

## 3. Confirmed core concepts
- Dynamic allocations: percentage-based budgets for residual income rather than predetermined fixed discretionary dollar amounts.
- Obligations are funded first: tithing, contractual/time-bound payments, and essential living expenses (e.g. rent, utilities, basic groceries).
- Apply the active phase's percentages only to income available after obligations have been accounted for.
- Goals/benchmarks determine phase transitions. When all goals of a phase are reached, automatically update to the next phase's rules and goals.
- Monitor both liquid and non-liquid assets and liabilities; distinguish spendable money from net worth.
- Record transactions, maintain category balances, and let users adapt budgets to unexpected spending.
- Show visual differences between categories with positive balances, zero balances and negative balances.
- Provide a conversational AI assistant and a persistent interactive dashboard.
- ChatGPT should be the centralized integration and intelligence layer between connected accounts and the budget system, ideally requiring only one external integration from the budget application's perspective. The budget system retains its own deterministic logic and persistent storage.
- The user wants proactive financial guidance, potentially including location-triggered notifications before overspending. This is an aspirational feature requiring feasibility and consent checks.

## 4. Allocation and phase rules
### Proposed order of operations
1. Receive and validate income/transaction data (distinguish actual posted money from forecasts).
2. Identify and reserve amounts required for obligations; avoid funding an already-covered obligation twice.
3. Compute residual available income.
4. Apply active phase percentages to residual income, not gross or total income.
5. Assign resulting funds to cash reserves, investing, and lifestyle; distribute to subcategories according to configured rules.
6. Update balances, check goal progress and alert the user when a benchmark is attained.
7. When all goals in the phase are met, transition to the next phase, updating the active percentages and goals.

### Example phases and percentages — NOT final rules
| Phase or example | Cash reserves | Investing | Lifestyle | Benchmark |
|---|---:|---:|---:|---|
| Phase 0 in sketch | 45% | 35% | 20% | One month ahead |
| Phase 1 in sketch | 30% | 50% | 20% | Six months in cash |
| Illustrative later phase from written explanation | 30% | 45% | 25% | After six months of expenses covered |

The written proposal also gives 45/35/20 as an initial allocation example. The sketch labels Phase 2 without final numbers. Treat all phase numbers as editable examples pending confirmation, not hardcoded financial recommendations. The user has discussed other percentages in prior personal budget planning; the platform must be configurable rather than assuming those are final product defaults.

Example with $500 residual income and phase 0: $225 cash, $175 investing, $100 lifestyle. The allocation engine performs exact arithmetic and handles rounding deterministically. Allocating a category does not by itself execute a bank transfer or an investment trade.

**Owner decision:** Revert to an earlier phase when balances in assigned accounts fall below required thresholds. ChatGPT should help communicate this. Define the thresholds, timing, and treatment of existing allocations with the owner.

## 5. Functional requirements
The owner agreed to the previously proposed additional functional requirements. The following combines them with original requirements.

| ID | Requirement |
|---|---|
| FR-01 | Display the user's financial position and the purpose assigned to available money in a clear dashboard. |
| FR-02 | Record/import financial transactions and maintain their history. |
| FR-03 | Identify outstanding/unfunded obligations before allocating discretionary funds. |
| FR-04 | Recalculate allocations when new income is received, using percentages for residual income after obligations. |
| FR-05 | Support editable allocation percentages determined by an active phase. |
| FR-06 | Allow users to define and modify financial goals and benchmarks. |
| FR-07 | Track progress toward goals and alert the user when a goal is reached. |
| FR-08 | When all goals in a phase are reached, update to the next phase's goals and allocation rules. |
| FR-09 | Monitor available liquid and non-liquid assets. |
| FR-10 | Track liabilities and provide an accurate net worth view. |
| FR-11 | Visually distinguish categories with available funds, zero funds, and negative balances. |
| FR-12 | Allow users to reallocate money between budget categories. |
| FR-13 | Carry forward unused category balances. |
| FR-14 | Distinguish pending transactions from posted transactions. |
| FR-15 | Distinguish internal account transfers from income and expenses. |
| FR-16 | Maintain a history of budget changes and phase transitions. |
| FR-17 | Support manual transaction corrections. |
| FR-18 | Distinguish projected financial information from actual financial information. |
| FR-19 | Present projections for income, expenses, and net worth. |
| FR-20 | Provide conversational access to financial information, budget decisions, explanations and personalized recommendations. |
| FR-21 | Retrieve financial account data via a centralized integration through ChatGPT if technically supported; do not require individual account integrations in the budget application as the intended design. |

### Aspirational requirements (not proven implementable)
- Location-aware guidance: if the user enters a restaurant and the eating-out allocation is zero, notify them of that fact and suggest eligible categories from which they could reallocate before spending.
- Timely background updates when transactions arrive and goal thresholds are crossed. Data freshness depends on integration, sync cadence and scheduling support.
- Explicit approval for consequential reallocations or any external money movement; automatic phase changes are budget-rule changes, not automatic investment trades.

## 6. Screens and interaction design (from original sketch)
**Reference: IMG_7129.png.** Low-fidelity conceptual drawing; numbers shown are illustrative only.

### Dashboard / home
- Hamburger navigation at top left; navigation to projections and goals.
- Top horizontal visual summarizes Cash (green), Investing (blue) and Lifestyle (yellow/orange), including amounts and percentages/progress.
- Main categories show available or funded amount compared with target:
  - Necessities: rent, utilities, groceries, copays/medical, etc.
  - Build: cash savings/reserves and investing.
  - Lifestyle: allowance, dates, subscriptions (classification subject to whether a subscription is an obligation).
- The sketch groups necessities and related commitments as must-be-paid-first and other spending as lifestyle.
- A compact active-phase goal widget at right with progress indicator, e.g. one-month cash buffer.
- ChatGPT icon/entry point opens a chat panel with messages and input.
- A zero or negative category should be visually recognizable at a glance; use labels/icons as well as color.
- Amount labels must be unambiguous: allocated, spent, remaining, target and available account balance are different concepts.

### Projections
- Income versus expenses over time, initially sketched as green income and red expenses.
- Net worth over time on a separate chart.
- Clearly label actual vs projected values, period, assumptions and units.

### Goals
- Current phase prominently highlighted (sketch: Phase 0 in progress).
- Each phase shows percentage breakdown, benchmarks and completion/progress.
- User should be able to review goals, configure them, and see the impact of a phase transition.

### Visual direction
Clear, compact, accessible, minimal and useful. The drawings are low fidelity, not a mandate for exact pixels, dimensions, or typography. Preserve their hierarchy and workflow when developing higher fidelity mockups. Do not add decorative clutter or fake financial values presented as live data.

## 7. Infrastructure and integration
**Reference: IMG_7131.png.** Owner's original high-level diagram:
- User and Budget System exchange inputs, budget information, and decisions.
- Budget System sends user inputs to OpenAI/ChatGPT; receives financial data.
- Budget System writes goals/user data to Data Storage.
- Data Storage provides user preferences and budget context to the AI.
- Owner wants ChatGPT to connect all financial accounts and act as a single integration point, not just a chatbot on top of a separately integrated finance app.

### Intended logical architecture (conceptual, not yet validated)
```mermaid
flowchart LR
    U[User] <-->|Inputs and decisions| B[Dynamic Budget System]
    B <-->|Single intended integration: requests and financial data| C[ChatGPT]
    B <-->|Budget state and history| D[(Application database)]
    C <-->|Authorized financial tools| F[Connected financial accounts]
    C -.->|Scoped budget context via system tools| B
    F -.-> A[Chase / Marcus / Fidelity / other accounts]
```

The diagram intentionally expresses the target architecture rather than a claim that this integration works today.

### Component responsibilities
| Component | Responsibility |
|---|---|
| Financial institutions | Authoritative account balances, transactions, holdings and liabilities. |
| ChatGPT / AI integration layer | Retrieve available connected financial data, coordinate tools, assist categorization, explain finances, recommend reallocation, and reason with user preferences and available context. |
| Budget system | Dashboard, input handling, deterministic allocation calculations, financial goal evaluation and transitions, projection calculations and transaction processing. |
| Persistent database | Accounts and transactions (synced records), categories, allocation ledger, obligations, goals, phases, rules, preferences, financial and decision history. |
| Notification/scheduling layer | Goal alerts, overspending guidance and potential opt-in contextual alerts; background invocation and freshness need validation. |

The owner envisions ChatGPT communicating with the local budget database and updating it with known financial information. This is a design goal; test authorized access, data provenance, validation, write controls, and the actual connection before assuming it works. Budget calculations remain deterministic and consequential actions require user confirmation.

### Critical architecture distinction
Connecting a standalone application to the OpenAI API does NOT automatically grant it access to a user's existing financial connections inside ChatGPT. API tools may require separate authorization. This is the central technical feasibility question.

Earlier handoff suggested investigating a ChatGPT-native app/plugin backed by an MCP server. The owner's newer direction is a locally hosted Node/Express/EJS application and local PostgreSQL; investigate whether any ChatGPT-native tools can support that architecture, without assuming a ChatGPT-native UI replaces the local app:
- ChatGPT invokes budget-system tools to read/write budget data and display an interactive dashboard.
- ChatGPT may use its existing connected tools in its own conversation context, subject to actual permissions and supported workflows.
- Test whether the financial connector and custom budget tools can be used together to retrieve verified data and deliver structured transaction/account data to the budget database.
- If that cannot be supported reliably, discuss a fallback with the owner rather than silently introducing separate bank integrations. A standalone API-based app with appropriately authorized data sources is a possible fallback, not the preferred architecture.
- The immediate direction is a local browser-based app; any additional ChatGPT-native interface remains an open future option.

References from prior research:
- https://help.openai.com/en/articles/11487775-connectors-in-chatgpt
- https://developers.openai.com/api/docs/guides/tools-connectors-mcp
- https://developers.openai.com/plugins/build/chatgpt-ui
- https://developers.openai.com/plugins/build/app-quickstart
Recheck current official docs and account-specific access before implementation. These links do not establish that the user's financial connector is available for this particular cross-tool flow.

## 8. Data model and money with a job
Keep physical account location distinct from budgeting intent. An account is where money is held. A budget category is what that money is for; multiple category allocations may correspond to funds held in one bank account. Do not double-count assets because they also have a budget assignment. Do not treat non-liquid net worth as currently spendable.

Example: checking may hold money assigned to rent and food; savings may hold the emergency fund; investments are tracked for net worth. Credit-card liabilities are tracked and should not be confused with free cash.

Conceptual entities (suggested, not a finalized ERD):
- User / Preferences
- Financial Account / Account Balance Snapshot
- Transaction (source ID, status, amount, date, categorization, transfer link)
- Budget Category / Allocation Rule / Allocation Ledger Entry
- Obligation (amount, due date, recurrence, funded amount)
- Phase / Goal / Goal Progress / Phase Transition
- Notification / Financial Projection
- Audit history

Use a deterministic, reconcilable ledger for balances. AI-generated interpretations are not the source of truth. Repeated syncs must be idempotent and avoid duplicating transactions; corrections, pending/posted matches, transfers, refunds and credit card payments should reconcile appropriately.

## 9. User-specific preferences (configurable, not universal defaults)
The motivating personal workflow includes:
- Tithing at 10% of take-home pay, before all other uses; fast offering tracked separately.
- One-month-ahead cash buffer before the emergency reserve benchmark; six months of necessary expenses as a later benchmark.
- Cash savings and investments tracked separately; lifestyle includes separate gifts, dates and personal fun categories.
- Driving costs belong in car costs (no separate travel category in the owner's personal model).
- Income may vary by employer, pay rate, work hours and payroll timing.
- Existing financial institutions discussed: Chase, Marcus and Fidelity. No current balances or private transaction data are supplied in this handoff.
- The user previously discussed YNAB but wants a visual backed by ChatGPT, with flexible rules rather than dependence on YNAB.

## 10. Recommended nonfunctional requirements (proposed)
- Accuracy: reproducible calculations, clear reconciliation, no double-counting, precision and rounding rules.
- Security/privacy: authenticated, least-privilege access; secure storage, encrypted transport, no credentials in source code, explicit consent for external sharing/location.
- Auditability: source identifiers, timestamps, change history, data freshness and correctability.
- Resilience: retries, idempotent imports, stale-data labeling, safe failures and handling of missing inputs.
- Usability and accessibility: responsive dashboard, readable contrast, not color-only indicators, clear financial labels and simple reallocation flow.
- Control: AI can recommend actions; user remains in charge of spending and consequential decisions. Budget allocations are not authorized external transfers.
- Maintainability: keep ingestion separate from budgeting logic and presentation; test phase transitions and financial edge cases.

## 11. Open decisions and next steps
1. Validate the preferred ChatGPT integration end-to-end with authorized test data; check whether the financial connector can return sufficient structured records and whether the custom app can receive them.
2. Determine how the local portal and ChatGPT integration can work together, the data-sync cadence, and whether proactive location-based alerts are actually supportable.
3. Define exact obligation-funding rules across irregular paychecks, overdue obligations, reserve horizons, and zero/negative residual income.
4. Finalize phases, allocation percentages, subcategory rules, exact goal definitions, and account thresholds and timing for phase regression.
5. Decide carryover, overspending, reallocations, goal-reserve restrictions, phase-transition timing, and how much discretion AI has.
6. Define transaction statuses, account matching, transfer and credit-card payment handling, historical corrections, and reconciliation.
7. Define projection assumptions and actual-vs-forecast presentation.
8. Create low-fidelity screen designs from the originals, a detailed system diagram and ERD; validate the dashboard before implementing production integrations.
9. Keep README / AGENTS.md and version control updated. Related project-management discussion identifies the GitHub repository above, a local code base folder, and daily documentation review at 9 a.m. This handoff does not verify or modify those files.

## 12. Original source artifacts
- [IMG_7129.png](https://chatgpt.com/library?file_id=libfile_b90b02fa759081918b7556eb3175ff0f&account_id=personal) — Original handwritten dashboard, chat, navigation, projections and goals/phase mockups. Orientation unchanged.
- [IMG_7131.png](https://chatgpt.com/library?file_id=libfile_c262ed23abc48191a91a5b34093db9e6&account_id=personal) — Original handwritten system/infrastructure diagram.

The owner has supplied WebP versions, referenced above. Image binaries are not yet stored in this repository because transfer failed; Library links may require access. The text consolidates the design conversation and agreed functional requirements; proposed implementation choices and illustrative numbers are labeled rather than treated as final.