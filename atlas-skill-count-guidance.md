# How many skills will Atlas need in production?

**Short answer:** more than 20, but not hundreds if the library is governed well. Expect about 25–35 at launch, 40–70 after the first year, and about 60–100 at maturity. Past roughly 100, more skills usually means duplication rather than new capability.

These are planning estimates, based on what the prototype showed and on how skill libraries usually grow. They aren't measurements. All names and examples below are illustrative and made up.

---

## 1. The estimate

| Stage | Skills | What drives the number |
|---|---|---|
| Launch | 25–35 | Today's advisor questions (the 153-question workbook needed 22), plus a few must-have actions |
| Year 1 | 40–70 | Read-only skills become actions, gaps get built, new user groups arrive, legitimate program variants |
| Mature | 60–100 | Steady state with regular merging and retiring |
| Warning sign | > 100 | Usually near-duplicates, one skill per question, or variants that should be one skill with parameters |

### Why it starts near where we are

The workbook's **153 questions mapped to 22 skills** in the prototype, about **7 questions per skill**. That ratio holds because a skill is a *procedure*, not a question:

| Skill (prototype) | Questions it answers | Example wordings |
|---|---|---|
| CIO perspective brief | 16 | "What's the CIO's view on equities vs fixed income right now?" · "Does the CIO currently prefer stocks or bonds?" · "How should I explain the Fed to a conservative client?" |
| Client message draft | 16 | "Write a reassuring note about today's selloff" · "Draft a follow-up after our review meeting" |
| Product shortlist | 13 | "Find a low-cost large-cap ETF on the approved list" · "What income options fit a conservative client?" |
| Brokerage transition assessment | covers suitability, plus eligibility-only and fees-only modes | "Should the client move to the advisory program?" · "Would it cost them more?" |

Different wordings belong in the **intent catalog**, not in new skills.

---

## 2. What pushes the count up

### 2.1 Moving from "read" to "act"

Almost every prototype skill explains, compares or prepares. When Atlas starts *doing* things, each action needs its own skill. Each comes with confirmations, approvals, an autonomy ceiling and never rules.

| Today (read) | Tomorrow (act), each a new skill |
|---|---|
| Brokerage transition assessment | **Submit advisory proposal** (L2, advisor confirms, compliance pre-check) |
| Rebalance scenarios | **Book a rebalance** (L2, trade-window rules, tax-lot choice) |
| Client lists | **Create follow-up tasks for a list** (L2, writes to the work queue) |
| Contacts and issues | **Open a service request** (L2, with routing and status tracking) |
| Fund details and eligibility | **Start a subscription for an alternative fund** (L3, documents, investor checks) |

*Likely addition: 8–15 skills.*

### 2.2 Gaps getting built

The prototype's gap backlog already lists capabilities advisors ask for. Each one that gets built usually brings one or two skills.

| Gap today | Likely skills once built |
|---|---|
| `planning.wealth_strategies` (property sale, lending) | Property sale planning · Lending options |
| `holding.screen` (look-through holdings) | Who holds this security (directly or in funds) |
| `docs.extract` (read an attached statement or proposal) | Review an outside statement · Compare a competitor's proposal |

*Likely addition: 5–10 skills.*

### 2.3 New user groups

Today's library is for advisors. Other roles ask different questions in different words, and need different never rules.

| User group | Example skills |
|---|---|
| Service team | Account maintenance status · Transfer troubleshooting |
| Specialists | Concentrated-position case prep · Structured-note issuance summary |
| Branch managers | Team pipeline review · Coverage gaps in my branch |
| Compliance reviewers | Review queue triage · Explain why an alert fired |

*Likely addition: 8–20 skills, depending on rollout.*

### 2.4 Variants that really differ

A split is justified only when the *procedure* differs: different rules, disclosures, eligibility or approvals. Different wording or a different input value isn't enough.

| Split? | Example | Why |
|---|---|---|
| **Yes** | Managed portfolio program assessment vs Unified account program assessment | Different eligibility minimums, fee schedules and required disclosures |
| **Yes** | Retirement account withdrawal vs taxable account withdrawal | Different tax rules and required notices |
| **No** | "Cash options for large balances" vs "Cash options for small balances" | Same procedure; the amount is a slot |
| **No** | "CIO view on equities" vs "CIO view on bonds" | Same procedure; the topic is a slot |

### 2.5 Proactive work

As data gets richer, alerts and monitoring grow: "clients drifting from their target", "maturing notes this month", "concentration above the line". Keep these as **one monitoring skill with configurable rules** where possible, not one skill per alert.

---

## 3. What should hold the count down

### 3.1 Skills should not be one per question

| Request | Wrong response | Right response |
|---|---|---|
| "Advisors also say 'park the cash' for cash options" | New skill "Cash parking options" | Add the phrasing to the `cash_options` intent |
| "We need a CIO view on emerging markets" | New skill "EM CIO view" | Same CIO perspective brief; the topic is a slot |
| "Eligibility only, without the full assessment" | New skill "Program eligibility check" | A mode of the existing skill (the prototype found this gap: finding F1 in the routing walkthrough) |

