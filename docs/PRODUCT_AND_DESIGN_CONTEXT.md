# Product and design context

Status: discovery. This is a working record of the product ideas available in the current project conversation and the prior conversation excerpt. It is not a full transcript; the original conversation and drawings need a complete review with the product owner.

## The problem

Fixed-dollar budgets can be hard to maintain when hourly work, hours, pay rates, and take-home income vary. An overly tight plan can also break when a surprise cost, mistake, or opportunity occurs. The product should help someone adjust realistically and stay engaged.

## Product owner's direction

- Build a dynamic budget whose categories can be percentages, not just fixed dollar amounts.
- First account for obligations: the user identified tithing and time-bound contractual payments. Apply allocation percentages to the money that remains. The exact treatment of other necessities remains to be decided.
- Define milestones that change the allocation percentages. An example is reaching a reserve covering six months of eligible expenses.
- Build an interactive visual portal supported by ChatGPT, with a conversational way to understand the budget and make decisions.
- The intended experience is for ChatGPT to connect accounts and the system, ideally leaving the portal with a single connection. This is a product preference; feasibility, permissions, and the actual integration architecture remain unverified.
- Example future interaction: when a user approaches a restaurant with no eating-out funds left, the app could notify them and show which funded category could cover the expense. This requires opt-in location and notification capabilities and further feasibility and privacy design.
- Treat gifts separately from dates and personal fun when the user chooses; keep such categories configurable.

## Allocation examples from discovery

The original design discussion gave examples of 45% cash flow, 35% investing, and 20% lifestyle, changing after a six-month cash milestone to 30% cash flow, 45% investing, and 25% lifestyle. These illustrate phases, not approved defaults.

Earlier personal planning included other phase percentages with an unassigned 5%; do not silently allocate or discard that remainder. Confirm the intended rule with the user. Avoid embedding individual financial details in application code or sample data.

## User journey ideas

1. See actual available income and obligations.
2. Understand the amount remaining and how the active phase distributes it.
3. Review category balances, reserve progress, investment allocation, and spending.
4. Consider a purchase or unexpected expense and inspect the tradeoff.
5. Choose a change and see the resulting plan.
6. Reach a milestone and understand how the next allocation changes.

These are initial product flows for discussion, not approved screens or implemented functionality. Handling shortfalls and timing is still undecided.

## Design sources and coverage

The owner supplied hand-drawn screen concepts and a system diagram in the Budget Dashboard Design conversation. Two available source files are [IMG_7129.png](https://chatgpt.com/library?file_id=libfile_b90b02fa759081918b7556eb3175ff0f&account_id=personal) and [IMG_7131.png](https://chatgpt.com/library?file_id=libfile_c262ed23abc48191a91a5b34093db9e6&account_id=personal). The owner authorized publication. These are Library links, may require access, and the images are not yet stored in this repository: file transfer failed because workspace DNS was unavailable. Confirm the sketches' content and whether further assets exist. Do not claim these references represent all designs.

The README contains a conceptual budgeting flow and an initial architecture diagram. They are discussion aids and need the owner's review against the original sketches. No deployment infrastructure, API design, data source, persistent storage, or product screen has been finalized.

## Delivery sequence

1. Gather the source designs, clarify the problem and requirements, and refine the system and infrastructure diagrams.
2. Create and review low-fidelity mockups using the supplied material.
3. Create an AI-assisted visual mockup that is nonfunctional and non-stateful, using fictional data.
4. Agree on small vertical slices, and build and test each end-to-end.

## Open decisions

- Which exact screens, sketches, and flows should be represented?
- How are income, committed obligations, and the spendable allocation base defined, particularly for insufficient funds?
- How are reserve milestones measured, how is a percentage remainder handled, and when does a phase change apply?
- Where is the authoritative data stored, and how are stale or conflicting sources resolved?
- What account integrations and assistant APIs actually exist and satisfy the preferred experience?
- What permissions, data protection, consent, and audit trail are needed?
- What platform will host the app, and can it reliably support location-aware notifications?
- What should be the first validated vertical slice?
