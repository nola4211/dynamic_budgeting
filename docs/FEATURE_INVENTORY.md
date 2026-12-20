# Dynamic Budgeting — Feature Inventory

Status: **initial owner priorities recorded; review ongoing**. The owner assigned the priorities below for the current design sprint, with the owner's follow-up decisions incorporated. No Won't items have been selected. Some features were previously proposed rather than requested; the assigned priorities reflect the owner's latest choices. Won't means not in this sprint, not never. Features may depend on one another. Location alerts, account connectivity and background updates require feasibility and consent checks. The prior FR-01–FR-21 requirements remain in [the product handoff](PRODUCT_AND_DESIGN_CONTEXT.md).

## Financial overview

| ID | Feature | Purpose | Sprint priority |
| --- | --- | --- | --- |
| F01 | Dashboard | See an overview of your budget and financial position. | Must |
| F02 | Money assigned and unassigned | See how much available money has a purpose and how much remains to assign. | Must |
| F03 | Allocation breakdown | See the amounts and percentages assigned to cash, investing, and lifestyle. | Must |
| F04 | Category balances | See how much is allocated, spent, and remaining in each category. | Must |
| F05 | Category status | Recognize positive, zero, and overspent categories at a glance, using labels or icons as well as color. | Must |
| F06 | Active goal summary | See the current phase and its most relevant goal progress from the dashboard. | Must |
| F07 | Navigation | Move between the dashboard, goals, projections, and other chosen views. | Must |

## Income and obligations

| ID | Feature | Purpose | Sprint priority |
| --- | --- | --- | --- |
| F08 | Income records | Record income received from different jobs or other sources. | Must |
| F09 | Variable-income planning | Reflect changing pay rates, hours, employers, and pay timing when estimating income. | Must |
| F10 | Income status | Distinguish actual posted income from pending or projected income. | Should |
| F11 | Obligation setup | Create and edit obligations such as rent, tithing, groceries, and contractual bills. | Must |
| F12 | Recurring obligations | Record an obligation's amount, due date, and recurrence. | Must |
| F13 | Percentage-based obligations | Calculate an obligation as a percentage of an eligible amount, such as tithing on take-home pay. | Must |
| F14 | Obligation funding | Track how much of each obligation is funded and how much remains due. | Must |
| F15 | Obligation-first funding | Reserve money for required obligations before distributing the remainder. | Must |
| F16 | Funding shortfall | Show when available income cannot cover obligations so the user can make a decision; exact handling is undecided. | Must |
| F17 | Avoid duplicate funding | Recognize amounts already reserved so an obligation is not funded twice. | Must |

## Categories and spending

| ID | Feature | Purpose | Sprint priority |
| --- | --- | --- | --- |
| F18 | Category management | Create and adjust budget categories and subcategories, including separate gifts, dates, and personal fun. | Must |
| F19 | Transaction recording | Record income, expenses, and other transactions manually. | Must |
| F20 | Transaction history | View previously recorded or imported transactions. | Must |
| F21 | Transaction categorization | Assign transactions to budget categories. | Must |
| F22 | Transaction correction | Correct a transaction or its category when it is wrong. | Must |
| F23 | Pending and posted transactions | Distinguish pending transactions from completed transactions. | Should |
| F24 | Internal transfer recognition | Identify money moved between the user's own accounts without treating it as new income or spending. | Should |
| F25 | Refund and card payment handling | Represent refunds and credit-card payments without counting the same money twice. | Should |
| F26 | Category balance carryover | Carry unused category funds into the next period. | Must |
| F27 | Category reallocation | Move budgeted money between categories when plans change. | Must |
| F28 | Reallocation impact | Show how a proposed category reallocation changes the affected balances before confirmation. | Could |
| F29 | Overspending visibility | Show when a purchase or recorded expense leaves a category below zero. | Must |

## Dynamic allocations

