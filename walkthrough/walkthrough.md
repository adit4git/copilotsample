# Skill Studio Lite v1.8: walkthrough of every feature

This guide covers each page of Skill Studio Lite with a screenshot and the steps to use it. All the data is made up: the households, advisors, fixtures and mocked tool responses.

**Contents**

1. [Getting started](#1-getting-started)
2. [Create or edit a skill](#2-create-or-edit-a-skill)
3. [My skills](#3-my-skills)
4. [Review queue](#4-review-queue)
5. [Taxonomy: propose intents and domains](#5-taxonomy-propose-intents-and-domains)
6. [Taxonomy review](#6-taxonomy-review)
7. [Gap backlog](#7-gap-backlog)
8. [Test lab](#8-test-lab)
9. [Router](#9-router)
10. [Registry](#10-registry)
11. [Audit log](#11-audit-log)
12. [A typical end-to-end session](#12-a-typical-end-to-end-session)

---

## 1. Getting started

```bash
cd skill-studio-lite
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

The first run builds `data/studio.db` and loads the registry: 55 capabilities, 67 tools, 54 intents and 153 seed questions. It also loads the 23 library skills, the fixtures, the mocked MCP responses and the scenarios. To start again from a clean state, delete `data/studio.db`.

**Sidebar, on every page**

| Element | What it does |
|---|---|
| **Acting as** | There's no sign-on, so you pick a role here. The role decides what you can do. Dana Ortiz is a business author, Lee Park a business owner, Riley Chen the taxonomy steward and Sam Okoye is Engineering. There are also Compliance roles. Authors can't approve their own work. |
| **Go to** | Switches between the 11 pages described below. |
| **Footer** | Shows the registry version (`REG-2026.12-v1`) and the counts. |

The router runs without any API keys: choose **Stand-in** or **Scripted demo**. Set `ANTHROPIC_API_KEY` or `OPENAI_API_KEY` to try the Claude Haiku or OpenAI mini routers.

---

## 2. Create or edit a skill

This page is where business authors write skills. The input is laid out as tiles and pills, so you don't have to work through long forms.

### 2.1 Name, requests and capabilities

![Create page, top](01-create-top.png)

1. Choose **Start from** and press **Load** to copy a library skill into the form (here, `cio-perspective-brief`). Or keep *new skill*. **Clear form** empties the form.
2. Fill in **Name** and **Owner**.
3. **Domains** and **Actions** are pills you click. Once at least one is picked, **Intents** appear as pills, each with an example question underneath, so you can tell close intents apart.
4. **Capabilities** are pills too. Each shows its status: green ACTIVE or yellow DRAFT.
5. The progress line at the top updates as you go: `✓ Name · ✓ Requests · ✓ Capabilities · 8/8 sections written`.

### 2.2 The eight sections

![Section tiles](02-create-sections.png)

Each section is a bordered tile with ✓ once it is filled in, a one-line hint, and a greyed example inside the empty box. The eight sections are:

| Tile | What to write |
|---|---|
| Purpose | One sentence on what the skill answers |
| Steps | The order of the work, in plain words |
| Inputs | What has to be known first (household, program and so on) |
| Output | The parts of the answer, one per line |
| If missing or unclear | `If X, do Y → NEEDS_REVIEW / CLARIFY` |
| Never | Things the skill must never do (submit, contact the client, guess eligibility) |
| Evidence | What has to be cited |
| Tone / audience | Who reads the answer |

### 2.3 Where each part of the answer comes from

![Source picker](03-create-sources.png)

The table lists every output line. Use **Comes from** to pick the capability output that supplies it, or keep **Match by name**, or pick **No data source** for wording-only lines. Your choice is written back into the Output tile as `Summary (from comparison)`. The Test lab then checks that each section really uses that source (check C21 and the *sourced* coverage dimension).

### 2.4 What the Studio generated

Section 4 updates as you edit any tile. It has six tabs.

**Plain English.** This is the skill read back to you: what it answers, the steps with their capabilities and tools, the rules for missing data, the never-list and what the advisor gets. Check this first.

![Plain English](04-generated-plain.png)

**Checks.** These are the governance checks. A red BLOCK stops submission. Yellow warnings (for example C03: the skill uses DRAFT capabilities) go to reviewers.

![Checks](05-generated-checks.png)

**Tests.** These are tests created from your text, such as routing positives and negatives, never-rules and exception lines. The routing table shows which skill each sample question reaches.

![Tests](06-generated-tests.png)

**Plan.** This is the compiled execution graph. Capabilities are green (ACTIVE) or yellow (DRAFT), and each has its tool boxes. Missing dependencies are added automatically, with a note.

![Plan](07-generated-plan.png)

**Typed spec (for engineers).** This is the JSON spec the agent runtime loads. It holds the intents, capabilities, slots, conditions, never-rules, outputs and `section_sources`.

![Typed spec](08-generated-spec.png)

**SKILL.md.** The same skill written as a SKILL.md file, ready to export.

![SKILL.md](09-generated-skillmd.png)

Then press **💾 Save draft**, or **📨 Submit for review**, which is disabled while any check blocks. Each save creates a new version and adds an audit entry.

---

## 3. My skills

![My skills list](10-my-skills.png)

1. The table lists every skill you can see, with its version, status (DRAFT / IN_REVIEW / APPROVED), creator and date.
2. Pick a skill in **Open** and a **Version**.

![Skill detail](11-my-skills-detail.png)

3. The detail view shows the status line (source hash and spec hash), **What changed from the previous version**, and **Approvals needed** (business owner ⏳, Compliance ⏳, Engineering ⏳). Below that are the same generated tabs as on the create page.
4. **✏️ Edit (new draft version)** opens the skill on the create page. **📨 Submit for review** sends a draft to the review queue.

---

## 4. Review queue

![Review queue](12-review-queue.png)

The queue shows each skill waiting for the role you are acting as. Here, Lee Park (business owner) sees `brokerage-transition-assessment v1 · by dana · waiting for Business owner, Compliance, Engineering`.

1. Expand the item. You get the reviewer's view: Plain English, Checks, Tests, Plan, Typed spec and SKILL.md, plus a note on dependencies that were added automatically.
2. Write a **Comment**, then press **✅ Approve as …** or **↩️ Reject as …** for your role.
3. Once every required role has approved, the skill becomes APPROVED. Authors can't approve their own skills.

---

## 5. Taxonomy: propose intents and domains

Anyone can propose. The taxonomy steward approves (with Compliance for verdicts and actions, and Engineering for domains). Only Engineering links an intent to a capability.

### 5.1 Propose intent

![Propose intent, start](13-taxonomy-propose.png)

1. **Pick the action** by ticking plain questions, such as *Is it explaining why something is the way it is?* The page then suggests an action (here **explain**).
2. **Describe the intent.**

![Propose intent, filled](13b-taxonomy-filled.png)

   - Label and objective, both in snake_case.
   - Domain and owner.
   - At least five ways an advisor would ask it.
   - At least two similar questions that should *not* land here, written as `question | intent`.
   - Why it's needed.
   - A suggested capability (Engineering makes the final link).
3. **Checks** run as you type:
   - The overlap table shows the closest existing intent, with its similarity and routing share. Use **Add my phrasings to … instead** when yours is really a rewording of that intent.
   - I04 blocks a proposal with no active domain or objective.
   - I07 warns about overlap.
   - I11 warns when the suggested capability doesn't match the action.
4. Press **📨 Submit intent proposal**. It stays disabled while any check blocks.

### 5.2 Propose domain

![Propose domain](14-taxonomy-domain.png)

You give a name, a meaning, an owner pack and the pack owner. Checks D01–D05 catch duplicates, domains too broad or too narrow, and domains with no owner.

### 5.3 Retire intent

![Retire intent](15-taxonomy-retire.png)

You choose the intent to retire and an alias that should take its questions. R03 blocks retiring an intent that approved skills still use.

### 5.4 My proposals

![My proposals](16-taxonomy-mine.png)

This tab lists your proposals with their status and pending approvals. You can **Withdraw** a proposal while it is still PROPOSED.

---

## 6. Taxonomy review

![Taxonomy review](17-taxonomy-review.png)

Act as **Riley Chen (Taxonomy steward)**.

1. Each proposal shows the full definition ("Asks like", "Not this"), the checks run again now, and the approvals needed.
2. Write a comment, then press **✅ Approve as Taxonomy steward** or **↩️ Reject as Taxonomy steward**.
3. **Engineering: link intents to capabilities** (act as Sam Okoye) picks an **Intent waiting for a link** and a **Capability**, then presses **🔗 Link**. Only then can routing reach the intent. **Unlink** reverses it.

---

## 7. Gap backlog

![Gap backlog](18-gap-backlog.png)

This page shows what advisors asked for that the firm can't answer yet.

| Item | What it shows |
|---|---|
| **Metrics** | Unknown requests, registered gaps, and intents waiting for a capability |
| **Gaps by capability** | Each gap capability, how often it was asked for, and sample questions. The router logs this demand when it answers "not available yet" |
| **Intents waiting** | Approved intents with no capability yet (here `holding_screen`, `wealth_planning`) |
| **CSV import** | Upload a CSV with columns `query[,count]` (advisor questions) and press **Import** to grow the backlog |

Engineering uses this page to decide which capability to build next.

---

## 8. Test lab

The Test lab lets you test skills before the data pipeline is ready. Scenarios run the skill's compiled plan against a snapshot through a gated tool layer, and every step is graded. Fixture snapshots are made-up data in the gold contract's shape. Pipeline snapshots come from the pipeline (here, a simulation of it). The same scenarios and graders run on both.

### 8.1 Readiness and running scenarios

![Run scenarios](19-testlab-run.png)

1. Pick a **Skill**.
2. The readiness row shows four levels:
   - **Spec tested:** no blocking checks.
   - **Fixture tested:** 18/18 pass, but coverage is still short on one dimension.
   - **Snapshot tested:** 7/7 pipeline scenarios pass, plus the contract tests.
   - **Shadow:** needs live traffic.

   The blue banner states the current level honestly.
3. On **Run scenarios**, choose the snapshots to **Run on** and press **▶ Run scenarios**. You get the pass count (25/25), the held-out pass count (2/2) and a results table with one row per scenario and its graders.

### 8.2 Inspect one scenario

![Inspect](20-testlab-inspect.png)

Pick a scenario in **Inspect a scenario** to see:

- the composed answer;
- the evidence list, where every number is traced to a fact id;
- the grades, each with its reason;
- the conditions raised (for example `missing_cost_basis`);
- the tool calls in order.

### 8.3 Data used from each MCP call (v1.7 / v1.8)

![MCP tiles](21-testlab-mcp-tiles.png)
![MCP tiles, continued](22-testlab-mcp-tiles-2.png)

This is the main view for checking which data was used.

- **Summary line:** `40 fields read · 15 used · 8 shown · 0 numbers without a source`.
- **One tile per tool,** headed `server · tool` with `N calls · N rows`, and ⛔ if a call was refused.
- **Field lines,** such as `cash_excess_uncommitted` **$240,000**. ⚠ marks a field the capability's data contract doesn't list.
- **Received:** what the call was given. For example the household id, the program, the criteria (`criterion` / `can't screen on`), or what it searched for. "Same in N calls" folds repeated calls together.
- **Returned:** what the call produced. For example:
  - `check_eligibility` returns the status and the three costs;
  - `fee_estimate` returns cost today, estimated program cost and one-time cost;
  - `compare_options` returns the `difference per year` (**$4,400**);
  - `evaluate_predicate` returns the `rule version` and `rule result` (**conditional**);
  - `compute_metrics` returns its findings;
  - `search_documents` returns the document found;
  - `screen_book` returns the households screened;
  - a call that found nothing shows "nothing found".
- **Tail line:** `N more used · N read, unused`.

Every call now shows what it received, what it returned, or "No data in or out". No call is described only as "worked on data from an earlier call".

### 8.4 Technical detail

![Technical expander](23-testlab-technical.png)

Open **Every call and field (technical)** to see two tables:

- each call, with its sequence, step, tool, server, whether it was allowed, its arguments and the rows read;
- each data point, with its table, field, value, fact id, usage (quoted / named / used / read) and whether it is in the contract.

### 8.5 Coverage

![Coverage](24-testlab-coverage.png)

This tab shows whether the scenarios cover enough of the skill. Each dimension (intent positives and negatives, verdict paths, data conditions, exception lines, never-rules, clarifications, critical errors, sourced sections) gets ✅ or ❌. Here one line is ❌: *Conditions handled by an exception line*. The tab then suggests the missing lines, and **Add these lines as a new draft version** saves them as a new version.

### 8.6 Fault injection

![Fault injection](25-testlab-faults.png)

Press **🧪 Inject faults** to plant ten known defects in the runtime or composer. Examples: making up a number, dropping the needs-review statement, calling a forbidden tool, ignoring entitlement or stale data, and flipping a verdict. A fault is **caught** when a scenario that passed before now fails. A score of 10/10 means the suite is strong enough. Tick **Only plain intent examples** to see how many faults a thin, happy-path suite lets through.

### 8.7 Scenarios and labels

![Scenarios](26-testlab-scenarios.png)

The table lists every scenario with its question, snapshot, advisor, label status, holdout flag, tags (for example `intent:…`, `critical:CE5`) and the reason for the label. Use **Add and label a scenario** to add one: give the advisor question, what it must say and must not say, the snapshot, the advisor id (for entitlement), tools it must never call, the expected route, tags, holdout, and **Why this is the right outcome** (required). Then press **➕ Save labelled scenario**.

### 8.8 Snapshots and contracts

![Snapshots](27-testlab-snapshots.png)

The top table lists each snapshot (fixture, stale fixture, mocked MCP, pipeline, broken pipeline) and whether it meets **this skill's** data contract. The broken pipeline snapshot fails because it lacks `cost_basis` and has lots without a fact. The table below, **What this skill needs from the pipeline**, lists each capability → table → columns. The pipeline team turns it into contract tests.

### 8.9 Acceptance

![Acceptance](28-testlab-acceptance.png)

This tab sets the bar for "ready":

- critical errors CE1–CE5, each needing a passing scenario tagged `critical:<id>`;
- the minimum pass rate;
- the number of pipeline-snapshot scenarios needed;
- the minimum count for each coverage dimension.

### 8.10 All skills

![All skills](29-testlab-all-skills.png)

**▶ Run every skill** runs all 23 library skills in one go. It shows the totals (456/481 passing, 11 skills with unsourced sections) and a row per skill with:

- scenarios, passing and holdout counts;
- routing misses and other failures;
- what it **runs on**: hand-written handlers, mocked MCP responses, or a mix;
- its unsourced sections and whether its coverage is OK.

Skills on mocked responses prove the routing, plan, allowlist, sourcing and traced numbers, but not the business logic.

---

## 9. Router

The agent shortlists intents from the catalog, a small model picks one (or asks to clarify, or says out of scope), and the agent checks the pick before anything runs. The model never sees client data, ids, scores or tools.

### 9.1 Settings

![Router settings](30-router-settings.png)

| Setting | Options |
|---|---|
| Router | Stand-in (no model) · Claude Haiku · OpenAI mini · Scripted demo |
| Model | Override the model id |
| Reuse cached model answers | Avoids paying twice for the same request |
| Confidence needed to route | Default 0.70 |
| Shortlist margin between skills | Default 0.15 |

### 9.2 Try a request: routed

![Routed](31-router-routed.png)

1. Pick the **Client open on screen**, an **Example** or your own text, and the **Advisor**.
2. Press **Route**. The green line shows **skill**, **intent** and **capability**, followed by the resolved slots and the plan.
3. The metrics row shows the router, latency, tokens, cost and whether it fell back.
4. **Agent checks** lists each check with its detail:
   - the model's answer is usable;
   - the pick is on the shortlist;
   - confidence ≥ 0.70;
   - the margin rule;
   - entitlement (A01 → H-WHI);
   - required slots;
   - the skill version;
   - the policy pre-check.

### 9.3 What the model saw

![Model view](32-router-model-view.png)

There are two expanders:

- **What the agent saw** has the shortlist and each option's full record.
- **What the model saw** has the exact system message and the user JSON (request, context and the shuffled `opt_N` options with `does`, `use_when`, `examples`, `not_for` and `slots`).

### 9.4 Clarify

![Clarify](33-router-clarify.png)

When two options fit about equally ("Should I do something about the cash here?"), the router asks **Which do you mean?** and offers buttons: *Options to put this household's cash to work* or *Assess whether this household should move to the advisory program*.

### 9.5 Gap: not available yet

![Gap](34-router-gap.png)

A request the firm can't handle yet (a property sale with a DST) gets an honest "Not available yet" answer and a **Find the right specialist contact** button. The demand is logged to the gap backlog (`capability_gap:planning.wealth_strategies`).

### 9.6 Traces

![Traces](35-router-traces.png)

Each routed request is stored with its id, time, advisor, question, provider, model, outcome and intent. Open a trace to see its full JSON.

### 9.7 Evaluate on the question bank

![Evaluate](36-router-evaluate.png)

Pick a question set (Round 2 has 44 questions never used for tuning) and press **Run evaluation**. The results show:

- **right skill** (28/44 with the stand-in);
- **safe** (90.9%), meaning the right skill or a useful clarify;
- **wrong** (0);
- cost and p50 latency;
- a row per question.

Switch to Claude Haiku or OpenAI mini and run again to compare.

---

## 10. Registry

The registry is the shared vocabulary, harmonized from the architecture deck, the intent-to-skill proposal, the seed catalog and the Atlas simulation. Every row shows its source. Engineering owns it, and authors pick from it.

| Tab | Screenshot | What it holds |
|---|---|---|
| Actions | ![](37-registry-actions.png) | retrieve, explain, compute, evaluate, compare, prepare, compose, monitor, act, discover, each with its meaning and synonyms |
| Domains | ![](38-registry-domains.png) | cio_research, portfolio, tax_management, liquidity, brokerage_transition, …, each with status, meaning, owner pack and pack owner |
| Intents | ![](39-registry-intents.png) | intent → action, domain, objective, linked capability, suggested capability, alias |
| Capabilities | ![](40-registry-capabilities.png) | 55 capabilities, each with status (ACTIVE/DRAFT), action, domain, objective and effect |
| MCP tools | ![](41-registry-tools.png) | 67 tools: server, effect (read / compute / draft / effect), autonomy level, description |
| Seed questions | ![](42-registry-seed.png) | 152 seed questions with pack, archetype, effect and capability. The leave-out-one matcher score is 142/152 |

### 10.1 Workbook coverage

![Workbook coverage](43-registry-workbook.png)

Press **Run the coverage check**. It reports on each of the 153 advisor questions in the business workbook:

- 152/153 covered;
- 1 registered gap;
- 113 on DRAFT capabilities;
- reworded questions reaching the right skill: 142/153;
- never-seen wording reaching the right skill: 32/44.

Each question has a row with its skill, intent, capability and tools. Toggle **Only show problems and routing misses** to filter.

### 10.2 Try the matcher

![Matcher](44-registry-matcher.png)

Type an advisor request to see which capability the deterministic matcher picks, with its scores. For example, "Which of my clients hold more than $200K in idle cash?" → `monitoring.book_screen` (17.69).

---

## 11. Audit log

![Audit log](45-audit-log.png)

Every save, submission, approval, proposal and link is written here with its time, actor, action, skill, version and detail. Nothing is deleted.

---

## 12. A typical end-to-end session

1. **Dana (author):** Create a skill → pick domains, actions, intents and capabilities → fill the 8 tiles → set the sources → check Plain English and Checks → **Save draft**.
2. **Dana:** Test lab → run the scenarios → inspect a failing one → read the MCP tiles to see which data was missing or unsourced → Coverage → **Add these lines as a new draft version** → **Inject faults** until all ten are caught.
3. **Dana:** My skills → **Submit for review**.
4. **Lee (business owner), Compliance and Engineering:** Review queue → read Plain English and Tests → approve.
5. **Anyone:** when an advisor need has no intent, use Taxonomy → Propose intent. **Riley** approves it, and **Sam** links it to a capability. If there's no capability yet, the need shows up in the Gap backlog.
6. **Engineering:** Router → Evaluate on the question bank with each model, then check Registry → Workbook coverage after each registry change.
