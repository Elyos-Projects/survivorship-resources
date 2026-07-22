# Survivorship-Resources — TASKS.md

> Status: Draft · Version: 0.1.0 · Last updated: 2026-06-28 · Owner: TBD (maintainer) · Lane: donated

Backlog for **survivorship-resources** (slug: `survivorship-resources`), an open, verified,
**region-aware directory of cancer survivorship/late-effects resources** plus **oncologist- and
patient-advocate-reviewed** plain-language educational content, built only from **open-access /
aggregate / de-identified, license-verified** sources. See `PLAN.md` for full context.

**Binding cancer guardrails (apply to every task):** open/aggregate/de-identified sources ONLY
(controlled-access/identifiable patient data OUT OF SCOPE); **verify + record each source's license
before use**; **provenance on every assertion/entry**; **no medical advice** — patient-facing content
is education only, carries "**not medical advice — consult your care team**," and is **riskTier high,
blocked from publishing without recorded oncologist + patient-advocate sign-off**; **crisis/helpline
info must be live-verified, region-correct, and withheld when stale**; **region-awareness is a safety
property**; **for-profit entries are flagged and never preferentially ranked**.

No partner clinic/advocacy org/requestor or expert reviewers are yet secured, so every
delivery-dependent task carries `requestor: TO BE SECURED` and `verifiedNeed: false`.

## How these tasks map to Hee-Lee Oss

Each task becomes a Hee-Lee Oss **Task JSON** validated against `packages/schema/src/schemas.ts`. Field
mapping:

- **id** — stable slug `survivorship-resources-<area>-NNN` (e.g. `survivorship-resources-policy-001`).
- **title** — the title in the milestone table.
- **project** — `survivorship-resources`.
- **type** — `code | research | writing | data | design-spec | maintenance`.
- **lane** — `donated` (default; no funded tasks planned. Any `funded` task must add
  `fundedBudgetUsd` with a hard cap).
- **priority** — `high | medium | low`.
- **domain** — array, e.g. `["cancer","survivorship","health","open-data"]`.
- **riskTier** — `low | medium | high`. **Patient-facing educational content = high**;
  **crisis/helpline data = high (safety-critical)**; verified factual entries / source vetting =
  `medium`; pure tooling/schema/site = `low`.
- **urgent** — boolean (no urgent tasks at cold-start).
- **deliverable** — `pr | dataset | document | translation`.
- **tokenEstimate** — `small | medium | large` (maps to the Size column).
- **status** — `open | in-progress | review | delivered | done` (all start `open`).
- **context / objective / acceptanceCriteria[] / resources[] / output** — per task.
- **requestor** — partner/steward/expert; `TO BE SECURED` where unknown.
- **verifiedNeed** — `true` only once a specific partner/need is confirmed; **currently `false`
  everywhere** (no partner secured).
- **outputLicense** — content/dataset: `CC-BY-4.0` (CC-BY vs CC0 is an open governance decision for
  the dataset); tooling code: `MIT`.

Size legend: small ≈ `small`, med ≈ `medium`, large ≈ `large`.
Reviewer "Expert (onco+advocate)" = credentialed **oncologist/survivorship clinician AND patient
advocate** (HIGH-tier sign-off, **TO BE SECURED**).

---

## Milestone M0 — Editorial/safety policy, schema & cold-start

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| survivorship-resources-policy-001 | Editorial & safety policy spec (cancer guardrails, "not medical advice", refused-content set, crisis-line verification protocol, expert-review gate) | design-spec | medium | high | document | — | Expert (onco+advocate) + Maintainer |
| survivorship-resources-scope-002 | Pilot region + late-effect topic scope selection (scored criteria) — gates M2–M6 | research | small | medium | document | — | Maintainer + Expert (onco+advocate) |
| survivorship-resources-schema-003 | Directory entry schema + Ajv validation in CI (region, provenance, cost/forProfit, crisis flag, lastVerified/validUntil required) | code | medium | low | pr | — | Maintainer |
| survivorship-resources-sourcing-004 | Source-vetting / license-clearance framework + Source register format (open/aggregate/de-identified only) | design-spec | small | medium | document | 001 | Maintainer + Expert (onco+advocate) |
| survivorship-resources-repo-005 | Monorepo + pnpm + TS/ESM + CI (build/test/lint) skeleton | code | small | low | pr | — | Maintainer |