| ID | Feature | Purpose | Sprint priority |
| --- | --- | --- | --- |
| F30 | Residual income | Calculate available income after funded obligations. | Must |
| F31 | Phase allocation percentages | Set and edit the cash, investing, and lifestyle percentages for a phase. | Must |
| F32 | Percentage-based allocation | Apply the active phase's percentages to residual income. | Must |
| F33 | Paycheck recalculation | Recalculate the allocation when qualifying new income is received. | Must |
| F34 | Subcategory distribution | Distribute an allocation among configured subcategories. | Must |
| F35 | Allocation explanation | Show how obligations and percentages produced the proposed budget amounts. | Must |
| F36 | Percentage and rounding handling | Validate allocation totals and handle cents consistently; decide how any unassigned percentage is treated. | Must |
| F37 | Allocation history | View changes to allocations and budget decisions over time. | Must |

## Goals and phases

| ID | Feature | Purpose | Sprint priority |
| --- | --- | --- | --- |
| F38 | Goal setup | Create and edit financial goals and benchmarks. | Must |
| F39 | Goal progress | Show how much progress has been made toward each goal. | Must |
| F40 | Phase setup | Define phases and the goals associated with each phase. | Must |
| F41 | Active phase view | Show the active phase, its goals, and its allocation percentages. | Must |
| F42 | Goal completion notification | Notify the user when a goal is reached. | Could |
| F43 | Automatic phase advancement | Move to the next phase's goals and allocation rules once all current-phase goals are met. | Must |
| F44 | Phase transition explanation | Show which benchmark was reached and how allocations will change. | Should |
| F45 | Phase history | View previous phase changes. | Must |
| F46 | Phase regression option | Move back a phase when balances in user-assigned accounts fall below their required thresholds; ChatGPT should help communicate this. Timing, thresholds, and effects on previous allocations remain to be defined. | Must |
| F47 | One-month buffer goal | Support a goal for building one month of expenses ahead. | Must |
| F48 | Emergency reserve goal | Support a goal based on a configurable number of months of eligible expenses. | Must |

## Accounts and net worth

| ID | Feature | Purpose | Sprint priority |
| --- | --- | --- | --- |
| F49 | Account list and balances | See recorded balances across checking, savings, investments, and other accounts. | Must |
| F50 | Asset liquidity | Distinguish liquid funds available to spend from non-liquid assets. | Should |
| F51 | Liability tracking | Record and view debts, including credit-card balances. | Must |
| F52 | Net worth | Calculate and show assets minus liabilities. | Must |
| F53 | Account versus budget purpose | Show where money is held separately from what it is assigned to, without double-counting. | Must |
| F54 | Data freshness | Show the source and last update time for account and transaction data. | Should |
| F55 | Reconcile account data | Review and correct differences between recorded data and account information. | Must |

## ChatGPT and integrations

| ID | Feature | Purpose | Sprint priority |
| --- | --- | --- | --- |
| F56 | Budget conversation | Ask questions about the budget and financial position in a conversational interface. | Should |
| F57 | Budget explanations | Ask ChatGPT to explain balances, calculations, goals, or phase changes. | Should |
| F58 | Decision guidance | Ask for suggestions about an expense or which categories could cover it. | Should |
| F59 | Context-aware assistance | Provide the assistant with relevant budget settings and goals when authorized. | Should |
| F60 | Account data through ChatGPT | Retrieve available connected financial data through ChatGPT as the preferred central integration, if technically supported. | Must |
| F61 | Import or refresh transactions | Bring available account transactions into the budget system and update them as data becomes available. | Must |
| F62 | Review imported data | Inspect and correct imported transactions or categorizations. | Must |
| F63 | Duplicate-safe synchronization | Avoid creating duplicate transactions during repeated imports or updates. | Must |
| F64 | Approve consequential actions | Ask for user confirmation before consequential changes; budget allocations do not themselves authorize transfers or investment trades. | Must |

