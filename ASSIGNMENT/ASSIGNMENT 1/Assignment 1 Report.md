# Assignment 1 – CO1
## Design, Simulate and Validate an Agile Delivery Strategy for the Omnichannel Order Fulfilment Platform

**SIMATS Engineering – CSA10 Software Engineering**

- **Student Name:** Midhun Sri D
- **Register Number:** 1924260014
- **Department:** B.Tech AIDS
- **Branch:** B.E. / B.Tech

---

## Task 1 – Investigate the Problem and Define Delivery Outcomes

### 1(a) Investigation questions and stakeholder findings
*The following findings are simulated for planning purposes; they are not actual interview responses.*

| Stakeholder | Investigation question | Simulated finding | Priority |
|---|---|---|---|
| Customer | Where do orders fail most often? | Payment retries and unclear order status reduce trust. | High |
| Warehouse picker | Which picking step causes delay? | Paper lists and late stock updates can cause wrong picks. | High |
| Support agent | What is needed to resolve complaints? | One order lookup with payment and delivery history is needed. | High |
| Finance reviewer | Which refunds need approval? | Refunds above ₹5,000 should require approval and an audit trail. | High |
| Development team | Which dependency can delay delivery? | Payment sandbox is available only in Week 4; scanners arrive in Week 5. | High |

### 1(b) Problem statement, goal and scope
**Problem statement:** Customers, store teams and support staff do not have one reliable order journey across online channels and physical stores. Payment retries may create duplicate orders, stock information may be outdated, warehouse picking is delayed, and refunds are difficult to trace.

**Product Goal:** Every online order should be paid only once, reserved against available stock, picked accurately, tracked clearly and refunded through an auditable process.

**First-release scope:** Storefront catalogue, cart and checkout, safe payment retry, inventory reservation, basic warehouse picking dashboard, order tracking, support order lookup and basic returns/refunds.

**Out of scope:** Sales analytics, loyalty programme, multi-currency support and full store-level POS integration.

**Measurable success criteria:**
- Zero duplicate-charge incidents in user acceptance testing.
- Median pick-to-pack time of 30 minutes or less.
- 95% of eligible refunds approved within 48 hours.
- At least 99% order-status accuracy.

### 1(c) Feasibility
- **Technical:** Use a payment mock until the sandbox is available in Week 4. Idempotency keys and local order persistence prevent duplicate orders. Use manual barcode entry until scanners arrive in Week 5.
- **Operational:** Seven engineers can deliver a limited baseline in four two-week sprints. Stakeholder time is only 90 minutes per week, so questions and demo videos should be shared asynchronously.
- **Financial:** The plan uses the existing team and starter workspace. Fewer failed orders, duplicate charges and refund errors can reduce operational cost. The release is feasible if scope is controlled.

## Task 2 – Project Management Approach

### 2(a) Scrum and Kanban comparison

| Area | Scrum | Kanban / Lean |
|---|---|---|
| Work selection | Stories selected during sprint planning. | Work pulled when capacity is available. |
| Prioritisation | Product Owner orders backlog for each sprint. | Continuous priority updates on the board. |
| Coordination | Daily stand-up, planning, review and retrospective. | Short flow meetings and explicit policies. |
| Review | Sprint review at the end of each two-week sprint. | On-demand review when work is completed. |
| Limitation | Ceremonies need stakeholder time. | May lack fixed checkpoints for the eight-week launch. |
| Risk | Sprint commitments may be disrupted by external gates. | Uncontrolled WIP can create delays without strict limits. |

### 2(b) Selected method – Scrumban operating model
Scrumban combines two-week Scrum planning and review with Kanban flow controls. It provides fixed release checkpoints while limiting unfinished work.

| Role | Responsibility |
|---|---|
| Product Owner / Backlog Manager | Sets product goal, orders backlog and accepts completed stories. |
| Scrum Master / Process Lead | Facilitates ceremonies, removes blockers and tracks flow. |
| Developers | Design, build, review and integrate features. |
| QA Engineer | Prepares test cases and verifies acceptance criteria. |
| DevOps Engineer | Maintains test environments, deployment pipeline and release readiness. |