**Acceptance criteria — key tasks**

- **survivorship-resources-policy-001** (editorial & safety policy spec)
  - States the **binding cancer guardrails** as release gates: open/aggregate/de-identified sources
    ONLY (controlled-access/identifiable data out of scope); per-source license verification before
    use; provenance on every assertion/entry.
  - Mandates the persistent **"general education, not medical advice — consult your care team"** frame
    on all patient-facing surfaces and the **education-only** scope (no individualized advice/triage/
    treatment/screening recommendations).
  - Enumerates the **refused-content set** in testable terms: individualized medical advice; for-profit
    promotion/ranking/referral; unverified crisis numbers; copyrighted-text reuse; controlled/
    identifiable data; region-misdirection.
  - Specifies the **crisis/helpline verification protocol**: live-verify against operator's official
    source, mandatory **second check**, region + hours capture, short re-verify cadence, and
    **withhold-on-stale** at runtime; an unverifiable line is **not listed**.
  - Defines the **HIGH-tier expert-review gate**: no patient-facing educational content publishes
    without recorded **oncologist + patient-advocate** sign-off (version-scoped); expert veto on
    "safe to publish."
  - Reviewed and signed off by the credentialed reviewers (recorded in the reviewers ledger).

- **survivorship-resources-scope-002** (pilot region + topic selection)
  - Scores candidate regions against explicit criteria: (1) authoritative survivorship sources
    open/citable with clear reuse terms; (2) clear survivor population + partner candidate; (3)
    available oncologist + advocate reviewers for the region/language; (4) tractable starter topic set
    (e.g. cardiotoxicity, fertility/endocrine, psychosocial, financial toxicity).
  - Records the decision (or shortlist + the fixed **2026-08-31** decision deadline) with rationale;
    the chosen region/topics become a dependency for M2–M3.

- **survivorship-resources-schema-003** (entry schema)
  - Schema **requires** `region`/`regionServed`, ≥ 1 `source` (with retrievalDate + licenseStatus),
    `cost`, `forProfit`, `isCrisisLine`, `lastVerified`, `validUntil`, `verificationMethod`.
  - Ajv validation runs in CI; an entry missing region or provenance **fails the build**.
  - Includes the late-effect topic + audience (pediatric/AYA/adult/caregiver) enums.

- **survivorship-resources-sourcing-004** (source-vetting framework)
  - Defines the per-source checklist: confirm open/aggregate/de-identified; verify + **record** reuse
    terms; assign usage mode (**cite-and-link default** vs. reuse-with-attribution); record provenance.
  - Source register format captures name, citation, URL, retrievalDate, licenseStatus, usage mode.
  - A source with **unverified terms cannot be used** downstream.

**M0 Definition of Done:** editorial & safety policy spec (expert-reviewed) merged with the cancer
guardrails, "not medical advice" framing, refused-content set, and crisis-line verification protocol;
directory entry schema + Ajv validation green in CI (region + provenance required); source-vetting
framework + Source register format defined; TS/ESM/pnpm skeleton + green CI; **pilot region + topic
scope selected (or shortlisted with a fixed decision)** so M2+ builds against the right corpus and
reviewer profile.

---

