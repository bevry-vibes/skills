Assisted-by: OpenCode · DeepSeek V4.1 Flash <opencode-deepseek-deepseekv41flash@local>

# Bevry boycott policy — plan and source registry

> Provenance: the prompt that initiated this plan is recorded in [1795443392700-bevry-boycott-policy.prompts.md](./1795443392700-bevry-boycott-policy.prompts.md).
> Date: 2026-11-23. Status: **draft for owner review** — no `boycott.md` commit until the copy is approved.

## 1. Context

The owner wants a universal boycott of Vercel, recorded in a new `bevry-vibes/skills/boycott.md`, citing the 2026-03-18 thread at <https://x.com/balupton/status/2034409769994469716>. The same policy should include a BDS-aligned vendor-review process using verifiable datasets, and should leave room for other concerns (surveillance, AI, labour, environment, and similar) without turning into an unbounded blacklist.

The thread’s themes, as stated by the owner:

1. Vercel enabled data mining on all the owner’s projects and accounts without consent.
2. That included a personal website last deployed in 2018.
3. The owner characterises the “rebuilt with AI” direction as extraction and surveillance.
4. The owner records political concerns about Vercel’s alignment and the wider surveillance/control agenda.

The policy must record the owner’s decision without presenting contested claims as independently adjudicated facts.

## 2. Objectives and non-goals

**Objectives**

- A single, discoverable `boycott.md` skill that agents and contributors must check before adding a dependency, vendor, service, font, or deployment target.
- An explicit, universal Vercel entry with a complete product scope.
- A BDS-aligned review process with primary sources, evidence grades, and a maintainable registry.
- A clear split between **mandatory blacklist**, **review**, and **watchlist**.
- Legal and anti-bias guardrails, because this is a public policy with real-world consequences.
- Machine-checkable enough for CI and agent workflows, human-readable enough for review.

**Non-goals**

- A blanket boycott of individuals, nationalities, ethnicities, religions, or protected groups.
- A claim that every entry is a legal finding.
- Automatically importing every BDS consumer target without an owner decision and a viable alternative.
- Replacing `policy.md` (AI reciprocity) or `license.md` (licence hygiene); this policy sits alongside them.

## 3. Policy model

Use three tiers so the policy can grow without becoming arbitrary:

| Tier | Meaning | Enforcement |
| --- | --- | --- |
| **Mandatory** | Owner-approved; do not add, deploy, or procure | Blocking; no exceptions without owner sign-off |
| **Review** | Credible evidence; requires an alternative/impact assessment before use | Agent must stop and ask; time-boxed decision |
| **Watchlist** | Concern noted; no immediate ban | Record and monitor; no blocking |

Every entry needs: legal entity, parent/subsidiaries, product scope, specific conduct, public evidence, date, confidence, and any exception.

## 4. Vercel scope and current impact

“Anything by Vercel” should be interpreted explicitly. The draft scope is:

- **Frameworks/tooling:** Next.js, Turborepo, SWR, Vercel AI SDK (`ai`, `@ai-sdk/*`), `@vercel/*` packages, `vercel` CLI, `v0`.
- **Hosting/infrastructure:** Vercel deployments, preview deployments, Vercel KV/Blob/Postgres/Edge/Functions, analytics, speed insights, toolbar, flags, OTEL.
- **Design/assets:** Geist and Geist Mono fonts, Vercel Labs projects including UI SDK (`@ui-sdk/*`), and Vercel-branded templates.
- **Accounts/procurement:** paid Vercel plans, team seats, marketplace purchases, and any service that requires a Vercel account.

Current repository impact (direct dependencies):

