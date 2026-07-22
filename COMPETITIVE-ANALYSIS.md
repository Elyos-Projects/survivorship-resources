# Competitive & Improvement Analysis — `survivorship-resources`

> Scope: Hee-Lee Oss cancer-wide survivorship/late-effects **resource directory** (the general sibling of
> `ewing-survivorship-late-effects`). Open, verified, region-aware directory + oncologist/advocate-reviewed
> plain-language explainers. Medium-to-high risk, survivor-facing. Education only, "not medical advice."
> Sources analyzed: `PLAN.md` v0.1.0, `TASKS.md` v0.1.0, `planning/ROADMAP.md` (Track 8). Web research dated 2026-06-29.

---

## 1. Correctness & completeness review of PLAN.md

The plan is unusually mature: the cancer guardrails lead, crisis data is treated as safety-critical with
withhold-on-stale, provenance is schema-enforced, region-awareness is a safety property, the verified-facts
directory (M2) is sequenced before HIGH-tier content (M3), and the honesty about no secured partner/expert is
exemplary. The 25 "applied improvements" already close most obvious holes. The gaps below are real and concrete.

**Resource-vetting criteria — under-specified "vetted."** The plan repeatedly says "vetted" and "authoritative"
but never defines the **inclusion bar for an organization/resource** (as opposed to the license bar for a
*source describing* it). What makes a peer-support group or financial-aid program eligible? Findhelp/211 solve
this with operational criteria (CBO claims listing, eligibility/hours captured); the plan needs an explicit,
testable **listing-eligibility rubric** (legitimacy signals, nonprofit/registration check, no predatory pattern)
distinct from source-license vetting. Right now "verification" conflates *the link works* with *the resource is
legitimate and non-harmful*.

**Predatory / unproven-therapy screening is absent.** This is the single biggest missing guardrail. The refused
set covers for-profit promotion and ranking, but says nothing about **"clinics" selling unproven/quack survivorship
interventions** (alternative-cancer-cure clinics, unlicensed "integrative" providers, supplement-selling
"naturopathic oncology," stem-cell tourism). A survivor in a vulnerable phase is a prime target. A for-profit
*flag* is insufficient — some entries should be **categorically excluded**, not flagged. Add an explicit
exclusion screen (evidence-base / licensing / regulatory-action check) to the eligibility rubric and the
refused-content set.

**Link rot / currency — checks the URL, not the fact behind it.** The link-checker catches HTTP 404s, but the
worse failure is a **200-OK page whose content changed** (program closed, eligibility narrowed, number reassigned).
The plan's `retrievalDate` + scheduled re-verification is the right instinct, but there's no **content-drift
detection** (e.g. content hash / snapshot diff of the cited page) and re-verification of *facts* is implicitly
manual at scale. For a directory whose whole value proposition is currency, this is the central operational risk
and it's under-engineered relative to its prominence.

**Region-awareness + global coverage — the hard cases aren't addressed.** Three concrete gaps: (a) **survivor
location ≠ resource location** — a survivor may need a resource in a region they're traveling to or relocating from;
binary `regionServed` matching can over-suppress. (b) **Subnational granularity is an open question, not a
decision** — for crisis lines, US 988 vs UK/Ireland Samaritans vs other national lines must be exact, yet the plan
defers granularity to "Open questions." A wrong-region crisis line is the project's worst failure and its
resolution rule is still TBD. (c) **No "no verified resource in your region" state is designed** — what the UI
shows a survivor in an unserved region is a safety-relevant design decision that's missing.

**Education-not-advice boundary — needs a testable line, not just a disclaimer.** The "not medical advice" frame
is strong, but the boundary between *orienting education* and *implied advice* is fuzzy in practice. "Ask your
team about an echocardiogram if you had anthracyclines" reads as education to a clinician and as advice to a
frightened survivor. The plan should require **pattern-level prohibitions** the advocate/oncologist test against
(no "you should," no implied screening schedules, no risk quantification for an individual), not just a banner.
This is the line that most easily drifts under LLM drafting.

