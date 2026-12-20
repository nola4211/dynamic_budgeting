# Dynamic Budgeting — Feature Inventory

Status: **unprioritized**. This is the complete candidate inventory drawn from the project handoff, sketches, and available conversation context; it is not a commitment to build every item. Some features were explicitly requested or agreed, while others are supporting proposals marked as such. Review each feature for this design sprint as **Must / Should / Could / Won't**; Won't means not in this sprint, not never. Features may depend on one another. Location alerts, account connectivity and background updates require feasibility and consent checks. The prior FR-01–FR-21 requirements remain in [the product handoff](PRODUCT_AND_DESIGN_CONTEXT.md).

## Financial overview

| ID | Feature | Purpose | Sprint priority |
| --- | --- | --- | --- |
| F01 | Dashboard | See an overview of your budget and financial position. | Unassigned |
| F02 | Money assigned and unassigned | See how much available money has a purpose and how much remains to assign. | Unassigned |
| F03 | Allocation breakdown | See the amounts and percentages assigned to cash, investing, and lifestyle. | Unassigned |
| F04 | Category balances | See how much is allocated, spent, and remaining in each category. | Unassigned |
| F05 | Category status | Recognize positive, zero, and overspent categories at a glance, using labels or icons as well as color. | Unassigned |
| F06 | Active goal summary | See the current phase and its most relevant goal progress from the dashboard. | Unassigned |
| F07 | Navigation | Move between the dashboard, goals, projections, and other chosen views. | Unassigned |

## Income and obligations

| ID | Feature | Purpose | Sprint priority |
| --- | --- | --- | --- |
| F08 | Income records | Record income received from different jobs or other sources. | Unassigned |
| F09 | Variable-income planning | Reflect changing pay rates, hours, employers, and pay timing when estimating income. | Unassigned |
| F10 | Income status | Distinguish actual posted income from pending or projected income. | Unassigned |
| F11 | Obligation setup | Create and edit obligations such as rent, tithing, groceries, and contractual bills. | Unassigned |
| F12 | Recurring obligations | Record an obligation's amount, due date, and recurrence. | Unassigned |
| F13 | Percentage-based obligations | Calculate an obligation as a percentage of an eligible amount, such as tithing on take-home pay. | Unassigned |
| F14 | Obligation funding | Track how much of each obligation is funded and how much remains due. | Unassigned |
| F15 | Obligation-first funding | Reserve money for required obligations before distributing the remainder. | Unassigned |
| F16 | Funding shortfall | Show when available income cannot cover obligations so the user can make a decision; exact handling is undecided. | Unassigned |
| F17 | Avoid duplicate funding | Recognize amounts already reserved so an obligation is not funded twice. | Unassigned |

## Categories and spending

| ID | Feature | Purpose | Sprint priority |
| --- | --- | --- | --- |
| F18 | Category management | Create and adjust budget categories and subcategories, including separate gifts, dates, and personal fun. | Unassigned |
| F19 | Transaction recording | Record income, expenses, and other transactions manually. | Unassigned |
| F20 | Transaction history | View previously recorded or imported transactions. | Unassigned |
| F21 | Transaction categorization | Assign transactions to budget categories. | Unassigned |
| F22 | Transaction correction | Correct a transaction or its category when it is wrong. | Unassigned |
| F23 | Pending and posted transactions | Distinguish pending transactions from completed transactions. | Unassigned |
| F24 | Internal transfer recognition | Identify money moved between the user's own accounts without treating it as new income or spending. | Unassigned |
| F25 | Refund and card payment handling | Represent refunds and credit-card payments without counting the same money twice. | Unassigned |
| F26 | Category balance carryover | Carry unused category funds into the next period. | Unassigned |
| F27 | Category reallocation | Move budgeted money between categories when plans change. | Unassigned |
| F28 | Reallocation impact | Show how a proposed category reallocation changes the affected balances before confirmation. | Unassigned |
| F29 | Overspending visibility | Show when a purchase or recorded expense leaves a category below zero. | Unassigned |

## Dynamic allocations

| ID | Feature | Purpose | Sprint priority |
| --- | --- | --- | --- |
| F30 | Residual income | Calculate available income after funded obligations. | Unassigned |
| F31 | Phase allocation percentages | Set and edit the cash, investing, and lifestyle percentages for a phase. | Unassigned |
| F32 | Percentage-based allocation | Apply the active phase's percentages to residual income. | Unassigned |
| F33 | Paycheck recalculation | Recalculate the allocation when qualifying new income is received. | Unassigned |
| F34 | Subcategory distribution | Distribute an allocation among configured subcategories. | Unassigned |
| F35 | Allocation explanation | Show how obligations and percentages produced the proposed budget amounts. | Unassigned |
| F36 | Percentage and rounding handling | Validate allocation totals and handle cents consistently; decide how any unassigned percentage is treated. | Unassigned |
| F37 | Allocation history | View changes to allocations and budget decisions over time. | Unassigned |

## Goals and phases

| ID | Feature | Purpose | Sprint priority |
| --- | --- | --- | --- |
| F38 | Goal setup | Create and edit financial goals and benchmarks. | Unassigned |
| F39 | Goal progress | Show how much progress has been made toward each goal. | Unassigned |
| F40 | Phase setup | Define phases and the goals associated with each phase. | Unassigned |
| F41 | Active phase view | Show the active phase, its goals, and its allocation percentages. | Unassigned |
| F42 | Goal completion notification | Notify the user when a goal is reached. | Unassigned |
| F43 | Automatic phase advancement | Move to the next phase's goals and allocation rules once all current-phase goals are met. | Unassigned |
| F44 | Phase transition explanation | Show which benchmark was reached and how allocations will change. | Unassigned |
| F45 | Phase history | View previous phase changes. | Unassigned |
| F46 | Phase regression option | Consider whether a phase can move backward if a completed goal becomes unmet; this is an unapproved idea. | Unassigned |
| F47 | One-month buffer goal | Support a goal for building one month of expenses ahead. | Unassigned |
| F48 | Emergency reserve goal | Support a goal based on a configurable number of months of eligible expenses. | Unassigned |

