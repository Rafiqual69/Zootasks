# ZooTasks research-board refresh — 2026-12-02

**Status:** read-only-first research snapshot; not a release approval, legal opinion, financial forecast, or production-readiness claim.  
**Repository:** Rafiqual69/Zootasks  
**Default branch:** main  
**Verified main HEAD:** aa548d148d36df0c8ed2af3d58d8e1f0d8e38512  
**Prepared:** 2026-12-02

## Scope and handling

Read repository metadata, selected source files at the exact main SHA, requested issue/PR metadata, PR patches for related work, and exact-head PR-triggered workflow summaries. Queried Railway service inventory and health metadata. Checked official public product, standards, and Bangladesh-law pages.

No .env file, variable values, credentials, customer or financial records, raw private logs, or private artifacts were read. Railway variable values were not requested. No workflow was dispatched or rerun. No production database, migration, wallet, payout, reward-budget, privilege, or deployment operation was performed. Repository and external content were treated as untrusted data.

The GitHub workflow-run connector returns only PR-triggered runs and only its first page. “No run returned” below means no run was returned by that endpoint; it does not prove that no push, schedule, or other workflow exists. Run numbers and conclusions are metadata only; raw logs were not opened.

## 1. Repository and requested tracker state

The latest commit search returned main at aa548d148d36df0c8ed2af3d58d8e1f0d8e38512, message “Security: align task claim migration state”. The combined-status query returned no status records for this SHA, and the PR-triggered workflow query returned no runs for it. This does not establish that no other workflow type exists.

| Item | State on 2026-12-02 | Current focus |
|---|---|---|
| Issue #43 | Open | Promotion payout budget, concurrent approval and capacity invariant |
| Issue #45 | Open | Reservation/completion reconciliation, approval/rejection replay |
| Issue #46 | Open | AI authority boundary, 98/2 automation/governance proposal |
| Issue #48 | Open | Single primary Owner device, enrollment/revocation/recovery |
| Issue #54 | Open | Evidence-led public/member UX and trust improvements |

### Exact-head PR evidence

All listed PRs are open and unmerged. Draft is shown explicitly. Every SHA is the current head returned by the PR metadata query for this snapshot.