## Projections and analysis

| ID | Feature | Purpose | Sprint priority |
| --- | --- | --- | --- |
| F65 | Income forecast | Estimate future income using assumptions about work and pay. | Must |
| F66 | Expense forecast | Estimate future expenses using planned obligations and spending. | Should |
| F67 | Income versus expenses chart | View income and expenses over time. | Should |
| F68 | Net worth projection | View a projected net worth trajectory over time. | Could |
| F69 | Actual versus projected values | Clearly distinguish historical actuals from estimates and display assumptions. | Should |
| F70 | Budget scenario comparison | Explore how an income or spending change may affect the plan; proposed for consideration. | Could |
| F71 | Spending comparisons | Compare spending categories across periods to understand patterns; proposed from prior budgeting discussions. | Should |

## Notifications and proactive guidance

| ID | Feature | Purpose | Sprint priority |
| --- | --- | --- | --- |
| F73 | Overspending alert | Receive a warning when a category is empty or overspent. | Could |
| F74 | Location-based spending warning | If opted in and technically supported, warn near a merchant when a relevant category has no funds. | Could |
| F75 | Reallocation suggestion with alert | Show categories that may cover a proposed expense when a warning is presented. | Could |
| F76 | Notification preferences | Choose whether to enable contextual notifications and location access. | Could |
| F77 | Financial reminders | Receive reminders about obligations or relevant budget reviews; proposed from prior financial-management discussions. | Could |

## Local use and trust

| ID | Feature | Purpose | Sprint priority |
| --- | --- | --- | --- |
| F78 | Run on the laptop | Use a locally hosted application and PostgreSQL database on the user's laptop. | Must |
| F79 | Persist budget data | Keep budget settings, transactions, allocations, and goals between sessions. | Must |
| F80 | Explain data and calculation issues | Show when data is missing, stale, or cannot be reconciled rather than presenting it as certain. | Must |
| F81 | Protect access and sensitive data | Control access to financial information and keep credentials out of the repository. | Must |
| F82 | Restore local data | Provide a way to back up and recover the local budget database; proposed for consideration. | Must |
| F83 | Accessible, clear presentation | Use understandable financial labels and readable status indicators. | Must |
| F84 | Version-controlled project | Use GitHub to track project code and documentation; setup and migration are project capabilities rather than budget features. | Must |

## Scope and open decisions

The first target is a simple local application using Node.js, Express, EJS, Knex and PostgreSQL. The owner has assigned initial design-sprint priorities; this does not change the current design-only phase or imply that functionality is implemented. Exact shortfall rules, percentage remainders, transition timing, account thresholds, treatment of existing allocations, and the integration approach remain open. The user's preferred ChatGPT account integration and location alerts are not assumed feasible. Financial moves and investment trades are not implied by a budget allocation.

## Priority review notes

- **Must:** 59 features; **Should:** 15; **Could:** 9; **Won't:** 0. F72 was removed as a duplicate of F42; IDs are not renumbered.
- The owner chose Must when features overlap with a Must. F29 overlaps F05, and F65's income forecasting overlaps F09's income estimation, so both are Must. F13 percentage-based obligations is also Must.
- F66, F67, F69 and F71 remain Should; the more detailed net worth projection (F68) and scenario comparison (F70) are Could. Must F65 still requires only enough forecasting to support the income estimates in F09; its level of detail remains open.
- F46 phase regression should use user-assigned accounts and their required thresholds; ChatGPT should help communicate it. Threshold definition, timing, and treatment of existing allocations remain open.
- The owner envisions ChatGPT communicating with the local budget database and updating it using available information. The actual authorized connection, data sources, validation, and write mechanism remain unverified. The application retains deterministic calculations and user approval for consequential actions (F64).
- F43 automatic phase advancement is Must, while a dedicated explanation (F44) is Should and goal notification (F42) is Could. Define the minimum clarity and control needed for a safe transition.