**Cadence:** Four two-week sprints. Hold a short daily team sync. Use a 45-minute stakeholder review every two weeks and share demo videos for asynchronous feedback. Batch stakeholder questions for the available weekly 90-minute slot.

**Escalation:** Developer → Scrum Master → Product Owner → Sponsor. Flag blockers on the same day; escalate if unresolved after 24 hours.

**Lean practices:** WIP limits of 3 in Development, 2 in Code Review and 2 in Integration Test; finish existing work before starting more; resolve dependencies before a story enters a sprint; pair across roles to reduce handoffs.

## Task 3 – Prioritized Product Backlog

### 3(a) Three epics and eight user stories

| Epic / ID | User story | Points | Priority | Dependency | Owner |
|---|---|---:|---|---|---|
| Order & Payment – US1 | As a customer, I want an order saved locally so that it is not lost during payment delays. | 5 | Must | None | Backend |
| Order & Payment – US2 | As a customer, I want safe payment retries so that I am not charged twice. | 5 | Must | US1; sandbox in Sprint 2 | Backend |
| Order & Payment – US3 | As a customer, I want checkout confirmation and order status. | 3 | Must | US1 | Frontend |
| Inventory & Picking – US4 | As a system, I want stock reserved when an order is placed to reduce overselling. | 8 | Must | US1 | Backend / Database |
| Inventory & Picking – US5 | As a picker, I want a pick list sorted by bin location to collect items efficiently. | 5 | Should | US4; scanner in Week 5 | Frontend / QA |
| Inventory & Picking – US6 | As a customer, I want accurate order tracking. | 3 | Should | US4, US5 | Frontend |
| Support & Refund – US7 | As a support agent, I want to search orders by ID to answer customer queries. | 3 | Should | US1 | Frontend |
| Support & Refund – US8 | As a finance reviewer, I want refunds above ₹5,000 to require approval. | 5 | Must | US2, US7 | Backend / Finance liaison |

### 3(b) Given–When–Then acceptance criteria
1. **US1:** Given valid cart details, when the customer confirms the order, then one order record with a unique ID is saved.
2. **US2:** Given a payment request with key K has succeeded, when the same request is retried, then no new charge is created and the original order ID is returned.
3. **US3:** Given an order is saved, when checkout completes, then the customer sees the order ID and current status.
4. **US4:** Given stock is available, when an order is confirmed, then the requested quantity is reserved and available quantity is reduced.
5. **US5:** Given an order is ready for picking, when the picker opens the dashboard, then items are displayed with product and bin details.
6. **US6:** Given an order status changes, when the tracking page is refreshed, then the latest validated status and timestamp are shown.
7. **US7:** Given a valid order ID, when a support agent searches, then the matching order and permitted status details are displayed.
8. **US8:** Given a refund request exceeds ₹5,000, when it is submitted, then finance approval is required and the decision is recorded.

### 3(c) Definition of Ready and Definition of Done
**Definition of Ready (DoR):** The story has clear user value, acceptance criteria, estimate, priority, owner, identified dependencies, available test data and Product Owner approval. Privacy and security impacts are considered before work starts.

**Definition of Done (DoD):** Code is reviewed; unit and integration tests pass; acceptance criteria are verified; inputs are validated; role-based access is checked; card and personal data are not written to logs; the feature is deployed to the test environment; and documentation is updated.

### 3(d) Prioritisation decisions
- **Fast checkout vs. finance audit:** Keep checkout short, but record payment events with order ID, timestamp and outcome for audit.
- **Instant refunds vs. financial control:** Automatically process eligible low-value refunds; require finance approval for refunds above ₹5,000.

## Task 4 – Capacity-Based Release Plan and Workflow

### 4(a) Capacity and four-sprint roadmap
Gross capacity = 7 engineers × 10 working days = **70 person-days per sprint**. After approximately 7 person-days for ceremonies and a 10% leave/support buffer, usable focus capacity is about **56 person-days**. With zero historical velocity, Sprint 1 is planned conservatively at 24 story points; later planning uses measured velocity.

