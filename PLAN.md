# Survivorship-Resources — PLAN.md

> Status: Draft · Version: 0.1.0 · Last updated: 2026-06-28 · Owner: TBD (maintainer) · Lane: donated

An open, verified, **region-aware directory of cancer survivorship and late-effects resources**,
built only from vetted, open/citable sources, with plain-language educational content that is
**oncologist- and patient-advocate-reviewed** and carries a persistent **"not medical advice;
consult your care team"** frame. The output is a freely available open dataset + a plain-language,
accessible resource directory that a survivorship clinic or advocacy organization can hand to real
survivors and caregivers.

---

## Executive summary

Cancer survivors — people who have finished primary treatment — enter a long, under-supported phase
of life. They face **late and long-term effects** (cardiotoxicity, second cancers, fertility and
endocrine harm, peripheral neuropathy, cognitive effects, bone-health loss, psychosocial distress,
and financial toxicity) and a confusing landscape of services: survivorship clinics, follow-up
guidelines, peer-support groups, financial-aid programs, and helplines. Authoritative information
*exists* — from national cancer institutes, survivorship guideline bodies, and reputable charities —
but it is **fragmented, jargon-heavy, often region-specific, and frequently out of date** (phone
numbers change, programs close, eligibility shifts). A survivor in one country who is shown a
helpline that only operates in another country has been actively misdirected at a vulnerable moment.

This project builds two things behind one safety contract: (1) a **verified, region-aware directory**
of survivorship/late-effects resources, where every entry carries provenance, a verification date,
and a region tag; and (2) **plain-language educational explainers** of the major late-effect topics
that *orient* survivors toward the right questions and the right services — **education only, never
medical advice**, each one sourced and reviewed by a credentialed oncologist and a patient advocate
before it ships.

The single most important design fact is the **cancer-domain guardrail**, stated first and treated
as a release gate, not a disclaimer. **Binding constraints:** only **open-access / aggregate /
de-identified** material is used — SEER and GLOBOCAN (aggregate incidence/prevalence) are in scope;
**controlled-access and any identifiable patient data are out of scope** (they require authorized
access + IRB and are never touched here). **Every source's license/reuse terms are verified and
recorded before its content ships.** The project **does not give medical advice**; all patient-facing
content is educational, framed "not medical advice — consult your care team," and is **blocked from
shipping without oncologist + patient-advocate sign-off** (riskTier **high** for that content).
**Crisis and helpline information is the highest-stakes data in the project** and is live-verified
against the operator's official source, region-correct, and re-verified on a short cadence with a
runtime staleness fail-safe. **Provenance is attached to every assertion and every directory entry.**

Honesty note: **no partner clinic, advocacy organization, or requestor is yet secured.** Every
delivery-dependent task is marked `TO BE SECURED` with `verifiedNeed: false` until a real
survivorship program or advocacy org commits to distribute the directory to survivors. The project is
**not "shipped" on merge**; it is shipped only when a real partner puts it in front of real survivors
and at least one survivor uses it to reach a resource — with the safety guardrails, expert sign-off,
and verification controls all in force.