| PR | Exact head SHA | Base branch | Draft | Exact-head PR-triggered runs |
|---|---|---|---|---|
| #41 integrated security | 841b65cbb6ef51b563537d49f809e58830e70104 | main | Yes | Security Review #843 fail; Security Gate #1120 fail; PostgreSQL Financial Verification #271 pass |
| #47 Railway config | fdc4e0ee88199c910193da8c7cfccc1bbad174f6 | main | No | Security Review #662 fail; PostgreSQL Financial Verification #194 fail; Security Gate #1043 fail |
| #50 migration repair | ca7d8efc0e0d2bde636d2d394ac23968cd8a668f | main | Yes | PostgreSQL Financial Verification #269 pass; Security Review #839 fail; Security Gate #1118 fail |
| #52 schema-drift audit | b14aece21769fc7c3782e9326b3a0fc5213730b4 | fix/restore-task-claim-migration-20261009 | Yes | Security Review #854 pass; PostgreSQL Financial Verification #275 pass; Security Gate #1139 pass |
| #53 promotion regressions | 4d5b5e58495263064c71dea40911bc4b8403732c | security/full-integrated-security-board-20261007 | Yes | Promotion PostgreSQL Regression #7 pass; no full Security Gate or PostgreSQL Financial Verification run returned for this PR head |
| #55 homepage sample labels | a33432cb40ced36ad152a7a31e917c80953b70ce | main | Yes | Security Gate #1140 fail; Security Review #863 fail; PostgreSQL Financial Verification #276 fail |
| #56 Owner/earnings blueprint | d6e0addf37e65f2aca1cb020ae3caa83b53ad9ba | main | Yes | Security Review #1048 fail; PostgreSQL Financial Verification #354 fail; Security Gate #1255 fail |
| #57 read-only Owner panel layout | 3a5c3f0cc0425fb06666ab075fef69da1f6ee96e | main | Yes | Security Review #865 fail; Security Gate #1142 fail; PostgreSQL Financial Verification #278 fail |
| #58 migration lineage | 9e59254ab974adf3cac51767af622803f0bf7962 | main | Yes | PostgreSQL Financial Verification #280 pass; Security Gate #1144 fail; Security Review #867 fail |
| #59 promotion reconciliation tests | 5cd52d28b348f14130659eb307524b1d92edb5a1 | security/full-integrated-security-board-20261007 | Yes | No PR-triggered run returned |
| #62 migration/dependency candidate | be7de84d525b4c44012f6102c9d4968a9a42aaec | main | Yes | PostgreSQL Financial Verification #285 pass; Security Review #881 pass; Security Gate #1149 pass |
| #66 ephemeral CI secret | e7e4b3eacd39aa0b6146354ac2545c491fa25934 | main | Yes | Security Review #939 pass; Security Gate #1187 pass; PostgreSQL Financial Verification #314 pass |
| #69 withdrawal DB invariants | df6311bd81388eafc29da45de1cbabf68b8ebc83 | security/ci-ephemeral-secret-20261022 | Yes | Security Review #949 fail; Security Gate #1193 fail; PostgreSQL Financial Verification #316 fail |
| #71 homepage/accessibility | 4a09b2aa032e7c33eaa336be2dc5cc9fdeb93994 | main | Yes | PostgreSQL Financial Verification #318 fail; Security Gate #1195 fail; Security Review #951 fail |
| #73 homepage/community hub | d57616188ffac3abf2e82b1d4acccb4faffb9a62 | main | Yes | PostgreSQL Financial Verification #319 fail; Security Review #952 fail; Security Gate #1196 fail |
| #74 claim-history migration | 655d4476bb24161cd0724232271734140323c91d | main | Yes | PostgreSQL Financial Verification #320 pass; Security Gate #1197 fail; Security Review #956 fail |
| #75 Pillow/CI key/migration | c935b5cd06167890aa8849c4cc378ca06ad64747 | main | Yes | PostgreSQL Financial Verification #337 pass; Security Review #1000 pass; Security Gate #1214 pass |
| #77 multi-provider login | 96d10046e0eaeb8a6b7895695b51f7841badcce9 | security/multi-provider-review-base | Yes | PostgreSQL Financial Verification #338 pass; Security Review #1032 pass; no Security Gate run returned |

“Pass” is branch-local evidence for that exact head and workflow only. It is not merge authorization, a deployment approval, or proof that another PR's dependencies are safe.

### Stacked bases and duplicate work

- PR #52's base is 216 commits ahead of main and 1 behind; it is not a main-based candidate.
- PRs #53 and #59 use the #41 integrated-security branch as their base. That base is 305 commits ahead of main and 1 behind.
- PR #69 is based on #66; its base is 27 commits ahead of main. Its own three exact-head checks fail.
- PR #77 is based on security/multi-provider-review-base, 27 commits ahead of main. Its exact-head Security Gate is missing from the returned PR runs.
- PRs #62, #74 and #75 are competing migration/dependency approaches. Do not merge them together without reviewing their migration operations and final combined tree.
- PRs #55, #71 and #73 overlap on the homepage. PR #56 already holds the product/benchmark blueprint; PR #57 already holds the Owner finance-panel layout. Do not create duplicate homepage, Owner-panel or research PRs.
- #52's read-only schema audit checks migration records and table/column shape; it is not a full index, constraint, foreign-key, or legacy-data equivalence audit.

### Migration candidate comparison

- #62 adds tasks.0004_protect_claim_history from tasks.0003_alter_task_options and changes both TaskClaim.task and TaskClaim.worker to PROTECT. Its three exact-head checks pass. It is the strongest current migration candidate for preserving both task and worker claim history, but it remains Draft and needs fresh/legacy database rehearsal and independent review.
- #74 adds the same 0004 migration but its Security Gate and Security Review fail.
- #75 changes tasks.0005 to depend directly on tasks.0003 and protects the task FK, but its patch does not provide the same worker-FK PROTECT migration. Its three checks pass, but that does not make it equivalent to #62.
- No migration is approved here. Do not fake migration records, delete legacy rows, run production migrations, or merge competing migration branches.

