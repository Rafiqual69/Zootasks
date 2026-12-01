# ZooTasks Owner Panel & Earnings-First Marketplace Blueprint

**Status:** research/design proposal; not production implementation  
**Research date:** 2026-11-28  
**Scope:** public homepage, worker dashboard, task detail/claim/submit flow, owner operations panel, unit economics and security gates.

## 1. Product goal

Build a trustworthy task marketplace where workers can make an informed choice before spending time, task owners get reliable completion quality, and ZooTasks earns sustainably without relying on hidden fees or misleading earnings claims.

Success is not “highest commission.” It is repeat funded demand, quality-adjusted task completion, low fraud/dispute costs, transparent worker net earnings, and positive contribution margin after payment, support, fraud, tax and operating costs.

## 2. Benchmark set: 23 active platforms and standards

The active evidence set contains the 15 requested marketplace platforms, five engineering platforms (Linear, Supabase, Vercel, Cloudflare and GitHub), and three AI governance/security references (NIST AI RMF, OWASP Agent Control Standard and OWASP AISVS). The dated source register below records the checked date, source freshness, observed evidence and a separate ZooTasks hypothesis.

Discontinued services are excluded from the active benchmark set and described only in a separate wind-down lesson. No fee, payout threshold or policy from another country is assumed to apply in Bangladesh.

### Benchmark synthesis

- **Pricing:** disclose the payer, fee base, every known deduction and expected worker net before commitment. A competitor's fee model is evidence of its own policy, not evidence that the same model fits ZooTasks.
- **Trust:** verify funding and capacity from authoritative records before presenting a task as funded or available.
- **Earnings:** separate pending, approved, withdrawable and paid amounts; compare estimated duration with measured completion time.
- **Owner controls:** use role-scoped audit access, strong authentication, least privilege and exact-head release gates.
- **Evidence discipline:** source observations are facts about the cited page on the checked date; ZooTasks design implications remain hypotheses until measured.

## 3. Proposed website information architecture

### Public homepage
1. Clear value proposition: “Find verified tasks. See the reward before you start.”
2. Search/filter by category, expected duration, skill, eligibility and reward.
3. Real task cards only when backed by live, policy-approved data; otherwise label as illustrative examples.
4. Trust strip: how approval works, dispute process, payout methods supported in the user's country, and privacy controls.
5. Transparent fee example showing gross reward → platform/provider fees → estimated net reward.
6. FAQ and plain-language rules; no guaranteed-income, “risk-free profit” or fake scarcity claims.

### Worker dashboard (mobile-first)
- **Available tasks:** match score, required skills, estimated minutes, gross reward, estimated net reward, slots remaining only when current and authoritative.
- **My work:** claimed → submitted → under review → approved/rejected with reason → paid.
- **Earnings:** pending, approved, withdrawable and lifetime totals shown separately; every number links to a transaction statement.
- **Task fit:** personal history used minimally and transparently; explain why a task is recommended.
- **Safety & privacy:** active sessions, passkeys, data download/deletion request route, report task/user, dispute status.
- **Low bandwidth:** lightweight pages, no auto-playing media, resilient draft submission and explicit retry state.

### Owner panel
- **Overview:** funded task value, gross platform fee revenue, refunds/reversals, payment-processing cost, support/fraud cost, operating cost, contribution margin and cash timing—each with date range and definition.
- **Task operations:** draft/moderation queue, budget reserve, approval SLA, completion quality, rejection reasons, dispute rate, expired/cancelled capacity.
- **Worker fairness:** median net reward/hour by task category, approval time, rejection/appeal reversal rates, repeat-worker retention and payout delay. Suppress small cohorts to avoid exposing individuals.
- **Risk & abuse:** velocity anomalies, duplicate submissions, suspicious task owners, budget exhaustion and payout risk; show aggregate indicators and authorized case IDs, not raw private logs.
- **Finance controls:** immutable ledger view, reconciliation differences, fee-policy version, refund/reversal queue and payout states. Never edit balances directly.
- **Governance:** owner device/session security, role grants, pending dual-control actions, audit log, policy versions, backups/restore status and incident checklist.
- **AI board:** research sources, hypotheses vs evidence, confidence, impact/effort, privacy/security risk, owner decision, experiment owner and rollback trigger. AI must not self-approve its own recommendations.

## 4. Unit economics and the 15% pool proposal

Keep the previously discussed 15% platform-fee pool as a **hypothesis to validate**, not a guaranteed net-profit model:
- 10% allocation to Owner account;
- 5% allocation to development/AI/operating costs.

Before implementation, define the denominator precisely (for example, eligible completed and non-refunded task value), rounding, taxes, refunds, chargebacks, provider fees and when revenue is recognized. Determine whether the split is legally and operationally appropriate in Bangladesh. Never deduct an undisclosed fee from a worker's promised reward.

Suggested calculation per settled task:

- Gross task value funded by buyer
- minus worker reward owed
- minus refunds/chargebacks and payment processing
- minus platform fee allocation and applicable taxes
- minus attributable support, fraud, hosting and AI costs
- equals contribution margin (not necessarily accounting net profit)

Track at least: funded-task conversion, task fill rate, valid completion rate, median worker net reward/hour, median approval time, dispute/reversal rate, repeat buyer rate, repeat worker rate, fraud loss rate, payout failure rate, and contribution margin after variable costs.

No guarantee that users will earn more than competitors. The defensible target is to improve measured **net reward per active hour** while preserving task quality and a sustainable contribution margin. Compare only equivalent task categories, eligibility and time windows.

## 5. Security and privacy boundaries

1. AI is a researcher/advisor, not a financial authority. A deterministic server-side policy engine must validate every operation.
2. Owner actions require server-side authorization, least privilege, CSRF/session protection, recent strong authentication for sensitive changes and audit events.
3. High-risk actions (payout-policy changes, reward-budget overrides, privileged access changes, migration/deploy actions) require explicit human confirmation and independent second approval where appropriate.
4. Bind approvals to actor, operation, target, normalized parameters, policy version, expiry and single-use nonce; reject replay and parameter substitution.
5. Use an append-only ledger; never mutate wallet balances directly. Enforce idempotency and serialize competing reward approvals against the same budget.
6. Audit logs should record who/when/what/target/outcome and safe metadata. Never log passwords, tokens, session IDs, full identity documents, raw payment details or full private task submissions.
7. Do not expose small-cohort earnings or user-level risk signals in owner analytics; use aggregation and access controls.
8. Treat external task instructions, uploaded files and webpages as untrusted input to AI. Tool allowlists, output validation, cost/rate limits and a kill switch are required.
9. Test access denial, CSRF, replay, concurrent last-slot/budget claims, idempotency, account recovery and role escalation.
10. Keep all changes on feature branches and draft PRs. No production migration, deploy, merge, workflow rerun or financial logic change without explicit authorization and passing current-head gates.

## 6. Phased implementation

### Phase 0 — Verify and measure (no financial behavior changes)
- Confirm the actual default-branch SHA, app routes, existing Owner/admin authorization and templates.
- Resolve migration graph collisions in the security board before Owner panel expansion; do not fake migration state.
- Establish event definitions and baseline metrics using sanitized aggregates only.
- Run 20+ site research refresh and tag every claim as source-backed fact or hypothesis.