- `translation-comparison-en-id/site` uses `@fontsource-variable/geist` — the Geist font is Vercel-owned and must be replaced (for example Inter, IBM Plex Sans, or Public Sans).
- No current Tailwind project directly uses Next.js, SWR, Turborepo, the Vercel AI SDK, or Vercel hosting.
- `democratic-ai/site` has optional `@vercel/blob`, `@vercel/functions`, and `@vercel/kv` peer references in its lockfile from a dependency; audit the transitive/optional path before enforcing.
- `coss-ui` itself uses Next and Turborepo, but it is not a current project. If Coss is adopted, use copied core components, not its Next package; its best experience still requires Next, which this policy would ban.
- `kumo` has optional `@vercel/*` peers in its own lockfile; audit if adopted.
- Vercel UI SDK is banned, not merely “watch”.

**Open decision:** does “anything by Vercel” include Vercel-maintained open-source projects (Next.js, SWR, Turborepo, AI SDK, Geist)? The draft says yes. If the owner wants only hosted services, the scope must be narrowed before approval.

## 5. BDS-aligned review

BDS (Boycott, Divestment, Sanctions) is a Palestinian-led campaign. This policy should adopt a **BDS-aligned vendor review** for software procurement and infrastructure, not an automatic blanket ban of every name that appears on any list.

Use BDS’s own criteria as the campaign source:

- **BDS guide to boycott and pressure targets:** <https://bdsmovement.net/Guide-to-BDS-Boycott>
- **BDS corporate complicity criteria:** <https://bdsmovement.net/news/bds-corporate-complicity-criteria>
- **No Tech for Apartheid:** <https://bdsmovement.net/no-tech-apartheid>

The BDS criteria focus on direct complicity: military, logistical, intelligence, financial, and infrastructure support; settlement enterprise; and economic practices that entrench the occupation. Consumer, organic, pressure, and divestment targets are different categories and should not be collapsed into one list.

### Source registry

| Source | Publisher | What it provides | Format / access | Strengths | Limits |
| --- | --- | --- | --- | --- | --- |
| BDS guide and complicity criteria | Palestinian BDS National Committee (BNC) | Campaign targets, criteria, categories | Web pages | Primary campaign source; explicit selection criteria | Advocacy source; target list changes; not a legal finding |
| UN OHCHR database (A/HRC/63/20, 25 Sep 2026) | UN Office of the High Commissioner for Human Rights | 214 business enterprises linked to listed settlement activities | Report + database; check current download | Official UN process; published methodology; entity names | Settlement scope only; not a general BDS list; updates periodically |
| AFSC Investigate | American Friends Service Committee | Corporate database with salience/culpability/resistance scoring | Web database; methodology page | Transparent scoring; cites UN/Who Profits | NGO methodology; not a legal finding |
| Who Profits | Independent Israeli research centre | Corporate involvement in occupation economy; settlement, population control, economic exploitation | Searchable database + reports | Deep company profiles; Israeli research centre | Not open data; licence/terms; advocacy-adjacent |
| B’Tselem | Israeli human rights organisation | Reports, testimony, analysis | Web | Israeli human-rights documentation | Context/corroboration, not a vendor list |
| Human Rights Watch | International NGO | *A Threshold Crossed* (2021) and later reporting | Web/report | Legal analysis; widely cited | Not a vendor list |
| Amnesty International | International NGO | *Israel’s apartheid against Palestinians* (2022) | Web/report | Legal analysis; widely cited | Not a vendor list |
| PCBS Open Data Portal | Palestinian Central Bureau of Statistics | Official Palestinian statistics | CKAN portal; datasets | Official statistics; open data | Context, not boycott targets |
| OCHA oPt / HDX | UN OCHA | Humanitarian facts, casualties, PCBS datasets | Web/HDX | Official humanitarian data | Context, not boycott targets |
| Business & Human Rights Resource Centre | BHRRC | Company responses, lawsuits, news | Web | Right-of-reply material | Aggregator; verify primary sources |
| USCPR BDS list / is-boycott.com | Secondary advocates/aggregators | Convenience lists | Web | Leads | Not authoritative; do not cite as primary |

**Recommended rule:** BDS mandatory entries require a BNC source plus one independent corroborating source (UN, AFSC, Who Profits, B’Tselem, HRW, Amnesty, or company disclosure). A single secondary aggregator is a lead, not a ban.