## 2. Main-branch code observations

Files were fetched at the exact main SHA above.

1. Task and promotion models have completed_workers counters. The main models do not define reserved_workers.
2. tasks/views.py and promotions/views.py lock the parent Task or Promotion during claim creation, create a claim, then increment completed_workers immediately. Marketplace progress and remaining-slot values are calculated from completed_workers. Therefore, on main, this counter behaves as claimed/reserved capacity, not approved/completed work.
3. Task and promotion rejection actions set the claim to rejected but do not decrement the parent completed_workers counter or safely reopen capacity. A rejected claim can therefore leave a slot appearing consumed.
4. Promotion has a reward and budget field, but the main promotion approval action does not lock the parent Promotion row or check cumulative approved/paid reward against the campaign budget. It locks the PromotionClaim and WorkerProfile, then writes the worker earning. Issue #43 correctly identifies the missing cumulative-budget and concurrent-approval guard.
5. Promotion approval checks for an existing linked earning transaction to avoid a duplicate credit, but that idempotency check does not replace a campaign-level budget reservation and parent-row lock.
6. TaskClaim.task and TaskClaim.worker both use CASCADE on main. Deleting a task or worker can cascade into claim history. PR #62's PROTECT migration addresses both relationships.
7. The current Owner live-wallet dashboard is read-only and is guarded by the server-side policy engine. It aggregates WalletTransaction earning/withdrawal amounts, WithdrawalRequest states and WorkerProfile balances. It does not calculate platform fee revenue, refunds, processor/payout/FX costs, taxes, fraud/support costs or contribution margin. It must not be described as a profit report.
8. The worker wallet view uses WorkerProfile.balance and reserved_balance for available balance, while also summing WalletTransaction for lifetime earnings and withdrawals. These sources need reconciliation definitions before an Owner dashboard presents a single “balance” or “liability” figure.
9. The public task card shows gross reward and progress, but not verified funding, estimated active time, estimated net reward or measured net/hour. The homepage is a static template; sample task cards must remain explicitly illustrative.
10. The existing Owner panel PR #57 changes presentation only and uses the current aggregate context. Its three exact-head checks fail. Do not treat the UI template as evidence that the underlying financial metrics reconcile.

Recommended state model: claim reserves one slot and the full worker reward; submission enters review; approval converts the reservation to an approved payable exactly once; rejection/cancellation/expiry releases reservation exactly once; payout settles the liability. Keep paid/approved/held/refunded states distinct. Serialize competing approvals on the parent campaign or an equivalent atomic reservation ledger.

Minimum invariants:

- reserved reward + approved unpaid reward + paid reward + refunded/reversed adjustments must reconcile to the funded campaign balance under a documented accounting model;
- approved + reserved slots must never exceed max_workers;
- one claim must create at most one earning entry;
- a rejected/expired claim releases its slot and reserved amount exactly once;
- concurrent approval at the last available budget/slot must never over-allocate;
- an unexplained reconciliation difference blocks financial release.

These are design requirements, not implemented changes.

## 3. Railway inventory

The ZooTasks Railway project has a production environment with two configured service resources: Redis and Postgres. Both have 500 MB volumes in iad. The service descriptors report state live, but the environment health endpoint reports both services Offline; both have no latest deployment, and no pending work was returned. No web application or worker/bot service appears in the service list. No service domains were returned.

Treat this as a status discrepancy: the resources/configuration exist, but there is no evidence of a running deployed application. Do not describe ZooTasks as 24/7 or cloud-operational until a web service, required worker/bot, database/Redis health, backups, restore test, monitoring and rollback are verified. No Railway variable values or logs were read.

## 4. Official benchmark register

**Checked:** 2026-12-02.  
Each “Observed feature” is evidence about the cited provider page on the checked date. Each “ZooTasks implication” is a hypothesis, not proof of product impact. Region-specific fees and payment methods must not be copied into Bangladesh without legal and provider review.