## Accounts and net worth

| ID | Feature | Purpose | Sprint priority |
| --- | --- | --- | --- |
| F49 | Account list and balances | See recorded balances across checking, savings, investments, and other accounts. | Unassigned |
| F50 | Asset liquidity | Distinguish liquid funds available to spend from non-liquid assets. | Unassigned |
| F51 | Liability tracking | Record and view debts, including credit-card balances. | Unassigned |
| F52 | Net worth | Calculate and show assets minus liabilities. | Unassigned |
| F53 | Account versus budget purpose | Show where money is held separately from what it is assigned to, without double-counting. | Unassigned |
| F54 | Data freshness | Show the source and last update time for account and transaction data. | Unassigned |
| F55 | Reconcile account data | Review and correct differences between recorded data and account information. | Unassigned |

## ChatGPT and integrations

| ID | Feature | Purpose | Sprint priority |
| --- | --- | --- | --- |
| F56 | Budget conversation | Ask questions about the budget and financial position in a conversational interface. | Unassigned |
| F57 | Budget explanations | Ask ChatGPT to explain balances, calculations, goals, or phase changes. | Unassigned |
| F58 | Decision guidance | Ask for suggestions about an expense or which categories could cover it. | Unassigned |
| F59 | Context-aware assistance | Provide the assistant with relevant budget settings and goals when authorized. | Unassigned |
| F60 | Account data through ChatGPT | Retrieve available connected financial data through ChatGPT as the preferred central integration, if technically supported. | Unassigned |
| F61 | Import or refresh transactions | Bring available account transactions into the budget system and update them as data becomes available. | Unassigned |
| F62 | Review imported data | Inspect and correct imported transactions or categorizations. | Unassigned |
| F63 | Duplicate-safe synchronization | Avoid creating duplicate transactions during repeated imports or updates. | Unassigned |
| F64 | Approve consequential actions | Ask for user confirmation before consequential changes; budget allocations do not themselves authorize transfers or investment trades. | Unassigned |

## Projections and analysis

| ID | Feature | Purpose | Sprint priority |
| --- | --- | --- | --- |
| F65 | Income forecast | Estimate future income using assumptions about work and pay. | Unassigned |
| F66 | Expense forecast | Estimate future expenses using planned obligations and spending. | Unassigned |
| F67 | Income versus expenses chart | View income and expenses over time. | Unassigned |
| F68 | Net worth projection | View a projected net worth trajectory over time. | Unassigned |
| F69 | Actual versus projected values | Clearly distinguish historical actuals from estimates and display assumptions. | Unassigned |
| F70 | Budget scenario comparison | Explore how an income or spending change may affect the plan; proposed for consideration. | Unassigned |
| F71 | Spending comparisons | Compare spending categories across periods to understand patterns; proposed from prior budgeting discussions. | Unassigned |

## Notifications and proactive guidance

| ID | Feature | Purpose | Sprint priority |
| --- | --- | --- | --- |
| F72 | Goal alerts | Receive an alert when a goal or benchmark is reached. | Unassigned |
| F73 | Overspending alert | Receive a warning when a category is empty or overspent. | Unassigned |
| F74 | Location-based spending warning | If opted in and technically supported, warn near a merchant when a relevant category has no funds. | Unassigned |
| F75 | Reallocation suggestion with alert | Show categories that may cover a proposed expense when a warning is presented. | Unassigned |
| F76 | Notification preferences | Choose whether to enable contextual notifications and location access. | Unassigned |
| F77 | Financial reminders | Receive reminders about obligations or relevant budget reviews; proposed from prior financial-management discussions. | Unassigned |

## Local use and trust

| ID | Feature | Purpose | Sprint priority |
| --- | --- | --- | --- |
| F78 | Run on the laptop | Use a locally hosted application and PostgreSQL database on the user's laptop. | Unassigned |
| F79 | Persist budget data | Keep budget settings, transactions, allocations, and goals between sessions. | Unassigned |
| F80 | Explain data and calculation issues | Show when data is missing, stale, or cannot be reconciled rather than presenting it as certain. | Unassigned |
| F81 | Protect access and sensitive data | Control access to financial information and keep credentials out of the repository. | Unassigned |
| F82 | Restore local data | Provide a way to back up and recover the local budget database; proposed for consideration. | Unassigned |
| F83 | Accessible, clear presentation | Use understandable financial labels and readable status indicators. | Unassigned |
| F84 | Version-controlled project | Use GitHub to track project code and documentation; setup and migration are project capabilities rather than budget features. | Unassigned |

## Scope and open decisions

The first target is a simple local application using Node.js, Express, EJS, Knex and PostgreSQL. The inventory includes longer-term ideas for the owner to consider; it does not change the current design-only phase. Exact shortfall rules, percentage remainders, phase-transition timing, any phase regression, integration approach, and first-sprint priorities remain open. The user's preferred ChatGPT account integration and location alerts are not assumed feasible. Financial moves and investment trades are not implied by a budget allocation.