## 6. Other tangents of concern

Add these as **review criteria**, not automatic bans:

- **Consent and data mining:** non-consensual telemetry, model training on customer data, retroactive policy changes.
- **Surveillance and policing:** military, border, carceral, ICE, or predictive-policing contracts.
- **AI and labour:** training-data provenance, content moderation labour, model licences, reciprocity (link to `policy.md`).
- **Environment:** energy/water use, extraction, greenwashing.
- **Labour:** forced labour, child labour, union suppression, worker surveillance.
- **Open-source sustainability:** licence changes, relicensing, closed forks of community projects.
- **Paywalled UI kits:** open-core or “Pro” tiers where the components, themes, charts, templates, or agent tooling needed for production are not FLOSS.
- **Political neutrality and bias:** the policy must apply consistently and must not become a proxy for hostility to a nationality or religion.
- **Legal exposure:** anti-boycott laws, procurement rules, competition law, defamation.

### 6.1 Household finance: superannuation

The owner’s research post is <https://discourse.bevry.me/t/australian-super-funds-consequences/1314>. It argues that Australia’s compulsory super system channels retirement savings into weapons manufacturers, fossil-fuel expansion, and gambling, and that the government is pushing super funds toward defence/AUKUS investment. That is a personal-finance and policy question; it is not a project dependency.

**Scope boundary:** this is owner-directed personal guidance, not a project CI rule. The same evidence standard applies, and it can become a project category only if the owner extends scope.

Themes to verify:

- Super assets are roughly $4.2–4.5T, around 150–160% of GDP.
- “Best financial interests” fiduciary duty creates a returns pressure that can conflict with ethical exclusions.
- Default MySuper and “ethical”/“sustainable” options differ substantially; marketing labels are not proof.
- Weapons exposure includes Lockheed Martin, BAE Systems, Raytheon/RTX, Elbit Systems, Thales, and Honeywell.
- Fossil-fuel expansion exposure is concentrated in Santos, Woodside, and Whitehaven; gambling is often unscreened in index options.
- Government/AUKUS proposals would deepen defence investment from super; verify current policy status.
- Candidate ethical funds/ETFs (Australian Ethical, Future Super, Vanguard VETH/VESG, Raiz Emerald) are research leads, not endorsements; verify current holdings, screens, fees, and returns.

This section uses the owner’s post and its cited sources only; replies are intentionally excluded.

| Source | Publisher | Use | Limits |
| --- | --- | --- | --- |
| APRA superannuation statistics | APRA | Fund size, member counts, industry aggregates | Official; not holdings-level |
| APRA quarterly superannuation statistics | APRA | Quarterly industry data | Official; lag |
| ATO YourSuper comparison tool | ATO | Compare products/fees/returns | Official; not ethics |
| Fund portfolio holdings disclosures | Individual funds | Actual holdings by investment option | Twice-yearly; entity/value ranges vary; check the date |
| Market Forces Climate Wreckers Index | Market Forces | Fossil-fuel expansion exposure | Advocacy methodology; use as a lead, verify holdings |
| RIAA | Responsible Investment Association Australasia | Responsible-investment context and fund claims | Industry body; not a target list |
| ASFA research/statistics | ASFA | Super system data and policy | Industry body; verify primary data |
| RBA Financial Stability Review | Reserve Bank of Australia | System-level data and projections | Official; not fund-level ethics |
| Future Fund holdings | Future Fund | Sovereign wealth holdings | Context cited by the owner |
| ABC investigations | ABC News | Weapons/super investigations | Journalism; verify methodology |
| Super Consumers Australia | Consumer body | Fees, products, member outcomes | Consumer context; not ethics |

### 6.2 Travel providers

The owner’s research table is <https://discourse.bevry.me/t/travel-providers-ethical-practical-implications/1315>. It maps parent companies, sub-brands, BDS/UN listings, baggage policies, and consumer reputation across Booking Holdings, Expedia, Trip.com, Tongcheng, Traveloka, Etraveli, Kiwi.com, Fareportal, Wego, Dohop, and Sky-Tours.