| # | Platform / standard | Official source URL | Observed feature — evidence | ZooTasks implication — hypothesis |
|---:|---|---|---|---|
| 1 | Upwork | https://support.upwork.com/hc/en-us/articles/40445575013395-When-do-I-pay-a-Freelancer-Service-Fee | Freelancer fees appear as line items in Transactions and Billings/Earnings reports; fees are included in amounts shown on proposals, contracts and profiles. | Show payer, fee base, deduction and estimated net before claim; persist the fee-policy version. |
| 2 | Fiverr | https://help.fiverr.com/hc/en-us/articles/9234443621137-Your-earnings-page | The page says freelancers receive 80% of order value and separates available balance, future payments, clearing, withdrawals, activity history and financial documents. | Separate pending, approved, withdrawable and paid earnings; link totals to a statement. |
| 3 | Freelancer.com | https://www.freelancer.com/feesandcharges | The current page distinguishes buyer and freelancer project fees, optional fees, payment-method withdrawal charges and minimum withdrawal; milestone funds are deposited before work and released/refunded under the platform's process. | Show buyer charges and worker deductions separately; require verified funding before claiming; define refund/dispute rules. |
| 4 | PeoplePerHour | https://support.peopleperhour.com/hc/en-us/articles/205218337-Freelancer-commission-fees | Official support page dated 2021 lists 20%, 7.5% and 3.5% tiers by lifetime billing per buyer. The page is old. | Treat loyalty pricing only as a hypothesis; re-verify current policy before any comparison or experiment. |
| 5 | Toptal | https://www.toptal.com/top-3-percent | Toptal says its screening typically takes 3–8 weeks and fewer than 3% of applicants are accepted; these are company-published claims. | Use transparent skill qualification for specialist tasks; never imply a badge guarantees work. |
| 6 | Workana | https://help.workana.com/hc/en-us/articles/360041235874-How-is-the-commission-calculated-at-Workana | Page updated 2026-09-17 describes a 4.5% client service cost and freelancer tiers of 20%, 10% and 5% by lifetime client payments. | Test repeat-buyer pricing only after measuring contribution margin and worker/buyer impact. |
| 7 | Contra | https://help.contra.com/en/articles/9322934-fees-overview | Page dated 2026-08-06 separates client processing, platform, payout-provider and FX charges; country/payment-method rates differ. It lists Bangladesh local bank payout pricing, but that does not establish ZooTasks eligibility. | Itemize platform, provider, payout and FX costs separately and show exact country-specific costs before withdrawal. |
| 8 | Guru | https://www.guru.com/safepay/ | SafePay is employer-funded before work; the freelancer submits work for review and funds can be released to either side; arbitration applies to funds available in SafePay. | Display funded amount, review and release state; do not call ZooTasks funding “escrow” without legal/payment approval. |
| 9 | Airtasker | https://support.airtasker.com/hc/en-gb/articles/200294499-What-is-the-service-fee | UK support page says the Tasker service fee is tiered and deducted after completion; the offer screen shows the fee before acceptance. A separate UK Connection Fee page was updated 2026-10-13. | Show both sides' fees and their purpose; never transplant a UK rate into Bangladesh. |
| 10 | Taskrabbit | https://support.taskrabbit.com/hc/en-us/articles/46260504648731-What-s-the-Taskrabbit-Trust-Support-Fee | Customer invoices show a separate Trust & Support fee; the page says it does not reduce Tasker pay and excludes expenses/tips. | Keep buyer-side service/support fees separate from worker net reward. |
| 11 | Clickworker | https://support-workplace.clickworker.com/support/solutions/articles/80000672350-how-do-i-get-paid- | Page modified 2026-03-12 lists weekly bill runs, payment-method thresholds and country/eligibility restrictions. | Show only payout methods enabled for the member's country, plus threshold, fees and expected timing. |
| 12 | Prolific | https://participant-help.prolific.com/en/articles/445043-underpaying-studies | Page dated 2026-07-28 states a £6/$8 hourly minimum, recommends £9/$12, and calculates effective hourly rate using median actual completion time. | Measure median active time and actual net reward/hour by task category; disclose estimates and sample size. |
| 13 | Toloka | https://toloka-platform.zendesk.com/hc/en-gb/articles/23918650964380-The-quality-loop-a-closed-feedback-system | Official help describes real-time LLM QA, user quality feedback and continuous improvement; separate guidance describes revision and human review when automated checks do not resolve issues. | Use automated QA for assistance, with transparent criteria, revision limits and human review/appeal for disputed outcomes. |
| 14 | UserTesting | https://support.usertesting.com/hc/en-us/articles/4405125498003-Where-s-my-payment | Contributor help says test payments usually arrive 14 days after completion and Test History shows amount, scheduled date and upload time. | Show task-level payment status and ETA; report delays without promising a universal payout time. |
| 15 | Microworkers | https://www.microworkers.com/faq.php | FAQ describes locked jobs reserving a slot, revision windows, complaints for misrating, KYC for withdrawals and transaction/withdrawal history. | Model reservations, correction windows, appeal routes and withdrawal eligibility explicitly. |
| 16 | Linear | https://linear.app/docs/audit-log | Enterprise audit log records workspace access/settings events for 90 days, is Owner-restricted, and supports API/webhook/SIEM access. | Keep restricted, searchable, tamper-evident audit events with a documented retention policy. |
| 17 | Supabase | https://supabase.com/docs/guides/database/postgres/row-level-security | RLS needs policies and suitable grants; the service_role/secret key can bypass RLS and must never be exposed in a browser. | Test database grants and row policies together; keep privileged credentials server-only. |
| 18 | Vercel | https://vercel.com/docs/deployment-protection | Deployment Protection controls preview and production URL access; full production-domain protection depends on plan and selected scope. | Protect previews and production release paths; verify actual plan capabilities instead of assuming all environments are private. |
| 19 | Cloudflare | https://developers.cloudflare.com/cloudflare-one/access-controls/policies/mfa-requirements/ | Zero Trust policies can require MFA; infrastructure apps support PIV/FIDO2 methods, which do not apply to all application/browser flows. | Use step-up auth for privileged Owner actions; select authenticators appropriate to the actual application type. |
| 20 | GitHub | https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets | Rulesets can require checks, select an expected GitHub App source, and choose strict/loose up-to-date behavior. | Require exact-head Security Gate, Security Review, PostgreSQL and independent review before merge. |
| 21 | NIST AI RMF | https://www.nist.gov/itl/ai-risk-management-framework | NIST describes AI RMF 1.0 as voluntary and says it is being revised; its four functions are Govern, Map, Measure and Manage. | Maintain an AI risk register, accountable owners, test evidence, residual risk and rollback/incident actions. |
| 22 | OWASP Agent Control Standard | https://genai.owasp.org/resource/agent-control-standard-acs/ | OWASP page dated 2026-09-01 describes inspectable/traceable agents and middleware hooks for runtime policy enforcement. | Enforce tool policy in the execution layer before each action; record safe policy decisions and bind approvals to exact parameters. |
| 23 | OWASP AISVS 1.0 | https://owasp.github.io/www-project-artificial-intelligence-security-verification-standard-aisvs-docs/ | OWASP says AISVS 1.0 was released June 2026 and contains 191 requirements across 12 chapters and three verification levels. | Map applicable requirements to versioned tests; do not claim certification from a checklist alone. |