## Milestone M1 — Source vetting, provenance & verification pipeline

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| survivorship-resources-sources-006 | Vet + license-clear first sources; populate Source register (incl. aggregate SEER/GLOBOCAN context terms) | data | medium | medium | dataset | 002, 004 | Maintainer + Expert (onco+advocate) |
| survivorship-resources-verify-007 | Verification pipeline: provenance-coverage, link-checker, region-scoping, for-profit-flag checks + staleness fail-safe | code | large | medium | pr | 003 | Maintainer |
| survivorship-resources-crisis-008 | Crisis-line live-verification protocol implementation (second check + region match + withhold-on-stale) | code | medium | high | pr | 003, 007 | Crisis-line verification owner + Expert (onco+advocate) |
| survivorship-resources-region-009 | Region taxonomy + `regionServed` granularity rules (zero region-mismatch) | data | small | medium | dataset | 003 | Maintainer |

**Acceptance criteria — key tasks**

- **survivorship-resources-sources-006** (source vetting)
  - Each source confirmed open/aggregate/de-identified; reuse terms **verified and recorded**; usage
    mode assigned (cite-and-link vs. reuse-with-attribution); provenance captured.
  - SEER/GLOBOCAN included **only as aggregate context** with attribution terms recorded.
  - Expert sign-off recorded before sources are enabled for content.

- **survivorship-resources-verify-007** (verification pipeline)
  - **Provenance-coverage** test fails CI if any entry lacks a `source`.
  - **Link-checker** flags dead/broken links (0 at publish); **region-scoping** test fails on a
    resource presented outside its `regionServed`; **for-profit-flag** coverage enforced.
  - **Staleness fail-safe**: entries past `validUntil` are auto-flagged (or **withheld** for
    crisis/HIGH-tier) and queued for re-verification; a staleness test asserts no entry serves as
    current past its window.

- **survivorship-resources-crisis-008** (crisis-line verification)
  - Each crisis/helpline entry **live-verified** against the operator's official source with a
    **mandatory second check**; `regionServed` + hours captured; unverifiable line **not listed**.
  - At runtime a crisis entry past `validUntil` is **withheld** (not just flagged) until re-verified.
  - Shortest re-verification cadence applied and tested.

**M1 Definition of Done:** first sources license-verified and recorded in the Source register;
verification pipeline (provenance-coverage, link-check, region-scoping, for-profit-flag, staleness
fail-safe) implemented and passing on fixtures; region taxonomy defined; crisis-line live-verification
(second check + withhold-on-stale) implemented and tested.

---

## Milestone M2 — Verified directory (facts, MEDIUM tier)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| survivorship-resources-directory-010 | Pilot region verified directory entries (orgs/programs/clinics/peer-support/financial-aid), provenance + region + cost/forProfit | data | large | medium | dataset | 006, 007, 009 | Maintainer + Expert (onco+advocate) |
| survivorship-resources-helplines-011 | Pilot region verified helpline/crisis-line entries (live-verified, region-matched) | data | medium | high | dataset | 008, 009 | Crisis-line verification owner + Expert (onco+advocate) |

**Acceptance criteria — key tasks**

- **survivorship-resources-directory-010** (verified factual directory)
  - Every entry validates against the schema and carries ≥ 1 `source`, `region`/`regionServed`,
    `cost`, `forProfit` flag, `lastVerified`, `validUntil`, `verificationMethod`.
  - **0 broken links, 0 region mismatches** at publish; for-profit entries flagged and **not**
    preferentially ranked; no copyrighted source text copied (cite-and-link).
  - Entries cover the pilot topic set; license/provenance review passed. **No educational
    interpretation** (deferred to M3).

- **survivorship-resources-helplines-011** (verified helplines)
  - Every helpline/crisis entry live-verified + second-checked, region-matched, hours captured;
    **0 unverified crisis lines** shipped; withhold-on-stale active.

**M2 Definition of Done:** pilot region's verified, region-aware **factual** directory published with
full provenance and 0 broken links / 0 region mismatches / 0 unverified crisis lines; license +
provenance reviewed. A safe, useful artifact exists even if M3 expert reviewers slip.

---