| Sprint | Weeks | Sprint goal | Planned work / outcome |
|---|---|---|---|
| Sprint 1 | 1–2 | Orders can be placed and safely stored using a payment mock. | Order persistence, cart UI, initial inventory reservation, tracking and support lookup baseline. |
| Sprint 2 | 3–4 | Connect real payment and strengthen stock reservation. | Payment sandbox integration, idempotent retries and reservation validation. |
| Sprint 3 | 5–6 | Enable warehouse picking and reliable tracking. | Scanner integration, picking dashboard and tracking improvements; manual entry remains fallback. |
| Sprint 4 | 7–8 | Complete basic refunds and prepare release. | Refund workflow, support console, security checks, regression testing and launch readiness. |

### 4(b) Dependency sequence and external constraints
- **Payment:** Local order persistence → payment mock and safe retry → sandbox available in Week 4 → real payment integration → refund processing.
- **Warehouse:** Inventory reservation → manual picking fallback → scanners arrive in Week 5 → scanner-based picking → order tracking and fulfilment validation.

### 4(c) Workflow, WIP and policies
**Workflow:** To Do → In Development → Code Review → Integration Test → Done.

**WIP limits:** Development 3; Code Review 2; Integration Test 2.

- **Blocked story:** Add blocker reason and owner on the same day; escalate after 24 hours.
- **Urgent production bug:** Use one expedite-lane item at a time and record its impact.
- **Incomplete sprint item:** Return it to the backlog, review remaining work and re-estimate before a future sprint. Do not count partial story points.

## Task 5 – Sprint 1 Simulation and Validation

### 5(a) Prediction and flow indicators
**Prediction:** External dependencies and the single senior reviewer are likely to create waiting time. Inventory may be blocked by DBA approval, while payment retry defects may cause rework.

**Indicators:** Remaining story points per day, cycle time per completed story, blocked days, review waiting time and daily WIP compared with the WIP limit.

### 5(b) Ten-event simulation log

| Event | Day | Recorded state / outcome |
|---|---:|---|
| E1 | 1 | A, B and C move to In Development. |
| E2 | 2 | C is blocked while waiting for DBA approval. |
| E3 | 3 | B moves to Code Review; D moves to In Development. |
| E4 | 4 | C is unblocked; B moves to Integration Test. |
| E5 | 5 | Payment mock reveals duplicate-order retry defect; A returns to In Development. |
| E6 | 6 | B is Done; D moves to Code Review. |
| E7 | 7 | Warehouse feedback requires revised status labels; D returns to In Development. |
| E8 | 8 | A is Done after idempotency-key fix; C waits one day in Code Review. |
| E9 | 9 | D is Done; C moves to Integration Test. |
| E10 | 10 | C is Done; E is not started and moves to Sprint 2. |

### 5(c) Delivery metrics

**Sprint burndown – remaining story points**

| Day | Ideal remaining | Actual remaining |
|---|---:|---:|
| Start | 24 | 24 |
| 1 | 21.6 | 24 |
| 2 | 19.2 | 24 |
| 3 | 16.8 | 24 |
| 4 | 14.4 | 24 |
| 5 | 12.0 | 24 |
| 6 | 9.6 | 19 |
| 7 | 7.2 | 19 |
| 8 | 4.8 | 14 |
| 9 | 2.4 | 11 |
| 10 | 0 | 3 |

Sprint 1 completed 21 of 24 points, so observed velocity is **21 points**.

**Cycle time** (counting start and completion days inclusively): A = 8 days (Day 1–8), B = 6 days (Day 1–6), C = 10 days (Day 1–10), D = 7 days (Day 3–9). Mean cycle time = **7.75 days**.

**Blocked time and WIP:** C had two days of DBA blocking (Days 2–3) and one day waiting for review.

| Day | Blocker / flow note | WIP at end of day |
|---|---|---:|
| 1 | No blocker recorded | 3 |
| 2 | C blocked by DBA approval | 3 |
| 3 | C remains blocked; review queue forms | 4 |
| 4 | C unblocked | 4 |
| 5 | A rework due to duplicate-order defect | 4 |
| 6 | B completed | 3 |
| 7 | D rework after stakeholder feedback | 3 |
| 8 | C waits one day in review | 2 |
| 9 | C in integration test | 1 |
| 10 | All started stories complete; E spills over | 0 |

WIP exceeded the Development limit of 3 on Days 3–5.