### 3.2 Near-duplicates from business authoring

Business-written skills drift into near-duplicates. Typical clusters to watch for:

- "Client summary" · "Client brief" · "Household snapshot" · "Meeting summary"
- "Market update for clients" · "Client market note" · "Market commentary draft"
- "Who should move to the program" · "Program candidates" · "Conversion opportunities"

The prototype already has the tools to stop this. Check **I06** and the DUP/OVERLAP scores flag proposals that are too similar, and the review queue routes them to the taxonomy steward. In production, **DUP must block, not warn.**

### 3.3 Capabilities should grow faster than skills

New data or a new calculation usually belongs in an *existing* skill's plan.

| Need | Wrong | Right |
|---|---|---|
| Show after-tax returns in performance answers | New skill "After-tax performance" | Add an `after_tax` output to the performance capability; map a section to it |
| Include ESG scores in product shortlists | New skill "ESG product search" | Add ESG fields to the shelf search tool; ESG becomes a criterion |

---

## 4. What scale changes in the design

Routing gets harder as skills multiply, because more of them sound alike. Shortlist-then-pick (the agent shortlists 5–6 options and a small model picks one) holds up well into the low hundreds, but only if these are in place:

| Requirement | Why | Prototype status |
|---|---|---|
| A **"not for"** line on every intent with an OVERLAP warning | The most useful signal for telling close options apart | Target field; added for about 25 intents in `intent_view.py` |
| A **meaning-based shortlist** (embeddings), not keywords | The keyword shortlist missed the right intent for 3 of 44 new questions | Keyword stand-in today |
| A **routing regression set** that grows with every skill | Catches a new skill that steals traffic from an old one | 153 + 153 reworded + 44 held out |
| **Test scenarios required before release** | A skill without tests can't show it routes or answers correctly | Test lab drafts them; owners confirm |
| **Every output section has a data source** | Otherwise the model makes the section up | Coverage dimension; 11 skills still have gaps |

---

## 5. Signals to watch

| Signal | Healthy | Act when | Action |
|---|---|---|---|
| Right skill first time (routing evals) | ≥ 90% | Below 85%, or a drop after a release | Add "not for" lines and phrasings; check the newest skills for overlap |
| Requests needing a clarifying question | 3–8% | Above 12% | Find the skill pairs being asked about; merge or sharpen them |
| Confusion between a pair of skills | Rare | Any pair above 5% of either skill's traffic | Merge, or rewrite both "not for" lines |
| Skills with fewer than 10–20 real requests a month | A few new ones | Older than 3 months and still low | Merge into a neighbour or retire |
| Gap backlog demand | Visible and ranked | A gap with sustained demand | Build the capability; then decide whether it needs a new skill or fits an existing one |
| Unsourced output sections (C21) | 0 for released skills | Any | Map, add a capability, or drop the section |

Treat **skill count as a cost to justify, not a measure of progress.** Two numbers make a better health check: how much real demand the skills cover, and how often routing is right first time.

---

## 6. New skill, new phrasing, or new capability?

Ask these questions in order:

1. **Is it a different wording of something Atlas already does?** → Add a phrasing to the existing intent. *(Most requests end here.)*
2. **Is it the same procedure with a different input** (topic, amount, client, program)? → Use a slot on the existing skill.
3. **Is it the same procedure with an extra piece of data or calculation?** → Extend a capability and map a section to it.
4. **Is it a narrower slice of an existing procedure** (eligibility only, fees only)? → Add a mode to the existing skill.
5. **Does the procedure itself differ** (rules, approvals, disclosures, never rules, autonomy level)? → **New skill.**
6. **Does it need data or a calculation nobody provides?** → Register a gap, log demand, and decide later.

---

## 7. Governance to put in place now

Plan for 40–70 skills within a year, and build this before you get there:

- **One accountable owner per skill** (the pack owner), with a named backup.
- **No release without tests:** confirmed scenarios, including held-out wordings, edge cases and fault injection, at the readiness level the skill's risk requires.
- **Overlap checks that block:** DUP blocks publication; OVERLAP requires "not for" lines on both sides and steward sign-off.
- **A routing regression run on every catalog change**, comparing right-first-time and clarify rate before and after.
- **A quarterly library review:** merge or retire low-traffic and overlapping skills, rank the gap backlog by demand, and re-confirm drafted scenario labels.
- **A published skill catalog** (name, owner, purpose, not for, autonomy level, readiness), so authors check before they propose.

---

## 8. Summary

| | |
|---|---|
| Launch | 25–35 skills |
| First year | 40–70 skills |
| Mature | 60–100 skills, held there by merging and retiring |
| Biggest growth drivers | Read → act, built gaps, new user groups |
| Biggest risk | Near-duplicates and one-skill-per-question |
| Best defences | Phrasings and slots before new skills; blocking overlap checks; tests before release; a growing routing regression set |
| Health metrics | Demand covered · right first time · clarify rate · traffic per skill |