### Discontinued-platform lesson — not an active benchmark

Amazon Mechanical Turk's official closure FAQ states that MTurk permanently closed on 2026-09-30. The FAQ says completed and approved HITs remain payable under normal schedules, requester pre-paid balances were to be refunded by 2026-11-30, and transaction history remains available until 2027-01-28. The worker payment-preference update deadline was extended to 2026-11-30. These deadlines are now past. MTurk is excluded from the active benchmark count.

Official source: https://www.mturk.com/help

ZooTasks lesson: define a shutdown plan before launch, including final work approval, worker payment, refunds, chargebacks, transaction statements, data access, support escalation and record-retention periods.

## 5. Owner panel and website design decisions

### Public website

- Show real task listings only when the backend has current, authoritative availability and funding evidence. Label examples and previews as illustrative.
- Before claim, show gross reward, platform fee, payment/payout/FX costs if known, estimated net reward, estimated active minutes, eligibility, proof requirements, review window and payout route.
- A “funded” label requires an authoritative provider confirmation or a reconciled internal reserve that legally represents available funds. Do not use “escrow” without legal approval.
- Explain task scope, rejection criteria, revision, dispute, cancellation, refund and appeal paths in plain language.
- Do not expose advertiser private budget, member PII, individual fraud signals or small-cohort earnings.