## Milestone M3 — Patient-facing educational content (HIGH tier, expert-gated)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| survivorship-resources-content-012 | Plain-language late-effect explainers (pilot topics), sourced, "not medical advice", grade 6–8 | writing | large | high | document | 006, 010 | Expert (onco+advocate) |
| survivorship-resources-signoff-013 | Oncologist + patient-advocate sign-off pass on all M3 content (version-scoped, recorded) | research | medium | high | document | 012 | Expert (onco+advocate) |

**Acceptance criteria — key tasks**

- **survivorship-resources-content-012** (educational explainers)
  - One explainer per pilot late-effect topic; **education only** (no individualized advice/triage/
    treatment/screening recommendations); **every statement sourced** (provenance coverage).
  - Carries the persistent **"general education, not medical advice — consult your care team"** frame;
    written to a **grade 6–8** reading level; links to the relevant verified directory entries.
  - Drafted from vetted sources only (no copyrighted text copied); LLM used only for drafting, never
    as a source of facts/citations.

- **survivorship-resources-signoff-013** (expert sign-off)
  - **Oncologist + patient-advocate** sign-off recorded (version-scoped) for **100%** of M3 content
    before publish; advocate plain-language sign-off recorded; reviewer COI recusals applied.
  - Any "do not publish" by the expert **blocks** publication (veto); disagreements logged/escalated.

**M3 Definition of Done:** plain-language explainers for the pilot topic set, sourced, "not medical
advice"-framed, grade 6–8, and **oncologist + patient-advocate signed off** (recorded). *(Gated on
secured expert reviewers — TO BE SECURED; absent reviewers the project holds at M2.)*

---

## Milestone M4 — Publish, accessibility, eval & hardening

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| survivorship-resources-site-014 | Accessible static directory (WCAG 2.2 AA, region selector, topic filter, plain language) + CC-BY open-data export | code | large | medium | pr | 010, 011, 012 | Maintainer + Expert (onco+advocate) |
| survivorship-resources-eval-015 | Accuracy/groundedness spot-check eval (sample entries + explainers vs. source, region, currency) + scheduled re-verification job | code | medium | high | pr | 007, 010, 012 | Maintainer + Expert (onco+advocate) |

**Acceptance criteria — key tasks**

- **survivorship-resources-site-014** (publish + export)
  - Core flows meet **WCAG 2.2 AA**; region selector ensures region-correct results; topic filter
    works; plain-language UI; "not medical advice" frame present on every patient-facing surface.
  - CC-BY-4.0 open-data export generated with attribution preserved; no restricted-license text copied.

- **survivorship-resources-eval-015** (eval + scheduled re-verification)
  - A sampled audit verifies entries/explainers against their **source**, **region**, and
    **currency**; failures block release.
  - Scheduled link-check + re-verification job runs continuously; staleness fail-safe verified
    end-to-end (crisis withheld-on-stale).

**M4 Definition of Done:** accessible published directory (WCAG 2.2 AA) + CC-BY open-data export;
link-check/staleness/region checks in CI **and** a scheduled job; accuracy/groundedness spot-check
eval passes; partner-onboarding/distribution runbook ready.

---

## Milestone M5 — Partner adoption & handoff (the deed)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| survivorship-resources-partner-016 | Secure distribution partner + steward; independent guardrail/verification audit; expert sign-off current | research | medium | high | document | 013, 014, 015 | Steward + Expert (onco+advocate) |
| survivorship-resources-handoff-017 | Partner distributes to survivors; ≥ 1 survivor uses it to reach a resource (recorded) | maintenance | medium | high | document | 016 | Steward + Expert (onco+advocate) |

**Acceptance criteria — key tasks**