Themes to verify:

- Booking.com and Expedia are listed on the UN OHCHR settlement-enterprise database; Amnesty’s *Destination: Occupation* documents settlement listings by major travel platforms.
- BDS has an ethical-tourism campaign; verify current targets and tools before acting.
- The table maps parent companies and sub-brands; use it as the starting point and verify current listings and sources.
- Practical constraints (refunds, baggage, support, fulfilment path) vary by fare, route, and merchant.
- The table records consumer/operational reputation as a practical factor.
- “No BDS involvement” is not an endorsement; verify ownership, current listings, and consumer record.

| Source | Publisher | Use | Limits |
| --- | --- | --- | --- |
| UN OHCHR business-enterprise database | UN OHCHR | Settlement-linked enterprise listing | Settlement scope; entity-level; updates periodically |
| Amnesty *Destination: Occupation* | Amnesty International | Travel-platform settlement listings | 2019 report; verify current listings |
| BDS ethical-tourism campaign | Palestinian BDS National Committee | Travel boycott guidance | Verify current campaign page/tools |
| Company disclosures/filings | Travel companies | Brands, ownership, policies | Self-reported; changes |
| BBB / Trustpilot / ComplaintsBoard | Complaint platforms | Practical service risk | Not human-rights evidence; self-selection bias |
| Parent company factsheets | Booking Holdings, Expedia, etc. | Brand and subsidiary mapping | Corporate self-description |

**Recommended rule:** use the table as the starting point, then verify the current UN/Amnesty/BDS sources and the practical refund/baggage path. This section uses the owner’s table and its cited sources only; replies are intentionally excluded.

### 6.3 Tangential consumer sources (research leads, not project policy)

These were reviewed for source-discovery value only. They are not evidence for software dependencies.

| Source | Upstreams | Downstreams | Use / caveat |
| --- | --- | --- | --- |
| Shop Ethical (ethical.org.au) | Ethical Consumer, BHRRC, CDP, Good On You, EWG Skin Deep, iFixit, Open Secrets, InfluenceMap, Amnesty, Greenpeace, Oxfam, SOMO, Violation Tracker, company ownership data | Consumers; app/book; no further research layer identified | Useful for consumer brand/ownership and right-to-repair examples. It is an aggregator; do not count it as independent corroboration of its upstreams. |
| Ethical Consumer (ethicalconsumer.org) | Own research, direct company requests, Oxfam, Friends of the Earth, War on Want, news, public records, directories | Shop Ethical (explicitly lists Ethical Consumer as an assessment source); magazine; Best Buy label | Useful methodology and Israel-Palestine ratings. Paywalled; not primary evidence. |
| SkinSort (skinsort.com) | CosIng, PubMed, CosmeticsInfo, brand ingredient lists | Consumers; affiliate retailers; CosDNA/SkinCarisma alternatives | Ingredient safety/product compatibility only; no corporate ethics or boycott evidence. Not relevant to project dependencies. |

Local Kagi research sessions (`~/Documents/AI/kagi`) contain useful consumer-product source leads, but the exports preserve claims more reliably than citations (many `<kcite>` markers are empty and JSON exports have no citation table). Useful areas:

- **Data sovereignty / surveillance capitalism:** Shoshana Zuboff, Cory Doctorow, Dmytri Kleiner, Trebor Scholz, Michel Bauwens, EthicalSource, iFixit, EU repair rules, Cloudflare Pay Per Crawl.
- **Superannuation:** Smedley Butler, Naomi Klein, Chalmers Johnson, Adam Curtis, Foster & McChesney, ICIJ/Panama Papers, The Australia Institute, MAPW, ABC “Fortunes of War”.
- **Corporate accountability:** Teva DOJ/EU/FCPA coverage; useful for the Teva entry and corporate-impunity framing.
- **Ingredient/product sessions:** FDA/EFSA/PubMed-type claims are present but the source URLs are mostly stripped; re-search before reuse.