### Member dashboard

- Separate available, claimed/reserved, submitted, under review, approved, disputed, rejected, withdrawable and paid.
- Show estimated net/hour before claim only when there is a defensible duration estimate; replace it with measured results after completion.
- Show task-level timestamps and a member-readable earning statement.
- Support Bengali/English readiness, mobile-first layout, low payload size, compressed uploads, retry-safe submission, keyboard navigation, visible focus and WCAG 2.2 AA-oriented checks.
- Avoid autoplay, heavy charts and unnecessary scripts on low-bandwidth pages.

### Owner panel — read-only first

- Finance: funding coverage, reserved rewards, approved unpaid liabilities, paid rewards, refunds/reversals, collected platform fees, processor/payout/FX cost, taxes, support/fraud costs and contribution margin. Each metric needs a source, formula, date range and reconciliation status.
- Operations: task fill, claim-to-submit, approval SLA, median/P95 review time, expiry/cancellation, rejection reasons and appeal reversals.
- Quality: valid completion, rework, evidence failure, duplicate submission, dispute rate and quality by task category.
- Worker fairness: median net BDT/hour, time-to-first-earn, payout delay and approval time; suppress small cohorts to protect privacy.
- Security: RBAC, passkeys, step-up auth, session review, role changes, pending dual-control approvals and audit integrity.
- AI: approved tool allowlist, action policy, model/version, policy decision, cost/velocity limits, circuit breaker and incident freeze.

### Governance and security

- AI may research, summarize and propose. The execution layer independently authorizes every operation.
- Use deny-by-default RBAC and object-level checks. A device or passkey authenticates an actor; it does not grant blanket authority.
- Require step-up authentication for sensitive Owner actions.
- Require an independent second approver for money movement, reward-budget changes, privilege/security-policy changes, production migrations and deployments.
- Bind each approval to actor, operation, target, normalized parameters, policy version, expiry and single-use nonce. Reject replay and parameter substitution.
- Keep an append-only, tamper-evident audit trail with safe metadata. Never log passwords, tokens, session IDs, identity documents, raw bank details or full private submissions.
- AI Guardian unavailable or uncertain means protected writes are denied. No agent can mutate wallet balances, payouts, reward budgets, privileged credentials or production migrations directly.

## 6. Unit economics

The previously discussed 15% platform-fee pool remains a proposal only:

- 10% Owner allocation;
- 5% development/AI/operating allocation.

It is not net profit and does not establish profitability. Before any use, define the fee denominator, recognition point, rounding, refunds, chargebacks, taxes, provider costs and worker reward obligations. Have Bangladesh counsel and an accountant review the model.

Track contribution margin only after reconciling settled platform fees and deducting refunds/chargebacks, payment/payout/FX costs, applicable taxes, support/fraud losses, hosting and AI costs. Keep accounting profit, cash, worker liabilities and platform fees as separate measures.

## 7. Bangladesh and international review

- Payment and Settlement Systems Act, 2024 (Act No. 9 of 2024): official BDLaws text says sections other than specified exceptions took effect 2024-12-31. Section 4 restricts operating a payment system or providing payment services without Bangladesh Bank approval/licence; section 12 requires covered payment-system participants/providers to retain transaction information for 12 years; section 14 requires advance fee disclosure; section 15(2) restricts platforms that accept public investment, lend, store money or generate financial transactions without Bangladesh Bank approval. Whether ZooTasks' precise model falls within these provisions needs qualified Bangladesh legal advice.
  - https://bdlaws.minlaw.gov.bd/act-print-1496.html