### 5(d) Sprint 2 improvement
Add confirmed DBA approval and test-data readiness to the Definition of Ready. Rotate reviewers or use paired reviews to avoid a single-reviewer queue. Enforce the WIP limit and swarm on blocked stories before starting new work.

## Task 6 – Redesign Under Changed Conditions

### 6(a) Impact diagnosis
- Team Alpha loses one of seven engineers, a reduction of about 14%; its indicative capacity falls to around 18 story points per sprint.
- Team Beta needs onboarding and may initially deliver about half its normal capacity; after onboarding, its indicative capacity is around 18 points per sprint.
- Two-team coordination may consume around 10% of capacity. Three regional warehouses add tax, shipping and refund-rule complexity. Payment expertise is a key continuity risk.

### 6(b) Revised objectives and scope
**Team Alpha:** Own order, payment and refund flows; preserve safe payment retries and zero duplicate charges.

**Team Beta:** Own inventory, picking and regional rules; test regional tax calculations to 100% accuracy against approved test cases.

The festival launch date remains fixed.

### 6(c) Scaled strategy – LeSS
Use **Large-Scale Scrum (LeSS)**: one Product Owner, one shared product backlog, joint Sprint Planning Part 1, team-level planning, a shared review and a common Definition of Done. Split work by customer feature area rather than technical layer.

| Team | Feature ownership | Key dependency |
|---|---|---|
| Alpha | Order creation, payment integration, refunds and customer checkout. | Consumes regional tax and shipping API from Beta. |
| Beta | Inventory, warehouse picking, regional tax and shipping rules. | Publishes validated regional rules and inventory APIs for Alpha. |

**Dependency sequence:** Beta defines and tests regional tax/shipping API → Alpha integrates it into checkout and refund calculation → both teams run end-to-end order tests. Shared API contracts are agreed during joint planning.

### 6(d) Five-event comparative simulation

| Event | Simulation event | Expected response |
|---|---|---|
| 1 | Beta's regional tax API contract is delayed. | Agree a stable mock contract and track the dependency. |
| 2 | Alpha's payment lead is unavailable. | Pair another engineer with documentation and run knowledge transfer. |
| 3 | Checkout integration finds a tax rounding mismatch. | Block release acceptance for the affected case and add shared contract tests. |
| 4 | Beta completes scanner workflow but one device is unreliable. | Keep manual-entry fallback and log device-specific defects. |
| 5 | Joint regression testing identifies a refund-rule gap. | Defer non-critical regional edge cases only with sponsor approval; protect core payment safety. |

| Indicator | Sprint 1 baseline | Two-team planning target |
|---|---|---|
| Velocity | 21 story points | Approximately 30–32 combined points after onboarding and coordination; validate empirically. |
| Mean cycle time | 7.75 days | Target ≤ 7 days through smaller stories and shared reviews. |
| Blocked time | C: 2 DBA-blocked days + 1 review-wait day | Target ≤ 1 blocked day per dependency; escalate within 24 hours. |

### 6(e) Strategic defense and trade-offs
The fixed date can be protected only by keeping the baseline release focused on safe ordering, payment, stock reservation, picking, tracking and basic refunds. Defer sales analytics, advanced support automation and non-essential regional enhancements if capacity is insufficient. Use feature flags, payment knowledge transfer, API contracts and early end-to-end testing. Do not remove payment safety or regional tax correctness to meet the date.

## Task 7 – Technical Reflection

### 7(a) Key decision and learning
The most important decision was implementing local order persistence and idempotent payment retries before the real payment sandbox became available. The Sprint 1 simulation completed 21 of 24 points, but the review queue and blocked inventory work showed that estimates alone do not reveal waiting time. Sprint 2 should include dependency checks, reviewer rotation and a strict WIP limit.

### 7(b) Remaining risks and ethical concern
Remaining risks include payment knowledge loss, cross-team API integration, scanner reliability and regional rule differences. Customer-order test data must be synthetic or masked, access must be role-based, and personal/payment details must not appear in logs. Workload should be planned realistically without relying on excessive overtime.

### 7(c) Next steps before live use
Run a pilot with the actual engineering team, measure velocity across at least two sprints, load-test checkout and payment retries, verify regional tax/refund cases, review accessibility and security, and obtain stakeholder sign-off before production release.

---

**End of Assignment 1**