- **survivorship-resources-partner-016** (secure partner + audits)
  - A real survivorship program / advocacy nonprofit / follow-up clinic is secured; steward assigned;
    `verifiedNeed` flips to `true`.
  - Independent audit of verification + region-correctness + crisis-line currency; all educational
    content has current recorded oncologist + advocate sign-off; license/provenance confirmed.
  - Driven by the **dated partner-acquisition plan** (region by 2026-08-31, experts by 2026-10-31,
    partner by 2026-12-31). If no partner by **~2027-03-31**, apply the **build-vs-mothball/pivot
    rule** (PLAN exec summary): hand the verified dataset + schema to an existing cancer-information
    charity (pivot) or mothball to maintenance-only — recorded in governance — rather than publish to
    no real beneficiary.

- **survivorship-resources-handoff-017** (closed loop — the deed)
  - The partner distributes the directory to a real survivor audience (attested); ≥ 1 survivor
    demonstrably uses it to find/contact a resource (recorded with partner confirmation).
  - All guardrails in force; "not medical advice" upheld; helplines current.

**M5 Definition of Done:** project-level **Definition of Shipped** met — a real partner distributes to
survivors and ≥ 1 survivor reaches a resource through it, with license-verified sources, recorded
provenance, expert-signed-off content, region-correctness, and live-verified helplines all in force.
*(Gated on a secured partner — TO BE SECURED.)*

---

## Milestone M6 — Sustain & scale (post-delivery)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| survivorship-resources-ops-018 | Maintenance rotation + re-verification cadence + outcomes tracking + gated second-region process | maintenance | medium | medium | document | 017 | Maintainer + Steward |

**Acceptance criteria — survivorship-resources-ops-018**
- Named maintenance rotation; **crisis-line shortest re-verify cadence**; content re-review +
  **re-sign-off** on cited-guideline updates or window lapse.
- Outcomes tracked (survivors reached, resources reached, region-mismatch = 0, broken-link/stale
  counts) — **not** engagement/vanity metrics.
- Documented, **expert-gated** process for adding a second region/topic set (full re-vetting +
  re-sign-off).

**M6 Definition of Done:** project sustainably maintained with currency enforced at runtime, outcomes
tracked, a rotation owning it, and a gated expansion process.

---

## Backlog / future

| ID | Title | Type | Size | Risk | Deliverable | Notes |
|---|---|---|---|---|---|---|
| survivorship-resources-region2-019 | Second region content + helpline pack | data | large | high | dataset | Only after M6; full source-vetting + expert sign-off + crisis re-verify |
| survivorship-resources-i18n-020 | Translate vetted content into additional languages | writing | medium | high | translation | Per-language clinical + advocate review; "not medical advice" preserved |
| survivorship-resources-pediatric-021 | Pediatric/AYA late-effects expansion (long-term follow-up) | writing | large | high | document | Specialist reviewer profile; COG-style follow-up guidance cite-and-link |
| survivorship-resources-careplan-022 | Generic (non-personalized) survivorship-care-plan question prompts | writing | medium | high | document | Education only; NEVER ingests individual health data; expert-gated |
| survivorship-resources-import-023 | Partner import adapter for the open dataset (CC-BY/CC0) | code | small | low | pr | Supports pivot fallback (hand dataset to existing charity) |

---

## Generated task index

> Auto-generated by `hee-lee-oss/task-decomposition` on 2026-06-29. All 23 files are schema-valid.
> Seed file (pre-existing): `tasks/survivorship-resources-policy-001.json`
> Generated files (22): tasks 002–023 below.