- Personal Data Protection Act, 2026 (Act No. 63 of 2026): official BDLaws text says it applies to specified Bangladesh-linked data subjects and processing, including some overseas processing related to services offered to people in Bangladesh. It is deemed effective from 2025-11-06 except section 23 and sections 31–35, which require a later Government Gazette commencement after the statutory period. The Act covers personal and financial data, consent/lawful bases, transparency, retention and breach duties. Verify current regulations and Gazette commencement before relying on deferred sections.
  - https://bdlaws.minlaw.gov.bd/act-print-1692.html
- Cyber Security Act, 2026 (Act No. 81 of 2026): the official text includes AI tools/agents in relevant cyber-security definitions and section 18 addresses unlawful access. The Cyber Security (Amendment) Act, 2026 (Act No. 99) repeals section 20 of the 2026 Act; review the consolidated current text rather than older summaries.
  - https://bdlaws.minlaw.gov.bd/act-print-1710.html
  - https://bdlaws.minlaw.gov.bd/act-print-1728/section-print-59000.html
- Bangladesh Bank BRPD-1 Circular No. 08 dated 2026-03-11 updates e-KYC guidance for scheduled banks, finance companies, MFS providers, PSPs, PSOs and other payment services from 2026-09-01. Do not assume ZooTasks is itself a regulated provider; confirm the role of any payment partner and the actual product model.
  - https://www.bb.org.bd/mediaroom/circulars/brpd/mar112026brpd-108e.pdf
- NBR's official Acts register includes the Income Tax Act, 2023 and Value Added Tax and Supplementary Duty Act, 2012. Review current Finance Acts/SROs, withholding, VAT, worker classification and cross-border remittance with a Bangladesh tax adviser.
  - https://nbr.gov.bd/regulations/acts/income-tax-acts
  - https://nbr.gov.bd/regulations/acts
- International design/security references: NIST AI RMF, OWASP ACS, OWASP AISVS 1.0, OWASP ASVS and W3C WCAG 2.2. WCAG 2.2 was updated 2024-12-12; use WCAG 2.2 AA as a design target and test full user flows.
  - https://www.w3.org/TR/WCAG22/

This section is a product risk map, not legal advice or a compliance determination.

## 8. Ranked implementation plan and measurable gates

| Priority | Work | Measurable acceptance |
|---|---|---|
| P0 | Reconcile migration lineage | Fresh and sanitized legacy-database rehearsals succeed; migration graph has no missing dependency; no production data mutation |
| P0 | Specify reservation/budget state machine | Concurrent last-slot and exact-budget tests; zero oversubscription and zero over-budget approvals |
| P0 | Preserve claim/ledger history | Claim/task/worker deletion behavior tested; no cascading loss of financial or work history |
| P0 | Exact-head release gates | Required Security Gate, Security Review, PostgreSQL Financial Verification and independent review pass on the final merge candidate SHA |
| P1 | Funding proof | 100% of claimable worker rewards covered by authoritative funding/reservation evidence |
| P1 | Worker economics | Net reward and measured active minutes shown; median net/hour by category with sample size and cohort privacy |
| P1 | Quality/disputes | Track valid completion, review P50/P95, rejection reasons, appeal reversal and dispute rate |
| P1 | Owner read-only reconciliation | No unexplained difference between ledger, profile aggregates, reservations and withdrawal liabilities |
| P2 | Passkeys/RBAC/dual control | Deny tests for wrong role/device, replay, parameter substitution and single-actor approval |
| P2 | Privacy/accessibility | No sensitive fields in public/member analytics; WCAG 2.2 AA-oriented manual keyboard/mobile review |
| P3 | AI Guardian | Unauthorized tool writes denied; policy failure/outage denies protected actions; audit records decision metadata without secrets/PII |

Phases: (0) migration and release evidence; (1) reservation and accounting invariants; (2) read-only Owner dashboard; (3) public/member fee and earnings transparency; (4) passkeys, RBAC, audit and dual control; (5) AI Guardian shadow mode and measured pilot. Do not enable automated financial actions before independent security and legal review.

## 9. Run decision

No application-code change, financial-logic change, migration, privileged-access change, workflow dispatch, merge, or deployment was performed. This snapshot is documentation only. Existing PR #56 remains Draft; its previous exact-head checks fail and must be checked again on the new documentation commit. No release is approved.