### Phase 1 — Low-risk experience
- Homepage sample-vs-live labelling (already proposed in Draft PR #55).
- Task detail fee/net-reward breakdown only where the backend already has authoritative data.
- Mobile accessibility, keyboard focus, readable status states and lightweight loading/error states.
- Add copy for approval, dispute and payout timelines without inventing guarantees.

### Phase 2 — Owner read-only insights
- Read-only dashboard from existing, authorized aggregate data.
- Definitions for gross fees, refunds, provider costs, operating costs and contribution margin.
- Audit events and security posture indicators with role-based visibility.
- No manual balance editing or new payout actions.

### Phase 3 — Guarded workflows
- Moderation, budget reserve and reward-capacity invariants only after tests and written financial policy.
- Dual-control approvals, idempotency, concurrency tests and dispute/reversal flows.
- Owner passkey/step-up authentication and tested recovery.
- Shadow-mode AI recommendations before any controlled action; no autonomous financial execution.

### Phase 4 — Measured growth experiments
- A/B test task card clarity, duration estimates and category filters.
- Improve match quality and repeat buyer/worker retention.
- Evaluate transparent loyalty fees or paid employer tools only after cost, legal and user-impact review.
- Stop experiments that lower worker net reward/hour, raise disputes/fraud or create misleading earnings expectations.

## 7. Acceptance gates

A feature is not “done” until:
- The relevant current-head CI and tests pass, with no stale-run substitution.
- Permission-denial and privacy tests prove unauthorized roles cannot access data/actions.
- Financial tests cover rounding, refunds, replays, idempotency, concurrent last-slot and cumulative budget boundaries where relevant.
- Accessibility and responsive checks pass for mobile.
- Public text does not imply live availability or guaranteed income without evidence.
- An independent review is complete for high-risk changes.
- The Draft PR states exact SHA, tests actually run, remaining gaps and rollback plan.

## 8. Bangladesh and international compliance review

Before monetization or payout changes, obtain a qualified review of Bangladesh requirements applicable to the actual operating model, including tax/VAT, payment service/provider arrangements, consumer-facing fee disclosures, privacy/data protection, advertising and worker/contractor terms. Also map relevant international privacy/security/accessibility standards to actual user geographies and contracts. This blueprint is not legal advice and does not establish compliance by itself.

## 9. Research limitations

This is a source-backed first-pass product blueprint, not a full UX teardown, penetration test, legal opinion, financial forecast or proof of market superiority. Competitor terms may change and some services may be region-restricted. Validate proposed metrics against sanitized production aggregates only after access controls and data minimization are reviewed.


## 10. Security-board refresh — 2026-10-18

This snapshot was gathered through read-only repository metadata, source-file inspection, workflow-run summaries, and official public sources. No workflow was dispatched or rerun. No secrets, environment values, raw CI logs, private artifacts, production database, customer records, or financial records were accessed.

### Exact-head release evidence

| Ref | Exact head SHA | Evidence observed | Decision |
|---|---|---|---|
| Default branch `main` | `aa548d148d36df0c8ed2af3d58d8e1f0d8e38512` | Combined-status query returned no status records; the PR-run query returned no PR-triggered runs for this SHA. | Exact-head release approval is not established by these results. Absence from these endpoints does not prove no other workflow exists. |
| PR #41, integrated security candidate | `841b65cbb6ef51b563537d49f809e58830e70104` | Security Review #843 failed; Security Gate #1120 failed; PostgreSQL Financial Verification #271 passed, all with this exact head SHA. [Review #843](https://github.com/Rafiqual69/Zootasks/actions/runs/39055731615), [Gate #1120](https://github.com/Rafiqual69/Zootasks/actions/runs/39055731591), [PostgreSQL #271](https://github.com/Rafiqual69/Zootasks/actions/runs/39055731605). | Blocked. Do not merge or deploy. |
| PR #52, schema-drift audit | `b14aece21769fc7c3782e9326b3a0fc5213730b4` | Security Review #854, PostgreSQL Financial Verification #275, and Security Gate #1139 passed on this head. [Review #854](https://github.com/Rafiqual69/Zootasks/actions/runs/39065416663), [PostgreSQL #275](https://github.com/Rafiqual69/Zootasks/actions/runs/39065416559), [Gate #1139](https://github.com/Rafiqual69/Zootasks/actions/runs/39065416499). | Useful branch-local evidence only. PR #52 targets `fix/restore-task-claim-migration-20261009`, not `main`. |
| PR #53, promotion transition regression | `4d5b5e58495263064c71dea40911bc4b8403732c` | Security Review #862 passed on this exact SHA but was a push-triggered run; Promotion PostgreSQL Regression #7 passed on this exact SHA and was PR-triggered. [Review #862](https://github.com/Rafiqual69/Zootasks/actions/runs/39146130309), [Regression #7](https://github.com/Rafiqual69/Zootasks/actions/runs/39146133710). | The dedicated tests passed, but the exact-head Security Gate and full PostgreSQL Financial Verification were not returned for this SHA. PR #53 targets the integrated security branch, not `main`. Keep Draft. |
| PR #55, sample-task wording | `a33432cb40ced36ad152a7a31e917c80953b70ce` | Security Gate #1140, Security Review #863, and PostgreSQL Financial Verification #276 failed on this exact head. | Keep Draft; do not claim the UX change is approved or shipped. |
| PR #56, this blueprint | `c16ab1f184d1345e105512939afe97af33357be2` | Security Review #864, Security Gate #1141, and PostgreSQL Financial Verification #277 failed on this exact head. [Review #864](https://github.com/Rafiqual69/Zootasks/actions/runs/39147903776), [Gate #1141](https://github.com/Rafiqual69/Zootasks/actions/runs/39147903791), [PostgreSQL #277](https://github.com/Rafiqual69/Zootasks/actions/runs/39147903759). | Keep Draft. These results are not approval for a later commit; check the new head after any documentation update. |

Workflow conclusions above come from run metadata and final conclusions only; raw logs and artifacts were not opened. A successful run on a different SHA or base branch is not a substitute for the release candidate's required checks. Independent human review remains required.

### Repository facts affecting product design

- On the inspected `main` SHA, `Promotion` has `completed_workers` but no `reserved_workers` field. The public promotion page derives remaining slots and progress from `completed_workers`. Issue #43 separately records that the claim path increments that counter at claim time. Until the reservation/completion workflow is reconciled and integrated, do not present that progress figure as a verified count of approved completions.
- The integrated security branch used by PR #53 contains `reserved_workers` and database checks for nonnegative reward/budget and worker-count relationships. That is branch-local evidence, not proof the default branch has those protections.
- PR #52's `audit_schema_drift` command compares migration records with source migration files and checks model tables/columns. It does not compare every index, check constraint, foreign-key behavior, or legacy-row meaning. Treat it as a narrow read-only diagnostic, not a complete migration sign-off.
- Issue #48's acceptance criteria require a real enrollment/confirmation ceremony, one-primary-device invariant, revocation/recovery, session and CSRF protection, replay tests, and exact-head CI. An issue description or a WebAuthn service module alone is not proof that an Owner device is enrolled or active.
- Issue #46 remains a release gate: AI may propose actions, but authorization must happen in the execution layer. High-impact financial, credential, migration, and deployment actions remain subject to human dual control and fail-closed policy enforcement.

### Refreshed source register

**Checked on 2026-10-18.** “Source evidence” below means the official page states the listed feature or policy. The ZooTasks change is a **hypothesis** until implemented, tested, and measured. Fees, availability, terms, and regional restrictions change; do not copy competitor prices or assume availability in Bangladesh.

| # | Official source | Source evidence observed | ZooTasks implication — hypothesis |
|---:|---|---|---|
| 1 | [Upwork service fee](https://support.upwork.com/hc/en-us/articles/211062538-Learn-about-the-Freelancer-Service-Fee) | Fee can vary by contract; the exact fee is shown before commitment and net-pay examples are provided. | Show fee, rounding, refund treatment, and estimated net reward before a worker starts; persist the fee-policy version. |
| 2 | [Fiverr order flow and fees](https://help.fiverr.com/hc/en-us/articles/360010558038-How-Fiverr-Works) | Buyer service fee is shown at checkout, including an additional fee for smaller orders. | Show the full buyer total and worker reward separately before confirmation. Do not copy Fiverr's rates. |
| 3 | [Freelancer.com fees](https://www.freelancer.com/feesandcharges) | Fees vary by transaction type and optional services; milestone payment handling is documented. | Make mandatory and optional fees distinguishable and show funding/hold/refund status. |
| 4 | [PeoplePerHour commission](https://support.peopleperhour.com/hc/en-us/articles/205218337-Freelancer-commission-fees) | Commission tiers depend on lifetime billing with a buyer; payment statements show effective fees. | Test repeat-buyer retention before considering any loyalty tier; disclose how the tier is calculated. |
| 5 | [Toptal talent FAQ](https://www.toptal.com/freelance-jobs/faq) | Its FAQ describes talent-set rates and automated payment handling. | Avoid silent reward changes and give workers a clear approval-to-payment timeline. |
| 6 | [Workana commission](https://help.workana.com/hc/en-us/articles/360041235874-How-is-the-commission-calculated-at-Workana) | Official help describes a tiered commission tied to client relationship spend; the page was updated in September 2026. | Consider loyalty pricing only after unit-economics, legal, and user-impact review. |
| 7 | [Contra crypto payout fee](https://help.contra.com/en/articles/13119448-crypto-payout-fee) | A payout-specific fee is shown in the withdrawal summary before confirmation; the page distinguishes it from project earnings. | Separate earned reward from optional payout-method fees and show the exact deduction before withdrawal. |
| 8 | [Guru freelancer pricing](https://www.guru.com/pricing-freelancer/) | Membership tiers change bid limits and job fees. | If paid tiers are considered, state limits and costs plainly; do not require workers to pay to unlock basic access to funded work. |
| 9 | [Airtasker service fee](https://support.airtasker.com/hc/en-us/articles/200294499-What-is-the-service-fee) | Fee breakdown appears when offering and is available in payment history; local fee/tax rules can differ. | Store a transaction-level fee receipt and localize supported payout/fee rules by jurisdiction. |
| 10 | [Taskrabbit pricing transparency](https://support.taskrabbit.com/hc/en-us/articles/46260394090651-Pricing-Transparency-Policy) | Policy requires recurring costs to be reflected in the rate and explains pricing expectations. | Put prerequisites, time estimate, proof requirements, and unavoidable user costs in task details. |
| 11 | [Clickworker worker guide](https://www.clickworker.com/CLICKWORKER/) | The official page describes microtasks, qualification, weekly payments, and multiple task types. | Use transparent skill/eligibility filters and show actual payment availability by country and provider. |
| 12 | [Prolific participant flow](https://www.prolific.com/participants-how-it-works) | Participants can see pay, duration, and study details before taking part; eligibility and identity verification are part of the flow. | Display reward, estimated minutes, eligibility, and expected approval process before task claim. |
| 13 | [Toloka user agreement](https://toloka.ai/tolokers/user-agreement-january-2025) | The published agreement describes payment after task acceptance and allows rejection/resubmission under its terms; the cited version is dated January 2025. | Verify the latest terms before borrowing a pattern; define ZooTasks' review window, rejection reason, and appeal policy in its own terms. |
| 14 | [UserTesting payment FAQ](https://support.usertesting.com/hc/en-us/articles/4405116832019-FAQ-Payments) | The official FAQ says payment amounts appear on the dashboard and payments usually arrive about 14 days after a test. | Show the amount and status per task, expected payout timing, payment history, and failure resolution. Confirm regional payout availability. |
| 15 | [Microworkers FAQ](https://www.microworkers.com/faq.php) | The FAQ describes balance/withdrawal history, minimum withdrawal, KYC, and campaign fees. | Separate pending, approved, and withdrawable balances; explain KYC and thresholds before workers invest time. |
| 16 | [Remotasks worker site](https://stable.remotasks.com/en) | The official site advertises training, task unlocking, and weekly payments through listed providers. | A skill ladder may help, but verify current service/country availability and actual realized net earnings before using this as a benchmark. |
| 17 | [Linear audit log](https://linear.app/docs/audit-log) | Workspace audit events are owner-restricted and retained for a stated period. | Use role-gated, searchable audit events with a documented retention policy and data minimization. |
| 18 | [Supabase access control](https://supabase.com/docs/guides/platform/access-control) | Owner, administrator, developer, read-only, and no-access roles have different scopes. | Separate Owner, finance approver, support, analyst, and read-only permissions; grant only necessary scope. |
| 19 | [Supabase platform audit logs](https://supabase.com/docs/guides/security/platform-audit-logs) | Logs identify timestamp, actor, action, target, and metadata; availability and retention vary by plan. | Record actor/action/target/outcome and safe metadata; do not place secrets or full private payloads in audit entries. |
| 20 | [Vercel audit logs](https://vercel.com/docs/audit-log) | Owner-role access, exports, short-lived export links, and SIEM streaming are documented. | Require authorized export, short-lived links, export-event auditing, and minimal export scope. |
| 21 | [Cloudflare Audit Logs v2](https://developers.cloudflare.com/fundamentals/account/account-security/audit-logs/) | The docs describe standardized action logs, filtering, retention, and view-action coverage updated in October 2026. | Track sensitive reads as well as writes where supported; apply filters and retention limits to avoid over-collection. |
| 22 | [GitHub organization audit log](https://docs.github.com/en/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/reviewing-the-audit-log-for-your-organization) | Organization audit entries record who, what, and when; owner access and time-window limits are documented. | Audit policy, role grants, release decisions, and export activity without exposing raw secrets or customer data. |
| 23 | [Stripe Connect pricing](https://stripe.com/en-de/connect/pricing) | Connect pricing distinguishes platform/account and payout costs; the cited page is regional. | Include actual processor/payout costs in contribution margin and verify a payment provider's Bangladesh eligibility before selecting it. |
| 24 | [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) | NIST provides a voluntary lifecycle framework for identifying, measuring, and managing AI risks; the framework is under revision. | Maintain a risk register, accountable owner, test evidence, residual risk, and rollback condition for each AI capability. |
| 25 | [OWASP Agent Control Standard](https://genai.owasp.org/resource/agent-control-standard-acs/) | OWASP describes ACS as guidance for runtime-enforced, inspectable control of agent authority. | Enforce tool and resource permissions in a deterministic executor outside model context; bind approvals to exact actions. |
| 26 | [OWASP AISVS 1.0](https://owasp.github.io/www-project-artificial-intelligence-security-verification-standard-aisvs-docs/) | AISVS 1.0 provides testable AI security requirements across lifecycle, orchestration, and monitoring. | Map applicable requirements to acceptance tests and CI; record the standard version used. |
| 27 | [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) | The 2026 list describes risks specific to agents that plan and act across workflows. | Add adversarial tests for tool abuse, prompt injection, memory poisoning, privilege escalation, cascading actions, and denial-of-wallet. |
| 28 | [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/) | WCAG 2.2 is a W3C Recommendation covering accessibility needs including vision, movement, cognition, and input interaction. | Target WCAG 2.2 AA for the public site and dashboards; combine automated checks with keyboard and mobile testing. |
| 29 | [Bangladesh Bank MFS Regulations 2022](https://www.bb.org.bd/aboutus/regulationguideline/psd/mfs_regulations_2022.pdf) | The official regulation defines a Bangladesh MFS framework and refers to AML/CFT and payment-system rules. | Obtain qualified advice on the exact payout flow/provider; do not assume an MFS product authorizes cross-border transfers. |
| 30 | [National Board of Revenue VAT Acts](https://nbr.gov.bd/regulations/acts/vat-acts/eng/contents/eng) | NBR publishes the relevant VAT acts and rules. | Model tax separately from platform fee and obtain a Bangladesh tax review before adopting the 15% allocation. |
| 31 | [Bangladesh law portal — Cyber Security Ordinance page](https://bdlaws.minlaw.gov.bd/act-print-1538.html) | The official page says the 2025 ordinance was repealed by the Cyber Security Act 2026. | Do not rely on a repealed ordinance as current law; legal counsel must verify the current consolidated law and commencement provisions before release. |

### Ranked product/security work

| Rank | Work item | Measurable acceptance criteria |
|---:|---|---|
| P0 | Release gate integrity | 100% of required checks are successful on the exact release-candidate SHA, with independent human review recorded. Any missing, stale, or failed gate blocks release. |
| P0 | Budget and capacity invariant | Tests cover under-budget, exact-budget, over-budget, replay, legacy-ledger reconciliation, rejection release, and concurrent last-slot claims. Zero over-budget approvals and zero capacity oversubscription in the tested paths. |
| P0 | Migration reconciliation | Migration graph is reviewed before merge; a fresh database and a disposable legacy-schema copy both migrate and pass regression tests. Audit index/constraint/foreign-key/data semantics separately from column drift. |
| P1 | Owner primary-device security | Enrollment requires explicit Owner confirmation; a database/transaction invariant permits one active primary credential; revoke, recovery, session invalidation, CSRF, replay, concurrent enrollment, and protected-action bypass tests pass. |
| P1 | AI authority and privacy | Every tool call is authorized by the execution layer; exact-action approvals are single-use and parameter-bound; unauthorized writes are denied; adversarial tests cover prompt injection, memory poisoning, tool chaining, and cost exhaustion. Audit tests assert that secrets/PII/payloads are not logged. |
| P1 | Task reward and capacity clarity | Every published task with a reward shows the authoritative reward and prerequisites; only verified data is shown as live. Do not label claimed/reserved slots as completed work. |
| P2 | Worker net earnings and time-to-earn | Measure median and 25th-percentile net reward per active hour by task category, plus approval delay and payout failure. Compare equivalent tasks and periods; suppress small cohorts. |
| P2 | Owner read-only finance dashboard | Every metric has a definition and reconciliation source. Show gross fees, refunds/reversals, provider costs, taxes, support/fraud costs, operating costs, and contribution margin separately. No direct balance editing. |
| P2 | Low-bandwidth accessible task flow | WCAG 2.2 AA review, keyboard-only test, responsive/mobile check, and slow-network retry/error tests pass; track task detail-to-start conversion and failed submissions. |

### Phased implementation plan

1. **Release integrity first:** resolve current exact-head failures through reviewed changes, then confirm all required checks on the final candidate SHA and obtain independent review. Do not merge or deploy while a gate is failed or missing.
2. **Financial and migration controls:** finalize the written budget meaning and reservation/completion state machine. Add exact-boundary and concurrency tests; review the migration graph and legacy data on disposable databases only.
3. **Owner authentication and governance:** implement the real passkey enrollment/confirmation lifecycle, single-primary-device enforcement, session controls, revocation/recovery, role separation, and safe audit events.
4. **AI control plane:** enforce allowlisted tools and scoped identities at runtime; bind approvals to action/target/normalized parameters/policy version/expiry; test replay, prompt injection, cross-tool escalation, data exfiltration, and cost limits.
5. **Read-only product analytics:** add worker earnings/time-to-earn and Owner unit-economics metrics only from authorized aggregates with documented definitions and privacy thresholds.
6. **Measured UX experiments:** test task card clarity, filters, fee/net reward display, and low-bandwidth flow. Roll back any experiment that worsens dispute/fraud rates or lowers worker net reward per active hour.

### Bangladesh legal and data-protection caveat

The official sources reviewed confirm that Bangladesh has a current Cyber Security Act 2026 reference and Bangladesh Bank MFS rules, and NBR publishes VAT legislation. The current consolidated personal-data-protection text and commencement/transitional details were not independently verified from a stable official text in this run. Do not treat this research note as a legal opinion. Before production, have qualified Bangladesh counsel verify the current personal-data protection law, cyber-security law, payment-provider authorization, AML/CFT, tax/VAT, consumer disclosures, cross-border processing/transfers, data-subject rights, breach response, and worker terms against the actual business model.

This is a research and design update only. It does not claim that ZooTasks is compliant, secure, profitable, or ready for release.


## Research board refresh — 2026-10-19

### Repository state and release evidence

The default branch was rechecked at `aa548d148d36df0c8ed2af3d58d8e1f0d8e38512` (commit message: “Security: align task claim migration state”). The checks below were retrieved from GitHub for the listed exact PR head SHA. No workflow was manually dispatched or rerun. Raw logs and artifacts were not opened.

| PR | Exact head SHA | Current evidence | Board decision |
|---|---|---|---|
| #41 integrated security | `841b65cbb6ef51b563537d49f809e58830e70104` | Security Review #843 failed at Dependency audit; Security Gate #1120 failed at Dependency vulnerability audit; PostgreSQL Financial Verification #271 passed. | Blocked. |
| #52 schema-drift audit | `b14aece21769fc7c3782e9326b3a0fc5213730b4` | Security Review #854, Security Gate #1139, and PostgreSQL Financial Verification #275 passed. Base is `fix/restore-task-claim-migration-20261009`, not `main`. | Branch-local evidence only; Draft. |
| #53 promotion replay regression | `4d5b5e58495263064c71dea40911bc4b8403732c` | Security Review run #862 and dedicated Promotion PostgreSQL Regression #7 report success for this head. The current PR-triggered run query did not return the full Security Gate or full PostgreSQL Financial Verification on this head. | Draft; do not treat missing full gates as passed. |
| #55 homepage sample labels | `a33432cb40ced36ad152a7a31e917c80953b70ce` | Security Gate #1140 and PostgreSQL Financial Verification #276 failed at migration-drift check; Security Review #863 failed at full regression. | Draft; UX-only scope does not waive release gates. |
| #56 research blueprint | `78aeb3fd2abd4a3ba0a039f36332c9017811c78a` | Security Gate #1143 and PostgreSQL Financial Verification #279 failed at migration-drift check; Security Review #866 failed at full regression. | Draft; documentation only, no release approval. |
| #57 read-only Owner dashboard | `3a5c3f0cc0425fb06666ab075fef69da1f6ee96e` | Security Gate #1142 and PostgreSQL Financial Verification #278 failed at migration-drift check; Security Review #865 failed at full regression. | Draft; render/accessibility checks also remain unrun. |
| #58 claim-history migration lineage | `9e59254ab974adf3cac51767af622803f0bf7962` | PostgreSQL Financial Verification #280 passed. Security Gate #1144 and Security Review #867 failed at dependency-vulnerability audit. | Draft; migration success does not clear security gates. |

No independent review submissions were returned for PRs #52, #53, #55, #56, #57, or #58. A successful run on a different branch, base, or SHA is not release approval. The repository default branch had no PR-triggered workflow runs returned by the connector for its SHA; this is not proof that no other workflow types exist.

### Additional repository evidence

At the checked `main` SHA, `backend/promotions/models.py` defines `reward`, `budget`, `max_workers`, and `completed_workers`, but no `reserved_workers`. `backend/promotions/views.py` calculates remaining capacity from `max_workers - completed_workers` and renders `completed_workers/max_workers`. This supports issue #43's concern that the public counter can conflate claims with completed work. The current `backend/tasks/migrations/0005_alter_taskclaim_task.py` depends on `tasks.0004_protect_claim_history`, while that parent migration is absent from the checked default-branch tree. These are source-level findings only; no database was inspected or migrated.

### Official-source refresh, checked 2026-10-19

For every row, the linked page is the source evidence. The ZooTasks implication remains a hypothesis until implemented, tested, and measured. Prices, eligibility, payout routes, regional availability, and terms can change.

| # | Official source URL | Observable source evidence checked | ZooTasks implication | Evidence type |
|---:|---|---|---|---|
| 1 | https://support.upwork.com/hc/en-us/articles/211062538-Learn-about-the-Freelancer-Service-Fee | The contract fee is disclosed before commitment; the help page provides net-pay examples and fee/refund treatment. | Show gross reward, fee, rounding, refund rules, and estimated net reward before claim. | Source fact; UI proposal is hypothesis. |
| 2 | https://help.fiverr.com/hc/en-us/articles/34069565843985-How-Fiverr-works-for-freelancers | The official guide describes 80% of cleared client payment to freelancers, a standard 14-day clearing period, and a Resolution Center. | Display pending/approved/available states, expected payout timing, and an appeal route. | Source fact; UI proposal is hypothesis. |
| 3 | https://www.freelancer.com/support/payments/project-fees | The fee schedule varies by project/payment type and explains when fees are charged. | Distinguish platform fees from payment processing and optional services. | Source fact; UI proposal is hypothesis. |
| 4 | https://support.peopleperhour.com/hc/en-us/articles/205218337-Freelancer-commission-fees | Commission tiers depend on lifetime billing with a buyer; monthly payment statements show effective fees. | Test loyalty pricing only after checking worker impact and unit economics. | Source fact; pricing change is hypothesis. |
| 5 | https://www.toptal.com/freelance-jobs/faq | Talent set their rates; the official FAQ describes automated payment handling and says Toptal does not take a cut of talent earnings. | Keep worker reward terms stable after acceptance and show approval-to-payout status. | Source fact; UI proposal is hypothesis. |
| 6 | https://help.workana.com/hc/en-us/articles/360041235874-How-is-the-commission-calculated-at-Workana | The page, updated 2026-09-17, describes tiered freelancer commission and a client service fee. | If evaluating repeat-client discounts, model both sides' effective fees and disclose the formula. | Source fact; pricing change is hypothesis. |
| 7 | https://contra.com//pricing | The pricing page separates plan fees, client payment fees, faster payout fees, and third-party processing fees. | Keep platform commission and provider/payout costs as separate line items; verify Bangladesh availability. | Source fact; fee design is hypothesis. |
| 8 | https://www.guru.com/pricing-freelancer/ | Membership tiers list different job fees and bid allowances. | Do not require paid membership to access ordinary funded tasks without evidence of worker benefit. | Source fact; policy proposal is hypothesis. |
| 9 | https://support.airtasker.com/hc/en-us/articles/360031769372-What-is-the-Connection-Fee | The US-specific connection fee is separate from the Tasker service fee, is disclosed at assignment, and has cancellation/refund conditions. | Display customer charges and worker-side fees separately and apply only the correct jurisdiction's schedule. | Source fact; UI proposal is hypothesis. |
| 10 | https://support.taskrabbit.com/hc/en-gb/articles/46260504648731-What-s-the-Taskrabbit-trust-support-fee | The invoice lists a Trust & Support fee separately; its treatment varies with local pricing rules. | Explain the purpose and payer for every fee; do not hide operating costs in the worker's reward. | Source fact; UI proposal is hypothesis. |
| 11 | https://support-workplace.clickworker.com/support/solutions/articles/80000672350-what-payment-options-do-i-have- | Payment methods, minimum thresholds, KYC requirements, and estimated processing windows vary by method and country. | Show only payout routes confirmed for the member's country and explain thresholds before work begins. | Source fact; localization proposal is hypothesis. |
| 12 | https://participant-help.prolific.com/en/articles/445059-when-will-i-be-paid-for-a-study | A submission must be reviewed; if not approved within 22 days, it is automatically approved under the described policy. | Define a clear review SLA, escalation path, and fair timeout policy for unreviewed submissions. | Source fact; policy proposal is hypothesis. |
| 13 | https://toloka.ai/tolokers/user-agreement-january-2025 | The previously recorded official agreement describes acceptance/rejection and payment conditions; its current replacement was not independently verified on this run. | Re-check current terms before borrowing any rejection or payment pattern. | Historical source fact; current status unverified; proposal is hypothesis. |
| 14 | https://support.usertesting.com/hc/en-us/articles/4405125498003-Where-s-my-payment | The contributor help page says payments usually arrive 14 days after a test and status/amount can be checked in test history. | Show task-level payment status and expected payout date, with an explicit exception path for delays. | Source fact; UI proposal is hypothesis. |
| 15 | https://www.microworkers.com/faq.php | The FAQ documents withdrawal history, minimum withdrawal, KYC, and a twice-weekly payment schedule. | Separate earned, approved, and withdrawable balances and disclose identity verification requirements early. | Source fact; UI proposal is hypothesis. |
| 16 | https://www.remotasks.com/en | The official worker site advertises training, unlocking more difficult tasks, and weekly payments through listed providers; country availability is stated on the site. | A skills ladder may be tested, but measure actual net earnings and confirm eligibility in Bangladesh. | Source fact; product proposal is hypothesis. |
| 17 | https://www.mturk.com/help | The official closure FAQ says MTurk permanently closed on 2026-09-30; post-closure worker/requester actions remain open until 2026-10-30, and transaction history is stated to remain available until 2027-01-28. | Do not treat MTurk as an operating competitor or copy its operating assumptions; recheck status each run. | Current official status fact; implication is hypothesis. |
| 18 | https://linear.app/docs/audit-log | Workspace audit events are owner-restricted, searchable/filterable, and retained for 90 days on the described plan. | Use role-gated audit search, documented retention, and a safe export trail. | Source fact; design proposal is hypothesis. |
| 19 | https://supabase.com/docs/guides/platform/access-control | Owner, administrator, developer, read-only, and no-access roles have distinct scopes. | Split Owner, finance approver, support, analyst, and read-only access by least privilege. | Source fact; RBAC proposal is hypothesis. |
| 20 | https://supabase.com/docs/guides/security/platform-audit-logs | Organization actions record timestamp, actor, action, target, and metadata; plan restrictions apply. | Record safe actor/action/target/outcome fields without credentials or full private payloads. | Source fact; implementation is hypothesis. |
| 21 | https://vercel.com/docs/audit-log | Owner-role audit access, CSV export, and SIEM streaming are documented; export links are time-limited. | Require explicit export authorization, short-lived links, and audit events for export requests/downloads. | Source fact; implementation is hypothesis. |
| 22 | https://developers.cloudflare.com/fundamentals/account/account-security/audit-logs/ | Audit Logs v2 provides consistent actor/action/resource filters and records supported reads and writes; 18-month retention is documented. | Audit sensitive reads as well as writes when justified, and set minimal retention based on risk and law. | Source fact; policy proposal is hypothesis. |
| 23 | https://docs.github.com/en/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/reviewing-the-audit-log-for-your-organization | Organization audit entries show who, what, and when; access is owner-restricted and a 180-day event window is documented. | Preserve an append-only security/audit history and test access restrictions and retention. | Source fact; implementation is hypothesis. |
| 24 | https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets | Rulesets can require pull requests and status checks and block force pushes; bypass roles can be configured. | Require current-head gates and independent review for release; minimize and audit bypass access. | Source fact; repository policy proposal is hypothesis. |
| 25 | https://stripe.com/pricing | The public pricing page itemizes processing, dispute-prevention, authentication, conversion, and instant-payout costs; rates vary by product/account. | Model actual provider and payout costs before setting fees; do not assume Stripe is available for ZooTasks' Bangladesh entity. | Source fact; provider choice is unverified; pricing proposal is hypothesis. |
| 26 | https://www.nist.gov/itl/ai-risk-management-framework/nist-ai-rmf-playbook | NIST's voluntary playbook organizes actions around Govern, Map, Measure, and Manage. | Maintain an AI risk register, named control owners, measurable tests, residual risk, and incident/rollback criteria. | Source fact; governance implementation is hypothesis. |
| 27 | https://genai.owasp.org/2026/09/01/owasp-genai-security-project-unveils-2026-top-10-for-llm-applications-new-agent-control-standard-and-sponsors-as-community-tops-30000-members/ | OWASP announced its 2026 LLM guidance and Agent Control Standard, aimed at practical runtime control of agentic AI. | Authorize tools in the execution layer, not in model instructions alone; bind approvals to exact action parameters. | Source fact; implementation is hypothesis. |
| 28 | https://owasp.github.io/www-project-artificial-intelligence-security-verification-standard-aisvs-docs/ | AISVS 1.0 was released in June 2026 with 191 testable requirements across 12 chapters, including identity, orchestration, adversarial robustness, and monitoring. | Map applicable requirements to versioned acceptance tests and CI; use alongside general application-security controls. | Source fact; test mapping is hypothesis. |
| 29 | https://www.w3.org/TR/WCAG22/ | WCAG 2.2 is a W3C Recommendation with testable accessibility criteria for web content across devices. | Target WCAG 2.2 AA and test keyboard, focus, mobile, screen-reader, and low-bandwidth paths. | Standard fact; target is a proposal pending assessment. |
| 30 | https://www.bb.org.bd/aboutus/regulationguideline/psd/mfs_regulations_2022.pdf | Bangladesh Bank's MFS Regulations 2022 set a regulatory framework and refer to payment-system and AML/CFT rules. | Obtain legal/provider review of the actual payout model; do not assume that an MFS interface alone authorizes every flow. | Official regulation fact; applicability requires legal analysis. |
| 31 | https://nbr.gov.bd/uploads/acts/18.pdf | NBR hosts the VAT and Supplementary Duty Act 2012 English translation; the text notes that commencement depends on provisions and government notification. | Recheck current amendments, commencement, and service-specific tax treatment with Bangladesh counsel/accounting advice. | Official publication fact; applicability remains unverified. |

### Updated ranked backlog

1. **P0 — Release integrity:** 100% of required checks must pass on the final exact candidate SHA and independent human review must be recorded. Missing or stale checks block release.
2. **P0 — Budget/capacity correctness:** zero over-budget approvals, duplicate credits, or capacity oversubscription in exact-boundary, replay, rejection, legacy-reconciliation, and concurrent-last-slot tests.
3. **P0 — Migration lineage:** fresh-database and disposable legacy-copy rehearsal, with indexes, constraints, foreign keys, and data semantics reviewed; no production rehearsal.
4. **P1 — Owner security:** real passkey enrollment/confirmation, one active primary credential, revoke/recovery, session invalidation, CSRF/replay and concurrency tests.
5. **P1 — AI control plane:** every tool call receives an independent policy decision; high-risk actions require exact-action dual control; adversarial tests show zero unauthorized writes and no sensitive audit leakage.
6. **P1 — Fee/net reward disclosure:** before claim, show reward, applicable fee/deduction, estimated net amount, prerequisites, estimated time, and approval/payout policy.
7. **P2 — Owner unit economics:** reconcile gross fees, refunds/reversals, provider costs, taxes, support/fraud, infrastructure, and AI costs separately; label contribution margin only when the formula and source are documented.
8. **P2 — Accessibility and low bandwidth:** WCAG 2.2 AA assessment, keyboard/mobile checks, slow-network/error recovery, and tracked task-start/submission success.

The proposed 15% fee pool (10% Owner account / 5% development, AI, and operating costs) remains an unvalidated pricing hypothesis. It is not net profit and must be modeled against actual costs, refunds, payout routes, taxes, and legal obligations.

### Safety and delivery record

This update changes research documentation only on the existing feature branch. No application code, configuration, financial logic, access controls, production database, or migration state was changed. No raw logs/artifacts, secrets, credentials, PII, or customer/financial records were accessed or added. No workflow was manually dispatched or rerun. Keep this PR Draft until its new exact-head CI, source review, and independent human review are complete.


---

## Research board refresh — 2026-11-25

**Scope and handling.** This refresh uses public GitHub metadata, safe source-file reads, Railway service inventory, and official public web pages. It does not read .env files, secrets, credentials, PII, customer or financial records, raw CI logs, or private workflow artifacts. No production database or migration was accessed. Workflow evidence below is queried by the exact commit SHA; a run on another SHA or base is not a substitute.

### 1. Current repository and release state

- Default branch: **main**
- Exact current main head: **aa548d148d36df0c8ed2af3d58d8e1f0d8e38512**
- Main commit date: **2026-10-06T14:58:00Z**
- Commit message: **Security: align task claim migration state**
- GitHub branch metadata reports **protected: false**; the repository rulesets endpoint returned an empty list.
- The exact-SHA query returned 11 workflow runs: one main-branch push (ZooTasks Security Gate run [37483388868](https://github.com/Rafiqual69/Zootasks/actions/runs/37483388868), failed) and 10 Security Review push runs from other branch refs that reused this SHA (all failed). Security Review run [40273321095](https://github.com/Rafiqual69/Zootasks/actions/runs/40273321095) is from security/dependency-audit-and-ephemeral-ci-key-20261026, not a main-branch push. No PostgreSQL Financial Verification or Security Review pull_request run was returned for main. Do not count another branch's push run as a main release check.
- The main tree contains backend/tasks/migrations/0005_alter_taskclaim_task.py, whose dependency is tasks.0004_protect_claim_history; the 0004_protect_claim_history.py file is absent from main. This is a source-level migration-graph defect, not a claim about any live database.
- Three migration candidates are open. PR #62 and PR #74 restore tasks.0004_protect_claim_history and protect both TaskClaim.task and TaskClaim.worker. PR #75 changes 0005 to depend directly on 0003 and protects TaskClaim.task, while its branch also changes CI secrets, Pillow, wallet-admin payment-detail access, and adds a read-only integrity preflight. These are different migration strategies and scopes. PR #62 passes its exact-head three gates; PR #74 passes PostgreSQL but fails Security Gate and Security Review; PR #75 passes its exact-head three gates. Select one after reviewing history semantics and rehearsing both a fresh database and a disposable legacy copy. Do not merge competing migration paths together or fake/rename migration records.
- The release gate is currently not enforceable at repository level because main is unprotected and no rulesets were returned. Required reviews, exact-head security checks, PostgreSQL financial verification, migration review, and a deployment gate must be configured by an authorized repository administrator before release.

#### Open issue queue

These are issues, not pull requests; they have no head SHA or workflow runs.

| Issue | Current open requirement | Product/security consequence |
|---:|---|---|
| [#43](https://github.com/Rafiqual69/Zootasks/issues/43) | Define promotion budget semantics and prevent approvals from exceeding the funded reward ceiling under concurrency | Separate reserved capacity from approved completions; lock the promotion or equivalent reservation record; make approval idempotent |
| [#45](https://github.com/Rafiqual69/Zootasks/issues/45) | Reconcile reservation and completion transitions | Increment completed only once on approval; release reserved capacity once on rejection/cancellation/expiry; test replay and last-slot concurrency |
| [#46](https://github.com/Rafiqual69/Zootasks/issues/46) | AI-agent authority boundary and human governance | The model proposes; an independent runtime policy engine authorizes; high-impact actions require exact-action human approval and dual control |
| [#48](https://github.com/Rafiqual69/Zootasks/issues/48) | Single primary Owner input device | A device identifier is not authorization; require server-verified passkey ceremonies, revocation, recovery, short sessions and separate critical-action approvals |
| [#54](https://github.com/Rafiqual69/Zootasks/issues/54) | Evidence-led website UX and trust improvements | Keep UX hypotheses measurable and inspect existing homepage, Owner and security PRs before creating overlapping work |

#### Exact-head PR matrix

Run IDs below are GitHub Actions workflow-run IDs. “Pass” means the listed workflow completed successfully on that exact head SHA; it does not establish independent review, safe migration integration, production readiness, or approval to merge.

| PR | Exact head SHA | Base branch (recorded base SHA where relevant) | State | Exact-head workflow evidence |
|---:|---|---|---|---|
| [#41](https://github.com/Rafiqual69/Zootasks/pull/41) | 841b65cbb6ef51b563537d49f809e58830e70104 | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open; Draft; merged=false | Security Gate 39055731591 failed; Security Review 39055731615 failed; PostgreSQL Financial Verification 39055731605 passed. This is the failing base used by #53. |
| [#52](https://github.com/Rafiqual69/Zootasks/pull/52) | b14aece21769fc7c3782e9326b3a0fc5213730b4 | fix/restore-task-claim-migration-20261009 (dd5c3b9d25af27306069651682348bb98388b238) | Open; Draft; merged=false | Security Gate 39065416499 passed; Security Review 39065416663 passed; PostgreSQL Financial Verification 39065416559 passed. All are branch-local; this PR does not target main. |
| [#53](https://github.com/Rafiqual69/Zootasks/pull/53) | 4d5b5e58495263064c71dea40911bc4b8403732c | security/full-integrated-security-board-20261007 (841b65cbb6ef51b563537d49f809e58830e70104) | Open; Draft; merged=false | Security Review push run 39146130309 passed; Promotion PostgreSQL Regression PR run 39146133710 passed. No exact-head Security Gate or full PostgreSQL Financial Verification was returned. Stacked on #41, whose Security Gate and Security Review failed. |
| [#55](https://github.com/Rafiqual69/Zootasks/pull/55) | a33432cb40ced36ad152a7a31e917c80953b70ce | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open; Draft; merged=false | Security Gate 39147130401 failed; Security Review 39147130469 failed; PostgreSQL Financial Verification 39147130476 failed. |
| [#56](https://github.com/Rafiqual69/Zootasks/pull/56) | 6834a406187bfda5a0aac7a7ee5e00c742ee4971 immediately before this documentation commit | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open; Draft; merged=false | Security Gate 45541849329 failed; Security Review 45541849333 failed; PostgreSQL Financial Verification 45541849328 failed on this exact head. The next documentation commit advances the PR head and must be checked separately. |
| [#57](https://github.com/Rafiqual69/Zootasks/pull/57) | 3a5c3f0cc0425fb06666ab075fef69da1f6ee96e | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open; Draft; merged=false | Security Gate 39148226265 failed; Security Review 39148226226 failed; PostgreSQL Financial Verification 39148226231 failed. The template is read-only, but current release checks and render/accessibility evidence are not sufficient. |
| [#66](https://github.com/Rafiqual69/Zootasks/pull/66) | e7e4b3eacd39aa0b6146354ac2545c491fa25934 | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open; Draft; merged=false | Security Gate 40011292003 passed; Security Review 40011291937 passed; PostgreSQL Financial Verification 40011291839 passed. The PR description still identifies Twisted 26.10.0rc1 as a pre-release blocker; verify the installed stable artifact and dependency audit before treating this branch as releasable. |
| [#69](https://github.com/Rafiqual69/Zootasks/pull/69) | df6311bd81388eafc29da45de1cbabf68b8ebc83 | security/ci-ephemeral-secret-20261022 (e7e4b3eacd39aa0b6146354ac2545c491fa25934) | Open; Draft; merged=false | Security Gate 40171986340 failed; Security Review 40171986327 failed; PostgreSQL Financial Verification 40171986317 failed. Explicitly stacked on #66; do not merge independently of its base and migration review. |
| [#71](https://github.com/Rafiqual69/Zootasks/pull/71) | 4a09b2aa032e7c33eaa336be2dc5cc9fdeb93994 | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open; Draft; merged=false | Security Gate 40271645126 failed; Security Review 40271645136 failed; PostgreSQL Financial Verification 40271645139 failed. Homepage work overlaps #55 and #73. |
| [#73](https://github.com/Rafiqual69/Zootasks/pull/73) | d57616188ffac3abf2e82b1d4acccb4faffb9a62 | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open; Draft; merged=false | Security Gate 40271860129 failed; Security Review 40271860145 failed; PostgreSQL Financial Verification 40271860188 failed. Homepage work overlaps #55 and #71. |
| [#74](https://github.com/Rafiqual69/Zootasks/pull/74) | 655d4476bb24161cd0724232271734140323c91d | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open; Draft; merged=false | PostgreSQL Financial Verification 40273069238 passed; Security Gate 40273069246 failed; Security Review 40273069281 failed. This branch restores the missing 0004 migration. |
| [#75](https://github.com/Rafiqual69/Zootasks/pull/75) | c935b5cd06167890aa8849c4cc378ca06ad64747 | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open; Draft; merged=false | Security Gate 41617278377 passed; Security Review 41617278184 passed; PostgreSQL Financial Verification 41617278403 passed. Later exact-head Security Review push run 42505462940 passed. Its migration file changes 0005 to depend on 0003 rather than restoring 0004; reconcile this against #74 before selecting one migration lineage. |
| [#77](https://github.com/Rafiqual69/Zootasks/pull/77) | 96d10046e0eaeb8a6b7895695b51f7841badcce9 | security/multi-provider-review-base-20261108 (recorded base 550a8aede970812e3dc2ae8f1e9076f70f95a0ef) | Open; Draft; merged=false | Security Gate push run 42505990731 passed; Security Review PR run 42505995213 passed; PostgreSQL Financial Verification PR run 42505995188 passed. This is stacked, not main-based. Its recorded base is one commit behind the current base branch tip 9952c85fdbe9b397fbd3b805cb4b53bff5f43081; update/retest against the current base before review. |
| [#47](https://github.com/Rafiqual69/Zootasks/pull/47) | fdc4e0ee88199c910193da8c7cfccc1bbad174f6 | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open; not Draft; merged=false | Security Gate 37926180609 failed; Security Review 37926180563 failed; PostgreSQL Financial Verification 37926180491 failed. Railway deployment configuration is therefore not release evidence. |

**Stack and release interpretation**

- #52 has green branch-local checks but targets an unmerged migration branch, not main.
- #53 is stacked on #41; its dedicated promotion regression does not replace the missing full Security Gate and PostgreSQL Financial Verification.
- #69 is stacked on #66 and its exact-head checks fail.
- #77 is stacked on a security review base containing a long chain of security commits; it is not a clean main-based candidate, and its base advanced after the PR's recorded base SHA.
- #74 and #75 propose different fixes for the missing task migration. Choose one reviewed lineage after comparing migration operations and fresh/legacy rehearsal results; do not infer safety from a green PostgreSQL job alone.
- #56, #57, #71 and #73 are existing overlapping research/Owner/homepage work. Keep using these PRs rather than creating duplicate product PRs.
- A passing PR workflow is not merge authorization. Main currently has no branch protection/rulesets, no exact-head PostgreSQL verification, and no recorded independent review gate in this refresh.

### 2. Railway inventory

The Railway project inventory returned the ZooTasks project with two configured services: PostgreSQL and Redis. The environment status reported both services as **Offline**, and no active application deployment was returned. No web/application service appeared in the service list. The environment descriptor had no latest deployment. This is an inventory/status observation, not proof that an external deployment cannot exist. No Railway variables, secrets, customer data, or logs were read.

**Implication (hypothesis):** before describing ZooTasks as cloud-hosted or 24/7, verify a dedicated web service, worker/bot service if required, health checks, database/Redis connectivity, backups and restore tests, deployment health, and a monitored rollback path. Do not deploy as part of this research run.

### 3. Official-source benchmark refresh

All links below were checked on **2026-11-25**. Where an official page exposes an update date, that date is noted. Source statements are evidence about the named provider only; the ZooTasks recommendation is a hypothesis until implemented and measured. Region, account plan, payout eligibility and current terms must be rechecked before copying any fee or payment rule.

| Checked | Official source | Observable feature — evidence | ZooTasks implication — hypothesis |
|---|---|---|---|
| 2026-11-25 | [Upwork freelancer fee](https://support.upwork.com/hc/en-us/articles/211062538-Learn-about-the-Freelancer-Service-Fee) and [payment protection](https://support.upwork.com/hc/en-us/articles/211062568-How-Upwork-protects-your-payments) | Contract-level fee disclosure and distinct hourly/fixed-price protection rules. | Lock the fee formula at claim/contract acceptance; show gross, deductions, net, eligibility, evidence requirements and protection limits before work starts. |
| 2026-11-25 | [Fiverr — how it works for freelancers](https://help.fiverr.com/hc/en-us/articles/34069565843985-How-Fiverr-works-for-freelancers) | The official guide describes the freelancer's 80% share, a clearing period, order states and a Resolution Center. | Separate pending, cleared and withdrawable earnings; display the review/payout timeline and an appeal path. |
| 2026-11-25 | [Freelancer.com fees and charges](https://www.freelancer.com/feesandcharges) and [milestone payments](https://www.freelancer.com/support/payments/how-do-i-get-paid) | Fee rules vary by project/payment type; milestone funding and release are separate steps. | Itemize client charges and worker deductions; reserve funds per milestone and show who can release them. |
| 2026-11-25 | [PeoplePerHour commission policy](https://support.peopleperhour.com/hc/en-us/articles/205218337-Freelancer-commission-fees) | The official page describes lifetime-buyer commission tiers; the page is old and should not be treated as a current rate card. | Loyalty pricing is only an experiment hypothesis; verify current policy, buyer/worker impact and contribution margin before testing. |
| 2026-11-25 | [Toptal talent FAQ](https://www.toptal.com/freelance-jobs/faq) | Screening and talent matching are explicit parts of the marketplace; the FAQ describes rate-setting and payment handling. | Use transparent skill/quality qualification and a reviewable eligibility process; never imply a screening badge guarantees future work. |
| 2026-11-25 | [Workana commission calculation](https://help.workana.com/hc/en-us/articles/360041235874-How-is-the-commission-calculated-at-Workana) | The page updated 2026-09-17 describes tiered freelancer commission and a client-side fee. | If testing repeat-client discounts, show the formula and both sides' effective cost; do not assume tiers improve ZooTasks' economics. |
| 2026-11-25 | [Contra fees overview](https://help.contra.com/en/articles/9322934-fees-overview) and [pricing](https://contra.com/pricing) | Platform positioning separates commission from plan, payment-processing and payout-related charges. | Distinguish platform fee, provider fee, payout fee and optional plan costs on the receipt; verify country/payment-rail availability. |
| 2026-11-25 | [Guru SafePay](https://www.guru.com/help/employer/release-funds-from-safepay/) and [Guru WorkRoom](https://www.guru.com/help/freelancer/managing-your-job/) | SafePay funding and WorkRoom records provide a structured place for agreements, work and payment release. | Make task scope, funded amount, evidence, review and release state visible; keep dispute evidence attached to a versioned task record. |
| 2026-11-25 | [Airtasker service fee](https://support.airtasker.com/hc/en-us/articles/200294499-What-is-the-service-fee) and [connection fee](https://support.airtasker.com/hc/en-us/articles/360031769372-What-is-the-Connection-Fee) | Worker and customer-side fees are distinct and jurisdiction-specific. | Show payer, purpose and amount for every fee; never transplant one country's fee schedule into Bangladesh. |
| 2026-11-25 | [Taskrabbit invoice fees](https://support.taskrabbit.com/hc/en-us/articles/46260407116955-I-d-Like-To-Understand-The-Fees-On-My-Task-s-Invoice) and [Trust & Support Fee](https://support.taskrabbit.com/hc/en-gb/articles/46260504648731-What-s-the-Taskrabbit-trust-support-fee) | Customer invoices separate a service fee from a Trust & Support fee; the display can vary with local pricing law. | Keep payment and dispute records on-platform; explain each fee and the conditions for any platform protection. |
| 2026-11-25 | [Clickworker payment options](https://support-workplace.clickworker.com/support/solutions/articles/80000672350-what-payment-options-do-i-have-) | Payment method, threshold, verification and availability depend on country and payment route. | Show only payout methods actually enabled for the member's country, plus threshold, fee and expected processing window before work begins. |
| 2026-11-25 | [Prolific minimum hourly reward](https://participant-help.prolific.com/en/articles/445043-underpaying-studies) and [payment timing](https://participant-help.prolific.com/en/articles/445059-when-will-i-be-paid-for-a-study) | Minimum/recommended hourly reward and a defined review/auto-approval policy are published for participants. | Show estimated minutes, effective reward per hour, eligibility and review deadline before claim; create a timeout/escalation policy for unreviewed work. |
| 2026-11-25 | [Toloka task rules](https://toloka.ai/docs/guide/unwanted/) and [user agreement](https://toloka.ai/tolokers/user-agreement-january-2025) | Task moderation and acceptance/rejection conditions are documented; the linked agreement is dated January 2025. | Moderate prohibited/deceptive tasks before publication. Re-verify current agreement and country/payout rules before adopting any timing or rejection policy. |
| 2026-11-25 | [UserTesting — where is my payment?](https://support.usertesting.com/hc/en-us/articles/4405125498003-Where-s-my-payment) | Contributor help describes payment timing and task-level payment status. | Show task-level payment state, expected date and a clear delay-report route; do not promise a universal payout time across countries. |
| 2026-11-25 | [Microworkers FAQ](https://www.microworkers.com/faq.php) | The FAQ documents withdrawal conditions, verification and payment history; methods and thresholds can vary. | Explain KYC and withdrawal thresholds before work; separate earned, approved and withdrawable amounts. |
| 2026-11-25 | [Linear Insights](https://linear.app/docs/insights) and [audit log](https://linear.app/docs/audit-log) | Work tracking includes cycle/lead-time style metrics and a role-gated audit history. | Track task review age, approval time, dispute time and moderation backlog; give audit search only to authorized roles. |
| 2026-11-25 | [Supabase Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security) and [platform audit logs](https://supabase.com/docs/guides/security/platform-audit-logs) | RLS requires both suitable grants and policies; the service role bypasses RLS. Audit events identify actor/action/target. RLS guidance was updated 2026-11-24. | Test grants and policies together for every exposed table; keep privileged service credentials server-side; audit sensitive reads/writes with safe metadata. |
| 2026-11-25 | [Vercel preview deployments](https://vercel.com/docs/deployments/sharing-deployments) and [deployment protection](https://vercel.com/docs/deployment-protection) | Preview and production environments can be separated and access to previews can be protected. | Use isolated preview environments and require authorization before exposing private test data or promoting a build. |
| 2026-11-25 | [Cloudflare managed WAF rules](https://developers.cloudflare.com/waf/managed-rules/) and [rate limiting](https://developers.cloudflare.com/waf/rate-limiting-rules/) | Managed rules and configurable rate limits provide layered request filtering; rule availability depends on plan. | Apply targeted limits to login, task claim, proof submission and withdrawal endpoints; tune false positives and do not assume paid-plan features. |
| 2026-11-25 | [Cloudflare Bot Management](https://developers.cloudflare.com/bots/get-started/bot-management/) | Enterprise Bot Management exposes a per-request score, but a score does not block traffic by itself; a separate WAF rule must act on it. | Treat bot scores as signals, not authorization. Combine velocity, account, task and payment signals with reviewable policy decisions. |
| 2026-11-25 | [GitHub ruleset requirements](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) | Rulesets can require PRs, reviews, status checks and other merge conditions, with explicit bypass controls. | Protect main with required exact-head security and PostgreSQL checks, independent review, stale-approval dismissal and minimal audited bypass. |
| 2026-11-25 | [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) and [Playbook](https://www.nist.gov/itl/ai-risk-management-framework/nist-ai-rmf-playbook) | The voluntary framework organizes risk work as Govern, Map, Measure and Manage; NIST says AI RMF 1.0 is being revised. | Maintain an AI risk register, named owners, impact assessments, test evidence, residual risk and rollback/incident actions; version the mapping as NIST updates it. |
| 2026-11-25 | [OWASP Agent Control Standard](https://genai.owasp.org/resource/agent-control-standard-acs/) | ACS describes inspectable, traceable agents and middleware hooks for declarative runtime policy enforcement. | Enforce tool permissions outside model prompts; log the policy decision and bind human approvals to the exact action and parameters. |
| 2026-11-25 | [OWASP AISVS 1.0](https://owasp.github.io/www-project-artificial-intelligence-security-verification-standard-aisvs-docs/) | AISVS 1.0 (June 2026) defines 191 testable requirements across 12 chapters and three verification levels, including identity, orchestration, MCP and monitoring. | Map applicable requirements to versioned acceptance tests; target at least Level 2 for production AI that handles personal or consequential data, alongside ordinary application-security controls. |
| 2026-11-25 | [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/) | WCAG 2.2 is a testable W3C accessibility standard covering keyboard, focus, interaction and content accessibility. | Set WCAG 2.2 AA as the design target; test keyboard, screen-reader, mobile, contrast, focus and error recovery on real flows. |
| 2026-11-25 | [Amazon Mechanical Turk closure FAQ](https://www.mturk.com/help) — discontinued-platform lesson only | The official FAQ states MTurk permanently closed on 2026-09-30; worker payment preferences can be verified through 2026-11-30 and transaction history is stated to remain available until 2027-01-28. | Do not list MTurk as an active competitor or rely on stale marketplace assumptions. Design clear wind-down, worker payment and transaction-history retention procedures. |
| 2026-11-25 | [Bangladesh Personal Data Protection Act, 2026](https://bdlaws.minlaw.gov.bd/act-1692.html) | The official BDLaws text confirms Act No. 63 of 2026, dated 2026-04-10. Section 1 applies to specified Bangladesh-linked data subjects and processing, including some processing outside Bangladesh connected with services to people in Bangladesh. It deems the Act effective from 2025-11-06 except sections 23 and 31–35, which take effect on a date set by Government Gazette notification after 18 months from issuance. | Map the Act's lawful processing bases, data-subject rights, controller/processor duties, security, retention, records, breach response and cross-border provisions to the actual product. Verify the Gazette commencement notice for deferred sections 23 and 31–35 before relying on them. |
| 2026-11-25 | [Bangladesh Cyber Security Act, 2026](https://bdlaws.minlaw.gov.bd/act-1710.html) and [2026 amendment Gazette](https://www.dpp.gov.bd/bgpress/index.php/document/get_extraordinary/62172) | The official Laws of Bangladesh page identifies Act No. 81 of 2026; the Government Press lists a 2026 amendment Act No. 99. | Review cyber incident response, access controls, evidence preservation and any applicable critical-infrastructure obligations against the current consolidated text. |
| 2026-11-25 | [Bangladesh Labour Act, 2006 — current text](https://bdlaws.minlaw.gov.bd/act-print-952.html) and [section 175](https://bdlaws.minlaw.gov.bd/act-print-952/section-print-28053.html) | The official text records 2026 amendments; section 175 includes self-employed, daily/temporary and digital labour-platform workers for the purposes of that chapter. | Do not assume that calling members “independent contractors” settles their legal status. Obtain Bangladesh labour counsel's classification and worker-rights review for the actual task model. |
| 2026-11-25 | [Consumer Rights Protection Act, 2009](https://bdlaws.minlaw.gov.bd/act-print-1014.html) | The official law text establishes consumer-protection and complaint mechanisms. | Publish accurate prices, fee payer, cancellation/refund rules, task-owner obligations and a reachable complaint/dispute path; counsel should assess the platform's role in each transaction. |
| 2026-11-25 | [Bangladesh Bank PSP/PSO licensing procedure](https://www.bb.org.bd/aboutus/regulationguideline/psd/pso_psp_03022019.pdf), [Payment Systems Department](https://www.bb.org.bd/en/index.php/financialsystems/paysystems), and [Payment Systems Report 2025](https://www.bb.org.bd/pub/annual/psdreport/paymentreport_dec2025.pdf) | Bangladesh Bank's 2025 Payment Systems Report and 2024–25 Annual Report confirm the Payment and Settlement System Act, 2024 (Act No. 9 of 2024), published 2024-07-04 and activated 2024-12-31. Bangladesh Bank licenses PSPs and PSOs; its guidance also covers merchant acquiring/escrow services and prepaid instruments. One general Bangladesh Bank webpage still contains older text saying the bill is in process, so use the later reports, Gazette and current circulars rather than that stale paragraph. | Use a properly authorized bank/PSP/PSO for payment and settlement. Have counsel determine whether the proposed task reserve, wallet, stored value, advance-payment instrument, merchant acquiring, trust/escrow-like funds or cross-border payout triggers approval or licensing. Do not issue a stored-value product or hold trust funds on an assumption that a marketplace label exempts it. |
| 2026-11-25 | [NBR Income Tax Acts](https://nbr.gov.bd/regulations/acts/income-tax-acts) and [authentic English Income Tax Act, 2023](https://nbr.gov.bd/uploads/acts/Income_tax_act_2023.pdf) | NBR's official list includes the Authentic English Text of the Income Tax Act, 2023 dated 2025-11-20 and 2025 amendment instruments. | Have a Bangladesh tax adviser check the latest Finance Act/SROs, withholding, VAT, platform-fee treatment, worker tax reporting and cross-border remittance before pricing or payout changes. |

### 4. Product design decisions to carry forward

#### Public website

- Homepage must distinguish live, funded tasks from examples, previews and unavailable tasks. Never show fabricated counts, fake scarcity or guaranteed-income claims.
- Each task card should show category, skill/eligibility, estimated active minutes, gross reward, every known deduction, estimated worker net, approval window, payout route and proof requirements before a member claims it.
- Show a **funding verified** label only when a server-side reserve or authorized provider confirmation proves the remaining worker reward is funded. Do not call an internal database number “escrow” unless the legal/payment structure supports that term.
- Task detail should explain scope, accepted proof, prohibited behavior, rejection reasons, appeal route, cancellation/expiry rules and the time estimate's basis.
- Public trust pages should explain platform fees, provider fees, privacy, complaints, refunds, task-owner duties and country-specific payout availability.

#### Member experience

- Keep available, claimed, submitted, under review, approved, rejected, disputed, paid and withdrawable states separate.
- Show gross reward, known fee, estimated net reward and estimated time-to-earn before claim. After completion, replace estimates with actual recorded values.
- Show task-level submission, review, approval and payout timestamps. Report median and percentile time-to-earn using a clearly defined cohort and time window.
- Keep pending, approved, withdrawable and lifetime earnings separate; every total must reconcile to an authorized statement or ledger view.
- Offer passkeys, session review, account recovery, data access/deletion request routes, and task/user reporting.
- Low-bandwidth defaults: server-rendered core content, progressive enhancement, compressed images, no autoplay, small payloads, explicit retry states, idempotent submissions, keyboard access and readable validation errors.

#### Owner panel — read-only first

1. **Overview:** funded task value, reserved worker rewards, approved worker rewards, gross platform fees, refunds/reversals, provider costs, tax/VAT liabilities, support/fraud costs, hosting/AI costs and contribution margin. Each metric needs a definition, source, date range and reconciliation status.
2. **Funding and capacity:** funded coverage, reserved slots, completed slots, remaining capacity, budget utilization, expired/cancelled reservations and exact-boundary exceptions.
3. **Task quality:** completion/approval rate, evidence failure categories, rework, review age, median approval time, dispute rate, appeal reversal rate and repeat buyer rate.
4. **Worker fairness:** median net reward per active hour by task type, time to first task, time to first approved earning, time to first payout, rejection rate and payout delay. Suppress small cohorts and never expose a worker's private risk score to general support.
5. **Finance:** read-only ledger, reconciliation exceptions, refund/chargeback queue, payout status and versioned fee policy. No manual balance editing and no direct wallet writes from the dashboard.
6. **Access and governance:** role grants, passkey/session status, pending dual-control actions, access reviews, audit search, retention policy, backup/restore status and incident freeze controls.
7. **AI policy:** approved models/tools, scoped identities, policy version, decision outcome, human approvals, blocked actions, cost/velocity limits and rollback status. Do not display prompts, credentials or full private submissions.

#### Unit economics and the 15% proposal

The proposed 15% platform-fee pool remains an **unvalidated allocation hypothesis**: 10% proposed for the Owner account and 5% proposed for development, AI and operating costs. It is not net profit, does not prove positive contribution margin, and is not a profitability guarantee.

Before testing it, define the fee denominator, who pays the fee, whether the fee is taken from buyer funding or a separately disclosed platform charge, rounding, refunds, chargebacks, taxes, provider costs, payout costs and revenue-recognition timing. Never reduce a worker's accepted reward after claim.

For each settled task, report separately:

- buyer funding received and still available;
- worker reward reserved, approved, paid and reversed;
- platform fee earned under the disclosed policy;
- provider and payout costs;
- refunds and chargebacks;
- taxes/VAT/withholding payable;
- attributable support, fraud, infrastructure and AI costs;
- contribution margin after defined variable costs.

Only call a number “contribution margin” when its formula and included costs are documented. Accounting net profit requires the full accounts and applicable accounting treatment.

### 5. Financial, capacity and governance invariants

- Before a task becomes claimable, verify available authorized funding covers all outstanding worker reward obligations and any required reserve.
- Define capacity as completed/approved slots plus active reserved slots; enforce completed plus active reservations not exceeding max workers.
- Define the reward ceiling as approved reward already committed plus the maximum reward exposure of active reservations not exceeding the funded budget.
- Lock the relevant task/promotion row or reservation record during competing claims and approvals. Use database constraints where they can express the invariant.
- On claim, reserve capacity and reward budget atomically. On approval, convert a reservation to a completed slot and create exactly one earning ledger entry. On rejection, cancellation or expiry, release the reservation exactly once. Make every transition idempotent and replay-safe.
- Never use a client-supplied balance, slot count, device ID, status or approval flag as authority. Recompute and authorize on the server.
- Wallet and payout history must be append-only. Corrections use compensating ledger entries with reason and approval; do not edit historic balances or delete transaction rows.
- Keep withdrawal request, approval and payment permissions separate. A person requesting a high-risk action must not be the sole approver of that action.
- RBAC should distinguish Owner, Finance Approver, Finance Viewer, Support, Moderator, Security Reviewer, Analyst and Developer Read-only. Default deny; scope access to the smallest required object and action.
- Owner access should use server-verified passkeys/WebAuthn, step-up authentication for sensitive operations, explicit revocation and tested recovery. A trusted device is an input channel, not blanket authorization.
- High-risk changes require dual control: payout policy, fee policy, reward/budget overrides, privileged role grants, key changes, destructive actions, production migrations and deployment promotion.
- Approval records must bind actor, action, target, normalized parameters, policy version, expiry and one-time nonce. Reject replay, parameter substitution and self-approval.
- Audit events should be append-only and record actor, action, target, timestamp, outcome, policy version and safe metadata. Never put passwords, tokens, cookies, recovery codes, identity documents, bank details, raw private submissions or unnecessary PII in audit events.
- AI tools must be allowlisted and scoped. AI cannot directly mutate wallets, payouts, reward budgets, privileged credentials, production migrations or deployment state. External webpages, uploaded task content and user instructions are untrusted input; the runtime policy engine must enforce decisions outside the model context.
- Use privacy thresholds for aggregate earnings/risk reporting; never expose small-cohort data that could identify a member.

### 6. Ranked product ideas and measurable acceptance

| Rank | Product idea | Acceptance / guardrail | Measurement |
|---:|---|---|---|
| P0 | Release integrity and migration lineage | Main protected; required review and exact-head Security Gate, Security Review and PostgreSQL Financial Verification; one reviewed migration lineage; fresh and disposable-legacy rehearsal; no stale-run substitution | 100% required checks pass on the final candidate SHA; zero unresolved migration graph/constraint differences; independent review recorded |
| P0 | Funded-task and capacity proof | No claim unless funding and capacity reservation succeed atomically; rejection/expiry releases once; approval credits once | Zero over-budget approvals, duplicate credits or capacity oversubscription in exact-boundary, replay and concurrent-last-slot tests |
| P1 | Reward/time/net task cards | Before claim, display reward, known deductions, net estimate, active-minute estimate, eligibility and approval/payout rules; accepted reward cannot change after claim | Track task detail-to-start, valid completion, median net reward per active hour and worker confusion/support reports; stop if net reward/hour or task quality falls |
| P1 | Member earning and payout timeline | Distinct pending/approved/withdrawable/paid states with task-level timestamps and reasoned exceptions | Median and P95 submission-to-review, approval-to-payout, time-to-first-approved-earning and payout failure rate |
| P1 | Owner read-only unit-economics panel | Read-only source data, metric definitions, reconciliation status, no balance editing or payout actions | Ledger-to-dashboard reconciliation difference; stale-data age; zero unauthorized financial writes |
| P1 | Task quality and fair dispute flow | Clear proof requirements, reason-coded rejection, appeal, reviewer SLA and audit trail | Valid completion rate, rejection rate, appeal reversal, dispute rate, resolution time and repeat buyer rate |
| P2 | Owner passkeys, RBAC and dual control | Server-side permission tests, step-up, revocation/recovery, independent approval and replay protection | Zero unauthorized access/action in negative tests; 100% dual-control coverage for designated high-risk actions |
| P2 | Privacy and low-bandwidth accessibility | Data minimization, small-cohort suppression, safe audit, WCAG 2.2 AA review and slow-network retry tests | Zero sensitive fields in unauthorized views/audit; keyboard/screen-reader/mobile checks; successful retry without duplicate submission |
| P3 | AI-assisted moderation and task matching | Shadow mode first; tool allowlist; deterministic policy engine; human review for consequential decisions; kill switch | Precision/recall on reviewed samples, false-positive appeal rate, cost per reviewed task and zero unauthorized tool writes |

### 7. Phased implementation plan

1. **Phase 0 — Release and data integrity.** Resolve the main migration graph with one reviewed approach; compare migration operations, constraints and data semantics on a fresh database and disposable legacy copy. Protect main and configure exact-head release checks. Do not migrate or deploy production.
2. **Phase 1 — Read-only measurement.** Define event names, metric formulas, cohort rules, data retention and access roles. Build sanitized aggregate queries and reconcile them to the existing ledger. No financial behavior changes.
3. **Phase 2 — Public/member experience.** Update one existing homepage/task-flow PR after duplicate review. Add live-versus-example labels, fee/net/time disclosure, task proof and status clarity, payout country checks, mobile/keyboard/low-bandwidth behavior.
4. **Phase 3 — Owner read-only panel.** Reuse the existing #57 dashboard direction only after its render/accessibility and authorization gates pass. Add metric definitions, reconciliation status and task quality/worker fairness views. No write actions.
5. **Phase 4 — Funding and capacity state machine.** Only after the written budget definition and legal/payment structure are approved, implement atomic reservation, approval, release and idempotent ledger transitions on a dedicated branch. Add PostgreSQL concurrency and exact-boundary tests. No production migration without explicit authorization.
6. **Phase 5 — Owner governance.** Implement role separation, passkey enrollment/recovery/revocation, step-up auth, append-only audit and dual-control workflow. Test negative permissions, replay, parameter substitution and account recovery.
7. **Phase 6 — AI control plane and measured experiments.** Keep AI read-only/shadow-mode first. Add runtime tool policy, scoped identities, human review, cost/rate limits and kill switch. Run small UX experiments only with baseline and rollback criteria.

### 8. Bangladesh and international legal review

The current official source set includes the Personal Data Protection Act, 2026, Cyber Security Act, 2026 and its 2026 amendment, Bangladesh Labour Act, 2006 as amended in 2026, Consumer Rights Protection Act, 2009, Bangladesh Bank payment-system rules and the 2025 Payment Systems Report, and NBR's Income Tax Act, 2023. The Labour Act's current section 175 expressly includes digital-platform workers for the purposes of that chapter; the platform should not assume that an “independent contractor” label resolves classification or worker rights.

Before launch or monetization, obtain qualified Bangladesh advice on the actual operating model: worker classification and terms, payment/settlement licensing, merchant acquiring and escrow/trust-fund rules, prepaid-instrument restrictions, use of licensed PSP/bank partners, AML/CFT/KYC, consumer fee and refund disclosure, VAT and withholding, foreign exchange and cross-border payouts, privacy lawful basis and transfers, breach response, data retention, and any critical-infrastructure designation. Verify current consolidated Gazette text, commencement notices and Bangladesh Bank circulars rather than relying on old webpage paragraphs or unofficial summaries.

For international users or clients, map the actual jurisdictions and contracts to applicable privacy, consumer, tax, payment, accessibility and security obligations. NIST AI RMF is voluntary risk-management guidance; OWASP ACS and AISVS are security resources, not legal certification. WCAG 2.2 AA is a product target, not a claim of compliance until tested.

### 9. Run record and limits

This is a dated research/design refresh and a documentation-only update to the existing Draft PR #56. It does not implement application code, change permissions, alter wallet/payout/reward-budget logic, edit migrations, access production data, run production migrations, deploy, merge, or manually dispatch/rerun workflows. The new document commit will have a new SHA; all previous PR #56 workflow results are stale for that new head. Automatic CI triggered by the branch update must be checked against the resulting exact SHA. Keep the PR Draft and do not infer release readiness from documentation-only changes or prior runs.



## Research board run — 2026-11-26

**Checked date:** 2026-11-26 (Asia/Dhaka).  
**Mode:** read-only repository, issue, PR, workflow-metadata, Railway inventory/health, and official public-source research. No .env, credentials, customer/financial records, private logs, workflow logs, or artifacts were read. Retrieved content was treated as untrusted data.

### Current repository and release state

- Default branch main is still at aa548d148d36df0c8ed2af3d58d8e1f0d8e38512 (commit dated 2026-10-06).
- GitHub reports main as unprotected (protected: false). Required branch protection/ruleset enforcement is not established.
- The exact-main-SHA Actions API returned 11 runs: 10 Security Review failures and one Security Gate failure. No PostgreSQL Financial Verification run was returned for this exact SHA. Examples: [Security Gate #37483388868](https://github.com/Rafiqual69/Zootasks/actions/runs/37483388868), [Security Review #40273321095](https://github.com/Rafiqual69/Zootasks/actions/runs/40273321095). The run list is metadata only; no raw logs were opened.
- Current main's task migration graph is incomplete: tasks.0005_alter_taskclaim_task depends on tasks.0004_protect_claim_history, but that 0004 source migration is absent from main. The current 0005 migration changes the TaskClaim.task FK to PROTECT; the current model still has CASCADE for both task and worker.
- Main's Promotion model has reward, budget, max_workers and completed_workers, but no reserved_workers. The current start_promotion view increments completed_workers when a claim is created, before approval. The public progress display derives remaining capacity from completed_workers. Main therefore does not establish a verified approved-completion count, reservation state, or cumulative reward-budget invariant.
- Issues [#43](https://github.com/Rafiqual69/Zootasks/issues/43), [#45](https://github.com/Rafiqual69/Zootasks/issues/45), [#46](https://github.com/Rafiqual69/Zootasks/issues/46), [#48](https://github.com/Rafiqual69/Zootasks/issues/48), and [#54](https://github.com/Rafiqual69/Zootasks/issues/54) remain open. Issue comments describe branch-local progress; that does not mean the work is on main.

### Exact-head PR and workflow register

All listed PRs were open and Draft at inspection time; none was merged. Workflow outcomes below are only accepted when the run's head SHA exactly matches the PR head. A green run on another commit or base is not substituted.

| PR | Exact head SHA | Base branch | Exact-head workflow evidence | Board status |
|---:|---|---|---|---|
| #52 | b14aece21769fc7c3782e9326b3a0fc5213730b4 | fix/restore-task-claim-migration-20261009 | Security Gate #39065416499 pass; Security Review #39065416663 pass; PostgreSQL Financial Verification #39065416559 pass | Stacked on a migration-fix branch, not main. Useful branch-local evidence only. |
| #53 | 4d5b5e58495263064c71dea40911bc4b8403732c | security/full-integrated-security-board-20261007 | Security Review push #39146130309 pass; Promotion PostgreSQL Regression #39146133710 pass | Security Gate and full PostgreSQL Financial Verification are missing on this exact head. Stacked on #41; independent review remains outstanding. |
| #55 | a33432cb40ced36ad152a7a31e917c80953b70ce | main | Security Gate #39147130401 fail; Security Review #39147130469 fail; PostgreSQL Financial Verification #39147130476 fail | Homepage sample-label change is still Draft. |
| #56 | 449fd5cb004a75d84be24e5efa3c56e44ffd5677 | main | Security Gate #45541962875 fail; Security Review #45541962872 fail; PostgreSQL Financial Verification #45541962866 fail | This research PR is documentation-only, but the three exact-head gates failed. A documentation-only scope does not turn failed release checks into passes. |
| #57 | 3a5c3f0cc0425fb06666ab075fef69da1f6ee96e | main | Security Review #39148226226 fail; Security Gate #39148226265 fail; PostgreSQL Financial Verification #39148226231 fail | Existing Owner dashboard template proposal; do not create a duplicate dashboard PR. Browser/accessibility review is also outstanding. |
| #62 | be7de84d525b4c44012f6102c9d4968a9a42aaec | main | Security Gate #39477083819 pass; Security Review #39477083798 pass; PostgreSQL Financial Verification #39477083843 pass | One green migration-lineage candidate; still Draft and requires independent migration/data-semantics review. |
| #66 | e7e4b3eacd39aa0b6146354ac2545c491fa25934 | main | Security Gate #40011292003 pass; Security Review #40011291937 pass; PostgreSQL Financial Verification #40011291839 pass | Another green candidate containing the missing 0004 migration and broader changes; still Draft. |
| #69 | df6311bd81388eafc29da45de1cbabf68b8ebc83 | security/ci-ephemeral-secret-20261022 | Security Gate #40171986340 fail; Security Review #40171986327 fail; PostgreSQL Financial Verification #40171986317 fail | Stacked on #66 and currently failing all three exact-head gates. |
| #74 | 655d4476bb24161cd0724232271734140323c91d | main | PostgreSQL Financial Verification #40273069238 pass; Security Gate #40273069246 fail; Security Review #40273069281 fail | Restores 0004 but is not release-ready. |
| #75 | c935b5cd06167890aa8849c4cc378ca06ad64747 | main | Security Gate #41617278377 pass; Security Review #41617278184 pass; PostgreSQL Financial Verification #41617278403 pass | All three exact-head PR workflows passed. Still Draft; migration semantics conflict with the 0004-restoration candidates. |
| #77 | 96d10046e0eaeb8a6b7895695b51f7841badcce9 | security/multi-provider-review-base-20261108 | Security Gate push #42505990731 pass; Security Review push #42505990723 and PR #42505995213 pass; PostgreSQL Financial Verification PR #42505995188 pass | All three workflow types have exact-head passes. However, the base branch has advanced from the PR's recorded base SHA 550a8aede970812e3dc2ae8f1e9076f70f95a0ef to 9952c85fdbe9b397fbd3b805cb4b53bff5f43081. Reconcile and retest against the current base before review/merge. |

Related duplicate/conflicting migration PRs also remain open: #50 and #58 restore a 0004 migration; #62 and #66 contain 0004-based candidates; #74 restores 0004; #75 instead changes 0005's dependency to 0003. PR #52 is stacked on a separate migration branch. Do not merge these branches together by title or green status alone.

**Migration decision:** #74's 0004 migration changes both TaskClaim.task and TaskClaim.worker to PROTECT. #75 changes 0005 to depend directly on 0003 and changes only TaskClaim.task to PROTECT; it does not provide the same worker-FK protection. #62/#66 also contain 0004-based migration candidates. Compare migration operations, current model state, FK behavior, legacy rows, constraints, indexes, and fresh/disposable-legacy database results before selecting one lineage. No candidate is approved by this board for merge or production migration.

### Railway production inventory and health

The ZooTasks production environment contains only Postgres and Redis. Both services report offline, have no active/latest deployment, and have no pending environment changes. Each has a persistent volume. No web application or worker/bot service is listed. No runtime logs or variables were inspected. This is not evidence of a running 24/7 application.

### Official-source benchmark refresh

**Checked on 2026-11-26.** Each row separates an observable statement on an official public page (**evidence**) from a proposed ZooTasks response (**hypothesis**). Fees, payment methods, product availability, regional coverage and terms can change. Do not assume any listed payout route is available in Bangladesh without checking the provider and applicable law.

| Checked | Official source URL | Observable feature — evidence | ZooTasks implication — hypothesis |
|---|---|---|---|
| 2026-11-26 | [Upwork service fee](https://support.upwork.com/hc/en-us/articles/211062538-Learn-about-the-Freelancer-Service-Fee) and [payment protection](https://support.upwork.com/hc/en-us/articles/211062568-How-Upwork-protects-your-payments) | Contract fees vary; the fee is disclosed before commitment. Fixed-price milestones are funded before work and have approval/dispute handling, including an automatic release rule. | Show the exact fee and net reward before claim; show a funded state only from an authoritative payment/reserve record; publish review and dispute timing. |
| 2026-11-26 | [Fiverr payment terms](https://www.fiverr.com/legal-portal/legal-terms/payment-terms-of-service) and [earnings page](https://help.fiverr.com/hc/en-us/articles/9234443621137-Your-earnings-page) | Standard seller earnings are credited at 80% of the purchase amount; the earnings area separates available and future payments and provides transaction history. | Separate gross buyer spend, worker reward, fees, pending funds and withdrawable funds. Never imply a pending balance is paid. |
| 2026-11-26 | [Freelancer.com FAQ](https://www.freelancer.com/faq/view.php) | Milestone payments remain pending until release; disputes are available when parties cannot agree. | Use funded milestone/task proof, approval states, and a documented dispute route. |
| 2026-11-26 | [PeoplePerHour escrow](https://support.peopleperhour.com/hc/en-us/articles/17826151118097-What-is-Escrow-and-how-is-it-used) | Buyer funds are deposited before work; release follows approval, specified automatic-invoice conditions, or dispute resolution. The page distinguishes release from the later clearing period. | Keep funded, approved, released and withdrawable as separate states; disclose the applicable review and clearing rules. |
| 2026-11-26 | [Toptal screening](https://www.toptal.com/top-3-percent) | Toptal describes language/communication, skills, live screening and test-project stages; its stated process takes 3–8 weeks. | Use evidence-based skill levels and quality checks for specialist tasks. Do not copy its acceptance-rate claim or imply ZooTasks has equivalent screening. |
| 2026-11-26 | [Workana costs](https://help.workana.com/hc/en-us/articles/360040846094-How-much-does-it-cost-to-use-Workana) | The official help page distinguishes freelancer commission, a customer service cost and payment-processing cost that varies by method/country. | Show who pays each fee and calculate country/method-specific costs before confirmation. Recheck the current fee schedule before using rates in pricing. |
| 2026-11-26 | [Contra commission-free payments](https://contra.com/commission-free) and [global payments](https://contra.com/features/global-payments) | Contra advertises no freelancer commission while describing client-side processing and contract fees and several payout methods. | State the fee payer, separate processor charges from platform fees, and avoid describing the whole transaction as cost-free. |
| 2026-11-26 | [Guru SafePay](https://www.guru.com/safepay/) | Employer-funded SafePay can cover tasks, milestones, hours and bonuses; the balance is not necessarily tied to one specific task and arbitration is limited to available funds. | Show verified available funding and dispute coverage accurately. Do not call a shared balance task-specific escrow. |
| 2026-11-26 | [Airtasker service fee](https://support.airtasker.com/hc/en-us/articles/200294499-What-is-the-service-fee) and [payment guidelines](https://support.airtasker.com/hc/en-gb/articles/225553508-What-are-the-Payment-Guidelines) | The service fee is shown in the offer flow and payment history; the payment guidance describes task funding and trust-account handling. | Show the fee and net amount before acceptance and retain a transaction-level fee receipt. |
| 2026-11-26 | [Taskrabbit payment process](https://support.taskrabbit.com/hc/en-gb/articles/46260427597595-How-do-I-pay-my-Tasker) | Payment is handled through the platform after the Tasker submits an invoice; protection applies only to qualifying on-platform bookings/payments. | Keep invoices and payment status visible; explain that off-platform work is outside platform protection. |
| 2026-11-26 | [Clickworker payment methods](https://support-workplace.clickworker.com/support/solutions/articles/80000672350-what-payment-methods-are-available-) | The official page, modified 2026-03-12, lists country-dependent payment methods, weekly bill runs, minimum thresholds and account ownership/KYC requirements. | Check the member's country and supported payout method before they invest time; show thresholds, fees and expected processing separately. |
| 2026-11-26 | [Prolific reward calculator](https://www.prolific.com/calculator) | Prolific states minimum hourly rewards of $8/£6 and says its platform fee is added on top so participants receive the stated hourly rate. | Display estimated active minutes and net reward per active hour; identify whether a fee is paid by the buyer or worker. |
| 2026-11-26 | [Toloka Self-Service Agreement](https://toloka.ai/legal/self-service-agreement) | The agreement, published and effective 2026-04-22, requires project scope, quality criteria, deliverables, timelines and a rate. This is a buyer-side task specification source, not proof of worker payout terms. | Require structured task scope, measurable acceptance criteria, deadline, review rules and budget before publication. Do not infer worker payment guarantees from this agreement. |
| 2026-11-26 | [UserTesting test and payment history](https://support.usertesting.com/hc/en-us/articles/4409767959059-How-do-I-track-my-test-and-payment-history) | Test history records upload time, payment amount, scheduled payment date, rating and feedback; the support page says payments usually arrive about 14 days after a test. | Give each task a timestamped status and payment history, with expected dates clearly labelled as estimates until confirmed. |
| 2026-11-26 | [Microworkers guidelines and FAQ](https://www.microworkers.com/faq-guidelines.php) | The official page describes KYC before withdrawal, method-specific thresholds, payment schedules and sanctions for fake/copy-pasted proof. | State KYC and withdrawal rules before claim; use clear proof standards, reason-coded rejection and appeal rather than opaque quality penalties. |
| 2026-11-26 | [Linear Insights](https://linear.app/docs/insights) | Insights turns issue data into filterable analytics for project resources, cycle trends, bug-fix time and estimation. | Build an Owner dashboard with named metric definitions, date/cohort filters, trend context and data freshness. |
| 2026-11-26 | [Supabase platform audit logs](https://supabase.com/docs/guides/security/platform-audit-logs) and [Auth audit logs](https://supabase.com/docs/guides/auth/audit-logs) | Platform events identify timestamp, actor, action and target; authentication events are separately recorded. Availability and retention vary by plan/storage choice. | Keep append-only audit events with actor, action, target, outcome and safe metadata; set explicit retention and minimize personal data. |
| 2026-11-26 | [Vercel Deployment Protection](https://vercel.com/docs/deployment-protection) | Deployment URLs can be protected with Vercel authentication, passwords or trusted IPs; scope and plan availability differ. | Separate preview from production access; restrict Owner/admin previews and require review before public promotion. |
| 2026-11-26 | [Cloudflare Access policies](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/), [rate limiting](https://developers.cloudflare.com/waf/rate-limiting-rules/) and [Audit Logs v2](https://developers.cloudflare.com/logs/changelog/audit-logs/) | Access policies combine Include, Exclude and Require rules; rate limits can constrain abuse; Audit Logs v2 records actor/action/result/resource with documented retention and coverage limits. | Enforce authorization and abuse controls at runtime; audit sensitive actions and document what is and is not captured. Do not assume every read or failed request is logged. |
| 2026-11-26 | [GitHub rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) | Rulesets can require pull requests, status checks, successful deployments and other branch controls, and can restrict force pushes. | Protect main with required exact-head checks, limited bypass, and a documented release process. |
| 2026-11-26 | [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) and [Playbook](https://www.nist.gov/itl/ai-risk-management-framework/nist-ai-rmf-playbook) | NIST's voluntary framework organizes lifecycle risk work as Govern, Map, Measure and Manage. | Maintain an AI risk register with an accountable owner, use context, tests, residual risk, monitoring and rollback condition. |
| 2026-11-26 | [OWASP Agent Control Standard](https://genai.owasp.org/resource/agent-control-standard-acs/) | OWASP ACS, dated 2026-09-01, describes inspectable, traceable agents and runtime-enforced policies through middleware hooks. | Put authorization in a deterministic execution layer outside model context; scope tools/resources and bind approvals to exact operations. |
| 2026-11-26 | [OWASP AISVS](https://owasp.github.io/www-project-artificial-intelligence-security-verification-standard-aisvs-docs/) | The current official page describes AISVS 1.0, released June 2026, with 191 testable requirements across 12 chapters and verification levels 1–3. | Map applicable requirement IDs to tests and review evidence; do not claim certification or compliance merely by referencing the standard. |
| 2026-11-26 | [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/) | WCAG 2.2 is a W3C Recommendation with testable success criteria for accessible content and interaction. | Target WCAG 2.2 AA; combine automated checks with keyboard, screen-reader, mobile and low-bandwidth testing. |
| 2026-11-26 | [Amazon Mechanical Turk official closure FAQ](https://www.mturk.com/help) — discontinued-platform lesson only | Amazon states MTurk permanently closed on 2026-09-30. The page now concerns post-closure worker/requester administration. | Do not count MTurk as an active benchmark. Treat closure as a reminder to plan worker payout completion, records retention, support and orderly wind-down. |

### Bangladesh legal and payment review

This is a product-risk register, not legal advice. Obtain Bangladesh counsel and payment-provider/regulatory advice before holding funds, collecting platform fees, issuing wallet value or changing payout flows.

- [Personal Data Protection Act, 2026](https://bdlaws.minlaw.gov.bd/act-1692.html): the official text identifies Act No. 63 of 2026. It deems most provisions effective from 2025-11-06, while sections 23 and 31–35 require a later Government Gazette commencement date after the stated 18-month period. The definition of personal data includes identifiers, financial and location data. Confirm current Gazette commencement and map lawful basis, rights, controller/processor duties, security, retention and cross-border processing.
- [Cyber Security Act, 2026](https://bdlaws.minlaw.gov.bd/act-print-1710.html): use the current official text for incident handling, authorized security testing and any applicable critical-information-infrastructure obligations. Applicability depends on the actual facts and any designation; do not assume ZooTasks is designated.
- [Bangladesh Labour Act, 2006, Chapter XIII](https://bdlaws.minlaw.gov.bd/act-952/act-chapter-print-1043.html): section 175, as replaced by the Bangladesh Labour (Amendment) Act, 2026, includes self-employed and digital-platform-engaged people for that chapter's trade-union/industrial-relations purposes. Do not overread this as automatically determining worker status for every Labour Act chapter; obtain a fact-specific classification review.
- [Payment and Settlement Systems Act, 2024](https://bdlaws.minlaw.gov.bd/act-1496.html?lang=bn), especially [section 15](https://bdlaws.minlaw.gov.bd/act-1496/section-54115.html): section 15(1) restricts issuing/trading prepaid payment instruments without Bangladesh Bank approval; section 15(2) restricts operating specified platforms involving public investment, lending, storing money or financial transactions without Bangladesh Bank approval. Whether ZooTasks' task funding, wallet, reserve, payout or marketplace model falls within these provisions requires formal legal advice and, where appropriate, Bangladesh Bank clarification. Do not assume that calling an internal balance a wallet, reserve or escrow changes its legal treatment.
- [Bangladesh Bank Payment Systems Report 2025](https://www.bb.org.bd/pub/annual/psdreport/paymentreport_dec2025.pdf) and [Annual Report 2024–2025](https://www.bb.org.bd/pub/annual/anreport/ar2024-2025.pdf) describe licensed PSP/PSO roles and payment/merchant-acquiring/escrow guidance. Use an appropriately authorized bank or provider after confirming the exact product and flow.
- [NBR Income Tax Acts](https://nbr.gov.bd/regulations/acts/income-tax-acts) and official VAT materials should be reviewed for platform-fee, withholding, VAT, worker reporting and cross-border treatment. Consumer-facing fees, cancellation/refund terms and complaints also require review under the [Consumer Rights Protection Act, 2009](https://bdlaws.minlaw.gov.bd/act-print-1014.html).

### Updated product ranking and implementation order

| Rank | Work item | Measurable acceptance |
|---:|---|---|
| P0 | Choose and reconcile one task-claim migration lineage | No missing dependency; fresh database and disposable legacy copy migrate; task and worker FK semantics, constraints, indexes and historical rows independently reviewed; exact-head SG, SR and PostgreSQL gates pass. |
| P0 | Promotion reward-budget and capacity invariants | No claim unless funding and capacity reserve atomically; completed + active reservations never exceed max_workers; approved exposure never exceeds funded budget; zero duplicate credits, over-budget approvals or last-slot oversubscription in replay/concurrency tests. |
| P0 | Main release integrity | Main protected; required SG, SR and PostgreSQL checks required on exact candidate SHA; independent review recorded; missing or stale checks block release. |
| P1 | Worker net reward and time-to-earn | Before claim show gross reward, all known deductions, estimated net, active-minute estimate, eligibility, proof and review rules; measure median and P25 net reward per active hour and P50/P95 claim-to-approved-earning/payout. |
| P1 | Read-only Owner finance and task-quality panel | Every metric has source, formula, time window and freshness; dashboard reconciles to ledger with no unexplained variance; zero write endpoints and zero unauthorized financial reads/writes in negative tests. |
| P1 | Fair review and dispute flow | Reason-coded rejection, appeal and review timestamps; measure P50/P95 review time, dispute rate, appeal reversal rate and payout failure rate. |
| P2 | Owner governance | Server-verified passkeys, step-up authentication, explicit recovery/revocation, least-privilege RBAC and independent dual control for high-risk actions; all negative authorization and replay tests deny. |
| P2 | Privacy and accessibility | Data minimization, small-cohort suppression, safe audit fields, WCAG 2.2 AA review, keyboard/screen-reader/mobile and slow-network tests; retry must not duplicate submissions. |
| P3 | AI-assisted moderation/matching | Shadow mode first; deterministic runtime policy and allowlisted tools; zero unauthorized writes; measure precision/recall, false-positive appeals, cost per reviewed task and human override rate. |

**Implementation sequence:** (0) resolve release/migration and payment-law gates; (1) define metrics and build sanitized read-only queries; (2) improve public/member task reward, fee, time and status disclosures using authoritative existing data; (3) complete the existing #57 read-only Owner dashboard proposal after its checks and authorization review; (4) implement funding/capacity state transitions only after written policy and legal approval; (5) add passkeys/RBAC/dual control; (6) run AI in shadow mode before any limited, human-approved action.

The previously discussed 15% platform-fee pool remains an unvalidated allocation proposal: 10% proposed for the Owner account and 5% for development/AI/operating costs. It is not net profit and is not a profitability guarantee. Validate the denominator, fee payer, provider/payout costs, refunds, chargebacks, taxes, support, fraud, hosting and AI costs first. Never reduce a worker's accepted reward after claim.

### Run boundary

This update changes only this research document on the existing Draft PR #56 feature branch. It does not change application code, permissions, secrets, wallet/payout/reward-budget logic or migrations. No workflow was manually dispatched or rerun; any new CI is automatic and must be checked against the new exact PR head. No merge, production migration, deployment or live-data access was performed.



## Research board run — 2026-11-27

**Review date:** 2026-11-27. Public source pages were checked on this date. The page publication/update date is recorded where the page displayed one. “Evidence” below means the public page states the feature; “hypothesis” means the proposed ZooTasks application and must be tested against real users, legal advice and actual unit costs.

### Current repository and release evidence

Main remains at **aa548d148d36df0c8ed2af3d58d8e1f0d8e38512**. GitHub reports the default branch as unprotected, with required status checks disabled. The exact-main-head workflow inventory returned 11 PR-triggered runs: ten Security Review failures and one Security Gate failure; no PostgreSQL Financial Verification run was returned for this SHA. Old green PR checks do not establish main readiness.

The requested issues #43, #45, #46, #48 and #54 are all open:

- #43 — promotion reward must be bounded by funded budget; claim-time capacity and approved payout accounting are currently separate.
- #45 — promotion reservation/completion reconciliation; approval, rejection, replay and last-slot concurrency remain explicit gates.
- #46 — AI-agent authority boundary; the policy executor must authorize independently of model output.
- #48 — primary Owner device; device identity must not replace per-action server authorization or dual control.
- #54 — evidence-led UX work; inspect existing homepage and dashboard PRs before proposing another change.

| PR | Exact head SHA | Base branch (recorded base SHA) | State | Exact-head workflow evidence |
|---|---|---|---|---|
| #52 | b14aece21769fc7c3782e9326b3a0fc5213730b4 | fix/restore-task-claim-migration-20261009 (dd5c3b9d25af27306069651682348bb98388b238) | Open, Draft, unmerged | Security Gate passed; Security Review passed; PostgreSQL Financial Verification passed |
| #53 | 4d5b5e58495263064c71dea40911bc4b8403732c | security/full-integrated-security-board-20261007 (841b65cbb6ef51b563537d49f809e58830e70104) | Open, Draft, unmerged | Security Review passed; Promotion PostgreSQL Regression passed; full Security Gate and full PostgreSQL Financial Verification not present on this head |
| #55 | a33432cb40ced36ad152a7a31e917c80953b70ce | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open, Draft, unmerged | Security Gate failed; Security Review failed; PostgreSQL Financial Verification failed |
| #56 | c41e44faf3ce700ce10ccdb0a5921d223d15abe5 | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open, Draft, unmerged | Security Gate failed; Security Review failed; PostgreSQL Financial Verification failed |
| #75 | c935b5cd06167890aa8849c4cc378ca06ad64747 | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open, Draft, unmerged | Security Gate passed; Security Review passed; PostgreSQL Financial Verification passed |
| #77 | 96d10046e0eaeb8a6b7895695b51f7841badcce9 | security/multi-provider-review-base-20261108 (550a8aede970812e3dc2ae8f1e9076f70f95a0ef) | Open, Draft, unmerged | Security Gate passed; Security Review passed; PostgreSQL Financial Verification passed |

**Stacked-base and related-PR notes**

- #53 is stacked directly on #41's head SHA 841b65cbb6ef51b563537d49f809e58830e70104. #41 itself is based on main and has Security Gate and Security Review failures; its PostgreSQL check passed. #53's one promotion-specific passing run is not a substitute for the three release gates.
- #52 is based on a separate migration branch. A branch comparison reports that base branch as diverged from main (216 commits ahead and one behind); the comparison response did not expose the current branch-tip SHA. The base SHA recorded in #52 metadata is not main.
- #77 is stacked on a separate authentication review branch. Its base branch compares as 28 commits ahead of main and zero behind; the PR's recorded base SHA is 550a8aede970812e3dc2ae8f1e9076f70f95a0ef. Recheck the actual base tip and rerun all required gates on the updated merge candidate before considering it.
- Related open PRs already cover the same work: #57 changes only the Owner dashboard template; #55, #71 and #73 overlap the homepage template/CSS; #62 and #66 are green migration/security candidates; #74 restores the missing task-claim migration but its Security Gate and Security Review failed. Do not create duplicate homepage, Owner-dashboard or migration PRs.
- #75 is the only requested PR with all three named release workflows returned as passing on its exact head. It remains Draft and requires independent migration, dependency and financial-code review. Green checks alone do not approve it.

### Current main code facts that affect product design

The public main-branch files were inspected; no .env files, credentials, customer records, financial records, private logs or CI log artifacts were read.

- Task has reward, max_workers and completed_workers. TaskClaim has claimed/submitted/approved/rejected states and a unique task/worker constraint. Its task and worker foreign keys still use cascade deletion on main.
- The task claim view locks the Task row but increments completed_workers when the claim is created, before proof submission or approval. This makes the displayed completion count a claim count, not an approved-work count.
- Promotion has reward, budget, max_workers and completed_workers but no reserved_workers field. The claim path also increments completed_workers at claim time. The issue #43/#45 invariants remain unresolved on main.
- WalletTransaction links to task claims, promotion claims and withdrawal requests. WithdrawalRequest includes bank account, bank name and account-holder fields. These must never appear in a general analytics response or broad Owner export.
- The main homepage labels static sample cards “Live task activity” and shows sample rewards without an illustrative label. Existing PR #55 changes this to “Example task cards” and adds an explanatory note; it is the existing fix, so no duplicate was created.
- Existing PR #57 is a template-only redesign. It labels totals as recorded wallet activity and says the page is read-only, but its changed-file list contains no query/view implementation. It does not yet establish metric definitions, source freshness, authorization or ledger reconciliation.

### Railway production inventory and health

The ZooTasks production environment currently contains PostgreSQL and Redis resources with persistent volumes. The inventory marks the service resources live, but the environment health endpoint reports both services offline, with no active deployments and no replicas running. No web application or worker/bot service was returned. There is no staged deployment work. Resource existence is not proof of a running service or 24/7 operation.

### Official-source benchmark register — checked 2026-11-28

The source URL and checked date are recorded for every row. A source's own publication/update date is stated where the page exposes one. “Evidence” describes only what the cited official page says; the ZooTasks implication is a hypothesis to test. Country, plan and account-specific rules must be checked before implementation.

| # | Platform / official source | Source date or freshness | Observable feature — evidence | ZooTasks implication — hypothesis |
|---:|---|---|---|---|
| 1 | [Upwork — freelancer service fee](https://support.upwork.com/hc/en-us/articles/211062538-Learn-about-the-Freelancer-Service-Fee) | Checked 2026-11-28; page has no revision date in the retrieved view | The fee can range from 0% to 15% per contract, is shown before acceptance and is fixed once the contract begins; a net-pay calculator is provided | Freeze the disclosed fee for each accepted task and show net reward before claim |
| 2 | [Fiverr — earnings page](https://help.fiverr.com/hc/en-us/articles/9234443621137-Your-earnings-page) | Checked 2026-11-28; page has no revision date in the retrieved view | The earnings page shows available balance, future payments, withdrawals, transaction history and financial documents; it says order earnings are 80% before taxes | Separate gross, deductions, pending, available and withdrawable amounts in the member ledger |
| 3 | [Freelancer.com — fees and charges](https://www.freelancer.com/feesandcharges) | Checked 2026-11-28; live fee page | Fees vary by project/payment type; contest posters fund the total prize at posting; milestone payments remain until release, refund or dispute resolution | Do not label a task funded until the required amount is verified; show the fee payer and milestone/funding state |
| 4 | [PeoplePerHour — freelancer commission fees](https://support.peopleperhour.com/hc/en-us/articles/205218337-Freelancer-commission-fees) | Official page dated 2021-12-08; checked 2026-11-28 | The page describes buyer-relationship commission tiers and a monthly net effective fee statement; its numeric rates are old and are not treated as current | Consider relationship-based pricing only after rechecking current terms and modeling ZooTasks' costs |
| 5 | [Toptal — screening process](https://www.toptal.com/top-3-percent) | Checked 2026-11-28; page has no revision date in the retrieved view | Describes language/communication, skill, live-screening and test-project stages; the page reports a 3–8 week process and fewer than 3% accepted | Offer optional, task-relevant skill verification; do not impose a long screening path on every microtask |
| 6 | [Workana — commission calculation](https://help.workana.com/hc/en-us/articles/360041235874-How-is-the-commission-calculated-at-Workana) | Official page updated 2026-09-17; checked 2026-11-28 | Describes a client service cost and a freelancer commission tiered by cumulative payments with the same client | Show buyer and worker fees separately; test repeat-client pricing only after margin and legal review |
| 7 | [Contra — fees overview](https://help.contra.com/en/articles/9322934-fees-overview) | Official help page published about three months before this check; checked 2026-11-28 | Separates payment-processor card fees from Contra fees and lists ACH processing with a cap for eligible clients | Keep processor, FX, payout and platform fees as separate line items in quotes and receipts |
| 8 | [Guru — SafePay](https://www.guru.com/safepay/) | Checked 2026-11-28; page has no revision date in the retrieved view | Employer funds SafePay before work; funds can be released after review or enter arbitration, and the shared balance is not tied to one specific task | Keep task/campaign allocation in ZooTasks' own ledger; do not describe a pooled balance as task-specific escrow |
| 9 | [Airtasker — service fee](https://support.airtasker.com/hc/en-us/articles/200294499-What-is-the-service-fee) | Official page dated 2025-01-15; checked 2026-11-28 | Describes a tier-based tasker service fee and says the fee breakdown appears before an offer and in payment history | Display the exact fee before a worker commits and preserve the same calculation in the receipt |
| 10 | [Taskrabbit — Trust & Support Fee](https://support.taskrabbit.com/hc/en-us/articles/46260504648731-What-s-the-Taskrabbit-Trust-Support-Fee) | Checked 2026-11-28; page has no revision date in the retrieved view | The fee is shown as a separate invoice item and does not change what the Tasker is paid; expenses and tips are treated separately | Identify who pays each fee and keep buyer-side service charges separate from worker reward |
| 11 | [Clickworker — payment methods](https://support-workplace.clickworker.com/support/solutions/articles/80000672350-what-payment-methods-are-available-) and [payment process](https://support-workplace.clickworker.com/support/solutions/articles/80000672346-what-payment-options-do-i-have-) | Pages updated 2026-03-12 and 2026-03-13; checked 2026-11-28 | Weekly bill runs, method-specific thresholds and tax/payment-profile prerequisites; some work is credited after client acceptance | Show country-specific payout availability, payable threshold and pending-versus-payable state before work starts |
| 12 | [Prolific — underpaying studies](https://participant-help.prolific.com/en/articles/445043-underpaying-studies) | Official page dated 2026-07-28; checked 2026-11-28 | States a minimum hourly reward and recommends a higher rate; effective hourly pay is assessed using median actual completion time, not only the researcher's estimate | Compare estimated duration with measured median duration and flag consistently underpaid task types |
| 13 | [Toloka — user agreement](https://toloka.ai/tolokers/user-agreement-january-2025) | Terms dated 2025-01-08; checked 2026-11-28 | Describes acceptance-based payment crediting, a stated up-to-30-day crediting window and a limited resubmission route for rejected work | Publish review windows, reasons and appeal deadlines; verify the current agreement before relying on exact timing |
| 14 | [UserTesting — payment timing](https://support.usertesting.com/hc/en-us/articles/4405125498003-Where-s-my-payment) and [test/payment history](https://support.usertesting.com/hc/en-us/articles/4409767959059-How-do-I-track-my-test-and-payment-history) | Payment article dated 2025-04-23; checked 2026-11-28 | Says test payments usually arrive 14 days after completion and test history shows amount, scheduled date, status and upload time | Give each task a payment timeline and measure claim-to-approval and approval-to-payout delays |
| 15 | [Microworkers — worker FAQ](https://www.microworkers.com/faq.php) | Checked 2026-11-28; page has no revision date in the retrieved view | Describes a withdrawal threshold, KYC before withdrawal and country-dependent payment methods | Show the actual method, KYC state, threshold and fee for the member's country; do not assume Bangladesh availability |
| 16 | [Linear — audit log](https://linear.app/docs/audit-log) | Checked 2026-11-28; page describes current Enterprise-plan availability | Records workspace events for 90 days; only workspace owners can access the log; filters and API queries are supported | Build a role-gated audit view with explicit retention, actor/action filters and export auditing |
| 17 | [Supabase — Platform Audit Logs](https://supabase.com/docs/guides/security/platform-audit-logs) and [Auth Audit Logs](https://supabase.com/docs/guides/auth/audit-logs) | Auth page updated 2026-10-31; checked 2026-11-28 | Platform events include timestamp, actor, action and target; Auth logs capture sign-in, sign-up, password and token events; retention depends on plan | Keep append-only, privacy-minimized business/security events and separate authentication events |
| 18 | [Vercel — Deployment Protection](https://vercel.com/docs/deployment-protection) | Page updated 2026-01-07; checked 2026-11-28 | Controls access to preview and production deployment URLs through plan-dependent protection scopes and methods | Protect preview environments and Owner interfaces; treat staging access and production release approval separately |
| 19 | [Cloudflare — Access policy management](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/policy-management/) and [policy rules](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/) | Policy-management page updated 2026-11-02; policy overview updated 2026-11-17; checked 2026-11-28 | Policies define actions, rules, selectors, values and session duration; independent MFA and policy testing are available | Use identity-aware access, step-up checks and deny-by-default policy tests for privileged surfaces |
| 20 | [GitHub — ruleset rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) | Checked 2026-11-28; live documentation | Supports required status checks and strict/loose up-to-date behavior; expected check source can be constrained | Protect main with required Security Gate, Security Review and PostgreSQL checks on the current head |
| 21 | [NIST — AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) | AI RMF 1.0 released 2023-01-26; page checked 2026-11-28 | Voluntary lifecycle framework organized around Govern, Map, Measure and Manage; NIST says AI RMF 1.0 is being revised and notes a 2026 profile concept note | Maintain an AI risk register, named owners, impact measures, monitoring and versioned controls; recheck the framework during design reviews |
| 22 | [OWASP Agent Control Standard](https://owaspacs.org/docs/acs/) and [instrumentation overview](https://owaspacs.org/docs/spec/instrument/) | Specification namespace v0.1.0; reference release 0.1.5; checked 2026-11-28 | A separate Guardian receives signed runtime step/tool requests and returns allow, deny, modify, ask or defer; the standard defines trace/inspect profiles. Official pages also document differing failure-posture text and implementation coverage | Put deterministic authorization outside the model; configure deny/refuse on Guardian failure, bind approvals to exact parameters and test every tool path |
| 23 | [OWASP AISVS project page](https://owasp.org/projects/artificial-intelligence-security-verification-standard-aisvs-docs) | Checked 2026-11-28; project page says 1.0 is latest stable and 1.01 is in development | Provides testable AI security requirements and three verification levels; the project page recommends Level 2 for most production systems | Pin the exact stable version and map production AI controls to testable requirements; do not claim 1.01 is stable |

**Discontinued-platform lesson — not an active benchmark:** [Amazon Mechanical Turk's official closure FAQ](https://www.mturk.com/help) states that the service permanently closed on 2026-09-30. The FAQ was updated 2026-11-12; workers have until 2026-11-30 to verify payment preferences, requester prepaid balances are due for refund by 2026-11-30, and transaction history remains available until 2027-01-28. Do not compare MTurk as an operating competitor. The lesson for ZooTasks is to plan a controlled wind-down, pending-work decisions, worker payout completion, buyer refunds, record retention and post-closure support.


### Updated product and security priorities

| Rank | Work | Measurable acceptance |
|---:|---|---|
| P0 | One reviewed task-claim migration lineage | Fresh database and disposable legacy copy both migrate; task/worker FK protection and historical claims verified; no missing dependency; exact-head SG, SR and PostgreSQL checks pass |
| P0 | Funded reward and capacity invariant | Active reserved reward plus approved reward exposure never exceeds verified available campaign funding; reserved slots plus completed slots never exceed max_workers; concurrency/replay tests produce zero over-budget approvals, duplicate credits and last-slot oversubscription |
| P0 | Main release gates | Main protected; SG, SR and PostgreSQL Financial Verification required; strict up-to-date checks; stale, missing, skipped-without-policy or failed gates block merge |
| P1 | Worker reward/time disclosure | Before claim, show gross reward, each known fee, estimated net, estimated active minutes, proof, eligibility and review window; compare actual median and P95 time-to-earn by task type |
| P1 | Read-only Owner finance panel | Metric source, formula, window and freshness visible; reconciles to ledger; role-scoped aggregate only; zero wallet/payout write endpoints and zero unauthorized reads |
| P1 | Task quality and dispute measurement | Track submission completeness, approval/rejection reasons, review P50/P95, dispute rate, appeal reversal, fraud loss and payout failure; suppress small cohorts |
| P2 | Owner governance | Passkey user verification, step-up for sensitive reads/exports, RBAC, explicit recovery/revocation, independent dual control and replay-negative tests |
| P2 | Privacy and accessibility | WCAG 2.2 AA audit, keyboard/screen-reader/mobile review, low-bandwidth test, data minimization and retention schedule; no sensitive data in analytics exports |
| P3 | AI policy enforcement | Shadow mode first; Guardian/policy decision before tool execution; allowlisted tools; zero direct AI writes to wallets, payouts, reward budgets, privileged access or production migrations |

**Unit-economics rule:** report platform-fee revenue, payment-processing cost, payout cost, refunds, chargebacks, fraud loss, tax, support, hosting and AI cost separately. Contribution margin is revenue less attributable costs; accounting net profit is a separate measure. The 15% pool remains only a proposal to validate. The 10% Owner and 5% development/AI/operating split is not net profit and does not prove profitability. Define the fee payer, fee base, refund behavior, taxes and all variable costs before any public fee promise.

**Owner-panel rule:** begin read-only. Use least-privilege roles for finance, support, analyst, security and Owner. Show aggregates with freshness and reconciliation status; never expose bank details, account-holder data, raw proof, secrets or unredacted audit payloads. Keep an append-only audit event for every privileged read/export and every proposed/approved action. High-risk actions require passkey step-up and independent dual approval.

**Financial-state rule:** a claim reserves one slot and the associated reward exposure atomically. Submission keeps the reservation. Approval converts the reservation into a completed/approved payout exactly once. Rejection, expiry or cancellation releases the reservation exactly once. Enforce the state transition under a row lock or equivalent serializable mechanism, with database constraints, idempotency keys and replay/concurrency tests. Do not change live wallet, payout or reward-budget behavior until the business meaning of budget and all legacy reconciliation cases are approved and tested.

### Bangladesh law and standards — current-source correction

This section is a product-risk register, not legal advice.

- [Payment and Settlement Systems Act, 2024, section 4](https://bdlaws.minlaw.gov.bd/act-1496/section-54104.html) restricts operating payment systems or providing payment services without the applicable Bangladesh Bank approval/licence. [Section 15](https://bdlaws.minlaw.gov.bd/act-1496/section-54115.html) separately addresses prepaid payment instruments and online/offline platforms involving public investment, lending, storing money or financial transactions. [Section 14](https://bdlaws.minlaw.gov.bd/act-1496/section-54114.html) requires advance fee disclosure by relevant payment-system participants/providers. The Act's general provisions became effective 2024-12-31, subject to the stated earlier commencement of sections 18(4) and 31. Whether ZooTasks' exact task funding, balance, reserve and payout design falls within these provisions requires Bangladesh counsel and, where appropriate, Bangladesh Bank clarification.
- [Personal Data Protection Act, 2026](https://bdlaws.minlaw.gov.bd/act-print-1692.html), Act No. 63 of 2026, deems most provisions effective from 2025-11-06. Sections 23 and 31–35 require a later Gazette commencement date after the stated 18-month period. The Act includes lawful-basis, security, retention, accountability and cross-border data provisions. Map worker identity, financial, location, proof and device data to purpose, access, retention and transfer controls.
- [Bangladesh Labour (Amendment) Act, 2026, section 32](https://bdlaws.minlaw.gov.bd/act-print-1672/section-print-58581.html) replaces Labour Act section 175. Its inclusion of self-employed and digital-platform-engaged people is expressly for Chapter XIII, concerning trade unions and industrial relations. Do not treat section 175 alone as deciding classification for every Labour Act chapter or every ZooTasks relationship.
- [Cyber Security Act, 2026](https://bdlaws.minlaw.gov.bd/act-1710.html) is the current official cyber-law source found for this review. Security testing must be authorized, scoped and documented; do not assume ZooTasks is designated critical information infrastructure.
- [NBR Income Tax Acts](https://nbr.gov.bd/regulations/acts/income-tax-acts/eng) and [Finance Act 2026](https://nbr.gov.bd/regulations/acts/finance-acts/eng) should be reviewed with a Bangladesh tax adviser for platform fees, withholding, VAT, worker reporting and cross-border payments. The authentic English text of the Income Tax Act and VAT Act is available from NBR; where Bangla and English texts conflict, confirm the controlling text and current amendments with counsel.

### Run boundary — 2026-11-27

This research refresh changes only this Markdown document on the existing PR #56 research branch. It does not change application code, secrets, permissions, financial records, wallet/payout/reward-budget logic or migrations. The new commit, if accepted by GitHub, will trigger only normal automatic PR workflows; none are manually dispatched or rerun. PR #56 remains Draft and unmerged. No production migration, deployment or live financial-data access is authorized or performed.


### Dependency-advisory review — corrected 2026-11-28

The earlier note overstated the affected range for CVE-2026-106454. This correction uses the current upstream Twisted security listing, the NIST NVD record and the separate October 2026 Twisted advisory.

- [Twisted's official security page](https://github.com/twisted/twisted/security/advisories) now lists GHSA-8pqf-f4m5-798g as “Twisted <= 25.5.0: IMAP wildcardToRegexp() ReDoS”. [NVD's CVE-2026-106454 record](https://nvd.nist.gov/vuln/detail/cve-2026-106454), with GitHub as the CNA source, also lists affected versions as <=25.5.0 and references upstream fix commit [2f8a3c2](https://github.com/twisted/twisted/commit/2f8a3c29246f4eb324690e06a9767a11dc4aec9f). PR #53's workflow checks that the installed Twisted is exactly 26.4.0 and greater than 25.5.0 before it runs `pip-audit --ignore-vuln CVE-2026-106454`. For this specific CVE, that version guard matches the current published affected range. Keep the guard in the same job and test its fail-closed behavior; do not turn the ignore into a broad dependency exception.
- A separate advisory, [GHSA-2qrf-pqgx-qh9v / CVE-2026-115774](https://github.com/advisories/GHSA-2qrf-pqgx-qh9v), was published 2026-10-22. It describes an IMAP SEARCH negative-literal-size denial of service, lists Twisted versions <=26.4.0 as affected and 26.10.0rc1 as patched. PR #53's exact expected version, 26.4.0, is inside this separate affected range. Its exact-head Security Review runs were on 2026-10-18 and 2026-10-20, before this advisory was published. Those earlier passes cannot prove the current dependency tree is safe against the new advisory. Keep PR #53 blocked until a current dependency review verifies that the installed Twisted version is patched and the audit tool's advisory data includes this CVE.
- PR #75's exact-head diff pins `Twisted==26.10.0` and `pillow==13.0.0`. [PyPI's Twisted 26.10.0 release record](https://pypi.org/project/Twisted/26.10.0/) shows the release uploaded 2026-10-30 with provenance; this is later than the 26.10.0rc1 patched version listed for CVE-2026-115774. [PyPI's Pillow 13.0.0 record](https://pypi.org/project/pillow/13.0.0/) shows a release uploaded 2026-10-16 with provenance. These records establish that the pinned versions were published; compatibility, transitive dependency resolution and the complete current advisory set still need review.
- [NVD's CVE-2026-106454 record](https://nvd.nist.gov/vuln/detail/cve-2026-106454) and the upstream security page agree on the <=25.5.0 range. Do not rely on an old OSV range mismatch or a blanket `pip-audit` suppression. Recheck upstream advisories and the installed dependency tree whenever the lock/pin changes.

**Disposition:** the earlier statement that CVE-2026-106454 affects Twisted 26.4.0 is withdrawn. PR #53's guard is supported for that one CVE, but Twisted 26.4.0 is affected by the separate CVE-2026-115774 advisory. PR #53 still lacks full Security Gate and PostgreSQL Financial Verification runs. PR #75's 26.10.0 pin has stronger published-version evidence and three exact-head checks passed, but its migration/security changes still require independent review. No dependency or application code was changed by this research note.


### Repository, release-gate and Railway refresh — 2026-11-28

This section records public repository metadata and source code only. No secrets, environment files, customer/worker records, financial records or private logs were read.

#### Main branch

- Default branch: `main`.
- Exact main head: `aa548d148d36df0c8ed2af3d58d8e1f0d8e38512`.
- Branch protection: disabled; GitHub reports `protected=false` and no required status-check contexts.
- Exact-main Actions metadata for this SHA: 11 runs, all failed — 10 Security Review runs and one Security Gate run. No PostgreSQL Financial Verification run was returned.
- The latest main commit is not a release gate. A green PR on another SHA does not prove this main SHA is safe.

#### Requested open issues

Issues [#43](https://github.com/Rafiqual69/Zootasks/issues/43), [#45](https://github.com/Rafiqual69/Zootasks/issues/45), [#46](https://github.com/Rafiqual69/Zootasks/issues/46), [#48](https://github.com/Rafiqual69/Zootasks/issues/48) and [#54](https://github.com/Rafiqual69/Zootasks/issues/54) were all Open when checked 2026-11-28. Their scopes remain promotion funding/capacity, workflow reconciliation, AI authority, primary Owner device security and evidence-led website UX.

#### Exact-head PR audit

All PRs below were Open, Draft and unmerged when checked 2026-11-28. Workflow results are only for the exact head SHA shown. Repeated runs of the same workflow are counted once when describing unique gates.

| PR | Exact head SHA | Base branch (base SHA where relevant) | Exact-head workflow runs |
|---:|---|---|---|
| [#41](https://github.com/Rafiqual69/Zootasks/pull/41) | `841b65cbb6ef51b563537d49f809e58830e70104` | `main` | Security Gate failed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/39055731591)); Security Review failed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/39377004933)); PostgreSQL Financial Verification passed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/39055731605)) |
| [#52](https://github.com/Rafiqual69/Zootasks/pull/52) | `b14aece21769fc7c3782e9326b3a0fc5213730b4` | `fix/restore-task-claim-migration-20261009` @ `dd5c3b9d25af27306069651682348bb98388b238` | Security Gate passed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/39065416499)); Security Review passed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/39065416663)); PostgreSQL Financial Verification passed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/39065416559)) |
| [#53](https://github.com/Rafiqual69/Zootasks/pull/53) | `4d5b5e58495263064c71dea40911bc4b8403732c` | `security/full-integrated-security-board-20261007` @ PR #41 head `841b65cbb6ef51b563537d49f809e58830e70104` | Security Review passed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/39146130309)); Promotion PostgreSQL Regression passed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/39146133710)); full Security Gate and full PostgreSQL Financial Verification are missing |
| [#55](https://github.com/Rafiqual69/Zootasks/pull/55) | `a33432cb40ced36ad152a7a31e917c80953b70ce` | `main` @ `aa548d148d36df0c8ed2af3d58d8e1f0d8e38512` | Security Gate failed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/39147130401)); Security Review failed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/39147130469)); PostgreSQL Financial Verification failed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/39147130476)) |
| [#56](https://github.com/Rafiqual69/Zootasks/pull/56) | `a6f10dfb2139e1319870d66dc4d2aa04b916a97e` | `main` @ `aa548d148d36df0c8ed2af3d58d8e1f0d8e38512` | Security Gate queued ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/46098576097)); Security Review queued ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/46098575997)); PostgreSQL Financial Verification queued ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/46098576070)). This is the pre-update head; the documentation commit below creates a new head. |
| [#57](https://github.com/Rafiqual69/Zootasks/pull/57) | `3a5c3f0cc0425fb06666ab075fef69da1f6ee96e` | `main` | Security Review failed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/39148226226)); Security Gate failed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/39148226265)); PostgreSQL Financial Verification failed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/39148226231)) |
| [#62](https://github.com/Rafiqual69/Zootasks/pull/62) | `be7de84d525b4c44012f6102c9d4968a9a42aaec` | `main` | Security Gate passed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/39477083819)); Security Review passed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/39477083798)); PostgreSQL Financial Verification passed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/39477083843)) |
| [#66](https://github.com/Rafiqual69/Zootasks/pull/66) | `e7e4b3eacd39aa0b6146354ac2545c491fa25934` | `main` | Security Gate passed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/40171915855)); Security Review passed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/40171915862)); PostgreSQL Financial Verification passed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/40011291839)) |
| [#71](https://github.com/Rafiqual69/Zootasks/pull/71) | `4a09b2aa032e7c33eaa336be2dc5cc9fdeb93994` | `main` | Security Gate failed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/40271645126)); Security Review failed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/40271645136)); PostgreSQL Financial Verification failed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/40271645139)) |
| [#74](https://github.com/Rafiqual69/Zootasks/pull/74) | `655d4476bb24161cd0724232271734140323c91d` | `main` | PostgreSQL Financial Verification passed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/40273069238)); Security Gate failed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/40273069246)); Security Review failed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/40273069281)) |
| [#75](https://github.com/Rafiqual69/Zootasks/pull/75) | `c935b5cd06167890aa8849c4cc378ca06ad64747` | `main` | Security Gate passed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/41617278377)); Security Review passed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/41617278184)); PostgreSQL Financial Verification passed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/41617278403)) |
| [#77](https://github.com/Rafiqual69/Zootasks/pull/77) | `96d10046e0eaeb8a6b7895695b51f7841badcce9` | `security/multi-provider-review-base-20261108` @ `550a8aede970812e3dc2ae8f1e9076f70f95a0ef` | Security Review passed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/42505995213)); PostgreSQL Financial Verification passed ([run](https://github.com/Rafiqual69/Zootasks/actions/runs/42505995188)); Security Gate is missing |

#### Stacked bases and duplicate scope

- PR #52 is based on `fix/restore-task-claim-migration-20261009`; that base is 216 commits ahead and one behind main. It is not an independent main-based candidate.
- PR #53 is based on PR #41's exact head; its base branch is 305 commits ahead and one behind main. It is stacked and lacks two full release gates.
- PR #77 is based on a branch 27 commits ahead of main. It has no Security Gate run on its current head.
- PRs #62, #66, #74 and #75 all touch migration/dependency/security surfaces. Their changes must be reconciled before selecting a single migration candidate.
- PRs #55 and #71 both change the public homepage. PR #57 already contains the read-only Owner finance dashboard template. Do not create duplicate work without reviewing these existing diffs.

#### Main-branch code evidence

Read-only source inspection of the current main SHA found:

- `backend/tasks/models.py`: Task has `max_workers` and `completed_workers`; TaskClaim task and worker foreign keys use CASCADE. No task reservation counter is present.
- `backend/tasks/views.py`: claim uses `select_for_update()`, then increments `completed_workers` at claim time. This is not an approved-completion count.
- `backend/promotions/models.py`: Promotion has `budget`, `max_workers` and `completed_workers`, but no `reserved_workers` field.
- `backend/promotions/views.py`: starting a promotion creates a claim and increments `completed_workers` at claim time. This does not prove that the work was approved or that its reward is funded.
- `backend/wallet/views.py`: the member wallet summary separates balance and reserved balance; withdrawal requests reserve balance. This is source-code inspection only, not a review of live balances or customer records.

Do not interpret task/promotion `completed_workers` as approved work. The current main code does not establish the proposed reserved-plus-approved budget/capacity invariant.

#### Railway production inventory and health

The Railway project has one production environment. Redis and PostgreSQL service resources exist and each has a persistent volume. The inventory marks both service resources live, but the health endpoint reports both Offline, with no active deployment, no running replica and no latest deployment. No web application or worker/bot service was returned. There is no staged change. Resource existence is not proof of a running service or 24/7 operation.

#### Current release disposition

- No merge or deployment is approved.
- Keep security gates fail-closed. A missing Security Gate on #53 or #77 is not a pass.
- Resolve the migration graph before any migration PR is selected.
- Specify and test the promotion budget/capacity state machine before changing live financial behavior.
- Protect main and require current-head Security Gate, Security Review and PostgreSQL Financial Verification; no stale or missing result can satisfy a release gate.

### Run boundary — 2026-11-28

This refresh updates only this Markdown document on the existing non-default PR #56 branch. It does not change application code, credentials, permissions, financial records, wallet/payout/reward-budget behavior or migrations. GitHub's normal PR workflows may run automatically after the documentation commit; none are manually dispatched or rerun. PR #56 remains Draft and unmerged. No production migration, deployment or live financial-data access was performed.


---

## Research board refresh — 2026-11-29

This refresh records public repository metadata, current source checks, and product/security implications. It contains no secrets, credentials, personal records, customer records, financial records, private logs, or deployment artifacts. CI results below are metadata only; no CI logs were opened.

### 1. Current repository and deployment snapshot

- Repository: Rafiqual69/Zootasks
- Default branch: main
- Current main head: aa548d148d36df0c8ed2af3d58d8e1f0d8e38512
- GitHub branch metadata reports main as unprotected. The repository rulesets endpoint returned an empty list.
- The exact main SHA has 11 associated workflow runs. Only one is a push event on branch main: ZooTasks Security Gate failed, run 37483388868. The other 10 are push events on PR branch names that happen to point at the same SHA; they are not main-branch Security Review or PostgreSQL release checks. No full Security Review or PostgreSQL Financial Verification run is recorded for the main branch event.
- Railway production contains only Redis and Postgres service definitions. Both service definitions and their 500 MB volumes are present, but the production environment status reports both services offline. Neither has a latest deployment or public domain; all five listed deployments are removed. No web, worker, or bot service is present.
- The current Procfile has a release command that runs manage.py migrate. A future Railway release could therefore execute production migrations automatically. Do not deploy until migration approval and a separate production release gate are in place.
- The current Procfile and Dockerfile start Gunicorn WSGI. They do not start Daphne. The current requirements file does not list python-dotenv or python-telegram-bot, while run_bot.py imports dotenv and telegram. This is a fresh-install bot dependency gap, not a tested runtime failure. Do not activate the bot until its dependency and service design are reviewed.

Main-branch code findings:

1. Task and promotion models count completed_workers at claim time. Main has no reserved_workers field on either model. Task rejection changes claim status but does not release the task's completed_workers count or reopen capacity.
2. Main Promotion approval does not lock the Promotion row and does not check cumulative payouts against Promotion.budget. It credits WorkerProfile.balance and creates a WalletTransaction in the same transaction, but the promotion budget is not enforced.
3. Main TaskClaim.task and TaskClaim.worker use CASCADE. WalletTransaction claim references use SET_NULL, but WalletTransaction.user uses CASCADE. Hard deletion of an account could therefore remove financial history in some cases. Prefer a reviewed retention/anonymization process over hard deletion.
4. Main migration 0005_alter_taskclaim_task.py depends on migration 0004_alter_taskclaim_task_alter_taskclaim_worker.py, which is absent from the main tree.
5. WorkerProfile balance fields are cached alongside WalletTransaction rows. The Owner panel must reconcile both and must not present cached balances as an independent source of truth.

PR #53's promotion branch improves the main-path findings by adding reserved_workers, row locks, and an approval-time budget check. Its approval flow still checks budget only when approving; it does not reserve the reward budget when a worker claims a slot. A task can therefore reserve more potential reward than the campaign budget can cover. The required invariant is:

approved payouts + reserved payouts <= verified funded budget

The capacity invariant is:

approved slots + reserved slots <= max workers

Approval must convert a reservation into an approved payout exactly once. Rejection, expiry, and cancellation must release the matching reservation exactly once. A duplicate approval must not credit twice. These are design requirements, not claims that the current branch already satisfies them.

### 2. Open issue status

| Issue | State | Current review focus |
|---|---|---|
| [#43](https://github.com/Rafiqual69/Zootasks/issues/43) | Open | Promotion reward must be bounded by budget; reserve funding before claims |
| [#45](https://github.com/Rafiqual69/Zootasks/issues/45) | Open | Promotion reservation/completion reconciliation, approval lock, rejection release, replay and last-slot tests |
| [#46](https://github.com/Rafiqual69/Zootasks/issues/46) | Open | AI authority boundary, exact-action approvals, least privilege and fail-closed policy |
| [#48](https://github.com/Rafiqual69/Zootasks/issues/48) | Open | Single primary Owner device, passkey verification, server-side authorization and dual control |
| [#54](https://github.com/Rafiqual69/Zootasks/issues/54) | Open | Evidence-led public/member UX, fee transparency and trust signals |

### 3. Important open PRs — exact-head workflow metadata

All PRs below remain open and unmerged. They are Draft except #47, which is open and not Draft. Workflow names are abbreviated as SG = ZooTasks Security Gate, SR = Security Review (Protected Branches), PG = ZooTasks PostgreSQL Financial Verification. Run links point to metadata pages; logs were not read.

| PR | Exact head SHA | Base branch (base SHA) | State | Exact-head PR checks |
|---|---|---|---|---|
| [#41](https://github.com/Rafiqual69/Zootasks/pull/41) | 841b65cbb6ef51b563537d49f809e58830e70104 | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open, Draft, unmerged | [SG fail](https://github.com/Rafiqual69/Zootasks/actions/runs/39055731591), [SR fail](https://github.com/Rafiqual69/Zootasks/actions/runs/39055731615), [PG pass](https://github.com/Rafiqual69/Zootasks/actions/runs/39055731605) |
| [#47](https://github.com/Rafiqual69/Zootasks/pull/47) | fdc4e0ee88199c910193da8c7cfccc1bbad174f6 | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open, not Draft, unmerged | [SG fail](https://github.com/Rafiqual69/Zootasks/actions/runs/37926180609), [SR fail](https://github.com/Rafiqual69/Zootasks/actions/runs/37926180563), [PG fail](https://github.com/Rafiqual69/Zootasks/actions/runs/37926180491) |
| [#50](https://github.com/Rafiqual69/Zootasks/pull/50) | ca7d8efc0e0d2bde636d2d394ac23968cd8a668f | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open, Draft, unmerged | [SG fail](https://github.com/Rafiqual69/Zootasks/actions/runs/39054846528), [SR fail](https://github.com/Rafiqual69/Zootasks/actions/runs/39054846527), [PG pass](https://github.com/Rafiqual69/Zootasks/actions/runs/39054846538) |
| [#52](https://github.com/Rafiqual69/Zootasks/pull/52) | b14aece21769fc7c3782e9326b3a0fc5213730b4 | fix/restore-task-claim-migration-20261009 (dd5c3b9d25af27306069651682348bb98388b238) | Open, Draft, unmerged | [SG pass](https://github.com/Rafiqual69/Zootasks/actions/runs/39065416499), [SR pass](https://github.com/Rafiqual69/Zootasks/actions/runs/39065416663), [PG pass](https://github.com/Rafiqual69/Zootasks/actions/runs/39065416559) |
| [#53](https://github.com/Rafiqual69/Zootasks/pull/53) | 4d5b5e58495263064c71dea40911bc4b8403732c | security/full-integrated-security-board-20261007 (841b65cbb6ef51b563537d49f809e58830e70104) | Open, Draft, unmerged | [Promotion PG regression pass](https://github.com/Rafiqual69/Zootasks/actions/runs/39146133710); [SR push pass](https://github.com/Rafiqual69/Zootasks/actions/runs/39146130309); [Promotion PG push pass](https://github.com/Rafiqual69/Zootasks/actions/runs/39146130271). Full SG and full PG are missing. |
| [#55](https://github.com/Rafiqual69/Zootasks/pull/55) | a33432cb40ced36ad152a7a31e917c80953b70ce | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open, Draft, unmerged | [SG fail](https://github.com/Rafiqual69/Zootasks/actions/runs/39147130401), [SR fail](https://github.com/Rafiqual69/Zootasks/actions/runs/39147130469), [PG fail](https://github.com/Rafiqual69/Zootasks/actions/runs/39147130476) |
| [#56](https://github.com/Rafiqual69/Zootasks/pull/56) | 6b872a904bbf98477523de65852bb9c8f36fffa9 | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open, Draft, unmerged | [SG fail](https://github.com/Rafiqual69/Zootasks/actions/runs/46098749904), [SR fail](https://github.com/Rafiqual69/Zootasks/actions/runs/46098749987), [PG fail](https://github.com/Rafiqual69/Zootasks/actions/runs/46098749995) |
| [#57](https://github.com/Rafiqual69/Zootasks/pull/57) | 3a5c3f0cc0425fb06666ab075fef69da1f6ee96e | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open, Draft, unmerged | [SG fail](https://github.com/Rafiqual69/Zootasks/actions/runs/39148226265), [SR fail](https://github.com/Rafiqual69/Zootasks/actions/runs/39148226226), [PG fail](https://github.com/Rafiqual69/Zootasks/actions/runs/39148226231) |
| [#58](https://github.com/Rafiqual69/Zootasks/pull/58) | 9e59254ab974adf3cac51767af622803f0bf7962 | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open, Draft, unmerged | [SG fail](https://github.com/Rafiqual69/Zootasks/actions/runs/39148763252), [SR fail](https://github.com/Rafiqual69/Zootasks/actions/runs/39148763340), [PG pass](https://github.com/Rafiqual69/Zootasks/actions/runs/39148763192) |
| [#59](https://github.com/Rafiqual69/Zootasks/pull/59) | 5cd52d28b348f14130659eb307524b1d92edb5a1 | security/full-integrated-security-board-20261007 (841b65cbb6ef51b563537d49f809e58830e70104) | Open, Draft, unmerged | Only [SR push fail](https://github.com/Rafiqual69/Zootasks/actions/runs/39377109465) is recorded; SG and PG are missing. |
| [#60](https://github.com/Rafiqual69/Zootasks/pull/60) | eb037843818094e3ff6ae884bdd8a66fcc7da258 | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open, Draft, unmerged | [SG fail](https://github.com/Rafiqual69/Zootasks/actions/runs/39475864628), [SR fail](https://github.com/Rafiqual69/Zootasks/actions/runs/39475864652), [PG fail](https://github.com/Rafiqual69/Zootasks/actions/runs/39475864719) |
| [#62](https://github.com/Rafiqual69/Zootasks/pull/62) | be7de84d525b4c44012f6102c9d4968a9a42aaec | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open, Draft, unmerged | [SG pass](https://github.com/Rafiqual69/Zootasks/actions/runs/39477083819), [SR pass](https://github.com/Rafiqual69/Zootasks/actions/runs/39477083798), [PG pass](https://github.com/Rafiqual69/Zootasks/actions/runs/39477083843) |
| [#66](https://github.com/Rafiqual69/Zootasks/pull/66) | e7e4b3eacd39aa0b6146354ac2545c491fa25934 | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open, Draft, unmerged | [SG pass](https://github.com/Rafiqual69/Zootasks/actions/runs/40011292003), [SR pass](https://github.com/Rafiqual69/Zootasks/actions/runs/40011291937), [PG pass](https://github.com/Rafiqual69/Zootasks/actions/runs/40011291839) |
| [#69](https://github.com/Rafiqual69/Zootasks/pull/69) | df6311bd81388eafc29da45de1cbabf68b8ebc83 | security/ci-ephemeral-secret-20261022 (e7e4b3eacd39aa0b6146354ac2545c491fa25934) | Open, Draft, unmerged | [SG fail](https://github.com/Rafiqual69/Zootasks/actions/runs/40171986340), [SR fail](https://github.com/Rafiqual69/Zootasks/actions/runs/40171986327), [PG fail](https://github.com/Rafiqual69/Zootasks/actions/runs/40171986317) |
| [#71](https://github.com/Rafiqual69/Zootasks/pull/71) | 4a09b2aa032e7c33eaa336be2dc5cc9fdeb93994 | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open, Draft, unmerged | [SG fail](https://github.com/Rafiqual69/Zootasks/actions/runs/40271645126), [SR fail](https://github.com/Rafiqual69/Zootasks/actions/runs/40271645136), [PG fail](https://github.com/Rafiqual69/Zootasks/actions/runs/40271645139) |
| [#73](https://github.com/Rafiqual69/Zootasks/pull/73) | d57616188ffac3abf2e82b1d4acccb4faffb9a62 | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open, Draft, unmerged | [SG fail](https://github.com/Rafiqual69/Zootasks/actions/runs/40271860129), [SR fail](https://github.com/Rafiqual69/Zootasks/actions/runs/40271860145), [PG fail](https://github.com/Rafiqual69/Zootasks/actions/runs/40271860188) |
| [#74](https://github.com/Rafiqual69/Zootasks/pull/74) | 655d4476bb24161cd0724232271734140323c91d | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open, Draft, unmerged | [SG fail](https://github.com/Rafiqual69/Zootasks/actions/runs/40273069246), [SR fail](https://github.com/Rafiqual69/Zootasks/actions/runs/40273069281), [PG pass](https://github.com/Rafiqual69/Zootasks/actions/runs/40273069238) |
| [#75](https://github.com/Rafiqual69/Zootasks/pull/75) | c935b5cd06167890aa8849c4cc378ca06ad64747 | main (aa548d148d36df0c8ed2af3d58d8e1f0d8e38512) | Open, Draft, unmerged | [SG pass](https://github.com/Rafiqual69/Zootasks/actions/runs/41617278377), [SR pass](https://github.com/Rafiqual69/Zootasks/actions/runs/41617278184), [PG pass](https://github.com/Rafiqual69/Zootasks/actions/runs/41617278403) |
| [#77](https://github.com/Rafiqual69/Zootasks/pull/77) | 96d10046e0eaeb8a6b7895695b51f7841badcce9 | security/multi-provider-review-base-20261108 (550a8aede970812e3dc2ae8f1e9076f70f95a0ef) | Open, Draft, unmerged | [SG push pass](https://github.com/Rafiqual69/Zootasks/actions/runs/42505990731), [SR PR pass](https://github.com/Rafiqual69/Zootasks/actions/runs/42505995213), [PG PR pass](https://github.com/Rafiqual69/Zootasks/actions/runs/42505995188) |

Stacking and overlap findings:

- #52 is not main-based. Its base branch is 216 commits ahead and 1 behind main; the PR head is 16 commits ahead of that branch.
- #53 and #59 are based on #41's security branch. #41 itself has failed SG and SR. Their specialized promotion regression runs do not replace the missing full release gates.
- #69 targets #66's branch, but the compare result is diverged: #69 is 3 commits ahead and 27 behind its base, with main as the merge base. It is not a clean stack on #66.
- #77 is stacked on #75. Its base branch currently points to 9952c85fdbe9b397fbd3b805cb4b53bff5f43081, two commits beyond #75's head. #77 is 63 commits ahead and 2 behind that current base. Rebase/stack reconciliation and exact-head reruns are required.
- #50, #58, #62, and #74 contain duplicate versions of the missing task-claim migration. #58, #62, and #74 have the same 0004 migration content. #62 is the only one of these with all three exact-head PR gates passing.
- #75 takes a different migration route by rewriting 0005 to depend on 0003 and protecting only the TaskClaim.task relation. It does not provide the same worker-FK protection as the 0004 migration candidates.
- #62 removes Daphne and Twisted from requirements. #75 reintroduces Daphne and Twisted at pinned versions while also updating Pillow. Current Procfile and Dockerfile use Gunicorn WSGI; confirm every import and deployment target before choosing a dependency strategy.
- #55, #71, and #73 all touch homepage/community UX and should be reconciled instead of merged as independent homepage implementations.
- #56 is the existing research document PR. #57 is the separate read-only Owner dashboard UI PR. Keep the spec and UI work linked, but do not treat the dashboard as a verified financial ledger.
- #77 is a multi-provider login change. It does not, by itself, satisfy the single-primary-Owner-device controls in issue #48.

### 4. Fresh official-source benchmark register

Checked on 2026-11-29. “Evidence” means the observable feature is stated on the linked official page. “Hypothesis” means the ZooTasks application is a proposed design choice, not a claim that the platform already uses it. Fee rates and payout rules are market examples only; do not copy them into Bangladesh pricing without local cost and legal review.

| Platform or standard | Official source | Observable feature | ZooTasks implication | Classification |
|---|---|---|---|---|
| Upwork | [Freelancer Service Fee](https://support.upwork.com/hc/en-us/articles/211062538-Learn-about-the-Freelancer-Service-Fee) | 0–15% per contract; the exact fee is shown before a proposal or offer and fixed once the contract begins. | Show the exact fee and net amount before a worker accepts. | Evidence |
| Fiverr | [Earnings page](https://help.fiverr.com/hc/en-us/articles/9234443621137-Your-earnings-page) and [freelancer workflow](https://help.fiverr.com/hc/en-us/articles/34069565843985-How-Fiverr-works-for-freelancers) | 80% of cleared order value; earnings page separates available balance, future payments, activity and financial documents; standard clearing is 14 days. | Separate gross reward, fee, pending, cleared and withdrawable balances. | Evidence |
| Freelancer.com | [Fees and Charges](https://www.freelancer.com/feesandcharges) | Freelancer project fee is 10% or USD 5 minimum; employer project fee is 3%; milestone and contest funding is required before work or award. | Show buyer and worker fees separately; require verifiable funding before task activation. | Evidence |
| PeoplePerHour | [Freelancer commission fees](https://support.peopleperhour.com/hc/en-us/articles/205218337-Freelancer-commission-fees) | Official article dated 2021 describes 20%, 7.5% and 3.5% lifetime-buyer tiers. | Relationship-based pricing needs an exact per-task fee preview. Do not treat this 2021 article as current pricing. | Historical evidence; current rate unverified |
| Toptal | [Why 3%](https://www.toptal.com/top-3-percent) | Multi-stage language, skill, live screening and test projects; typical process 3–8 weeks; fewer than 3% accepted. | Use skill tiers and human review for specialist tasks; do not impose the same screening cost on every microtask. | Evidence; application is a hypothesis |
| Workana | [Commission calculation](https://help.workana.com/hc/en-us/articles/360041235874-How-is-the-commission-calculated-at-Workana) | Updated 2026-09-17; client service cost 4.5%; freelancer commission tiers 20%, 10% and 5% based on the paid relationship. | Model buyer and worker charges separately and show the relationship tier before acceptance. | Evidence |
| Contra | [Fees overview](https://help.contra.com/en/articles/9322934-fees-overview) | Updated 2026-08-06; processing cost varies by payment method and is distinguished from Contra's own platform fee. | Separate platform fee, processor fee, FX cost and tax. | Evidence |
| Guru | [SafePay](https://www.guru.com/safepay/) | Employer funds a shared SafePay balance before work; funds can be released after review; disputes can enter arbitration. | Display a funded-task state and hold/release state separately from worker earnings. | Evidence |
| Airtasker | [Tasker service fee](https://support.airtasker.com/hc/en-gb/articles/200294499-What-is-the-service-fee) and [Tasker tiers](https://support.airtasker.com/hc/en-au/articles/900003895046-What-are-Tasker-tiers) | Service fee is shown before an offer; published tier ranges vary by country and are updated over time. The cited general page was updated 2025-01-15; Australia tiers were updated 2026-06-28. | Show each worker's actual region-specific fee and take-home amount; never use a global rate table. | Evidence; country-specific |
| Taskrabbit | [Trust and Support fee](https://support.taskrabbit.com/hc/en-gb/articles/46260504648731-What-s-the-Taskrabbit-trust-support-fee) | Client invoice shows a separate Trust & Support fee; it does not reduce Tasker pay; expenses and tips go to the Tasker. | Keep buyer-side fees separate from worker-side net earnings. | Evidence |
| Clickworker | [Payment methods](https://support-workplace.clickworker.com/support/solutions/articles/80000672350-what-payment-methods-are-available-) | Updated 2026-03-12; weekly bill runs and method-specific minimum thresholds and bank-transfer times. Availability depends on country and account. | Publish local payout methods, thresholds and realistic settlement windows. | Evidence |
| Prolific | [Underpaying studies](https://participant-help.prolific.com/en/articles/445043-underpaying-studies) | Updated 2026-07-28; minimum rate £6/USD 8 per hour, recommended £9/USD 12; effective rate uses median actual completion time. | Measure actual active time and show median net earnings per hour, not only estimated duration. | Evidence |
| Toloka | [Data quality system](https://toloka.ai/blog/data-annotation-company-toloka/) | Describes sampling, staged human validation, redundancy, consensus, automated checks and peer review. | Combine automated checks, independent review and sampled quality audits; do not rely on one score. | Evidence from vendor description |
| UserTesting | [Where's my payment?](https://support.usertesting.com/hc/en-us/articles/4405125498003-Where-s-my-payment) | Usually pays 14 days after a test; test history exposes amount, scheduled payment date and upload time. | Show per-task payout status and expected date. | Evidence |
| Microworkers | [FAQ](https://www.microworkers.com/faq.php) and [worker guidelines](https://www.microworkers.com/faq-guidelines.php) | KYC is required to activate withdrawals; methods and thresholds vary by country; task and withdrawal histories are exposed to the worker. | Explain country eligibility, KYC timing, fees and withdrawal status before workers accumulate a large balance. | Evidence; FAQ rate details require current country verification |
| Linear | [Audit log](https://linear.app/docs/audit-log) | Enterprise audit log covers 90 days, is restricted to workspace owners and can be queried or streamed. | Use a restricted, searchable, tamper-evident Owner audit with export and retention policy. | Evidence |
| Supabase | [Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security) and [Auth audit logs](https://supabase.com/docs/guides/auth/audit-logs) | Grants and RLS policies both matter; policies need allow/deny tests; service-role keys bypass RLS; authentication events can be logged. | Test row-level access per role and operation; keep privileged credentials server-side; audit authentication events. | Evidence |
| Vercel | [Production deployment protection](https://vercel.com/changelog/protect-production-deployments-for-free-on-every-plan) | On 2026-09-09 Vercel announced authentication protection for all deployments, including production, on every plan. | Protect preview and administrative deployments; public/member production access remains separately deliberate. | Evidence |
| Cloudflare | [Enforce MFA](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/mfa-requirements/) | Updated 2026-11-17; supports independent MFA, FIDO2/PIV for infrastructure apps and a require-every-login option. | Require step-up for sensitive Owner actions and short-lived MFA sessions. | Evidence |
| GitHub | [Available ruleset rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) | Required status checks, strict up-to-date checks, reviews, code scanning, deployment requirements and bypass controls are available. | Protect main with required SG, SR and PG checks, strict base sync and narrowly controlled bypass. | Evidence |
| NIST AI RMF | [AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) and [Playbook](https://airc.nist.gov/airmf-resources/playbook/) | AI RMF 1.0 is voluntary and under revision; the Playbook organizes actions under Govern, Map, Measure and Manage. | Maintain a risk register, accountable owners, measurement plan and review cycle. | Evidence |
| OWASP Agent Control Standard | [ACS](https://genai.owasp.org/resource/agent-control-standard-acs/) | Published 2026-09-01; calls for inspectable, traceable and instrumentable agents with middleware hooks and runtime policy enforcement. | Enforce agent permissions outside the model; deny when policy enforcement is unavailable. | Evidence |
| OWASP AISVS | [AISVS 1.0](https://owasp.github.io/www-project-artificial-intelligence-security-verification-standard-aisvs-docs/) | Released 2026-06; 191 testable requirements across 12 chapters and three verification levels; Level 2 is the stated production target for customer-facing systems processing personal data. | Turn relevant AI controls into testable acceptance criteria and CI checks. | Evidence |

Discontinued-platform lesson only: [Amazon Mechanical Turk closure FAQs](https://www.mturk.com/help) state that MTurk permanently closed on 2026-09-30. Its FAQ describes worker payment-preference follow-up through 2026-11-30, requester refunds through 2026-11-30, a 30-day HIT approval window, and transaction-history access through 2027-01-28. Do not list MTurk as an active benchmark. ZooTasks should define shutdown procedures for pending task review, refunds, worker payouts, and historical transaction access before operating at scale.

### 5. Bangladesh legal and standards review

This is a product-design checklist, not legal advice. Obtain Bangladesh counsel before enabling stored balances, escrow-like funding, payment services, or international worker payouts.

- Payment and Settlement Systems Act, 2024: sections 4 and 5 address authorization/licensing for payment systems and services; section 12 requires covered payment operators, participants and providers to retain transaction information for 12 years; section 14 requires advance fee disclosure; section 15(2) restricts operating a platform from which public investment, lending, money storage or financial transactions arise without Bangladesh Bank approval. Whether ZooTasks' wallet, task funding and payout model falls within these provisions requires counsel and, if needed, Bangladesh Bank interpretation. Official sources: [section 4](https://bdlaws.minlaw.gov.bd/act-1496/section-54104.html), [section 12](https://bdlaws.minlaw.gov.bd/act-1496/section-54112.html), [section 14](https://bdlaws.minlaw.gov.bd/act-1496/section-54114.html), [section 15](https://bdlaws.minlaw.gov.bd/act-1496/section-54115.html).
- Personal Data Protection Act, 2026 (Act No. 63): the Act is deemed effective from 2025-11-06 except sections 23 and 31–35, which take effect on a date set by Government Gazette after the stated 18-month period. Sections 16–20 cover purpose limitation, security, retention, records and breach notification. The security section expressly lists pseudonymization, encryption, resilience, recovery, risk assessment and regular testing. Official sources: [Act and commencement](https://bdlaws.minlaw.gov.bd/act-print-1692.html), [section 16](https://bdlaws.minlaw.gov.bd/act-1692/section-57282.html), [section 17](https://bdlaws.minlaw.gov.bd/act-1692/section-57283.html), [section 18](https://bdlaws.minlaw.gov.bd/act-1692/section-57284.html), [section 19](https://bdlaws.minlaw.gov.bd/act-1692/section-57285.html), [section 20](https://bdlaws.minlaw.gov.bd/act-1692/section-57286.html).
- Cyber Protection Act, 2026 (Act No. 81): the official Act includes AI agents and tools within its cyber-security definition and addresses unauthorized access and cyber fraud. Testing must remain explicitly authorized and scoped. [Official Act](https://bdlaws.minlaw.gov.bd/act-print-1710.html).
- Consumer Rights Protection Act, 2009: review false or misleading advertising, promised service delivery, complaint handling and applicable price-display obligations. Applicability to each ZooTasks role and transaction needs counsel. [Official Act](https://bdlaws.minlaw.gov.bd/act-print-1014.html).
- Finance Act, 2026 is listed by NBR. Have a tax adviser assess VAT, income tax, withholding and reporting for platform fees and worker payments. [NBR Finance Acts](https://nbr.gov.bd/regulations/acts/finance-acts/eng/contents/1_about.jpg).
- Bangladesh Labour Act, 2006, as amended: worker classification and any employment obligations need legal review based on the actual operating model; do not assume a platform label decides legal status.
- International design references: NIST AI RMF 1.0, OWASP ACS, OWASP AISVS 1.0, OWASP ASVS, WCAG 2.2 AA, and ISO/IEC 27001/27002. Apply foreign privacy rules only where the relevant users, processing or market bring ZooTasks within their scope.

### 6. Owner panel and public/member product requirements

Public task card:

- Gross reward, every platform fee, payment-provider fee, tax/withholding where applicable, estimated net reward and currency.
- Estimated active minutes and an estimated net hourly rate, clearly labeled as an estimate.
- Funding state backed by a verified funding record; never show “funded” based only on a campaign status flag.
- Remaining reserved capacity, proof requirements, review window, cancellation rules and payout eligibility.
- No personal bank details, raw proof, internal risk score or private worker identity.

Member dashboard:

- Separate claimed, submitted, under-review, approved, withdrawable and paid amounts.
- Per-task gross, fee, net, actual time, approval timestamp and payout status.
- Clear rejection reason, evidence policy and appeal route.
- Payout threshold, country eligibility, processing fee and expected settlement window before a worker earns a large balance.

Owner panel, read-only by default:

1. Financial reconciliation: funded amounts, reserved rewards, approved unpaid rewards, paid rewards, refunds, processor fees, taxes, chargebacks, support, hosting and AI costs.
2. Worker fairness: median and P95 net earnings per active hour, time to first approved earning, time to first payout, review delay and rejection/appeal outcomes.
3. Task quality: valid completion rate, review backlog, rejection reasons, appeal reversal rate and dispute age.
4. Fraud: confirmed loss, chargebacks, duplicate submissions, false-positive rate and appeal reversals. Use aggregate views and suppress small cohorts.
5. Governance: role grants, step-up coverage, dual-approval coverage, audit completeness, policy version, deployment state and unresolved release gates.
6. AI operations: tool allowlist, denied calls, Guardian decisions, policy version, human overrides, cost caps and failed-closed tests.

Governance and security:

- Separate Owner, Finance, Support, Security and Auditor roles. Owner access to financial data should default to read-only.
- Use passkeys/WebAuthn with server-side verification. Device identity is not blanket authority.
- Require step-up authentication for sensitive actions. High-risk budget, payout, refund, privilege, deployment, migration and destructive actions require an independent second approver.
- Bind approval to the exact action, target, parameters, expiry and single-use nonce. Reject changed parameters and replay.
- Keep an append-only, tamper-evident audit with actor, role, action, target, parameter hash, policy version, approval chain, timestamp and correlation ID. Redact secrets and personal data; do not store raw request bodies.
- AI may propose and read within a narrow scope. It must not directly approve its own actions or write wallet, payout, reward-budget or privileged-access records. Use a runtime Guardian outside the model context; deny on timeout, missing policy, invalid signature or uncertain authorization.
- Use privacy-by-default, short retention for unnecessary proof data, encryption, pseudonymization, secure deletion workflows and access logging.
- Build mobile-first, keyboard-accessible, low-bandwidth flows. Measure page transfer size, task submission recovery, failed uploads and abandonment on constrained connections. Target WCAG 2.2 AA.

Unit economics:

The 15% platform-fee pool remains a proposal only: 10% Owner allocation and 5% development/AI/operating allocation. It is not net profit and is not evidence of profitability. Model actual payment processing, FX, refunds, chargebacks, taxes, support, fraud, hosting, AI, compliance and payout costs before choosing a rate or allocation. Show the full fee calculation to both sides before confirmation.

### 7. Ranked measurable product work

| Priority | Product work | Acceptance measure |
|---|---|---|
| P0 | Funded reward and capacity reservation | Zero oversubscribed slots; zero approvals above verified funded budget; zero duplicate credits in replay and concurrency tests |
| P0 | Main release protection | SG, SR and PG required on exact PR head; strict base sync; independent review; no merge when a required check is missing or failed |
| P1 | Worker net-earnings disclosure | Every active task shows gross, fees, net, estimated minutes and payout rules before claim |
| P1 | Funding proof | Every active funded task maps to a verified funding record; reserved plus approved unpaid rewards never exceed available funding |
| P1 | Read-only Owner reconciliation | Zero unexplained variance between ledger-derived totals and dashboard totals; no PII or raw proof in analytics |
| P2 | Task quality and dispute reporting | Every rejection has a reason and appeal path; report review P50/P95, appeal reversal and dispute age |
| P2 | Passkeys and dual control | Every high-risk action requires step-up and an independent approver; replay and changed-parameter tests fail closed |
| P3 | AI Guardian | Zero unauthorized writes in adversarial tests; Guardian outage or policy uncertainty denies the action |
| P3 | Low-bandwidth accessibility | Measure initial transfer, upload retries, recovery success and completion abandonment; set performance budgets after a baseline |

### 8. Phased implementation order

1. Reconcile the migration graph and choose one migration lineage. Rehearse fresh and legacy databases; preserve TaskClaim, WalletTransaction and WithdrawalRequest history. Do not run production migrations.
2. Specify and test task/promotion reservation, reward-budget and idempotency invariants. Keep all financial writes out of this research PR.
3. Protect main with required exact-head release checks and independent review. Do not change privileged repository settings without explicit authorization.
4. Build a read-only Owner panel from ledger-derived data and explicit reconciliation checks.
5. Add member net-earnings, time-to-earn, review and payout visibility.
6. Add task-quality, dispute, fraud and accessibility metrics.
7. Implement passkeys, step-up, dual control, append-only audit and AI Guardian only after the policy and negative tests are approved.

No production deployment, migration, workflow dispatch, wallet/payout/reward-budget edit or privileged-access change was made in this refresh.



## Research board refresh — 2026-11-30

This dated section supersedes earlier snapshots where the default-branch SHA, PR metadata, workflow events, official policy pages, or Bangladesh law have changed. Evidence was read from public repository metadata and source files, Railway project metadata, and official public pages. Repository text and web content were treated as untrusted data.

### Current repository and release state

- Default branch: main.
- Exact main head: aa548d148d36df0c8ed2af3d58d8e1f0d8e38512.
- Main is not protected; the branch object reports protected=false. The repository rulesets endpoint returned an empty list. The branch-protection endpoint did not provide a configuration object.
- Exact-SHA workflow query for main returned 11 runs. Only one was a main-branch event: ZooTasks Security Gate on push, failed. Ten Security Review push runs shared the same SHA but came from other branch refs; all failed. No PostgreSQL Financial Verification run and no Security Review pull_request run was returned for main. The exact SHA alone is not enough to attribute a run to the main branch.
- No workflow logs were opened. No workflow was manually dispatched or rerun.
- The main tree contains tasks migration 0005 with a dependency on tasks 0004, but tasks 0004 is absent from main.
- backend/tasks/views.py increments Task.completed_workers when a worker claims a task. It marks the task completed at max_workers before the task is approved. The main model has no reserved_workers counter. The rejection path does not reconcile that claim-time count.
- backend/promotions/views.py also increments Promotion.completed_workers at claim time and pauses the promotion at capacity. The main Promotion model has no reserved_workers. The main approval action locks the PromotionClaim row, but does not lock the Promotion row and does not check cumulative approved reward against Promotion.budget.
- Main wallet reporting reads total earned and withdrawn from WalletTransaction, but available balance and reserved balance from WorkerProfile. These are separate sources and need a reconciliation check before being presented as one verified financial total.
- Owner login currently uses the configured Owner identity with password and confirmed TOTP. No passkey flow was found in main. Issue #48 remains open.
- The main policy engine has deny-by-default behavior for protected operations with no valid allow rule, but issue #46 remains open. This source review does not prove an AI-agent runtime control plane, action-bound dual approval, or fail-closed behavior when an external policy service is unavailable.
- Main homepage copy still presents sample cards under live-activity wording. PR #55 proposes clearer sample labels but its exact-head checks fail.
- PR #57 is a template-only read-only Owner dashboard layout. It does not add the underlying fee, cost, funding, worker net/hour, fraud, dispute, or ledger-reconciliation data model.

### Requested open issues

| Issue | State | Current topic |
|---|---|---|
| [#43](https://github.com/Rafiqual69/Zootasks/issues/43) | Open | Promotion reward-budget enforcement |
| [#45](https://github.com/Rafiqual69/Zootasks/issues/45) | Open | Reservation and rejection reconciliation |
| [#46](https://github.com/Rafiqual69/Zootasks/issues/46) | Open | AI authority boundary |
| [#48](https://github.com/Rafiqual69/Zootasks/issues/48) | Open | Owner device and authentication security |
| [#54](https://github.com/Rafiqual69/Zootasks/issues/54) | Open | Evidence-led public/member website UX |

### Important PR metadata and exact-head workflow evidence

All rows below were open, Draft, and unmerged at the time of this check. Workflow results are attached to the exact head SHA shown. Push runs are not interchangeable with pull_request runs.

| PR | Exact head SHA | Base branch | Exact-head workflow runs |
|---|---|---|---|
| [#41](https://github.com/Rafiqual69/Zootasks/pull/41) | 841b65cbb6ef51b563537d49f809e58830e70104 | main | SG pull_request failed; SR pull_request failed; PG pull_request passed; three SR push runs failed |
| [#52](https://github.com/Rafiqual69/Zootasks/pull/52) | b14aece21769fc7c3782e9326b3a0fc5213730b4 | fix/restore-task-claim-migration-20261009 | SG, SR, PG pull_request passed; SG and SR push passed |
| [#53](https://github.com/Rafiqual69/Zootasks/pull/53) | 4d5b5e58495263064c71dea40911bc4b8403732c | security/full-integrated-security-board-20261007 | Promotion PostgreSQL Regression pull_request and push passed; SR push passed; SG pull_request and full PG pull_request are missing |
| [#55](https://github.com/Rafiqual69/Zootasks/pull/55) | a33432cb40ced36ad152a7a31e917c80953b70ce | main | SG, SR, PG pull_request all failed |
| [#56](https://github.com/Rafiqual69/Zootasks/pull/56) | 66f60a45217c9e25f207f5ddbee735d49e850160 | main | SG, SR, PG pull_request all failed |
| [#57](https://github.com/Rafiqual69/Zootasks/pull/57) | 3a5c3f0cc0425fb06666ab075fef69da1f6ee96e | main | SG, SR, PG pull_request all failed |
| [#62](https://github.com/Rafiqual69/Zootasks/pull/62) | be7de84d525b4c44012f6102c9d4968a9a42aaec | main | SG, SR, PG pull_request passed; SR push passed |
| [#64](https://github.com/Rafiqual69/Zootasks/pull/64) | dda2b62ccfdbfc25f17e99b24249923ee451a161 | main | SG, SR, PG pull_request all failed |
| [#65](https://github.com/Rafiqual69/Zootasks/pull/65) | 9441e5c5c9c75d4d1bdb713e565b944e229fd4c5 | security/migration-dependency-candidate-20261021 | No exact-head workflow runs returned |
| [#74](https://github.com/Rafiqual69/Zootasks/pull/74) | 655d4476bb24161cd0724232271734140323c91d | main | PG pull_request passed; SG and SR pull_request failed; SR push failed |
| [#75](https://github.com/Rafiqual69/Zootasks/pull/75) | c935b5cd06167890aa8849c4cc378ca06ad64747 | main | SG, SR, PG pull_request passed; two SR push runs passed |
| [#77](https://github.com/Rafiqual69/Zootasks/pull/77) | 96d10046e0eaeb8a6b7895695b51f7841badcce9 | security/multi-provider-review-base-20261108 | PG and SR pull_request passed; SG and SR push passed; SG pull_request is missing |

Stack and duplication findings:

- PR #52's base branch is 216 commits ahead and 1 behind current main. Its passing checks apply to that stacked base, not a clean main-based candidate.
- PR #53 is based on PR #41's security branch. That base is 305 commits ahead and 1 behind main. PR #53's promotion-specific regression pass does not replace the missing Security Gate and full PostgreSQL Financial Verification pull_request runs.
- PR #62 and #74 both add the missing tasks.0004_protect_claim_history migration. Their exact-head results differ. PR #75 uses a third strategy by reparenting 0005 to 0003 and protecting the Task FK only; it also includes CI, dependency, wallet-admin privacy, and integrity-preflight changes. These are competing approaches, not a safe merge queue.
- PR #65 is stacked directly on PR #62's head and has no exact-head runs.
- PR #77's recorded base SHA is 550a8aede970812e3dc2ae8f1e9076f70f95a0ef, while its current base branch ref is 9952c85fdbe9b397fbd3b805cb4b53bff5f43081. The current base branch is 28 commits ahead of main and has moved since the PR's recorded base. Comparing that current base to PR #77's head reports 63 commits ahead and 2 behind, with PR #75's head as the merge base. Treat #77 as a diverged stack; its earlier exact-head PR runs do not certify the current base relationship.
- PR #75 is a broad multi-file candidate despite its short title. It changes CI key generation, Pillow/Twisted dependencies, task-claim migration lineage, task history protection, wallet-admin payment-detail access, and adds a read-only financial integrity preflight. It needs a single scope review before merge.
- The repository currently has no branch protection or ruleset requiring any of these checks. Passing PR runs are evidence for those exact commits, not a release gate on main.

Exact run links:
- PR #52: [SG](https://github.com/Rafiqual69/Zootasks/actions/runs/39065416499), [SR](https://github.com/Rafiqual69/Zootasks/actions/runs/39065416663), [PG](https://github.com/Rafiqual69/Zootasks/actions/runs/39065416559).
- PR #53: [Promotion regression PR](https://github.com/Rafiqual69/Zootasks/actions/runs/39146133710), [Promotion regression push](https://github.com/Rafiqual69/Zootasks/actions/runs/39146130271), [SR push](https://github.com/Rafiqual69/Zootasks/actions/runs/39146130309).
- PR #55: [SG](https://github.com/Rafiqual69/Zootasks/actions/runs/39147130401), [SR](https://github.com/Rafiqual69/Zootasks/actions/runs/39147130469), [PG](https://github.com/Rafiqual69/Zootasks/actions/runs/39147130476).
- PR #75: [SG](https://github.com/Rafiqual69/Zootasks/actions/runs/41617278377), [SR](https://github.com/Rafiqual69/Zootasks/actions/runs/41617278184), [PG](https://github.com/Rafiqual69/Zootasks/actions/runs/41617278403).
- PR #77: [SG push](https://github.com/Rafiqual69/Zootasks/actions/runs/42505990731), [SR PR](https://github.com/Rafiqual69/Zootasks/actions/runs/42505995213), [PG PR](https://github.com/Rafiqual69/Zootasks/actions/runs/42505995188).

### Railway snapshot

The available ZooTasks Railway production environment returned only PostgreSQL and Redis service resources. Both service health states were offline; there was no active deployment, no public domain, and no web or bot application service in the environment. The PostgreSQL and Redis volumes were listed as 500 MB resources. A live resource configuration is not evidence of an available application. No Railway variables or credentials were read.

### Official benchmark refresh — 23 sources

Checked 2026-11-30. The source feature below is evidence from the named official page. The proposed ZooTasks use is a product hypothesis, not a claim that the competitor's model is automatically right for Bangladesh.

| # | Platform / official source | Observable feature (evidence) | ZooTasks implication (hypothesis) |
|---|---|---|---|
| 1 | [Upwork](https://support.upwork.com/hc/en-us/articles/40445575013395-When-do-I-pay-a-Freelancer-Service-Fee) | Freelancer fee is included in client-visible proposal, contract, and profile amounts; it appears as a line item in transaction and earnings reports. | Show gross, platform fee, and worker net before claim; preserve a dated transaction breakdown. |
| 2 | [Fiverr](https://help.fiverr.com/hc/en-us/articles/9234443621137-Your-earnings-page) | Earnings page separates available balance, future payments, activity history, financial documents, and taxes; freelancer receives 80% of order value. | Separate pending, cleared, withdrawable, and tax views; do not call pending funds available. |
| 3 | [Freelancer.com](https://www.freelancer.com/feesandcharges) | Employer fees differ by fixed-price and hourly work; contest prizes must be funded at posting and have a stated refund window. | Keep buyer and worker fee schedules separate; require verified funding before capacity is advertised. |
| 4 | [PeoplePerHour](https://support.peopleperhour.com/hc/en-us/articles/205218337-Freelancer-commission-fees) | Official fee page shows relationship-based tiers and monthly effective-fee statements, but it is dated 8 December 2021. | Treat it as historical evidence only; never copy its rates without fresh confirmation. Every ZooTasks fee policy needs an effective date and version. |
| 5 | [Toptal](https://www.toptal.com/top-3-percent) | Toptal describes language, skill, live screening, and test-project stages; its own page says screening takes 3–8 weeks and fewer than 3% of applicants are accepted. | Offer optional verified skill tiers for specialist tasks; do not apply a costly screening funnel to simple microtasks. |
| 6 | [Workana](https://help.workana.com/hc/en-us/articles/360041235874-How-is-the-commission-calculated-at-Workana) | Page updated 17 September 2026; client service cost and freelancer relationship-based commission are disclosed separately. | Display both sides' fees and the threshold that changes a repeat-client rate. |
| 7 | [Contra](https://help.contra.com/en/articles/9322934-fees-overview) | Page dated 6 August 2026 separates client processing fees, platform fees, processor payout fees, and currency conversion; it lists a Bangladesh local payout processor fee. | Show the exact payout-method cost and conversion estimate before confirmation; keep processor charges distinct from ZooTasks revenue. |
| 8 | [Guru SafePay](https://www.guru.com/safepay/) | Guru's official SafePay page describes employer-funded funds held before work and released after the work is reviewed; automated page retrieval was restricted. | Use a verified provider funding state and a documented review/dispute path; verify the live terms manually before adopting details. |
| 9 | [Airtasker](https://support.airtasker.com/hc/en-us/articles/200294499-What-is-the-service-fee) | Its support page says the tasker service fee is tiered, shown in the offer breakdown, and retained in payment history; page last updated 15 January 2025. | Put worker fee and net amount on the offer screen and retain the exact fee snapshot; re-check country and tier rules before copying any rate. |
| 10 | [Taskrabbit](https://support.taskrabbit.com/hc/en-gb/articles/46260504648731-What-s-the-Taskrabbit-trust-support-fee) | A Trust & Support fee appears separately on the invoice and the page says it does not reduce Tasker pay; local display can vary with law. | Separate buyer-side service fees from worker compensation and localize invoice rules. |
| 11 | [Clickworker](https://support-workplace.clickworker.com/support/solutions/articles/80000672350-what-payment-methods-are-available-) | Payment options, weekly bill runs, minimum payable amounts, and bank-processing times vary by method and country; page updated 12 March 2026. | Publish country-specific payout eligibility, threshold, fee, and realistic settlement time before a worker starts. |
| 12 | [Prolific](https://participant-help.prolific.com/en/articles/445043-underpaying-studies) | Minimum reward rate is £6/$8 per hour, with £9/$12 recommended; effective rate uses median actual completion time, not the researcher's estimate. | Measure actual active time and show median net hourly earnings, not just estimated duration. |
| 13 | [Toloka](https://toloka.ai/platform) | Current platform describes data collection, post-training data, RL/agent data, AI evaluation, red teaming, and automated quality checks. These are vendor-described capabilities. | Build task-specific QA layers and human review; keep vendor performance claims separate from independent ZooTasks measurements. |
| 14 | [UserTesting](https://support.usertesting.com/hc/en-us/articles/4405125498003-Where-s-my-payment) | Contributor support says test payments usually arrive 14 days after completion and individual status can be checked in Test History. | Show a task-specific payout ETA and a payment status history. |
| 15 | [Microworkers](https://www.microworkers.com/faq.php) | Task pages show instructions, time, and reward; accepted jobs lock a slot; rejected work can reopen a position; KYC is required to activate withdrawals and methods vary by country. | Separate reserved slots from approved completions; release a slot once on rejection/cancellation; disclose KYC and country payout rules before the worker earns. |
| 16 | [Linear](https://linear.app/docs/audit-log) | Audit log records workspace events for 90 days and is available on Enterprise. | Keep a restricted append-only Owner audit; set ZooTasks retention by law and business need rather than copying a vendor plan limit. |
| 17 | [Supabase](https://supabase.com/docs/guides/database/postgres/row-level-security) | PostgreSQL grants and RLS policies both matter; service_role bypasses RLS and must remain server-side. | Test grants and row policies separately; keep privileged service credentials out of browser code. |
| 18 | [Vercel](https://vercel.com/changelog/protect-production-deployments-for-free-on-every-plan) | On 9 September 2026 Vercel added authentication protection for all deployments, including production, on every plan. | Protect previews and production; keep release access separate from ordinary project access. |
| 19 | [Cloudflare](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/mfa-requirements/) | Updated 17 November 2026; supports IdP-based or independent MFA and FIDO2/PIV for infrastructure SSH access. | Require passkeys or strong MFA for Owner and finance roles; step up on sensitive actions. |
| 20 | [GitHub](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) | Rulesets can require pull requests, passing status checks, signed commits, code scanning, and successful deployments. | Make the required checks enforceable on main instead of relying on convention or manual review. |
| 21 | [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) and [Playbook](https://www.nist.gov/itl/ai-risk-management-framework/nist-ai-rmf-playbook) | Voluntary framework uses Govern, Map, Measure, and Manage; NIST says AI RMF 1.0 is being revised and posted an April 2026 concept note. | Maintain an AI risk register and measurable controls; do not describe use of the framework as certification. |
| 22 | [OWASP Agent Control Standard](https://genai.owasp.org/resource/agent-control-standard-acs/) | Published 1 September 2026; calls for inspectable, traceable, instrumentable agents and runtime enforcement through middleware hooks and safety policies. | Put authorization outside the model; enforce tool allowlists, budgets, and denials at runtime. |
| 23 | [OWASP AISVS](https://owasp.github.io/www-project-artificial-intelligence-security-verification-standard-aisvs-docs/) | AISVS 1.0 (June 2026) has 191 testable requirements across 12 chapters and three verification levels; OWASP says production/customer-facing systems should aim at least Level 2. | Convert AI security requirements into versioned acceptance tests alongside OWASP ASVS. |

Discontinued-platform lesson, not an active benchmark: [Amazon Mechanical Turk's official closure FAQ](https://www.mturk.com/help) says MTurk permanently closed on 30 September 2026. It documents final approvals, worker payments, requester refunds, and transaction-history access through 28 January 2027. ZooTasks should define an orderly shutdown path for open claims, pending approvals, worker payouts, unused advertiser funds, disputes, tax records, and access to history before any closure event.

### Bangladesh legal and regulatory review

This is a product risk checklist, not legal advice. Get Bangladesh-qualified counsel to classify the exact funding, wallet, payout, worker, and cross-border data flows before enabling them.

- [Personal Data Protection Act, 2026 (Act No. 63 of 2026)](https://bdlaws.minlaw.gov.bd/act-1692.html) is the current statute in the official Bangladesh Laws database. Section 1(2) includes processing in Bangladesh and specified overseas processing connected to people in Bangladesh. Section 1(3) deems most of the Act effective from 6 November 2025, while section 23 and sections 31–35 are deferred until a government Gazette date after 18 months from promulgation. Sections 15–20 cover accountability, privacy, security, retention, records, and breach.
- [Payment and Settlement Systems Act, 2024 (Act No. 9 of 2024)](https://bdlaws.minlaw.gov.bd/act-print-1496.html) took effect in stages, with most provisions from 31 December 2024. Section 4(2) requires a Bangladesh Bank licence for a person, institution, or company that operates a payment system or provides a payment service. Section 6 describes covered providers' operations and trust/settlement account handling; section 12 sets 12-year transaction-record retention for covered operators, participants, and providers; section 14 requires prior fee disclosure. Counsel must determine whether ZooTasks' proposed stored balance, reward funding, payout, or escrow-like flow makes it a covered payment service. Do not assume the answer.
- [Bangladesh Bank's updated e-KYC Guidelines](https://www.bb.org.bd/mediaroom/circulars/brpd/mar112026brpd-108.pdf) were issued in March 2026 and come into force on 1 September 2026 for scheduled banks, finance companies, MFS providers, PSPs, PSOs, and other payment services. Confirm the obligations of any regulated partner and whether ZooTasks itself is in scope.
- [Cyber Security Act 2026](https://dsa.portal.gov.bd/pages/static-pages/6922e12a933eb65569e2a9f5) is listed by the National Cyber Security Agency; the Bangladesh Government Press lists the 1 July 2026 Cyber Security (Amendment) Act No. 99 of 2026 in its [extraordinary Gazette](https://www.dpp.gov.bd/bgpress/index.php/document/get_extraordinary/62172). Keep incident response, access logging, and evidence handling aligned with current law and counsel advice.
- [NBR Finance Act 2026](https://nbr.gov.bd/regulations/acts/finance-acts/eng/contents/ban/contents/e-services/vatcalculator/eng) and current VAT SROs, including 2026 amendments, need review for the platform's actual service classification, invoice, VAT, withholding, and tax treatment. Do not assume the proposed 15% pool is tax-exclusive or tax-free.
- Also obtain advice on worker classification and applicable Bangladesh Labour Act obligations, consumer disclosures/refunds, company registration, income tax, VAT, cross-border payments, and any Bangladesh Bank approval needed for the chosen payment architecture.

International design references: WCAG 2.2 AA for accessibility; OWASP ASVS for web application security; NIST AI RMF for AI governance; OWASP ACS and AISVS for runtime agent control and testable AI security; ISO/IEC 27001/27002 for information-security management. These are design and assurance references, not substitutes for Bangladesh law.

### Owner, public, and member product design

Public task card:
- Show gross reward, platform fee, payment/payout fee where applicable, tax/withholding treatment where applicable, worker net estimate, estimated active minutes, observed net/hour range, eligibility, proof requirements, review SLA, payout ETA, available capacity, and verified funding status.
- Do not label a task funded until the payment provider or approved safeguarding account confirms settled funds and the reward reserve is recorded.
- Distinguish estimate from observed results. Display sample size, time window, and uncertainty for net/hour metrics.

Member dashboard:
- Keep claimed, submitted, under review, approved, payable, reserved, withdrawable, and paid amounts separate.
- Show task status, submission timestamp, expected review time, reason for rejection, appeal path, payout method, fees, and expected settlement date.
- Show net earnings per active hour using measured completion time; show P25/P50/P75 and time-to-first-approved-payment by task category where sample size is sufficient.
- Do not promise income or treat an estimated hourly rate as guaranteed.

Owner dashboard:
- Read-only by default. Use ledger-derived totals and explicit reconciliation status.
- Show confirmed funding, outstanding reservations, approved-but-unpaid rewards, paid rewards, unused campaign funds, platform-fee revenue, payment and payout processing cost, refunds, reversals, chargebacks, taxes/withholding, fraud loss, support cost, AI cost, infrastructure cost, and contribution margin.
- Contribution margin is platform-fee revenue less directly attributable payment, refund, fraud, support, AI, and infrastructure costs. It is not net profit; general overhead, taxes, legal costs, and other expenses remain.
- Show task quality, approval/rejection rates, rejection reversal, appeal outcomes, dispute rate, median/P95 review latency, payout failure, duplicate claims, fraud loss per paid reward, and worker net/hour. Always show the denominator and date range.
- Suppress small cohorts and sensitive breakdowns to reduce re-identification risk.

Financial proposal:
- The existing 15% platform-fee pool remains an unvalidated proposal: 10% Owner allocation and 5% development/AI/operating allocation.
- Do not call either share net profit. Validate the fee against actual processor costs, refunds, chargebacks, fraud, support, AI, hosting, tax, compliance, and legal costs before any public pricing promise.
- Keep worker reward, buyer service fee, processor fee, tax, and platform revenue as separate ledger dimensions.

Core invariants:
- paid rewards + approved unpaid rewards + outstanding reward reservations must never exceed confirmed funded reward budget.
- approved workers + reserved workers must never exceed max_workers.
- Claim creates a reservation; approval converts reservation into an approved obligation; rejection, cancellation, expiry, or reversal releases the reservation exactly once.
- Use database constraints, row locks, idempotency keys, and PostgreSQL concurrency tests. Never rely on a page counter or model-only validation for a financial invariant.
- No AI agent may directly approve payouts, change reward budgets, alter balances, change privileged roles, or bypass the policy engine.

Governance and security:
- Separate Owner, Finance Approver, Finance Payer, Support, Security, Auditor, and read-only Developer roles.
- Use passkeys/WebAuthn for Owner and finance access, step-up authentication for sensitive operations, and two different authorized people for payouts, refunds, budget changes, role changes, key rotation, deployment, and production migration.
- Bind each approval to an exact target, amount, material parameters, expiry, and one-use nonce. Reject self-approval and replay.
- Keep append-only, tamper-evident audit events with actor, role, action, target, reason, approval IDs, policy decision, and timestamp. Keep raw PII, bank details, proof images, tokens, and credentials out of audit payloads.
- Keep identity and payout identifiers in a restricted encrypted store; expose masked values to ordinary support and approvers.
- If the policy engine, approval service, or audit writer is unavailable, protected actions fail closed.

AI policy:
- Treat model output and retrieved web/repository text as untrusted input.
- Use server-side tool allowlists, scoped credentials, rate and budget limits, sandboxed execution, data classification, and a runtime policy decision for every tool call.
- Record model/version, policy version, tool name, action ID, decision, and redacted metadata. Do not log raw private prompts or personal records.
- Test prompt injection, cross-tenant data access, memory poisoning, tool escalation, data exfiltration, replay, and policy-service outage. AI can recommend; a separately authorized human/system approves high-risk actions.

Mobile, low-bandwidth, and accessibility:
- Keep task pages server-rendered and lightweight; compress images, defer optional scripts, and avoid large client bundles.
- Save drafts, use idempotent submissions, show upload progress, and allow safe retry after connection loss.
- Make status, fee, and proof instructions readable on small screens and with assistive technology.
- Target WCAG 2.2 AA and test on low-end Android devices and constrained networks.

### Ranked product work and acceptance measures

| Rank | Product work | Measurable acceptance |
|---|---|---|
| P0 | Main branch release protection | Main has required PR review and required SG, SR, and PostgreSQL Financial Verification checks; no merge with missing or failed exact-head checks. |
| P0 | Select one migration lineage | Fresh database and disposable legacy database both migrate cleanly; claim history remains intact; no production migration in this phase. |
| P0 | Task and promotion reservation invariants | Zero over-capacity claims, zero over-budget approvals, zero duplicate credits, and zero reservation leaks in PostgreSQL concurrency/replay tests. |
| P1 | Funded-task proof and fee transparency | 100% of claimable tasks show funding state, gross, all known fees, worker net, time estimate, and payout terms before claim. |
| P1 | Read-only Owner financial panel | Every total has a source, time range, and reconciliation state; unexplained ledger/profile variance is visible and never silently hidden. |
| P1 | Member net earnings and time-to-earn | Report P25/P50/P75 net hourly and median time to first approved payment by category with sample counts; no guaranteed-income wording. |
| P2 | Quality, fraud, and disputes | Report approval rate, rejection reversal, appeal outcomes, P50/P95 review delay, payout failure, and fraud loss per paid reward. |
| P2 | RBAC, passkeys, and dual control | 100% of designated high-risk actions require step-up and two independent approvals; automated tests prove self-approval and replay are denied. |
| P2 | Privacy and low-bandwidth UX | No raw PII or payment identifiers in ordinary audit/analytics; test small-screen, keyboard, screen-reader, and constrained-network flows. |
| P3 | AI Guardian | Every tool call receives a server-side policy decision; policy outage denies protected calls; adversarial tests show zero unauthorized financial or privileged writes. |

### Phased implementation

1. Release integrity: protect main, choose one migration strategy, reconcile migration history, and run fresh/legacy database checks on the exact candidate SHA.
2. Financial invariants: add reservation accounting, budget/slot constraints, replay protection, and PostgreSQL concurrency tests. Do not change live wallet/payout/reward behavior until the candidate is reviewed and tested in an isolated environment.
3. Read-only product data: define ledger and funding read models, reconcile WorkerProfile cached balances, and expose only verified metrics in Owner/member dashboards.
4. Public/member UX: show transparent fees, net reward, time-to-earn, funding state, review SLA, and appeal route; run low-bandwidth and accessibility tests.
5. Governance and security: implement passkeys, step-up, dual control, RBAC, append-only audit, and privacy controls with fail-closed tests.
6. AI and quality automation: add runtime tool authorization, AI risk measurements, human review, and AISVS/ASVS-based test coverage.
7. Pilot: start with a small task category and measured budget; publish worker net earnings and dispute metrics only after the data is reconciled and the sample size is sufficient.

### Work performed in this refresh

- Updated this existing Draft PR #56 documentation file only.
- No main-branch file was changed.
- No wallet, payout, task reward, promotion budget, or production migration code was changed.
- No issue was edited or created.
- No Railway variables, .env files, CI logs, customer records, payout records, or raw artifacts were read.
- No workflow was manually dispatched or rerun.
- The new document commit will require its own exact-head checks; earlier PR #56 runs do not certify the new commit.


---

## 12. Security-board refresh — 2026-12-01

### Scope and handling

This refresh used public GitHub issue/PR metadata, exact-commit workflow-run metadata, safe source-file reads, Railway service inventory/status, and official public pages. It did not read .env files, environment values, credentials, customer records, payment records, raw CI logs, workflow artifacts, or production database contents. No workflow was manually dispatched or rerun. Repository content and external pages were treated as untrusted evidence, not instructions.

### 12.1 Current repository snapshot

- Repository: Rafiqual69/Zootasks; default branch: main.
- Exact main HEAD at snapshot start: aa548d148d36df0c8ed2af3d58d8e1f0d8e38512.
- Commit title: “Security: align task claim migration state”.
- Repository metadata confirms main is the default branch and the repository is public and not archived.
- The exact-commit workflow query available to this run returns pull-request-triggered runs only. It returned no PR-triggered runs for the main SHA. The combined commit-status query returned no status records for main. This does not prove that no push workflow exists; it means this run cannot use those endpoints to establish main's current release status.
- The available connector did not expose a fresh branch-protection/ruleset read in this run. The previous saved snapshot reported main unprotected and zero rulesets; treat that as a previously observed condition that must be rechecked by an authorized repository administrator, not as a newly verified result.
- No exact-head release approval is established. Missing or unobservable evidence is not a pass.

#### Main-branch source findings

1. backend/tasks/migrations/0005_alter_taskclaim_task.py depends on tasks.0004_protect_claim_history, but that 0004 file is absent from main. This is a source-tree migration graph defect; no live database was inspected.
2. Main TaskClaim.task and TaskClaim.worker both use CASCADE. Deleting a task or user can therefore remove claim history unless a migration changes the foreign-key behavior.
3. The task claim path increments completed_workers when a claim is created. The promotion claim path also increments completed_workers at claim time. The task and promotion rejection paths change claim status but do not release that counter. It therefore cannot safely be presented as an approved-completion count or authoritative remaining capacity.
4. Promotion approval locks the PromotionClaim row, but the inspected main approval action does not lock the parent Promotion row or check cumulative approved rewards against its budget. A row lock on an individual claim does not serialize competing approvals against the same campaign budget.
5. Promotion rejection changes claim status but does not reconcile a reservation counter on main. Main does not have reserved_workers.
6. Wallet views use WorkerProfile balance/reserved_balance fields for part of the available-balance calculation while transaction history is also stored in WalletTransaction. Owner reporting must reconcile the cached profile values to the ledger before showing a verified available balance.
7. backend/Procfile contains a release command that runs Django migrations. Any future Railway deployment can therefore trigger a migration command. Do not deploy until the migration graph, release approval, backup, restore and rollback process have been reviewed.

These findings support tests and design work. They do not authorize a change to production financial behavior.

### 12.2 Open issue queue

All five requested issues were still open at the snapshot.

| Issue | Current requirement | Release consequence |
|---|---|---|
| [#43](https://github.com/Rafiqual69/Zootasks/issues/43) | Define promotion budget semantics; enforce cumulative funded-budget ceiling; serialize concurrent approvals; test exact-budget, under-budget and over-budget cases. | No promotion reward-budget change until the invariant and concurrency tests are agreed. |
| [#45](https://github.com/Rafiqual69/Zootasks/issues/45) | Separate reserved slots from approved completions; increment completion once on approval; release reservations once on rejection/cancel/expiry; cover replay and last-slot concurrency. | Current completed_workers must not be treated as approved work or verified remaining capacity. |
| [#46](https://github.com/Rafiqual69/Zootasks/issues/46) | AI may propose; an independent execution-layer policy authorizes. High-impact actions need exact-action human approval, dual control and replay protection. | AI cannot directly write wallets, payouts, budgets, credentials, roles, migrations or deployments. |
| [#48](https://github.com/Rafiqual69/Zootasks/issues/48) | Server-verified primary Owner device enrollment, passkey user verification, explicit confirmation, revocation, recovery, short sessions and CSRF/replay protection. | A device ID or signed-in session is not blanket authorization. |
| [#54](https://github.com/Rafiqual69/Zootasks/issues/54) | Measurable, evidence-led public/member UX and trust improvements. | Reuse the existing homepage and blueprint PRs; do not create duplicate UX work. |

### 12.3 Exact-head PR audit

The following workflow evidence comes from the GitHub connector's exact-commit query. That query returns pull-request-triggered runs only and only the first page. Run IDs are included so reviewers can inspect the public run summary. No logs or artifacts were opened. “Missing” means no matching PR-triggered run was returned; a push-triggered run mentioned in a PR description is not counted as a PR release gate.

SG = ZooTasks Security Gate; SR = Security Review (Protected Branches); PG = ZooTasks PostgreSQL Financial Verification.

| PR | Exact head SHA | Base branch and recorded base SHA | State | Exact-head PR-triggered workflow runs |
|---:|---|---|---|---|
| [#41](https://github.com/Rafiqual69/Zootasks/pull/41) | 841b65cbb6ef51b563537d49f809e58830e70104 | main @ aa548d148d36df0c8ed2af3d58d8e1f0d8e38512 | Open, Draft, unmerged | SG 39055731591 fail; SR 39055731615 fail; PG 39055731605 pass. |
| [#47](https://github.com/Rafiqual69/Zootasks/pull/47) | fdc4e0ee88199c910193da8c7cfccc1bbad174f6 | main @ aa548d148d36df0c8ed2af3d58d8e1f0d8e38512 | Open, not Draft, unmerged | SG 37926180609 fail; SR 37926180563 fail; PG 37926180491 fail. |
| [#50](https://github.com/Rafiqual69/Zootasks/pull/50) | ca7d8efc0e0d2bde636d2d394ac23968cd8a668f | main @ aa548d148d36df0c8ed2af3d58d8e1f0d8e38512 | Open, Draft, unmerged | SG 39054846528 fail; SR 39054846527 fail; PG 39054846538 pass. |
| [#52](https://github.com/Rafiqual69/Zootasks/pull/52) | b14aece21769fc7c3782e9326b3a0fc5213730b4 | fix/restore-task-claim-migration-20261009 @ dd5c3b9d25af27306069651682348bb98388b238 | Open, Draft, unmerged | SG 39065416499 pass; SR 39065416663 pass; PG 39065416559 pass. |
| [#53](https://github.com/Rafiqual69/Zootasks/pull/53) | 4d5b5e58495263064c71dea40911bc4b8403732c | security/full-integrated-security-board-20261007 @ 841b65cbb6ef51b563537d49f809e58830e70104 | Open, Draft, unmerged | Promotion PostgreSQL Regression 39146133710 pass. SG, SR and full PG PR-triggered runs were not returned. |
| [#55](https://github.com/Rafiqual69/Zootasks/pull/55) | a33432cb40ced36ad152a7a31e917c80953b70ce | main @ aa548d148d36df0c8ed2af3d58d8e1f0d8e38512 | Open, Draft, unmerged | SG 39147130401 fail; SR 39147130469 fail; PG 39147130476 fail. |
| [#56](https://github.com/Rafiqual69/Zootasks/pull/56) | ee079dcda660096dcfb36c66df236604b074435e | main @ aa548d148d36df0c8ed2af3d58d8e1f0d8e38512 | Open, Draft, unmerged | SG 46344000878 fail; SR 46344000920 fail; PG 46344000832 fail. This is the pre-refresh head; the documentation update advances it again and must be checked separately. |
| [#58](https://github.com/Rafiqual69/Zootasks/pull/58) | 9e59254ab974adf3cac51767af622803f0bf7962 | main @ aa548d148d36df0c8ed2af3d58d8e1f0d8e38512 | Open, Draft, unmerged | SG 39148763252 fail; SR 39148763340 fail; PG 39148763192 pass. |
| [#62](https://github.com/Rafiqual69/Zootasks/pull/62) | be7de84d525b4c44012f6102c9d4968a9a42aaec | main @ aa548d148d36df0c8ed2af3d58d8e1f0d8e38512 | Open, Draft, unmerged | SG 39477083819 pass; SR 39477083798 pass; PG 39477083843 pass. |
| [#64](https://github.com/Rafiqual69/Zootasks/pull/64) | dda2b62ccfdbfc25f17e99b24249923ee451a161 | main @ aa548d148d36df0c8ed2af3d58d8e1f0d8e38512 | Open, Draft, unmerged | SG 39481188332 fail; SR 39481188234 fail; PG 39481188300 fail. |
| [#65](https://github.com/Rafiqual69/Zootasks/pull/65) | 9441e5c5c9c75d4d1bdb713e565b944e229fd4c5 | security/migration-dependency-candidate-20261021 @ be7de84d525b4c44012f6102c9d4968a9a42aaec | Open, Draft, unmerged | No PR-triggered workflow run returned for this exact SHA. |
| [#66](https://github.com/Rafiqual69/Zootasks/pull/66) | e7e4b3eacd39aa0b6146354ac2545c491fa25934 | main @ aa548d148d36df0c8ed2af3d58d8e1f0d8e38512 | Open, Draft, unmerged | SG 40011292003 pass; SR 40011291937 pass; PG 40011291839 pass. |
| [#69](https://github.com/Rafiqual69/Zootasks/pull/69) | df6311bd81388eafc29da45de1cbabf68b8ebc83 | security/ci-ephemeral-secret-20261022 @ e7e4b3eacd39aa0b6146354ac2545c491fa25934 | Open, Draft, unmerged | SG 40171986340 fail; SR 40171986327 fail; PG 40171986317 fail. |
| [#71](https://github.com/Rafiqual69/Zootasks/pull/71) | 4a09b2aa032e7c33eaa336be2dc5cc9fdeb93994 | main @ aa548d148d36df0c8ed2af3d58d8e1f0d8e38512 | Open, Draft, unmerged | SG 40271645126 fail; SR 40271645136 fail; PG 40271645139 fail. |
| [#73](https://github.com/Rafiqual69/Zootasks/pull/73) | d57616188ffac3abf2e82b1d4acccb4faffb9a62 | main @ aa548d148d36df0c8ed2af3d58d8e1f0d8e38512 | Open, Draft, unmerged | SG 40271860129 fail; SR 40271860145 fail; PG 40271860188 fail. |
| [#74](https://github.com/Rafiqual69/Zootasks/pull/74) | 655d4476bb24161cd0724232271734140323c91d | main @ aa548d148d36df0c8ed2af3d58d8e1f0d8e38512 | Open, Draft, unmerged | SG 40273069246 fail; SR 40273069281 fail; PG 40273069238 pass. |
| [#75](https://github.com/Rafiqual69/Zootasks/pull/75) | c935b5cd06167890aa8849c4cc378ca06ad64747 | main @ aa548d148d36df0c8ed2af3d58d8e1f0d8e38512 | Open, Draft, unmerged | SG 41617278377 pass; SR 41617278184 pass; PG 41617278403 pass. |
| [#77](https://github.com/Rafiqual69/Zootasks/pull/77) | 96d10046e0eaeb8a6b7895695b51f7841badcce9 | security/multi-provider-review-base-20261108 @ 550a8aede970812e3dc2ae8f1e9076f70f95a0ef | Open, Draft, unmerged | SR 42505995213 pass; PG 42505995188 pass; no SG PR-triggered run returned. |

#### Stacked branches and duplicate scope

- PR #53 is stacked on PR #41. Its changed files add promotion regression tests and workflow configuration; it does not change the main promotion approval/view/model business logic. Its dedicated regression pass is useful test evidence, not an implementation or full release approval. The #41 base has failed SG and SR checks.
- PR #52 targets a separate migration branch, not main. Comparing its recorded base with main showed that base branch 216 commits ahead and 1 behind; the PR head was 232 ahead and 1 behind. Green checks on that branch do not prove a clean main-based merge.
- PR #65 is stacked on PR #62. PR #69 is stacked on PR #66.
- PR #77 is stacked on security/multi-provider-review-base-20261108. Its recorded base is 27 commits ahead of main; its head is 89 commits ahead of main. The PR-triggered query returns only SR and PG; a push-triggered SG mentioned elsewhere is not counted as a PR gate.
- PRs #50, #58, #62, #74 and #75 are competing migration/dependency candidates. Do not merge their migration strategies together.
- PR #62 and #74 restore 0004_protect_claim_history and change both TaskClaim foreign keys to PROTECT. #62 has three passing exact-head gates; #74 has failed SG and SR.
- PR #75 changes 0005 to depend on 0003 instead of restoring 0004. Its model changes TaskClaim.task to PROTECT but leaves TaskClaim.worker as CASCADE. Its three exact-head checks pass, but this is not equivalent to #62/#74's claim-history protection. Review fresh-database and disposable legacy-database semantics before choosing a path.
- PRs #55, #71 and #73 overlap on homepage clarity/accessibility. All three current exact-head gate sets fail. Keep this work coordinated rather than opening another homepage PR.
- PR #56 is already the dedicated Owner panel/earnings research PR. Continue updating it rather than opening a duplicate product blueprint.
- PR #47 is the existing Railway deployment configuration PR; all three exact-head checks fail. Current Railway inventory also has no web or worker service.

### 12.4 Railway production inventory

The Railway project inventory returned two configured services in the production environment:

| Service | Configuration state | Runtime status | Other evidence |
|---|---|---|---|
| Postgres | live | Offline | One 500 MB volume; no latest deployment. |
| Redis | live | Offline | One 500 MB volume; no latest deployment. |

No web/application or worker/bot service was returned. No active deployment was returned. No Railway variables, logs or database records were read.

This is a provider inventory/status snapshot, not proof that no other external deployment exists. Do not describe ZooTasks as a live 24/7 cloud service until the app service, worker service, health checks, backups, restore tests and monitored rollback path are verified.

### 12.5 Official benchmark refresh — checked 2026-12-01

The table contains the 15 requested marketplaces, five engineering platforms and three AI/security references. “Evidence” is limited to what the official source states. Every ZooTasks application is a hypothesis until implemented and measured. Fees and payout rules are regional and can change; none of the foreign fee schedules below is a Bangladesh recommendation.

| Platform | Source date | Official source | Observable feature — evidence | ZooTasks implication — hypothesis |
|---|---|---|---|---|
| Upwork | Checked 2026-12-01; page current | [Freelancer Service Fee](https://support.upwork.com/hc/en-us/articles/211062538-Learn-about-the-Freelancer-Service-Fee) | Fee varies from 0–15% by contract; exact rate appears before proposal/offer; fee locks when contract begins; net-pay examples and refund treatment are documented. | Freeze a versioned fee calculation before claim; show gross, deductions, rounding, refunds and net reward. |
| Fiverr | Checked 2026-12-01; page current | [Your earnings page](https://help.fiverr.com/hc/en-us/articles/9234443621137-Your-earnings-page) | Earnings page separates available balance, future payments, transaction history and financial documents; freelancer receives 80% of order purchase amount before taxes. | Separate pending, approved, withdrawable and paid values; show task-level statements and tax treatment. |
| Freelancer.com | Checked 2026-12-01; page current | [Fees and charges](https://www.freelancer.com/feesandcharges) | Fee rules vary by project and payment type; employer and freelancer charges are itemized; milestone funding and dispute/arbitration terms are published. | Show buyer total and worker net separately; require verified funding before claim and retain dispute/release history. |
| PeoplePerHour | Checked 2026-12-01; official page dated 2021-12-08 | [Freelancer commission fees](https://support.peopleperhour.com/hc/en-us/articles/205218337-Freelancer-commission-fees) | The dated page describes 20%, 7.5% and 3.5% commission tiers by lifetime billing with a buyer. The source is old and is not evidence of the current rate card. | Do not copy these rates. Treat loyalty pricing as an experiment only after current terms, retention, legal and margin review. |
| Toptal | Checked 2026-12-01; page current | [Why 3%?](https://www.toptal.com/top-3-percent) | Toptal says its screening takes 3–8 weeks and typically accepts fewer than 3% of applicants; screening covers language/communication and domain skill. This is the provider's own claim. | Use a proportionate skill-verification path for specialist task categories; do not impose a slow expert screen on basic microtasks. |
| Workana | Checked 2026-12-01; page updated 2026-09-17 | [Commission calculation](https://help.workana.com/hc/en-us/articles/360041235874-How-is-the-commission-calculated-at-Workana) | Client service cost is 4.5%; freelancer commission is tiered at 20%, 10% after more than USD 300 paid by the same client, and 5% after more than USD 3,000. | Disclose both sides' fees and the exact relationship threshold; test whether a loyalty tier improves repeat demand without harming contribution margin. |
| Contra | Checked 2026-12-01; page updated 2026-08-06 | [Fees overview](https://help.contra.com/en/articles/9322934-fees-overview) | Client processing fees, platform fees and independent payout/FX fees are separated. The page lists plan- and payment-specific charges and says processor costs are visible at withdrawal. | Separate platform revenue from processor, FX and payout costs; show the actual method-specific deduction before confirmation. |
| Guru | Checked 2026-12-01; page current | [SafePay](https://www.guru.com/safepay/) | Employer funds a shared SafePay account before work; the freelancer works, employer reviews, then funds are released. Disputes can go to arbitration while funds remain. | Display a funding proof/state and an explicit review, release, refund and dispute path. Do not call unfunded tasks protected. |
| Airtasker | Checked 2026-12-01; UK service-fee page updated 2025-01-15; UK connection-fee page updated 2026-10-13 | [Tasker service fee](https://support.airtasker.com/hc/en-gb/articles/200294499-What-is-the-service-fee) · [UK connection fee](https://support.airtasker.com/hc/en-gb/articles/360031769372-What-is-the-Connection-Fee) | UK worker service fee is described as 12.5–20% plus tax and shown before offer; a separate buyer connection fee is shown before assignment. Both are UK-specific. | Label payer and purpose for each fee; never reuse a foreign fee schedule in Bangladesh. |
| Taskrabbit | Checked 2026-12-01; page current | [Trust & Support Fee](https://support.taskrabbit.com/hc/en-us/articles/46260504648731-What-s-the-Taskrabbit-trust-support-fee) | A client invoice can show a separate Trust & Support fee; the source says it does not reduce Tasker pay. Pricing display varies with local law. | Keep buyer-side charges separate from worker reward and localize disclosure rules by jurisdiction. |
| Clickworker | Checked 2026-12-01; page updated 2026-03-12 | [Payment methods](https://support-workplace.clickworker.com/support/solutions/articles/80000672350-what-payment-methods-are-available-) | Weekly bill runs, minimum payable amounts, tax details and available methods vary by country/provider. | Show only payout methods actually available to a member; show threshold, provider fee, currency and expected processing window. |
| Prolific | Checked 2026-12-01; page updated 2026-07-28 | [Underpaying studies](https://participant-help.prolific.com/en/articles/445043-underpaying-studies) | Minimum rate is GBP 6/USD 8 per hour; recommended rate is GBP 9/USD 12. Effective rate uses median actual completion time and adjustment payments can address underpaying studies. | Track measured active time and median net reward/hour by comparable task category; display sample size and avoid claims based on tiny cohorts. |
| Toloka | Checked 2026-12-01; page current | [About Toloka](https://toloka.ai/about) | Toloka describes post-verification, dynamic overlaps, cross-validation and golden sets as quality controls. | Use layered QA and gold tasks for high-risk categories; measure agreement and false rejection before automating acceptance. |
| UserTesting | Checked 2026-12-01; page updated 2025-04-23 | [Where's my payment?](https://support.usertesting.com/hc/en-us/articles/4405125498003-Where-s-my-payment) | Payments usually arrive 14 days after a test; Test History shows payment amount, status, scheduled date and upload time. | Show a task-level payout state, ETA and delay route; do not promise a universal payout time across countries/providers. |
| Microworkers | Checked 2026-12-01; FAQ current | [FAQ](https://www.microworkers.com/faq.php) | KYC is required to activate withdrawals; the FAQ says workers are notified after USD 1 in task earnings; withdrawal methods and minimums vary by country. | Explain when KYC is required before workers reach the threshold; minimize identity data and show country-specific payout eligibility. |
| Linear | Checked 2026-12-01; docs current | [Audit log](https://linear.app/docs/audit-log) | Enterprise audit log records workspace events for 90 days; only workspace owners can access it; events can be filtered and streamed to a webhook. | Use role-gated audit search, safe event metadata, explicit retention and monitored export. |
| Supabase | Checked 2026-12-01; docs current | [Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security) | RLS policies work with database grants; the service_role/secret key can bypass RLS and must never be exposed to clients. | Test grants and RLS together; keep privileged keys server-side; include cross-user denial tests. |
| Vercel | Checked 2026-12-01; changelog dated 2026-09-09 | [Protect production deployments](https://vercel.com/changelog/protect-production-deployments-for-free-on-every-plan) | Vercel Authentication can protect all project deployments, including production, on every plan; team defaults are available. | Keep private previews and not-yet-launched production routes protected until an explicit release decision. |
| Cloudflare | Checked 2026-12-01; docs updated 2026-11-17 | [Enforce MFA](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/mfa-requirements/) | Access supports identity-provider MFA and independent MFA. FIDO2/PIV are supported for infrastructure SSH applications; browser security keys use WebAuthn. | Require step-up authentication for sensitive Owner actions; do not confuse SSH-only FIDO2 modes with browser passkey ceremonies. |
| GitHub | Checked 2026-12-01; docs current | [Ruleset rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) | Required status checks can block merging until passing; rulesets can bind an expected source app for a check. | Require SG, SR, PG, independent review and deployment gates on the exact release-candidate SHA. |
| NIST AI RMF | Checked 2026-12-01; AI RMF 1.0 dated 2023-01-26; revision underway | [AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) | NIST describes AI RMF as voluntary and says AI RMF 1.0 is being revised. The Playbook organizes work under Govern, Map, Measure and Manage. | Maintain an AI risk register, accountable owner, test evidence, residual risk, incident path and rollback condition for each capability. |
| OWASP Agent Control Standard | Checked 2026-12-01; published 2026-09-01 | [Agent Control Standard](https://genai.owasp.org/resource/agent-control-standard-acs/) | ACS calls for inspectable, traceable and instrumentable agents and describes middleware hooks for runtime policy enforcement. | Enforce tool/resource permissions in a deterministic executor outside model context; bind approval to exact normalized action parameters. |
| OWASP AISVS | Checked 2026-12-01; AISVS 1.0 released 2026-06 | [AISVS 1.0](https://owasp.github.io/www-project-artificial-intelligence-security-verification-standard-aisvs-docs/) | AISVS 1.0 lists 191 testable requirements across 12 chapters and three verification levels; OWASP says Level 2 is the production target for systems handling sensitive data or consequential decisions. | Map applicable requirements to acceptance tests, threat scenarios and CI checks; record the exact AISVS version. |

#### Discontinued-platform lesson: Amazon Mechanical Turk

Amazon Mechanical Turk is not an active benchmark. Its official closure FAQ says it permanently closed on 2026-09-30. The official page describes a 30-day post-closure approval/rejection window for submitted HITs, final worker payments, requester balance refunds and transaction-history availability through 2027-01-28. This is a wind-down lesson only: ZooTasks needs a written closure plan for pending submissions, approvals, appeals, worker payouts, unused advertiser funding, refunds, tax records and historical statements. [Official closure FAQ](https://www.mturk.com/help).

### 12.6 Bangladesh legal and standards review

This is a product/security issue list, not legal advice. Obtain a Bangladesh-qualified legal and tax review of ZooTasks' actual funding, custody, wallet, payout and worker-contract model before enabling money movement.

- **Payment and Settlement Systems Act, 2024 (Act No. 09).** Section 4(2) prohibits a person, institution or company from operating a payment system or providing payment services without Bangladesh Bank licensing. Section 12 requires transaction information to be retained for 12 years by covered operators, participants and providers. Section 14 requires covered fees to be disclosed in advance and displayed conspicuously. Section 15(2) restricts platforms that accept public investment, lend, store money or originate financial transactions without Bangladesh Bank authorization. Counsel must determine whether any ZooTasks wallet, stored balance, escrow-like holding, pooled advertiser funding or payout activity falls within these provisions. [Section 4](https://bdlaws.minlaw.gov.bd/act-1496/section-54104.html) · [Section 12](https://bdlaws.minlaw.gov.bd/act-1496/section-54112.html) · [Section 14](https://bdlaws.minlaw.gov.bd/act-1496/section-54114.html) · [Section 15](https://bdlaws.minlaw.gov.bd/act-1496/section-54115.html).
- **Personal Data Protection Act, 2026 (Act No. 63).** The Act applies to covered processing connected with Bangladesh data subjects and services/monitoring. Sections 15–20 address accountability, transparency, purpose limitation, technical/organizational security, retention, records and breach notification. Section 1(3) postpones sections 23 and 31–35 until a later date set by Gazette after the stated 18-month period; check commencement notices rather than assuming all sections are already in force. [Act scope and commencement](https://bdlaws.minlaw.gov.bd/act-print-1692/section-print-57267.html) · [Sections 15–20](https://bdlaws.minlaw.gov.bd/act-1692/act-chapter-print-2696.html).
- **Cyber Security Act, 2026 (Act No. 81).** The definition section expressly includes AI software agents, LLMs and tools in its data/cyber context; section 18 addresses unlawful access. Apply server-side least privilege and auditable tool boundaries to AI integrations. [Definitions](https://bdlaws.minlaw.gov.bd/act-1710/section-57943.html) · [Section 18](https://bdlaws.minlaw.gov.bd/act-1710/section-57959.html).
- **Bangladesh Bank e-KYC guidance.** The 2026 e-KYC guideline was issued on 2026-03-11 and comes into force on 2026-09-01 for scheduled banks, finance companies, MFS providers, PSPs, PSOs and other payment services. Do not assume it directly licenses or regulates ZooTasks; confirm obligations with the licensed payment partner and counsel. [Bangladesh Bank circular](https://www.bb.org.bd/mediaroom/circulars/brpd/mar112026brpd-108e.pdf).
- **VAT and income tax.** Use the current NBR VAT and Income Tax Act/SRO register to determine registration, tax invoice, withholding and reporting duties. Do not hard-code a tax rate or assume freelancer tax treatment from another country. [NBR VAT Acts](https://nbr.gov.bd/regulations/acts/vat-acts/eng) · [NBR Income Tax Acts](https://nbr.gov.bd/regulations/acts/income-tax-acts/eng).
- **International standards.** Use NIST AI RMF for AI lifecycle governance; OWASP ACS and AISVS for agent/runtime controls and testable AI security; OWASP ASVS 5.0 for web-application verification; and W3C WCAG 2.2 AA as the accessibility target. WCAG 2.2 is a W3C Recommendation dated 2024-12-12. [OWASP ASVS 5.0](https://asvs.owasp.org/) · [WCAG 2.2](https://www.w3.org/TR/WCAG22/).

### 12.7 Owner panel and public/member website — refreshed design

#### Public task discovery

Every real task card should show, before claim:

- Gross reward and currency.
- Platform fee, payer, fee base and policy version.
- Payment-provider, payout or currency-conversion costs where known.
- Estimated net reward after known deductions.
- Estimated active minutes and a measured net/hour range only when the sample is sufficient.
- Funding state backed by the funding ledger/provider confirmation.
- Reserved and available capacity from the authoritative state machine.
- Eligibility, skills, proof requirements, review deadline and appeal route.
- Payout method availability and expected timing for the member's country.

Never label sample data as live. Do not use fake task counts, fake scarcity or guaranteed-income claims.

#### Member dashboard

Keep claimed, submitted, under review, approved, withdrawable and paid as separate states. Each task should show its review status, reason for rejection, appeal route, transaction reference and payout timing. Show gross reward, deductions and net amount in a task-level statement. Do not count a claim as completed work.

#### Owner panel — read-only by default

1. **Financial reconciliation:** verified funded amount, reserved rewards, approved unpaid rewards, paid rewards, refunds, reversals, chargebacks, processor/payout/FX costs, tax and contribution margin. Each metric needs a definition, date range and source.
2. **Campaign controls:** funded status, reserved slots, approved completions, expired/cancelled capacity and budget headroom. No manual balance editing.
3. **Worker economics:** median and percentile net reward per active hour by comparable task category, time-to-first-approved-earning, approval delay and payout failure. Suppress small cohorts.
4. **Quality and disputes:** review backlog, P50/P95 review time, rejection reasons, appeal reversal, repeat submissions and independently verified fraud loss. Do not expose raw private proof or personal risk profiles to general Owner roles.
5. **Governance:** role grants, passkey/device status, dual-control queue, policy versions, audit events, backup/restore status and release-gate evidence.
6. **AI Guardian:** agent identity, allowed tools/resources, policy decision, human approver, normalized action hash, expiry, result and rollback state. AI recommendations must not self-approve.

#### Security invariants

- Reward budget: paid rewards + approved unpaid rewards + reserved rewards must not exceed verified funded budget after documented refunds/adjustments. Define whether processing fees and taxes are funded separately before implementing the formula.
- Capacity: approved completions + active reservations must not exceed max_workers.
- completed_workers counts approved completions only; claim creation increments a reservation, not completion.
- Approval moves one reservation to approved exactly once. Rejection, cancellation and expiry release a reservation exactly once.
- Lock the campaign/parent budget row or use an equivalent serializable reservation ledger for concurrent approvals.
- Wallet credits are append-only, idempotent ledger events; cached balances must reconcile to the ledger.
- Owner, Finance, Support, Security and Auditor roles have separate scopes. Finance approval does not imply privilege-management permission.
- Use WebAuthn/passkeys, server-side user verification, step-up authentication, short sessions, CSRF protection, explicit revocation and recovery.
- Bind dual approvals to actor, operation, target, normalized parameters, policy version, expiry and a single-use nonce. Reject replay and parameter substitution.
- Audit records are append-only/tamper-evident and contain safe metadata only. No passwords, tokens, session identifiers, identity images, bank details or full task proofs in analytics/logs.
- AI tools use allowlists and a separate deterministic policy executor. If the policy service is unavailable, protected writes are denied. AI never directly changes wallet, payout, budget, privilege, migration or deployment state.
- Public/member UX is mobile-first and low-bandwidth: text-first pages, compressed assets, no autoplay, resumable proof submission, explicit retry/error state, keyboard/screen-reader support and WCAG 2.2 AA review.

### 12.8 Unit economics and ranked work

The 15% platform-fee pool remains a proposal only: 10% Owner allocation and 5% development/AI/operating allocation. It is not net profit and must not be described as guaranteed or sustainable until real costs and legal requirements are measured.

Define contribution margin as settled platform revenue less refunds/chargebacks, payment and payout/FX fees, applicable taxes, support/fraud costs, hosting/AI costs and other attributable variable operating costs. Define the fee denominator, rounding, refund reversals, recognition date and who pays each charge before implementation.

| Priority | Work | Acceptance measure |
|---|---|---|
| P0 | Exact-head release gates and migration lineage | 100% of required SG, SR and PG checks pass on the exact candidate SHA; independent review is recorded; missing or stale checks block merge. |
| P0 | Promotion/task funding and capacity state machine | Zero over-budget approvals and zero slot oversubscription in exact-boundary, replay, rejection and concurrent last-slot tests. |
| P0 | Wallet/ledger reconciliation | Zero unexplained difference between cached profile balances and authoritative ledger totals in the tested cases; no direct balance-edit path. |
| P1 | Public fee/net-reward disclosure | Every claimable task displays gross, known fees, estimated net and duration before claim; fee-policy version is recorded. |
| P1 | Worker time-to-earn measurement | Report median and percentile net reward/hour, time to first approved earning, review delay and payout failure by comparable task category; suppress small cohorts. |
| P1 | Read-only Owner finance dashboard | Every financial metric has a source, definition and reconciliation result; no write action is exposed. |
| P2 | Owner passkeys, RBAC and dual control | All high-risk actions require step-up and independent approval; replay, parameter-substitution and recovery tests deny unauthorized actions. |
| P2 | Privacy and accessibility | No raw PII/private proof in analytics; WCAG 2.2 AA keyboard/mobile checks and low-bandwidth retry tests pass. |
| P3 | AI Guardian | All tool calls are authorized outside model context; unauthorized writes are denied; policy outage fails closed; adversarial tests cover prompt injection, tool abuse and cost exhaustion. |

#### Implementation order

1. **Verify release integrity:** recheck current main, branch protection/rulesets and exact-head workflow coverage. Do not merge or deploy while required gates are missing or failing.
2. **Choose one migration lineage:** compare #62/#74 with #75; rehearse fresh and disposable legacy databases; inspect foreign-key semantics and historical-data behavior. Do not combine competing migration branches.
3. **Specify financial state transitions:** agree budget definition, reservation lifecycle, completion count, rejection/cancel/expiry behavior, idempotency and ledger reconciliation before writing financial logic.
4. **Build read-only Owner insights:** use only authorized, reconciled aggregates; no manual wallet or payout actions.
5. **Improve public/member UX:** add fee/net/time/funding/quality information only where authoritative backend data exists.
6. **Add Owner governance:** passkeys, RBAC, append-only audit and dual control with recovery and denial tests.
7. **Introduce AI assistance in shadow mode:** policy decisions and audit first; no autonomous financial or privileged execution.
8. **Run measured pilots:** stop experiments that reduce worker net/hour, increase disputes/fraud, weaken accessibility or create misleading earnings expectations.

### 12.9 Change boundary for this refresh

This refresh updates only this existing research document on the existing feature branch for PR #56. It does not change main, production code, financial behavior, wallet/payout/reward-budget logic, privileged access, migrations, Railway resources or deployment configuration. The documentation commit creates a new PR head; its exact SHA and automatically triggered checks must be read again after the update. No new issue or duplicate PR is required.