| File | ID | Title | Type | Risk | Deliverable | Status |
|---|---|---|---|---|---|---|
| tasks/survivorship-resources-policy-001.json | survivorship-resources-policy-001 | Editorial & safety policy spec | design-spec | high | document | open |
| tasks/survivorship-resources-scope-002.json | survivorship-resources-scope-002 | Pilot region + late-effect topic scope selection | research | medium | document | open |
| tasks/survivorship-resources-schema-003.json | survivorship-resources-schema-003 | Directory entry schema + Ajv validation in CI | code | low | pr | open |
| tasks/survivorship-resources-sourcing-004.json | survivorship-resources-sourcing-004 | Source-vetting / license-clearance framework | design-spec | medium | document | open |
| tasks/survivorship-resources-repo-005.json | survivorship-resources-repo-005 | Monorepo + pnpm + TS/ESM + CI skeleton | code | low | pr | open |
| tasks/survivorship-resources-sources-006.json | survivorship-resources-sources-006 | Vet + license-clear first sources; populate Source register | data | medium | dataset | open |
| tasks/survivorship-resources-verify-007.json | survivorship-resources-verify-007 | Verification pipeline: provenance-coverage, link-checker, region-scoping, for-profit-flag + staleness fail-safe | code | medium | pr | open |
| tasks/survivorship-resources-crisis-008.json | survivorship-resources-crisis-008 | Crisis-line live-verification protocol implementation | code | high | pr | open |
| tasks/survivorship-resources-region-009.json | survivorship-resources-region-009 | Region taxonomy + regionServed granularity rules | data | medium | dataset | open |
| tasks/survivorship-resources-directory-010.json | survivorship-resources-directory-010 | Pilot region verified directory entries | data | medium | dataset | open |
| tasks/survivorship-resources-helplines-011.json | survivorship-resources-helplines-011 | Pilot region verified helpline/crisis-line entries | data | high | dataset | open |
| tasks/survivorship-resources-content-012.json | survivorship-resources-content-012 | Plain-language late-effect explainers (pilot topics) | writing | high | document | open |
| tasks/survivorship-resources-signoff-013.json | survivorship-resources-signoff-013 | Oncologist + patient-advocate sign-off pass on all M3 content | research | high | document | open |
| tasks/survivorship-resources-site-014.json | survivorship-resources-site-014 | Accessible static directory + CC-BY open-data export | code | medium | pr | open |
| tasks/survivorship-resources-eval-015.json | survivorship-resources-eval-015 | Accuracy/groundedness spot-check eval + scheduled re-verification job | code | high | pr | open |
| tasks/survivorship-resources-partner-016.json | survivorship-resources-partner-016 | Secure distribution partner + steward; independent audit | research | high | document | open |
| tasks/survivorship-resources-handoff-017.json | survivorship-resources-handoff-017 | Partner distributes to survivors; survivor reaches a resource (recorded) | maintenance | high | document | open |
| tasks/survivorship-resources-ops-018.json | survivorship-resources-ops-018 | Maintenance rotation + re-verification cadence + outcomes tracking | maintenance | medium | document | open |
| tasks/survivorship-resources-region2-019.json | survivorship-resources-region2-019 | Second region content + helpline pack | data | high | dataset | open |
| tasks/survivorship-resources-i18n-020.json | survivorship-resources-i18n-020 | Translate vetted content into additional languages | writing | high | translation | open |
| tasks/survivorship-resources-pediatric-021.json | survivorship-resources-pediatric-021 | Pediatric/AYA late-effects expansion (long-term follow-up) | writing | high | document | open |
| tasks/survivorship-resources-careplan-022.json | survivorship-resources-careplan-022 | Generic (non-personalized) survivorship-care-plan question prompts | writing | high | document | open |
| tasks/survivorship-resources-import-023.json | survivorship-resources-import-023 | Partner import adapter for the open dataset (CC-BY/CC0) | code | low | pr | open |

---

## Example task JSON

Complete, schema-valid Task JSON for the first M0 task (`survivorship-resources-policy-001`):