**Accessibility/health-literacy — good targets, thin on translation and numeracy.** WCAG 2.2 AA and grade 6–8
are named (strong), but: readability formulas (Flesch–Kincaid) are weak proxies for *cancer* health literacy
(they don't catch jargon like "cardiotoxicity," "surveillance"). Add a **plain-language glossary requirement** and
**numeracy guidance** (how risk/statistics are presented). Translation (`i18n-020`) is backlogged but for many
regions non-English access *is* the access — its deferral may undercut the region the project picks.

**Source-license for descriptions — the compilation-vs-fact nuance is right but operationally risky.** The plan
correctly notes individual facts aren't copyrightable and writes its own descriptions. But **org descriptions
paraphrased closely from an "About Us" page can still be derivative**, and the "cite-and-link default" doesn't
fully protect a *written paraphrase*. Need an explicit rule: descriptions are independently authored from verified
facts, not paraphrased from copyrighted marketing copy, with a no-close-paraphrase editorial check.

**Scope vs `ewing-survivorship-late-effects` — overlap/coordination undefined.** ROADMAP places
`ewing-survivorship-late-effects` (disease-specific, pediatric→AYA, riskTier **med**) in Track 8a and this project
is the cancer-wide general sibling. The plans **do not reference each other** or define a shared schema/source-
register/verification-pipeline contract. Risk of divergent schemas, duplicated crisis-line verification, and
inconsistent guardrails across two health-domain projects. The differentiator section (4) treats them as
complementary; the *plan* should make that explicit (shared infra; Ewing as a downstream consumer of the engine).

**Avoiding endorsement — name-use is handled for reviewers, not for listed orgs.** Reviewer name-use limits are
excellent. But **listing an organization can itself imply endorsement** ("if it's in the directory it's
recommended"). The plan flags for-profits but doesn't state a neutral-listing disclaimer ("listing ≠ endorsement;
verify with your care team") or a **delisting/complaint process** if a listed org behaves badly. Findhelp and
211 both carry such neutrality framing.

**Weak / missing metrics.**
- "≥ 5 attested instances of a survivor reaching a resource" is the right *kind* of metric but **5 is arbitrary and
  attestation is undefined** — how does a partner *know* a survivor reached a resource without tracking the survivor
  (which the no-PII stance forbids)? There's a latent tension between the no-PII guarantee and the outcome metric.
  Resolve with an explicit, privacy-preserving attestation method (partner-side aggregate count, survivor self-report
  at point of use).
- **No "harm avoided / incident" metric** beyond region-mismatch = 0. Add: predatory-listing incidents = 0,
  advice-drift incidents caught in review, stale-crisis-served = 0 (already implied, make it a top-line metric).
- **No coverage/quality denominator** — "0 broken links" is meaningless without "of N entries across M topics";
  the plan rightly rejects vanity counts but still needs a *completeness* signal so the directory isn't trivially
  "perfect" by being nearly empty.
- **No time-to-re-verify SLA** stated per resource type (only "shortest cadence" qualitatively) — make the crisis,
  org, and content intervals concrete numbers so the staleness test has thresholds.

**Other concrete items.**
- **SEER/GLOBOCAN are US/global aggregate** — if the pilot region is non-US, SEER context may mislead; bind the
  epidemiology source to the chosen region in M0.
- **Decision-rule date drift**: region by 2026-08-31 is ~2 months out with Owner still "TBD" — the partner-
  acquisition plan has no *named human* accountable, which is the actual blocker, not the dates.
- **No mention of the LLM provider-neutral client's data-handling** — drafting copy through an API still sends
  source text to a third party; benign here, but worth one line confirming no PII / public-source-only inputs.

---

## 2. Competitive landscape

No incumbent does the **open, verified, region-aware, aggregated, cross-organization directory** this project
targets. Incumbents are (a) single-org content portals, (b) personalized care-plan generators, (c) helpline/
navigation services, or (d) general (non-cancer) social-service directories. Each is strong in its lane and
siloed.

**NCI — Office of Cancer Survivorship / cancer.gov survivorship.** Authoritative US government survivorship
content (Facing Forward series, late-effects info, follow-up care). *Strengths:* gold-standard accuracy, largely
**US-Government public domain** (favorable reuse), stable. *Weaknesses:* US-only; content portal, **not a
region-aware directory of services**; not a place to find *your local* survivorship clinic or helpline; can be
jargon-heavy. ([cancercontrol.cancer.gov/ocs/resources](https://cancercontrol.cancer.gov/ocs/resources),
[cancer.gov survivorship](https://www.cancer.gov/about-cancer/coping/survivorship))

**ASCO / Cancer.Net + Survivorship Compendium.** Oncology-society patient education + clinician tools; ASCO Answers
survivorship booklet; downloadable **disease-specific care plans** (breast, colorectal, lung, etc.) and special-
population resources (AYA, older adults, SGM, rural). *Strengths:* clinically authoritative, broad disease
coverage, special-population lens. *Weaknesses:* **copyrighted** (cite-and-link, not reusable); care-plan tool
is clinician-mediated; not a maintained directory of *local verified services*; US-centric.
([asco.org survivorship-compendium](https://www.asco.org/news-initiatives/current-initiatives/cancer-care-initiatives/prevention-survivorship/survivorship-compendium),
[cancer.net survivorship](https://www.cancer.net/survivorship))

**Livestrong.** Cancer **Navigation Services** — survivors submit a request and receive *vetted resources*
matched to their concerns (financial/employment/insurance, emotional support, fertility network, YMCA program).
*Strengths:* an actual human navigation + curated-resource model; fertility network at scale. *Weaknesses:* the
vetted-resource matching is **a closed, request-based service, not an open dataset**; US-centric; not transparent/
auditable; not region-aware globally. This is the **closest functional analog** — and validates the demand — but
it's a walled service, not open infrastructure. ([livestrong.org/resources](https://livestrong.org/resources/),
[how-we-help](https://livestrong.org/how-we-help/))

**National Coalition for Cancer Survivorship (NCCS) — now "Cancer Nation."** Oldest survivor-led advocacy org;
**Cancer Survival Toolbox** (free audio), insurance/employment-rights info, federal policy advocacy. *Strengths:*
trusted survivor voice, self-advocacy skills content. *Weaknesses:* advocacy/education org, **not a service
directory**; US policy focus. ([canceradvocacy.org](https://canceradvocacy.org/),
[en.wikipedia.org/wiki/National_Coalition_for_Cancer_Survivorship](https://en.wikipedia.org/wiki/National_Coalition_for_Cancer_Survivorship))

**Macmillan Cancer Support (UK) / Cancer Research UK.** Macmillan: leading UK charity — support line (nurse
specialists + money advisers), Buddies, Information & Support Centres, "Living With and Beyond Cancer."
*Strengths:* deep UK survivorship + financial support, human helpline, NCSI legacy. *Weaknesses:* **UK-only**;
copyrighted content; org-specific portal, not a cross-org open directory; a US/other-region survivor is misdirected
— **exactly the region-mismatch failure the plan targets**. ([macmillan.org.uk](https://www.macmillan.org.uk/),
[macmillan.org.uk/cancer-information-and-support](https://www.macmillan.org.uk/cancer-information-and-support))

**American Cancer Society (ACS).** "Life After Cancer" survivorship content, survivorship-clinic explainer,
**"Find Support Programs and Services in Your Area"** locator, ACS CARES navigation, 1-800-227-2345.
*Strengths:* a *local-services locator* (closest to a directory), 24/7 line, huge reach. *Weaknesses:* ACS-program-
centric locator (not a neutral all-orgs index); copyrighted; US-only. ([cancer.org/cancer/survivorship](https://www.cancer.org/cancer/survivorship.html),
[support-programs-and-services](https://www.cancer.org/support-programs-and-services.html))

**Journey Forward.** Survivorship **Care Plan Builder** + "My Care Plan" (NCCS/UCLA/ONS collaboration), free to
oncologists, data-integration focus. *Strengths:* care-plan generation, evidence-based (IOM 2005). *Weaknesses:*
a **clinician care-plan tool**, not a survivor-facing resource directory; not region-aware service discovery.
([journeyforward via NCCS](https://canceradvocacy.org/journey-forward-and-ers-advance-survivorship-care-planning-through-data-integration/))

**OncoLink / OncoLife (Penn + Livestrong).** **OncoLife Survivorship Care Plan** (personalized from a
questionnaire) + a **searchable database of US survivorship clinics**. *Strengths:* a real survivorship-clinic
*directory* exists here; trusted academic source. *Weaknesses:* US clinics only; care-plan is personalized
(different scope); not openly licensed/region-aware globally; currency of the clinic DB unclear.
([oncolink.org/support/survivorship](https://www.oncolink.org/support/survivorship),
[oncolife.oncolink.org](https://oncolife.oncolink.org/))

**Cancer Support Community (+ MyLifeLine) / Smart Patients.** CSC Helpline (community navigators connect callers
to local/national resources, support groups, lodging/transport) + MyLifeLine community; Smart Patients is a
peer online community. *Strengths:* human navigation + peer community. *Weaknesses:* navigation is **call-mediated,
not an open dataset**; community ≠ verified directory. ([cancersupportcommunity.org/get-support](https://www.cancersupportcommunity.org/get-support),
[cancer-support-helpline](https://www.cancersupportcommunity.org/cancer-support-helpline))

**findhelp.org / 211 (United Way).** General **social-services directory** — 300k+ programs, ZIP-code search, no
login/PII, CBOs claim/update listings, partnered with 211 call centers. *Strengths:* the **proven model for an
open, verified, location-aware resource directory at scale**; self-navigation; verification workflow. *Weaknesses:*
**not cancer/survivorship-specific** — no late-effects taxonomy, no clinician review, no survivorship clinics or
oncology helplines; US-only. The best *structural* template; the worst *domain* fit — which is precisely the gap.
([findhelp.org](https://www.findhelp.org/),
[company.findhelp.com 211 partnership](https://company.findhelp.com/blog/2023/08/09/enhancing-social-care-coordination-how-findhelp-partners-with-211-united-way/),
[211.org](https://www.211.org/))

---

## 3. Gaps we can fill

The incumbents are each strong but **siloed by organization, by region, by format, and by license**. The open
white space:

1. **Cross-organization, neutral aggregation.** No one indexes NCI *and* ASCO *and* Macmillan *and* local clinics
   *and* helplines in one neutral, non-promotional place. Survivors currently org-hop. We aggregate with provenance
   and no-endorsement framing.
2. **Open, machine-readable, reusable dataset (CC-BY/CC0).** Incumbent directories (Livestrong, ACS, OncoLink,
   findhelp) are walled services or copyrighted portals. An **open dataset a clinic/charity can import** is novel —
   and is the pivot-fallback artifact even if no partner ships it.
3. **Region-awareness as a *safety* property, globally.** findhelp/ACS are US-only; Macmillan UK-only. A directory
   that *refuses to misdirect across regions* — and matches crisis lines to region — is unmet for cancer survivors
   internationally.
4. **Enforced currency with provenance + staleness fail-safe.** Incumbent clinic directories silently rot.
   Schema-enforced `lastVerified`/`validUntil` + withhold-on-stale (esp. crisis) is a differentiated trust signal.
5. **Predatory/unproven-resource screening + for-profit transparency.** No incumbent directory openly flags
   for-profit capture or screens unproven-therapy clinics. A trustworthy *neutral* filter is a real gap (pending
   the §1 fix to actually build the screen).
6. **Plain-language, accessibility-gated explainers tied to verified services.** ASCO/NCI content is authoritative
   but jargon-heavy; explainers written to grade 6–8, WCAG 2.2 AA, and **linked to the local verified resource**
   close the orient-then-act loop incumbents leave open.
7. **Auditable verification trail.** Survivors and clinicians can *see* the source, retrieval date, and license —
   transparency the closed navigation services don't offer.

---

## 4. Differentiators to win

1. **Open + verified + region-aware + neutral, all at once.** Each incumbent has one or two of these; none has all
   four. findhelp has open/region but not cancer/clinician-review; ASCO/NCI have authority but not open/local/region;
   Livestrong has curation but it's closed. The intersection is the moat.
2. **Safety-as-architecture, not disclaimer.** Withhold-on-stale crisis lines, schema-enforced provenance/region,
   blocking expert sign-off, and a refused-content set make trust *verifiable*. This is a credibility differentiator
   for the exact audience (clinicians won't hand survivors an unaudited list).
3. **An engine, not a one-off.** The schema + source-register + verification pipeline + staleness fail-safe is a
   **reusable verified-health-resource-directory engine** (see §7). Incumbents built bespoke portals; we build infra
   multiple Hee-Lee Oss projects consume.
4. **vs `ewing-survivorship-late-effects` — complementary, not competing.** That sibling is **disease-specific,
   pediatric→AYA, deep late-effects content** (COG-style long-term follow-up, narrow population, riskTier med). This
   project is the **cancer-wide, breadth-first directory + general explainers**. The winning design: **shared
   infrastructure** (one entry schema, one crisis-line verification protocol, one source-register format, one
   accessibility/expert-review gate), with Ewing as the **deep vertical** that imports the general engine and adds
   disease-specific depth. The general project should own and harden the engine; the Ewing project proves the
   depth path. The plans must cross-reference and share the schema package (currently they don't — see §1).
5. **Honest delivery contract.** "Shipped = a real survivor reached a real resource," not "merged," plus the
   build-vs-mothball/pivot rule, is a differentiator in *trustworthiness of the project itself* — rare in this space.

---

## 5. Claude API leverage

**Where Claude clearly helps (drafting/normalization/triage — never the source of truth):**

1. **Plain-language explainer drafting + readability enforcement.** Draft grade 6–8 copy from human-vetted source
   facts, surface jargon, propose glossary entries, flag advice-drift phrasings ("you should," implied screening
   schedules) *for the human/expert to remove*. Strong fit for the accessibility/health-literacy gap.
2. **Resource summarization + categorization with provenance.** Given a vetted source page, propose `topics[]`,
   `audience[]`, `resourceType`, `cost`, and a neutral description — **each field traced to a quote/span the human
   verifies**. Speeds M2 authoring without inventing facts.
3. **Link-health + content-drift triage.** Beyond 404-checking, have Claude diff a re-fetched page against the
   recorded snapshot and **classify the change** ("phone number changed," "program appears closed," "eligibility
   narrowed") to *prioritize human re-verification* — directly attacks the §1 currency gap. Claude flags; humans
   confirm; nothing auto-publishes.
4. **Region-matching + normalization.** Normalize messy `regionServed` data, propose granularity, and flag likely
   region-mismatches for review (US 988 shown to a UK survivor) — as a *linter*, not an authority.
5. **Predatory/unproven-resource pre-screen.** Claude can *flag candidate red-flags* (cure claims, supplement
   sales, regulatory-action language) for the human screen — surfacing, never deciding.
6. **Translation drafting** for `i18n-020`, with mandatory per-language clinician + advocate review.
7. **COI / contribution-poisoning triage** — flag a submitted "clinic" that pattern-matches a for-profit or fake
   listing for human verification.

**Where Claude must NOT decide (hard lines, consistent with the plan):**

- **No medical advice, ever** — Claude must not generate individualized guidance, risk estimates, screening
  schedules, or anything a survivor could act on as advice. Drafting education ≠ giving advice; the expert gate is
  the backstop.
- **No fabricated resources, contacts, citations, or facts.** Claude never *originates* a helpline number, org,
  URL, or statistic. Every assertion is grounded in a human-vetted `Source`. Crisis numbers especially are
  **human/live-verified against the operator**, never model-recalled.
- **Resource vetting + endorsement + delisting decisions are human-owned.** Whether to *list* an org, *flag* it
  for-profit, *exclude* it as predatory, or *delist* it is an editorial/expert decision, not a model output.
- **Clinician + advocate sign-off on any health guidance is non-negotiable and blocking.** Claude output never
  ships without recorded oncologist + advocate approval.
- **Accuracy, region-correctness, and currency are human-verified**, not model-asserted. Claude's role is to
  *accelerate and surface*, with a human verifying every field before publish.
- **No PII / public-source-only inputs** to the API; confirm the neutral LLM client sends only public source text.

---

## 6. Ten concrete optimizations

1. **Add a listing-eligibility rubric + predatory/unproven-therapy exclusion screen** (separate from source-license
   vetting) to `policy-001`/`sourcing-004`, with testable red-flag criteria — closes the biggest safety gap.
2. **Add content-drift detection** (page snapshot/hash diff + Claude change-classification) to `verify-007`, not just
   HTTP link-checking — re-verify *facts*, not just URLs.
3. **Make staleness SLAs concrete numbers** per resource type (crisis ≤ N days, org ≤ N months, content ≤ guideline-
   update or N months) so the staleness test has real thresholds.
4. **Design the "no verified resource in your region" UX state and a neutral-listing disclaimer** ("listing ≠
   endorsement; verify with your care team") + a public **delisting/complaint path**.
5. **Codify the education-vs-advice boundary as pattern-level prohibitions** (lint rules + reviewer checklist), not
   only a banner — catch advice-drift in CI/review.
6. **Resolve the no-PII vs outcome-attestation tension**: define a privacy-preserving attestation method and replace
   the arbitrary "≥ 5" with a partner-defined, method-explicit target.
7. **Make the shared-engine contract explicit with `ewing-survivorship-late-effects`**: one schema package, one
   crisis-verification protocol, one source-register format; cross-reference both plans (general = engine owner,
   Ewing = deep consumer).
8. **Add a plain-language glossary + numeracy-presentation requirement** to the readability gate (Flesch-Kincaid
   alone misses cancer jargon).
9. **Bind the epidemiology context source to the chosen region in M0** (SEER for US, region-appropriate registry
   otherwise) so aggregate context isn't misleading.
10. **Name an accountable human for the partner-acquisition timeline now** (Owner is "TBD"); add a
    no-close-paraphrase editorial check so written descriptions aren't derivative of copyrighted "About" copy.

---

## 7. Parallel & perpendicular spin-offs

**Parallel (same engine, adjacent content):**
- **`ewing-survivorship-late-effects`** (exists in ROADMAP 8a) — the disease-specific deep vertical; should consume
  this project's schema/pipeline.
- **`nutrition-during-treatment`** — verified, region-aware nutrition-support resources + plain-language (education-
  only, dietitian-reviewed) — same directory engine, different topic/reviewer profile.
- **`benefits-navigator`** — verified directory of financial-toxicity / insurance / disability / employment-rights
  resources for survivors (financial toxicity is already a topic here; could spin into its own deep vertical).
- **`community-resource-maps`** — geospatial layer over the directory (find verified survivorship clinics/support
  near you), reusing `region`/`regionServed`.

**Perpendicular (new artifacts from the same data/skills):**
- **`question-prompt-lists`** — generic, non-personalized "questions to ask your survivorship team" packs
  (education-only, expert-reviewed); pairs with each explainer. Already hinted at in backlog (`careplan-022`).
- **Generalized `verified-health-resource-directory` engine** — extract schema + source-register + verification
  pipeline + staleness fail-safe + accessibility/expert-review gate as a **standalone reusable package** that any
  Hee-Lee Oss health-resource project (cancer or otherwise) instantiates. This is the highest-leverage spin-off.
- **MCP server** — expose the verified, region-filtered directory + provenance as **read-only MCP tools**
  (`search_resources(region, topic, audience)`, `get_provenance(id)`, `verify_crisis_line(region)`), so survivorship-
  clinic chatbots / care-team tools can query *vetted, region-correct, currency-checked* resources instead of
  hallucinating them. The withhold-on-stale + region-match logic enforced server-side makes it a safe primitive.
  (Strictly retrieval of human-verified facts — never advice generation.)

---

## 8. Open questions for the maintainer

1. **Pilot region** — US (favorable NCI public-domain reuse, large population, but crowded incumbents) vs a region
   with *less* existing coverage (more additive, but reviewer/source availability harder)? This choice drives
   everything (corpus, reuse legality, reviewers, epidemiology source).
2. **Predatory-resource screen** — are some categories *categorically excluded* (alt-cancer-cure clinics, supplement
   sellers, stem-cell tourism), or all merely flagged? Where exactly is the line, and who adjudicates?
3. **No-PII vs outcome attestation** — how does a partner attest "a survivor reached a resource" without tracking
   the survivor? What's the privacy-preserving method, and is "≥ 5" the right bar?
4. **Shared infra with `ewing-survivorship-late-effects`** — will the two share one schema/pipeline package, and who
   owns it? (Strong recommendation: this project owns the engine.)
5. **Dataset license — CC-BY-4.0 vs CC0?** (Already flagged; CC0 maximizes partner import, CC-BY preserves
   attribution.) Needs the governance decision before M4 export.
6. **Crisis-line region granularity** — national-only, or subnational? What's the binding rule that guarantees zero
   region-mismatch for crisis lines, and how is it tested?
7. **Translation timing** — is `i18n` really backlog, or does the chosen region make non-English access a launch
   requirement?
8. **Contribution model** — curator-only at launch (tighter bar) vs community submissions with the human-verify gate
   (more coverage, more poisoning surface)?
9. **Endorsement framing** — what neutral-listing disclaimer and delisting/complaint process will ship so a listing
   isn't read as a recommendation?
10. **Named accountable owner + reviewer pipeline** — Owner is "TBD" with a 2026-08-31 region deadline; who is
    accountable now, and what's the concrete reviewer-recruitment channel?