These are not part of the boycott registry.

## 7. Evidence, entities, and decisions

- **Entity resolution:** legal name, parent company, subsidiaries, brands, LEI/ticker where possible.
- **Specific conduct:** what the entity does, where, and under which contract/operation; avoid guilt by association.
- **Evidence grade:**
  - **A:** official UN/court/regulator finding, company admission, or contractual disclosure.
  - **B:** two independent reputable NGOs with published methodology.
  - **C:** one reputable NGO or investigative media; watchlist only.
- **Right of reply:** record company responses and dates.
- **Archive:** save links (Wayback/PDF) because pages change.
- **Decision record:** owner sign-off, date, scope, exceptions, review date.
- **Review cadence:** every 6 months, or when a major source updates (for example the UN database).
- **Exception register:** time-bound, with a removal/migration plan; never silent.

## 8. Legal and ethical guardrails

- **Not legal advice.** Anti-boycott, procurement, competition, and defamation laws vary by jurisdiction. Review before enforcing a public policy.
- **No protected-group targeting.** The policy targets institutions and conduct, not Israelis, Palestinians, Jews, Muslims, or any nationality/ethnicity/religion.
- **Criticism of a state is not antisemitism.** Apply the same human-rights standard to all states and vendors; avoid antisemitic tropes and dual-loyalty claims.
- **No compelled personal speech.** Contributors follow project procurement rules; personal speech is out of scope.
- **Publish the methodology.** Keep the evidence standard and exceptions visible.
- **Right of reply and correction.** A public policy must be correctable.
- **Do not import a whole list blindly.** Different lists use different criteria; scope and alternatives matter.

## 9. Implementation

1. Approve the `boycott.md` copy.
2. Add `boycott.md` to `bevry-vibes/skills` and link it from `README.md`.
3. Add the skill reference to every project `AGENTS.md`.
4. Create a machine-readable `boycott-data.yml` (or `.md` table) with entity, parent, scope, evidence, grade, status, date, exceptions.
5. Add a dependency/CI check:
   - direct dependencies: `next`, `@vercel/*`, `vercel`, `geist`, `swr`, `turbo`, `ai`, `@ai-sdk/*`, `@ui-sdk/*`;
   - transitive and optional peers;
   - fonts/assets (Geist);
   - deployment config.
6. Migrate existing violations: replace Geist in `translation-comparison-en-id/site`; audit `democratic-ai` optional peers; remove Vercel UI SDK from consideration.
7. Publish a migration log and review date.
8. Re-review every 6 months and after major dataset updates.

## 10. Risks

- **Overbreadth:** banning Next.js/SWR/Turborepo affects tooling and contributions; confirm scope.
- **Transitive noise:** optional peers and dev-only tools can create false positives.
- **Legal:** anti-boycott and procurement rules; require counsel.
- **Defamation:** contested claims must be attributed and dated.
- **Bias:** the policy must not become a proxy for discrimination; add explicit guardrails.
- **Maintenance:** target lists and corporate structures change; stale data undermines credibility.
- **Political pressure:** a public policy will attract criticism; keep evidence and appeal paths visible.
- **Vendor alternatives:** BDS targets may include cloud providers with no practical alternative; define review and exception paths.

## 11. Open questions

- Does “anything by Vercel” include Next.js, SWR, Turborepo, AI SDK, Geist, and Vercel Labs? The draft says yes.
- Does the BDS process create mandatory bans immediately, or start as a review/watchlist with owner sign-off?
- Which BDS category is in scope: consumer, pressure, divestment, or all three?
- Should the policy be public in `bevry-vibes/skills`, or split into a public process and private entity list?
- Is legal review required before publication?
- What is the exception process for existing contracts and essential infrastructure?
- Who owns the 6-month review?

## 12. Draft copy

The draft `boycott.md` is in the same commit window for review. It is **not committed** until the owner approves the wording.