```json
{
  "id": "survivorship-resources-policy-001",
  "title": "Editorial & safety policy spec (cancer guardrails, not-medical-advice framing, crisis-line verification protocol, expert-review gate)",
  "project": "survivorship-resources",
  "type": "design-spec",
  "lane": "donated",
  "priority": "high",
  "domain": ["cancer", "survivorship", "health", "open-data", "safety"],
  "riskTier": "high",
  "urgent": false,
  "deliverable": "document",
  "tokenEstimate": "medium",
  "status": "open",
  "context": "survivorship-resources is an open, verified, region-aware directory of cancer survivorship/late-effects resources plus plain-language educational content for survivors and caregivers. Cancer survivors face late and long-term effects and a fragmented, often region-specific and out-of-date landscape of services and helplines; misdirection (a stale crisis number, a closed program, a for-profit clinic shown as neutral, or an out-of-region resource) is actively harmful. The project's value is verification, provenance, region-awareness, and currency over information that already exists. Binding cancer guardrails apply: open-access/aggregate/de-identified sources ONLY (controlled-access and identifiable patient data are out of scope); per-source license verification before use; provenance on every assertion; no medical advice (education only, 'not medical advice - consult your care team'); patient-facing content is riskTier high and cannot publish without oncologist + patient-advocate sign-off; crisis/helpline info must be live-verified and region-correct. This is the cold-start task that writes that safety contract before any content is built. No partner or credentialed reviewers are yet secured.",
  "objective": "Write the authoritative editorial & safety policy specification that all later schema, content, and tooling must implement and be tested against: the binding cancer guardrails as release gates, the education-only / 'not medical advice' framing, the refused-content set, the crisis/helpline live-verification protocol (second check + region match + withhold-on-stale), the per-source license-verification requirement, the provenance-on-every-assertion rule, and the HIGH-tier oncologist + patient-advocate sign-off gate (with expert veto on 'safe to publish').",
  "acceptanceCriteria": [
    "States the binding cancer guardrails as release gates: open-access/aggregate/de-identified sources ONLY (controlled-access/identifiable patient data out of scope; SEER/GLOBOCAN aggregate context only); per-source license verification recorded before use; provenance on every assertion and directory entry",
    "Mandates the persistent 'general education, not medical advice - consult your care team' frame on all patient-facing surfaces and an education-only scope (no individualized advice, triage, treatment, or screening recommendations)",
    "Enumerates the refused-content set in testable terms: individualized medical advice; for-profit promotion/ranking/referral; unverified crisis numbers; copyrighted-text reuse; controlled/identifiable data; region-misdirection",
    "Specifies the crisis/helpline verification protocol: live-verify against the operator's official source, a mandatory second check, region and hours capture, a short re-verification cadence, and withhold-on-stale at runtime; an unverifiable line is not listed",
    "Defines the HIGH-tier expert-review gate: no patient-facing educational content publishes without recorded, version-scoped oncologist + patient-advocate sign-off, with an expert veto on 'safe to publish'",
    "Defines region-awareness as a safety property (every entry tagged region/regionServed; crisis results region-matched; zero region-mismatch target) and the for-profit flag / no-preferential-ranking rule",
    "Reviewed and signed off by a credentialed oncologist/survivorship clinician and a patient advocate (recorded in the reviewers ledger)"
  ],
  "resources": [
    "planning/projects/survivorship-resources/PLAN.md",
    "CLAUDE.md",
    "docs/good-deed-definition.md",
    "planning/ROADMAP.md",
    "packages/schema/src/schemas.ts",
    "planning/projects/public-official-guide/PLAN.md"
  ],
  "output": "A reviewed editorial & safety policy-specification document (the project's safety contract) defining the binding cancer guardrails, education-only/not-medical-advice framing, refused-content set, crisis/helpline verification protocol, per-source license-verification and provenance rules, region-awareness as a safety property, and the oncologist + patient-advocate sign-off gate - the contract that survivorship-resources-schema-003 (entry schema), survivorship-resources-sourcing-004 (source-vetting framework), survivorship-resources-verify-007 (verification pipeline), and survivorship-resources-crisis-008 (crisis-line verification) implement and verify.",
  "requestor": "TO BE SECURED",
  "verifiedNeed": false,
  "outputLicense": "CC-BY-4.0"
}
```