**Partner-acquisition plan (dated) and build-vs-mothball decision rule.** Rather than an open-ended
`TBD`: by **2026-08-31** the pilot **region + late-effect topic scope** is selected (criteria in
*Open questions*) and ≥ 3 candidate partners (a cancer-center survivorship program, a national
survivorship/advocacy nonprofit, or a children's-oncology long-term-follow-up clinic) are in active
conversation; by **2026-10-31** the **credentialed expert reviewers** (an oncologist/survivorship
clinician **and** a patient advocate) are secured (gates the HIGH-tier content milestone); by
**2026-12-31** a **pilot partner + steward** is secured (gates the deed). **Decision rule:** if no
credentialed expert reviewer is secured by the content-milestone entry date, patient-facing content
work does **not** start and the project holds at the verified-directory milestone (facts only, no
educational interpretation). If no pilot partner is secured by **~2027-03-31**, the project does
**not** publish to no one: it either (a) **pivots** the last-mile beneficiary (hand the verified
open dataset + schema to an existing cancer-information charity as a reference/import deed) or
(b) **mothballs** to maintenance-only — recorded in governance. The verified open dataset remains a
useful artifact in either case.

---

## Problem & beneficiaries

**Who is helped (directly):** **cancer survivors and their caregivers** navigating life after primary
treatment — including **pediatric, adolescent-and-young-adult (AYA), and adult** survivors — who need
to find trustworthy survivorship clinics, late-effects follow-up guidance, peer support, financial
help, fertility/endocrine services, mental-health support, and verified helplines that actually
operate **in their region**.

**Who is helped (ultimately):** the clinicians, survivorship-program coordinators, social workers,
and **patient-advocacy organizations** who serve survivors and currently maintain ad-hoc,
hard-to-keep-current resource lists by hand. A verified, openly-licensed, region-aware directory they
can reuse and trust is a direct relief of that burden.

**The need.** Survivorship is the phase the system supports least. Survivors are frequently
discharged from active oncology care with a thin or absent **survivorship care plan**, then must
self-navigate late effects that can emerge **years to decades** later. The information they need is
real and authoritative but scattered across national cancer institutes, guideline bodies (e.g.
survivorship follow-up guidelines), disease-specific charities, and government health services — in
different formats, reading levels, and **regions**, with contact details that **decay**. The acute
failure modes are specific and harmful: an **out-of-date helpline number**, a **closed program** still
listed, a **for-profit clinic** surfaced as if it were a neutral public resource, or a **region
mismatch** (a survivor shown a service they cannot access). This project's value is precisely
**verification, provenance, region-awareness, and currency** layered over information that already
exists.

**Verified need / partner:** **TO BE SECURED.** No specific survivorship clinic, cancer center,
advocacy nonprofit, or sponsoring organization has yet agreed to adopt, co-develop, or distribute the
directory. Target partner profiles: a hospital/cancer-center **survivorship program**; a national
**survivorship or cancer-advocacy nonprofit** (patient-facing); a **children's-oncology long-term
follow-up clinic** (pediatric→AYA late-effects expertise); or a **public-health information service**
seeking an openly-licensed dataset to import. Until one is secured, the project builds the source-
vetting framework, the directory schema and verification pipeline, one *illustrative* region's
verified entries, and draft (un-shipped) educational content for review — and marks all
delivery/adoption work `TO BE SECURED`. Outreach is **dated, not open-ended** (see the executive
summary), governed by the **build-vs-mothball/pivot decision rule** if dates slip.

---

## Goals and non-goals

**Goals**

- Publish a **verified, region-aware, openly-licensed directory** of cancer survivorship/late-effects
  resources, where **every entry carries provenance, a verification date, a region tag, and a cost/
  for-profit flag**.
- Write **plain-language educational explainers** of the major late-effect topics that orient
  survivors and caregivers toward the right questions and services — **education only**, sourced, and
  **oncologist- and patient-advocate-reviewed**, with a persistent "not medical advice" frame.
- Make **currency a first-class, enforced property**: link-checking, helpline **live verification**,
  and a runtime **staleness fail-safe** so decayed or closed resources are flagged or withheld, never
  silently served as current.
- Make **region-awareness a safety property**: no resource is presented as available to a survivor it
  does not actually serve; crisis/helpline entries are matched to the user's region.
- Use **only open-access / aggregate / de-identified** sources, with **per-source license
  verification** recorded before anything ships.
- Get the directory **into the hands of real survivors** via a partner, and record at least one
  survivor reaching a resource through it.

**Non-goals**

- **Not medical advice**, diagnosis, triage, treatment recommendation, or a substitute for a
  survivor's care team. It points to resources and explains topics; it never tells an individual what
  to do about their body.
- **Not** a personalized survivorship-care-plan generator or any tool that ingests an individual's
  identifiable health data. **No controlled-access or identifiable patient data, ever.**
- **Not** a lead-generation, referral-fee, or marketing channel for any **for-profit** clinic,
  product, or service; commercial entries (if listed at all) are clearly flagged and never
  preferentially ranked.
- **Not** a republication of copyrighted source text — the project **links and cites** authoritative
  sources and writes its **own** plain-language, reviewed content; it does not copy guideline prose.
- **Not** an unverified crawl or scrape — every entry is human/expert-verified with recorded
  provenance; no auto-ingested, unchecked listings.
- **Not** a global, all-cancers, all-regions directory at launch — **depth and verified accuracy for
  one region + a defined topic set first**, breadth later and never without re-vetting.

---

## Success metrics (outcomes)

Outcome-centric and beneficiary-first. Vanity metrics (page views, entry counts for their own sake)
are explicitly **not** success.

| Metric | Baseline | Target (pilot) | How measured |
|---|---|---|---|
| Directory entries with recorded provenance (source + retrieval date + URL) | none | **100%** of shipped entries | Provenance-coverage test in CI |
| Sources with verified, recorded license/reuse terms before content ships | none | **100%** | License-vetting checklist + per-source register |
| Patient-facing content with **oncologist + patient-advocate** sign-off | none | **100%** of HIGH-tier content | Reviewers ledger (version-scoped sign-off) |
| Crisis/helpline entries **live-verified** within the freshness window | none | **100%**; **0** served past `validUntil` without flag/withhold | Live-verification log + runtime staleness fail-safe test |
| **Region-mismatch incidents** (a resource shown as available to a region it does not serve) | n/a | **0** | Region-scoping test + partner spot-check |
| Broken/dead links at publish | n/a | **0** at publish; auto-flagged within one verification cycle thereafter | Link-checker in CI + scheduled job |
| For-profit entries surfaced without a clear flag | n/a | **0** | For-profit-flag coverage test |
| Plain-language readability of educational content | n/a | target **grade 6–8** (e.g. Flesch–Kincaid) + advocate plain-language sign-off | Readability check + advocate review |
| Accessibility of the published directory | n/a | **WCAG 2.2 AA** on core flows | Automated + manual a11y audit |
| **Survivors/caregivers reached** via the partner | 0 | partner distributes to a real survivor audience (recorded) | Partner-attested distribution log |
| **Survivors who reached a resource** through the directory | 0 | ≥ 5 attested instances of a survivor using it to find/contact a resource | Partner-attested outcome log |

The **defining success outcome** (Definition of Shipped): a real survivorship program or advocacy
partner distributes the directory to survivors and at least one survivor uses it to reach a real
resource — with license-verified sources, recorded provenance, expert-signed-off patient-facing
content, region-correctness, and live-verified helplines all in force.

---

## Scope

**In scope**

- A **source register** of vetted, open/citable survivorship sources with **per-source license/reuse
  status** and provenance.
- A **directory dataset** (open, machine-readable) of survivorship/late-effects resources —
  organizations, survivorship clinics/programs, peer-support, financial-aid, fertility/endocrine,
  mental-health, and **verified helplines/crisis lines** — each with topic tags, **region** tags,
  audience (pediatric/AYA/adult/caregiver), languages, cost + **for-profit flag**, eligibility/access
  notes, **provenance**, `lastVerified`, `validUntil`, and verification method.
- **Plain-language educational explainers** of the major late-effect topics (see taxonomy in
  *Solution approach*), **education only**, sourced, expert-reviewed, "not medical advice" framed.
- A **verification pipeline**: schema validation, link-checking, **helpline live-verification**,
  region-scoping checks, for-profit/flag checks, and a **runtime staleness fail-safe**.
- An **accessible published surface** (static, plain-language, WCAG 2.2 AA) and an **open-data export**.
- One **illustrative pilot region + topic set**, with the same controls applied throughout.

**Out of scope (explicitly will NOT do)**

- **Any controlled-access or identifiable patient-level data** (dbGaP/EGA/biobank/individual records,
  individual survivorship care plans). Only open-access / aggregate / de-identified material.
- **Medical advice**, diagnosis, individualized risk estimates, treatment/screening recommendations
  for a specific person, or anything that substitutes for a care team.
- **Personalization on a survivor's health data** — no intake of identifiable health information, no
  per-person plans.
- **Republishing copyrighted guideline/charity text**; **for-profit referral/lead-gen/ranking**;
  unverified scraped listings; medical imagery or content under licenses we have not cleared.
- **Unverified crisis/helpline numbers** — a helpline that cannot be live-verified against the
  operator's official source is **not listed**.
- **Global/all-region breadth at launch**, and no new region without full re-vetting + expert review.

When a request or contribution falls in the out-of-scope set (e.g. "tell me what treatment I should
get for my late effect," or "add this paid clinic to the top"), the project **declines that part**,
explains why in survivor-safety terms, and points to the correct channel (the survivor's care team,
or the neutral listing/verification process).

---

## Solution approach & architecture

This is a **content + data** project, not an application. The architecture is a **verified content
pipeline** producing an **open dataset** and an **accessible published directory**.

**Tooling / stack.** TypeScript, ESM, pnpm (Hee-Lee Oss convention). Node scripts for ingest, validation,
link-checking, and staleness/region checks. **JSON Schema + Ajv** for entry validation (consistent
with `packages/schema`). Source data as version-controlled **JSON/YAML** (+ CSV export). A **static
site** (plain-language, accessible, offline-friendly) generated from the dataset. Any LLM assistance
(drafting plain-language copy, normalizing entries) runs behind a thin **provider-neutral LLM client**
(Anthropic Claude per the Claude API skill) and **never** invents facts, contacts, or citations —
every assertion is grounded in a vetted `Source` and human/expert-verified. No agent-specific logic in
the core (Hee-Lee Oss core/adapter rule).

**Pipeline stages**

1. **Source vetting & license clearance.** For each candidate source: confirm it is **open-access /
   aggregate / de-identified**, **verify and record its reuse/license terms**, and decide the usage
   mode — **cite-and-link** (default for copyrighted charity/guideline text) vs. **reuse-with-
   attribution** (only where the license permits, e.g. public-domain government works or CC-licensed
   material). The result is a **Source register** entry; no source is used downstream until vetted.

2. **Directory entry authoring + provenance.** Each resource becomes a **directory entry** validated
   against the entry schema. Every entry **must** carry ≥ 1 `Source` reference, a `region`, a
   `verificationMethod`, `lastVerified`, and a `validUntil`. Entries are human-authored from vetted
   sources; LLM normalization is allowed but every field is verified against the source.

3. **Verification.** Automated **link-checking**; **helpline live-verification** (number/URL confirmed
   against the operator's official page, with coverage region + hours captured); **region-scoping
   checks**; **for-profit flag** checks; schema + provenance coverage tests. **Crisis/helpline entries
   get a stricter cadence and a mandatory second check.**

4. **Educational content authoring (HIGH tier).** Plain-language explainers per late-effect topic,
   each **sourced**, written to a **grade 6–8** reading level, carrying the **"not medical advice —
   consult your care team"** frame, and **blocked from shipping without oncologist + patient-advocate
   sign-off**.

5. **Publish + export.** Generate the accessible static directory (region selector, topic filter,
   plain language, WCAG 2.2 AA) and the **open-data export** (CC-BY-4.0), with attribution preserved.

6. **Maintenance loop.** Scheduled re-verification driven by `lastVerified`/`validUntil`; a
   **runtime staleness fail-safe** flags or withholds entries past their window until re-verified
   (and, for educational content, re-signed-off).

**Data model — directory entry (key fields).**

- `id`, `name`, `resourceType` (`organization | survivorship-program | clinic | helpline |
  peer-support | financial-aid | fertility-endocrine | mental-health | tool | publication`)
- `topics[]` — late-effect taxonomy: **cardiotoxicity, pulmonary, endocrine/fertility, second
  cancers, cognitive ("chemo-brain"), peripheral neuropathy, bone health, psychosocial/mental health,
  financial toxicity, survivorship care plans, surveillance/follow-up, healthy-living (education
  only)**
- `audience[]` (`pediatric | AYA | adult | caregiver`)
- `region` (country + optional subnational granularity) and `regionServed` (coverage area)
- `languages[]`, `cost` (`free | sliding-scale | paid`), **`forProfit` (bool, surfaced)**,
  `eligibility`, `accessNotes`
- `contact` (phone / url / email), **`isCrisisLine` (bool → stricter verification)**
- `source[]` (each: name, citation, retrievalDate, url, **licenseStatus**)
- `verificationMethod`, `verifiedBy`, `lastVerified`, `validUntil`, `status`
- `notMedicalAdvice` (always true on patient-facing surfaces)

**Key decisions**

- **Cite-and-link by default**; reuse copyrighted text never. Original content is ours, reviewed, and
  cited.
- **Verification + region + provenance are schema-enforced**, not editorial habits — a missing region
  or source is a validation failure.
- **Crisis/helpline data is treated as safety-critical** (stricter verification + cadence + second
  check).
- **No personalization, no identifiable data** — the architecture has no place to put a survivor's
  health data, by design.

---

## Data, licensing & compliance

**THIS SECTION LEADS WITH THE CANCER GUARDRAILS — they are binding release gates, not guidance.**

**1. Open-access / aggregate / de-identified ONLY (binding).** The project uses **only** open-access,
aggregate, or de-identified material. **Aggregate epidemiology** sources — **SEER** and **GLOBOCAN**
(incidence/prevalence/survival at the population level) — are **in scope** purely for *context*
(e.g. how common a late effect or survivor population is), with attribution. **Controlled-access and
identifiable patient data are OUT OF SCOPE** — dbGaP, EGA, individual-level biobanks, individual
medical records, or any individual survivorship care plans require authorized access + IRB and are
**never touched** by this project. There is no code path that ingests identifiable health data.

**2. Per-source license verification before anything ships (binding).** Authoritative survivorship
content lives across sources with **different reuse terms**, and each must be verified and recorded
before use:
- **National cancer institute / government health content** (e.g. NCI / cancer.gov survivorship
  pages) — often **U.S. Government works in the public domain**, but **not uniformly** (some embedded
  images/third-party content are licensed); verify per item.
- **Survivorship guideline bodies and disease charities** (e.g. survivorship long-term-follow-up
  guidelines; national cancer charities; oncology-society patient sites) — typically **copyrighted**;
  default to **cite-and-link**, not copy. Some guideline reuse is permitted only **non-commercially**
  or with specific attribution — record the exact terms.
- **WHO / international bodies** — frequently **CC BY-NC-SA**; check the share-alike/non-commercial
  implications before reuse.
- **SEER / GLOBOCAN** — aggregate, generally reusable **with attribution**; record the terms.

The **default usage mode is cite-and-link**; **reuse-with-attribution** is enabled per source **only**
after its license is verified and recorded in the Source register. **A source with unverified terms
cannot be used.**

**3. Provenance on every assertion and every entry (binding).** Every directory entry and every
statement in an educational explainer is backed by a `Source` record (name, citation, retrieval date,
URL, license status). A **provenance-coverage test** fails CI if any shipped entry/claim lacks a
source. No-source → no-ship.

**4. No medical advice; patient-facing content is education only + expert-reviewed (binding, HIGH
tier).** All patient-facing content carries a persistent **"This is general education, not medical
advice — consult your care team."** Educational explainers about late effects are **riskTier high**
and **must not ship without recorded sign-off from a credentialed oncologist/survivorship clinician
AND a patient advocate**. The expert holds a **veto** on whether content is safe to publish (see
*Governance*). Directory entries that state only **verified facts** (an org's name, region, contact,
cost) are **riskTier medium**; any entry whose copy drifts into interpreting a late effect is
escalated to HIGH and routed to expert review.

**5. Crisis/helpline information must be verified (binding, safety-critical).** Helpline and crisis-
line entries are the highest-stakes data in the project. Each is **live-verified against the
operator's official source**, tagged with its **coverage region and hours**, given a **stricter
re-verification cadence**, and subjected to a **mandatory second verification**. A helpline that
cannot be verified is **not listed**. At runtime, a crisis entry past its `validUntil` is **withheld**
(not merely flagged) until re-verified — an out-of-date crisis number is a safety incident.

**6. Region-awareness as a safety property (binding).** Every entry carries `region`/`regionServed`;
the directory **must not present a resource as available to a survivor it does not serve**, and
crisis/helpline results are **region-matched**. Region-mismatch is a tracked, zero-tolerance metric.

**7. No primary for-profit benefit.** The directory is a public good; **for-profit entries are
flagged and never preferentially ranked**, and the project carries **no referral fees, lead-gen, or
advertising**. If a commercial service is the only verified option for a need, it is listed plainly
flagged, never promoted.

**Staleness is fail-safe, not best-effort.** Every entry and every `Source` carries `lastVerified`
and a `validUntil` derived from a **per-type review interval** (crisis lines shortest; org listings
next; educational content re-reviewed on a defined cadence and whenever a cited guideline updates).
At runtime, content past `validUntil` is **auto-flagged or (for crisis/HIGH-tier content) withheld**
and routed to re-verification; educational content additionally requires **re-sign-off** before
returning to service. A staleness test enforces this.

**Output licensing.** Original content (explainers, the compiled directory, schema, tooling docs):
**CC-BY-4.0**; tooling **code: MIT**. The **directory dataset** of verified facts: **CC-BY-4.0**
(attribution to primary sources preserved; note that individual facts are not copyrightable but the
curated compilation and our verification metadata are the licensed contribution). Where a source's
license imposes share-alike or non-commercial terms on **reused** text, that text is **not** copied
into our CC-BY output — we cite-and-link instead, keeping the output cleanly CC-BY.

**Privacy / PII stance (conservative).** The project handles **no survivor PII** — there is no
intake, account, or personal-health-data path. The only personal data involved is **expert reviewers'
and contributors'** names/credentials, recorded **with consent** in a reviewers ledger. No secrets,
tokens, or PII in logs, receipts, or committed files (Hee-Lee Oss rule).

**Attribution.** Every source is cited; redistribution preserves attribution per CC-BY. Expert
reviewers are credited (with consent), version-scoped to what they approved.

---

## Quality, review & risk gates

**LEADS WITH THE CANCER GUARDRAILS.** Nothing ships that violates §Data/licensing & compliance:
open/aggregate/de-identified only; per-source license verified; provenance on every assertion;
region-correct; helplines live-verified; "not medical advice" framing present; **patient-facing
content blocked without oncologist + advocate sign-off**.

**Risk tier.**
- **HIGH** — all **patient-facing educational content** about late effects (health domain → per
  `docs/good-deed-definition.md`, credentialed expert sign-off required **before** publish). **Blocking.**
- **HIGH (safety-critical)** — **crisis/helpline entries** (verification + region-correctness +
  withhold-on-stale).
- **MEDIUM** — verified factual directory entries (org/contact/region/cost), source vetting, region
  taxonomy.
- **LOW** — pure tooling/schema/site infrastructure with no health claims.

**Required reviews before a deed is "done":**

- **Maintainer / editorial review** on every change (schema validity, provenance coverage, region
  tags, for-profit flags, no copied copyrighted text, CI green).
- **Credentialed expert sign-off — oncologist/survivorship clinician AND patient advocate —**
  recorded (version-scoped) **before any patient-facing educational content publishes**. No expert,
  no publish. The oncologist owns clinical accuracy/safety; the advocate owns plain-language clarity,
  tone, and survivor-appropriateness.
- **Crisis/helpline verification review** — live verification + mandatory second check + region
  confirmation before any crisis line is listed; re-verified on the short cadence.
- **License/provenance review** — per-source reuse terms verified and recorded; provenance-coverage
  test green; no copyrighted text copied.
- **Accessibility & readability review** — WCAG 2.2 AA on core flows; readability target met with
  advocate plain-language sign-off.

**Every patient-facing surface is labeled "general education, not medical advice — consult your care
team."**

**Definition of Shipped (project):** a real survivorship/advocacy partner distributes the directory
to survivors and ≥ 1 survivor uses it to reach a resource — with license-verified sources, recorded
provenance, oncologist+advocate-signed-off educational content, region-correctness, live-verified
helplines, accessibility, and the staleness fail-safe all in force.

---

## Roadmap & milestones

Phased: safety/editorial policy + schema + source-vetting first; verified facts before educational
interpretation; patient-facing content only behind expert sign-off; partner distribution last and
gated on a secured partner.

- **M0 — Editorial/safety policy, schema & cold-start.**
  *Goal:* the safety contract, the entry schema, and the source-vetting framework exist before any
  content. *Exit:* editorial & safety policy spec merged (cancer guardrails, "not medical advice"
  framing, refused-content set, expert-review gate, crisis-line verification protocol); directory
  **entry schema** + validation in CI; **source-vetting / license-clearance framework** + Source
  register format; repo skeleton (TS/ESM/pnpm) + green CI; **pilot region + late-effect topic scope
  selected** (criteria in *Open questions*) so later content builds against a real corpus and reviewer
  profile.

- **M1 — Source vetting, provenance & verification pipeline.**
  *Goal:* vetted sources and the machinery that enforces currency/region/provenance.
  *Exit:* first sources license-verified and recorded in the Source register; **provenance-coverage**,
  **link-checking**, **region-scoping**, **for-profit-flag**, and **staleness fail-safe** checks
  implemented and passing on fixtures; region taxonomy defined; **crisis-line live-verification
  protocol** implemented (incl. mandatory second check + withhold-on-stale).

- **M2 — Verified directory (facts, MEDIUM tier).**
  *Goal:* the pilot region's verified, region-aware factual directory.
  *Exit:* pilot region directory entries authored from vetted sources, each with provenance, region,
  cost/for-profit flag, `lastVerified`/`validUntil`; **0 broken links, 0 region mismatches, 0
  unverified crisis lines** at publish; entries validated + license/provenance reviewed. No
  educational interpretation yet (that is M3).

- **M3 — Patient-facing educational content (HIGH tier, expert-gated).**
  *Goal:* plain-language late-effect explainers, expert-signed-off.
  *Exit:* explainers for the pilot topic set drafted, sourced, written to grade 6–8, "not medical
  advice" framed, and **oncologist + patient-advocate signed off** (recorded, version-scoped);
  readability + advocate plain-language sign-off recorded. *(Gated on secured expert reviewers — TO
  BE SECURED.)*

- **M4 — Publish, accessibility, eval & hardening.**
  *Goal:* an accessible published directory + open export, proven correct.
  *Exit:* accessible static directory (WCAG 2.2 AA, region selector, topic filter, plain language)
  + CC-BY open-data export; link-check/staleness/region checks wired into CI **and** a scheduled job;
  an **accuracy/groundedness spot-check eval** (sample of entries + explainers audited against
  sources, region, currency) passes; distribution/partner-onboarding runbook ready.

- **M5 — Partner adoption & handoff (the deed).**
  *Goal:* a real partner puts it in front of survivors.
  *Exit (Definition of Shipped):* a secured partner distributes the directory and ≥ 1 survivor uses it
  to reach a resource (partner-attested); all guardrails in force; expert sign-off + verification
  current. *(Gated on a secured partner — TO BE SECURED.)*

- **M6 — Sustain & scale (post-delivery).**
  *Goal:* durable maintenance + careful expansion.
  *Exit:* maintenance rotation + re-verification cadence (crisis-line short cadence; content re-review
  + re-sign-off on guideline updates) + outcomes tracking; documented, expert-gated process for adding
  a second region/topic set.

Dependencies flow **M0 → M1 → M2 → M3 → M4 → M5 → M6**. The **pilot region + topic decision is made
in M0 and gates M2–M6** (it fixes the source corpus, the reuse legality, and the reviewer profile).
**M3 (HIGH-tier content) blocks on secured expert reviewers**; **M5 blocks on a secured partner**.
Per the decision rule, absent experts the project **holds at M2** (verified facts only); absent a
partner by ~2027-03-31 it **pivots or mothballs** rather than publishing to no one.

---

## Work breakdown

The itemized, schema-mapped backlog lives in **`TASKS.md`**: ~18 tasks across milestones M0–M6 plus a
future backlog, each mapped to the Hee-Lee Oss Task JSON schema, with per-task acceptance criteria for the
most important items, milestone Definitions of Done, and a complete, schema-valid example Task JSON
for the first M0 task (the editorial & safety policy spec). The first build item is the **editorial &
safety policy specification** (cancer guardrails, "not medical advice" framing, crisis-line
verification protocol, expert-review gate), reflecting its status as the project's hard safety
contract; the **verified-facts directory (M2)** is deliberately sequenced **before** the HIGH-tier
educational content (M3) so the project always has a useful, safe artifact even if expert reviewers
slip.

---

## Governance, roles & stakeholders

- **Maintainer (Owner): TBD.** Owns the schema, the verification pipeline, editorial quality, CI, the
  agent-neutral/core rule, and merge quality.
- **Editorial reviewer / rotation:** at least one reviewer for provenance, region tags, for-profit
  flags, and no-copied-text on every change; plus a designated **crisis-line verification owner**.
- **Credentialed expert reviewers (HIGH tier): TO BE SECURED** —
  - an **oncologist / survivorship clinician** (owns clinical accuracy and safety of educational
    content), and
  - a **patient advocate** (owns plain-language clarity, tone, survivor-appropriateness, and
    lived-experience review).
  Both sign off **before** patient-facing content publishes; tracked in a reviewers ledger with
  credentials and consent.
  **Independence / COI:** a reviewer **recuses** from any entry for an organization they are employed
  by, funded by, or govern (and discloses other material COIs) — critical because survivorship
  charities/clinics may employ exactly the experts we recruit. Sign-off is **version-scoped** (it
  attaches to a specific content version + citation set and does **not** carry forward to edits, which
  require re-sign-off; dovetails with the staleness model). **Name-use limits:** a reviewer's name may
  appear in the ledger only for the versions they approved, with consent, and may not imply
  endorsement of the whole product or of content they did not review. **Disagreement fallback:** the
  expert holds a **veto on whether HIGH-tier content is safe to publish** — a maintainer cannot
  override a "do not publish" on substance; the disagreement is logged and escalated to Hee-Lee Oss
  governance / a second credentialed reviewer; where a single reviewer is a single point of failure,
  the project secures a **second expert** before relying on contested content.
- **Steward (last-mile owner): TO BE SECURED** — owns the partner relationship, distribution, and
  outcome tracking that constitute shipping.
- **Partner / requestor: TO BE SECURED** — the survivorship program, advocacy nonprofit, or
  children's-oncology follow-up clinic distributing to survivors.
- **Community / board:** dataset-license edge cases and any "is this source open/reusable?" disputes
  go through Hee-Lee Oss governance.

---

## Dependencies & integrations

- **External services:** Anthropic Claude API (drafting/normalization only, behind the neutral LLM
  client; never a source of facts — model/pricing per the Claude API skill); static-site hosting;
  link-checking infrastructure.
- **Datasets / sources:** vetted survivorship/late-effects sources — national cancer institute
  survivorship content, survivorship long-term-follow-up guideline bodies, reputable national cancer
  charities, oncology-society patient sites, verified helpline operators, and **aggregate** SEER /
  GLOBOCAN for context — **each with verified reuse terms and recorded provenance**.
- **Hee-Lee Oss pieces:** `packages/schema` (Task JSON + Ajv pattern for the entry schema), `CLAUDE.md`
  (work rules + refusal guardrails + cancer-domain rules), `docs/good-deed-definition.md` (risk
  tiers), `planning/ROADMAP.md` (Track 8 cancer guardrails), Hee-Lee Oss governance for license/edge cases.
- **Human/decision dependencies (critical path):** the **pilot region + topic decision (M0, gates
  M2–M6)** — fixes the corpus, reuse legality, and reviewer profile; **secured oncologist + advocate
  reviewers** (block M3 content); a **secured partner + steward** (block M5).
- **Reference plan for house style:** `planning/projects/public-official-guide/{PLAN,TASKS}.md`.

---

## Risks & mitigations

| Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|
| Content is read as medical advice and a survivor acts on it | High | Critical | "Not medical advice — consult your care team" on every patient-facing surface; education-only scope; **no individualized advice**; oncologist + advocate sign-off gate (blocking); refuse "what should I do about my condition" framings | Expert reviewers / Maintainer |
| Out-of-date or wrong **crisis/helpline** number listed | Medium | Critical | Crisis lines safety-critical: live-verify against operator + mandatory second check + region tag + short re-verify cadence; **withhold (not just flag) on stale**; unverifiable line not listed | Crisis-line verification owner |
| **Region mismatch** — resource shown to a survivor it doesn't serve | Medium | High | `region`/`regionServed` schema-required; region-scoping test; crisis results region-matched; zero-tolerance metric + partner spot-check | Maintainer |
| Using copyrighted guideline/charity text without permission | Medium | High | **Cite-and-link by default**; reuse only after per-source license verified + recorded; original reviewed content only; no-copied-text editorial check | Maintainer / Expert |
| Accidentally touching controlled-access/identifiable patient data | Low | Critical | Open/aggregate/de-identified ONLY (binding); no ingestion path for identifiable data; SEER/GLOBOCAN aggregate-only; documented out-of-scope set | Maintainer |
| Inaccurate or outdated late-effects explainer | Medium | High | Sourced (provenance coverage) + oncologist sign-off before publish; **runtime staleness fail-safe** (re-review + re-sign-off past `validUntil` or on guideline update) | Expert reviewers |
| For-profit capture (paid clinic/product surfaced/ranked as neutral) | Medium | High | For-profit entries flagged + never preferentially ranked; no referral fees/ads; only listed if a verified public need has no non-commercial option; COI recusal for reviewers | Maintainer / Steward |
| No partner secured → cannot reach Definition of Shipped | High | High | Honest `TO BE SECURED`/`verifiedNeed:false`; **dated partner-acquisition plan** + **build-vs-mothball/pivot rule** at ~2027-03-31; verified open dataset remains useful meanwhile | Steward / Maintainer |
| No oncologist/advocate reviewer secured → M3 blocked | Medium | High | Recruit via survivorship programs, oncology societies, advocacy nonprofits; **hold at M2 (verified facts only)** without experts — never ship HIGH content unreviewed | Maintainer |
| Link/contact decay over time (silent rot) | High | Medium | `lastVerified`/`validUntil` per entry; scheduled link-check + re-verification job; staleness fail-safe flags/withholds | Maintainer |
| Reviewer conflict of interest (employed by a listed org) | Medium | Medium | Mandatory recusal + COI disclosure; version-scoped, name-use-limited sign-off; second reviewer for contested content | Maintainer |
| Accessibility/readability fails the actual audience | Medium | Medium | WCAG 2.2 AA + grade 6–8 readability target + advocate plain-language sign-off as gates | Maintainer / Advocate |

---

## Security & privacy

**Threat surface.** This is a content/data project with **no survivor PII and no user accounts**, so
the surface is narrower than an app — but the **safety surface is wide**: misinformation risk
(content read as advice), **stale/wrong crisis numbers**, **region misdirection**, license violation,
for-profit capture, and supply-chain/source integrity (a cited source page changing under us, or a
malicious "resource" contribution).

**Controls.**
- **No identifiable data path** — the architecture cannot ingest survivor health data; the only
  personal data is reviewer/contributor names/credentials, stored **with consent** in the ledger.
- **Source integrity** — provenance + `retrievalDate` per source; scheduled re-verification catches
  source pages that change; new/contributed entries are **human-verified**, never auto-published.
- **Crisis-line safety controls** — live-verify + second check + region match + withhold-on-stale.
- **License/provenance enforcement in CI** — provenance-coverage and license-status checks block
  merges; no-copied-text editorial review.
- **No secrets/PII in logs, receipts, or committed files** (Hee-Lee Oss rule); any API key for the LLM
  client is env-only and never committed.
- **Abuse/misuse prevention** — the refused-content set (medical advice, individualized risk,
  for-profit promotion/ranking, unverified crisis numbers, controlled/identifiable data, copyrighted
  reuse) is documented and enforced by editorial + automated checks, not just stated.

**Abuse vector — contribution poisoning.** If the project accepts community contributions, a bad
actor could submit a **fake clinic**, a **wrong helpline number**, or a **for-profit listing dressed
as neutral**. Mitigation: **all contributions are human-verified against the operator's official
source before publish** (same bar as first-party entries), crisis lines get the stricter protocol,
and for-profit/COI flags are mandatory — no contribution is published unverified.

---

## Sustainability & maintenance

After delivery, a named **maintenance rotation** owns the dataset and pipeline; the **steward** owns
the partner relationship and outcome tracking. **Currency is the core maintenance burden** and is
**enforced at runtime, not just on a calendar**: each entry's `lastVerified`/`validUntil` drives the
fail-safe (flag, or **withhold** for crisis/HIGH-tier) until re-verified; **crisis lines re-verify on
the shortest cadence**; educational content is **re-reviewed and re-signed-off** when a cited
guideline updates or its window lapses. A scheduled **link-check + re-verification job** runs
continuously. Outcomes — survivors reached, resources reached, region-mismatch incidents (target 0),
broken-link/stale counts — are tracked and surfaced; **engagement/vanity metrics are not**. Expansion
to a second region/topic set follows a documented, **expert-gated** process and only after the first
is stable. The verification and provenance tests are living tests, expanded as new failure modes are
found.

---

## Open questions

- **Pilot region + late-effect topic scope — decided in M0, not deferred** (gates M2–M6: corpus,
  reuse legality, reviewer profile). **Selection criteria**, scored before M2 content work:
  (1) authoritative survivorship sources for the region are **open/citable with clear reuse terms**;
  (2) a **clear survivor population + partner candidate** exists there; (3) **available credentialed
  reviewers** (oncologist + advocate) for that region/language; (4) **tractable topic set** (start
  with a high-impact subset — e.g. cardiotoxicity, fertility/endocrine, psychosocial, financial
  toxicity — not all late effects at once). Specific region still **TO BE SECURED**; the decision rule
  + deadline (2026-08-31) are fixed.
- **Dataset license: CC-BY-4.0 vs CC0?** CC-BY preserves attribution to primary sources and our
  verification metadata; CC0 maximizes downstream import (e.g. into a partner's system). Needs an
  Hee-Lee Oss governance decision. (Educational content: CC-BY-4.0; tooling code: MIT.)
- **Reviewer compensation/credit** — volunteer vs. a future **funded lane** for expert review hours
  (with a hard budget cap) **without compromising independence**? Recusal/COI, version-scoping, and
  name-use limits are specified in *Governance*; compensation model is open.
- **Audience sequencing** — pediatric/AYA late-effects (long-tail, specialist follow-up) vs. adult
  survivors first? Affects the reviewer profile and topic taxonomy.
- **Helpline coverage granularity** — how fine-grained must `regionServed` be (national vs. state/
  province vs. city) to guarantee zero region mismatch for crisis lines?
- **Contribution model** — accept community-submitted resources (with the human-verify gate), or
  curator-only at launch to keep the verification bar absolute?
- **Lane** — donated by default; is there a future funded lane (hard-capped) for expert review hours
  or large-scale re-verification?

---

## References

- Hee-Lee Oss work rules & refusal guardrails (incl. cancer-domain rules): `CLAUDE.md`
- Good-deed definition & risk tiers: `docs/good-deed-definition.md`
- Portfolio roadmap + **Track 8 cancer guardrails**: `planning/ROADMAP.md`
- Task JSON schema (+ Ajv pattern reused for the entry schema): `packages/schema/src/schemas.ts`
- Sibling Hee-Lee Oss plan for house style (HIGH-tier, expert-gated): `planning/projects/public-official-guide/{PLAN,TASKS}.md`
- Aggregate epidemiology sources (context only): SEER (U.S.), GLOBOCAN (IARC) — aggregate,
  attribution required
- Survivorship long-term-follow-up guidance and national cancer-information sources — **each to be
  license-verified and recorded in the Source register before use**

---

## Appendix A — Improvements applied

The following 25 specific improvements were identified during planning and are **applied** in the
sections above (not left as suggestions).

1. **Verified-facts directory (M2) sequenced before HIGH-tier educational content (M3).** *Applied* in
   *Roadmap* + *Work breakdown*: guarantees a safe, useful artifact even if expert reviewers slip, and
   lets the project hold at M2 under the decision rule.
2. **Crisis/helpline data elevated to safety-critical with withhold-on-stale.** *Applied* in *Data §5*,
   *Quality gates*, *Risks*: live-verify + mandatory second check + region match + shortest cadence;
   stale crisis entries are **withheld**, not merely flagged; unverifiable lines are not listed.
3. **Region-awareness made a schema-enforced safety property with a zero-tolerance metric.** *Applied*
   in *Solution approach* (`region`/`regionServed` required), *Success metrics* (region-mismatch = 0),
   *Risks*.
4. **Provenance-coverage as a CI gate ("no source, no ship").** *Applied* in *Data §3*, *Success
   metrics*, *Solution approach*.
5. **Per-source license verification register with explicit cite-and-link default.** *Applied* in
   *Data §2*: reuse-with-attribution enabled only after recorded verification; copyrighted text never
   copied.
6. **Controlled-access / identifiable data declared architecturally impossible.** *Applied* in *Data
   §1* and *Scope*: no ingestion path exists; SEER/GLOBOCAN aggregate-only for context.
7. **Runtime staleness fail-safe (flag, or withhold for crisis/HIGH).** *Applied* in *Data
   (Staleness)*, *Sustainability*: `lastVerified`/`validUntil` per entry + per-type review intervals.
8. **For-profit flag + no-preferential-ranking + no referral fees.** *Applied* in *Data §7*, *Scope*,
   *Risks*: prevents for-profit capture of a public good.
9. **Two-reviewer model (oncologist + patient advocate) with split ownership.** *Applied* in
   *Governance* + *Quality gates*: oncologist owns clinical safety, advocate owns plain-language/tone.
10. **Reviewer COI recusal for employed-by-listed-org case.** *Applied* in *Governance*, *Risks*:
    survivorship experts often work for orgs we'd list; recusal + disclosure mandated.
11. **Version-scoped expert sign-off tied to the staleness model.** *Applied* in *Governance* + *Data*:
    sign-off does not carry forward to edits or past `validUntil`; re-sign-off required.
12. **Expert veto on "safe to publish" with escalation fallback.** *Applied* in *Governance*: maintainer
    cannot override a clinical "do not publish."
13. **Dated partner-acquisition plan + build-vs-mothball/pivot decision rule.** *Applied* in *Executive
    summary*, *Problem*, *Risks*: replaces open-ended TBD with deadlines and an explicit fallback.
14. **Plain-language readability target (grade 6–8) as a gate, with advocate sign-off.** *Applied* in
    *Success metrics*, *Quality gates*: survivorship audiences are stressed/low-bandwidth.
15. **WCAG 2.2 AA accessibility as a release gate.** *Applied* in *Success metrics*, *Roadmap M4*,
    *Quality gates*.
16. **Contribution-poisoning threat modeled (fake clinic / wrong helpline / disguised for-profit).**
    *Applied* in *Security & privacy*: all contributions human-verified before publish; crisis stricter.
17. **No-survivor-PII / no-account architecture stated as a privacy guarantee.** *Applied* in *Data
    (Privacy)*, *Security*: the only personal data is consented reviewer credentials.
18. **Source-drift integrity control (retrievalDate + scheduled re-verification).** *Applied* in
    *Security*, *Sustainability*: catches cited pages changing under us.
19. **LLM constrained to drafting/normalization, never a source of facts/contacts/citations.**
    *Applied* in *Solution approach*: every assertion grounded in a vetted `Source`; agent-neutral core.
20. **Late-effect topic taxonomy made explicit and tractable subset chosen first.** *Applied* in
    *Solution approach* + *Open questions*: cardiotoxicity, fertility/endocrine, psychosocial,
    financial toxicity as the high-impact starter set.
21. **Audience tagging (pediatric/AYA/adult/caregiver) for correct targeting.** *Applied* in *Solution
    approach* + *Open questions* (audience sequencing).
22. **Accuracy/groundedness spot-check eval before publish.** *Applied* in *Roadmap M4*, *TASKS M4*:
    sampled entries + explainers audited against source, region, and currency.
23. **Pilot region + topic decision made in M0 (gates M2–M6), with scored criteria.** *Applied* in
    *Roadmap*, *Open questions*: fixes corpus, reuse legality, reviewer profile.
24. **Output-license hygiene (share-alike/NC text never copied into CC-BY output).** *Applied* in
    *Data (Output licensing)*: keeps the dataset cleanly CC-BY by cite-and-linking restricted text.
25. **Outcome-based success metrics (survivors reached / resources reached), vanity metrics excluded.**
    *Applied* in *Success metrics*, *Sustainability*: page views/entry counts explicitly not success.

---

## Review sign-off

**Reviewed for completeness and correctness against the PLAN_SPEC 17-section structure, the Hee-Lee Oss
CLAUDE.md rules, the good-deed definition + risk tiers, and the binding cancer guardrails.**

- **Structure:** all 17 required H2 sections present and in order; Appendix A (25 applied improvements)
  and this sign-off appended. ✔
- **Cancer guardrails lead the relevant sections:** *Data, licensing & compliance* and *Quality,
  review & risk gates* both open with the binding guardrails (open/aggregate/de-identified only;
  per-source license verification; provenance on every assertion; no medical advice + "not medical
  advice/consult your care team"; verified crisis info; region-correctness). ✔
- **HIGH-risk patient-facing → blocking expert review:** patient-facing educational content is
  riskTier **high** and **cannot publish** without recorded oncologist + patient-advocate sign-off;
  crisis/helpline data is safety-critical with withhold-on-stale. ✔
- **Honesty:** no partner/expert invented — `TO BE SECURED` / `verifiedNeed: false` throughout, with a
  dated acquisition plan and a build-vs-mothball/pivot decision rule. ✔
- **Hee-Lee Oss conventions:** agent-neutral core (LLM only drafts/normalizes, never sources facts), TS/ESM/
  pnpm, MIT code / CC-BY content, no secrets/PII in logs, outcome-based metrics. ✔
- **Corrections made during review:** (a) clarified that aggregate SEER/GLOBOCAN are *context-only*,
  not the directory's substance; (b) made the staleness fail-safe **withhold** (not just flag) for
  crisis/HIGH-tier content; (c) added the contribution-poisoning abuse vector and its human-verify
  mitigation; (d) ensured the dataset license question (CC-BY vs CC0) is surfaced as a governance
  decision rather than silently assumed; (e) aligned `TASKS.md` task count and the example Task JSON
  with this plan (schema-valid, `verifiedNeed:false`).

**Status:** Ready for maintainer review. Open decisions requiring a human: pilot region/topic
selection, dataset license (CC-BY vs CC0), reviewer compensation model, and securing the
oncologist + advocate reviewers and the distribution partner.
