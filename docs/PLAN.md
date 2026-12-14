# Afterglow Kitchen — product plan

## Source and concept
The December 13, 2026 Ideabrowser email proposes an operator-run paid food club that preserves signature dishes after beloved restaurants close. Chefs supply originals and approve each weekly issue. The operator adapts dishes to home equipment, publishes recipes, grocery lists, stories and Q&A, and shares revenue.

## Release boundary
This public repository and Vercel site are a **fictional interactive demo**. Restaurants, chefs, recipes, members, contracts and money are invented. Data and role changes stay in the visitor's browser. No real payments, chef partnerships, rights verification, or access security are claimed. Demo recipes are visible in public source. Every relevant UI surface must say this.

## Principles
- Preserve attribution and consent: credit the former restaurant, chef, testers and rights holder; retain original yield, adaptation notes, substitutes, version history and simulated sign-off.
- Publish safely: require editorial and safety review for allergens, cross-contact, cooking temperatures, storage, scaling and risky techniques. Allergy information is advisory.
- Keep money auditable: illustrative price is $9/month. Net receipts equal collected cash less tax, refunds, chargebacks and processor fees. A 70% pool goes to chef and rights holder under their specific agreement; 30% goes to the operator. Use integer cents and deterministic rounding.
- Never fabricate live traction. Synthetic analytics, payouts and Q&A are visibly labeled.

## Personas
Visitor discovers clubs and samples. Free member follows and saves. Paid member cooks, plans groceries and asks questions. Chef contributes originals, approves adaptations and answers Q&A. Rights holder grants scoped permission. Recipe editor adapts and tests. Safety editor signs off. Moderator handles reports. Finance operator closes months. Support/admin handles members, agreements and audit. Production permissions require authenticated identity, resource ownership, rights grants and entitlements checked on the server. Demo persona switching is illustrative only.

## Full feature inventory
**Discovery:** home and mission, searchable directory, city/cuisine/dish filters, club and chef profiles, restaurant history, sample recipe, pricing, release calendar, FAQ, waitlist, gift and referral entry points, responsive SEO pages.
**Member:** monthly/annual/gift membership, cancel/pause/reactivate, receipts, archive, search, collections, bookmarks, notes, serving scaler, US/metric units, substitutions, large-type cook mode, timers, wake lock, read-aloud, print, offline saves, multi-recipe grocery aggregation, pantry exclusions, check-off, dietary settings, stories, weekly digest, Q&A, comments, cook logs and correction alerts.
**Editorial:** intake of original recipe and yield, permissions, image provenance, adaptation, test batches, tasting notes, version diffs, issue preview and release planner. State machine: draft → adapted → tested → safety reviewed → chef/rights-holder approved → scheduled → published → corrected/withdrawn. Published versions are immutable.
**Rights and safety:** agreements capture parties, geography, media, term, derivative permission, name/likeness, continued member access and revocation. Approvals bind actor, version and time. Food review covers allergens, cross-contact, temperatures, leftovers, storage, substitutes and high-risk processes.
**Community and support:** chef answers, moderation reports, action log, appeals, rate limits, abuse controls, help and refunds.
**Finance and growth:** subscriptions, taxes, invoices, refunds, disputes, promotions, referrals, gifts, double-entry ledger, monthly close, contractual splits, reserves, statements, payout reconciliation, expiry reminders.
**Insight/admin:** member cooking activity, chef subscribers/retention/earnings, editorial turnaround/corrections, operator MRR/churn/refunds/liability, roles, consent, export/deletion, status, incident and audit log. Demo metrics are synthetic.

## Architecture
Demo: TypeScript web app on Vercel, fictional seed content, browser-local interactions and reset. Pure modules implement ingredient scaling and normalized grocery sums, allergen advisories, approval state transitions, release visibility, rights expiry and integer-cent revenue splits. No secrets in source.
Production: server-rendered Next.js, Postgres migrations, object storage, real auth, server-side entitlements and permissions, payment webhooks, transactional mail, background jobs, audit trail, rate limiting, backups and monitoring. Paid recipe bodies must stay out of public bundles; requests enforce entitlement server-side. Adapter interfaces isolate demo services from production integrations.
Entities: User, RoleGrant, Chef, RightsHolder, Club, RestaurantStory, Recipe, RecipeVersion, Ingredient, TestBatch, SafetyReview, Agreement, RightsGrant, Approval, Release, Question, Answer, Report, Member, Subscription, Invoice, Refund, LedgerEntry, Allocation, Statement, Payout, AuditEvent, Consent.

## Step-by-step delivery and gates
0. Public repo, README, plan and assumptions. Claude reviews the plan.
1. App shell, fictional content, responsive design, persistent demo labeling and CI. Build/typecheck pass.
2. Discovery and member flow: club → sample → simulate subscription → archive → cook mode. Mobile smoke test.
3. Serving scaler, unit aggregation, weekly release and grocery planner. Deterministic tests.
4. Chef/editor studio, provenance, versioning and approvals. Invalid transitions fail.
5. Rights, safety, Q&A and moderation workflows. Revoked/unreviewed recipes cannot publish.
6. Finance/operator dashboard. Every cent reconciles in illustrative monthly close.
7. Growth, analytics, privacy and support demonstrations. All synthetic data marked.
8. Accessibility, keyboard/mobile testing, cross-role smoke test, copy/security audit.
9. Vercel release and link documented in README.
After common types are stable, member UI, editorial/rights and finance/domain can proceed in parallel; an integrator owns shared interfaces. Claude reviews diffs and test evidence at each gate.

## Production prerequisites
Real chef and rights-holder agreements, recipe and likeness clearance, editorial food-safety process, terms/privacy/tax/payout review, secure auth, server-side authorization, Stripe test webhook reconciliation, no paid content in client bundles, email consent, backups, monitoring, abuse response and security review. Real money and real restaurant material stay disabled until these pass.

## Assumptions to validate
$9 is an illustrative midpoint of the email's $8–12 range. The 70% is a collective chef/rights-holder pool, split by individual agreement. Annual price, geography, refund policy, source rights, chef supply and member willingness to pay need research. The email's market statistics are hypotheses, not demo-site claims.

## Claude review resolutions

- The illustrative $9/month buys access to **one club**. A future bundle requires a separate allocation policy; it cannot reuse the one-club formula. Waitlist, gifts and referrals in the public demo send nothing and store no server-side emails.
- An approval matrix in each agreement specifies whether chef, rights holder, or both must sign. If the chef is unavailable and chef approval is required, publication stops. A substantive edit after safety or chef sign-off creates a new version and restarts the relevant reviews.
- Published versions are immutable. Correction creates a new version with a new review chain. Withdrawal hides future access and triggers a notice for anyone who saved or downloaded it; offline and printed copies cannot be recalled, a limitation that must be disclosed. Rights are rechecked at publish time, not just schedule time.
- The ledger allocates rounding remainders by deterministic largest remainder, with party ID as a tie-breaker. Annual and gift receipts are recognized by service period; unredeemed gifts stay a liability. Paused memberships do not generate new receipts. Late refunds or chargebacks create an adjustment in the next open period rather than rewriting a closed ledger. Reserve and promotion funding are explicit contract variables; no payout promise is made until those rules are agreed.
- User means the identity record; Member means a club-specific relationship. The production model also needs tester, issue, collection, bookmark, note, cook log, comment, gift, referral, promotion, waitlist, moderation action, appeal, media asset/provenance and grocery preference records.

