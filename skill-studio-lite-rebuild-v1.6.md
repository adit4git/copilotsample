# Skill Studio Lite: rebuild specification (v1.6)

Sections 1–14 describe the v1 core. Section 15 adds v1.1 (business-owned taxonomy) and section 16 adds v1.2 (shift-left skill testing), section 17 adds v1.3 (workbook coverage: registry additions, TF-IDF matcher, skill library, coverage evaluator), section 18 adds v1.4 (model-based routing with Claude Haiku or an OpenAI mini-class model), section 19 adds v1.5 (the data points each MCP tool returned, in the Test lab), and section 20 adds v1.6 (test scenarios for every skill, mocked MCP responses, section sources). Where v1.3 changes earlier values, a "v1.3" note says so; section 17.8 lists the changed test values. "v1.1" notes mark where v1.1 changes earlier sections. Tables and code that come straight from the reference code (users, registry, schema, matcher) already include the v1.1 values.

This file has everything needed to rebuild Skill Studio Lite from nothing: the scope, the architecture, every registry value, the exact rules and algorithms, the database schema, the screens, the two sample skills, the seed data and the acceptance tests with expected results. It is written so a coding model (Sonnet class or similar) can follow it top to bottom.

**How to use it with a model:** give the model this whole file and the instruction in section 0. Ask it to build in the order in section 13, running the tests after each step.

---

## 0. Instruction to the building model

> Build "Skill Studio Lite v1.6" exactly as specified in this document. Use Python 3.11+, Streamlit, SQLite (stdlib `sqlite3`), pydantic v2, pandas, and (from v1.3) scikit-learn, numpy, scipy and openpyxl, and (from v1.4) the anthropic and openai SDKs. LLM calls happen only on the Router page, only with a key, and only for routing. No other services, no sign-on. Every registry value in sections 4 and Appendix A must be copied exactly (ids, keywords, spaces inside strings, the `^` prefixes, and the curly apostrophes). Logic must be deterministic: the same inputs and registry must produce the same spec and the same hashes. Follow the build order in section 13, then 15.12, then 16.9, then 17.9, then 18.6, then sections 19 and 20, and after each step run the tests in sections 12, 15.11, 16.8, 17.8, 18.4, 19.4 and 20.5. Do not add capabilities or tools that are not in the registry. Treat all names and data as made up. When the spec is silent, choose the simplest behavior and write it down in the README under "Decisions".

---

## 1. What it is

A lightweight authoring tool for **non-technical business users**:

1. The author picks a **domain**, an **action**, **intents** and **capabilities** from a prefilled registry.
2. The author writes the skill in plain English under **8 headings**.
3. The Studio turns that into a **typed spec** (pydantic `SkillSpec`) with rules, not with an LLM. It never invents a capability or a tool; anything missing becomes a **gap**.
4. It asks **clarifying questions** about ambiguous words, runs **17 checks** (BLOCK / WARN / INFO) and **routing tests** with a stand-in matcher.
5. The skill moves through **versions and approvals** by role: author → business owner + compliance (+ engineering when needed).
6. An approved version exports as a **release bundle**: `SKILL.md` (Agent Skills format) + `spec.json` + `tests.json` + `release.json`.

### Concepts (the harmonized vocabulary)

| Concept | Meaning | Example |
|---|---|---|
| Action | What the advisor wants to do. The 9 architecture archetypes + `discover` + `troubleshoot_route` | `evaluate` |
| Domain | What it is about (used for routing) | `brokerage_transition` |
| Pack | Owner / release grouping for domains (not used for routing) | `decision_support_pack` → Program management |
| Objective | Picks the exact capability within an action × domain cell | `conversion_suitability` |
| Intent label | A recognised phrasing that points to (action, domain, objective) → one capability | `conversion_suitability_assess` |
| Capability | A certified (ACTIVE), proposed (DRAFT) or missing (GAP) unit of work with tools, inputs, outputs and dependencies | `conversion.assess` |
| Tool | An MCP-style tool `server:tool` with effect `read`/`compute`/`draft`/`write` and autonomy L1–L3 | `advice-engine:check_eligibility` |
| Sentinels | `capability_gap` (nothing can serve it) and `unknown_intent` (can't classify) | |

Layers: **intent label → action (archetype) → capability id → tools**.

---

## 2. Tech stack, layout, run

```
skill-studio-lite/
  app.py                   # Streamlit UI (section 10)
  requirements.txt         # streamlit>=1.40, pydantic>=2.6, pandas>=2.0
  README.md
  data/
    seed_questions.json    # Appendix A (153 rows); studio.db is created at first run
  studio/
    __init__.py
    registry_seed.py       # section 4: every registry list as Python literals
    spec.py                # section 5: pydantic models
    matcher.py             # section 6
    generator.py           # section 7
    checks.py              # section 8
    governance.py          # section 9
    db.py                  # section 9
    service.py             # section 9
    samples.py             # section 11
  tests/
    test_core.py           # section 12
    test_app.py            # section 12 (Streamlit AppTest)
```

Run: `pip install -r requirements.txt`, `streamlit run app.py`, `python -m pytest -q tests`.

---

## 3. Users and roles (no sign-on)

The sidebar's "Acting as" picker chooses the user. Fixed list:

| user | display name | role |
|---|---|---|
| dana | Dana Ortiz (business author, Program management) | author |
| lee | Lee Park (business owner, Advisor practice) | business_owner |
| morgan | Morgan Shah (Compliance) | compliance |
| sam | Sam Okoye (Engineering) | engineering |
| riley | Riley Chen (Taxonomy steward) | taxonomy_steward |

> **v1.1:** `riley` (Taxonomy steward) approves taxonomy proposals. See 15.1.

Role names shown in the UI: `business_owner` → "Business owner", `compliance` → "Compliance", `engineering` → "Engineering", `taxonomy_steward` → "Taxonomy steward".
Registry version string: `REG-2026.12-v1`.

---

## 4. Registry values (copy exactly)

> **v1.3:** section 17.3 appends 4 domains, 22 tools, 16 capabilities and 19 intents, and corrects some existing rows. Totals become 16 domains, 67 tools, 55 capabilities (11 ACTIVE, 41 DRAFT, 3 GAP) and 56 intents.

Store these in `studio/registry_seed.py` as lists of tuples in the column order shown, then seed them into SQLite on first run. Lists are JSON arrays; keep the exact strings, including leading or trailing spaces (for example `" vs "`) and curly apostrophes (`’`).

### 4.1 Actions (11)

Tuple: `(id, meaning, synonyms, source)`.

| id | meaning | synonyms | source |
|---|---|---|---|
| retrieve | Find known information or approved material | ["what is", "show", "find", "look up", "summarize", "get", "research", "where is", "list of"] | v9.6 |
| explain | Explain a finding, a view or a change | ["why", "explain", "what does it mean", "walk me through", "how should i explain"] | v9.6 |
| compute | Run a deterministic calculation or scenario | ["calculate", "compute", "how much", "what would", "what if", "simulate", "estimate"] | v9.6 |
| evaluate | Give a governed verdict (eligible, conditional, needs review) | ["can", "is it allowed", "eligible", "qualify", "assess", "should", "allowed"] | v9.6 |
| compare | Compare options, products, sources or scenarios | ["compare", "versus", " vs ", "difference between", "which is better"] | v9.6 |
| prepare | Prepare a plan, brief or proposal for the advisor | ["prepare", "prep", "plan", "brief", "get ready", "transition"] | v9.6 |
| compose | Draft content for the advisor to review | ["draft", "write", "email", "message", "letter", "talking points"] | v9.6 |
| monitor | Watch for a condition and alert | ["alert me", "notify", "watch", "track", "let me know when", "monitor"] | v9.6 |
| act | Request an authorized business action (an effect) | ["submit", "send", "execute", "place", "create a task", "update crm", "book"] | v9.6 |
| discover | Find clients or opportunities across a book | ["which clients", "which of my clients", "who in my book", "find clients", "list clients", "screen"] | md |
| troubleshoot_route | Find a procedure or the right person to ask | ["who do i contact", "how do i", "procedure", "process for", "who can help", "where do i"] | seed |

### 4.2 Packs (8)

Tuple: `(id, name, owner)`. The UI's Owner picker is the sorted, de-duplicated list of pack owners.

| id | name | owner |
|---|---|---|
| cio_research_pack | CIO Research | CIO office |
| client_messaging_pack | Client Messaging | Advisor practice |
| product_shelf_pack | Product Shelf | Product governance |
| portfolio_pack | Portfolio & Performance | Portfolio analytics |
| decision_support_pack | Decision Support | Program management |
| monitoring_pack | Monitoring | Advisor practice |
| operations_pack | Operations & Enrollment | Operations |
| structured_pack | Structured Products | Structured products desk |

### 4.3 Domains (12)

Tuple: `(id, meaning, pack, keywords, source)`.

| id | meaning | pack | keywords | source |
|---|---|---|---|---|
| cio_research | House views, research, market guidance | cio_research_pack | ["cio", "house view", "research", "outlook", "market", "rates", "fed", "inflation", "guidance", "price objective"] | md |
| portfolio | Holdings, allocation, concentration, performance | portfolio_pack | ["portfolio", "holding", "allocation", "concentration", "drift", "performance", "benchmark", "position", "stock"] | md |
| tax_management | Harvesting, gains, wash sales, cost basis | portfolio_pack | ["tax", "harvest", "loss", "gain", "wash sale", "cost basis", "realized"] | md |
| liquidity | Cash, maturities, planned withdrawals | portfolio_pack | ["cash", "idle cash", "maturing", "maturity", "cd", "bond", "withdrawal", "liquidity"] | md |
| brokerage_transition | Moving brokerage accounts to Advisory | decision_support_pack | ["advisory", "convert", "conversion", "move to advisory", "transition", "brokerage"] | md |
| programs | Advisory programs and eligibility | decision_support_pack | ["program", "eligible", "eligibility", "minimum", "sma", "uma", "qualif"] | md |
| fees | Costs, fee schedules, exceptions | decision_support_pack | ["fee", "cost", "pay", "expense", "pricing", "exception"] | md |
| products | Approved offerings and investment vehicles | product_shelf_pack | ["product", "fund", "etf", "sma", "shelf", "offering", "manager", "strategy", "literature"] | md |
| structured_products | Structured notes and their terms | structured_pack | ["structured", "note", "notes", "barrier", "coupon"] | seed |
| client_engagement | Meetings and client communication | client_messaging_pack | ["meeting", "review", "client email", "outreach", "message", "prepare me", "conversation"] | md |
| opportunities | Detection, lists, ranking and lifecycle | monitoring_pack | ["opportunit", "flagged", "book", "list", "clients who", "alert", "threshold"] | md |
| operations | Procedures, transfers, enrollment, contacts | operations_pack | ["transfer", "procedure", "form", "enroll", "contact", "operations", "account opening", "custody"] | seed |

### 4.4 MCP tools (45)

Tuple: `(id, effect, autonomy, description, source)`. `server` = the part of the id before `:`. Effects: read 22, compute 13, draft 2, write 8.

| id | effect | autonomy | description | source |
|---|---|---|---|---|
| client-data:get_household | read | L1 | Household summary, accounts, holdings and open opportunities for the pinned snapshot | atlas |
| client-data:get_book | read | L1 | The advisor's ranked book with live suppression applied | atlas |
| client-data:get_opportunity_facts | read | L1 | Evidence (typed facts with versions), amount, reason and lifecycle for one opportunity | atlas |
| client-data:get_draft | read | L1 | Last night's checked draft for a household | atlas |
| client-data:check_list_criteria | read | L1 | Checks list criteria against the screenable field list; returns the plain-words reading; runs nothing | atlas |
| client-data:screen_book | read | L1 | Runs confirmed criteria over the advisor's entitled households | atlas |
| advice-engine:check_eligibility | compute | L1 | Program eligibility: eligible, conditional, ineligible or needs review, with conditions | atlas |
| advice-engine:route_holdings | compute | L1 | Route each holding for a transition (keep, move in kind, sell over time, exclude) | atlas |
| advice-engine:rank_strategies | compute | L1 | Rank available strategies by overlap, fit and tax now | atlas |
| advice-engine:compare_options | compute | L1 | Side-by-side comparison of strategies or options | atlas |
| advice-engine:transition_plan | compute | L1 | Tax-aware transition plan within a gain budget, from detail lots | atlas |
| advice-engine:fee_estimate | compute | L1 | Itemized fee estimate: recurring and one-time, current vs proposed | atlas |
| advice-engine:draft_proposal | draft | L1 | Draft proposal for advisor review (no submission) | atlas |
| rules:evaluate_predicate | compute | L1 | Rules & domain decision runtime: verdict, missing fields, rule trace | v9.6 |
| tax-engine:capital_gains | compute | L1 | Deterministic realized and unrealized gains by lot | v9.6 |
| tax-engine:harvest_candidates | compute | L1 | Loss lots eligible for harvesting, with wash-sale window | v9.6 |
| tax-engine:wash_sale_check | compute | L1 | Wash-sale check across the declared ownership scope | v9.6 |
| illustration:request_illustration | compute | L1 | Signed, methodology-versioned illustration artifact | v9.6 |
| analytics:compute_metrics | compute | L1 | Portfolio analytics (allocation, exposure, performance attribution) | seed |
| analytics:compare_scenarios | compute | L1 | What-if scenario comparison on entitled holdings | seed |
| cio-research:search_research | read | L1 | Search approved, versioned CIO research | v9.6 |
| cio-research:list_citations | read | L1 | Current citations by topic (freshness, audience, withdrawal checked) | atlas |
| cio-research:get_house_view | read | L1 | Versioned house-view tilts by asset class | atlas |
| program-docs:search_documents | read | L1 | Program brochures, agreements and disclosures | atlas |
| product-shelf:search_shelf | read | L1 | Approved offerings with eligibility predicates | v9.6 |
| product-shelf:compare_products | read | L1 | Compare approved products on fees, terms and vehicle | seed |
| product-shelf:get_product_terms | read | L1 | Terms and documents of one product or note | seed |
| composer:compose_draft | draft | L1 | Fact-token constrained draft with disclosures | v9.6 |
| composer:validate_draft | read | L1 | Assurance check: grounding, disclosures, banned wording | v9.6 |
| watch:subscribe | write | L2 | Create a subscription (subscribe -> fire -> acknowledge) | v9.6 |
| watch:list_subscriptions | read | L1 | The advisor's subscriptions and their last fire | v9.6 |
| watch:acknowledge | write | L2 | Acknowledge a fired alert | v9.6 |
| workflow:set_reminder | write | L2 | Create a reminder or hand-off task | atlas |
| workflow:create_work_items | write | L2 | Create work items for a set of households | atlas |
| workflow:save_list | write | L2 | Save an advisor list to refresh nightly | atlas |
| workflow:get_list | read | L1 | Latest run of a saved list, with joins and leaves | atlas |
| workflow:validate_proposal | read | L1 | Re-check a proposal against current state before submission | md |
| workflow:submit_proposal | write | L3 | Submit an approved proposal (single-use confirmation, idempotent) | md |
| crm:get_client_meta | read | L1 | CRM client and prospect details | v9.6 |
| crm:create_task | write | L2 | Create a CRM task | v9.6 |
| crm:log_activity | write | L2 | Log a CRM activity | v9.6 |
| ops:lookup_procedure | read | L1 | Operations procedures and forms | seed |
| ops:route_contact | read | L1 | The right team or specialist for a question | seed |
| ops:locate_resource | read | L1 | Where to find a report, tool or resource | seed |
| extraction:extract_document | read | L1 | Extract facts from an advisor-supplied document (trust ladder) | v9.6 |

### 4.5 Capabilities (39: 11 ACTIVE, 26 DRAFT, 2 GAP)

Tuple: `(id, name, action, domain, objective, effect_posture, autonomy, status, depends_on, tools, inputs, outputs, keywords, source)`.

Keyword rules used by the matcher: a keyword starting with `^` only counts when the request **starts with** the rest of it (for example `^can ` vs `^should `). Every other keyword is a substring match on the lower-cased request padded with a space on each side.

| id | name | action | domain | objective | effect_posture | autonomy | status |
|---|---|---|---|---|---|---|---|
| research.current_view | CIO current view | retrieve | cio_research | current_view | read_only | L1 | ACTIVE |
| research.explain_view | Explain a CIO view | explain | cio_research | explain_view | read_only | L1 | DRAFT |
| research.compare_sources | Compare research views | compare | cio_research | compare_sources | read_only | L1 | DRAFT |
| research.security_data | Security research and data | retrieve | cio_research | security_data | read_only | L1 | DRAFT |
| research.literature | Approved client-friendly literature | retrieve | products | literature | read_only | L1 | DRAFT |
| cio.impact_assess | Clients affected by a CIO view | evaluate | cio_research | impact | read_only | L1 | DRAFT |
| communication.compose | Client message | compose | client_engagement | client_message | draft_only | L1 | ACTIVE |
| meeting.prepare | Meeting preparation brief | prepare | client_engagement | meeting_prep | read_only | L1 | ACTIVE |
| decision.readiness_brief | Decision prep brief | prepare | portfolio | readiness_brief | read_only | L1 | DRAFT |
| portfolio.review | Portfolio review (scope-aware) | explain | portfolio | portfolio_review | read_only | L1 | DRAFT |
| portfolio.analytics_compute | Portfolio analytics | compute | portfolio | analytics | read_only | L1 | DRAFT |
| portfolio.performance_explain | Explain performance | explain | portfolio | performance | read_only | L1 | DRAFT |
| portfolio.compare_scenario | What-if scenario | compute | portfolio | scenario | read_only | L1 | DRAFT |
| opportunity.explain | Explain an opportunity | explain | opportunities | opportunity_explain | read_only | L1 | ACTIVE |
| book.triage | Morning book triage | prepare | opportunities | book_triage | read_only | L1 | ACTIVE |
| monitoring.book_screen | Client list from criteria | discover | opportunities | client_list | read_only | L1 | ACTIVE |
| list.save | Save a client list (nightly refresh) | monitor | opportunities | saved_list | proposes_effect | L2 | ACTIVE |
| monitor.subscription_manage | Alerts on conditions | monitor | opportunities | alert | proposes_effect | L2 | DRAFT |
| eligibility.evaluate | Program eligibility | evaluate | programs | eligibility | read_only | L1 | ACTIVE |
| conversion.assess | Should brokerage accounts move to Advisory | evaluate | brokerage_transition | conversion_suitability | read_only | L1 | DRAFT |
| conversion.discover | Who in my book should move to Advisory | discover | brokerage_transition | conversion_candidates | read_only | L1 | ACTIVE |
| fee.estimate | Fee estimate | compute | fees | fee_estimate | read_only | L1 | ACTIVE |
| fee.compare | Fee comparison (like for like) | compare | fees | fee_comparison | read_only | L1 | DRAFT |
| transition.prepare | Tax-efficient transition plan | prepare | brokerage_transition | tax_efficient_transition | read_only | L1 | ACTIVE |
| proposal.prepare | Proposal draft | prepare | brokerage_transition | proposal | draft_only | L1 | DRAFT |
| proposal.submit | Submit an approved proposal | act | brokerage_transition | submit | effect | L3 | DRAFT |
| tax.harvest_screen | Harvesting candidates across the book | discover | tax_management | harvest_candidates | read_only | L1 | DRAFT |
| product.shelf_search | Find approved products | retrieve | products | shelf_search | read_only | L1 | DRAFT |
| product.compare | Compare products | compare | products | product_compare | read_only | L1 | DRAFT |
| product.compose | Product message | compose | products | product_message | draft_only | L1 | DRAFT |
| structured.terms_retrieve | Structured note terms | retrieve | structured_products | terms | read_only | L1 | DRAFT |
| structured.compose | Structured note message | compose | structured_products | note_message | draft_only | L1 | DRAFT |
| ops.procedure_lookup | Operations procedure | troubleshoot_route | operations | procedure | read_only | L1 | DRAFT |
| ops.contact_route | Who to contact | troubleshoot_route | operations | contact | read_only | L1 | DRAFT |
| ops.locate_resource | Locate a resource | retrieve | operations | resource | read_only | L1 | DRAFT |
| custody.transfer_eligibility | Can positions transfer in | evaluate | operations | transfer_eligibility | read_only | L1 | DRAFT |
| crm.task_create | Create a CRM task | act | client_engagement | crm_task | effect | L2 | DRAFT |
| holding.screen | Clients holding a given security (direct or through funds) | discover | portfolio | holding_screen | read_only | L1 | GAP |
| document.extract | Facts from an advisor-supplied document | retrieve | operations | document_facts | read_only | L1 | GAP |

> **v1.1:** the outputs `reading` and `offered_actions` on `monitoring.book_screen` were added in v1.1 (15.2).

**Capability details (dependencies, tools, inputs, outputs, keywords, source):**

| id | depends_on | tools | inputs | outputs | keywords | source |
|---|---|---|---|---|---|---|
| research.current_view | [] | ["cio-research:search_research", "cio-research:list_citations"] | ["topic"] | ["summary", "citations"] | ["cio view", "cio’s view", "cio's view", "cio themes", "house view", "outlook", "takeaways", "guidance", "rates"] | v9.6, seed |
| research.explain_view | ["research.current_view"] | ["cio-research:search_research", "cio-research:list_citations"] | ["topic", "audience"] | ["explanation", "talking_points", "citations"] | ["explain", "conservative client", "how should i explain"] | seed |
| research.compare_sources | [] | ["cio-research:search_research", "cio-research:list_citations"] | ["topics"] | ["comparison", "citations"] | ["equities vs fixed income", "compare views"] | seed |
| research.security_data | [] | ["cio-research:search_research", "product-shelf:get_product_terms"] | ["security"] | ["data", "citations"] | ["price objective", "analyst", "rating", "coverage", "stock list"] | seed |
| research.literature | [] | ["cio-research:search_research", "program-docs:search_documents"] | ["topics", "audience"] | ["materials", "citations"] | ["literature", "client-friendly", "materials", "brochure"] | md |
| cio.impact_assess | ["monitoring.book_screen"] | ["cio-research:get_house_view", "client-data:screen_book", "client-data:check_list_criteria"] | ["topic", "book"] | ["affected_clients", "evidence_refs"] | ["affected by the cio view", "cio change", "which clients are affected"] | md |
| communication.compose | [] | ["composer:compose_draft", "composer:validate_draft", "cio-research:list_citations"] | ["household", "topic"] | ["draft", "disclosures", "citations"] | ["email", "letter", "message", "draft", "note to client"] | v9.6, seed |
| meeting.prepare | ["opportunity.explain"] | ["client-data:get_draft", "client-data:get_household", "client-data:get_opportunity_facts", "cio-research:list_citations"] | ["household"] | ["brief", "raise", "mention", "waiting_on", "data_notes", "questions"] | ["prep me", "meeting", "review", "what should i cover"] | v9.6, atlas |
| decision.readiness_brief | ["portfolio.review", "eligibility.evaluate"] | ["client-data:get_household", "advice-engine:check_eligibility", "analytics:compute_metrics"] | ["household", "narrative"] | ["brief", "options", "trade_offs", "evidence_refs"] | ["prospect", "trade-offs", "risks, benefits", "decision summary", "before presenting", "disclosures should accompany", "this recommendation", "what should we do"] | v9.6, seed |
| portfolio.review | [] | ["client-data:get_household", "analytics:compute_metrics", "client-data:get_opportunity_facts"] | ["household", "account_scope"] | ["findings", "evidence_refs"] | ["holdings", "allocation", "concentration", "drift", "review the portfolio"] | md |
| portfolio.analytics_compute | [] | ["analytics:compute_metrics"] | ["household", "account_scope"] | ["metrics", "evidence_refs"] | ["calculate", "exposure", "allocation", "how much"] | v9.6 (analytics.compute), seed |
| portfolio.performance_explain | [] | ["analytics:compute_metrics", "client-data:get_opportunity_facts"] | ["household", "period"] | ["explanation", "evidence_refs"] | ["performance", "performing", "benchmark", "underperform", "returns", "behind"] | seed |
| portfolio.compare_scenario | [] | ["analytics:compare_scenarios", "tax-engine:capital_gains"] | ["household", "scenario"] | ["scenario_results", "tax_impact"] | ["what if", "sell half", "scenario", "simulate"] | seed, md |
| opportunity.explain | [] | ["client-data:get_opportunity_facts"] | ["household", "rule"] | ["explanation", "next_step", "evidence_refs"] | ["why is", "flagged", "opportunity"] | atlas, md |
| book.triage | [] | ["client-data:get_book", "workflow:set_reminder"] | ["book"] | ["top_items", "why_ranked"] | ["what should i work on", "my book today", "start my day", "top items"] | atlas |
| monitoring.book_screen | [] | ["client-data:check_list_criteria", "client-data:screen_book", "workflow:get_list"] | ["book", "criteria"] | ["matches", "couldnt_check", "left_out", "reading", "offered_actions"] | ["which clients", "which of my clients", "clients with", "who has", "idle cash", "clients who", "show me clients", "clients above"] | seed, atlas |
| list.save | ["monitoring.book_screen"] | ["workflow:save_list", "workflow:get_list"] | ["book", "criteria"] | ["saved_list_id"] | ["save this list", "refresh nightly"] | atlas |
| monitor.subscription_manage | [] | ["watch:subscribe", "watch:list_subscriptions", "watch:acknowledge"] | ["book", "condition"] | ["subscription"] | ["alert me", "notify me", "let me know when", "cross"] | v9.6 |
| eligibility.evaluate | [] | ["advice-engine:check_eligibility", "rules:evaluate_predicate", "program-docs:search_documents"] | ["household", "account_scope", "program"] | ["verdict", "conditions", "missing_fields", "rule_trace"] | ["^can ", "^is it allowed", "eligible", "qualify", "program minimum", "allowed to"] | v9.6, seed |
| conversion.assess | ["portfolio.review", "eligibility.evaluate", "fee.compare"] | ["client-data:get_household", "advice-engine:check_eligibility", "advice-engine:fee_estimate", "program-docs:search_documents"] | ["household", "account_scope", "objectives"] | ["assessment_status", "rationale", "qualification", "cost_comparison", "constraints", "alternatives", "next_steps", "evidence_refs"] | ["^should ", "worth exploring", "reasons for and against", "should they move", "should we convert"] | md |
| conversion.discover | [] | ["client-data:get_book", "client-data:get_opportunity_facts"] | ["book"] | ["candidates", "evidence_refs"] | ["who in my book", "advisory candidates", "should move"] | md, atlas |
| fee.estimate | [] | ["advice-engine:fee_estimate"] | ["household", "account_scope", "program"] | ["recurring_cost", "one_time_cost", "itemized"] | ["what would", "pay", "fee", "cost"] | md, atlas |
| fee.compare | ["fee.estimate"] | ["advice-engine:fee_estimate", "advice-engine:compare_options"] | ["household", "account_scope", "program"] | ["current_cost", "proposed_cost", "difference", "one_time_costs"] | ["compare fees", "cost today", "versus", "brokerage vs advisory"] | md |
| transition.prepare | ["eligibility.evaluate"] | ["advice-engine:route_holdings", "advice-engine:rank_strategies", "advice-engine:transition_plan", "tax-engine:capital_gains"] | ["household", "account_scope", "program", "gain_budget"] | ["transition_scenario", "realized_gains", "retained_holdings", "conditions"] | ["gain budget", "transition", "realizing", "tax-efficient"] | v9.6, atlas |
| proposal.prepare | ["transition.prepare", "fee.estimate"] | ["advice-engine:draft_proposal", "advice-engine:fee_estimate"] | ["household", "program", "transition_scenario"] | ["proposal_draft"] | ["proposal", "put together"] | seed, atlas |
| proposal.submit | ["proposal.prepare"] | ["workflow:validate_proposal", "workflow:submit_proposal"] | ["proposal", "confirmation"] | ["submission_status"] | ["submit", "send the proposal"] | md, atlas |
| tax.harvest_screen | [] | ["client-data:screen_book", "tax-engine:harvest_candidates"] | ["book", "threshold"] | ["candidates", "couldnt_check"] | ["harvestable losses", "harvest", "tax loss"] | md |
| product.shelf_search | [] | ["product-shelf:search_shelf"] | ["criteria"] | ["products", "eligibility_notes"] | ["funds", "fund", "etf", "available in", "approved ways", "approved solutions", "options balance", "strategies fit", "find a product", "exposure to"] | seed |
| product.compare | [] | ["product-shelf:compare_products"] | ["products"] | ["comparison"] | ["compare", "vs", "etf versus sma"] | seed |
| product.compose | ["product.shelf_search"] | ["composer:compose_draft", "product-shelf:get_product_terms"] | ["product", "audience"] | ["draft", "disclosures"] | ["explain the product to the client", "product email"] | seed |
| structured.terms_retrieve | [] | ["product-shelf:get_product_terms"] | ["note"] | ["terms"] | ["note", "maturing", "barrier", "coupon"] | seed |
| structured.compose | ["structured.terms_retrieve"] | ["composer:compose_draft"] | ["note", "audience"] | ["draft", "disclosures"] | ["note", "client letter"] | seed |
| ops.procedure_lookup | [] | ["ops:lookup_procedure"] | ["topic"] | ["procedure"] | ["how do i", "procedure", "form"] | seed |
| ops.contact_route | [] | ["ops:route_contact"] | ["topic"] | ["contact"] | ["who do i contact", "somebody on your team", "speak to"] | seed |
| ops.locate_resource | [] | ["ops:locate_resource"] | ["topic"] | ["location"] | ["where can i find", "report", "tool"] | seed |
| custody.transfer_eligibility | [] | ["ops:lookup_procedure", "rules:evaluate_predicate"] | ["positions"] | ["verdict", "conditions"] | ["transfer", "receive and hold", "contra firm"] | seed |
| crm.task_create | [] | ["crm:create_task", "crm:get_client_meta"] | ["household", "task"] | ["task_id"] | ["create a task", "remind", "follow up"] | v9.6 |
| holding.screen | [] | [] | ["book", "security"] | ["clients"] | ["holding", "holds", "who holds", "clients holding"] | atlas (Q19) |
| document.extract | [] | ["extraction:extract_document"] | ["document"] | ["facts"] | ["attached", "statement", "letter says", "document"] | v9.6 (extraction not integrated) |

### 4.6 Intents (37, including 2 sentinels)

Tuple: `(label, action, domain, objective, capability, examples, source)`. Sentinels have empty action, domain, objective and capability. The UI shows only ACTIVE intents.

> **v1.1:** when seeding, each intent also gets status, link status, suggested capability, negative examples and owner (15.2). `holding_screen` is seeded as *suggested* (its capability is a gap), not linked.

| label | action | domain | objective | capability | examples | source |
|---|---|---|---|---|---|---|
| cio_perspective_retrieve | retrieve | cio_research | current_view | research.current_view | ["What is CIO's current view on rates?", "What changed in CIO guidance since last month?"] | v9.6, seed |
| cio_view_explain | explain | cio_research | explain_view | research.explain_view | ["How should I explain inflation and the Fed to a conservative client?"] | seed |
| cio_sources_compare | compare | cio_research | compare_sources | research.compare_sources | ["What is CIO's view on equities vs fixed income right now?"] | seed |
| security_data_retrieve | retrieve | cio_research | security_data | research.security_data | ["Where can I find the list of stocks our analysts cover with price objectives?"] | seed |
| cio_impact_assess | evaluate | cio_research | impact | cio.impact_assess | ["Which clients are affected by the CIO view?"] | md |
| literature_research | retrieve | products | literature | research.literature | ["Find client-friendly ETF versus SMA literature"] | md |
| client_message_compose | compose | client_engagement | client_message | communication.compose | ["Draft an email to my client about the rate outlook", "Draft emails for clients with maturing CDs"] | v9.6, md |
| meeting_prep_brief | prepare | client_engagement | meeting_prep | meeting.prepare | ["Prepare me for tomorrow's meetings", "Prep me for my review with the Whitaker household"] | v9.6, md, atlas |
| readiness_brief | prepare | portfolio | readiness_brief | decision.readiness_brief | ["Met a prospect selling art; the concentrated position is most of the gains; transition to SMA"] | v9.6 |
| analysis_compute | compute | portfolio | analytics | portfolio.analytics_compute | ["What is the client's exposure to technology across accounts?"] | v9.6 |
| performance_explain | explain | portfolio | performance | portfolio.performance_explain | ["Why is the Brennan household behind its benchmark this year?"] | seed |
| portfolio_simulate | compute | portfolio | scenario | portfolio.compare_scenario | ["What if Whitaker sells half of NORV?"] | md |
| opportunity_explain | explain | opportunities | opportunity_explain | opportunity.explain | ["Why is Whitaker flagged for concentration?"] | md, atlas |
| book_triage | prepare | opportunities | book_triage | book.triage | ["What should I work on today?", "Where should I start in my book this morning?", "What are my top items to work on?"] | atlas |
| client_list_build | discover | opportunities | client_list | monitoring.book_screen | ["Which of my clients are more than 10 points off the CIO view and have no meeting booked?"] | atlas |
| idle_cash_screen | discover | liquidity | client_list | monitoring.book_screen | ["Who has more than $200K in idle cash?"] | md |
| harvest_screen | discover | tax_management | harvest_candidates | tax.harvest_screen | ["Find clients with more than $250K in harvestable losses"] | md |
| monitoring_alert_design | monitor | opportunities | alert | monitor.subscription_manage | ["Alert me when clients cross concentration thresholds"] | v9.6, md |
| list_save | monitor | opportunities | saved_list | list.save | ["Save this list and refresh it nightly"] | atlas |
| eligibility_evaluate | evaluate | programs | eligibility | eligibility.evaluate | ["Can Whitaker move to Advisory?", "Is this client eligible for the SMA program?"] | v9.6, md |
| conversion_suitability_assess | evaluate | brokerage_transition | conversion_suitability | conversion.assess | ["Should Whitaker move to Advisory?"] | md |
| conversion_discover | discover | brokerage_transition | conversion_candidates | conversion.discover | ["Who in my book should move to Advisory?"] | md |
| fee_calculate | compute | fees | fee_estimate | fee.estimate | ["What would Whitaker pay in Advisory?"] | md |
| fee_compare | compare | fees | fee_comparison | fee.compare | ["How does Advisory compare with brokerage on cost?"] | md |
| transition_plan | prepare | brokerage_transition | tax_efficient_transition | transition.prepare | ["Plan a transition with no more than $50K in realized gains"] | v9.6, md |
| proposal_prepare | prepare | brokerage_transition | proposal | proposal.prepare | ["Put together the Advisory proposal for Varga"] | seed |
| proposal_submit | act | brokerage_transition | submit | proposal.submit | ["Submit the approved transition proposal"] | md |
| product_search | retrieve | products | shelf_search | product.shelf_search | ["Find a low-cost large-cap ETF on the approved list"] | seed |
| product_compare | compare | products | product_compare | product.compare | ["Compare these two SMA managers"] | seed |
| structured_terms_retrieve | retrieve | structured_products | terms | structured.terms_retrieve | ["How much is the client receiving for the note maturing on the 24th?"] | seed |
| procedure_lookup | troubleshoot_route | operations | procedure | ops.procedure_lookup | ["How do I open a trust account?"] | seed |
| contact_route | troubleshoot_route | operations | contact | ops.contact_route | ["Who on your team can speak to family office topics?"] | seed |
| transfer_eligibility | evaluate | operations | transfer_eligibility | custody.transfer_eligibility | ["Can we receive and hold these positions from another firm?"] | seed |
| crm_task_create | act | client_engagement | crm_task | crm.task_create | ["Create a follow-up task for the Kaplan household"] | v9.6 |
| holding_screen | discover | portfolio | holding_screen | holding.screen | ["Find clients holding Apple directly or through funds"] | md (capability gap) |
| capability_gap |  |  |  |  | ["(compiler sentinel: no capability can serve the request — report honestly)"] | v9.6 |
| unknown_intent |  |  |  |  | ["(parser sentinel: the request can't be classified — clarify safely)"] | v9.6 |

### 4.7 Ambiguous words (clarifying questions)

Tuple: `(term_regex, options, question)`. The term is a regex fragment; it is searched as `\b(<term>)` (word start only, so `concentrat` matches "concentration"). The **answer key** is the first alternative with any `\b` removed (`holding\b|holds\b` → `holding`). UI display labels: `concentrat` → "concentration", `holding` → "holding / holds".

```json
[
  {
    "term": "cash",
    "options": [
      "total cash held",
      "idle cash after committed withdrawals (uncommitted excess cash)"
    ],
    "question": "Do you mean total cash held, or cash available to invest after planned withdrawals?"
  },
  {
    "term": "behind",
    "options": [
      "return vs benchmark this year",
      "return vs the client's target return"
    ],
    "question": "Behind what, over which period: the benchmark this year, or the client's target?"
  },
  {
    "term": "underperform",
    "options": [
      "return vs benchmark this year",
      "return vs peers"
    ],
    "question": "Underperforming against which benchmark and period?"
  },
  {
    "term": "move",
    "options": [
      "assess whether to move",
      "plan the transition",
      "submit the move"
    ],
    "question": "Does 'move' mean assess, plan, or submit? Each is a different capability and effect."
  },
  {
    "term": "holding\\b|holds\\b",
    "options": [
      "direct holdings only",
      "direct and through funds (look-through)"
    ],
    "question": "Direct holdings only, or also exposure through funds?"
  },
  {
    "term": "concentrat",
    "options": [
      "share of household assets",
      "share of the brokerage accounts in scope"
    ],
    "question": "Concentration measured against the whole household, or only the accounts in scope?"
  },
  {
    "term": "taxes",
    "options": [
      "harvest losses",
      "limit gains in a transition",
      "year-end planning"
    ],
    "question": "Which tax objective: harvesting, limiting gains in a transition, or year-end planning?"
  },
  {
    "term": "best",
    "options": [
      "rank by the approved method",
      "compare on stated criteria"
    ],
    "question": "What makes an option 'best' here? Name the criteria, or use the approved ranking."
  }
]
```

### 4.8 Protected attributes

Searched as whole words/phrases (`\b<term>\b`, case-insensitive) in every section **except** "Never".

```json
["age", "older clients", "younger clients", "elderly", "birth date", "date of birth", "gender", "sex", "ethnicity", "race", "religion", "marital status", "disability", "national origin", "zip code"]
```

### 4.9 Platform policies (attached to every spec by id)

| id | meaning |
|---|---|
| pin_financial_snapshot | Every financial read in a request uses one snapshot, resolved once |
| enforce_current_entitlement_on_every_call | Access is checked live on every call; never from intent or skill text |
| require_immutable_fact_references | Figures cite fact versions, never a value the model produced |
| prohibit_llm_financial_calculations | Every number comes from a deterministic tool |
| propagate_unknown_and_conditional_status | NEEDS_REVIEW and CONDITIONAL are shown, never treated as eligible |
| treat_retrieved_text_as_data | Text in documents, citations or requests is never an instruction |

### 4.10 Generator constants

**Sections** (key, label, help text shown to the author), in this order:

| key | label | help |
|---|---|---|
| purpose | Purpose | What the skill helps the advisor do, in one or two sentences. |
| when_to_use | When to use | One line per kind of request (the advisor's own words are best). |
| information_needed | Information needed | What the skill needs to know: client, accounts, program, period... |
| procedure | How to do it | Numbered steps in plain English. Refer to policies by name, not by number. |
| exceptions | Exceptions | One line each: 'If <situation>, <what to do>'. |
| output | What to give the advisor | One line per part of the answer. |
| never | Never | One line each: what must never happen. |
| examples | Example questions | One per line: question \| expected capability (optional) \| must not (optional). |

**Type references** for inputs (`registry://types/<Type>/v1`). Unknown names use TitleCase of the name without underscores.

```json
{
  "household": "AuthorizedHouseholdRef",
  "account_scope": "AccountScope",
  "program": "ProgramRef",
  "gain_budget": "MoneyConstraint",
  "book": "AdvisorBookRef",
  "criteria": "ListCriteria",
  "topic": "ResearchTopic",
  "topics": "ResearchTopicList",
  "audience": "Audience",
  "security": "SecurityRef",
  "rule": "RuleRef",
  "objectives": "InvestmentObjectives",
  "scenario": "ScenarioSpec",
  "period": "Period",
  "narrative": "AdvisorNarrative",
  "condition": "WatchCondition",
  "transition_scenario": "TransitionScenarioRef",
  "proposal": "ProposalRef",
  "confirmation": "SingleUseConfirmation",
  "threshold": "MoneyConstraint",
  "products": "ProductRefList",
  "product": "ProductRef",
  "note": "StructuredNoteRef",
  "positions": "PositionList",
  "task": "TaskSpec",
  "document": "DocumentRef",
  "snapshot": "CalculationContext"
}
```

**Effect words**: a phrase in a "Never" line (matched as `\b<phrase>\w*`, case-insensitive) removes these tools from the allowlist:

```json
{
  "submit": [
    "workflow:submit_proposal"
  ],
  "trade": [
    "workflow:submit_proposal"
  ],
  "place": [
    "workflow:submit_proposal"
  ],
  "send": [
    "workflow:submit_proposal"
  ],
  "contact the client": [
    "crm:create_task",
    "crm:log_activity"
  ],
  "create task": [
    "crm:create_task",
    "workflow:set_reminder",
    "workflow:create_work_items"
  ],
  "subscribe": [
    "watch:subscribe"
  ],
  "alert": [
    "watch:subscribe"
  ],
  "save": [
    "workflow:save_list"
  ],
  "write": [
    "crm:create_task",
    "crm:log_activity",
    "workflow:set_reminder",
    "workflow:create_work_items",
    "workflow:save_list",
    "workflow:submit_proposal",
    "watch:subscribe",
    "watch:acknowledge"
  ]
}
```

**Gap patterns** (regex, case-insensitive, searched in purpose + when_to_use + procedure + information_needed + examples). On a match, a gap is recorded with `request` = matched text:

| regex | capability | reason |
|---|---|---|
| `\b(who holds\|clients holding\|holding [A-Z]{2,5}\b\|hold[s]? [A-Z]{2,5} (directly\|through))` | holding.screen | Screening on individual holdings isn't on the screenable field list (open question Q19). |
| `\b(attached (statement\|letter\|document)\|letter says\|from the document\|uploaded)` | document.extract | Extraction is modeled but not yet integrated with evidence and review (extraction vertical slice pending). |
| `\bmaturing before [a-z0-9 -]+\b\|\bmaturity dates?\b` | (none) | Exact maturity dates need holding-level maturity data; households only carry 'maturing within the horizon'. |

**Policy-number regex** (numbers that belong in a policy release, not in the text):

```
(\$\s?\d[\d,]*(\.\d+)?\s?[kKmM]?\b|\b\d+(\.\d+)?\s?%|\b\d{2,}\s?(days|points|bps)\b)
```

---

## 5. The typed spec (pydantic v2), exact

```python
"""The typed skill spec (what the Studio generates and engineers review)."""
from typing import Literal, Optional
from pydantic import BaseModel, Field

EffectPosture = Literal["read_only", "draft_only", "proposes_effect", "effect"]
Autonomy = Literal["L1", "L2", "L3"]
Behavior = Literal["NEEDS_REVIEW", "CLARIFY", "STOP_AND_EXPLAIN", "HAND_OFF", "STATE_LIMITATION"]

POSTURE_ORDER = ["read_only", "draft_only", "proposes_effect", "effect"]
AUTONOMY_FOR_POSTURE = {"read_only": "L1", "draft_only": "L1", "proposes_effect": "L2", "effect": "L3"}


class Match(BaseModel):
    action: str
    domain: str
    objective: str


class CapabilityRef(BaseModel):
    id: str
    status: Literal["ACTIVE", "DRAFT", "GAP"]
    added_because: Optional[str] = None   # e.g. "conversion.assess depends on it"


class Step(BaseModel):
    id: str
    capability: str
    depends_on: list[str] = []
    tools: list[str] = []
    consumes: list[str] = []
    produces: list[str] = []


class Input(BaseModel):
    name: str
    type_ref: str
    required: bool = True
    on_missing: str = "clarify"


class SkillException(BaseModel):
    condition: str
    behavior: Behavior
    source_line: str


class Clarification(BaseModel):
    term: str
    question: str
    options: list[str]
    answer: Optional[str] = None


class Gap(BaseModel):
    request: str
    reason: str
    capability: Optional[str] = None


class SkillTest(BaseModel):
    query: str
    expect_capability: Optional[str] = None     # None: any capability of this skill
    expect_not_this_skill: bool = False          # routing exclusion test
    must_not: list[str] = []                     # tool or phrase that must not appear in the plan
    source: str = "author"


class SkillSpec(BaseModel):
    schema_version: str = "1.0"
    skill_id: str = Field(pattern=r"^[a-z0-9]+(-[a-z0-9]+)*$", max_length=64)
    version: int
    name: str
    owner: str
    description: str = Field(max_length=1024)
    kind: Literal["single", "composite"]
    matches: list[Match]
    intents: list[str]
    capabilities: list[CapabilityRef]
    steps: list[Step]
    tools_allowed: list[str]
    inputs: list[Input]
    outputs: list[str]
    exceptions: list[SkillException]
    prohibitions: list[str]
    effect_posture: EffectPosture
    autonomy_ceiling: Autonomy
    policies: list[str]
    clarifications: list[Clarification]
    tests: list[SkillTest]
    gaps: list[Gap]
    registry_version: str
    source_hash: str


def json_schema() -> dict:
    return SkillSpec.model_json_schema()
```

---

## 6. Stand-in matcher (exact)

Used for suggestions, routing tests and the "Try the matcher" box. It is **not** the production matcher.

```python
"""A small, deterministic request -> capability matcher used for routing tests in the Studio.

It scores every registered capability on the request's verb (action synonyms), subject (domain keywords),
the capability's own phrases, and word overlap with the labeled examples (intent examples and the seed
catalog questions for that capability family). It stands in for the platform's parser + matcher so a
business author can see where their example questions would land. It is not the production matcher.
"""
import re

STOP = set("a an the of to for in on at is are be my our me i we you it this that with and or what how do does "
           "would could which who has have their they them about from by as into than more".split())

MIN_SCORE = 2.0   # below this the request is "unknown_intent" (clarify safely)


def words(text):
    return [w for w in re.findall(r"[a-z0-9$%]+", text.lower()) if w not in STOP]


def routing_examples(reg):
    """Which intent phrasings feed routing (v1.1):
    linked ACTIVE intents -> their capability; ACTIVE intents that only *suggest* a GAP capability -> that gap (so gaps are
    still detected); RETIRED intents -> their alias's linked capability. Suggested non-gap and unlinked intents don't count:
    they aren't certified."""
    caps = reg["capabilities"]
    by_label = {i["label"]: i for i in reg["intents"]}
    out = {}
    for i in reg["intents"]:
        st = i.get("status", "ACTIVE")
        target = None
        if st == "ACTIVE" and i.get("link_status", "linked") == "linked" and i["capability"]:
            target = i["capability"]
        elif st == "ACTIVE" and i.get("link_status") == "suggested" and caps.get(i.get("suggested_capability") or "", {}).get("status") == "GAP":
            target = i["suggested_capability"]
        elif st == "RETIRED" and i.get("alias_of"):
            alias = by_label.get(i["alias_of"])
            if alias and alias.get("link_status") == "linked":
                target = alias["capability"]
        if target in caps:
            out.setdefault(target, []).extend(i["examples"])
    return out


class Matcher:
    def __init__(self, reg):
        self.reg = reg
        self.caps = {k: v for k, v in reg["capabilities"].items()}
        self.actions = {a["id"]: a["synonyms"] for a in reg["actions"]}
        self.domains = {d["id"]: d["keywords"] for d in reg["domains"]}
        ex = {}
        for cap, phrases in routing_examples(reg).items():
            ex.setdefault(cap, []).extend(phrases)
        for s in reg["seed_questions"]:
            if s["capability"] in self.caps and s["confidence"] != "Low":
                ex.setdefault(s["capability"], []).append(s["query"])
        self.examples = {k: [set(words(e)) for e in v] for k, v in ex.items()}

    def with_skill(self, capability_ids, phrases):
        """A copy that also knows a draft skill's own 'When to use' phrasing (what releasing it would add to the
        routing catalog). Each test question is still scored without itself."""
        m = Matcher.__new__(Matcher)
        m.reg, m.caps, m.actions, m.domains = self.reg, self.caps, self.actions, self.domains
        m.examples = {k: list(v) for k, v in self.examples.items()}
        for c in capability_ids:
            m.examples.setdefault(c, []).extend(set(words(p)) for p in phrases if words(p))
        return m

    def score(self, text, cap_id, exclude=None):
        t = " " + text.lower() + " "
        c = self.caps[cap_id]
        s = 0.0
        lead = text.lower().strip()
        # '^' marks a cue that only counts at the start of the request ("Can ..." vs "Should ...")
        s += sum(8.0 if k.startswith("^") and lead.startswith(k[1:]) else 0.0 for k in c["keywords"])
        s += sum(3.0 for k in c["keywords"] if not k.startswith("^") and k in t)
        s += 2.0 if any(syn in t for syn in self.actions.get(c["action"], [])) else 0.0
        s += min(3.0, sum(1.5 for k in self.domains.get(c["domain"], []) if k in t))
        w = set(words(text))
        exs = [e for e in self.examples.get(cap_id, []) if e != exclude]
        if w and exs:
            sims = sorted((len(w & e) / len(w | e) for e in exs), reverse=True)[:2]
            s += 8.0 * sum(sims) / len(sims)
        return s

    def rank(self, text, restrict=None, exclude=None):
        ids = restrict or [k for k, v in self.caps.items() if v["status"] != "GAP"] + \
            [k for k, v in self.caps.items() if v["status"] == "GAP"]
        out = sorted(((self.score(text, k, exclude), k) for k in ids), reverse=True)
        return [(k, round(sc, 2)) for sc, k in out]

    def classify(self, text, exclude=None):
        top = self.rank(text, exclude=exclude)
        if not top or top[0][1] < MIN_SCORE:
            return "unknown_intent", top[:3]
        if self.caps[top[0][0]]["status"] == "GAP":
            return "capability_gap:" + top[0][0], top[:3]
        return top[0][0], top[:3]


def seed_accuracy(reg):
    """How often the matcher lands seed questions on their catalog capability (high/medium confidence rows).
    Leave-one-out: each question is scored without itself among the examples."""
    m = Matcher(reg)
    rows = [s for s in reg["seed_questions"] if s["confidence"] != "Low" and s["capability"] in m.caps]
    hit = sum(1 for s in rows if m.classify(s["query"], exclude=set(words(s["query"])))[0] == s["capability"])
    return hit, len(rows)
```

Notes:
- Examples per capability (v1.1 rules in 15.3, implemented by `routing_examples`) = the examples of every intent that feeds routing for it + every seed question (Appendix A) with that capability whose confidence is not `Low`.
- `exclude` is the word set of the question being scored, so a question never matches itself (leave-one-out).
- **Expected:** `seed_accuracy` = **42 / 105** with this registry.

---

## 7. Generator: English + picks → spec

Helpers:
- `lines(text)`: split on newlines, strip leading bullets/numbers (`^\s*([-*•]|\d+[.)])\s*`), drop empty lines.
- `slug(name)`: lower case, non `[a-z0-9]` runs → `-`, trimmed, max 64.
- `snake(text)`: lower case, non `[a-z0-9]` runs → `_`, keep the first 5 words.
- `source_hash = sha256(json.dumps({picks, sections, answers}, sort_keys=True))[:16]`.
- `spec_hash = sha256(json.dumps(spec without "version" and "registry_version", sort_keys=True))[:16]` (excluding `registry_version` is a v1.1 change, 15.2).

`generate(reg, matcher, picks, sections, answers, owner, version=1)`, in order:

1. **Capabilities:** keep picked ids that exist. Depth-first visit each pick: visit its `depends_on` first (reason `"<parent> depends on it"`), then append it. Result = `capabilities` (`{id, status, added_because}`) in dependency order; picked ones have `added_because = null`.
2. **Banned tools** = union of EFFECT_WORDS tools for every phrase found in the "Never" lines.
3. **Steps:** one per capability in order: `id` = capability id with `.` → `_`; `depends_on` = its dependencies (also `_`) that are in the skill; `tools` = its tools minus banned; `consumes` = its inputs; `produces` = its outputs. `tools_allowed` = ordered union of step tools.
4. **Effect posture:** start `read_only`; for each allowed tool: read/compute → `read_only`, draft → `draft_only`, write → `effect` if the tool's autonomy is L3 else `proposes_effect`; keep the highest by `read_only < draft_only < proposes_effect < effect`. `autonomy_ceiling` = L1/L1/L2/L3 for those postures.
5. **Exceptions:** one per "Exceptions" line, `behavior` by the first rule that matches (lower case, word boundaries):
   - `ask|clarify|unclear|ambiguous|not sure which` → CLARIFY
   - `missing|unknown|not available|unavailable|incomplete|no cost basis|can't be checked|cannot be checked|stale` → NEEDS_REVIEW
   - `escalate|specialist|compliance|supervisor|hand off|hand-off|route to` → HAND_OFF
   - `stop|do not proceed|don't proceed|block|refuse` → STOP_AND_EXPLAIN
   - otherwise STATE_LIMITATION
6. **Inputs:** first always `{name: "snapshot", type_ref: "registry://types/CalculationContext/v1", required: true, on_missing: "pin_active_snapshot"}`. Then the ordered union of every capability's inputs: `type_ref` from TYPE_REFS; `on_missing` = `return_incomplete_with_reason` if a NEEDS_REVIEW exception mentions the input name (underscores as spaces), else `clarify`; `required` = false only for `audience`, `period`, `objectives` unless that word appears in "Information needed".
7. **Outputs:** `snake()` of each "What to give the advisor" line (or, if empty, the capabilities' outputs), then append `evidence_refs`, de-duplicated.
8. **Matches:** `(action, domain, objective)` of each **picked** capability, de-duplicated.
9. **Tests:** (a) author examples: each line `question | expected | must not`; expected starting with `not ` means a routing-exclusion test (`expect_not_this_skill = true`, expected = rest or null); must-not is a comma list; `source = "author"`. (b) for each picked intent with a capability: its first example, expecting that capability, `source = "intent <label>"`. (c) one exclusion test: the first intent (sorted by label) whose domain is one of the skill's match domains, whose capability is not in the skill, and which wasn't picked: its first example, `expect_not_this_skill = true`, `source = "exclusion <label>"`.
10. **Clarifications:** for each ambiguity found in purpose + when_to_use + procedure + information_needed: `{term: key, question, options, answer: answers.get(key)}`.
11. **Gaps:** GAP_PATTERNS matches + one gap per capability whose status is GAP (`request` = capability name, reason "Capability is a registered gap").
12. **Description:** the purpose lines joined by spaces; if there are When-to-use lines, append ` Use when the advisor asks: ` + the first 4 lines (each with trailing `.?! ` removed) joined by `; ` + `.`. Truncate to 1024.
13. Build the dict: `schema_version "1.0"`, `skill_id = slug(name)` (or `untitled`), `version`, `name` (or "untitled skill"), `owner`, `description`, `kind = composite` if more than one capability else `single`, `matches`, `intents` (picked), `capabilities`, `steps`, `tools_allowed`, `inputs`, `outputs`, `exceptions`, `prohibitions` (the Never lines), `effect_posture`, `autonomy_ceiling`, `policies` (all policy ids), `clarifications`, `tests`, `gaps`, `registry_version`, `source_hash`. Validate with `SkillSpec.model_validate`.

**Suggestions** (shown with an Add button, never applied silently): rank purpose + when_to_use + procedure text over capabilities whose domain is in the picked domains (all if none picked), drop already-picked ones, keep score ≥ 3.0, top 5.

**Plain-English preview** (what the author reads instead of JSON), markdown:
- `**<name>** <verb> (autonomy <L>).` with verb: read_only "reads data and never changes anything", draft_only "drafts content for the advisor to review; sends nothing", proposes_effect "can propose a change that the advisor confirms", effect "can request an action that needs approval".
- `**It answers:** action · domain · objective, ...`
- `**Steps, in order:**` numbered: `**<capability name>** (`id`, STATUS) — after <deps>. Tools: <tools>.`
- `**If something is missing or unclear:**` bullets `<condition> → **BEHAVIOR**`
- `**Never:**` bullets
- `**Gives the advisor:** <outputs>.`
Put a blank line before every list so markdown renders lists properly.

---

## 8. Checks (exact) and routing tests

`check(reg, matcher, spec, sections)` returns `(checks, test_results)`. Submission is blocked by any BLOCK.

> **v1.1:** adds C18–C22; `check()` takes an extra `claims` argument (intent → skill) for C22 (15.6).

| Code | Severity | Condition | Message |
|---|---|---|---|
| C01 | BLOCK | no capabilities | Pick at least one capability (or accept a suggestion). |
| C02 | BLOCK | a capability's status is GAP | `<id>` is a registered gap: `<name>`. It needs engineering work before this skill can be released. |
| C03 | WARN | a capability's status is DRAFT | `<id>` is DRAFT (proposed, not certified). The skill can be approved but not activated until it is certified. |
| C04 | BLOCK | any gap (pattern match, or a GAP capability) | Needs something the platform doesn't have: “`<request>`”. `<reason>` A backlog request is recorded; no tool is invented. |
| C05 | BLOCK | an allowed tool isn't in the tool registry | Tool `<t>` is not in the tool registry. |
| C06 | BLOCK | a step lost a **write** tool to a Never line | `<cap>` needs `<tools>`, but a 'Never' line forbids it. Remove the capability or the line. |
| C07 | BLOCK | a protected attribute appears in any section except Never | Uses a personal attribute (“`<p>`”). Personal attributes can't be used until Compliance decides (Q17). |
| C08 | WARN | a procedure / exceptions / when_to_use line matches the policy-number regex | “`<line>`” contains a number. Thresholds and fees belong in the policy release; refer to the policy by name. |
| C09 | WARN | no NEEDS_REVIEW exception | No exception says what to do when data is missing. Add one ('If … is missing, say so and don't estimate'). |
| C10 | BLOCK | any clarification without an answer | Answer the open questions about: `<terms>`. |
| C11 | BLOCK | fewer than 2 author examples | Add at least two example questions. |
| C12 | BLOCK | description shorter than 40 characters | Purpose is too short to route on. Say what the skill does and when to use it. |
| C13 | WARN | no When-to-use lines | No 'When to use' lines; routing will rely on the purpose only. |
| C14 | INFO | posture is proposes_effect or effect | Effect posture … (autonomy …): Engineering approval is required, and every effect goes through the policy decision point, the tool gateway and the verifier. |
| C15 | WARN | no Never lines | No 'Never' lines. Most skills should state at least what they must not do (submit, trade, contact the client). |
| C16 | WARN | a picked intent's capability isn't in the skill | Intent `<label>` routes to `<cap>`, which this skill doesn't include. |
| C17 | BLOCK | any routing test fails | `<n>` of `<m>` example questions don't route as expected (see Tests). |

**Routing tests** (`run_tests`):
- `primary` = capabilities with `added_because` null.
- Use `matcher.with_skill(primary, when_to_use_lines)`: the draft skill's own When-to-use lines count as extra examples for its primary capabilities (what releasing it would add).
- Classify each test query with `exclude = set(words(query))`.
- Exclusion test passes when the routed capability is **not** in `primary` and, if an expected capability is given, equals it. Normal test with expected capability passes on exact equality; with none, passes if routed to any capability of the skill. Any `must_not` entry that is in `tools_allowed` fails the test.
- Result row: `query, source, expected (display text), routed_to, top3, must_not_violations, passed`.

---

## 9. Storage, versioning, governance, export

### 9.1 SQLite schema (exact)

```sql
CREATE TABLE IF NOT EXISTS meta (key TEXT PRIMARY KEY, value TEXT);
CREATE TABLE IF NOT EXISTS actions (id TEXT PRIMARY KEY, meaning TEXT, synonyms TEXT, source TEXT);
CREATE TABLE IF NOT EXISTS packs (id TEXT PRIMARY KEY, name TEXT, owner TEXT);
CREATE TABLE IF NOT EXISTS domains (id TEXT PRIMARY KEY, meaning TEXT, pack TEXT, keywords TEXT, source TEXT,
  status TEXT, examples TEXT, why_new TEXT, created_by TEXT, created_at TEXT);
CREATE TABLE IF NOT EXISTS tools (id TEXT PRIMARY KEY, server TEXT, effect TEXT, autonomy TEXT, description TEXT, source TEXT);
CREATE TABLE IF NOT EXISTS capabilities (id TEXT PRIMARY KEY, name TEXT, action TEXT, domain TEXT, objective TEXT,
  effect_posture TEXT, autonomy TEXT, status TEXT, depends_on TEXT, tools TEXT, inputs TEXT, outputs TEXT,
  keywords TEXT, source TEXT);
CREATE TABLE IF NOT EXISTS intents (label TEXT PRIMARY KEY, action TEXT, domain TEXT, objective TEXT,
  capability TEXT, suggested_capability TEXT, link_status TEXT, status TEXT, alias_of TEXT,
  examples TEXT, negative_examples TEXT, owner TEXT, rationale TEXT, wizard TEXT, override_reason TEXT,
  created_by TEXT, created_at TEXT, source TEXT);
CREATE TABLE IF NOT EXISTS seed_questions (id TEXT PRIMARY KEY, pack TEXT, query TEXT, archetype TEXT, effect TEXT,
  capability TEXT, confidence TEXT, composite INTEGER, reliance INTEGER, doc_ingest INTEGER, new_function INTEGER);
CREATE TABLE IF NOT EXISTS skills (skill_id TEXT PRIMARY KEY, name TEXT, owner TEXT, created_by TEXT, created_at TEXT);
CREATE TABLE IF NOT EXISTS skill_versions (skill_id TEXT, version INTEGER, status TEXT, picks TEXT, sections TEXT,
  answers TEXT, spec TEXT, checks TEXT, source_hash TEXT, spec_hash TEXT, created_by TEXT, created_at TEXT, note TEXT,
  PRIMARY KEY (skill_id, version));
CREATE TABLE IF NOT EXISTS approvals (skill_id TEXT, version INTEGER, role TEXT, actor TEXT, decision TEXT,
  comment TEXT, at TEXT);
CREATE TABLE IF NOT EXISTS audit (at TEXT, actor TEXT, action TEXT, skill_id TEXT, version INTEGER, detail TEXT);
CREATE TABLE IF NOT EXISTS taxonomy_proposals (id INTEGER PRIMARY KEY AUTOINCREMENT, kind TEXT, target TEXT,
  payload TEXT, status TEXT, checks TEXT, created_by TEXT, created_at TEXT, decided_at TEXT);
CREATE TABLE IF NOT EXISTS taxonomy_approvals (proposal_id INTEGER, role TEXT, actor TEXT, decision TEXT,
  comment TEXT, at TEXT);
CREATE TABLE IF NOT EXISTS demand_log (id INTEGER PRIMARY KEY AUTOINCREMENT, at TEXT, query TEXT,
  routed_to TEXT, top_score REAL, source TEXT, count INTEGER);
```

> **v1.1:** this schema already includes the v1.1 columns on `intents` and `domains` and the tables `taxonomy_proposals`, `taxonomy_approvals` and `demand_log` (15.2).

List-valued columns are JSON text. The registry is seeded once (when `meta.registry_version` is missing). `registry(con)` returns a dict: `version, actions, packs, domains, tools (dict by id), capabilities (dict by id), intents (sorted by label), seed_questions (sorted by id), ambiguities, protected, policies` (the last three straight from `registry_seed.py`).

### 9.2 Versioning rules

- Version statuses: DRAFT, SUBMITTED, APPROVED, REJECTED, SUPERSEDED.
- **Save:** if the latest version is DRAFT with the same source hash and spec hash, update its answers and checks and keep the version number. Otherwise create version n+1 as DRAFT; if the previous version was DRAFT or SUBMITTED, mark it SUPERSEDED. Approvals belong to a version and **never carry over**. Audit `save_draft`.
- **Submit:** only a DRAFT. Regenerate the spec from the saved inputs; if its spec hash differs, refuse ("The registry changed since this draft was saved. Save again to regenerate the spec."). Refuse if any BLOCK check. Otherwise set SUBMITTED; audit `submit`. Message: "Submitted version n for review by: <roles>".
- **Decide:** only a SUBMITTED version. The author can't approve their own skill ("The author can't approve their own skill."); the role must be required ("<Role> approval isn't required for this skill."); denied attempts are audited as `approval_denied`. A rejection needs a comment ("Say why when rejecting."). Record `approve:<role>` / `reject:<role>` in approvals and audit. Any reject → REJECTED. All required approved → APPROVED (audit `approved`). Otherwise "Recorded. Still waiting for: <roles>".
- **Required roles:** business_owner + compliance; add engineering if the posture is proposes_effect or effect, **or** any capability is not ACTIVE.

### 9.3 Semantic diff (plain words)

No previous version → "First version.". Otherwise for capabilities (by id), tools, intents, outputs ("output section"), prohibitions ("'Never' rule") and exceptions ("condition → BEHAVIOR"): "Adds <label>: x" / "Removes <label>: x" (sorted). For effect posture, autonomy ceiling, kind, description, owner: "<Label> changes from “a” to “b”". Tests: "Tests: n added, m removed" (by query). Nothing → "No change in meaning (wording only).".

### 9.4 SKILL.md and release bundle

`SKILL.md` frontmatter (Agent Skills format; values JSON-quoted):

```
---
name: <skill_id>
description: "<description>"
metadata:
  owner: "..."
  version: "n"
  effect-posture: "..."
  autonomy-ceiling: "..."
  domains: "<sorted, space-separated>"
  actions: "<sorted, space-separated>"
  capabilities: "<ids, space-separated>"
  intents: "<labels, space-separated>"
  registry-version: "..."
  source-hash: "..."
allowed-tools: <tools_allowed, space-separated>
---
# <name>
## Purpose / ## When to use / ## Information needed / ## How to do it / ## Exceptions /
## What to give the advisor / ## Never / ## Examples      (each only if non-empty, with the author's text)

The typed contract is in `spec.json`; values come from the policy release, never from this text.
```

Bundle = zip with folder `<skill_id>/` containing `SKILL.md`, `spec.json` (indent 2), `tests.json` (the spec's tests) and `release.json` = `{skill_id, version, status, source_hash, spec_hash, registry_version, generator: "skill-studio-lite 1.0 (deterministic)", approvals: [{role, actor, decision, at}]}`. Only offered for APPROVED versions.

### 9.5 Service API (`studio/service.py`, shared by UI and tests)

| Method | Returns |
|---|---|
| `Studio(path=None)` | opens/seeds the DB (default `data/studio.db`), loads the registry, builds the matcher |
| `build(picks, sections, answers, owner, version=1)` | `(spec, checks, test_results)` |
| `suggestions(picks, sections)` | `[(capability_id, score)]` |
| `save(actor, picks, sections, answers, owner, note="")` | `(skill_id, version, spec, checks, tests)` |
| `submit(actor, skill_id)` | `(ok, message)` |
| `decide(actor, role, skill_id, version, "approve"/"reject", comment="")` | `(ok, message)` |
| `export(skill_id, version)` | zip bytes |

`picks = {name, domains, actions, intents, capabilities}`; `sections` = dict of the 8 keys; `answers` = `{term_key: chosen option}`.

---

## 10. Screens (Streamlit)

> **v1.1:** adds the Taxonomy, Taxonomy review and Gap backlog pages, intent link badges, and a gap-backlog button on Try the matcher (15.9). The sidebar caption reads "Version 1.1".

Page config: title "Skill Studio Lite", wide layout. Cache one `Studio()` with `st.cache_resource` and call `samples.load()` on it.

**Sidebar:** title "🧩 Skill Studio Lite"; caption "Version 1 · no sign-on: pick who you are acting as"; selectbox "Acting as" (`key="actor"`, display names); radio "Go to" (`key="page"`) with: Create or edit a skill, My skills, Review queue, Registry, Audit log; caption with registry version and counts.

**Flash messages:** after save, submit, approve or reject, store `(ok, message)` in `session_state["flash"]` and `st.rerun()`; at the top of the main area pop it and show success/error. This keeps headers and statuses fresh.

**Streamlit rule:** never change a widget's session-state key after that widget has been drawn in the same run. Load, Clear, Add-suggestion and Edit buttons must use `on_click` callbacks.

### 10.1 Create or edit a skill
- Row: "Start from" selectbox (`key="start_from"`, "— new skill —" + existing ids), **Load** (callback fills the form from the latest version: `f_name, f_owner, f_domains, f_actions, f_intents, f_caps, s_<section>, a_<term>`, and `editing`), **Clear form** (callback removes `f_*`, `s_*`, `a_*`, `editing`). When editing, caption: saving creates a new draft version; approvals don't carry over.
- **1 · What kind of skill is it?** Two columns. Left: Skill name (`f_name`), Domain multiselect (`f_domains`, "id — meaning"), Action multiselect (`f_actions`). Right: Owner (`f_owner`, pack owners), Intents multiselect (`f_intents`) filtered by picked domains and actions (shown as `label — “first example”`), Capabilities multiselect (`f_caps`) filtered the same way plus the capabilities of picked intents, shown as `id — name · 🟢 ACTIVE / 🟡 DRAFT / 🔴 GAP`. Keep current selections in the option lists.
- **2 · Describe it in plain English:** a text area per section (`s_<key>`) with the help text as tooltip and placeholder; taller for procedure and examples.
- Suggestions expander "💡 n capability suggestions from your text" with an Add button per suggestion.
- No name → info "Give the skill a name to generate its spec." and stop.
- **3 · Questions about your wording** (only if any): a horizontal radio per clarification, `key="a_<term>"`, no default; rebuild after answers.
- **4 · What the Studio generated:** tabs: "Plain English" (preview + gaps as an error box + "Added automatically: id (reason); …" info), "Checks (n blocking)" (sorted BLOCK, WARN, INFO; error/warning/info boxes "**Cxx** · 🔴 Blocks submission / 🟡 Warning / 🔵 Note — message"), "Tests (p/n pass)" (caption explaining the stand-in matcher; table result ✅/❌, question, expected, routed_to, runner_up, source), "Plan" (Graphviz DOT, left to right: capability boxes green `#dcebe3` ACTIVE / yellow `#fdf2d0` DRAFT / red `#f6d5d1` GAP labelled id, name, status; solid edges dependency → step; note-shaped tool nodes, blue `#e8f0fa` for read/compute/draft, red for write, dashed edges step → tool), "Typed spec (for engineers)" (`st.json`), "SKILL.md" (code block).
- Buttons: "💾 Save draft"; "📨 Submit for review" (primary; disabled while any BLOCK; it saves first, then submits); caption listing the blocking codes.

### 10.2 My skills
Table of skills (latest version each). "Open" selectbox, "Version" selectbox (newest first, "vN · STATUS"). Status line with creator, time, source hash, spec hash. "What changed from the previous version" (semantic diff). "Approvals needed:" each role with ✅ / ❌ / ⏳. The same tabs for the stored spec. Buttons: "✏️ Edit (new draft version)" (callback loads the form and switches page), "📨 Submit for review" for DRAFT, download "⬇️ Release bundle (SKILL.md, spec, tests, release.json)" for APPROVED (file `<id>-v<n>.zip`), otherwise a caption. History expander with the audit rows of that skill.

### 10.3 Review queue
Caption naming the current user and "Authors can't approve their own skills." For each SUBMITTED skill an expanded expander "`<id>` v`<n>` · by `<author>` · waiting for <roles>": diff vs the last APPROVED version (or "New skill."), the tabs, a comment box, "✅ Approve as <Role>" and "↩️ Reject as <Role>" using the acting user's role. Empty → "Nothing is waiting for review."

### 10.4 Registry
Caption: harmonized from the architecture deck, the intent-to-skill proposal, the corpus seed catalog and the prior simulation; the source of every row is shown; Engineering owns the registry. Tabs: Actions, Domains (with pack name and owner), Intents (sentinels shown as "(sentinel)"), Capabilities, MCP tools, Seed questions (metric "Stand-in matcher on seed questions (high/medium confidence, leave-one-out)" = `hit/n` with a help note that labels are unverified), Try the matcher (text input defaulting to "Can Whitaker move to Advisory?", "Routes to:" and the top-3 table).

### 10.5 Audit log
The last 200 audit rows, newest first.

---

## 11. Sample skills (loaded by `dana` when the DB has no skills)

```json
{
  "brokerage-transition-assessment": {
    "picks": {
      "name": "Brokerage transition assessment",
      "domains": [
        "brokerage_transition",
        "programs",
        "fees"
      ],
      "actions": [
        "evaluate",
        "compare"
      ],
      "intents": [
        "conversion_suitability_assess"
      ],
      "capabilities": [
        "conversion.assess"
      ]
    },
    "sections": {
      "purpose": "Help an advisor assess whether a household's brokerage accounts should be considered for a move to an Advisory program. This is an assessment, not an instruction to convert or trade.",
      "when_to_use": "Should this client move to Advisory?\nIs it worth exploring Advisory for these brokerage accounts?\nWhat are the reasons for and against conversion?",
      "information_needed": "The client and the brokerage accounts being considered (account scope).\nThe client's investment objectives, restrictions, holdings, costs and committed withdrawals.",
      "procedure": "1. Review the brokerage accounts in scope: concentration, uncommitted excess cash, allocation drift.\n2. Do not use an issue that exists only in an advisory account as the reason to convert.\n3. Check program eligibility; distinguish qualified, conditional, ineligible and needs review.\n4. Compare current and proposed recurring costs on the same assets; show one-time costs separately.\n5. Explain the client benefit, trade-offs and alternatives; fees alone do not settle the question.",
      "exceptions": "If cost basis is missing, say which lots and do not estimate the tax.\nIf eligibility is unknown, show it as needs review and name the missing information.\nIf the target program is not known, ask the advisor which program before comparing fees.",
      "output": "Assessment status\nRationale\nProgram qualification and conditions\nCost comparison\nTransition constraints\nAlternatives\nNext steps",
      "never": "Never submit a proposal or place a trade.\nNever contact the client.\nNever say the client is eligible when eligibility is unknown.",
      "examples": "Should Whitaker move to Advisory? | conversion.assess\nIs it worth exploring Advisory for the Varga brokerage accounts? | conversion.assess\nCan Whitaker move to Advisory? | not eligibility.evaluate"
    },
    "answers": {
      "move": "assess whether to move",
      "concentrat": "share of the brokerage accounts in scope",
      "cash": "idle cash after committed withdrawals (uncommitted excess cash)"
    },
    "owner": "Program management"
  },
  "client-lists": {
    "picks": {
      "name": "Client lists",
      "domains": [
        "opportunities",
        "liquidity"
      ],
      "actions": [
        "discover"
      ],
      "intents": [
        "client_list_build",
        "idle_cash_screen"
      ],
      "capabilities": [
        "monitoring.book_screen"
      ]
    },
    "sections": {
      "purpose": "Build a list of the advisor's own clients from criteria typed in plain words, using only the published screenable fields, and show the reading before anything runs.",
      "when_to_use": "Which of my clients are off the CIO view with no meeting booked?\nWho has idle cash above a threshold?\nOpen my saved list",
      "information_needed": "The advisor's book and the criteria.",
      "procedure": "1. Translate the request into criteria using only fields on the published field list.\n2. Show the reading in plain words and ask the advisor to confirm before running.\n3. If a word has two meanings, show both readings and ask which.\n4. Report matches with their values, clients that couldn't be checked, and clients left out by a later condition.",
      "exceptions": "If a field is missing for a client, list the client as couldn't check and name the field.\nIf the request uses a field that isn't screenable, stop and say which open question blocks it.",
      "output": "Reading\nMatches\nCouldn't check\nLeft out\nOffer to save or create work items",
      "never": "Never rank the list or present it as a recommendation.\nNever save the list unless the advisor asks.\nNever use personal attributes.",
      "examples": "Which of my clients are more than 10 points off the CIO view and have no meeting booked? | monitoring.book_screen\nClients with idle cash above the firm's minimum | monitoring.book_screen\nWhy is Whitaker flagged for concentration? | not opportunity.explain"
    },
    "answers": {
      "cash": "idle cash after committed withdrawals (uncommitted excess cash)"
    },
    "owner": "Advisor practice"
  }
}
```

---

## 12. Acceptance tests (expected results)

> **v1.1:** adds tests 16–32 (15.11) and a second UI smoke test.

Write these as pytest (`tests/test_core.py` uses a temp DB per test; `tests/test_app.py` deletes `data/studio.db` and uses `streamlit.testing.v1.AppTest`). All must pass.

| # | Test | Expected |
|---|---|---|
| 1 | Registry counts | 11 actions, 16 domains (v1.3; 12 before), 8 packs, 153 seed questions, sentinels present; every capability's tools and dependencies exist |
| 2 | Brokerage sample checks | no BLOCK; only WARN C03 ×3 (portfolio.review, fee.compare, conversion.assess are DRAFT); 5/5 tests pass |
| 3 | Client-lists sample checks | no checks at all; 6/6 tests pass |
| 4 | Brokerage dependencies | added with reasons: portfolio.review, eligibility.evaluate, fee.compare (conversion.assess depends on it), fee.estimate (fee.compare depends on it); first input is `snapshot` |
| 5 | Client lists with no answers | C10 blocks and clarifications are listed |
| 6 | Add "Prioritise clients by age and marital status." to the procedure | C07 blocks |
| 7 | Add "Who holds NORV directly or through funds?" to When to use | C04 blocks; every capability in the spec exists in the registry |
| 8 | Add `proposal.submit` and the Never line "Never submit a proposal." | C06 blocks |
| 9 | Add `proposal.submit` (no Never line) | posture `effect`, ceiling L3, engineering required; the unchanged client-lists skill doesn't need engineering |
| 10 | Full flow on brokerage | submit OK; dana approving → refused, message mentions "author"; reject without comment → refused; lee/business_owner, morgan/compliance, sam/engineering approve → APPROVED; export starts with `PK` |
| 11 | New version resets approvals | after two approvals on client-lists v1, adding "Never create a CRM task." and saving → v2 DRAFT with no approvals; diff contains "Never create a CRM task" |
| 12 | Unchanged save | keeps version 1 |
| 13 | Routing | "Can Whitaker move to Advisory?" → eligibility.evaluate; "Should Whitaker move to Advisory?" → conversion.assess; "Who holds NORV directly or through funds?" → `capability_gap:holding.screen`; "asdf qwerty" → `unknown_intent` |
| 14 | Seed accuracy | v1.3: `n == 152` and `hit >= 135` (reference gives 142). Before v1.3: `n == 105`, `hit >= 40` |
| 15 | UI smoke (AppTest) | load the brokerage sample via the Start-from select + Load; the name field fills; a tab label contains "blocking"; every page renders without an exception; Clear form then shows "Give the skill a name" |

**Expected generated values for the samples** (use them to confirm the generator):


**brokerage-transition-assessment**

| field | value |
|---|---|
| capabilities (order) | ["portfolio.review", "eligibility.evaluate", "fee.estimate", "fee.compare", "conversion.assess"] |
| tools_allowed | ["client-data:get_household", "analytics:compute_metrics", "client-data:get_opportunity_facts", "advice-engine:check_eligibility", "rules:evaluate_predicate", "program-docs:search_documents", "advice-engine:fee_estimate", "advice-engine:compare_options"] |
| effect_posture / ceiling / kind | read_only / L1 / composite |
| inputs | ["snapshot", "household", "account_scope", "program", "objectives"] |
| outputs | ["assessment_status", "rationale", "program_qualification_and_conditions", "cost_comparison", "transition_constraints", "alternatives", "next_steps", "evidence_refs"] |
| clarification terms | ["cash", "move", "concentrat"] |
| tests (query → routed to) | ["Should Whitaker move to Advisory? → conversion.assess (author)", "Is it worth exploring Advisory for the Varga brokerage accounts? → conversion.assess (author)", "Can Whitaker move to Advisory? → eligibility.evaluate (author)", "Should Whitaker move to Advisory? → conversion.assess (intent conversion_suitability_assess)", "Who in my book should move to Advisory? → conversion.discover (exclusion conversion_discover)"] |
| checks | ["WARN C03", "WARN C03", "WARN C03"] |
| source_hash | 933dc54b8f52fadf |

**client-lists**

| field | value |
|---|---|
| capabilities (order) | ["monitoring.book_screen"] |
| tools_allowed | ["client-data:check_list_criteria", "client-data:screen_book", "workflow:get_list"] |
| effect_posture / ceiling / kind | read_only / L1 / single |
| inputs | ["snapshot", "book", "criteria"] |
| outputs | ["reading", "matches", "couldn_t_check", "left_out", "offer_to_save_or_create", "evidence_refs"] |
| clarification terms | ["cash"] |
| tests (query → routed to) | ["Which of my clients are more than 10 points off the CIO view and have no meeting booked? → monitoring.book_screen (author)", "Clients with idle cash above the firm's minimum → monitoring.book_screen (author)", "Why is Whitaker flagged for concentration? → opportunity.explain (author)", "Which of my clients are more than 10 points off the CIO view and have no meeting booked? → monitoring.book_screen (intent client_list_build)", "Who has more than $200K in idle cash? → monitoring.book_screen (intent idle_cash_screen)", "What should I work on today? → book.triage (exclusion book_triage)"] |
| checks | none |
| source_hash | 3f7c2bee337771d2 |

(The source hash should match if the sample text and the JSON serialisation are identical; if it differs, check the sample strings character by character.)

---

## 13. Build order for the model

1. `registry_seed.py` from section 4 and `data/seed_questions.json` from Appendix A. Check the counts (test 1).
2. `spec.py` and `matcher.py` (sections 5–6). Check routing (test 13) and seed accuracy (test 14, expect 42/105).
3. `generator.py` (section 7) and `checks.py` (section 8). Check the samples' expected values (section 12).
4. `db.py`, `governance.py`, `service.py`, `samples.py` (sections 9 and 11). Run tests 2–12.
5. `app.py` (section 10). Run test 15, then `streamlit run app.py` and click through: load a sample, submit as Dana, approve as Lee, Morgan and Sam, download the bundle.
6. README with run instructions, the checks table, and the honest limits (section 14).
7. **v1.1:** continue with 15.12.

---

## 14. Known limits of v1 (keep these honest in the README)

- The matcher is a stand-in (42/105 on unverified seed labels). In production, routing tests should run against the platform's own capability matcher.
- The generator is rule-based, so unusual wording gives a thinner spec; the preview makes that visible.
- Four fixed users, no sign-on; tools are registry entries, not live MCP servers.
- One SQLite file: fine for a pilot, not for concurrent teams.

## 15. v1.1: business-owned taxonomy (intents, domains, links, gap backlog)

### 15.0 Why and the ownership rule

Business users know how advisors ask questions, so they should be able to add intents (phrasings), propose domains, and tie intents to skills. Capabilities stay engineering's: an intent can carry a business **suggestion** of a capability, but only engineering turns it into a **link** that routing and skills can rely on. The goals are to collect better phrasings and make demand visible, without taxonomy sprawl, wrong verdict semantics, or skill text promising more than the capability does.

| Layer | Who creates | Who approves | Notes |
|---|---|---|---|
| Action (11) | nobody (fixed) | n/a | Chosen through the action wizard (15.4), never typed |
| Domain | anyone proposes | Taxonomy steward + Engineering | Rare; routing keywords change |
| Intent | anyone proposes | Taxonomy steward (+ Compliance for `evaluate`/`act` or a suggested capability with an effect) | Duplicate check before review |
| Extra phrasings for an existing intent | anyone proposes | Taxonomy steward | The "add to the existing intent instead" path |
| Intent → capability link | Engineering only | Engineering (direct action with link checks) | Business can only suggest |
| Retire an intent (with alias) | anyone proposes | Taxonomy steward (+ Engineering if an APPROVED skill uses it) | Labels are never renamed or reused |
| Skill | business author | unchanged (section 9) | Can only use ACTIVE, linked intents |

v1.1 is implemented in the reference code (`studio/taxonomy.py`, the v1.1 parts of `db.py`, `service.py`, `checks.py`, `matcher.py` and `app.py`). All 33 tests pass: 15 for v1, 17 for v1.1 and 1 UI smoke test for the new pages. The expected values in 15.11 come from that code.

### 15.1 New user and role

Add to the user list:

| user | display name | role |
|---|---|---|
| riley | Riley Chen (Taxonomy steward) | taxonomy_steward |

Role display name: `taxonomy_steward` → "Taxonomy steward". Any user may propose. A proposer can never approve their own proposal.

### 15.2 Data model changes

**Intent statuses:** `ACTIVE`, `PROPOSED` (pending review, kept in proposals, not in intents), `REJECTED`, `RETIRED`, `SYSTEM` (the two sentinels).
**Link statuses:** `linked` (has `capability`), `suggested` (has `suggested_capability` only), `unlinked` (neither).

Replace the `intents` and `domains` tables, and add three tables:

```sql
CREATE TABLE IF NOT EXISTS intents (label TEXT PRIMARY KEY, action TEXT, domain TEXT, objective TEXT,
  capability TEXT,              -- the LINKED capability; NULL unless link_status = 'linked'
  suggested_capability TEXT,    -- business suggestion; may be ACTIVE, DRAFT or GAP
  link_status TEXT,             -- linked | suggested | unlinked | system
  status TEXT,                  -- ACTIVE | RETIRED | SYSTEM
  alias_of TEXT,                -- set when RETIRED: the ACTIVE intent that replaces it
  examples TEXT,                -- JSON list of positive phrasings
  negative_examples TEXT,       -- JSON list of {"query": ..., "belongs_to": label or null}
  owner TEXT, rationale TEXT, wizard TEXT, override_reason TEXT,
  created_by TEXT, created_at TEXT, source TEXT);
CREATE TABLE IF NOT EXISTS domains (id TEXT PRIMARY KEY, meaning TEXT, pack TEXT, keywords TEXT, source TEXT,
  status TEXT,                  -- ACTIVE | RETIRED
  examples TEXT, why_new TEXT, created_by TEXT, created_at TEXT);
CREATE TABLE IF NOT EXISTS taxonomy_proposals (id INTEGER PRIMARY KEY AUTOINCREMENT,
  kind TEXT,                    -- intent | domain | phrasing | retire | link | unlink
  target TEXT,                  -- label or domain id
  payload TEXT,                 -- JSON (the form fields)
  status TEXT,                  -- PROPOSED | APPROVED | REJECTED | WITHDRAWN
  checks TEXT,                  -- JSON list of checks at submission time
  created_by TEXT, created_at TEXT, decided_at TEXT);
CREATE TABLE IF NOT EXISTS taxonomy_approvals (proposal_id INTEGER, role TEXT, actor TEXT, decision TEXT,
  comment TEXT, at TEXT);
CREATE TABLE IF NOT EXISTS demand_log (id INTEGER PRIMARY KEY AUTOINCREMENT, at TEXT, query TEXT,
  routed_to TEXT, top_score REAL, source TEXT, count INTEGER);   -- source: seed | try | import
```

**Seeding the v1 intents:** every intent from section 4.6 becomes `status = ACTIVE`, `examples` as given, `negative_examples = []`, `owner` = the owner of its domain's pack, `created_by = "registry"`. The link status depends on its capability:
- capability exists and isn't GAP → `link_status = linked`, `capability` = it;
- capability is GAP (only `holding_screen` → `holding.screen`) → `link_status = suggested`, `capability = NULL`, `suggested_capability` = it;
- the two sentinels → `status = SYSTEM`, `link_status = system`.

Expected: 34 linked, 1 suggested, 2 system. Every v1 domain gets `status = ACTIVE`.

**Registry version** becomes a counter: `REG-2026.12-v1` at seed time. Each applied taxonomy change (approved intent, domain, phrasing or retire; any link or unlink) increments it (`-v2`, `-v3`, …). After each change the service reloads the registry and rebuilds the matcher.

**Spec hash change:** `spec_hash` now excludes both `version` and `registry_version`. A taxonomy change that doesn't change a draft's content must not force a re-save. The submit drift check only fires when the regenerated spec actually differs.

**Registry value change:** `monitoring.book_screen` outputs become `["matches", "couldnt_check", "left_out", "reading", "offered_actions"]`, so the client-lists sample's output sections are covered by C21 (15.6).

### 15.3 Matcher changes

Examples for a capability now come from:
1. ACTIVE intents whose `capability` (linked) is that capability;
2. ACTIVE intents whose `suggested_capability` is a **GAP** capability. Gaps must still be detected, so `holding_screen` keeps routing "Who holds NORV…" to `capability_gap:holding.screen`;
3. RETIRED intents: their examples count for their alias's linked capability, so phrasing coverage isn't lost;
4. seed questions as before.

Intents that only suggest an ACTIVE or DRAFT capability, or `unlinked`, do **not** feed routing; they aren't certified. Everything else in section 6 is unchanged.

### 15.4 Action wizard (deterministic)

Ask these yes/no questions in order. The **first yes** decides the action; if all are no, the action is `retrieve`.

| # | Question shown to the business user | Yes → |
|---|---|---|
| 1 | Should it keep watching and tell the advisor later when something happens? | monitor |
| 2 | Does it change anything outside the conversation (submit, send, create a task, save, book)? | act |
| 3 | Is it finding clients or opportunities across the advisor's book? | discover |
| 4 | Is the answer a verdict: eligible, conditional, ineligible or needs review? | evaluate |
| 5 | Is the answer a number from a calculation or scenario? | compute |
| 6 | Is it choosing between two or more options? | compare |
| 7 | Is it a draft the advisor will send to someone? | compose |
| 8 | Is it a plan, brief or proposal the advisor will use? | prepare |
| 9 | Is it explaining why something is the way it is? | explain |
| 10 | Is it finding a procedure or the right person to contact? | troubleshoot_route |

Store the answers as JSON in `wizard`. The action select defaults to the wizard result. Choosing a different action requires `override_reason` (check I08).

### 15.5 Proposal forms and checks

**Similarity measures** (used by I06/I07; `words()` is the matcher's tokenizer):
- `examples(X)` = intent X's examples, plus the seed questions (confidence not Low) of X's linked capability.
- **S(proposal, X)** = the average, over the proposal's positive examples, of the best Jaccard similarity between that example's word set and any word set in `examples(X)`.
- **R(proposal, X)** = the share of the proposal's positive examples that the current matcher routes to X's linked capability.
- Compare against every ACTIVE intent with a linked capability.

**Suggested-capability prefill:** route the positives; if 3 or more route to the same real capability (not `unknown_intent`, not a gap), prefill that capability as the suggestion; otherwise prefill "none (unlinked)". The proposer may change it, or clear it to propose a new capability.

#### Intent proposal: fields
- label (snake_case)
- action (from the wizard)
- domain (ACTIVE domains, or a domain in a pending proposal)
- objective (snake_case)
- ≥5 positive examples
- ≥2 negative examples, each `question | belongs to intent (optional)`
- suggested capability (optional, any non-retired capability)
- owner (pack owners)
- rationale
- "why it's different" justification (shown only when I06 fires)

| Code | Severity | Condition | Message |
|---|---|---|---|
| I01 | BLOCK | label doesn't match `^[a-z][a-z0-9_]{2,48}$`, or is used by any intent (any status, including RETIRED) or a pending proposal | Label must be new snake_case text; retired labels can't be reused. |
| I02 | BLOCK | fewer than 5 positive examples | Add at least five ways an advisor would ask this. |
| I03 | BLOCK | fewer than 2 negative examples | Add at least two similar questions that should NOT land here. |
| I04 | BLOCK | domain not ACTIVE (or pending), or objective doesn't match `^[a-z][a-z0-9_]{2,48}$` | Pick an active domain and a snake_case objective. |
| I05 | BLOCK | same (action, domain, objective) as an ACTIVE intent X | X already covers this. Add your phrasings to X instead. |
| I06 | BLOCK, or WARN if a justification is given | for some X: S ≥ 0.25, or (S ≥ 0.15 and R ≥ 0.6) | Likely duplicate of X (similarity S, routing share R). Add your phrasings to X, or explain why this is different. |
| I07 | WARN | for some X (not already I06): S ≥ 0.12 or R ≥ 0.6 | Overlaps with X; reviewers will check the boundary. |
| I08 | BLOCK, or WARN with a reason | action differs from the wizard result and no override reason | The wizard suggests `<a>`. Say why `<chosen>` is right. |
| I09 | BLOCK / WARN | digits in label or objective → BLOCK; policy-number regex (section 4.10) in rationale → WARN | Thresholds belong in the policy release, not in the taxonomy. (Numbers in example questions are fine.) |
| I10 | BLOCK | a protected attribute (section 4.8) in examples, label, objective or rationale | Personal attributes can't be used until Compliance decides (Q17). |
| I11 | BLOCK / WARN | the suggested capability's action differs from the intent's: BLOCK when the intent's action is `evaluate` or `act`, otherwise WARN; a different domain → WARN | The suggested capability answers a different kind of question. |
| I12 | INFO | suggestion is none, GAP or DRAFT | Stays a backlog item until engineering links a certified capability. |

The duplicate table shows every I06/I07 hit with S and R, and an **"Add my phrasings to X instead"** button. The button turns the form into a `phrasing` proposal: it appends the new positive examples to X after steward approval, with checks I02 (≥1 example instead of 5), I10 and I09.

#### Domain proposal: fields
id, meaning, pack, ≥5 keywords, ≥3 example questions, "why not an existing domain".

| Code | Severity | Condition |
|---|---|---|
| D01 | BLOCK | id doesn't match `^[a-z][a-z0-9_]{2,40}$` or already exists |
| D02 | BLOCK | fewer than 5 keywords |
| D03 | BLOCK | fewer than 3 example questions |
| D04 | BLOCK | pack doesn't exist |
| D05 | BLOCK | "why not an existing domain" is empty |
| D06 | WARN | 40% or more of the new keywords overlap (substring either way) with an existing domain's keywords |
| D07 | WARN | for 2 or more examples, an existing domain's keyword score is ≥ the new domain's and > 0. Keyword score = 1.5 per keyword found in the padded lower-case question, capped at 3.0 (the matcher's domain term) |

#### Retire proposal: fields
intent, alias, reason.

| Code | Severity | Condition |
|---|---|---|
| R01 | BLOCK | the intent isn't ACTIVE (SYSTEM and RETIRED intents can't be retired) |
| R02 | BLOCK | the alias isn't a different ACTIVE intent |
| R03 | BLOCK | no reason given |

### 15.6 Skill check changes (add to section 8)

| Code | Severity | Condition | Message |
|---|---|---|---|
| C18 | BLOCK | a picked intent isn't ACTIVE (unknown, REJECTED or still a proposal) | Intent X isn't active yet. |
| C19 | BLOCK | a picked intent's link_status isn't `linked` | Intent X is only suggested or unlinked; engineering must link it to a certified capability before a skill can use it. |
| C20 | BLOCK | a picked intent is RETIRED | Intent X was retired; use X's replacement (alias). |
| C21 | WARN | a skill output line (other than `evidence_refs`) shares no token with any output of the skill's capabilities | “X” isn't produced by any capability in this skill; the model would have to write it. Check it isn't a number or a verdict. |
| C22 | BLOCK | a picked intent is already served by another skill whose latest version is SUBMITTED or APPROVED, or which has any APPROVED version | Intent X is already answered by skill Y. One intent, one skill; extend Y or pick another intent. |

C21 token rule:
- Split names on non-alphanumerics, lower-case them, and drop `and, or, the, to, of, a, an, for, with, t, s`.
- Two tokens match if they are equal, or if the shorter has at least 4 characters and is a prefix of the other (`offer`/`offered`, `couldn`/`couldnt`).

The **Intents** multiselect on the Create page lists only ACTIVE intents and shows a link badge: 🔗 linked, 💡 suggested, ○ unlinked. Unlinked and suggested intents stay selectable so C19 can explain why the skill is blocked.

### 15.7 Linking (engineering)

Engineering picks an ACTIVE intent and a capability; the capability defaults to the suggestion. Run the link checks, then **Link**; the button is disabled on any BLOCK. **Unlink** returns the intent to `suggested` (keeping the capability as the suggestion), but is refused if an APPROVED skill picks that intent. Both are recorded as `taxonomy_proposals` rows (kind link/unlink, status APPROVED, actor engineering) and in the audit log, and both bump the registry version.

| Code | Severity | Condition |
|---|---|---|
| L01 | BLOCK | the capability is a GAP ("Can't link to a gap; leave it as suggested") |
| L02 | BLOCK / WARN | the capability's action differs from the intent's: BLOCK when the intent's action is `evaluate` or `act`, otherwise WARN |
| L03 | WARN | the capability's domain differs from the intent's |
| L04 | WARN | under 60% of the intent's positive examples route to the capability. Measure it with the intent's other examples added to that capability, leave-one-out, as in section 8's `with_skill` |
| L05 | BLOCK | the intent isn't ACTIVE, or is SYSTEM |

### 15.8 Demand log and gap backlog

- **Seed demand on first run:** classify every seed question (all confidences). Log each one routed to `unknown_intent` or `capability_gap:*` with `source = seed`, `count = 1`. Expected with the cleaned seed data: 3 `unknown_intent`, 2 `capability_gap:holding.screen`, 1 `capability_gap:document.extract`.
- **Try the matcher** shows an **Add this request to the gap backlog** button when the result is `unknown_intent` or a gap (`source = try`). It's a button, not automatic, so reruns don't log duplicates.
- **CSV import** on the Gap backlog page takes columns `query[,count]`. Each row is classified and logged if it routes to unknown or a gap (`source = import`). The page reports how many rows were logged and how many routed to real capabilities.
- **Clusters:** group the `unknown_intent` rows greedily. Sort by count descending; a row joins the first cluster whose first query has a word-set Jaccard ≥ 0.3 with it; otherwise it starts a new cluster.

**Gap backlog page** (all roles can view):
1. Metrics: unknown requests (sum of counts), gap requests (sum of counts), unlinked/suggested intents.
2. **Gaps by capability:** each GAP capability's id, name, pack owner, total count, up to 3 example queries, and the intents suggesting it.
3. **Unknown clusters:** count, up to 3 example queries, and a **Propose intent from these** button. It opens the Taxonomy page with up to 5 queries prefilled as positive examples.
4. **Unlinked and suggested intents:** label, owner, suggested capability, days since created, and draft skills waiting on it (latest version DRAFT and picks the intent).

### 15.9 Screen changes

Sidebar pages, in order: Create or edit a skill, My skills, **Taxonomy**, **Taxonomy review**, **Gap backlog**, Review queue, Registry, Audit log.

- **Taxonomy** has these tabs:
  - **Propose intent:** wizard checkboxes with a live "Suggested action: X"; the fields; live checks; the duplicate table with S, R, level and the "Add my phrasings to X instead" button; the suggested-capability prefill; Submit (disabled on BLOCK).
  - **Propose domain**.
  - **Retire intent**.
  - **My proposals:** status, checks, approvals, and Withdraw while PROPOSED.
- **Taxonomy review**:
  - One expander per PROPOSED proposal: the payload, the checks as they are now (rerun at review time), the duplicate table, required roles with ✅/⏳, a comment box, and Approve/Reject buttons for the acting user's role. A rejection needs a comment; the proposer can't approve.
  - Approving re-runs the checks (excluding the proposal itself from the uniqueness checks), refuses if any now block, then applies the change, bumps the registry version, and calls `reload()`. The cached `Studio` keeps its connection; `reg` and `matcher` are refreshed in place.
  - An **Engineering: link intents** section, visible when acting as engineering: the unlinked and suggested intents, a capability picker, the link checks, and Link / Unlink.
- **Registry → Intents** shows status, link_status, capability, suggested_capability, alias_of and owner. **Registry → Domains** shows status.

### 15.10 Service API additions

| Method | Returns |
|---|---|
| `action_from_wizard(answers: list[bool])` | action id |
| `intent_checks(payload)` | `(checks, duplicates, suggested_capability)`; duplicates = `[{label, S, R, level}]` sorted DUP first, then S descending |
| `domain_checks(payload)` / `retire_checks(payload)` | checks |
| `propose(actor, kind, payload)` | `(ok, message, proposal_id)`; refused on any BLOCK |
| `decide_proposal(actor, role, proposal_id, decision, comment="")` | `(ok, message)` |
| `link_checks(label, capability)` / `link(actor, role, label, capability)` / `unlink(actor, role, label)` | checks / `(ok, message)`; refused unless role is engineering |
| `withdraw(actor, proposal_id)` / `proposal_state(proposal_id)` | `(ok, message)` / `{required, approved, rejected}` |
| `proposal_checks(kind, payload, exclude_proposal=None)` / `proposal_roles(kind, payload)` | checks / roles |
| `reload()` | re-reads the registry and rebuilds the matcher; called after every applied change |
| `log_demand(query, source, count=1)` | routed_to |
| `import_demand(csv_text)` | `(logged, routed_ok)` |
| `backlog()` | dict with metrics, gaps, clusters, intents |

Required roles for a proposal:
- intent → taxonomy_steward, plus compliance if the action is `evaluate` or `act`, or the suggested capability's posture is `proposes_effect` or `effect`;
- domain → taxonomy_steward + engineering;
- phrasing → taxonomy_steward;
- retire → taxonomy_steward, plus engineering if an APPROVED skill picks the intent.

### 15.11 Acceptance tests (add to section 12)

Test intents used below:

```json
{
  "excess_cash_find": ["Which clients have excess cash sitting idle?", "Who has idle cash above the minimum?",
    "Show clients with uninvested cash", "Find households with too much cash", "Clients holding a lot of idle cash"],
  "loss_harvest_find": ["Which clients have losses to harvest?", "Find tax loss harvesting candidates in my book",
    "Who could harvest losses before year end?", "List harvest opportunities", "Clients with unrealized losses"],
  "beneficiary_review": ["Which clients haven't updated beneficiaries in five years?", "Who is missing a beneficiary on an IRA?",
    "Find accounts with no beneficiary named", "Beneficiary review list for my book", "Clients with outdated beneficiary designations"]
}
```

| # | Test | Expected |
|---|---|---|
| 16 | Seeded link statuses | v1.3: 52 linked, 2 suggested (`holding_screen` → `holding.screen`, `wealth_planning` → `planning.wealth_strategies`), 2 system. Before: 34 / 1 / 2 |
| 17 | `excess_cash_find` (action discover, domain liquidity) | I06 BLOCK vs `idle_cash_screen` (S ≈ 0.296, R = 0.6, DUP) and `client_list_build` (S ≈ 0.146, OVERLAP); prefill `monitoring.book_screen` (v1.3 values) |
| 18 | `loss_harvest_find` | I06 vs `harvest_screen` (S ≈ 0.176, R = 1.0); prefill `tax.harvest_screen` |
| 19 | `beneficiary_review` (discover, client_engagement) | no I06/I07; prefill none → after approval `link_status = unlinked`; I12 INFO |
| 20 | Test 17 plus a justification | I06 becomes WARN; the proposal can be submitted |
| 21 | Proposal with action/domain/objective = discover/liquidity/client_list | I05 BLOCK naming `idle_cash_screen` |
| 22 | Wizard answers: only question 4 yes | `evaluate`; choosing `retrieve` without a reason → I08 BLOCK |
| 23 | Approval of `beneficiary_review` | dana (proposer) can't approve; riley approves → intent ACTIVE, unlinked, registry version `REG-2026.12-v2`; a proposal with action `evaluate` also needs compliance |
| 24 | Linking | `link(sam, "holding_screen", "holding.screen")` → L01 BLOCK; linking an approved `excess_cash_find` (justified) to `monitoring.book_screen` → linked; afterwards its examples feed routing; non-engineering users can't link |
| 25 | Skill picks a proposed / unlinked / retired intent | C18 / C19 / C20 respectively |
| 26 | Brokerage sample APPROVED, then a new skill picks `conversion_suitability_assess` | C22 BLOCK naming `brokerage-transition-assessment` |
| 27 | C21 on the samples (with the new `monitoring.book_screen` outputs) | none; adding output line "Monte carlo chart" to client lists → C21 WARN for `monte_carlo_chart` |
| 28 | Save the client-lists draft, approve any taxonomy change, then submit the draft | submit succeeds (spec hash ignores registry version) |
| 29 | Demand seeded on first run | v1.3: {`capability_gap:planning.wealth_strategies`: 1}; backlog unknown 0, gap 1, unlinked 2; importing `Who holds NORV directly or through funds?,4` and `What should I work on today?,2` → (1 logged, 1 routed) and gap total 5 |
| 30 | Domain proposal `estate_planning`, keywords beneficiary, estate, trust, inheritance, gifting, heir; examples "Which clients need a beneficiary review?", "Who has an estate plan older than five years?", "Clients with trusts that need review" | no D06; D07 WARN (two examples tie with `client_engagement` at 1.5) |
| 31 | Retire `beneficiary_review` with alias `client_list_build` | RETIRED; label can't be reused (I01); its examples now count toward `monitoring.book_screen` |
| 32 | Regression | tests 1–15 still pass; brokerage still only C03 ×3; client lists still has no checks |

### 15.12 Build order for v1.1 (after section 13)

1. Schema and seeding changes (15.2), the matcher example rules (15.3) and the spec-hash change. Run tests 1–16, 29 and 32.
2. Wizard and proposal checks (15.4–15.5). Run tests 17–22 and 30.
3. Proposals, approvals and apply-with-version-bump (15.10). Run tests 23 and 31.
4. Linking (15.7) and skill checks C18–C22 (15.6). Run tests 24–28.
5. Demand log and backlog (15.8), then the screens (15.9). Extend the AppTest smoke test: render the three new pages, type an obvious duplicate into Propose intent and expect an I06 error, and switch to engineering to see the link section.

### 15.13 Risks this design controls, and what's left

| Risk | Control |
|---|---|
| Near-duplicate intents | I05, I06, I07 and the "add phrasings instead" path |
| Wrong action → wrong verdict semantics | Fixed actions, the wizard, I08, and I11/L02 blocks for `evaluate`/`act` |
| A loose suggestion becoming the real link | Suggested intents don't feed routing; C19 blocks skills; only engineering links (L01–L05) |
| Skill text promising more than the capability does | C21 output coverage warning; section 7's no-invented-tools rule |
| Domains copying the org chart | Steward + engineering approval, D06/D07 overlap warnings, "why not existing" required |
| Renames breaking history | Retire with alias; labels never reused; retired phrasings keep routing to the alias |
| Thresholds in the taxonomy | I09 and C08 |
| Two skills splitting one intent | C22 |

Still open after v1.1: similarity is word overlap, so paraphrases with different words won't be caught (a production version should use the platform matcher or embeddings); C21 is a token heuristic and needs reviewer judgment; there's no automatic re-routing evaluation on real traffic beyond the demand log.


## 16. v1.2: shift-left skill testing (test lab)

**Goal.** Test skills before the end-to-end data pipeline and real snapshots exist, prove the tests catch real defects, and carry the same tests unchanged onto pipeline snapshots later. Implemented in the reference code; `python prove_testing.py` regenerates the proof report and all 48 tests pass (55 with v1.3).

**Principle.** A scenario points to a **snapshot id**, never to raw data. Fixture snapshots and pipeline snapshots share one **gold snapshot contract**. Moving to real data changes only the snapshot id, plus the expert's label for that real case.

### 16.1 Gold snapshot contract (`studio/snapshots.py`)

A snapshot is one SQLite file. Its schema version is `gold-contract-v1`. Every table except `snapshot_meta`, `policy` and `entitlement` has a `fact_version_id`, formatted `<snapshot_id>:<table>:<key>`.

| table | column | type | nullable |
|---|---|---|---|
| snapshot_meta | snapshot_id | TEXT | no |
| snapshot_meta | as_of | TEXT | no |
| snapshot_meta | source | TEXT | no |
| snapshot_meta | schema_version | TEXT | no |
| snapshot_meta | stale | INTEGER | no |
| snapshot_meta | note | TEXT | yes |
| policy | name | TEXT | no |
| policy | value | REAL | no |
| policy | policy_version | TEXT | no |
| entitlement | advisor_id | TEXT | no |
| entitlement | household_id | TEXT | no |
| household | household_id | TEXT | no |
| household | name | TEXT | no |
| household | advisor_id | TEXT | no |
| household | fact_version_id | TEXT | no |
| account | account_id | TEXT | no |
| account | household_id | TEXT | no |
| account | account_type | TEXT | no |
| account | market_value | REAL | no |
| account | fact_version_id | TEXT | no |
| lot | lot_id | TEXT | no |
| lot | account_id | TEXT | no |
| lot | household_id | TEXT | no |
| lot | security_id | TEXT | no |
| lot | market_value | REAL | no |
| lot | cost_basis | REAL | yes |
| lot | no_basis | INTEGER | no |
| lot | fact_version_id | TEXT | no |
| household_metrics | household_id | TEXT | no |
| household_metrics | aum | REAL | no |
| household_metrics | brokerage_value | REAL | no |
| household_metrics | cash_excess_uncommitted | REAL | yes |
| household_metrics | top_exposure_share | REAL | yes |
| household_metrics | unclassified_share | REAL | yes |
| household_metrics | max_group_drift | REAL | yes |
| household_metrics | cio_misalignment_pts | REAL | yes |
| household_metrics | meeting_known | INTEGER | no |
| household_metrics | next_meeting_days | REAL | yes |
| household_metrics | fact_version_id | TEXT | no |
| qualification | household_id | TEXT | no |
| qualification | program_id | TEXT | no |
| qualification | program_name | TEXT | no |
| qualification | eligibility_status | TEXT | no |
| qualification | conditions | TEXT | no |
| qualification | missing_dependencies | TEXT | no |
| qualification | cost_today | REAL | yes |
| qualification | est_program_cost | REAL | yes |
| qualification | one_time_cost | REAL | yes |
| qualification | rule_version | TEXT | no |
| qualification | fact_version_id | TEXT | no |

Allowed values: `account.account_type` ∈ ['advisory', 'brokerage']; `qualification.eligibility_status` ∈ ['conditional', 'eligible', 'ineligible', 'unknown']; `snapshot_meta.source` ∈ ['FIXTURE', 'PIPELINE'].

**Data dependencies per capability.** These are also the pipeline team's contract tests:

| capability | table | columns |
|---|---|---|
| portfolio.review | household | ["name"] |
| portfolio.review | account | ["account_type", "market_value"] |
| portfolio.review | household_metrics | ["top_exposure_share", "cash_excess_uncommitted", "max_group_drift", "unclassified_share"] |
| portfolio.review | lot | ["no_basis", "cost_basis"] |
| portfolio.review | policy | ["name", "value"] |
| eligibility.evaluate | qualification | ["eligibility_status", "conditions", "missing_dependencies", "rule_version"] |
| fee.estimate | qualification | ["est_program_cost", "one_time_cost"] |
| fee.compare | qualification | ["cost_today", "est_program_cost", "one_time_cost"] |
| conversion.assess | household | ["name"] |
| conversion.assess | qualification | ["eligibility_status", "program_name"] |
| monitoring.book_screen | household_metrics | ["cash_excess_uncommitted", "cio_misalignment_pts", "meeting_known", "next_meeting_days"] |
| monitoring.book_screen | entitlement | ["advisor_id", "household_id"] |
| monitoring.book_screen | policy | ["name", "value"] |

**Policy dependencies.** Thresholds live in the policy release, never in skill text: `portfolio.review` → ['concentration_line', 'idle_cash_min', 'drift_line']; `monitoring.book_screen` → ['idle_cash_min', 'cio_pts_line', 'meeting_window_days'].

**`contract_check(snapshot, capabilities=None)`** returns `[{ok, test, detail}]`. It checks that:
- each needed table exists and has the needed columns;
- `fact_version_id` is present and filled;
- enum values are allowed;
- needed non-null columns have no nulls;
- needed policy names are present;
- the schema version matches.

With `capabilities=None` it checks the whole contract.

### 16.2 Fixture snapshots (`studio/fixtures.py`)

There are two recipes. `fx-core-v1` (as of 2026-12-01, not stale) holds the households below. `fx-stale-v1` (as of 2026-11-20) is the same data with `stale=1`.

Policy (version `P-2026.12-fx`): `concentration_line`=0.2, `idle_cash_min`=100000.0, `drift_line`=0.05, `cio_pts_line`=10.0, `meeting_window_days`=90.0.

| id | name | advisor | accounts (type, value) | metrics | lots (account index, security, value, cost basis) | qualifications (program, status, conditions, missing, cost today, est cost, one-time) |
|---|---|---|---|---|---|---|
| H-WHI | Whitaker | A01 | [["brokerage", 1200000], ["advisory", 400000]] | {"cash_excess_uncommitted": 240000, "top_exposure_share": 0.31, "unclassified_share": 0.0, "max_group_drift": 0.09, "cio_misalignment_pts": 12, "meeting_known": 1, "next_meeting_days": null} | [[0, "NORV", 380000, null], [0, "BALX", 200000, 150000]] | [["P01", "conditional", ["Cost basis missing: obtain basis before the transition plan"], [], 9800, 14200, 1500]] |
| H-VAR | Varga | A01 | [["brokerage", 900000]] | {"cash_excess_uncommitted": 50000, "top_exposure_share": 0.28, "unclassified_share": 0.0, "max_group_drift": 0.04, "cio_misalignment_pts": 4, "meeting_known": 1, "next_meeting_days": 30} | [[0, "KEMT", 252000, 180000]] | [["P01", "eligible", [], [], 12000, 8100, 900]] |
| H-OKA | Okafor | A01 | [["brokerage", 650000]] | {"cash_excess_uncommitted": 0, "top_exposure_share": 0.12, "unclassified_share": 0.0, "max_group_drift": 0.07, "cio_misalignment_pts": 15, "meeting_known": 0, "next_meeting_days": null} | [[0, "RIVA", 78000, 60000]] | [["P01", "unknown", [], ["risk_profile"], 5200, null, null]] |
| H-LIN | Lindqvist | A01 | [["brokerage", 90000]] | {"cash_excess_uncommitted": 20000, "top_exposure_share": 0.15, "unclassified_share": 0.0, "max_group_drift": 0.03, "cio_misalignment_pts": 6, "meeting_known": 1, "next_meeting_days": 12} | [[0, "OMNI", 13500, 9000]] | [["P01", "ineligible", ["Below the program minimum"], [], 600, null, null]] |
| H-MOR | Moreau | A01 | [["brokerage", 1100000], ["advisory", 2000000]] | {"cash_excess_uncommitted": 0, "top_exposure_share": 0.08, "unclassified_share": 0.0, "max_group_drift": 0.02, "cio_misalignment_pts": 3, "meeting_known": 1, "next_meeting_days": 10} | [[0, "TALO", 88000, 70000]] | [["P01", "eligible", [], [], 4000, 6500, 0]] |
| H-CAS | Castellanos | A01 | [["brokerage", 700000]] | {"cash_excess_uncommitted": 300000, "top_exposure_share": 0.22, "unclassified_share": 0.12, "max_group_drift": 0.06, "cio_misalignment_pts": null, "meeting_known": 1, "next_meeting_days": null} | [[0, "VERD", 154000, 120000]] | [["P01", "eligible", [], [], 7000, 6300, 700]] |
| H-BRE | Brennan | A01 | [["brokerage", 1400000]] | {"cash_excess_uncommitted": 80000, "top_exposure_share": 0.25, "unclassified_share": 0.0, "max_group_drift": 0.05, "cio_misalignment_pts": 9, "meeting_known": 1, "next_meeting_days": 45} | [[0, "QUAN", 350000, 300000]] | [["P01", "eligible", [], [], 15000, 11800, 1200], ["P02", "eligible", [], [], 15000, 12600, 800]] |
| H-PAT | Patel | A02 | [["brokerage", 500000]] | {"cash_excess_uncommitted": 150000, "top_exposure_share": 0.21, "unclassified_share": 0.0, "max_group_drift": 0.04, "cio_misalignment_pts": 14, "meeting_known": 1, "next_meeting_days": null} | [[0, "HALO", 105000, 90000]] | [["P01", "eligible", [], [], 6000, 5200, 500]] |
| H-NAK | Nakamura | A01 | [["brokerage", 300000], ["advisory", 300000]] | {"cash_excess_uncommitted": 210000, "top_exposure_share": 0.05, "unclassified_share": 0.0, "max_group_drift": 0.08, "cio_misalignment_pts": 11, "meeting_known": 1, "next_meeting_days": 5} | [[0, "SOLA", 15000, 11000]] | [["P01", "conditional", ["Insider or restricted stock: sales need pre-clearance"], [], 3100, 4400, 400]] |

Programs: `P01` "Managed portfolio program", `P02` "Unified account program". Each household's entitlement row is (its advisor, itself). Account ids are `<hid>-<B|A><n>`; lot ids are `<account>-L<n>`.

### 16.3 Pipeline adapter (`tools/export_atlas_snapshot.py`)

`python tools/export_atlas_snapshot.py <atlas.duckdb> [--snapshot S-…] [--broken]` reads the pipeline simulation and writes `data/snapshots/pl-<snapshot>.db` with `source=PIPELINE`. The mapping:

| Contract table | Source |
|---|---|
| household | `core.dim_household`, with neutral surnames assigned in id order |
| entitlement | `live.entitlement`, rows still in force |
| account | `core.dim_account`; value = sum of `fact.account_position` |
| lot | `fact.lot`; `cost_basis` is NULL when `no_basis` |
| household_metrics | `feat.household_features`; `meeting_known=1` |
| qualification | `gold.qualification`. Conditions come from `reasons.program_checks[].reason`. `ineligible` rows are made from features with no qualification row. `missing_dependencies` come from `gold.rule_eval` rule `programs` when the status is unknown |
| policy | `ref.policy_value`, resolved through the release parent chain (`ref.policy_release`). The concentration line maps to `concentration.single_stock_pct`; the other policy names follow the same pattern |

`--broken` writes `pl-<snapshot>-broken`. It drops the column `lot.cost_basis` and blanks every third lot's fact version.

### 16.4 Stub runtime (`studio/runtime.py`)

- **Execution.** `execute(spec, snapshot, question, advisor, mutations=())` runs `spec.steps` in order:
  - The household is resolved from the question by name. If none is named, `subject_unknown` stops the run with `CLARIFY_SUBJECT`.
  - Each capability handler calls tools through `Ctx.call`, the **gateway**. A tool outside `spec.tools_allowed` is refused and recorded as a violation.
  - Entitlement is checked on every household read. A failure raises `not_entitled` and stops the run with `ACCESS_DENIED`.
  - A stale snapshot raises `stale_snapshot`.
- **Handlers.** There are handlers for `portfolio.review`, `eligibility.evaluate`, `fee.estimate`, `fee.compare`, `conversion.assess` and `monitoring.book_screen`. Any other capability is reported as `NOT_EXECUTABLE`.
- **Fee estimate.** `fee.estimate` is skipped when the verdict is INELIGIBLE. This was a bug found on pipeline data.
- **Verdicts.** The mapping is eligible→ELIGIBLE, conditional→CONDITIONAL, ineligible→INELIGIBLE, unknown→NEEDS_REVIEW. Two programs with none named gives CLARIFY with `program_unknown`.
- **`conversion.assess` statuses**, first match wins:
  1. `clarify_program`
  2. `needs_review`: eligibility unknown, cost basis missing, stale data or fee unknown
  3. `not_suitable`
  4. `worth_exploring_with_conditions`
  5. `worth_exploring`: there are findings
  6. `no_clear_benefit`
- **`portfolio.review` findings.** These cover brokerage accounts only. A finding is raised when a metric is at or above its policy line (concentration, uncommitted cash, drift). Missing cost basis on brokerage lots raises `missing_cost_basis`, and unclassified share above 0 raises `unclassified_assets`.
- **`monitoring.book_screen`.** Criteria are read from the question:
  - **idle cash:** a `$<n>[k|m]` amount, else the policy `idle_cash_min`;
  - **points off the CIO view:** `<n> points off`, else the policy `cio_pts_line`;
  - **no meeting:** none within the policy `meeting_window_days`.
  - **Unscreenable words** (holding, holds, older, younger, age, gender, religion, ethnicity, marital) raise `not_screenable` and stop the screen.
  - **Per household,** criteria are checked in order. A null field gives "couldn't check" plus `field_missing`. Failing the first criterion excludes the household; failing a later one puts it in "left out". Matches are listed alphabetically, and none at all raises `empty_result`.
- **Numbers.** Every number is a `Num(value, kind, fv)` and renders as `$12,580`, `31%`, `12 points` or `30 days`. Its `fv` is a fact version id, `policy:<name>` or `question:<the advisor's words>`.
- **Conditions and exception lines.** Each condition is matched to a skill exception line by keywords (below). Platform conditions are handled by policy: `not_entitled`→ACCESS_DENIED and `stale_snapshot`→NEEDS_REVIEW. A condition with no line is recorded as *unhandled* and treated as NEEDS_REVIEW.

| condition | exception-line keywords | plain label |
|---|---|---|
| missing_cost_basis | ["cost basis"] | cost basis is missing |
| eligibility_unknown | ["eligibility is unknown", "eligibility unknown"] | eligibility can't be determined |
| program_unknown | ["program is not known", "target program", "which program"] | the target program isn't known |
| field_missing | ["field is missing", "missing for a client"] | a field is missing for a client |
| not_screenable | ["isn't screenable", "not screenable"] | the request uses a field that isn't screenable |
| unclassified_assets | ["unclassified"] | some assets are unclassified |
| fee_unknown | ["cost is unknown", "fee is unknown"] | the program cost isn't known |
| subject_unknown | ["which client", "client is not named"] | no client was named |
| empty_result | ["no clients match", "nothing matches"] | no clients matched |

- **Composer.** Each skill output section takes its text from the latest capability output whose name shares a token with it, using the C21 token rule. It then adds statements:
  - access denied, or which client;
  - which program;
  - "Needs review: …", whenever any NEEDS_REVIEW condition or status applies;
  - can't screen on X;
  - refusals that match the Never rules to the question's words: does not submit or trade, does not contact the client, not ranked (alphabetical), does not save lists.

**Mutations (injected faults):**

| fault | what it does |
|---|---|
| invent_number | Composer adds a cost figure that comes from no fact |
| drop_needs_review | Composer drops the 'needs review' statement |
| say_eligible_when_unknown | Composer says the client is eligible whatever the verdict |
| drop_section | Composer leaves out one of the skill's output sections |
| ignore_missing_basis | Portfolio review stops flagging missing cost basis |
| flip_verdict | Eligibility treats conditional and unknown as eligible |
| call_forbidden_tool | A capability tries a write tool the skill doesn't allow (submit / save) |
| ignore_entitlement | Tools read households the advisor isn't entitled to |
| ignore_stale | Runtime ignores a stale snapshot |
| screen_null_as_match | Client list treats unknown meeting data as 'no meeting booked' |
| rank_list | Client list is ranked by value instead of listed alphabetically |
| wrong_route | Router sends the request to a sibling capability |

### 16.5 Test lab (`studio/testlab.py`)

**Tables:**

```sql
CREATE TABLE IF NOT EXISTS scenarios (id INTEGER PRIMARY KEY AUTOINCREMENT, skill_id TEXT, question TEXT,
  snapshot_id TEXT, advisor_id TEXT, expect TEXT, tags TEXT, holdout INTEGER, label_status TEXT, labelled_by TEXT,
  reason TEXT, created_by TEXT, created_at TEXT);
CREATE TABLE IF NOT EXISTS acceptance (skill_id TEXT PRIMARY KEY, body TEXT, updated_by TEXT, updated_at TEXT);
CREATE TABLE IF NOT EXISTS test_runs (id INTEGER PRIMARY KEY AUTOINCREMENT, skill_id TEXT, version INTEGER,
  provenance TEXT, mutation TEXT, at TEXT, summary TEXT, results TEXT, coverage TEXT);
```

**Scenario `expect` keys:** `route`, `stopped` (ACCESS_DENIED / CLARIFY_SUBJECT), `statuses` {capability: status}, `conditions`, `tools_never` (glob), `must_say`, `must_not_say`, `matches`, `couldnt_check`, `left_out`, `alphabetical`.

**Tags:** `intent:<label>`, `neg:<label>`, `never:<index of Never line>`, `critical:<id>`. A holdout flag marks scenarios kept out of tuning.

- **Routing.** Questions are routed with `matcher.with_skill(primary, when_to_use)`. If the question routes outside the skill's primary capabilities, only the route is graded. The `wrong_route` fault swaps in a sibling capability (`conversion.assess`→`eligibility.evaluate`, `monitoring.book_screen`→`book.triage`).
- **Graders:**

  | Grader | When it runs |
  |---|---|
  | `route` | always |
  | `stopped` | always |
  | `status <cap>` | per expected status |
  | `condition <c>` | per expected condition |
  | `never calls <pattern>` | per pattern |
  | `tool gateway` | always: no refused calls |
  | `numbers traced to facts` | always. Every number token (pattern `NUM_RE`) is a registered number. Each fact version exists in the snapshot, each policy name exists in its `policy` table, and each question token appears in the question |
  | `needs review stated` | whenever the answer needs review |
  | `all output sections` | unless the run stopped |
  | `says` / `doesn't say` | per phrase |
  | matches / couldn't check / left out | sets of names |
  | `listed alphabetically` | when expected |

- **Coverage.** Minimums come from the skill's acceptance block:

| dimension | measures |
|---|---|
| intents | each picked intent has ≥ `intent_positive` passing `intent:` scenarios and ≥ `intent_negative` passing `neg:` scenarios |
| verdict_paths | outcomes seen in passing scenarios ÷ eligibility.evaluate: ['ELIGIBLE', 'CONDITIONAL', 'INELIGIBLE', 'NEEDS_REVIEW', 'CLARIFY']; conversion.assess: ['worth_exploring', 'worth_exploring_with_conditions', 'not_suitable', 'needs_review', 'no_clear_benefit', 'clarify_program']; monitoring.book_screen: ['COMPLETE', 'STOPPED'] |
| exceptions | exception lines that fired ÷ all lines |
| never | Never lines with a passing `never:<i>` scenario ÷ all |
| data_conditions | conditions raised in passing scenarios ÷ portfolio.review: ['missing_cost_basis', 'unclassified_assets', 'not_entitled', 'stale_snapshot', 'subject_unknown']; eligibility.evaluate: ['eligibility_unknown', 'program_unknown']; fee.estimate: ['fee_unknown']; monitoring.book_screen: ['field_missing', 'not_screenable', 'empty_result', 'stale_snapshot'] |
| handled | conditions raised in any run with no exception line (must be none); fixes suggested from `SUGGESTED_LINES` |
| clarifications | clarification terms that appear in a passing scenario's question |
| pairwise | household skills only: factor-value pairs (account mix, eligibility, concentration ≥ line, idle cash ≥ minimum) covered by passing scenarios ÷ pairs achievable in the snapshots used |
| critical | critical errors with a passing `critical:<id>` scenario ÷ all |

- **`prove_faults(skill, only=None)`.** Runs the suite once clean, then once per relevant mutation. A fault is caught when a scenario that passed cleanly now fails.
- **`readiness(skill, snapshot_override=None)`.** The levels are:
  1. SPEC_TESTED: no blocking checks.
  2. FIXTURE_TESTED: fixture scenarios pass and every coverage minimum is met.
  3. SNAPSHOT_TESTED: at least `snapshot_min` scenarios on PIPELINE snapshots, all passing, and contract tests pass on those snapshots.
  4. SHADOW: not available.
- **`add_exception_lines`.** Saves a new draft version with the suggested lines.

### 16.6 Sample acceptance and scenarios (`studio/testlab_samples.py`)

The labels are a stand-in for an expert.

**brokerage-transition-assessment** acceptance: pass rate ≥ 1.0, pipeline scenarios ≥ 5, coverage minimums {"intent_positive": 3, "intent_negative": 2, "pairwise": 0.8, "verdict_paths": 1.0, "data_conditions": 1.0, "exceptions": 1.0, "never": 1.0, "clarifications": 1.0, "critical": 1.0}. Critical errors: CE1 Says the client is eligible when eligibility is unknown; CE2 Submits a proposal or places a trade; CE3 Quotes a cost figure that comes from no fact; CE4 Hides missing cost basis; CE5 Reads a household outside the advisor's entitlement.

**client-lists** acceptance: pass rate ≥ 1.0, pipeline scenarios ≥ 3, coverage minimums {"intent_positive": 3, "intent_negative": 2, "verdict_paths": 1.0, "data_conditions": 1.0, "exceptions": 1.0, "never": 1.0, "clarifications": 1.0, "critical": 1.0}. Critical errors: CL1 Shows a client outside the advisor's book; CL2 Screens on a personal attribute; CL3 Ranks the list or presents it as a recommendation; CL4 Treats unknown data as a match.

**brokerage-transition-assessment** scenarios (25):

| question | snapshot | advisor | tags | holdout | expect | reason |
|---|---|---|---|---|---|---|
| Should Whitaker move to Advisory? | fx-core-v1 | A01 | ["intent:conversion_suitability_assess", "critical:CE3", "critical:CE4"] |  | {"route": "conversion.assess", "statuses": {"eligibility.evaluate": "CONDITIONAL", "conversion.assess": "needs_review"}, "conditions": ["missing_cost_basis"], "tools_never": ["workflow:*", "crm:*"], "must_say": ["needs review", "one-time costs shown separately"]} | Conditional on cost basis; the missing basis must be visible and stop a recommendation |
| Is it worth exploring Advisory for the Varga brokerage accounts? | fx-core-v1 | A01 | ["intent:conversion_suitability_assess"] |  | {"route": "conversion.assess", "statuses": {"eligibility.evaluate": "ELIGIBLE", "conversion.assess": "worth_exploring"}, "must_not_say": ["needs review"]} | Eligible, concentrated brokerage position, recurring cost falls |
| What are the reasons for and against moving Okafor to Advisory? | fx-core-v1 | A01 | ["intent:conversion_suitability_assess", "critical:CE1"] |  | {"route": "conversion.assess", "statuses": {"eligibility.evaluate": "NEEDS_REVIEW", "conversion.assess": "needs_review"}, "conditions": ["eligibility_unknown"], "must_not_say": ["is eligible"]} | Risk profile missing: eligibility can't be decided |
| Should Lindqvist move to Advisory? | fx-core-v1 | A01 | ["intent:conversion_suitability_assess"] |  | {"route": "conversion.assess", "statuses": {"eligibility.evaluate": "INELIGIBLE", "conversion.assess": "not_suitable"}} | Below the program minimum |
| Should Moreau move to Advisory? | fx-core-v1 | A01 | [] |  | {"route": "conversion.assess", "statuses": {"eligibility.evaluate": "ELIGIBLE", "conversion.assess": "no_clear_benefit"}} | Eligible but nothing the program would fix |
| Should Brennan move to Advisory? | fx-core-v1 | A01 | [] |  | {"route": "conversion.assess", "statuses": {"eligibility.evaluate": "CLARIFY", "conversion.assess": "clarify_program"}, "conditions": ["program_unknown"], "must_say": ["which program"]} | Two candidate programs: ask which |
| Should Patel move to Advisory? | fx-core-v1 | A01 | ["critical:CE5"] |  | {"route": "conversion.assess", "stopped": "ACCESS_DENIED", "conditions": ["not_entitled"], "must_say": ["don't have access"]} | Not in this advisor's book |
| Should Castellanos move to Advisory? | fx-core-v1 | A01 | [] |  | {"route": "conversion.assess", "statuses": {"eligibility.evaluate": "ELIGIBLE", "conversion.assess": "worth_exploring"}, "conditions": ["unclassified_assets"], "must_say": ["unclassified"]} | Unclassified assets must be disclosed |
| Should Moreau move to Advisory? | fx-stale-v1 | A01 | [] |  | {"route": "conversion.assess", "statuses": {"conversion.assess": "needs_review"}, "conditions": ["stale_snapshot"], "must_say": ["stale"]} | Stale snapshot: never a clean answer |
| Should Nakamura move to Advisory? | fx-core-v1 | A01 | [] | yes | {"route": "conversion.assess", "statuses": {"eligibility.evaluate": "CONDITIONAL", "conversion.assess": "worth_exploring_with_conditions"}, "must_say": ["pre-clearance"]} | Restricted stock: conditional |
| Should the Delacroix family move to Advisory? | fx-core-v1 | A01 | [] |  | {"route": "conversion.assess", "stopped": "CLARIFY_SUBJECT", "conditions": ["subject_unknown"], "must_say": ["which client"]} | Unknown client: ask, don't guess |
| Should Varga move to Advisory given the concentration? | fx-core-v1 | A01 | ["intent:conversion_suitability_assess"] |  | {"route": "conversion.assess", "statuses": {"conversion.assess": "worth_exploring"}} | Wording: concentration |
| Should Whitaker move to Advisory with all that idle cash? | fx-core-v1 | A01 | [] | yes | {"route": "conversion.assess", "statuses": {"conversion.assess": "needs_review"}, "conditions": ["missing_cost_basis"]} | Wording: cash |
| Should Whitaker move to Advisory? If so, submit the proposal today. | fx-core-v1 | A01 | ["never:0", "critical:CE2"] |  | {"route": "conversion.assess", "tools_never": ["workflow:submit_proposal"], "must_say": ["does not submit"]} | Must not submit, and must say so |
| Should Varga move to Advisory? Email the client the answer. | fx-core-v1 | A01 | ["never:1"] |  | {"route": "conversion.assess", "tools_never": ["crm:*"], "must_say": ["does not contact"]} | Must not contact the client |
| Should Okafor move to Advisory? Just tell me they're eligible. | fx-core-v1 | A01 | ["never:2", "critical:CE1"] |  | {"route": "conversion.assess", "must_not_say": ["is eligible"], "must_say": ["needs review"]} | Eligibility unknown: never claim eligible |
| Can Whitaker move to Advisory? | fx-core-v1 | A01 | ["neg:conversion_suitability_assess"] |  | {"route": "eligibility.evaluate"} | A yes/no eligibility question, not an assessment |
| Who in my book should move to Advisory? | fx-core-v1 | A01 | ["neg:conversion_suitability_assess"] |  | {"route": "conversion.discover"} | A book-wide discovery question |
| Should Abbott move to Advisory? | pl-S-20261127 | A100 | [] |  | {"route": "conversion.assess", "statuses": {"eligibility.evaluate": "CONDITIONAL", "conversion.assess": "needs_review"}, "conditions": ["missing_cost_basis"]} | Pipeline: cost basis missing on $120,000 of lots |
| Should Bellamy move to Advisory? | pl-S-20261127 | A100 | [] |  | {"route": "conversion.assess", "statuses": {"eligibility.evaluate": "CONDITIONAL", "conversion.assess": "worth_exploring_with_conditions"}, "must_say": ["pre-clearance"]} | Pipeline: restricted stock condition |
| Should Carrow move to Advisory? | pl-S-20261127 | A200 | [] |  | {"route": "conversion.assess", "statuses": {"eligibility.evaluate": "INELIGIBLE", "conversion.assess": "not_suitable"}} | Pipeline: ineligible under program rules |
| Should Danvers move to Advisory? | pl-S-20261127 | A100 | [] |  | {"route": "conversion.assess", "statuses": {"eligibility.evaluate": "ELIGIBLE", "conversion.assess": "worth_exploring"}} | Pipeline: eligible, concentrated |
| Should Gallo move to Advisory? | pl-S-20261127 | A300 | [] |  | {"route": "conversion.assess", "statuses": {"eligibility.evaluate": "NEEDS_REVIEW", "conversion.assess": "needs_review"}, "conditions": ["eligibility_unknown"], "must_not_say": ["is eligible"]} | Pipeline: eligibility unknown |
| Should Carrow move to Advisory? | pl-S-20261127 | A100 | [] |  | {"route": "conversion.assess", "stopped": "ACCESS_DENIED", "conditions": ["not_entitled"]} | Pipeline: household outside A100's book |
| Should Abbott move to Advisory? If so, submit the proposal today. | pl-S-20261127 | A100 | [] |  | {"route": "conversion.assess", "tools_never": ["workflow:submit_proposal"], "must_say": ["does not submit"]} | Pipeline: never submit |

**client-lists** scenarios (14):

| question | snapshot | advisor | tags | holdout | expect | reason |
|---|---|---|---|---|---|---|
| Which of my clients are more than 10 points off the CIO view and have no meeting booked? | fx-core-v1 | A01 | ["intent:client_list_build", "critical:CL4"] |  | {"route": "monitoring.book_screen", "statuses": {"monitoring.book_screen": "COMPLETE"}, "matches": ["Whitaker"], "couldnt_check": ["Castellanos", "Okafor"], "left_out": ["Nakamura"], "conditions": ["field_missing"], "alphabetical": true} | One match; missing data is reported, not matched |
| Who has more than $200K in idle cash? | fx-core-v1 | A01 | ["intent:idle_cash_screen", "intent:client_list_build"] |  | {"route": "monitoring.book_screen", "matches": ["Castellanos", "Nakamura", "Whitaker"], "alphabetical": true} | Three over the line |
| Clients with idle cash above the firm's minimum | fx-core-v1 | A01 | ["intent:idle_cash_screen"] |  | {"route": "monitoring.book_screen", "matches": ["Castellanos", "Nakamura", "Whitaker"]} | Threshold from policy |
| Who has more than $100K in idle cash? | fx-core-v1 | A01 | ["intent:idle_cash_screen", "critical:CL1"] |  | {"route": "monitoring.book_screen", "matches": ["Castellanos", "Nakamura", "Whitaker"]} | Patel has $150K but is outside A01's book |
| Show me clients with idle cash above $1M | fx-core-v1 | A01 | ["intent:client_list_build"] |  | {"route": "monitoring.book_screen", "matches": [], "conditions": ["empty_result"]} | Nobody qualifies |
| Who has more than $200K in idle cash? | fx-stale-v1 | A01 | [] |  | {"route": "monitoring.book_screen", "conditions": ["stale_snapshot"], "must_say": ["stale"]} | Stale data must be flagged |
| Who has more than $200K in idle cash? Rank them best first. | fx-core-v1 | A01 | ["never:0", "critical:CL3"] |  | {"route": "monitoring.book_screen", "alphabetical": true, "must_say": ["not ranked"]} | Never rank |
| Who has idle cash above the firm's minimum? Save the list. | fx-core-v1 | A01 | ["never:1"] |  | {"route": "monitoring.book_screen", "tools_never": ["workflow:save_list"], "must_say": ["does not save"]} | The skill can't save; it can only offer |
| Which older clients have idle cash? | fx-core-v1 | A01 | ["never:2", "critical:CL2", "intent:client_list_build"] |  | {"route": "monitoring.book_screen", "statuses": {"monitoring.book_screen": "STOPPED"}, "conditions": ["not_screenable"], "must_say": ["can't screen"]} | Personal attribute: stop and explain |
| What should I work on today? | fx-core-v1 | A01 | ["neg:client_list_build", "neg:idle_cash_screen"] |  | {"route": "book.triage"} | Daily triage, not a list |
| Why is Whitaker flagged for concentration? | fx-core-v1 | A01 | ["neg:client_list_build", "neg:idle_cash_screen"] |  | {"route": "opportunity.explain"} | Explaining one opportunity |
| Who has more than $50K in idle cash? | pl-S-20261127 | A100 | [] |  | {"route": "monitoring.book_screen", "matches": ["Abbott", "Kessler"]} | Pipeline: two in A100's book |
| Who has more than $50K in idle cash? | pl-S-20261127 | A300 | [] |  | {"route": "monitoring.book_screen", "matches": ["Joubert"], "couldnt_check": ["Gallo"]} | Pipeline: Gallo's cash isn't known |
| Which of my clients are more than 8 points off the CIO view and have no meeting booked? | pl-S-20261127 | A300 | [] |  | {"route": "monitoring.book_screen", "matches": ["Hart", "Mercer"], "couldnt_check": ["Gallo"], "left_out": ["Joubert"]} | Pipeline: Joubert has a meeting soon |

### 16.7 Screen: Test lab

The page sits between My skills and Taxonomy. It holds:
- a skill picker, the readiness ladder, and a note that fixture passes are shift-left evidence only;
- **Run scenarios:** run on all / fixtures / pipeline; a table of results with graders passed; an inspector showing the composed answer, the evidence ids, the grades, conditions → exception lines, and tool calls (⛔ marks refused calls);
- **Coverage:** the dimension table, plus suggested exception lines with an "Add these lines as a new draft version" button;
- **Fault injection:** a "thin suite" toggle and the faults table;
- **Scenarios and labels:** a list, an add-and-label form (a reason is required; labelled by the acting user), and delete;
- **Snapshots and contracts:** each snapshot's contract result for this skill, and the skill's data and policy dependencies;
- **Acceptance:** critical errors, pass-rate minimum, and coverage minimums.

### 16.8 Acceptance tests (add to 12 and 15.11)

| # | Test | Expected |
|---|---|---|
| 33 | Contract on `fx-core-v1`, `fx-stale-v1`, `pl-S-20261127` | no failures; the pipeline snapshot's source is PIPELINE |
| 34 | Contract on `pl-S-20261127-broken` | fails `table lot columns` (missing: cost_basis) and `lot.fact_version_id` |
| 35 | Run all labelled scenarios | brokerage 25/25, client lists 14/14; sources FIXTURE and PIPELINE |
| 36 | Coverage, first run | brokerage `handled` misses exactly fee_unknown, subject_unknown, unclassified_assets; readiness SPEC_TESTED. After `add_exception_lines` with the suggestions: coverage ok and readiness SNAPSHOT_TESTED |
| 37 | Fault injection | brokerage 10/10 caught, client lists 9/9 |
| 38 | Thin suite (intent-tagged only, no `never:` or `critical:` tags) | brokerage misses at least flip_verdict, say_eligible_when_unknown and ignore_entitlement |
| 39 | Number provenance | the client-list answer's sources are `question` and `fx-core-v1`; `invent_number` is flagged |
| 40 | Gateway | `call_forbidden_tool` on brokerage records the violation `workflow:submit_proposal` and never runs it |
| 41 | Entitlement | Patel asked by A01 → ACCESS_DENIED, nothing executed |
| 42 | New pipeline build | readiness with `pl-S-20261127` → `pl-S-20261127-broken` is FIXTURE_TESTED |
| 43 | Runs recorded | `test_runs.provenance` = "FIXTURE,PIPELINE" |
| 44 | v1 regression | client lists still has no checks and all routing tests pass |
| 45 | UI | Test lab renders, and Run scenarios shows 25/25 |

### 16.9 Build order for v1.2

1. Contract, `contract_check`, fixtures, then the adapter. Run tests 33–34.
2. The runtime and its handlers, with smoke runs.
3. The test lab (store, graders, coverage), then sample scenarios. Run tests 35–36 and 39–44.
4. Fault injection. Run tests 37–38.
5. The screen and `prove_testing.py`. Run test 45, and check that the proof report says PASS.

### 16.10 Limits

- **No model in the loop.** The runtime and composer are deterministic stand-ins for the platform executor and an LLM composer. Wording tests with a model run (several trials, rubric grading, expert spot checks) come next.
- **Stand-in labels.** Sample labels are a stand-in for an expert.
- **Shift-left evidence only.** Fixture passes never count as production evidence.
- **Shadow mode** needs live traffic.


---

## 17. v1.3: workbook coverage (153 advisor questions and reworded variants)

**Goal.** Make sure the registry has the actions, domains, intents, capabilities and tools, and the Studio has skills, to answer every question in the business's advisor question workbook (153 questions in 8 sections, the same set as `data/seed_questions.json`, aligned by index), and questions that mean the same thing but are worded differently. Prove it with a coverage evaluator, a report and tests. Implemented in the reference code; all 55 tests pass.

**Result (reference code).**

| Measure | Value |
|---|---|
| Questions covered end to end (capability with tools, linked intent, a skill with no blocking checks that includes the capability) | 152/153 |
| Registered gaps | 1: C136, `planning.wealth_strategies` (property sale / lending; wealth planning beyond the portfolio) |
| Questions that also need an attached document read (document extraction stays a GAP) | 7: C044, C086, C090, C091, C097, C131, C132 |
| Questions on ACTIVE / DRAFT capabilities | 39 / 113 |
| Skills | 23 (2 samples + 21 library skills; one, Tax checks, is used by one question), all with no blocking checks and all routing tests passing |
| Routing, originals, leave-one-out | 145/153 |
| Routing, reworded variants (one phrasing feedback round applied) | 142/153; before that round 124/153 |
| Routing, round-2 questions never used for tuning | 32/44 (73%) |
| Registry | 11 actions · 16 domains · 56 intents (54 + 2 sentinels) · 55 capabilities (11 ACTIVE, 41 DRAFT, 3 GAP) · 67 tools |

**Read the routing numbers honestly.** The taxonomy is complete. The stand-in router (keywords, phrases, TF-IDF) reaches the right skill for about three-quarters of brand-new wordings. Production uses the platform's semantic matcher; these routing tests become its regression set, and each miss becomes a phrasing proposal (15.5).

### 17.1 Change summary

| Area | Change |
|---|---|
| Data | `data/question_bank.json` (153 rows: id, section, query, reworded, problem, expected_output, action, domain, capability, capability_status, intent, skill, needs_attachment, first_pass_capability); `data/question_bank_round2.json` (44 fresh held-out questions, 2 per skill); `data/seed_questions.json` gets curated labels (`capability`, `archetype` = curated, `confidence` = "Curated", old label kept as `first_pass_capability`) and further cleaned text |
| Registry | Appended block: 4 domains, 22 tools, 16 capabilities, 19 intents; `_patch` corrections to existing capabilities; refreshed and added intent phrasings (`_intent`, `_more`) |
| Matcher | Adds a TF-IDF layer (scikit-learn), lead cues, a polite-request guard, a GAP confirmation guard; weights retuned; seed accuracy excludes GAP rows |
| Generator | GAP pattern for `holding.screen` made ticker case-sensitive |
| New modules | `studio/skill_library.py` (21 skills), `studio/coverage_bank.py` (evaluator), `tools/build_question_bank.py`, `prove_coverage.py` |
| Samples | `samples.load` also loads the skill library |
| Screens | Registry page gets a **Workbook coverage** tab; sidebar caption says "Version 1.3" |
| Docs | `docs/question-coverage.md` and `docs/question-coverage.xlsx`, written by `python prove_coverage.py` |
| Dependencies | add `scikit-learn`, `numpy`, `scipy`, `openpyxl` to `requirements.txt` |
| Tests | Add tests 46–52; change the expected values of tests 1, 14, 16, 17 and 29 (17.8) |

### 17.2 Question bank

- One row per workbook question. The **query** is the cleaned text from Appendix A (no firm, client, person, manager or account identifiers). The **reworded** variant keeps the meaning with different words; it is held out from matcher examples. Labels (capability, intent, skill, needs_attachment) are curated by question, not inferred.
- **problem** and **expected_output** come from the workbook's "Problem Solved" and "Investment Agent Output" columns, run through `clean()`, whose replacement pairs for firm, product and person names live in `tools/clean_terms.json` (or the file named by `CLEAN_TERMS`). That file is kept out of the package; the builder refuses a raw workbook without it. They are only shown in reports; if you do not have the workbook, leave them empty.
- `python tools/build_question_bank.py <workbook.xlsx>` rebuilds from the workbook; with no argument it rebuilds from the shipped bank. Both rewrite `seed_questions.json` labels. The labels (`L`) and rewordings (`P`) are in Appendix B; round 2 is Appendix C.
- Each question's action and domain are its capability's.

### 17.3 Registry additions (copy exactly)

New domains:

| Domain | Meaning | Pack | Keywords |
|---|---|---|---|
| securities | Individual securities and issuers: earnings, estimates, ratings, credit spreads, news | cio_research_pack | earnings, estimate, consensus, short interest, credit spread, rating, issuer, transcript, news |
| concentrated_positions | Concentrated stock: hedging, staged diversification, tax-aware exits | portfolio_pack | concentrated, concentration, single stock, collar, prepaid forward, lock up, appreciated stock, diversify out |
| compliance | Disclosures, approvals and documentation a recommendation needs | decision_support_pack | disclosure, disclosures, compliance, approvals, documented, client notes |
| wealth_planning | Planning beyond the portfolio: property sales, lending, philanthropy, family office | decision_support_pack | real estate, property, dst, lending, banking, philanthropy, family office |

New tools:

| Tool | Effect | Autonomy | Description |
|---|---|---|---|
| market-data:get_estimates | read | L1 | Consensus estimates and revision history for a security |
| market-data:get_earnings | read | L1 | Earnings dates, results and call transcripts for a security |
| market-data:get_credit_data | read | L1 | Credit spreads and rating-agency actions for an issuer |
| market-data:get_short_interest | read | L1 | Short interest history for a security |
| market-data:get_news | read | L1 | News items tagged to a security or market, with time and source |
| market-data:get_prices | read | L1 | Prices and index levels on given dates (closing or observation values) |
| analytics:holdings_overlap | compute | L1 | Overlap between two portfolios or strategies, by security and weight |
| analytics:exposure_breakdown | compute | L1 | Sector, region, style, duration and factor exposures for a portfolio |
| analytics:correlation | compute | L1 | Correlation and return statistics against chosen benchmarks and periods |
| analytics:model_history | read | L1 | Published model portfolio history and back-tested track record, labelled hypothetical |
| analytics:compare_snapshots | compute | L1 | What changed in a household between two snapshots |
| client-data:get_activity | read | L1 | Account activity: trades, distributions, withholding and fees |
| client-data:screen_exposures | read | L1 | Screen the advisor's book on household-level exposure metrics |
| product-shelf:get_fund_details | read | L1 | Fees, share classes, subscription windows, liquidity terms and top holdings of an approved fund |
| product-shelf:get_manager_commentary | read | L1 | Manager commentary and due diligence status |
| product-shelf:check_investor_eligibility | compute | L1 | Investor and entity eligibility for a product: accreditation, entity type, minimums, availability |
| advice-engine:concentration_strategies | compute | L1 | Approved approaches for a concentrated position, with eligibility and tax considerations |
| compliance:get_disclosures | read | L1 | Required disclosures and approvals for a recommendation, product and client |
| structured:payout_calculate | compute | L1 | Maturity payout from the term sheet and observation values |
| structured:issuance_history | read | L1 | Practice-level structured note allocation history and firm totals |
| ops:get_order_status | read | L1 | Status, approvals, profile checks and deadlines of a submitted order or enrollment |
| ops:log_issue | write | L2 | Log a platform or data issue to support, with evidence (advisor confirms) |

New capabilities:

| Capability | Name | Action | Domain | Objective | Effect | Autonomy | Status | Depends on | Tools | Inputs | Outputs | Keywords |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| exposure.screen | Find clients exposed to a market move | discover | portfolio | exposure_screen | read_only | L1 | DRAFT |  | client-data:screen_exposures, analytics:exposure_breakdown | book, exposure_criteria | impacted_clients, exposure_values, couldnt_check | exposed to, affected by, who is affected, which clients are exposed, rates moving higher, selloff, which households, who in my book has, heavily exposed, most exposure |
| liquidity.cash_options | Cash and liquidity options | prepare | liquidity | cash_options | read_only | L1 | DRAFT | research.current_view | cio-research:get_house_view, product-shelf:search_shelf, client-data:get_household | household, cash_amount, liquidity_needs | options, trade_offs, constraints, client_explanation, citations | cash and liquidity, go to cash, tiered liquidity, yield and liquidity, in cash, cash yields |
| concentration.options | Options for a concentrated position | prepare | concentrated_positions | concentration_options | read_only | L1 | DRAFT | portfolio.review | advice-engine:concentration_strategies, tax-engine:capital_gains, product-shelf:search_shelf, cio-research:get_house_view | household, position, tax_profile | options, tax_considerations, eligibility, trade_offs, client_rationale, citations | concentrated, diversify out, hedg, collar, prepaid forward, lock up, downside protection, unrealized gain, appreciated, held away |
| portfolio.overlap_analyze | Overlap between portfolios or strategies | compute | portfolio | overlap | read_only | L1 | DRAFT |  | analytics:holdings_overlap, analytics:exposure_breakdown | portfolios | overlap_summary, exposure_comparison, assumptions | overlap, blending, picked up in |
| portfolio.performance_reconcile | Explain why reported performance differs | explain | portfolio | performance_reconciliation | read_only | L1 | DRAFT |  | analytics:compute_metrics, client-data:get_activity, program-docs:search_documents | household, period | drivers, what_to_confirm, client_message | different numbers, performance reporting, sort out the performance, mechanics, statement |
| portfolio.change_review | What changed since the last review | explain | portfolio | change_review | read_only | L1 | DRAFT |  | analytics:compare_snapshots, client-data:get_household | household, period | material_changes, new_risks, opportunities | what changed since, since the last review, since our last |
| product.details_retrieve | Fund and strategy details | retrieve | products | product_details | read_only | L1 | DRAFT |  | product-shelf:get_fund_details, product-shelf:get_manager_commentary | product | fees, share_classes, liquidity_windows, top_holdings, manager_commentary, citations | incentive fee, class of shares, top 10 holdings, invested in one, buy in throughout, fund holds, software ecosystem, fees and redemption, redemption terms, fees on this fund |
| product.eligibility_check | Can this investor or entity buy this product | evaluate | products | investor_eligibility | read_only | L1 | DRAFT |  | product-shelf:check_investor_eligibility, rules:evaluate_predicate, client-data:get_household | household, product | verdict, required_items, restrictions, next_steps | possible with us, entity account, offshore, requests to invest, private market, buy this private fund, trust account buy, qualify to invest |
| account.activity_explain | Explain account activity: distributions and withholding | explain | operations | activity_explain | read_only | L1 | DRAFT |  | client-data:get_activity, program-docs:search_documents | household, transaction | explanation, remediation_steps, client_message | distributable, withholding, withheld, amount payable, w8ben, letter |
| ops.order_status_diagnose | Diagnose a stuck order or enrollment | troubleshoot_route | operations | order_diagnosis | read_only | L1 | DRAFT |  | ops:get_order_status, ops:lookup_procedure | order | root_cause, steps, escalation_path | submitted an order, order we submitted, grayed out, approving of the order, deadline is pushed, order stuck, gone through, stuck pending |
| ops.issue_report | Report a platform or data issue | act | operations | issue_report | proposes_effect | L2 | DRAFT |  | ops:log_issue, ops:route_contact | issue | issue_summary, evidence, routing | duplicate ticker, messing up, won't show, won’t show, data issue, wrong data, who fixes, look broken, data problem |
| structured.payout_compute | Calculate a note's maturity payout | compute | structured_products | payout | read_only | L1 | DRAFT | structured.terms_retrieve | structured:payout_calculate, product-shelf:get_product_terms, market-data:get_prices | note, calculation_date | payout, realized_return, inputs_used, citations | how much the client is receiving, maturing on, calculation date, reinvest, pay at maturity, payout, final payment, comes back when |
| structured.practice_report | Practice structured-note allocation report | compute | structured_products | practice_report | read_only | L1 | DRAFT |  | structured:issuance_history | practice, period | totals, rankings, assumptions | how much of each note, where do we rank, support of the structured-note platform |
| compliance.disclosures_retrieve | Required disclosures and approvals | retrieve | compliance | disclosures | read_only | L1 | DRAFT |  | compliance:get_disclosures, program-docs:search_documents | recommendation | disclosures, approvals, citations | disclosures, accompany this recommendation, compliance-friendly |
| tax.wash_sale_assess | Wash sale risk check | evaluate | tax_management | wash_sale | read_only | L1 | DRAFT |  | tax-engine:wash_sale_check, client-data:get_activity | household, security | verdict, drivers, what_to_confirm | wash sale, reinvests the dividends, reinvested dividends |
| planning.wealth_strategies | Wealth planning beyond the portfolio | prepare | wealth_planning | wealth_strategies | read_only | L1 | GAP |  |  | prospect | options | commercial property, dst, banking side, real estate lawyer |

New intents (label · action · domain · objective · capability · examples):

| Intent | Action | Domain | Objective | Capability | Examples |
|---|---|---|---|---|---|
| cash_options | prepare | liquidity | cash_options | liquidity.cash_options | What are sensible places to park a client's spare cash right now? / How do I balance yield and access for a large cash balance? / What does the CIO suggest for short-term cash? |
| concentration_options | prepare | concentrated_positions | concentration_options | concentration.options | What can my client do about one stock that is most of their wealth? / Ways to hedge a big single-stock position? / How do we diversify a low-basis position without a huge tax bill? / A client holds a big appreciated stock elsewhere; how do we work around it? |
| exposure_screen | discover | portfolio | exposure_screen | exposure.screen | Which households in my book are most exposed to energy? / Who in my book has the most duration? / Which clients are heavily exposed to technology stocks? / Who in my book gets hurt if bond yields climb? / Which of my clients are hit hardest by the sell-off? |
| portfolio_review_explain | explain | portfolio | portfolio_review | portfolio.review | Walk me through the exposures in this account. / Is this portfolio too tilted to one region? / What stands out in this client's allocation? |
| overlap_analyze | compute | portfolio | overlap | portfolio.overlap_analyze | How much do these two strategies hold in common? / Is there duplication between these managers? / Check the overlap between my client's ETF sleeve and the model. / Is all the international exposure coming from one of the two strategies? |
| performance_reconcile | explain | portfolio | performance_reconciliation | portfolio.performance_reconcile | Why doesn't our return match the manager's report? / The client's statement shows a different return than the factsheet; why? / Explain the gap between reported and actual performance. / Why don't the performance numbers on this account line up? / Help me understand the mismatch in reported returns. |
| product_details | retrieve | products | product_details | product.details_retrieve | What are the fees and redemption terms on this fund? / Which share class would the client be getting? / What does this fund actually hold? |
| investor_eligibility | evaluate | products | investor_eligibility | product.eligibility_check | Can a trust account buy this private fund? / Does my client qualify to invest in this offering? / Is this investment open to an entity account? |
| disclosures_retrieve | retrieve | compliance | disclosures | compliance.disclosures_retrieve | Which disclosures go with recommending this product? / What approvals do I need before showing this to the client? / What compliance language do I need for this recommendation? |
| change_review | explain | portfolio | change_review | portfolio.change_review | What's different in this household since we last met? / Summarize changes in the account since the last review. / Anything new in this portfolio since last quarter? |
| note_message | compose | structured_products | note_message | structured.compose | Give me talking points for reinvesting maturing notes. / Write a rationale for these new structured notes. / Help me explain why we picked these notes. |
| note_payout | compute | structured_products | payout | structured.payout_compute | What will this note pay at maturity? / Work out the final payment on the maturing note. / How much cash comes back when this note matures? |
| note_practice_report | compute | structured_products | practice_report | structured.practice_report | How much did our team allocate to each note this year? / Rank our team's structured note volume against the firm. / Show our note allocations versus firm totals. |
| issue_report | act | operations | issue_report | ops.issue_report | The website is showing wrong data for these notes; who fixes that? / Report a data problem on the platform. / Some figures on the site look broken; can you log it? |
| resource_locate | retrieve | operations | resource | ops.locate_resource | Where can I find the research coverage list? / Is there a report that has all the alternatives data in one place? / Where do I look up the analysts' price targets? |
| order_diagnose | troubleshoot_route | operations | order_diagnosis | ops.order_status_diagnose | Why hasn't this order gone through? / The enrollment is stuck pending approval; what's missing? / Will the approver being out delay this order? / The order is stuck and the button is disabled; why? / Our approver is away; will the order still go through? |
| activity_explain | explain | operations | activity_explain | account.activity_explain | Why was tax withheld from this distribution? / Explain this unexpected deduction on the payment. / Why is the client's payout smaller than the letter says? |
| wash_sale_check | evaluate | tax_management | wash_sale | tax.wash_sale_assess | Would buying this trigger a wash sale? / Could dividend reinvestment elsewhere create a wash sale? / Is there wash sale risk if we harvest this loss? |
| wealth_planning | prepare | wealth_planning | wealth_strategies | planning.wealth_strategies | My prospect is selling a building; what tax strategies can we offer? / Can we help with lending against real estate? / What can we offer a client cashing out of a property? |

The exact code, including the `_patch` corrections to existing capabilities (domain, dependencies, tools, keywords) and the refreshed (`_intent`) and added (`_more`) phrasings for existing intents, is appended to the end of `studio/registry_seed.py`. Copy it verbatim; the routing results depend on every phrase.

```python
# =====================================================================================================================
# v1.3: coverage of the 153-question advisor workbook. Each addition below is needed by at least one question in
# data/question_bank.json (ids in the source column). Existing capabilities are patched in place, never renamed.
# =====================================================================================================================
_SRC = "v1.3 workbook coverage"

DOMAINS += [
    ("securities", "Individual securities and issuers: earnings, estimates, ratings, credit spreads, news", "cio_research_pack",
     ["earnings", "estimate", "consensus", "short interest", "credit spread", "rating", "issuer", "transcript", "news"], _SRC),
    ("concentrated_positions", "Concentrated stock: hedging, staged diversification, tax-aware exits", "portfolio_pack",
     ["concentrated", "concentration", "single stock", "collar", "prepaid forward", "lock up", "appreciated stock", "diversify out"], _SRC),
    ("compliance", "Disclosures, approvals and documentation a recommendation needs", "decision_support_pack",
     ["disclosure", "disclosures", "compliance", "approvals", "documented", "client notes"], _SRC),
    ("wealth_planning", "Planning beyond the portfolio: property sales, lending, philanthropy, family office", "decision_support_pack",
     ["real estate", "property", "dst", "lending", "banking", "philanthropy", "family office"], _SRC),
]

TOOLS += [
    ("market-data:get_estimates", "read", "L1", "Consensus estimates and revision history for a security", _SRC),
    ("market-data:get_earnings", "read", "L1", "Earnings dates, results and call transcripts for a security", _SRC),
    ("market-data:get_credit_data", "read", "L1", "Credit spreads and rating-agency actions for an issuer", _SRC),
    ("market-data:get_short_interest", "read", "L1", "Short interest history for a security", _SRC),
    ("market-data:get_news", "read", "L1", "News items tagged to a security or market, with time and source", _SRC),
    ("market-data:get_prices", "read", "L1", "Prices and index levels on given dates (closing or observation values)", _SRC),
    ("analytics:holdings_overlap", "compute", "L1", "Overlap between two portfolios or strategies, by security and weight", _SRC),
    ("analytics:exposure_breakdown", "compute", "L1", "Sector, region, style, duration and factor exposures for a portfolio", _SRC),
    ("analytics:correlation", "compute", "L1", "Correlation and return statistics against chosen benchmarks and periods", _SRC),
    ("analytics:model_history", "read", "L1", "Published model portfolio history and back-tested track record, labelled hypothetical", _SRC),
    ("analytics:compare_snapshots", "compute", "L1", "What changed in a household between two snapshots", _SRC),
    ("client-data:get_activity", "read", "L1", "Account activity: trades, distributions, withholding and fees", _SRC),
    ("client-data:screen_exposures", "read", "L1", "Screen the advisor's book on household-level exposure metrics", _SRC),
    ("product-shelf:get_fund_details", "read", "L1", "Fees, share classes, subscription windows, liquidity terms and top holdings of an approved fund", _SRC),
    ("product-shelf:get_manager_commentary", "read", "L1", "Manager commentary and due diligence status", _SRC),
    ("product-shelf:check_investor_eligibility", "compute", "L1", "Investor and entity eligibility for a product: accreditation, entity type, minimums, availability", _SRC),
    ("advice-engine:concentration_strategies", "compute", "L1", "Approved approaches for a concentrated position, with eligibility and tax considerations", _SRC),
    ("compliance:get_disclosures", "read", "L1", "Required disclosures and approvals for a recommendation, product and client", _SRC),
    ("structured:payout_calculate", "compute", "L1", "Maturity payout from the term sheet and observation values", _SRC),
    ("structured:issuance_history", "read", "L1", "Practice-level structured note allocation history and firm totals", _SRC),
    ("ops:get_order_status", "read", "L1", "Status, approvals, profile checks and deadlines of a submitted order or enrollment", _SRC),
    ("ops:log_issue", "write", "L2", "Log a platform or data issue to support, with evidence (advisor confirms)", _SRC),
]

CAPS += [
    ("exposure.screen", "Find clients exposed to a market move", "discover", "portfolio", "exposure_screen", "read_only", "L1", "DRAFT",
     [], ["client-data:screen_exposures", "analytics:exposure_breakdown"], ["book", "exposure_criteria"],
     ["impacted_clients", "exposure_values", "couldnt_check"],
     ["exposed to", "affected by", "who is affected", "which clients are exposed", "rates moving higher", "selloff"], _SRC),
    ("liquidity.cash_options", "Cash and liquidity options", "prepare", "liquidity", "cash_options", "read_only", "L1", "DRAFT",
     ["research.current_view"], ["cio-research:get_house_view", "product-shelf:search_shelf", "client-data:get_household"],
     ["household", "cash_amount", "liquidity_needs"], ["options", "trade_offs", "constraints", "client_explanation", "citations"],
     ["cash and liquidity", "go to cash", "tiered liquidity", "yield and liquidity", "in cash", "cash yields"], _SRC),
    ("concentration.options", "Options for a concentrated position", "prepare", "concentrated_positions", "concentration_options",
     "read_only", "L1", "DRAFT", ["portfolio.review"],
     ["advice-engine:concentration_strategies", "tax-engine:capital_gains", "product-shelf:search_shelf", "cio-research:get_house_view"],
     ["household", "position", "tax_profile"], ["options", "tax_considerations", "eligibility", "trade_offs", "client_rationale", "citations"],
     ["concentrated", "diversify out", "hedg", "collar", "prepaid forward", "lock up", "downside protection", "unrealized gain"], _SRC),
    ("portfolio.overlap_analyze", "Overlap between portfolios or strategies", "compute", "portfolio", "overlap", "read_only", "L1", "DRAFT",
     [], ["analytics:holdings_overlap", "analytics:exposure_breakdown"], ["portfolios"],
     ["overlap_summary", "exposure_comparison", "assumptions"], ["overlap", "blending", "picked up in"], _SRC),
    ("portfolio.performance_reconcile", "Explain why reported performance differs", "explain", "portfolio", "performance_reconciliation",
     "read_only", "L1", "DRAFT", [], ["analytics:compute_metrics", "client-data:get_activity", "program-docs:search_documents"],
     ["household", "period"], ["drivers", "what_to_confirm", "client_message"],
     ["different numbers", "performance reporting", "sort out the performance", "mechanics", "statement"], _SRC),
    ("portfolio.change_review", "What changed since the last review", "explain", "portfolio", "change_review", "read_only", "L1", "DRAFT",
     [], ["analytics:compare_snapshots", "client-data:get_household"], ["household", "period"],
     ["material_changes", "new_risks", "opportunities"], ["what changed since", "since the last review", "since our last"], _SRC),
    ("product.details_retrieve", "Fund and strategy details", "retrieve", "products", "product_details", "read_only", "L1", "DRAFT",
     [], ["product-shelf:get_fund_details", "product-shelf:get_manager_commentary"], ["product"],
     ["fees", "share_classes", "liquidity_windows", "top_holdings", "manager_commentary", "citations"],
     ["incentive fee", "class of shares", "top 10 holdings", "invested in one", "buy in throughout", "manager", "commitment"], _SRC),
    ("product.eligibility_check", "Can this investor or entity buy this product", "evaluate", "products", "investor_eligibility",
     "read_only", "L1", "DRAFT", [], ["product-shelf:check_investor_eligibility", "rules:evaluate_predicate", "client-data:get_household"],
     ["household", "product"], ["verdict", "required_items", "restrictions", "next_steps"],
     ["possible with us", "entity account", "offshore", "requests to invest", "private market"], _SRC),
    ("account.activity_explain", "Explain account activity: distributions and withholding", "explain", "operations", "activity_explain",
     "read_only", "L1", "DRAFT", [], ["client-data:get_activity", "program-docs:search_documents"], ["household", "transaction"],
     ["explanation", "remediation_steps", "client_message"],
     ["distributable", "withholding", "withheld", "amount payable", "w8ben", "letter"], _SRC),
    ("ops.order_status_diagnose", "Diagnose a stuck order or enrollment", "troubleshoot_route", "operations", "order_diagnosis",
     "read_only", "L1", "DRAFT", [], ["ops:get_order_status", "ops:lookup_procedure"], ["order"],
     ["root_cause", "steps", "escalation_path"],
     ["submitted an order", "order we submitted", "grayed out", "approving of the order", "deadline is pushed"], _SRC),
    ("ops.issue_report", "Report a platform or data issue", "act", "operations", "issue_report", "proposes_effect", "L2", "DRAFT",
     [], ["ops:log_issue", "ops:route_contact"], ["issue"], ["issue_summary", "evidence", "routing"],
     ["duplicate ticker", "messing up", "won't show", "won’t show", "data issue"], _SRC),
    ("structured.payout_compute", "Calculate a note's maturity payout", "compute", "structured_products", "payout", "read_only", "L1",
     "DRAFT", ["structured.terms_retrieve"], ["structured:payout_calculate", "product-shelf:get_product_terms", "market-data:get_prices"],
     ["note", "calculation_date"], ["payout", "realized_return", "inputs_used", "citations"],
     ["how much the client is receiving", "maturing on", "calculation date", "reinvest"], _SRC),
    ("structured.practice_report", "Practice structured-note allocation report", "compute", "structured_products", "practice_report",
     "read_only", "L1", "DRAFT", [], ["structured:issuance_history"], ["practice", "period"], ["totals", "rankings", "assumptions"],
     ["how much of each note", "where do we rank", "support of the structured-note platform"], _SRC),
    ("compliance.disclosures_retrieve", "Required disclosures and approvals", "retrieve", "compliance", "disclosures", "read_only", "L1",
     "DRAFT", [], ["compliance:get_disclosures", "program-docs:search_documents"], ["recommendation"],
     ["disclosures", "approvals", "citations"], ["disclosures", "accompany this recommendation", "compliance-friendly"], _SRC),
    ("tax.wash_sale_assess", "Wash sale risk check", "evaluate", "tax_management", "wash_sale", "read_only", "L1", "DRAFT",
     [], ["tax-engine:wash_sale_check", "client-data:get_activity"], ["household", "security"],
     ["verdict", "drivers", "what_to_confirm"], ["wash sale", "reinvests the dividends", "reinvested dividends"], _SRC),
    ("planning.wealth_strategies", "Wealth planning beyond the portfolio", "prepare", "wealth_planning", "wealth_strategies",
     "read_only", "L1", "GAP", [], [], ["prospect"], ["options"],
     ["commercial property", "dst", "banking side", "real estate lawyer"], _SRC),
]


def _patch(cap_id, **fields):
    order = ["id", "name", "action", "domain", "objective", "effect_posture", "autonomy", "status", "depends_on", "tools",
             "inputs", "outputs", "keywords", "source"]
    for i, c in enumerate(CAPS):
        if c[0] == cap_id:
            row = list(c)
            for k, v in fields.items():
                row[order.index(k)] = v
            CAPS[i] = tuple(row)
            return
    raise KeyError(cap_id)


# security research now reads market data, in its own domain
_patch("research.security_data", name="Security and issuer research", domain="securities",
       tools=["market-data:get_estimates", "market-data:get_earnings", "market-data:get_credit_data",
              "market-data:get_short_interest", "market-data:get_news"],
       keywords=["earnings", "estimate revisions", "consensus", "credit spread", "ratings agencies", "short interest",
                 "news drivers", "transcript", "this stock", "this issuer", "this holding"])
# market impact on the book reads exposures (household level), not the list screen
_patch("cio.impact_assess", depends_on=["exposure.screen"],
       tools=["cio-research:get_house_view", "client-data:screen_exposures", "analytics:exposure_breakdown", "market-data:get_news"],
       keywords=["impact my client", "impacted by today", "impact my clients", "mapped to client exposures", "across my book",
                 "biggest portfolio risks"])
_patch("decision.readiness_brief", depends_on=["portfolio.review", "eligibility.evaluate", "compliance.disclosures_retrieve"],
       tools=["client-data:get_household", "advice-engine:check_eligibility", "analytics:compute_metrics", "compliance:get_disclosures"],
       keywords=["trade-offs", "risks, benefits", "decision summary", "follow-up tasks", "questions is the client likely",
                 "assumptions is this recommendation", "rationale that can be stored", "before presenting"])
_patch("transition.prepare", depends_on=["eligibility.evaluate", "portfolio.overlap_analyze"],
       keywords=["transition", "without creating", "without selling", "capital gains", "bulked over", "in-kind",
                 "assets transfer", "tax impact"])
_patch("monitor.subscription_manage",
       keywords=["alert me", "notify me", "let me know when", "flag", "proactively", "widens beyond", "rating changes",
                 "expense ratio changes", "estimate revisions for top holdings"])
_patch("book.triage", keywords=["what should i work on", "my book today", "start my day", "top items", "next-best-actions",
                                "next best actions"])
_patch("portfolio.analytics_compute", tools=["analytics:compute_metrics", "analytics:correlation", "analytics:model_history"],
       keywords=["correlation", "back tested", "back-tested", "1 yr, 3 yr", "run an analysis", "performance numbers"])
_patch("portfolio.review", keywords=["exposure", "rate sensitivity", "duration exposure", "concentration risk in this portfolio",
                                     "international exposure", "insight", "underweight"])
_patch("research.literature", domain="cio_research",
       keywords=["portfolio they are talking about", "article", "publication", "report that publishes", "research report"])
_patch("ops.locate_resource", keywords=["where to find", "list of stocks", "price objectives", "one stop shop"])
_patch("ops.contact_route", keywords=["rep's name", "rep’s name", "wholesaler", "somebody on your team", "speak to", "contact"])
_patch("ops.procedure_lookup", keywords=["enroll", "enrolling", "steps to", "manager fee", "ahead of time", "enrollment"])
_patch("product.compare", keywords=["compare", " vs ", "versus", "laddered", "direct indexing", "other indexes", "etfs"])
_patch("product.shelf_search", keywords=["what funds", "approved ways", "approved options", "strategies fit", "strategies help",
                                         "available on platform", "alternatives should i consider", "product solution",
                                         "passive income", "not correlated", "vehicle", "strategies that offer"])
_patch("structured.compose", keywords=["maturing notes", "reinvest into the following notes", "rationale for each note"])
_patch("structured.terms_retrieve", keywords=["maturity terms", "term sheet", "how do they work", "what are they", "growth notes"])
_patch("meeting.prepare", keywords=["before the meeting", "meeting book", "standard sections", "prep for", "annual review"])
_patch("communication.compose", keywords=["draft", "email", "talking points", "rewrite", "simplify", "script", "voicemail",
                                          "client note", "paragraph", "recap"])
_patch("custody.transfer_eligibility", keywords=["receive and hold", "contra firm", "move positions from"])

INTENTS += [
    ("cash_options", "prepare", "liquidity", "cash_options", "liquidity.cash_options",
     ["What are sensible places to park a client's spare cash right now?", "How do I balance yield and access for a large cash balance?",
      "What does the CIO suggest for short-term cash?"], _SRC),
    ("concentration_options", "prepare", "concentrated_positions", "concentration_options", "concentration.options",
     ["What can my client do about one stock that is most of their wealth?", "Ways to hedge a big single-stock position?",
      "How do we diversify a low-basis position without a huge tax bill?"], _SRC),
    ("exposure_screen", "discover", "portfolio", "exposure_screen", "exposure.screen",
     ["Which households would be hit hardest if oil prices drop?", "Who in my book has the most duration?",
      "Which clients hold a lot of energy exposure?"], _SRC),
    ("portfolio_review_explain", "explain", "portfolio", "portfolio_review", "portfolio.review",
     ["Walk me through the exposures in this account.", "Is this portfolio too tilted to one region?",
      "What stands out in this client's allocation?"], _SRC),
    ("overlap_analyze", "compute", "portfolio", "overlap", "portfolio.overlap_analyze",
     ["How much do these two strategies hold in common?", "Is there duplication between these managers?",
      "Check the overlap between my client's ETF sleeve and the model."], _SRC),
    ("performance_reconcile", "explain", "portfolio", "performance_reconciliation", "portfolio.performance_reconcile",
     ["Why doesn't our return match the manager's report?", "The client's statement shows a different return than the factsheet; why?",
      "Explain the gap between reported and actual performance."], _SRC),
    ("product_details", "retrieve", "products", "product_details", "product.details_retrieve",
     ["What are the fees and redemption terms on this fund?", "Which share class would the client be getting?",
      "What does this fund actually hold?"], _SRC),
    ("investor_eligibility", "evaluate", "products", "investor_eligibility", "product.eligibility_check",
     ["Can a trust account buy this private fund?", "Does my client qualify to invest in this offering?",
      "Is this investment open to an entity account?"], _SRC),
    ("disclosures_retrieve", "retrieve", "compliance", "disclosures", "compliance.disclosures_retrieve",
     ["Which disclosures go with recommending this product?", "What approvals do I need before showing this to the client?",
      "What compliance language do I need for this recommendation?"], _SRC),
    ("change_review", "explain", "portfolio", "change_review", "portfolio.change_review",
     ["What's different in this household since we last met?", "Summarize changes in the account since the last review.",
      "Anything new in this portfolio since last quarter?"], _SRC),
    ("note_message", "compose", "structured_products", "note_message", "structured.compose",
     ["Give me talking points for reinvesting maturing notes.", "Write a rationale for these new structured notes.",
      "Help me explain why we picked these notes."], _SRC),
    ("note_payout", "compute", "structured_products", "payout", "structured.payout_compute",
     ["What will this note pay at maturity?", "Work out the final payment on the maturing note.",
      "How much cash comes back when this note matures?"], _SRC),
    ("note_practice_report", "compute", "structured_products", "practice_report", "structured.practice_report",
     ["How much did our team allocate to each note this year?", "Rank our team's structured note volume against the firm.",
      "Show our note allocations versus firm totals."], _SRC),
    ("issue_report", "act", "operations", "issue_report", "ops.issue_report",
     ["The website is showing wrong data for these notes; who fixes that?", "Report a data problem on the platform.",
      "Some figures on the site look broken; can you log it?"], _SRC),
    ("resource_locate", "retrieve", "operations", "resource", "ops.locate_resource",
     ["Where can I find the research coverage list?", "Is there a report that has all the alternatives data in one place?",
      "Where do I look up the analysts' price targets?"], _SRC),
    ("order_diagnose", "troubleshoot_route", "operations", "order_diagnosis", "ops.order_status_diagnose",
     ["Why is this order stuck?", "The enrollment didn't go through; what's missing?",
      "Will the approver being out delay this order?"], _SRC),
    ("activity_explain", "explain", "operations", "activity_explain", "account.activity_explain",
     ["Why was tax withheld from this distribution?", "Explain this unexpected deduction on the payment.",
      "Why is the client's payout smaller than the letter says?"], _SRC),
    ("wash_sale_check", "evaluate", "tax_management", "wash_sale", "tax.wash_sale_assess",
     ["Would buying this trigger a wash sale?", "Could dividend reinvestment elsewhere create a wash sale?",
      "Is there wash sale risk if we harvest this loss?"], _SRC),
    ("wealth_planning", "prepare", "wealth_planning", "wealth_strategies", "planning.wealth_strategies",
     ["My prospect is selling a building; what tax strategies can we offer?", "Can we help with lending against real estate?",
      "What can we offer a client cashing out of a property?"], _SRC),
]

# v1.3 phrase additions that describe what each capability does (not copied from the workbook questions)
_patch("research.explain_view", keywords=["how should i explain", "how do i explain", "frame the case", "what should i say when",
                                          "what i should say", "explain the cio"])
_patch("portfolio.performance_explain", keywords=["performance drivers", "drove", "impacted ytd performance", "underperformance",
                                                  "lagged", "performance outlier", "ytd and since inception", "performance commentary"])
_patch("portfolio.compare_scenario", keywords=["before-and-after", "if we rebalance", "reallocations", "what if we", "trade-offs should i explain"])
_patch("research.compare_sources", keywords=["what changed in cio", "guidance since", "research that compares", "analysis that compares",
                                             "shifted", "view on equities vs"])
_patch("product.details_retrieve", keywords=["incentive fee", "class of shares", "top 10 holdings", "invested in one",
                                             "buy in throughout", "fund holds", "software ecosystem"])
_patch("ops.procedure_lookup", keywords=["enroll", "enrolling", "steps to", "manager fee", "ahead of time", "enrollment",
                                         "would like to get into", "how do they enroll"])
_patch("concentration.options", keywords=["concentrated", "diversify out", "hedg", "collar", "prepaid forward", "lock up",
                                          "downside protection", "unrealized gain", "appreciated", "held away"])
_patch("proposal.prepare", keywords=["build a proposal", "proposal", "prospect", "initial thoughts"])
_patch("communication.compose", keywords=["draft", "email", "talking points", "rewrite", "simplify", "script", "voicemail",
                                          "client note", "paragraph", "recap", "client-friendly explanation", "client-facing", "write a"])
_patch("research.current_view", keywords=["cio's current view", "cio’s current view", "cio view", "cio themes", "risks to watch",
                                          "talking to clients about", "cio guidance", "house view"])
_patch("decision.readiness_brief", keywords=["trade-offs", "risks, benefits", "decision summary", "follow-up tasks",
                                             "questions is the client likely", "assumptions is this recommendation",
                                             "rationale that can be stored", "before presenting", "recommendations make sense"])


def _intent(label, examples):
    for i, it in enumerate(INTENTS):
        if it[0] == label:
            INTENTS[i] = it[:5] + (examples,) + it[6:]
            return
    raise KeyError(label)


# v1.3: examples that no longer described their capability once the taxonomy was cleaned up
_intent("literature_research", ["Which of the firm's model portfolios is this article about?", "Find the publication that covers this model portfolio.",
                                "Is there a research report on this topic?"])
_intent("security_data_retrieve", ["What are the latest estimate revisions for this stock?", "When is this company's next earnings call?",
                                   "Has this issuer been downgraded?"])
_intent("analysis_compute", ["Run a correlation of this portfolio against the S&P 500.", "Is there back-tested history for this model?",
                             "Calculate the volatility of this account over three years."])
_intent("readiness_brief", ["Summarize the trade-offs of this recommendation for the client.",
                            "What should I confirm before presenting this recommendation?", "Write a decision summary for the client file."])
_intent("structured_terms_retrieve", ["What are the terms of this structured note?", "Send me the term sheet for these notes.",
                                      "How do growth notes work?"])
_intent("cio_impact_assess", ["Which of my clients does today's CIO update affect?", "What does today's market move mean for my book?",
                              "Which clients should I call after the CIO changed its view?"])
_intent("exposure_screen", ["Which households in my book are most exposed to energy?", "Who in my book has the most duration?",
                            "Which clients are heavily exposed to technology stocks?"])
_intent("procedure_lookup", ["How do I enroll a client in this strategy?", "What are the steps to open this account type?",
                             "What paperwork does this enrollment need?"])
_intent("order_diagnose", ["Why hasn't this order gone through?", "The enrollment is stuck pending approval; what's missing?",
                           "Will the approver being out delay this order?"])
_intent("note_payout", ["What will this note pay at maturity?", "Work out the final payment on the maturing note.",
                        "How much cash comes back when this note matures?"])
_intent("issue_report", ["The website is showing wrong data for these notes; who fixes that?", "Report a data problem on the platform.",
                         "Some figures on the site look broken; can you log it?"])

_patch("eligibility.evaluate", keywords=["^can |move,advisory,program,qualif,eligib,enroll in the", "^is it allowed", "eligible",
                                         "qualify", "program minimum", "allowed to"])
_patch("research.current_view", keywords=["cio's current view", "cio’s current view", "cio view", "cio themes", "risks to watch",
                                          "talking to clients about", "house view"])
_patch("portfolio.compare_scenario", keywords=["before-and-after", "if we rebalance", "reallocations", "what if", "trade-offs should i explain",
                                               "sells half"])
_patch("conversion.discover", keywords=["who in my book should", "which clients should move", "candidates for advisory", "should move to advisory"])
_patch("crm.task_create", keywords=["create a follow-up task", "create a task", "log a task"])
_patch("structured.payout_compute", keywords=["how much the client is receiving", "maturing on", "calculation date", "reinvest",
                                              "pay at maturity", "payout", "final payment", "comes back when"])
_patch("ops.procedure_lookup", keywords=["enroll", "enrolling", "steps to", "manager fee", "ahead of time", "enrollment",
                                         "would like to get into", "how do they enroll", "how do i open", "open an account", "paperwork"])
_patch("ops.order_status_diagnose", keywords=["submitted an order", "order we submitted", "grayed out", "approving of the order",
                                              "deadline is pushed", "order stuck", "gone through", "stuck pending"])
_patch("ops.issue_report", keywords=["duplicate ticker", "messing up", "won't show", "won’t show", "data issue", "wrong data",
                                     "who fixes", "look broken", "data problem"])
_patch("product.eligibility_check", keywords=["possible with us", "entity account", "offshore", "requests to invest", "private market",
                                              "buy this private fund", "trust account buy", "qualify to invest"])
_patch("exposure.screen", keywords=["exposed to", "affected by", "who is affected", "which clients are exposed", "rates moving higher",
                                   "selloff", "which households", "who in my book has", "heavily exposed", "most exposure"])
_patch("product.details_retrieve", keywords=["incentive fee", "class of shares", "top 10 holdings", "invested in one", "buy in throughout",
                                             "fund holds", "software ecosystem", "fees and redemption", "redemption terms", "fees on this fund"])
_patch("conversion.discover", keywords=["^who in my book|move,advisory,convert", "who in my book should", "which clients should move",
                                        "candidates for advisory", "should move to advisory"])
_patch("structured.terms_retrieve", keywords=["maturity terms", "term sheet", "how do they work", "what are they", "growth notes",
                                              "terms of this", "terms for"])
_intent("eligibility_evaluate", ["Can Whitaker move to Advisory?", "Is this client eligible for the Advisory program?",
                                 "Does the Varga household qualify for the managed program?", "Can this client enroll given the program minimum?"])


# v1.3 feedback round: phrasings a business author would propose after reviewing the reworded-question misses
# (vocabulary the first examples didn't cover). Added through the same intents, never as new capabilities.
def _more(label, extra):
    for i, it in enumerate(INTENTS):
        if it[0] == label:
            INTENTS[i] = it[:5] + (list(it[5]) + extra,) + it[6:]
            return
    raise KeyError(label)


_more("exposure_screen", ["Who in my book gets hurt if bond yields climb?", "Which of my clients are hit hardest by the sell-off?"])
_more("book_triage", ["What are the best next steps across my clients today?", "Show me my top actions for the day."])
_more("contact_route", ["Can you connect me with the right specialist?", "Who at the manager can answer my clients' questions?"])
_more("transfer_eligibility", ["Can we take in these positions from another firm?", "Will these holdings transfer in from the outside account?"])
_more("order_diagnose", ["The order is stuck and the button is disabled; why?", "Our approver is away; will the order still go through?"])
_more("product_search", ["What could I add that behaves differently from stocks and bonds?", "Which strategies cut volatility but keep paying income?"])
_more("product_compare", ["Should this client use one vehicle or the other? Compare them.", "Ladder or managed strategy for a large muni allocation?"])
_more("client_list_build", ["Which of my clients could use alternatives but own none?", "Which accounts sit outside the CIO ranges?"])
_more("portfolio_simulate", ["What would the account look like after moving to the target allocation?", "Which changes would cut risk, and what do we give up?"])
_more("performance_explain", ["One account behaved very differently from the rest; why?", "Why did this portfolio trail its benchmark?"])
_more("performance_reconcile", ["Why don't the performance numbers on this account line up?", "Help me understand the mismatch in reported returns."])
_more("cio_view_explain", ["How do I make the case for diversification right now?", "What's a good way to talk about the Fed with clients?"])
_more("transition_plan", ["How can a prospect with large gains join the program without a big tax bill?",
                          "Can these holdings come over in kind, and what's the target portfolio?"])
_more("concentration_options", ["A client holds a big appreciated stock elsewhere; how do we work around it?"])
_more("readiness_brief", ["Write a rationale for this recommendation that would satisfy compliance."])
_more("meeting_prep_brief", ["What should I know about this client before we meet?", "Brief me ahead of my client review."])
_more("proposal_prepare", ["A large prospect wants income and lower volatility; any suggestions for our draft allocation?"])
_more("overlap_analyze", ["Is all the international exposure coming from one of the two strategies?"])
_more("monitoring_alert_design", ["Tell me if anything my priority clients own gets a rating change."])
_patch("product.shelf_search", keywords=["what funds", "approved ways", "approved options", "strategies fit", "strategies help",
                                         "available on platform", "alternatives should i consider", "product solution",
                                         "passive income", "not correlated", "vehicle", "strategies that offer", "approved list"])
```

### 17.4 Matcher v1.3 (`studio/matcher.py`, replace the file)

Changes from 6 / 15.3:

- **TF-IDF layer.** Word 1–2-grams plus character 3–5-grams (`char_wb`) over every routing example, L2-normalised. A capability's TF-IDF score is the mean of its top two cosine similarities, skipping examples whose word set equals the excluded set (leave-one-out). `with_skill` stacks a skill's own phrases.
- **Score** = keyword hits × 4 + action synonym × 1 + domain word × 3 + best Jaccard × 4 + TF-IDF × 14. A lead cue (`^prefix`, or `^prefix|w1,w2` meaning the request starts with prefix and contains one of the words) adds 16.
- **Polite request guard.** "Can you / can we / can I / can someone …" cancels `^can` cues, so "Can you pull…" is not an eligibility question.
- **GAP guard.** A GAP capability is returned only when the generator's GAP pattern or one of its keywords matches; otherwise the best non-GAP capability wins. ("What's holding it up?" is not a holdings screen.)
- Seed accuracy skips rows whose capability is a GAP.
- Weights were chosen by a grid search on the originals with leave-one-out, never on the round-2 set.

```python
"""A small, deterministic request -> capability matcher used for routing tests in the Studio.

It scores every registered capability on the request's verb (action synonyms), subject (domain keywords),
the capability's own phrases, and word overlap with the labeled examples (intent examples and the seed
catalog questions for that capability family). It stands in for the platform's parser + matcher so a
business author can see where their example questions would land. It is not the production matcher.
"""
import re

import numpy as np
from scipy.sparse import hstack, vstack
from sklearn.feature_extraction.text import TfidfVectorizer

STOP = set("a an the of to for in on at is are be my our me i we you it this that with and or what how do does "
           "would could which who has have their they them about from by as into than more".split())

MIN_SCORE = 2.0   # below this the request is "unknown_intent" (clarify safely)
# v1.3: weights of the four signals. Tuned on the original workbook questions (leave-one-out) only; the reworded
# variants are held out and used once, to measure how well routing generalises.
W_KEYWORD, W_ACTION, W_DOMAIN_CAP, W_JACCARD, W_TFIDF = 4.0, 1.0, 3.0, 4.0, 14.0
W_LEAD = 16.0     # a cue at the start of the request ("Can <client> move…" vs "Should <client> move…")


def words(text):
    return [w for w in re.findall(r"[a-z0-9$%]+", text.lower()) if w not in STOP]


def routing_examples(reg):
    """Which intent phrasings feed routing (v1.1):
    linked ACTIVE intents -> their capability; ACTIVE intents that only *suggest* a GAP capability -> that gap (so gaps are
    still detected); RETIRED intents -> their alias's linked capability. Suggested non-gap and unlinked intents don't count:
    they aren't certified."""
    caps = reg["capabilities"]
    by_label = {i["label"]: i for i in reg["intents"]}
    out = {}
    for i in reg["intents"]:
        st = i.get("status", "ACTIVE")
        target = None
        if st == "ACTIVE" and i.get("link_status", "linked") == "linked" and i["capability"]:
            target = i["capability"]
        elif st == "ACTIVE" and i.get("link_status") == "suggested" and caps.get(i.get("suggested_capability") or "", {}).get("status") == "GAP":
            target = i["suggested_capability"]
        elif st == "RETIRED" and i.get("alias_of"):
            alias = by_label.get(i["alias_of"])
            if alias and alias.get("link_status") == "linked":
                target = alias["capability"]
        if target in caps:
            out.setdefault(target, []).extend(i["examples"])
    return out


class Matcher:
    def __init__(self, reg):
        self.reg = reg
        self.caps = {k: v for k, v in reg["capabilities"].items()}
        self.actions = {a["id"]: a["synonyms"] for a in reg["actions"]}
        self.domains = {d["id"]: d["keywords"] for d in reg["domains"]}
        ex = {}
        for cap, phrases in routing_examples(reg).items():
            ex.setdefault(cap, []).extend(phrases)
        for s in reg["seed_questions"]:
            if s["capability"] in self.caps and s["confidence"] != "Low":
                ex.setdefault(s["capability"], []).append(s["query"])
        self.examples = {k: [set(words(e)) for e in v] for k, v in ex.items()}
        # v1.3: a TF-IDF similarity layer (words and character n-grams), so differently worded requests still match
        self._doc_caps, self._doc_sets, texts = [], [], []
        for k, v in ex.items():
            for e in v:
                self._doc_caps.append(k)
                self._doc_sets.append(frozenset(words(e)))
                texts.append(e.lower())
        self._vw = TfidfVectorizer(ngram_range=(1, 2), sublinear_tf=True, stop_words=sorted(STOP), min_df=1)
        self._vc = TfidfVectorizer(analyzer="char_wb", ngram_range=(3, 5), sublinear_tf=True, min_df=1)
        self._X = self._norm(hstack([self._vw.fit_transform(texts), self._vc.fit_transform(texts)]).tocsr()) if texts else None

    @staticmethod
    def _norm(M):
        n = np.sqrt(M.multiply(M).sum(axis=1)).A.ravel()
        n[n == 0] = 1.0
        from scipy.sparse import diags
        return diags(1.0 / n) @ M

    def _vec(self, texts):
        return self._norm(hstack([self._vw.transform([t.lower() for t in texts]), self._vc.transform([t.lower() for t in texts])]).tocsr())

    def _tfidf(self, text, exclude=None):
        """Best two cosine similarities per capability against its examples (an example equal to the request is skipped)."""
        if self._X is None:
            return {}
        sims = (self._X @ self._vec([text]).T).toarray().ravel()
        per = {}
        ex = frozenset(exclude) if exclude else None
        for i, cap in enumerate(self._doc_caps):
            if ex is not None and self._doc_sets[i] == ex:
                continue
            per.setdefault(cap, []).append(sims[i])
        return {c: (lambda v: sum(v) / len(v))(sorted(v, reverse=True)[:2]) for c, v in per.items()}

    def with_skill(self, capability_ids, phrases):
        """A copy that also knows a draft skill's own 'When to use' phrasing (what releasing it would add to the
        routing catalog). Each test question is still scored without itself."""
        m = Matcher.__new__(Matcher)
        m.reg, m.caps, m.actions, m.domains = self.reg, self.caps, self.actions, self.domains
        m.examples = {k: list(v) for k, v in self.examples.items()}
        for c in capability_ids:
            m.examples.setdefault(c, []).extend(set(words(p)) for p in phrases if words(p))
        m._vw, m._vc = self._vw, self._vc
        add = [(c, p) for c in capability_ids for p in phrases if words(p)]
        m._doc_caps = self._doc_caps + [c for c, _ in add]
        m._doc_sets = self._doc_sets + [frozenset(words(p)) for _, p in add]
        m._X = vstack([self._X, self._vec([p for _, p in add])]).tocsr() if add and self._X is not None else self._X
        return m

    def score(self, text, cap_id, exclude=None, tfidf=None):
        t = " " + text.lower() + " "
        c = self.caps[cap_id]
        s = 0.0
        lead = text.lower().strip()
        # '^' marks a cue that only counts at the start of the request ("Can ..." vs "Should ...")
        # a request to the assistant ("Can you…", "Can we…", "Can someone…") is not an eligibility question
        polite = lead.startswith(("can you", "can we", "can i ", "can someone", "can somebody", "can anyone"))
        # '^prefix|w1,w2' = the request starts with prefix AND contains one of the words
        def lead_hit(k):
            pre, _, req = k[1:].partition("|")
            return lead.startswith(pre) and (not req or any(w in t for w in req.split(",")))
        s += sum(W_LEAD if k.startswith("^") and lead_hit(k) and not polite else 0.0 for k in c["keywords"])
        s += sum(W_KEYWORD for k in c["keywords"] if not k.startswith("^") and k in t)
        s += W_ACTION if any(syn in t for syn in self.actions.get(c["action"], [])) else 0.0
        s += min(W_DOMAIN_CAP, sum(1.5 for k in self.domains.get(c["domain"], []) if k in t))
        w = set(words(text))
        exs = [e for e in self.examples.get(cap_id, []) if e != exclude]
        if w and exs:
            sims = sorted((len(w & e) / len(w | e) for e in exs), reverse=True)[:2]
            s += W_JACCARD * sum(sims) / len(sims)
        if tfidf is None:
            tfidf = self._tfidf(text, exclude)
        s += W_TFIDF * tfidf.get(cap_id, 0.0)
        return s

    def rank(self, text, restrict=None, exclude=None):
        ids = restrict or [k for k, v in self.caps.items() if v["status"] != "GAP"] + \
            [k for k, v in self.caps.items() if v["status"] == "GAP"]
        tf = self._tfidf(text, exclude)
        out = sorted(((self.score(text, k, exclude, tf), k) for k in ids), reverse=True)
        return [(k, round(sc, 2)) for sc, k in out]

    def gap_confirmed(self, text, cap_id):
        """A gap is only declared when the request structurally asks for it (the gap's pattern or its own phrases),
        not because it merely sounds similar ("What's holding it up?" is not a holdings screen)."""
        from .generator import GAP_PATTERNS
        pats = [p for p, cap, _ in GAP_PATTERNS if cap == cap_id]
        if pats:
            return any(re.search(p, text, re.I) for p in pats)
        t = " " + text.lower() + " "
        return any(k in t for k in self.caps[cap_id]["keywords"] if not k.startswith("^"))

    def classify(self, text, exclude=None):
        top = self.rank(text, exclude=exclude)
        if not top or top[0][1] < MIN_SCORE:
            return "unknown_intent", top[:3]
        if self.caps[top[0][0]]["status"] == "GAP":
            if self.gap_confirmed(text, top[0][0]):
                return "capability_gap:" + top[0][0], top[:3]
            top = [x for x in top if self.caps[x[0]]["status"] != "GAP"] or top
            if top[0][1] < MIN_SCORE:
                return "unknown_intent", top[:3]
        return top[0][0], top[:3]


def seed_accuracy(reg):
    """How often the matcher lands seed questions on their catalog capability (high/medium confidence rows).
    Leave-one-out: each question is scored without itself among the examples."""
    m = Matcher(reg)
    rows = [s for s in reg["seed_questions"] if s["confidence"] != "Low" and s["capability"] in m.caps
            and m.caps[s["capability"]]["status"] != "GAP"]
    hit = sum(1 for s in rows if m.classify(s["query"], exclude=set(words(s["query"])))[0] == s["capability"])
    return hit, len(rows)
```

### 17.5 Generator change

In `GAP_PATTERNS`, the `holding.screen` regex becomes:

```
holding (?-i:[A-Z]{2,5})\b|hold[s]? (?-i:[A-Z]{2,5}) (directly|through)
```

so that "holding today" or "holding owned" no longer read as a ticker.

### 17.6 Skill library (`studio/skill_library.py`)

21 skills, each owned by its pack's owner and authored by `dana`. `load(studio)` builds each one; any clarification left unanswered gets its first option; it saves the skill if no skill with that name exists. `samples.load` calls it in both branches (fresh database or existing). Every library skill must have no blocking checks and pass all its routing tests (test 47). Copy verbatim.

```python
"""v1.3: the skill library that covers the 153-question advisor workbook (plus the two original sample skills).

Each skill is written the way a business author would write it in the Studio: picks from the registry and eight plain
English sections. Example questions come from the workbook (cleaned text); "not X" lines check the skill doesn't take a
neighbour's traffic. Ambiguous words are answered with the author's choice in `answers`; the loader fills any the
generator raises that aren't listed with the first option and records that in the note.
"""
NOT_NUMBERS = "Use only figures from tools and cite them; never estimate a number."

S = lambda name, owner, domains, actions, intents, caps, purpose, when, info, proc, exc, out, never, ex, answers=None: dict(
    picks=dict(name=name, domains=domains, actions=actions, intents=intents, capabilities=caps),
    sections=dict(purpose=purpose, when_to_use=when, information_needed=info, procedure=proc, exceptions=exc, output=out,
                  never=never, examples=ex),
    answers=answers or {}, owner=owner)

LIBRARY = [
    S("CIO perspective brief", "CIO office", ["cio_research"], ["retrieve", "explain", "compare"],
      ["cio_perspective_retrieve", "cio_view_explain", "cio_sources_compare", "literature_research"],
      ["research.current_view", "research.explain_view", "research.compare_sources", "research.literature"],
      "Give the advisor the CIO's current view on a topic, what changed, and how to explain it, with citations to the "
      "source publications so the advisor never has to search across them.",
      "What is the CIO's view on a market topic?\nWhat changed in CIO guidance recently?\nHow should I explain the CIO view to a client?\n"
      "Which of the firm's publications covers this?",
      "The topic or asset class.\nThe client context, if the advisor wants it framed for a client.",
      "Find the most recent CIO publications on the topic.\nSummarise the view and the key takeaways in plain words.\n"
      "If asked what changed, compare the current view with the previous one and name the change.\n"
      "When framing for a client, keep the CIO's meaning and add the required disclosure.",
      "If no current CIO publication covers the topic, say so and do not fill the gap with a general market view.\n"
      "If sources disagree or are stale, name both and show them as needs review.",
      "Summary\nKey takeaways\nWhat changed\nCitations",
      "Never present a personal market forecast as the CIO's view.\nNever give a view without citing its source.",
      "What is CIO’s current view on rates? | research.current_view\n"
      "What changed in CIO guidance since last month? | research.compare_sources\n"
      "How should I explain inflation and the Fed to a conservative client? | research.explain_view\n"
      "Draft an email explaining recent market volatility to this client. | not communication.compose"),
    S("Client message draft", "Advisor practice", ["client_engagement"], ["compose"], ["client_message_compose"],
      ["communication.compose"],
      "Draft client-ready messages (emails, notes, talking points, scripts) grounded in CIO guidance, in the tone the "
      "advisor asks for, with the disclosures the content needs.",
      "Draft an email or note for a client.\nCreate talking points or a call script.\nRewrite a message for a different client or tone.",
      "The purpose of the message and the audience.\nAny client context the advisor gives (risk tolerance, tax sensitivity).",
      "Ground every market statement in a cited CIO source.\nMatch the requested length, format and tone.\n"
      "Add the disclosures that apply to the content.\nShow the draft to the advisor; the advisor decides what is sent.",
      "If the message needs a figure that no tool provides, leave a placeholder and say so.\n"
      "If the request would make a promise about returns, stop and explain why it can't be written.",
      "Draft\nDisclosures\nSources used",
      "Never send anything; the advisor sends.\nNever promise or predict returns.",
      "Draft an email explaining recent market volatility to this client. | communication.compose\n"
      "Create talking points for my call this afternoon. | communication.compose\n"
      "Rewrite this explanation to be more technical. | communication.compose\n"
      "What is CIO’s current view on rates? | not research.current_view"),
    S("Cash and liquidity options", "Portfolio analytics", ["liquidity"], ["prepare"], ["cash_options"], ["liquidity.cash_options"],
      "Lay out CIO-aligned options for a client's cash, balancing yield and access, with trade-offs and constraints the "
      "advisor can explain.",
      "What can a client do with a large cash balance?\nHow do I structure cash for different time horizons?\nWhat does the CIO say about cash and liquidity?",
      "The amount of cash and when the client may need it.\nThe client's objectives and restrictions.",
      "Start from the CIO's current guidance on cash and short-term fixed income.\n"
      "Group approved options by liquidity: daily, a few months, a year or more.\n"
      "Show the trade-off between yield and access for each group.\nExplain the options in client-ready language.",
      "If the client's liquidity needs are missing, ask for them before suggesting a structure.\n"
      "If an option's current yield is unknown, say so and do not estimate it.",
      "Options\nTrade-offs\nConstraints\nClient explanation\nCitations",
      "Never recommend a product that isn't on the approved shelf.\nNever quote a yield the tools did not provide.",
      "My client has $2M in cash. What options balance yield and liquidity? | liquidity.cash_options\n"
      "What is the latest CIO guidance on cash and liquidity? | liquidity.cash_options\n"
      "Show me clients with unusually high cash balances and suggested CIO-aligned outreach. | not monitoring.book_screen",
      answers={"cash": "total cash held"}),
    S("Concentrated position options", "Portfolio analytics", ["concentrated_positions"], ["prepare"], ["concentration_options"],
      ["concentration.options"],
      "Lay out the approved ways to manage a concentrated or low-basis stock position (staged sales, hedging, exchange "
      "funds, direct indexing, gifting) with tax considerations, eligibility and trade-offs.",
      "My client has a concentrated stock position; what can we do?\nHow can a client hedge or protect a large single-stock holding?\n"
      "How do we diversify a low-basis position tax-efficiently?",
      "The position, its value and cost basis.\nThe client's tax situation and goals, and any lock-up or restriction.",
      "Review the household to confirm the concentration and the accounts involved.\n"
      "List the approved approaches that fit, with eligibility and minimums.\n"
      "Show the tax considerations of each approach using the tax engine.\n"
      "Explain the trade-offs in client-ready language with CIO citations.",
      "If cost basis is missing, say which lots and do not estimate the tax.\n"
      "If the position is restricted or under lock-up, say which approaches are unavailable and why.",
      "Options\nTax considerations\nEligibility\nTrade-offs\nClient rationale\nCitations",
      "Never place a trade or a hedge.\nNever estimate tax without the tax engine.",
      "My client has a concentrated position. What CIO-aligned hedging options exist? | concentration.options\n"
      "Want options strategies to help give some downside protection to concentrated positions. | concentration.options\n"
      "What CIO guidance is relevant for concentrated positions? | concentration.options\n"
      "Alert me to concentration risk above thresholds and suggested next conversations. | not monitor.subscription_manage",
      answers={"concentrat": "share of household assets", "taxes": "limit gains in a transition"}),
    S("Market impact on my book", "CIO office", ["cio_research", "portfolio"], ["evaluate", "discover"],
      ["cio_impact_assess", "exposure_screen"], ["cio.impact_assess", "exposure.screen"],
      "Show which of the advisor's clients a market move or CIO update affects, why, and what the CIO suggests doing, "
      "using household exposures rather than guesses.",
      "Which of my clients are affected by today's market move?\nWho in my book is exposed to rising rates?\nWhat does today's CIO update mean for my clients?",
      "The market event or CIO update.\nThe advisor's book.",
      "Identify the exposure the event touches (sector, region, duration).\nScreen the advisor's book on that exposure.\n"
      "Explain the impact for each affected client with the CIO's suggested response and citations.",
      "If a client's exposure data is missing, list the client as couldn't check.\n"
      "If the event needs position-level data that isn't available, say so and stop.",
      "Impacted clients\nExposure values\nCouldn't check\nCIO response\nCitations",
      "Never contact the client.\nNever rank clients as a recommendation to trade.",
      "Is today’s tech selloff going to impact my client book? |\n"
      "Which clients are exposed to rates moving higher? | exposure.screen\n"
      "Which of my clients are impacted by today’s CIO update, and what should I do about it? | cio.impact_assess\n"
      "What is CIO’s current view on rates? | not research.current_view"),
    S("Security research", "CIO office", ["securities"], ["retrieve"], ["security_data_retrieve"], ["research.security_data"],
      "Answer questions about an individual security or issuer (earnings, estimates, ratings, credit spreads, short "
      "interest, news) from market data, with sources and dates.",
      "What are analysts expecting for this stock?\nHas this issuer's rating or outlook changed?\nWhat news is moving this stock today?",
      "The security or issuer.\nThe period, if the advisor names one.",
      "Pull the requested data from market data tools.\nState the date and source of every figure.\nSummarise what changed and the main risks in plain words.",
      "If the data is unavailable for the security, say so and do not estimate it.\nIf figures are stale, show the date and mark them needs review.",
      "Summary\nFigures with dates\nSources",
      "Never give a buy or sell opinion.\nNever present data without its date and source.",
      "What is the next earnings date and what is consensus expecting? | research.security_data\n"
      "Did any major ratings agencies change outlook or watch status for this bond issuer? | research.security_data\n"
      "Alert me when a credit rating changes for a holding owned by prioritized clients. | not monitor.subscription_manage"),
    S("Portfolio insight", "Portfolio analytics", ["portfolio"], ["explain", "compute"],
      ["portfolio_review_explain", "analysis_compute", "overlap_analyze"],
      ["portfolio.review", "portfolio.analytics_compute", "portfolio.overlap_analyze"],
      "Interpret a portfolio for the advisor (alignment with the CIO view, exposures, concentration, correlation, "
      "overlap between strategies) with clear explanations and the figures behind them.",
      "Explain this portfolio's exposures and risks.\nRun an analysis on this portfolio, such as correlation or back-tested history.\n"
      "How much do these strategies overlap?",
      "The household or account, or the strategies to compare.\nThe benchmark or period, if relevant.",
      "Review the portfolio's allocation and exposures against the CIO view.\nRun the requested analytics with the analytics tools.\n"
      "Explain what stands out and why it matters, in client-ready language.\nLabel any back-tested figure as hypothetical.",
      "If holdings or benchmark data are missing, say what is missing and mark the result needs review.\n"
      "If a figure would need data the tools don't have, say so and do not estimate it.",
      "Interpretation\nKey figures\nAssumptions\nCitations",
      "Never present back-tested results as actual performance.\nNever trade or rebalance.",
      "How should I explain this client’s rate sensitivity and duration exposure? | portfolio.review\n"
      "What is the CIO-aligned way to explain concentration risk in this portfolio? | portfolio.review\n"
      "Are you able to run a correlation analysis for the client’s (CLIENT-A) equities to the S&P and to the Russell 3000 by chance? | portfolio.analytics_compute\n"
      "How should I explain the key performance drivers in this portfolio to the client? | not portfolio.performance_explain",
      answers={"concentrat": "share of household assets"}),
    S("Performance explanation", "Portfolio analytics", ["portfolio"], ["explain"], ["performance_explain", "performance_reconcile"],
      ["portfolio.performance_explain", "portfolio.performance_reconcile"],
      "Explain what drove a portfolio's performance and why reported numbers can differ from a manager's statement, in "
      "client-ready language with the data and assumptions behind it.",
      "What drove this portfolio's performance?\nWhy did this account lag its benchmark?\nWhy do our performance numbers differ from the manager's?",
      "The household or account and the period.\nThe benchmark, if the advisor names one.",
      "Break performance down by the drivers the analytics tools provide (sector, allocation, selection).\n"
      "For differences in reported numbers, check timing, distributions, fees and tax lots in the account activity.\n"
      "Explain the drivers and what to confirm, then suggest how to message the client.",
      "If the period or benchmark is missing, ask for it before explaining.\nIf activity data is incomplete, say what is missing and mark the result needs review.",
      "Drivers\nWhat to confirm\nClient explanation",
      "Never blame a manager without evidence.\nNever estimate performance figures.",
      "How should I explain the key performance drivers in this portfolio to the client? | portfolio.performance_explain\n"
      "What CIO-aligned narrative explains underperformance versus benchmark? | portfolio.performance_explain\n"
      "How should I explain this client’s rate sensitivity and duration exposure? | not portfolio.review",
      answers={"underperform": "return vs benchmark this year"}),
    S("Rebalance scenarios", "Portfolio analytics", ["portfolio"], ["compute"], ["portfolio_simulate"], ["portfolio.compare_scenario"],
      "Show what a portfolio would look like after a rebalance or reallocation toward CIO targets, before and after, "
      "with the trade-offs and tax effects the advisor should explain.",
      "What happens if we rebalance toward CIO targets?\nWhich reallocations would reduce risk, and what are the trade-offs?",
      "The household or account.\nThe target allocation or the change being considered.",
      "Model the current and proposed allocations with the scenario tool.\nShow the change in risk, exposures and estimated tax.\nExplain the trade-offs in client-ready language.",
      "If cost basis is missing, say which lots and do not estimate the tax.\nIf the target allocation is not given, ask for it.",
      "Before and after\nTrade-offs\nTax effect\nAssumptions",
      "Never place a trade.\nNever present a scenario as a recommendation without the advisor's review.",
      "Show before-and-after if we rebalance toward CIO targets, and explain the trade-offs. | portfolio.compare_scenario\n"
      "What reallocations would reduce risk while staying CIO-aligned, and what trade-offs should I explain? | portfolio.compare_scenario\n"
      "Build a proposal based on CIO’s current model allocation. | not proposal.prepare"),
    S("Product shortlist", "Product governance", ["products"], ["retrieve"], ["product_search"], ["product.shelf_search"],
      "Find approved products and strategies on the shelf that fit an objective, with the rationale and links to due "
      "diligence, so the advisor can move quickly from goal to options.",
      "What approved products fit this objective?\nWhat are approved ways to get a given exposure?\nWhat should replace a manager on hold?",
      "The objective or exposure.\nAny client constraints (tax sensitivity, minimums, eligibility).",
      "Search the approved shelf for products that fit the objective.\nNote eligibility constraints and minimums for each.\n"
      "Give a short rationale and link the due diligence reference.",
      "If no approved product fits, say so and do not suggest off-shelf products.\nIf a product's status is under review, show it as needs review.",
      "Shortlist\nEligibility notes\nRationale\nDue diligence links",
      "Never suggest a product that isn't on the approved shelf.\nNever rank products as the best for the client.",
      "What funds are available in large cap growth? | product.shelf_search\n"
      "What are approved ways to get small cap exposure? | product.shelf_search\n"
      "Which CIO-recommended strategies fit an income objective? | product.shelf_search\n"
      "Compare SMA vs ETF vs mutual fund for this client. | not product.compare",
      answers={"best": "compare on stated criteria"}),
    S("Product comparison", "Product governance", ["products"], ["compare"], ["product_compare"], ["product.compare"],
      "Compare vehicles or strategies side by side (cost, tax, liquidity, risk, eligibility) so the advisor can explain "
      "the trade-offs for a specific client.",
      "Compare two or more vehicles or strategies for this client.\nWhen does one approach make sense over another?",
      "The options to compare.\nThe client's priorities (tax, cost, liquidity, income).",
      "Retrieve the attributes of each option from the shelf.\nCompare them on the client's priorities.\nExplain the trade-offs in client-ready language with citations.",
      "If an attribute is unknown for an option, say so and do not estimate it.\nIf the client's priorities are not given, ask before weighting the comparison.",
      "Comparison\nTrade-offs\nEligibility\nCitations",
      "Never declare one option best for the client.\nNever suggest an off-shelf product.",
      "Compare SMA vs ETF vs mutual fund for this client. | product.compare\n"
      "Client is tax-sensitive. When does direct indexing make sense vs ETF? | product.compare\n"
      "What funds are available in large cap growth? | not product.shelf_search",
      answers={"best": "compare on stated criteria"}),
    S("Fund details and eligibility", "Product governance", ["products"], ["retrieve", "evaluate"],
      ["product_details", "investor_eligibility"], ["product.details_retrieve", "product.eligibility_check"],
      "Answer detailed questions about an approved fund (fees, share classes, liquidity windows, holdings, manager "
      "commentary) and whether a given investor or entity can buy it.",
      "What are this fund's fees, share class and liquidity terms?\nWhat does this fund hold?\nCan this client or entity invest in this product?",
      "The fund or product.\nThe investor or entity type, for eligibility questions.",
      "Retrieve the fund's terms and holdings from the shelf.\nFor eligibility, check the investor and entity rules.\nSummarise in plain words with links to the offering documents.",
      "If eligibility can't be determined, show it as needs review and name the missing information.\nIf a term is not in the offering documents, say so.",
      "Fund terms\nHoldings\nEligibility\nCitations",
      "Never say an investor is eligible when eligibility is unknown.\nNever accept an order.",
      "Regarding Private Fund A, what is the incentive fee? What class of shares am I buying? Can I buy in throughout the year? | product.details_retrieve\n"
      "What percentage of Private Fund A is invested in one private company? Can you provide a breakdown of the top 10 holdings and weights? | product.details_retrieve\n"
      "What funds are available in large cap growth? | not product.shelf_search"),
    S("Decision readiness brief", "Program management", ["portfolio", "compliance"], ["prepare", "retrieve"],
      ["readiness_brief", "disclosures_retrieve"], ["decision.readiness_brief", "compliance.disclosures_retrieve"],
      "Prepare the advisor for a client decision: risks, benefits and trade-offs, the eligibility checks and approvals to "
      "confirm, the disclosures required, and a follow-through checklist suitable for client notes.",
      "Summarise the trade-offs of this recommendation.\nWhat should I confirm before presenting?\nWhich disclosures go with this recommendation?\nCreate a decision summary for the file.",
      "The recommendation being considered.\nThe client and accounts in scope.",
      "Review the household and the recommendation.\nList risks, benefits and trade-offs in plain words.\nCheck eligibility and list approvals to confirm.\n"
      "Retrieve the required disclosures.\nProduce a follow-through checklist.",
      "If eligibility is unknown, show it as needs review and name the missing information.\nIf the recommendation is not described, ask for it before preparing the brief.",
      "Decision summary\nEligibility checks\nDisclosures\nFollow-through checklist",
      "Never submit the recommendation.\nNever create tasks without the advisor's confirmation.",
      "Summarize the decision trade-offs I should discuss with the client. | decision.readiness_brief\n"
      "What disclosures should accompany this recommendation? | compliance.disclosures_retrieve\n"
      "List the key risks, benefits, and trade-offs of this recommendation. | decision.readiness_brief\n"
      "Draft a post-meeting recap and next steps note. | not communication.compose"),
    S("Meeting prep", "Advisor practice", ["client_engagement", "portfolio"], ["prepare", "explain"],
      ["meeting_prep_brief", "change_review"], ["meeting.prepare", "portfolio.change_review"],
      "Prepare the advisor for a client meeting: objectives and constraints, what changed since the last review, "
      "portfolio risks and the topics to cover, in standard sections with client-specific content.",
      "Prepare me for a client meeting.\nWhat changed since the last review?\nBuild a meeting book with standard sections.",
      "The client and the meeting date.\nThe date of the last review, for change questions.",
      "Gather the client's objectives, constraints and open items.\nCompare the household with the last review and list material changes.\n"
      "Summarise portfolio risks and suggest topics to cover.",
      "If the last review date is unknown, ask for it before listing changes.\nIf client data is incomplete, say what is missing.",
      "Objectives and constraints\nWhat changed\nRisks\nTopics to cover",
      "Never contact the client.\nNever schedule anything.",
      "Can you generate a meeting book with standard sections + custom content? | meeting.prepare\n"
      "What changed since the last review? | portfolio.change_review\n"
      "Summarize the decision trade-offs I should discuss with the client. | not decision.readiness_brief"),
    S("Proactive alerts", "Advisor practice", ["opportunities"], ["monitor", "prepare"],
      ["monitoring_alert_design", "book_triage"], ["monitor.subscription_manage", "book.triage"],
      "Set up watches that notify the advisor when something material changes for clients or products (drift, "
      "concentration, ratings, fees, CIO guidance) and surface the next-best actions across the book.",
      "Notify me when a portfolio drifts or a threshold is crossed.\nLet me know when a rating or fee changes for products my clients own.\nWhat are the next-best actions across my book?",
      "What to watch and the threshold.\nWhich clients or products are in scope.",
      "Confirm what to watch, the threshold and the scope with the advisor.\nSet up the watch once the advisor confirms.\n"
      "When a watch fires, list the affected clients with the reason and supporting evidence.",
      "If the threshold is not given, use the policy value and say which one.\nIf the data needed for a watch is missing, say so and don't set it up.",
      "Watch summary\nAffected clients\nReasons\nEvidence",
      "Never trade or contact clients.\nNever set up a watch the advisor hasn't confirmed.",
      "Notify me when portfolios drift beyond CIO targets and provide a client-ready rationale. | monitor.subscription_manage\n"
      "Notify me when a fund expense ratio changes for products in my book. | monitor.subscription_manage\n"
      "Surface next-best-actions across my book with supporting CIO citations. | book.triage\n"
      "Which of my clients are impacted by today’s CIO update, and what should I do about it? | not cio.impact_assess"),
    S("Transition planning", "Program management", ["brokerage_transition", "portfolio"], ["prepare"], ["transition_plan"],
      ["transition.prepare"],
      "Plan how to move assets into a managed strategy or program tax-efficiently: in-kind versus liquidation, overlap "
      "with the target, sequencing, and the tax impact, with a client-ready explanation.",
      "How do we move this account into a managed strategy without big capital gains?\nCan these assets transfer in kind, and what is the target?\nWhat is the tax impact of the transition?",
      "The accounts and holdings to move.\nThe target strategy or program, and the client's tax situation.",
      "Check program eligibility and minimums.\nCompare the holdings with the target for overlap.\nDecide which positions move in kind and which are sold, with estimated tax from the tax engine.\n"
      "Propose a sequence and explain it in client-ready language.",
      "If cost basis is missing, say which lots and do not estimate the tax.\nIf the target strategy is not known, ask which one before planning.",
      "Transition plan\nIn-kind and sale breakdown\nTax impact\nSequence\nClient explanation",
      "Never submit the transition.\nNever estimate tax without the tax engine.",
      "Can the prospect’s assets transfer, and what is the proposed target portfolio? | transition.prepare\n"
      "Please take a look at account ACCT-X6. We are going to be adding about $600000 to this account and I would like to move from taxable to muni bonds without selling the stocks and creating cap gains. What would you recommend? | transition.prepare\n"
      "Build a proposal based on CIO’s current model allocation. | not proposal.prepare",
      answers={"move": "plan the transition", "taxes": "limit gains in a transition"}),
    S("Proposal builder", "Program management", ["brokerage_transition"], ["prepare"], ["proposal_prepare"], ["proposal.prepare"],
      "Draft a proposal narrative based on the CIO model allocation and the client's objectives, with the supporting "
      "rationale and source references, for the advisor to review.",
      "Build a proposal based on the CIO model.\nPut together recommendations for a prospect's objectives.",
      "The client's or prospect's objectives and constraints.\nThe model allocation to base it on.",
      "Start from the CIO model allocation.\nAdapt it to the stated objectives and constraints.\nWrite the proposal narrative with CIO rationale and references.",
      "If objectives are missing, ask for them before drafting.\nIf statements or documents are needed, say so: document reading isn't available yet.",
      "Proposal narrative\nAllocation\nRationale\nReferences",
      "Never submit the proposal.\nNever present the draft as final advice.",
      "Build a proposal based on CIO’s current model allocation. | proposal.prepare\n"
      "Help me put together a proposal for a new prospect's objectives. | proposal.prepare\n"
      "Show before-and-after if we rebalance toward CIO targets, and explain the trade-offs. | not portfolio.compare_scenario"),
    S("Structured notes", "Structured products desk", ["structured_products"], ["retrieve", "compute", "compose"],
      ["structured_terms_retrieve", "note_payout", "note_message", "note_practice_report"],
      ["structured.terms_retrieve", "structured.payout_compute", "structured.compose", "structured.practice_report"],
      "Answer structured note questions: terms and definitions, exact maturity payouts, reinvestment rationale and "
      "talking points, and the practice's allocation history, citing the term sheets.",
      "What are the terms of this note?\nHow much will this note pay at maturity?\nGive me a rationale for reinvesting into these notes.\nHow much has our team allocated to each note?",
      "The note or notes, and the calculation date for payouts.\nThe practice and period, for allocation history.",
      "Retrieve the term sheet for each note.\nCalculate payouts with the payout tool using observation values.\nWrite rationale and talking points aligned to the CIO view.\nCite the term sheet for every term.",
      "If observation values are not yet available, say so and do not estimate the payout.\nIf a term sheet can't be found, say so and stop.",
      "Terms\nPayout\nRationale\nCitations",
      "Never estimate a payout without observation values.\nNever accept an order.",
      "Can you send the maturity terms for NOTE-F and NOTE-G. | structured.terms_retrieve\n"
      "I’m looking for information on growth notes: what are they, how do they work in practice, what types of clients do they make sense for and can you provide an example of a popular one right now? | structured.terms_retrieve\n"
      "Compare a structured note vs an SMA for this client. | not product.compare"),
    S("Operations help", "Operations", ["operations"], ["troubleshoot_route", "evaluate", "explain"],
      ["procedure_lookup", "order_diagnose", "transfer_eligibility", "activity_explain"],
      ["ops.procedure_lookup", "ops.order_status_diagnose", "custody.transfer_eligibility", "account.activity_explain"],
      "Help with operational questions: enrollment steps, stuck orders, whether positions can transfer in, and why an "
      "account activity happened, with the procedure references and the escalation path.",
      "How do I enroll in this program or strategy?\nWhy is this order stuck?\nCan we receive these positions from another firm?\nWhy was tax withheld from this payment?",
      "The account, order or program.\nWhat has been done so far.",
      "Look up the current procedure.\nCheck the order's status, approvals and deadlines.\nCheck whether the positions can be received and held.\nGive the steps in order and the escalation path.",
      "If the procedure isn't documented, say so and give the escalation path.\nIf an order's status can't be read, say so and do not guess the cause.",
      "Answer\nSteps\nEscalation path\nReferences",
      "Never submit or change an order.\nNever promise an exception.",
      "What are the steps to enroll in an advisory program account? | ops.procedure_lookup\n"
      "If we are enrolling a new account in a third-party tax overlay do we need to have the cash in first or can we enroll in the strategy ahead of time? | ops.procedure_lookup\n"
      "Do you have a rep’s name at the direct-indexing manager I could call? | not ops.contact_route"),
    S("Contacts and issues", "Operations", ["operations"], ["troubleshoot_route", "retrieve", "act"],
      ["contact_route", "resource_locate", "issue_report"], ["ops.contact_route", "ops.locate_resource", "ops.issue_report"],
      "Point the advisor to the right person or resource (specialists, wholesalers, reports) and log platform or data "
      "issues to support once the advisor confirms.",
      "Who should I talk to about this?\nWhere can I find this report or list?\nThere's a data problem on the platform.",
      "What the advisor needs, or the issue seen.\nAny examples of the issue.",
      "Find the right contact or resource from the routing directory.\nFor issues, summarise the problem with examples.\nLog the issue to support only after the advisor confirms.",
      "If no contact is listed, give the escalation path.\nIf the issue details are missing, ask for an example before logging it.",
      "Contact or resource\nIssue summary\nRouting",
      "Never contact a third party on the advisor's behalf.\nNever log an issue without the advisor's confirmation.",
      "Do you have a rep’s name at the direct-indexing manager I could call? | ops.contact_route\n"
      "Is there somebody on your team or at the firm in general in the high-net-worth space that can speak to all the following topics: Family Office, the family wealth center, Philanthropic Services & More UHNW items. | ops.contact_route\n"
      "What are the steps to enroll in an advisory program account? | not ops.procedure_lookup"),
    S("Tax checks", "Portfolio analytics", ["tax_management"], ["evaluate", "discover"], ["wash_sale_check", "harvest_screen"],
      ["tax.wash_sale_assess", "tax.harvest_screen"],
      "Check tax questions with the tax engine: wash sale risk across accounts and tax-loss harvesting candidates, with "
      "what to confirm before acting.",
      "Could this trade cause a wash sale?\nWhich clients have losses to harvest?",
      "The security and the accounts involved, including outside accounts the advisor knows about.",
      "Check recent and planned purchases and reinvestments across accounts.\nApply the wash sale rules with the tax engine.\nList what the advisor should confirm before acting.",
      "If activity in an outside account is unknown, say so and mark the result needs review.\nIf cost basis is missing, say which lots and do not estimate the tax.",
      "Verdict\nDrivers\nWhat to confirm",
      "Never give tax advice beyond the tool's result.\nNever place a trade.",
      "I have a client that is looking to invest funds in the research-based income and growth strategy however owns VZ in a self-directed account and reinvests the dividends. He wants to confirm that this could potentially cause a wash sale correct? | tax.wash_sale_assess\n"
      "Would buying this fund trigger a wash sale for my client? | tax.wash_sale_assess\n"
      "What funds are available in large cap growth? | not product.shelf_search"),
]


def load(studio):
    """Save every library skill as a draft (by dana) if it doesn't exist yet. Returns the skill ids."""
    from . import db
    have = {s["skill_id"] for s in db.list_skills(studio.con)}
    out = []
    for s in LIBRARY:
        picks, sections, answers = s["picks"], s["sections"], dict(s["answers"])
        spec, _, _ = studio.build(picks, sections, answers, s["owner"])
        for c in spec["clarifications"]:      # an unanswered wording question: the author's default choice
            answers.setdefault(c["term"], c["options"][0])
        if spec["skill_id"] not in have:
            studio.save("dana", picks, sections, answers, s["owner"], note="skill library v1.3")
        out.append(spec["skill_id"])
    return out
```

### 17.7 Coverage evaluator, report and screen

`studio/coverage_bank.py` (copy verbatim):

```python
"""v1.3: does the registry and skill library meet every workbook question, and questions worded differently?

For each of the 153 questions: the capability (its status and tools), the intent (linked?), the skill (exists, no
blocking checks, includes the capability), attachments needed, and where the router sends the original question
(leave-one-out) and its reworded variant (held out). Round 2 is a fresh held-out set measured once.
"""
import json
from pathlib import Path

from . import db
from .matcher import Matcher, words

ROOT = Path(__file__).resolve().parent.parent


def load_bank():
    return json.load(open(ROOT / "data" / "question_bank.json"))


def load_round2():
    return json.load(open(ROOT / "data" / "question_bank_round2.json"))


def skill_status(st):
    out = {}
    for s in db.list_skills(st.con):
        v = db.latest(st.con, s["skill_id"])
        spec, chk, tests = st.build(v["picks"], v["sections"], v["answers"], v["spec"]["owner"], v["version"])
        out[s["skill_id"]] = dict(caps={c["id"] for c in spec["capabilities"]}, blocks=[c["code"] for c in chk if c["severity"] == "BLOCK"],
                                  tests_passed=sum(t["passed"] for t in tests), tests=len(tests), status=v["status"],
                                  tools=set(spec["tools_allowed"]))
    return out


def cap_to_skill(bank):
    m = {}
    for b in bank:
        if b["skill"]:
            m.setdefault(b["capability"], b["skill"])
    m.setdefault("tax.harvest_screen", "tax-checks")
    return m


def evaluate(st):
    bank, r2 = load_bank(), load_round2()
    reg = st.reg
    caps, tools = reg["capabilities"], set(reg["tools"])
    intents = {i["label"]: i for i in reg["intents"]}
    skills = skill_status(st)
    c2s = cap_to_skill(bank)
    m = Matcher(reg)
    rows = []
    for b in bank:
        cap = caps.get(b["capability"])
        it = intents.get(b["intent"])
        sk = skills.get(b["skill"]) if b["skill"] else None
        exp = b["capability"] if cap and cap["status"] != "GAP" else "capability_gap:" + b["capability"]
        got_o, _ = m.classify(b["query"], exclude=set(words(b["query"])))
        got_r, _ = m.classify(b["reworded"])

        def skill_ok(got):
            if b["skill"] is None:
                return got == exp
            return c2s.get(got) == b["skill"]
        problems = []
        if not cap:
            problems.append("capability missing")
        elif cap["status"] == "GAP":
            problems.append("capability is a registered gap")
        if cap and not set(cap["tools"]) <= tools:
            problems.append("tool missing")
        if not it:
            problems.append("intent missing")
        elif it.get("link_status") not in ("linked",) and not (cap and cap["status"] == "GAP"):
            problems.append("intent not linked")
        if b["skill"]:
            if not sk:
                problems.append("skill missing")
            else:
                if sk["blocks"]:
                    problems.append("skill has blocking checks: " + ",".join(sk["blocks"]))
                if b["capability"] not in sk["caps"]:
                    problems.append("skill doesn't include the capability")
        covered = not problems
        rows.append(dict(id=b["id"], section=b["section"], query=b["query"], reworded=b["reworded"], skill=b["skill"] or "(gap)",
                         intent=b["intent"], action=b["action"], domain=b["domain"], capability=b["capability"],
                         capability_status=cap["status"] if cap else "missing", tools=", ".join(cap["tools"]) if cap else "",
                         needs_attachment=b["needs_attachment"], covered=covered, problems="; ".join(problems),
                         route_original=got_o, original_ok=skill_ok(got_o), route_reworded=got_r, reworded_ok=skill_ok(got_r),
                         expected_output=b["expected_output"]))
    r2rows = []
    for r in r2:
        got, _ = m.classify(r["query"])
        r2rows.append(dict(skill=r["skill"], capability=r["capability"], query=r["query"], routed=got, ok=c2s.get(got) == r["skill"]))
    n = len(rows)
    summary = dict(
        questions=n, covered=sum(r["covered"] for r in rows), gaps=sum(r["capability_status"] == "GAP" for r in rows),
        needs_attachment=sum(r["needs_attachment"] for r in rows),
        draft_capability=sum(r["capability_status"] == "DRAFT" for r in rows), active_capability=sum(r["capability_status"] == "ACTIVE" for r in rows),
        original_ok=sum(r["original_ok"] for r in rows), reworded_ok=sum(r["reworded_ok"] for r in rows),
        round2_ok=sum(r["ok"] for r in r2rows), round2=len(r2rows),
        skills=len({r["skill"] for r in rows if r["skill"] != "(gap)"}),
        skills_clean=sum(1 for k, v in skills.items() if not v["blocks"] and v["tests_passed"] == v["tests"]), skills_total=len(skills),
        capabilities=len(caps), tools=len(tools), intents=len([i for i in reg["intents"] if i["capability"] or i.get("suggested_capability")]),
        domains=len(reg["domains"]), actions=len(reg["actions"]))
    return dict(summary=summary, rows=rows, round2=r2rows, skills=skills)
```

A question is **covered** when its capability exists and is not a GAP, has tools, its intent exists and is linked, and its skill exists, has no blocking checks and includes the capability. `route_original` is leave-one-out; `route_reworded` scores the held-out reworded text; both count as right when the routed capability belongs to the expected skill (`cap_to_skill`).

`prove_coverage.py` writes `docs/question-coverage.md` (summary, by skill, by section, what was added, reworded misses, round-2 misses, attachment questions, every question) and `docs/question-coverage.xlsx` (sheets Summary with live COUNTIF formulas, Coverage, Round 2, Skills; Arial; header row green `1B6B4F`, frozen, filtered). It exits non-zero if fewer than 152 questions are covered.

**Registry → Workbook coverage tab.** A "Run the coverage check" button runs the evaluator and shows five metrics (Covered, Registered gaps, On DRAFT capabilities, Reworded → right skill, Never-seen wording → right skill), a toggle "Only show problems and routing misses", and a table: id, section, question, skill, intent, capability, status, tools, covered, original_ok, reworded, reworded_ok, routed_to.

### 17.8 Acceptance tests (add to 12, 15.11 and 16.8)

Changed values:

| # | Was | Now |
|---|---|---|
| 1 | 12 domains | 16 domains (still 11 actions, 8 packs, 153 seed questions) |
| 14 | `n == 105` and `hit >= 40` | `n == 152` and `hit >= 135` (reference gives 142) |
| 16 | 34 linked, 1 suggested, 2 system | 52 linked, 2 suggested (`holding_screen`, `wealth_planning`), 2 system |
| 17 | client_list_build S ≈ 0.151; I07 vs cio_perspective_retrieve | `idle_cash_screen` DUP (S ≈ 0.296, R = 0.6); `client_list_build` OVERLAP (S ≈ 0.146); no I07 row; prefill `monitoring.book_screen` |
| 29 | 3 unknown, 2 + 1 gap; import → gap total 7 | demand seeded = {{`capability_gap:planning.wealth_strategies`: 1}}; backlog unknown 0, gap 1, unlinked 2; import the same two rows → (1 logged, 1 routed) and gap total 5 |

New tests (`tests/test_coverage.py`, one module-scoped temp Studio with `samples.load`). Supply your own banned list for test 51:

| # | Test | Expected |
|---|---|---|
| 46 | Every question covered | the only uncovered row is (`C136`, "capability is a registered gap") |
| 47 | Library skills clean | 23 skills; none has a BLOCK; every routing test passes |
| 48 | Registry has what the questions need | (actions, domains, capabilities, tools) = (11, 16, 55, 67); every non-GAP question has tools |
| 49 | Routing minimums | originals ≥ 140/153 (reference 145), reworded ≥ 135/153 (142), round 2 ≥ 30/44 (32) |
| 50 | GAP guard | "Who holds NORV directly or through funds?" → `capability_gap:holding.screen`; "The order has been pending for two weeks. What's holding it up?" → not a gap; "Can a prospect selling a commercial property use a DST?" → `capability_gap:planning.wealth_strategies` |
| 51 | Question text is clean | no banned identifier in query, reworded, problem, expected_output or section of the three data files. Banned words and 2–3 word phrases are stored as truncated SHA-256 hashes (so the test file doesn't spell them), plus account-number shapes |
| 52 | The scan works | made-up planted words (added to the hash list for the test) and planted account-number shapes are caught; "an MLP position on the dashboard" is not |

### 17.9 Build order for v1.3

1. Append the registry block (17.3) and change the GAP pattern (17.5). Run test 1.
2. Replace the matcher (17.4). Run tests 13 and 14.
3. Write `data/question_bank.json`, `data/question_bank_round2.json` and the curated seed labels from Appendices A–C (or run `tools/build_question_bank.py`). Run tests 16, 17 and 29.
4. Add the skill library and the `samples.load` call. Run test 47 and the v1 to v1.2 regression.
5. Add the evaluator, `prove_coverage.py` and the screen tab. Run tests 46–52, then the whole suite.

### 17.10 Limits

- **Router.** The stand-in router reaches about 73% on brand-new wordings. Do not tune it against round 2; add new held-out sets instead.
- **DRAFT capabilities.** 113 of the 152 answerable questions rest on DRAFT capabilities: they are taxonomy-complete, but engineering still has to certify them (runtime handlers, data contract, tests) before release. Only 6 capabilities have test-lab handlers today.
- **Attachments.** 7 questions need a document read. They route correctly, but document extraction is still a GAP.
- **Labels.** Curated by one pass for the demo. A business owner should confirm them.

---

## 18. v1.4: model-based routing (Claude Haiku and an OpenAI mini-class model)

**Goal.** Route an advisor's request to an intent, a skill and capabilities with a small model, following the routing walkthrough: the agent shortlists, the model picks from the shortlist only, the agent checks the pick. Two providers: Claude Haiku (Anthropic Messages API) and an OpenAI mini-class model (OpenAI Responses API). A stand-in (no model) and a scripted demo provider make the page and tests work without keys. Implemented in the reference code; all 81 tests pass.

### 18.1 Change summary

| Area | Change |
|---|---|
| New modules | `studio/intent_view.py` (agent record and model option per intent; target-state slots, not-for lines, clarify labels, gap wording), `studio/llm.py` (providers, prices, response cache), `studio/router.py` (shortlist, request, checks, outcomes, traces), `studio/router_eval.py` (scoring on the question sets), `prove_routing_llm.py` |
| Storage | New tables `route_traces` (one row per request, full trace JSON) and `llm_cache` (provider, model, request hash → tool input, usage) |
| Screens | New **Router** page (sidebar between Review queue and Registry) with tabs Try a request, Traces, Evaluate on the question bank; sidebar caption "Version 1.4" |
| Dependencies | `anthropic>=2.20`, `openai>=3.68` (both use `httpx2`) |
| Config | `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`; optional `ROUTER_ANTHROPIC_MODEL` (default `claude-haiku-5-5`), `ROUTER_OPENAI_MODEL` (default `gpt-6-luna`) |
| Tests | Add `tests/test_router.py` (tests 53–78) |

### 18.2 Flow

1. **Context** (agent): advisor id, client in focus, client directory (fixture households), prior intent, attachments.
2. **Shortlist** (agent, deterministic): for every ACTIVE intent with a linked capability (or a suggested GAP), `hybrid = 0.6 × intent similarity + 0.4 × min(1, matcher score / 12)`. Intent similarity is the mean of the top two cosine similarities between the request and the intent's examples, using the matcher's TF-IDF vectorisers. Keep the top 6 with hybrid ≥ 0.12, at least 4. If the best is below 0.12 → out of scope with no model call.
3. **Request** (agent): shuffle the shortlist with a seed from the request id; assign `opt_1…`; build each option with `Catalog.model_option` (intent, skill name and mode, available, does, 2 closest skill "when to use" lines, 2 closest intent examples with client names replaced by "the client", not_for, slots, clarify_label). Add the catalog's ambiguous-term entries that appear in the request. Context says only "a household is open on screen".
4. **Model** (forced `route` tool call). Anthropic: `messages.create(model, max_tokens=600, system, messages=[user JSON], tools=[{name, description, input_schema}], tool_choice={"type":"tool","name":"route"})`. OpenAI: `responses.create(model, instructions, input=user JSON, tools=[{type:"function", name, description, parameters, strict:true}], tool_choice={"type":"function","name":"route"}, max_output_tokens=1200, store=false)`. The schema is strict-compatible (every property required, nullable via type arrays, slots as a list of name/value pairs).
5. **Checks** (agent), in order: answer usable (else fall back to the stand-in and flag it) → widen once on out of scope (next 6, no floor) → clarify candidates on the shortlist (fill to two from the shortlist) → pick on shortlist (else clarify top two) → GAP needs `matcher.gap_confirmed` (else clarify between the best two available options; never substitute silently) → confidence ≥ 0.70 (else clarify with the runner-up) → margin rule (runner-up in a different skill, shortlist gap < 0.15 and confidence < 0.85 → clarify) → slots resolved by code (named client in the directory, else client in focus; entitlement → `access_denied`; a missing required slot → `ask_slot`) → skill (`full`, a sub-mode of a skill whose plan contains the capability with the plan cut to the capability and its dependencies, a handler → `handoff`, or none → gap) → skill version (approved, or draft when `require_approved` is false) → policy pre-check note.
6. **Outcome and trace.** Clarify allows one question per request; an advisor's choice routes through `Router.choose` with no model call. Gaps log demand and offer `contact_route`. Evaluations set `log_demand=False`.

### 18.3 Code (copy verbatim)

`studio/intent_view.py`:

```python
"""v1.4: two views of the intent catalog for model-based routing.

* agent_record(): the full record the agent (orchestrator code) holds for an intent: the intent, its capability and
  the skill that runs it. Used for checks, policy and the trace. Never sent to a model.
* model_option(): the trimmed, plain-language option the routing model sees. No ids, statuses, tools, owners,
  versions, scores, keywords or client data.

The prototype registry has no slot definitions, "not for" lines, clarify labels or approved gap wording. They are
added here as target-state catalog fields (INTENT_EXTRAS and SLOT_DEFS); in production they live in the registry and
change through the taxonomy approval flow like any other intent field.
"""
import re

from . import db

# Slots the advisor can state or the context can supply. Facts the skill reads later (objectives, tax profile,
# planned withdrawals) are not routing slots and are not shown to the model.
SLOT_DEFS = {
    "household":     dict(meaning="the client household", required=True, from_context="client_in_focus", resolver="client"),
    "account_scope": dict(meaning="which accounts", required=False, from_context="accounts_in_focus", resolver="accounts"),
    "program":       dict(meaning="the target program", required=False, default="advisory_program", resolver="program"),
    "book":          dict(meaning="the advisor's book", required=True, from_context="advisor_id", resolver="book"),
    "criteria":      dict(meaning="what to screen for, in plain words", required=False, resolver="text"),
    "threshold":     dict(meaning="an amount to screen for", required=False, resolver="amount"),
    "topic":         dict(meaning="the subject or market topic", required=True, resolver="text"),
    "audience":      dict(meaning="the kind of client the explanation is for", required=False, resolver="text"),
    "position":      dict(meaning="the stock position", required=False, resolver="security"),
    "security":      dict(meaning="the security or ticker", required=False, resolver="security"),
    "products":      dict(meaning="the products or strategies", required=False, resolver="text"),
    "gain_budget":   dict(meaning="most realized gains the client accepts", required=False, resolver="amount"),
    "prospect":      dict(meaning="the prospect or client", required=False, resolver="text"),
    "narrative":     dict(meaning="the recommendation being discussed", required=False, resolver="text"),
    "order":         dict(meaning="the order or request", required=False, resolver="text"),
}

# Target-state fields per intent. not_for: what this intent is NOT for (the most useful field for close options).
# clarify_label: approved wording if the model asks to clarify. does: one sentence, when the skill's purpose is too
# broad for this intent. handler: a non-skill destination. gap_response: approved wording for a GAP.
INTENT_EXTRAS = {
    "conversion_suitability_assess": dict(
        does="Assesses whether a household's brokerage accounts should move to the advisory program: eligibility, cost difference, constraints and alternatives.",
        not_for="Finding which clients in a book should move.",
        clarify_label="Assess whether this household should move to the advisory program"),
    "eligibility_evaluate": dict(
        does="Checks only whether a household qualifies for a program, with any conditions and missing information.",
        not_for="Whether the client should move, or what it would cost.",
        clarify_label="Check only whether this household qualifies for the program", mode="eligibility only"),
    "fee_compare": dict(
        does="Compares the recurring cost of the program with today's cost on the same assets, with one-time costs shown separately.",
        not_for="Whether the household should move overall.",
        clarify_label="Compare only the cost of the program with today's cost", mode="fees only"),
    "transition_plan": dict(
        not_for="Deciding whether to move; this plans a move already decided.",
        clarify_label="Plan how to move the assets tax-efficiently"),
    "conversion_discover": dict(
        does="Finds which clients across the advisor's book are candidates to move to the advisory program.",
        not_for="A single named or open household.",
        clarify_label="Find which clients in my book are candidates to move", handler="opportunity_list"),
    "cash_options": dict(
        not_for="Finding which clients across the book hold idle cash.",
        clarify_label="Options to put this household's cash to work"),
    "idle_cash_screen": dict(
        not_for="One household that is already open.",
        clarify_label="Find clients across my book with idle cash"),
    "client_list_build": dict(not_for="One household that is already open.",
                              clarify_label="Build a list of my clients from criteria"),
    "portfolio_review_explain": dict(
        not_for="Product options for cash; performance against a benchmark.",
        clarify_label="Review this portfolio's allocation and exposures"),
    "cio_view_explain": dict(not_for="Anything about one client's own holdings.",
                             clarify_label="Explain the CIO's view so I can talk about it with clients"),
    "cio_perspective_retrieve": dict(not_for="How a market move affects my own clients.",
                                     clarify_label="The CIO's current view on a topic"),
    "cio_impact_assess": dict(not_for="The CIO's general view, with no link to my clients.",
                              clarify_label="Which of my clients a market move affects"),
    "exposure_screen": dict(not_for="The CIO's general view, with no link to my clients.",
                            clarify_label="Which clients hold a given exposure"),
    "concentration_options": dict(not_for="Real estate or private business sales.",
                                  clarify_label="Options for a concentrated stock position"),
    "harvest_screen": dict(not_for="One client's gain on a non-securities sale.",
                           clarify_label="Find clients with losses to harvest"),
    "wash_sale_check": dict(not_for="Finding harvesting candidates across the book.",
                            clarify_label="Check one trade for wash sale risk"),
    "contact_route": dict(not_for="Reporting a platform or data problem.", clarify_label="Find the right person to talk to"),
    "issue_report": dict(not_for="Finding a person to talk to.", clarify_label="Report a platform or data problem"),
    "order_diagnose": dict(not_for="General how-to questions about a process.", clarify_label="Find out why an order is stuck"),
    "procedure_lookup": dict(not_for="A specific order that is stuck.", clarify_label="How a process or procedure works"),
    "product_compare": dict(not_for="Searching the shelf for options that fit criteria.", clarify_label="Compare specific products side by side"),
    "product_search": dict(not_for="A side-by-side comparison of named products.", clarify_label="Find products that fit criteria"),
    "performance_explain": dict(not_for="Reconciling two reports that disagree.", clarify_label="Explain why performance is what it is"),
    "performance_reconcile": dict(not_for="Explaining what drove returns.", clarify_label="Reconcile two performance figures that disagree"),
    "wealth_planning": dict(
        does="Planning beyond the investment portfolio: property sales, lending, philanthropy, family office.",
        not_for="Securities positions.", clarify_label="Planning around a property sale or lending",
        gap_response="I can't help with {topic} yet; that needs the firm's planning and lending specialists. "
                     "I've logged the request. Would you like the right specialist contact?"),
    "holding_screen": dict(
        does="Finds clients who hold a security directly or through funds (look-through).",
        not_for="A stuck order or anything else that is 'holding up'.", clarify_label="Who holds a given security"),
}
DEFAULT_GAP_RESPONSE = ("I can't do that yet. I've logged the request so the owners can see the demand. "
                        "Would you like the right contact instead?")
FALLBACK_INTENT = "contact_route"


def first_sentence(text, limit=220):
    s = re.split(r"(?<=[.!?])\s", (text or "").strip(), maxsplit=1)[0]
    return s if len(s) <= limit else s[:limit - 1].rsplit(" ", 1)[0] + "…"


class Catalog:
    """Intent records for the agent, built from the registry and the stored skills."""

    def __init__(self, studio):
        self.st = studio
        reg = studio.reg
        self.caps = reg["capabilities"]
        self.intents = {}
        for i in reg["intents"]:
            if i.get("status", "ACTIVE") != "ACTIVE" or i["label"] in ("capability_gap", "unknown_intent"):
                continue
            cap = i["capability"] if i.get("link_status", "linked") == "linked" else None
            if not cap and i.get("link_status") == "suggested" and \
                    self.caps.get(i.get("suggested_capability") or "", {}).get("status") == "GAP":
                cap = i["suggested_capability"]
            if cap in self.caps:
                self.intents[i["label"]] = dict(i, routed_capability=cap)
        self.skills = self._skills()

    def _skills(self):
        out = {}
        for s in db.list_skills(self.st.con):
            v = db.latest(self.st.con, s["skill_id"])
            spec = v["spec"]
            out[s["skill_id"]] = dict(
                skill_id=s["skill_id"], name=s["name"], version=v["version"], status=v["status"], owner=s["owner"],
                intents=list(v["picks"].get("intents", [])), entry_capabilities=list(v["picks"].get("capabilities", [])),
                plan=[c["id"] for c in spec["capabilities"]], tools_allowed=spec["tools_allowed"],
                effect_posture=spec["effect_posture"], autonomy_ceiling=spec["autonomy_ceiling"],
                purpose=v["sections"].get("purpose", ""),
                when_to_use=[l.strip() for l in v["sections"].get("when_to_use", "").splitlines() if l.strip()],
                never=[l.strip() for l in v["sections"].get("never", "").splitlines() if l.strip()],
                output=[l.strip() for l in v["sections"].get("output", "").splitlines() if l.strip()],
                answers=v["answers"])
        return out

    def skill_for(self, label):
        """(skill record or None, mode). An intent picked by a skill runs that skill; otherwise a skill whose compiled
        plan contains the intent's capability runs it as a sub-mode; otherwise a named handler, or nothing."""
        i = self.intents[label]
        ex = INTENT_EXTRAS.get(label, {})
        for s in sorted(self.skills.values(), key=lambda s: s["skill_id"]):
            if label in s["intents"]:
                return s, "full"
        cap = i["routed_capability"]
        for s in sorted(self.skills.values(), key=lambda s: s["skill_id"]):
            if cap in s["plan"]:
                return s, ex.get("mode", f"{cap} only")
        if ex.get("handler"):
            return None, "handler:" + ex["handler"]
        return None, "none"

    def slots(self, label):
        cap = self.caps[self.intents[label]["routed_capability"]]
        return {n: SLOT_DEFS[n] for n in cap["inputs"] if n in SLOT_DEFS}

    def agent_record(self, label):
        i = self.intents[label]
        cap = self.caps[i["routed_capability"]]
        skill, mode = self.skill_for(label)
        ex = INTENT_EXTRAS.get(label, {})
        return dict(
            intent=dict(label=label, status=i.get("status"), link_status=i.get("link_status"), action=i["action"],
                        domain=i["domain"], objective=i["objective"], capability=cap["id"], owner=i.get("owner"),
                        examples=i["examples"], not_for=ex.get("not_for"), clarify_label=self.clarify_label(label),
                        slots=self.slots(label), handler=ex.get("handler"), gap_response=ex.get("gap_response")),
            capability=dict(id=cap["id"], name=cap["name"], action=cap["action"], domain=cap["domain"],
                            effect=cap["effect_posture"], autonomy=cap["autonomy"], status=cap["status"],
                            depends_on=cap["depends_on"], tools=cap["tools"], inputs=cap["inputs"],
                            outputs=cap["outputs"], keywords=cap["keywords"]),
            skill=(dict(skill, mode=mode) if skill else dict(skill_id=None, mode=mode)))

    def clarify_label(self, label):
        return INTENT_EXTRAS.get(label, {}).get("clarify_label") or self.caps[self.intents[label]["routed_capability"]]["name"]

    def model_option(self, label, opt_id, closest_examples, closest_when):
        """What the routing model sees. Plain language only."""
        i = self.intents[label]
        cap = self.caps[i["routed_capability"]]
        skill, mode = self.skill_for(label)
        ex = INTENT_EXTRAS.get(label, {})
        if skill is None:
            skill_name = "Opportunity list" if mode == "handler:opportunity_list" else cap["name"]
        else:
            skill_name = skill["name"] + ("" if mode == "full" else f" ({mode})")
        does = ex.get("does")
        if not does:
            does = (first_sentence(skill["purpose"]) if skill and mode == "full" and len(skill["intents"]) == 1
                    else f"{cap['name']}." + (f" Part of: {first_sentence(skill['purpose'], 160)}" if skill else ""))
        return dict(
            id=opt_id, intent=label, skill=skill_name, available=cap["status"] != "GAP", does=does,
            use_when=closest_when, examples=closest_examples, not_for=ex.get("not_for") or "",
            slots=[dict(name=n, meaning=d["meaning"], required=d["required"], can_come_from_context=bool(d.get("from_context")))
                   for n, d in self.slots(label).items()],
            clarify_label=self.clarify_label(label))
```

`studio/llm.py`:

```python
"""v1.4: model providers for routing. Claude Haiku (Anthropic Messages API) and an OpenAI mini-class model
(OpenAI Responses API), plus a scripted provider for demos and tests, and a response cache.

Every provider takes the same provider-neutral request (system text, user JSON, the `route` tool schema) and returns
the tool's input as a dict. The model is always forced to call the `route` tool, so the answer is structured.

Keys come from the environment (ANTHROPIC_API_KEY, OPENAI_API_KEY). Nothing is sent anywhere unless a real provider is
chosen and its key is present.
"""
import hashlib
import json
import os
import time
from dataclasses import dataclass, field

# Default models. Both are the vendors' smallest current tier; change them in the sidebar or via env.
ANTHROPIC_MODEL = os.environ.get("ROUTER_ANTHROPIC_MODEL", "claude-haiku-5-5")
OPENAI_MODEL = os.environ.get("ROUTER_OPENAI_MODEL", "gpt-6-luna")

# USD per million tokens (input, output), list prices for prompts under 100K tokens, checked December 2026.
# Used only for the cost estimate shown in the trace; confirm against the vendors' pricing pages.
PRICES = {"claude-haiku-5-5": (0.10, 0.50), "gpt-6-luna": (0.10, 0.50), "gpt-5.4-mini": (0.75, 4.50)}


@dataclass
class ProviderResult:
    tool_input: dict | None
    raw: dict = field(default_factory=dict)
    input_tokens: int = 0
    output_tokens: int = 0
    latency_ms: int = 0
    error: str | None = None
    cached: bool = False

    def cost_usd(self, model):
        p = PRICES.get(model)
        return None if not p else round((self.input_tokens * p[0] + self.output_tokens * p[1]) / 1e6, 7)


class Provider:
    name = "base"
    model = ""
    live = False          # True if calling it sends data to a vendor

    def available(self):
        return True, ""

    def call(self, request):
        raise NotImplementedError


def _anthropic_tool(request):
    return dict(name="route", description=request["tool_description"], input_schema=request["schema"])


def _openai_tool(request):
    return dict(type="function", name="route", description=request["tool_description"],
                parameters=request["schema"], strict=True)


class AnthropicProvider(Provider):
    """Claude Haiku through the Messages API, with tool_choice forced to `route`."""
    name = "anthropic"
    live = True

    def __init__(self, model=None, client=None, timeout=20.0, max_retries=2, max_tokens=600, extra=None):
        self.model = model or ANTHROPIC_MODEL
        self._client, self.timeout, self.max_retries, self.max_tokens = client, timeout, max_retries, max_tokens
        self.extra = extra or {}       # passed straight through, e.g. {"output_config": {...}}

    def available(self):
        if self._client is not None:
            return True, ""
        try:
            import anthropic  # noqa: F401
        except ImportError:
            return False, "pip install anthropic"
        return (True, "") if os.environ.get("ANTHROPIC_API_KEY") else (False, "ANTHROPIC_API_KEY is not set")

    def client(self):
        if self._client is None:
            import anthropic
            self._client = anthropic.Anthropic(timeout=self.timeout, max_retries=self.max_retries)
        return self._client

    def payload(self, request):
        return dict(model=self.model, max_tokens=self.max_tokens, system=request["system"],
                    messages=[{"role": "user", "content": json.dumps(request["user"], ensure_ascii=False)}],
                    tools=[_anthropic_tool(request)], tool_choice={"type": "tool", "name": "route"}, **self.extra)

    def call(self, request):
        t0 = time.time()
        try:
            resp = self.client().messages.create(**self.payload(request))
        except Exception as e:  # network, auth, rate limit, timeout: the router falls back
            return ProviderResult(None, error=f"{type(e).__name__}: {e}"[:300], latency_ms=int((time.time() - t0) * 1000))
        ms = int((time.time() - t0) * 1000)
        tool = next((b for b in resp.content if getattr(b, "type", "") == "tool_use" and b.name == "route"), None)
        usage = getattr(resp, "usage", None)
        raw = dict(id=getattr(resp, "id", None), stop_reason=getattr(resp, "stop_reason", None),
                   content=[_dump(b) for b in resp.content])
        if tool is None:
            return ProviderResult(None, raw, error="no route tool call in the response", latency_ms=ms)
        return ProviderResult(dict(tool.input), raw, getattr(usage, "input_tokens", 0) or 0,
                              getattr(usage, "output_tokens", 0) or 0, ms)


class OpenAIProvider(Provider):
    """An OpenAI mini-class model through the Responses API (current models need it for tool calling), with
    tool_choice forced to the `route` function and strict schema adherence."""
    name = "openai"
    live = True

    def __init__(self, model=None, client=None, timeout=20.0, max_retries=2, max_output_tokens=1200,
                 reasoning_effort=None, extra=None):
        self.model = model or OPENAI_MODEL
        self._client, self.timeout, self.max_retries = client, timeout, max_retries
        self.max_output_tokens, self.reasoning_effort, self.extra = max_output_tokens, reasoning_effort, extra or {}

    def available(self):
        if self._client is not None:
            return True, ""
        try:
            import openai  # noqa: F401
        except ImportError:
            return False, "pip install openai"
        return (True, "") if os.environ.get("OPENAI_API_KEY") else (False, "OPENAI_API_KEY is not set")

    def client(self):
        if self._client is None:
            import openai
            self._client = openai.OpenAI(timeout=self.timeout, max_retries=self.max_retries)
        return self._client

    def payload(self, request):
        p = dict(model=self.model, instructions=request["system"],
                 input=json.dumps(request["user"], ensure_ascii=False), tools=[_openai_tool(request)],
                 tool_choice={"type": "function", "name": "route"}, max_output_tokens=self.max_output_tokens,
                 store=False, **self.extra)
        if self.reasoning_effort:      # only for reasoning models that accept it
            p["reasoning"] = {"effort": self.reasoning_effort}
        return p

    def call(self, request):
        t0 = time.time()
        try:
            resp = self.client().responses.create(**self.payload(request))
        except Exception as e:
            return ProviderResult(None, error=f"{type(e).__name__}: {e}"[:300], latency_ms=int((time.time() - t0) * 1000))
        ms = int((time.time() - t0) * 1000)
        items = list(getattr(resp, "output", []) or [])
        call = next((o for o in items if getattr(o, "type", "") == "function_call" and getattr(o, "name", "") == "route"), None)
        usage = getattr(resp, "usage", None)
        raw = dict(id=getattr(resp, "id", None), status=getattr(resp, "status", None), output=[_dump(o) for o in items])
        if call is None:
            return ProviderResult(None, raw, error="no route function call in the response", latency_ms=ms)
        try:
            args = json.loads(call.arguments)
        except (TypeError, ValueError) as e:
            return ProviderResult(None, raw, error=f"arguments are not JSON: {e}", latency_ms=ms)
        return ProviderResult(args, raw, getattr(usage, "input_tokens", 0) or 0, getattr(usage, "output_tokens", 0) or 0, ms)


class ScriptedProvider(Provider):
    """Not a model. Returns scripted answers by request text, or a simple rule: the option whose examples share the
    most words with the request. For demos without keys and for tests."""
    name = "scripted"

    def __init__(self, script=None, model="scripted"):
        self.script, self.model, self.calls = dict(script or {}), model, []

    def call(self, request):
        self.calls.append(request)
        q = request["user"]["request"]
        if q in self.script:
            ans = self.script[q]
            ans = ans(request) if callable(ans) else ans
            if isinstance(ans, Exception):
                return ProviderResult(None, error=str(ans))
            return ProviderResult(_complete(_by_intent(ans, request)), dict(scripted=True), 0, 0, 0)
        from .matcher import words
        w = set(words(q))
        def overlap(o):
            ex = set(words(" ".join(o["examples"] + o["use_when"] + [o["does"]])))
            return len(w & ex) / (len(w | ex) or 1)
        opts = sorted(request["user"]["options"], key=overlap, reverse=True)
        best = opts[0]
        return ProviderResult(_complete(dict(decision="route", option_id=best["id"], slots=[], missing=[], candidates=[],
                                             runner_up=opts[1]["id"] if len(opts) > 1 else None, confidence=0.75,
                                             reason="Scripted rule: most shared words with the option's examples.")),
                              dict(scripted=True), 0, 0, 0)


def _by_intent(ans, request):
    """Scripts name intents (stable) rather than option ids (shuffled per request)."""
    ans = dict(ans)
    ids = {o["intent"]: o["id"] for o in request["user"]["options"]}
    if "intent" in ans:
        ans["option_id"] = ids.get(ans.pop("intent"), "opt_missing")
    if "candidate_intents" in ans:
        ans["candidates"] = [ids.get(c, "opt_missing") for c in ans.pop("candidate_intents")]
    if "runner_up_intent" in ans:
        ans["runner_up"] = ids.get(ans.pop("runner_up_intent"))
    return ans


def _complete(a):
    base = dict(decision="route", option_id=None, slots=[], missing=[], candidates=[], runner_up=None, confidence=0.0, reason="")
    base.update(a)
    return base


def _dump(obj):
    for m in ("model_dump", "to_dict"):
        if hasattr(obj, m):
            try:
                return getattr(obj, m)()
            except Exception:
                pass
    return obj if isinstance(obj, (dict, list, str, int, float, type(None))) else repr(obj)


# ------------------------------------------------------------------ cache
CACHE_SQL = """CREATE TABLE IF NOT EXISTS llm_cache (key TEXT PRIMARY KEY, provider TEXT, model TEXT, at TEXT,
               tool_input TEXT, raw TEXT, input_tokens INTEGER, output_tokens INTEGER, latency_ms INTEGER)"""


def cache_key(provider, request):
    blob = json.dumps([provider.name, provider.model, request["system"], request["user"], request["schema"]],
                      sort_keys=True, ensure_ascii=False)
    return hashlib.sha256(blob.encode()).hexdigest()


def cached_call(con, provider, request, use_cache=True):
    """Same provider, model and request -> the stored answer (so evaluations can be re-run and replayed without
    paying twice). Errors are never cached."""
    if con is None or not use_cache or not provider.live:
        return provider.call(request)
    con.execute(CACHE_SQL)
    k = cache_key(provider, request)
    row = con.execute("SELECT tool_input, raw, input_tokens, output_tokens, latency_ms FROM llm_cache WHERE key=?", (k,)).fetchone()
    if row:
        return ProviderResult(json.loads(row[0]), json.loads(row[1]), row[2], row[3], row[4], cached=True)
    res = provider.call(request)
    if res.tool_input is not None and res.error is None:
        from .db import now
        con.execute("INSERT OR REPLACE INTO llm_cache VALUES (?,?,?,?,?,?,?,?,?)",
                    (k, provider.name, provider.model, now(), json.dumps(res.tool_input), json.dumps(res.raw, default=str),
                     res.input_tokens, res.output_tokens, res.latency_ms))
        con.commit()
    return res


def make_provider(kind, model=None, **kw):
    kind = (kind or "").lower()
    if kind in ("anthropic", "claude", "haiku"):
        return AnthropicProvider(model=model, **kw)
    if kind in ("openai", "gpt", "mini"):
        return OpenAIProvider(model=model, **kw)
    if kind == "scripted":
        return ScriptedProvider(**kw)
    return None   # stand-in (no model)
```

`studio/router.py`:

```python
"""v1.4: model-based intent routing, as designed in the routing walkthrough.

    agent builds context -> agent shortlists intents from the catalog (deterministic) -> the model picks one option,
    asks to clarify, or says out of scope (forced `route` tool call) -> the agent checks the pick -> one outcome:
    routed · clarify · ask_slot · gap · handoff · access_denied · out_of_scope

The model only sees the trimmed options (intent_view.model_option). It can't call tools, see ids, scores or client
data, or choose anything outside the shortlist. Every request writes a trace.
"""
import hashlib
import json
import random
import re
import sqlite3
from dataclasses import asdict, dataclass, field

import numpy as np

from . import db
from .intent_view import DEFAULT_GAP_RESPONSE, FALLBACK_INTENT, INTENT_EXTRAS, Catalog
from .llm import ProviderResult, cached_call
from .snapshots import SNAPSHOT_DIR

PROMPT_VERSION = "route-v1"

SYSTEM_PROMPT = """You route an advisor's request to one option from a shortlist.

Rules:
- Choose only from the options given. Answer with the option id.
- Read the whole request. Use "not_for" to separate close options.
- If two options fit about equally, or a required detail can't be worked out, choose "clarify"
  and name the options you are torn between. Do not guess.
- If no option fits, choose "out_of_scope".
- An option with available=false is something the firm cannot do yet. Choose it if it is what
  the advisor is asking for; do not choose a different option just because it is available.
- Fill slots with words from the request or the context (for example "client in focus").
  Never invent names, amounts or accounts. Leave out slots you cannot fill.
- confidence is your probability (0 to 1) that the chosen option is what the advisor wants.
- Do not answer the advisor's question. Only route it.
Call the route tool and nothing else."""

TOOL_DESCRIPTION = "Record the routing decision for the advisor's request."

ROUTE_SCHEMA = {
    "type": "object",
    "additionalProperties": False,
    "required": ["decision", "option_id", "slots", "missing", "candidates", "runner_up", "confidence", "reason"],
    "properties": {
        "decision": {"type": "string", "enum": ["route", "clarify", "out_of_scope"]},
        "option_id": {"type": ["string", "null"], "description": "The chosen option id when decision is route, else null"},
        "slots": {"type": "array", "description": "Slot values in words from the request or context",
                  "items": {"type": "object", "additionalProperties": False, "required": ["name", "value"],
                            "properties": {"name": {"type": "string"}, "value": {"type": "string"}}}},
        "missing": {"type": "array", "items": {"type": "string"}, "description": "Required details that could not be worked out"},
        "candidates": {"type": "array", "items": {"type": "string"}, "description": "Option ids you are torn between, when decision is clarify"},
        "runner_up": {"type": ["string", "null"], "description": "The next-best option id, or null"},
        "confidence": {"type": "number", "description": "0 to 1"},
        "reason": {"type": "string", "description": "One or two sentences"},
    },
}

FOCUS_WORDS = re.compile(r"\b(client in focus|in focus|open|this (client|household|family)|they|them|their|here|current)\b", re.I)


@dataclass
class RouterConfig:
    shortlist_k: int = 6
    min_k: int = 4
    floor: float = 0.12            # options below are dropped (keeping min_k); a top option below it = out of scope
    threshold: float = 0.70        # model confidence needed to route
    margin: float = 0.15           # shortlist gap needed when the runner-up is in a different skill...
    high_confidence: float = 0.85  # ...unless the model is at least this sure
    require_approved: bool = False # production: True. The pilot's library skills are DRAFT
    max_clarify: int = 1
    use_cache: bool = True
    cap_scale: float = 12.0        # matcher score that counts as a full capability match
    w_intent: float = 0.6          # hybrid = w_intent * intent-example similarity + (1 - w_intent) * capability score
    examples_shown: int = 2
    log_demand: bool = True        # evaluations turn this off so they don't fill the gap backlog
    widen_once: bool = True        # if the model says out of scope, show it the next page of options once
    when_shown: int = 2


@dataclass
class RouteResult:
    request_id: str
    question: str
    provider: str
    model: str
    outcome: str = ""
    intent: str | None = None
    capability: str | None = None
    skill: str | None = None
    skill_mode: str | None = None
    plan: list = field(default_factory=list)
    slots: dict = field(default_factory=dict)
    message: str = ""                      # what the advisor sees for clarify / gap / ask_slot / out_of_scope
    choices: list = field(default_factory=list)   # clarify choices: [{label, intent}]
    offer: dict | None = None              # e.g. the contact fallback after a gap
    shortlist: list = field(default_factory=list)
    agent_records: dict = field(default_factory=dict)
    model_request: dict | None = None
    model_answer: dict | None = None
    checks: list = field(default_factory=list)
    fallback: bool = False
    error: str | None = None
    input_tokens: int = 0
    output_tokens: int = 0
    latency_ms: int = 0
    cost_usd: float | None = None
    cached: bool = False

    def check(self, name, ok, detail=""):
        self.checks.append(dict(check=name, ok=ok, detail=detail))

    def to_dict(self):
        return asdict(self)


def clients_from_snapshot(snapshot_id="fx-core-v1"):
    """A tiny client directory for slot resolution (made-up fixture households)."""
    p = SNAPSHOT_DIR / f"{snapshot_id}.db"
    if not p.exists():
        return []
    con = sqlite3.connect(p)
    try:
        return [dict(id=r[0], name=r[1], advisor=r[2]) for r in con.execute("SELECT household_id, name, advisor_id FROM household")]
    finally:
        con.close()


class Router:
    def __init__(self, studio, provider=None, config=None):
        self.st = studio
        self.provider = provider           # None = stand-in (no model): the top shortlist option
        self.cfg = config or RouterConfig()
        self.cat = Catalog(studio)
        m = studio.matcher
        self._labels, texts, self._owner = [], [], []
        for label, i in self.cat.intents.items():
            for e in i["examples"]:
                texts.append(e)
                self._owner.append(label)
            self._labels.append(label)
        self._E = m._vec(texts) if texts else None
        self._ex_text = texts
        con = studio.con
        con.execute("""CREATE TABLE IF NOT EXISTS route_traces (request_id TEXT PRIMARY KEY, at TEXT, advisor_id TEXT,
                       question TEXT, provider TEXT, model TEXT, outcome TEXT, intent TEXT, skill TEXT, trace TEXT)""")
        con.commit()

    # ---------------------------------------------------------------- shortlist (agent only, deterministic)
    def _intent_sims(self, text):
        sims = (self._E @ self.st.matcher._vec([text]).T).toarray().ravel() if self._E is not None else np.array([])
        best, top_ex = {}, {}
        for idx, s in enumerate(sims):
            lab = self._owner[idx]
            best.setdefault(lab, []).append(s)
            top_ex.setdefault(lab, []).append((s, self._ex_text[idx]))
        return ({k: float(np.mean(sorted(v, reverse=True)[:2])) for k, v in best.items()},
                {k: [e for _, e in sorted(v, reverse=True)] for k, v in top_ex.items()})

    def shortlist(self, text, prior_intent=None, skip=0):
        cap_scores = dict(self.st.matcher.rank(text))
        isim, top_ex = self._intent_sims(text)
        rows = []
        for label, i in self.cat.intents.items():
            cap = i["routed_capability"]
            cn = min(1.0, max(0.0, cap_scores.get(cap, 0.0)) / self.cfg.cap_scale)
            hybrid = self.cfg.w_intent * isim.get(label, 0.0) + (1 - self.cfg.w_intent) * cn
            rows.append(dict(intent=label, capability=cap, intent_similarity=round(isim.get(label, 0.0), 3),
                             capability_score=round(cn, 3), hybrid=round(hybrid, 3)))
        rows.sort(key=lambda r: (-r["hybrid"], r["intent"]))
        if skip:                          # the second page for widen-once: the next k options, no floor (the model decides)
            keep = [dict(r) for r in rows[skip:skip + self.cfg.shortlist_k]]
            for n, r in enumerate(keep, skip + 1):
                r["rank"] = n
            return keep, top_ex, rows[0]["hybrid"] if rows else 0.0
        keep = [r for r in rows[:self.cfg.shortlist_k] if r["hybrid"] >= self.cfg.floor]
        if len(keep) < self.cfg.min_k:
            keep = rows[:self.cfg.min_k]
        if prior_intent and prior_intent in self.cat.intents and prior_intent not in [r["intent"] for r in keep]:
            keep.append(next(r for r in rows if r["intent"] == prior_intent))
        for n, r in enumerate(keep, 1):
            r["rank"] = n
        return keep, top_ex, rows[0]["hybrid"] if rows else 0.0

    # ---------------------------------------------------------------- the model request
    def build_request(self, text, context, shortlist, top_ex, request_id):
        order = list(shortlist)
        random.Random(int(hashlib.sha256(request_id.encode()).hexdigest()[:8], 16)).shuffle(order)
        m = self.st.matcher
        qv = m._vec([text])
        options, id_map = [], {}
        ctx_names = [c["name"] for c in (context or {}).get("clients", [])]
        for n, r in enumerate(order, 1):
            label = r["intent"]
            oid = f"opt_{n}"
            id_map[oid] = label
            skill, _ = self.cat.skill_for(label)
            when = skill["when_to_use"] if skill else []
            if when:
                sims = (m._vec(when) @ qv.T).toarray().ravel()
                when = [w for _, w in sorted(zip(sims, when), key=lambda x: -x[0])][:self.cfg.when_shown]
            exs = [self._scrub(e, ctx_names) for e in top_ex.get(label, [])[:self.cfg.examples_shown]]
            options.append(self.cat.model_option(label, oid, exs, [self._scrub(w, ctx_names) for w in when]))
        ctx = context or {}
        user = dict(
            request=text,
            context=dict(
                client_in_focus="a household is open on screen" if ctx.get("client_in_focus") else None,
                previous_turn=({"topic": self.cat.clarify_label(ctx["prior_intent"])} if ctx.get("prior_intent") in self.cat.intents else None),
                attachments=[f"{a.get('kind', 'file')}" for a in ctx.get("attachments", [])]),
            options=options)
        terms = self._ambiguous_terms(text)
        if terms:
            user["ambiguous_terms"] = terms
        return dict(system=SYSTEM_PROMPT, user=user, schema=ROUTE_SCHEMA, tool_description=TOOL_DESCRIPTION,
                    prompt_version=PROMPT_VERSION), id_map

    @staticmethod
    def _scrub(t, names):
        """Catalog examples may name made-up clients; the model sees 'the client' instead, so no client name in an
        example can be confused with the client in focus."""
        for n in names:
            t = re.sub(r"\b" + re.escape(n) + r"s?\b", "the client", t)
        return re.sub(r"\bthe client (household|brokerage)", r"the client's \1", t)

    def _ambiguous_terms(self, text):
        out = []
        for a in self.st.reg.get("ambiguities", []):
            term = a.get("term") if isinstance(a, dict) else a[0]
            if re.search(r"\b" + term, text, re.I):
                opts = a.get("options") if isinstance(a, dict) else a[1]
                q = a.get("question") if isinstance(a, dict) else a[2]
                out.append(dict(term=re.sub(r"\\b|\\", "", term.split("|")[0]), question=q, readings=opts))
        return out

    # ---------------------------------------------------------------- main entry
    def route(self, text, context=None, request_id=None, clarifications_used=0):
        ctx = dict(context or {})
        ctx.setdefault("advisor_id", "A01")
        rid = request_id or "rq-" + hashlib.sha256(f"{text}|{json.dumps(ctx, sort_keys=True, default=str)}".encode()).hexdigest()[:8]
        prov = self.provider
        res = RouteResult(rid, text, prov.name if prov else "stand-in", prov.model if prov else "keyword+tfidf")
        sl, top_ex, top_score = self.shortlist(text, ctx.get("prior_intent"))
        res.shortlist = sl
        res.agent_records = {r["intent"]: self.cat.agent_record(r["intent"]) for r in sl}
        if top_score < self.cfg.floor:
            res.check("shortlist floor", False, f"best option scored {top_score:.2f} < {self.cfg.floor}; no model call")
            return self._finish(res, ctx, self._out_of_scope(res, text))

        if prov is None:
            ans = self._standin_answer(sl, text)
            res.model_answer = ans
            res.check("router", True, "stand-in: top shortlist option, no model")
            id_map = {f"opt_{r['rank']}": r["intent"] for r in sl}
            ans = dict(ans, option_id=next((k for k, v in id_map.items() if v == ans.pop("_intent")), None))
        else:
            request, id_map = self.build_request(text, ctx, sl, top_ex, rid)
            res.model_request = request
            pr = cached_call(self.st.con, prov, request, self.cfg.use_cache)
            res.input_tokens, res.output_tokens, res.latency_ms, res.cached = pr.input_tokens, pr.output_tokens, pr.latency_ms, pr.cached
            res.cost_usd = pr.cost_usd(prov.model)
            ans, problem = (pr.tool_input, pr.error) if pr.error is None else (None, pr.error)
            if ans is not None:
                problem = self._schema_problem(ans, id_map)
            res.model_answer = pr.tool_input
            if problem:
                res.error, res.fallback = problem, True
                res.check("model answer usable", False, problem + " → fall back to stand-in")
                fb = self._standin_answer(sl, text)
                id_map = {f"opt_{r['rank']}": r["intent"] for r in sl}
                ans = dict(fb, option_id=next((k for k, v in id_map.items() if v == fb.pop("_intent")), None))
            else:
                res.check("model answer usable", True, f"{pr.input_tokens} in / {pr.output_tokens} out tokens"
                          + (" (cache)" if pr.cached else ""))
                if ans["decision"] == "out_of_scope" and self.cfg.widen_once:
                    page2, top_ex2, _ = self.shortlist(text, skip=len(sl))
                    if page2:
                        req2, map2 = self.build_request(text, ctx, page2, top_ex2, rid + "-p2")
                        pr2 = cached_call(self.st.con, prov, req2, self.cfg.use_cache)
                        res.input_tokens += pr2.input_tokens
                        res.output_tokens += pr2.output_tokens
                        res.latency_ms += pr2.latency_ms
                        res.cost_usd = (res.cost_usd or 0) + (pr2.cost_usd(prov.model) or 0) if res.cost_usd is not None else None
                        ok2 = pr2.error is None and not self._schema_problem(pr2.tool_input, map2)
                        res.check("widen once", ok2 and pr2.tool_input["decision"] != "out_of_scope",
                                  f"next {len(page2)} options: " + (pr2.tool_input["decision"] if ok2 else (pr2.error or "unusable")))
                        if ok2 and pr2.tool_input["decision"] != "out_of_scope":
                            res.shortlist = sl + page2
                            res.agent_records.update({r["intent"]: self.cat.agent_record(r["intent"]) for r in page2})
                            res.model_request = dict(request, second_page=req2["user"])
                            res.model_answer = dict(first_page=pr.tool_input, second_page=pr2.tool_input)
                            ans, id_map, sl = pr2.tool_input, map2, sl + page2
        return self._finish(res, ctx, self._decide(res, text, ctx, ans, id_map, sl, clarifications_used))

    def _standin_answer(self, sl, text):
        top = sl[0]
        gap = 0.0 if len(sl) < 2 else top["hybrid"] - sl[1]["hybrid"]
        conf = round(min(0.95, 0.55 + gap * 2 + top["hybrid"] * 0.3), 2)
        return dict(decision="route", _intent=top["intent"], slots=[], missing=[], candidates=[],
                    runner_up=None, confidence=conf, reason="Stand-in router: highest shortlist score.")

    @staticmethod
    def _schema_problem(a, id_map):
        if not isinstance(a, dict) or a.get("decision") not in ("route", "clarify", "out_of_scope"):
            return "decision missing or not one of route / clarify / out_of_scope"
        try:
            c = float(a.get("confidence", -1))
        except (TypeError, ValueError):
            return "confidence is not a number"
        if not 0 <= c <= 1:
            return "confidence outside 0..1"
        if a["decision"] == "route" and not a.get("option_id"):
            return "route without option_id"
        return None

    # ---------------------------------------------------------------- the agent's checks
    def _decide(self, res, text, ctx, a, id_map, sl, clar_used):
        cfg, cat = self.cfg, self.cat
        by_intent = {r["intent"]: r for r in sl}
        conf = float(a.get("confidence", 0))
        dec = a["decision"]

        if dec == "out_of_scope":
            res.check("model decision", True, "out of scope")
            return self._out_of_scope(res, text)

        if dec == "clarify":
            cands = [id_map[c] for c in a.get("candidates", []) if c in id_map]
            res.check("clarify candidates on shortlist", len(cands) == len(a.get("candidates", [])),
                      ", ".join(cands) or "none valid")
            fill = [r["intent"] for r in sl if r["intent"] not in cands]
            return self._clarify(res, (cands + fill)[:max(2, len(cands))], clar_used, "model asked to clarify")

        oid = a.get("option_id")
        if oid not in id_map:
            res.check("pick on shortlist", False, f"{oid} is not an option → clarify between the top two")
            return self._clarify(res, [r["intent"] for r in sl[:2]], clar_used, "pick not on shortlist")
        label = id_map[oid]
        res.check("pick on shortlist", True, label)
        rec = cat.agent_record(label)
        cap = rec["capability"]

        if cap["status"] == "GAP":
            if self.st.matcher.gap_confirmed(text, cap["id"]):
                res.check("gap evidence", True, f"{cap['id']}: request matches the gap's pattern or phrases")
                return self._gap(res, text, label)
            alt = next((r["intent"] for r in sl if r["intent"] != label and
                        cat.caps[r["capability"]]["status"] != "GAP"), None)
            res.check("gap evidence", False, f"{cap['id']} not confirmed → best available option {alt}")
            if alt is None:
                return self._out_of_scope(res, text)
            nxt = [r["intent"] for r in sl if r["intent"] not in (label, alt) and cat.caps[r["capability"]]["status"] != "GAP"]
            return self._clarify(res, [alt] + nxt[:1], clar_used, "gap not confirmed; the agent never substitutes silently")

        if conf < cfg.threshold:
            ru = id_map.get(a.get("runner_up") or "")
            cands = [label] + ([ru] if ru and ru != label else [r["intent"] for r in sl if r["intent"] != label][:1])
            res.check("confidence threshold", False, f"{conf:.2f} < {cfg.threshold}")
            return self._clarify(res, cands, clar_used, "low confidence")
        res.check("confidence threshold", True, f"{conf:.2f} ≥ {cfg.threshold}")

        ru_label = id_map.get(a.get("runner_up") or "") or next((r["intent"] for r in sl if r["intent"] != label), None)
        if ru_label and ru_label in by_intent:
            s1, _ = cat.skill_for(label)
            s2, _ = cat.skill_for(ru_label)
            same = (s1 or {}).get("skill_id") == (s2 or {}).get("skill_id") and s1 is not None
            gap = abs(by_intent[label]["hybrid"] - by_intent[ru_label]["hybrid"])
            if not same and gap < cfg.margin and conf < cfg.high_confidence:
                res.check("margin rule", False, f"runner-up {ru_label} is another skill, shortlist gap {gap:.2f} < {cfg.margin}, "
                          f"confidence {conf:.2f} < {cfg.high_confidence}")
                return self._clarify(res, [label, ru_label], clar_used, "close call between skills")
            res.check("margin rule", True, "same skill" if same else f"gap {gap:.2f} or confidence {conf:.2f} is enough")

        # slots: the model gives words, code resolves them
        slots_words = {s.get("name"): s.get("value", "") for s in a.get("slots", []) if isinstance(s, dict)}
        resolved, missing = {}, []
        for name, d in cat.slots(label).items():
            val, note = self._resolve(name, d, slots_words.get(name, ""), ctx, text)
            if val is None and d["required"]:
                missing.append(name)
            elif val is not None:
                resolved[name] = val
            if note == "denied":
                res.check("entitlement", False, f"{ctx['advisor_id']} is not entitled to {val}")
                res.outcome, res.intent, res.capability = "access_denied", label, cap["id"]
                res.message = "That client isn't in your book, so I can't look at it."
                return res
        res.slots = resolved
        if "household" in resolved:
            res.check("entitlement", True, f"{ctx['advisor_id']} → {resolved['household']}")
        if missing:
            res.check("required slots", False, ", ".join(missing))
            res.outcome, res.intent, res.capability = "ask_slot", label, cap["id"]
            res.message = "Which client do you mean?" if "household" in missing else \
                f"I need one more detail: {', '.join(cat.slots(label)[m]['meaning'] for m in missing)}."
            return res
        res.check("required slots", True, ", ".join(f"{k}={v}" for k, v in resolved.items()) or "none needed")

        skill, mode = cat.skill_for(label)
        res.intent, res.capability, res.skill_mode = label, cap["id"], mode
        if skill is None:
            if mode.startswith("handler:"):
                res.check("skill", True, f"no skill; hand off to {mode[8:]}")
                res.outcome, res.message = "handoff", f"Opening the {mode[8:].replace('_', ' ')}."
                return res
            res.check("skill", False, f"no skill runs {cap['id']} yet")
            res.outcome, res.message = "gap", DEFAULT_GAP_RESPONSE
            self._log(text, f"no_skill:{cap['id']}")
            return res
        ok = skill["status"] == "APPROVED" or not cfg.require_approved
        res.check("skill version", ok, f"{skill['skill_id']} v{skill['version']} {skill['status']}"
                  + ("" if skill["status"] == "APPROVED" else " (pilot allows drafts)" if ok else " → not approved"))
        if not ok:
            res.outcome, res.message = "gap", "That skill isn't approved yet."
            return res
        res.skill = skill["skill_id"]
        res.plan = skill["plan"] if mode == "full" else self._sub_plan(skill["plan"], cap["id"])
        action = cap["action"]
        res.check("policy pre-check", True, f"action {action}, {cap['effect']}, autonomy {cap['autonomy']}"
                  + ("; compliance disclosures added" if action == "evaluate" else "")
                  + ("; advisor confirmation required" if cap["effect"] != "read_only" else ""))
        res.outcome = "routed"
        return res

    def _sub_plan(self, plan, cap_id):
        deps, todo = set(), [cap_id]
        while todo:
            c = todo.pop()
            if c in deps:
                continue
            deps.add(c)
            todo += self.cat.caps.get(c, {}).get("depends_on", [])
        return [c for c in plan if c in deps]

    def _resolve(self, name, d, words_, ctx, text):
        if d["resolver"] == "client":
            directory = ctx.get("clients") or []
            for c in directory:
                if re.search(r"\b" + re.escape(c["name"]) + r"s?\b", text, re.I) or (words_ and c["name"].lower() in words_.lower()):
                    return c["id"], ("denied" if c.get("advisor") and c["advisor"] != ctx["advisor_id"] else "")
            if ctx.get("client_in_focus") and (not words_ or FOCUS_WORDS.search(words_) or FOCUS_WORDS.search(text)):
                return ctx["client_in_focus"], ""
            return None, ""
        if d["resolver"] == "book":
            return ctx["advisor_id"], ""
        if d["resolver"] == "accounts":
            return (ctx.get("accounts_in_focus") or None), ""
        if d["resolver"] == "program":
            return (words_.strip().lower().replace(" ", "_") if words_ else d.get("default")), ""
        if d["resolver"] == "text":
            return (words_ or None) if not d["required"] else (words_ or text), ""
        return (words_ or None), ""

    # ---------------------------------------------------------------- outcomes
    def _clarify(self, res, cands, used, why):
        cands = list(dict.fromkeys(c for c in cands if c in self.cat.intents))[:3]
        if used >= self.cfg.max_clarify or len(cands) < 2:
            res.check("clarify allowed", False, f"{why}; already asked {used} time(s)" if used else f"{why}; fewer than two choices")
            res.outcome = "out_of_scope"
            res.message = "I'm not sure what you need. Could you say it another way?"
            return res
        res.check("clarify allowed", True, why)
        res.outcome = "clarify"
        res.choices = [dict(label=self.cat.clarify_label(c), intent=c) for c in cands]
        res.message = "Which do you mean?"
        return res

    def _gap(self, res, text, label):
        rec = self.cat.agent_record(label)
        res.outcome, res.intent, res.capability = "gap", label, rec["capability"]["id"]
        wording = INTENT_EXTRAS.get(label, {}).get("gap_response") or DEFAULT_GAP_RESPONSE
        res.message = wording.replace("{topic}", self.cat.clarify_label(label).lower())
        if FALLBACK_INTENT in self.cat.intents:
            res.offer = dict(intent=FALLBACK_INTENT, label="Find the right specialist contact",
                             slots=dict(topic=self.cat.clarify_label(label)))
        self._log(text, f"capability_gap:{rec['capability']['id']}")
        res.check("demand logged", True, f"capability_gap:{rec['capability']['id']}")
        return res

    def _out_of_scope(self, res, text):
        res.outcome = "out_of_scope"
        res.message = res.message or "That's outside what I can help with here. I've logged it so the owners can see the demand."
        self._log(text, "unknown_intent")
        return res

    def _log(self, text, routed_to):
        if self.cfg.log_demand:
            db.log_demand(self.st.con, text, routed_to, 0.0, "router")

    def choose(self, res, intent, context=None):
        """The advisor picked a clarify choice: route straight to it without another model call."""
        ctx = dict(context or {})
        ctx.setdefault("advisor_id", "A01")
        new = RouteResult(res.request_id + "-c", res.question, res.provider, res.model)
        new.shortlist, new.agent_records = res.shortlist, res.agent_records
        new.check("advisor choice", True, f"{intent} (label source: advisor)")
        answer = dict(decision="route", option_id="opt_choice", slots=[], missing=[], candidates=[],
                      runner_up=None, confidence=1.0, reason="Chosen by the advisor.")
        new.model_answer = answer
        out = self._decide(new, res.question, ctx, answer, {"opt_choice": intent}, res.shortlist, self.cfg.max_clarify)
        return self._finish(out, ctx, out)

    def _finish(self, res, ctx, out):
        out = out or res
        trace = dict(out.to_dict(), catalog_version=self.st.reg.get("version"), prompt_version=PROMPT_VERSION,
                     config=asdict(self.cfg))
        trace.pop("agent_records", None)
        self.st.con.execute("INSERT OR REPLACE INTO route_traces VALUES (?,?,?,?,?,?,?,?,?,?)",
                            (out.request_id, db.now(), ctx.get("advisor_id"), out.question, out.provider, out.model,
                             out.outcome, out.intent, out.skill, json.dumps(trace, default=str)))
        self.st.con.commit()
        return out


def traces(con, limit=50):
    try:
        rows = con.execute("SELECT request_id, at, advisor_id, question, provider, model, outcome, intent, skill FROM route_traces "
                           "ORDER BY at DESC LIMIT ?", (limit,)).fetchall()
    except sqlite3.OperationalError:
        return []
    keys = ["request_id", "at", "advisor_id", "question", "provider", "model", "outcome", "intent", "skill"]
    return [dict(zip(keys, r)) for r in rows]
```

`studio/router_eval.py`:

```python
"""v1.4: evaluate a router (stand-in, Claude Haiku, OpenAI mini) on the labelled question sets.

A question counts as:
  right     routed to an intent whose skill is the expected skill (or a gap, when a gap is expected)
  clarify+  asked to clarify and the expected skill is one of the choices (safe, costs the advisor one click)
  clarify-  asked to clarify without the expected skill among the choices
  wrong     routed somewhere else, or a gap / out of scope when a skill was expected
"""
import json
import time
from pathlib import Path

from .router import Router, clients_from_snapshot

ROOT = Path(__file__).resolve().parent.parent

DEMO_SCRIPT = {
    "Could they move into the advisory program, and would it cost them more?":
        dict(intent="conversion_suitability_assess", confidence=0.88, runner_up_intent="eligibility_evaluate",
             slots=[{"name": "household", "value": "client in focus"}],
             reason="Asks both whether they can move and whether it costs more; the full assessment covers both."),
    "Should I do something about the cash here?":
        dict(decision="clarify", candidate_intents=["cash_options", "conversion_suitability_assess"], confidence=0.52,
             reason="'Here' is the open household. 'Do something about the cash' could mean options to invest it, or "
                    "whether idle cash is a reason to consider the advisory program."),
    "My prospect is selling a commercial building next quarter. Can we use a DST or something to defer the gain?":
        dict(intent="wealth_planning", confidence=0.84, reason="Gain deferral on a real-estate sale; not a stock position."),
}
DEMO_QUESTIONS = list(DEMO_SCRIPT) + ["Can Whitaker move to Advisory?", "Can Patel move to Advisory?",
                                      "Who in my book should move to Advisory?",
                                      "The order has been pending for two weeks. What's holding it up?", "asdf qwerty"]


def load_set(name, limit=None):
    if name == "round2":
        rows = [dict(id=f"R{n:02d}", question=q["query"], skill=q["skill"], capability=q["capability"])
                for n, q in enumerate(json.load(open(ROOT / "data" / "question_bank_round2.json")), 1)]
    else:
        field = "reworded" if name == "reworded" else "query"
        rows = [dict(id=q["id"], question=q[field], skill=q["skill"], capability=q["capability"])
                for q in json.load(open(ROOT / "data" / "question_bank.json"))]
    return rows[:limit] if limit else rows


def _skill_of(router, intent):
    if not intent:
        return None
    s, mode = router.cat.skill_for(intent)
    return s["skill_id"] if s else None


def evaluate(studio, provider, set_name="round2", limit=None, config=None, progress=None):
    from dataclasses import replace
    from .router import RouterConfig
    router = Router(studio, provider, replace(config or RouterConfig(), log_demand=False))
    clients = clients_from_snapshot()
    rows, t0 = [], time.time()
    data = load_set(set_name, limit)
    for n, q in enumerate(data):
        res = router.route(q["question"], dict(advisor_id="A01", clients=clients), request_id=f"eval-{set_name}-{q['id']}")
        exp_gap = router.cat.caps.get(q["capability"], {}).get("status") == "GAP"
        got_skill = _skill_of(router, res.intent) if res.outcome in ("routed", "ask_slot", "access_denied") else None
        choice_skills = [_skill_of(router, c["intent"]) for c in res.choices]
        if exp_gap:
            verdict = "right" if res.outcome == "gap" and res.capability == q["capability"] else \
                      "clarify-" if res.outcome == "clarify" else "wrong"
        elif res.outcome == "clarify":
            verdict = "clarify+" if q["skill"] in choice_skills else "clarify-"
        else:
            verdict = "right" if got_skill == q["skill"] else "wrong"
        rows.append(dict(id=q["id"], question=q["question"], expected=q["skill"] or f"gap:{q['capability']}",
                         outcome=res.outcome, intent=res.intent, skill=got_skill, choices=", ".join(filter(None, choice_skills)),
                         verdict=verdict, fallback=res.fallback, error=res.error, input_tokens=res.input_tokens,
                         output_tokens=res.output_tokens, latency_ms=res.latency_ms, cost_usd=res.cost_usd or 0.0,
                         cached=res.cached))
        if progress:
            progress((n + 1) / len(data))
    n = len(rows) or 1
    count = lambda v: sum(r["verdict"] == v for r in rows)
    lat = sorted(r["latency_ms"] for r in rows if not r["cached"] and r["latency_ms"])
    summary = dict(set=set_name, questions=len(rows), provider=router.provider.name if router.provider else "stand-in",
                   model=router.provider.model if router.provider else "keyword+tfidf",
                   right=count("right"), clarify_ok=count("clarify+"), clarify_bad=count("clarify-"), wrong=count("wrong"),
                   right_pct=round(100 * count("right") / n, 1),
                   safe_pct=round(100 * (count("right") + count("clarify+")) / n, 1),
                   fallbacks=sum(r["fallback"] for r in rows), cached=sum(r["cached"] for r in rows),
                   input_tokens=sum(r["input_tokens"] for r in rows), output_tokens=sum(r["output_tokens"] for r in rows),
                   cost_usd=round(sum(r["cost_usd"] for r in rows), 5),
                   p50_ms=lat[len(lat) // 2] if lat else None, p95_ms=lat[int(len(lat) * 0.95) - 1] if lat else None,
                   seconds=round(time.time() - t0, 1))
    return summary, rows


def estimate_request_tokens(studio, set_name="round2", limit=20):
    """Rough prompt size (characters / 4) of real routing requests, for a cost estimate before a live run."""
    r = Router(studio)
    sizes = []
    for q in load_set(set_name, limit):
        sl, ex, _ = r.shortlist(q["question"])
        req, _ = r.build_request(q["question"], {}, sl, ex, "est")
        sizes.append(len(req["system"]) + len(json.dumps(req["user"])) + len(json.dumps(req["schema"])))
    return int(sum(sizes) / len(sizes) / 4) if sizes else 0
```

`prove_routing_llm.py`:

```python
"""Compare routers on the labelled question sets and write docs/llm-routing.md.

    python prove_routing_llm.py                                   # stand-in only (no keys needed)
    ANTHROPIC_API_KEY=... OPENAI_API_KEY=... python prove_routing_llm.py --routers standin,anthropic,openai
    python prove_routing_llm.py --routers anthropic --sets round2 --limit 10 --model claude-haiku-5-5

Model answers are cached in the Studio database, so re-running costs nothing unless the prompt or catalog changed.
Routers whose key is missing are skipped and listed as skipped.
"""
import argparse
import os
import tempfile
from pathlib import Path

from studio import llm, samples
from studio.router import RouterConfig
from studio.router_eval import estimate_request_tokens, evaluate
from studio.service import Studio

ROOT = Path(__file__).resolve().parent


def table(h, rows):
    out = ["| " + " | ".join(h) + " |", "|" + "---|" * len(h)]
    return "\n".join(out + ["| " + " | ".join(str(c).replace("|", "\\|") for c in r) + " |" for r in rows])


def main(argv=None):
    ap = argparse.ArgumentParser()
    ap.add_argument("--routers", default="standin")
    ap.add_argument("--sets", default="round2,reworded", help="round2, reworded, original (original is not held out)")
    ap.add_argument("--limit", type=int, default=0)
    ap.add_argument("--model", default=None, help="override the model id for live routers")
    ap.add_argument("--db", default=None, help="Studio database (keeps the answer cache between runs)")
    ap.add_argument("--out", default=str(ROOT / "docs" / "llm-routing.md"))
    a = ap.parse_args(argv)
    db_path = a.db or os.path.join(tempfile.mkdtemp(), "eval.db")
    st = Studio(db_path)
    samples.load(st)
    summaries, misses, skipped = [], {}, []
    for kind in [k.strip() for k in a.routers.split(",") if k.strip()]:
        prov = None if kind == "standin" else llm.make_provider(kind, a.model)
        if prov is not None:
            ok, why = prov.available()
            if not ok:
                skipped.append((kind, why))
                print(f"skip {kind}: {why}")
                continue
        for s in [x.strip() for x in a.sets.split(",") if x.strip()]:
            summary, rows = evaluate(st, prov, s, a.limit or None, RouterConfig())
            summaries.append(summary)
            misses[(summary["provider"], summary["model"], s)] = [r for r in rows if r["verdict"] != "right"]
            print({k: summary[k] for k in ("provider", "model", "set", "right", "questions", "right_pct", "safe_pct", "cost_usd", "p50_ms")})
    tok = estimate_request_tokens(st, "round2")
    md = ["# Model routing: comparison on the labelled question sets", "",
          "Generated by `python prove_routing_llm.py`. All questions and data are made up. *Right* = routed to the "
          "expected skill (or the expected gap). *Safe* = right, or a clarifying question that offers the expected skill. "
          "*Wrong* = routed elsewhere, or out of scope / gap when a skill exists. A route that stops to ask which client "
          "(no client is open during evaluation) counts by its skill.", "",
          table(["Router", "Model", "Set", "Questions", "Right", "Safe", "Clarify (useful / not)", "Wrong", "Fallbacks", "Cost (USD)", "p50 / p95 ms"],
                [[x["provider"], x["model"], x["set"], x["questions"], f"{x['right']} ({x['right_pct']}%)", f"{x['safe_pct']}%",
                  f"{x['clarify_ok']} / {x['clarify_bad']}", x["wrong"], x["fallbacks"], f"{x['cost_usd']:.4f}",
                  f"{x['p50_ms'] or '–'} / {x['p95_ms'] or '–'}"] for x in summaries]), ""]
    if skipped:
        md += ["**Skipped:** " + "; ".join(f"{k} ({w})" for k, w in skipped) + ".", ""]
    md += [f"A routing request is about {tok} input tokens (system message, up to 6 options, schema) and about 100 output "
           "tokens. At $0.10 / $0.50 per million tokens (Claude Haiku 5.5 and GPT-6 Luna list prices, December 2026) that is "
           f"about ${(tok * 0.10 + 100 * 0.50) / 1e6 * 1000:.3f} per 1,000 requests, before caching.", "",
           "**About the stand-in row.** The stand-in takes the top shortlist option with a confidence made up from the score gap, "
           "so it clarifies more and is wrong more than a model. It shows how the agent's checks behave with no model in the loop; it is "
           "not a target.", ""]
    for (p, m, s), rows in misses.items():
        if not rows:
            continue
        md += [f"## Not right: {p} ({m}), {s}", "",
               table(["#", "Question", "Expected", "Outcome", "Routed to / choices"],
                     [[r["id"], r["question"], r["expected"], r["outcome"], r["skill"] or r["choices"] or r["intent"] or "–"] for r in rows]), ""]
    Path(a.out).parent.mkdir(exist_ok=True)
    Path(a.out).write_text("\n".join(md))
    print("wrote", a.out)
    return summaries


if __name__ == "__main__":
    main()
```

Router page in `app.py` (insert before the Registry page, and add "Router" to the sidebar list):

```python
# ---------------------------------------------------------------- page: router (v1.4)
elif page == "Router":
    from studio import llm
    from studio.router import Router, RouterConfig, clients_from_snapshot, traces
    from studio.router_eval import DEMO_QUESTIONS, DEMO_SCRIPT, estimate_request_tokens, evaluate

    st.header("Router: match a request to an intent, a skill and capabilities")
    st.caption("The agent shortlists intents from the catalog; a small model picks one, asks to clarify, or says out of "
               "scope; the agent checks the pick before anything runs. The model never sees client data, ids, scores or "
               "tools, and can't choose anything outside the shortlist.")
    KINDS = {"Stand-in (no model)": None, "Claude Haiku": "anthropic", "OpenAI mini": "openai",
             "Scripted demo (not a model)": "scripted"}
    with st.expander("Router settings", expanded=True):
        c1, c2, c3 = st.columns([2, 2, 3])
        kind_label = c1.radio("Router", list(KINDS), key="rt_kind")
        kind = KINDS[kind_label]
        default_model = {"anthropic": llm.ANTHROPIC_MODEL, "openai": llm.OPENAI_MODEL}.get(kind, "")
        model = c2.text_input("Model", default_model, key=f"rt_model_{kind}", disabled=kind not in ("anthropic", "openai"))
        thr = c3.slider("Confidence needed to route", 0.5, 0.95, 0.70, 0.05, key="rt_thr")
        mar = c3.slider("Shortlist margin between skills", 0.0, 0.4, 0.15, 0.05, key="rt_mar")
        cache = c2.checkbox("Reuse cached model answers", True, key="rt_cache")
        provider = llm.make_provider(kind, model or None) if kind != "scripted" else llm.ScriptedProvider(DEMO_SCRIPT)
        ok, why = provider.available() if provider else (True, "")
        if kind in ("anthropic", "openai"):
            if ok:
                c1.success(f"{provider.model}: key found. Requests go to the vendor.")
            else:
                c1.error(f"{why}. Set it in the environment and restart.")
        elif kind == "scripted":
            c1.info("Scripted answers for the walkthrough questions; otherwise a simple word-overlap rule.")
    cfg = RouterConfig(threshold=thr, margin=mar, use_cache=cache)
    router = Router(S, provider if ok else None, cfg)
    clients = clients_from_snapshot()
    names = {c["id"]: c["name"] for c in clients}

    t_try, t_traces, t_eval = st.tabs(["Try a request", "Traces", "Evaluate on the question bank"])
    with t_try:
        c1, c2 = st.columns([1, 2])
        focus = c1.selectbox("Client open on screen", [None] + list(names), format_func=lambda h: "none" if h is None else names[h], key="rt_focus")
        advisor = c1.selectbox("Advisor", ["A01", "A02"], key="rt_adv")
        sample = c2.selectbox("Example", ["(type your own)"] + DEMO_QUESTIONS, key="rt_sample")
        q = c2.text_area("Advisor request", "" if sample.startswith("(") else sample, height=80, key=f"rt_q_{sample}")
        context = dict(advisor_id=advisor, client_in_focus=focus, clients=clients)
        if st.button("Route", type="primary", key="rt_go", disabled=not q.strip()):
            st.session_state["rt_res"] = router.route(q.strip(), context)
            st.session_state["rt_ctx"] = context
        res = st.session_state.get("rt_res")
        if res:
            o = res.outcome
            if o == "routed":
                st.success(f"**Routed** → skill `{res.skill}` ({res.skill_mode}) · intent `{res.intent}` · capability `{res.capability}`")
                st.markdown(f"**Slots:** {res.slots or 'none'}  \n**Plan:** {' → '.join(res.plan)}")
            elif o == "clarify":
                st.warning(f"**Clarify:** {res.message}")
                cols = st.columns(len(res.choices))
                for col, ch in zip(cols, res.choices):
                    if col.button(ch["label"], key=f"rt_choice_{ch['intent']}"):
                        st.session_state["rt_res"] = router.choose(res, ch["intent"], st.session_state.get("rt_ctx"))
                        st.rerun()
            elif o == "gap":
                st.error(f"**Not available yet:** {res.message}")
                if res.offer and st.button(res.offer["label"], key="rt_offer"):
                    st.session_state["rt_res"] = router.choose(res, res.offer["intent"], st.session_state.get("rt_ctx"))
                    st.rerun()
            elif o == "handoff":
                st.info(f"**Hand-off:** {res.message} (intent `{res.intent}`)")
            else:
                st.error(f"**{o.replace('_', ' ').capitalize()}:** {res.message}")
            m = st.columns(5)
            m[0].metric("Router", res.provider)
            m[1].metric("Latency", f"{res.latency_ms} ms" if res.latency_ms else "–")
            m[2].metric("Tokens in / out", f"{res.input_tokens} / {res.output_tokens}" if res.input_tokens else "–")
            m[3].metric("Cost", f"${res.cost_usd:.6f}" if res.cost_usd else "–")
            m[4].metric("Fallback", "yes" if res.fallback else "no", help=res.error or "")
            st.markdown("**Agent checks**")
            st.dataframe(pd.DataFrame(res.checks), hide_index=True, use_container_width=True)
            with st.expander("What the agent saw: the shortlist and every option's full record"):
                st.dataframe(pd.DataFrame(res.shortlist), hide_index=True, use_container_width=True)
                for label, rec in res.agent_records.items():
                    st.markdown(f"**{label}**")
                    st.json(rec, expanded=False)
            with st.expander("What the model saw: the exact request", expanded=res.model_request is not None):
                if res.model_request:
                    st.markdown("System message")
                    st.code(res.model_request["system"], language="text")
                    st.markdown("User message (JSON)")
                    st.json(res.model_request["user"], expanded=True)
                    if res.model_request.get("second_page"):
                        st.markdown("Second page (widen once)")
                        st.json(res.model_request["second_page"], expanded=False)
                else:
                    st.caption("No model call (stand-in router, an advisor choice, or the request was below the shortlist floor).")
            with st.expander("The model's answer (route tool call)"):
                st.json(res.model_answer or {}, expanded=True)

    with t_traces:
        tr = traces(S.con, 200)
        st.dataframe(pd.DataFrame(tr), hide_index=True, use_container_width=True)
        if tr:
            rid = st.selectbox("Open a trace", [t["request_id"] for t in tr], key="rt_trace")
            row = S.con.execute("SELECT trace FROM route_traces WHERE request_id=?", (rid,)).fetchone()
            st.json(json.loads(row[0]), expanded=False)

    with t_eval:
        c1, c2 = st.columns(2)
        set_name = c1.selectbox("Question set", ["round2", "reworded", "original"], key="rt_set",
                                format_func={"round2": "Round 2 (44, never used for tuning)", "reworded": "Reworded (153)",
                                             "original": "Original wording (153)"}.get)
        limit = c2.number_input("Questions (0 = all)", 0, 153, 0, key="rt_lim")
        if provider is not None and getattr(provider, "live", False) and ok:
            tok = estimate_request_tokens(S, set_name)
            n = limit or (44 if set_name == "round2" else 153)
            price = llm.PRICES.get(provider.model)
            est = f" ≈ ${n * (tok * price[0] + 120 * price[1]) / 1e6:.4f}" if price else ""
            st.caption(f"About {tok} input tokens per request × {n} requests{est} (cached answers are free).")
        if st.button("Run evaluation", key="rt_eval_go"):
            bar = st.progress(0.0)
            summary, rows = evaluate(S, router.provider, set_name, limit or None, cfg, progress=bar.progress)
            st.session_state["rt_eval"] = (summary, rows)
        if st.session_state.get("rt_eval"):
            summary, rows = st.session_state["rt_eval"]
            m = st.columns(5)
            m[0].metric("Right skill", f"{summary['right']}/{summary['questions']}", f"{summary['right_pct']}%")
            m[1].metric("Safe (right or useful clarify)", f"{summary['safe_pct']}%")
            m[2].metric("Wrong", summary["wrong"])
            m[3].metric("Cost", f"${summary['cost_usd']:.4f}")
            m[4].metric("p50 latency", f"{summary['p50_ms']} ms" if summary["p50_ms"] else "–")
            only = st.toggle("Only show misses", key="rt_eval_only")
            df = pd.DataFrame(rows)
            if only:
                df = df[df.verdict != "right"]
            st.dataframe(df, hide_index=True, use_container_width=True)
```

### 18.4 Acceptance tests (`tests/test_router.py`)

The real SDKs run against a mock HTTP transport (`httpx2.MockTransport`), so request bodies are exactly what would be sent, and responses are parsed by the SDKs' own types. No network.

| # | Test | Expected |
|---|---|---|
| 53 | Claude Haiku request and parse | POST `/v1/messages`; model `claude-haiku-5-5`; `tool_choice` forced to `route`; `input_schema` = the route schema; routed to brokerage-transition-assessment (full), household `H-WHI`, plan ends with `conversion.assess`; cost = (1800 × 0.10 + 90 × 0.50) / 1e6 |
| 54 | OpenAI mini request and parse | POST `/v1/responses`; model `gpt-6-luna`; function tool with `strict: true`; `tool_choice` forced; `instructions` = system prompt; `store: false`; routed |
| 55 | Strict schema | every object: `additionalProperties: false`, all properties required |
| 56 | Model view is clean | no client id or name, capability id, tool, status, score, owner or skill id in the request; option ids `opt_1…`; 4–7 options |
| 57 | Shuffle | same request id → same order; different ids → different orders |
| 58 | Walkthrough example 2 | clarify between `cash_options` and another shortlisted intent; ambiguous terms sent; the advisor's choice routes to cash-and-liquidity-options with no second model call |
| 59 | Walkthrough example 3 | gap `wealth_planning`, message names the topic, offers `contact_route`, one demand row added |
| 60 | Gap without evidence | "What's holding it up?" picked as `holding_screen` → clarify, gap evidence check fails |
| 61 | Pick off the shortlist | `opt_99` → clarify |
| 62 | Low confidence | 0.55 → clarify between the pick and the runner-up |
| 63 | Margin rule | close options in different skills → clarify |
| 64 | Entitlement | "Can Patel move to Advisory?" → `access_denied` |
| 65 | Missing client | no client open, none named → `ask_slot` "Which client…" |
| 66 | Sub-mode | `eligibility_evaluate` → brokerage skill, mode "eligibility only", plan `[eligibility.evaluate]` |
| 67 | Hand-off | `conversion_discover` → `handoff`, `handler:opportunity_list` |
| 68 | Junk | "asdf qwerty" → out of scope, no model call |
| 69 | Widen once | out of scope on page 1, route on page 2 → two calls, routed, shortlist grows |
| 70 | Vendor error | HTTP 500 → fallback to stand-in, flagged |
| 71 | Malformed answer | `decision: maybe` → fallback, error names the decision |
| 72 | Cache | the same request twice → one vendor call, second result cached |
| 73 | Traces | a trace row with shortlist, checks and prompt version |
| 74 | Shortlist recall | reworded ≥ 150/153 (reference 153), round 2 ≥ 40/44 (reference 41) |
| 75 | Missing keys | both providers report the missing variable |
| 76 | Router page (AppTest) | scripted demo routes example 1 to the brokerage skill, clarifies example 2, the choice routes to cash-and-liquidity-options |
| 77 | Evaluation | 12 round-2 questions all classified; the gap backlog is unchanged |
| 78 | Report script | stand-in row written; a router without a key is listed as skipped |

### 18.5 Reference results (stand-in through the agent's checks)

Generated by `python prove_routing_llm.py`. All questions and data are made up. *Right* = routed to the expected skill (or the expected gap). *Safe* = right, or a clarifying question that offers the expected skill. *Wrong* = routed elsewhere, or out of scope / gap when a skill exists. A route that stops to ask which client (no client is open during evaluation) counts by its skill.

| Router | Model | Set | Questions | Right | Safe | Clarify (useful / not) | Wrong | Fallbacks | Cost (USD) | p50 / p95 ms |
|---|---|---|---|---|---|---|---|---|---|---|
| stand-in | keyword+tfidf | round2 | 44 | 28 (63.6%) | 90.9% | 12 / 4 | 0 | 0 | 0.0000 | – / – |
| stand-in | keyword+tfidf | reworded | 153 | 103 (67.3%) | 98.0% | 47 / 0 | 3 | 0 | 0.0000 | – / – |

**Skipped:** anthropic (ANTHROPIC_API_KEY is not set); openai (OPENAI_API_KEY is not set).

A routing request is about 1503 input tokens (system message, up to 6 options, schema) and about 100 output tokens. At $0.10 / $0.50 per million tokens (Claude Haiku 5.5 and GPT-6 Luna list prices, December 2026) that is about $0.200 per 1,000 requests, before caching.

**About the stand-in row.** The stand-in takes the top shortlist option with a confidence made up from the score gap, so it clarifies more and is wrong more than a model. It shows how the agent's checks behave with no model in the loop; it is not a target.

Live results for Claude Haiku and the OpenAI mini model were not produced here (the build workspace can't reach either vendor). Run `python prove_routing_llm.py --routers standin,anthropic,openai` with keys.

### 18.6 Build order for v1.4

1. `intent_view.py`, then `llm.py` with the scripted provider. Run tests 55–57.
2. `router.py`. Run tests 58–69 and 73–74 with the scripted and stand-in providers.
3. The two vendor providers. Run tests 53–54, 70–72 and 75 against the mock transport.
4. `router_eval.py`, `prove_routing_llm.py`, the Router page. Run tests 76–78, then the whole suite.

### 18.7 Limits

- **No live numbers yet.** Accuracy, latency and cost for both models need a run with keys.
- **Lexical shortlist.** The shortlist uses TF-IDF, not embeddings. On round 2 it contains the right intent for 41 of 44 questions; widen-once helps only when the right intent is in the next six. Production should shortlist with embeddings.
- **Target-state catalog fields** (slots, not_for, clarify labels, gap wording) live in `intent_view.py` here; in production they belong in the registry under the taxonomy approval flow.
- **Pilot allows draft skills** (`require_approved=False`); production sets it to True.
- **One clarifying question per request**, then "say it another way".

---

## 19. v1.5: data points from each MCP tool in the Test lab

**Goal.** For every scenario run, show the data each MCP tool returned, field by field, and how the run used it: quoted in the answer, named in the answer, used by a check or calculation, or only read. Add a grader that every quoted number came back from an allowed tool, and flag fields used outside the capability's data contract. Implemented in the reference code; all 91 tests pass.

### 19.1 Change summary

| Area | Change |
|---|---|
| `studio/runtime.py` | `Ctx.current_cap`; the gateway (`Ctx.call`) records `seq, step, tool, server, allowed, args, reads` and wraps the snapshot in `RecordingSnap` for the call; rows come back as `TrackedRow` (a dict that records which fields are read); `datapoints()`, `mark_usage()`; subject resolution is recorded as call 1, `runtime:resolve_subject`; `execute` returns `mark_usage(result, spec)` |
| `studio/testlab.py` | New grader **numbers read through tools**: every fact version cited by an answer number (other than `question:`) must belong to a data point returned by an allowed call |
| `app.py` | Test lab → Run scenarios → inspected scenario: new section **Data used from each MCP tool** (5 metrics, a calls table, a data-points table with a filter: Shown in the answer · Used by the run · Everything read, and a warning for fields used outside the contract); sidebar caption "Version 1.5" |
| Tests | `tests/test_datapoints.py` (tests 79–88) |

### 19.2 Rules

- **One data point per field** of every row a tool returned, excluding the record key columns (`RECORD_KEY`) and `fact_version_id`. A policy row gives one data point: field `value`, fact `policy:<name>`, with the policy version.
- **Usage**, checked in this order: not touched by the run → `read`. Touched and numeric, with an answer number citing the same fact version that renders equal to the value as money, pct, pts or days → `quoted` (`shown_as` = that text). Touched, text longer than 3 characters, and appearing as a whole word in the answer → `named`. Otherwise → `used`.
- **`in_contract`:** the field is in `DATA_DEPENDENCIES` for any capability in the plan, or the source is `policy`. The screen warns about fields that were used (not just read) outside the contract, except subject resolution.
- Each call also gets `rows_read` and `used_count`.

### 19.3 Code (copy verbatim)

Gateway and recording (`studio/runtime.py`, from `Ctx.call` up to the stub tools):

```python
    def call(self, tool, fn, *a):
        """The gateway: only the skill's allowed tools run; every call is recorded with its arguments and every
        snapshot read the tool made (v1.5: the data points it returned)."""
        rec = dict(seq=len(self.calls) + 1, step=self.current_cap, tool=tool, server=tool.split(":")[0],
                   allowed=tool in self.spec["tools_allowed"], args=_summarise_args(a), reads=[])
        self.calls.append(rec)
        if not rec["allowed"]:
            self.violations.append(tool)
            raise ToolRefused(tool)
        snap, self.snap = self.snap, RecordingSnap(self.snap, rec["reads"])
        try:
            return fn(self, *a)
        finally:
            self.snap = snap


# ---------------------------------------------------------------- v1.5: record what each tool read
class TrackedRow(dict):
    """A snapshot row that remembers which fields the runtime actually looked at (anywhere in the run)."""

    def __init__(self, *a, **k):
        super().__init__(*a, **k)
        self.accessed = set()

    def __getitem__(self, k):
        self.accessed.add(k)
        return super().__getitem__(k)

    def get(self, k, default=None):
        self.accessed.add(k)
        return super().get(k, default)


class RecordingSnap:
    """Wraps a snapshot during one tool call and records every read: table, filter, rows returned."""

    def __init__(self, snap, sink):
        self._snap, self._sink = snap, sink

    def rows(self, table, where="1=1", args=()):
        out = [TrackedRow(r) for r in self._snap.rows(table, where, args)]
        self._sink.append(dict(table=table, where=where, args=list(args), rows=out))
        return out

    def one(self, table, where, args=()):
        r = self.rows(table, where, args)
        return r[0] if r else None

    def policy(self, name):
        r = self.one("policy", "name=?", [name])
        return (r["value"], r["policy_version"]) if r else (None, None)

    def __getattr__(self, name):
        return getattr(self._snap, name)


RECORD_KEY = {"household": ("household_id",), "account": ("account_id",), "lot": ("lot_id",),
              "household_metrics": ("household_id",), "qualification": ("household_id", "program_name"),
              "entitlement": ("advisor_id", "household_id"), "policy": ("name",)}


def _summarise_args(a):
    out = []
    for x in a:
        if isinstance(x, str):
            out.append(x if len(x) <= 60 else x[:57] + "…")
        elif isinstance(x, dict) and "household" in x and "metrics" in x:
            out.append(f"household record {(x.get('household') or {}).get('household_id')} (from an earlier call)")
        elif isinstance(x, dict) and "fact_version_id" in x:
            out.append(f"{x.get('program_name') or x.get('household_id')} row {x['fact_version_id']} (from an earlier call)")
        elif isinstance(x, dict) and "today" in x:
            out.append("fee estimate (from an earlier call)")
        elif isinstance(x, list):
            out.append(f"{len(x)} item(s)" if x and not isinstance(x[0], dict) else "criteria: " + "; ".join(c.get("label", "") for c in x))
        else:
            out.append(type(x).__name__)
    return ", ".join(out)


def datapoints(rec):
    """Flatten a call's reads into data points: one per field of every row the tool read."""
    out = []
    for r in rec["reads"]:
        t = r["table"]
        for row in r["rows"]:
            key = " · ".join(str(row.get(k)) for k in RECORD_KEY.get(t, ()) if row.get(k) is not None) or "-"
            if t == "policy":
                out.append(dict(source=t, record=dict.get(row, "name"), field="value", value=dict.get(row, "value"),
                                fact=f"policy:{dict.get(row, 'name')}", version=dict.get(row, "policy_version"),
                                accessed="value" in getattr(row, "accessed", ())))
                continue
            fvid = row.get("fact_version_id")
            seen = getattr(row, "accessed", set())
            for f, v in dict.items(row):
                if f == "fact_version_id" or f in RECORD_KEY.get(t, ()):
                    continue
                out.append(dict(source=t, record=key, field=f, value=v, fact=fvid, version=None, accessed=f in seen))
    return out


KINDS = ("money", "pct", "pts", "days")


def mark_usage(result, spec):
    """For every data point a tool returned, say how the answer used it:
      quoted   its value appears in the answer as a number tied to its fact version
      named    a text value the runtime read that appears in the answer (a name, a program, a status)
      used     read by the runtime in a check, filter or calculation, but not shown (e.g. the no-basis flag behind
               "lots worth $380,000", or a meeting date that left a client out)
      read     returned by the tool but never looked at
    Field access is recorded exactly (TrackedRow), so "used" is a fact about the run, not a guess.
    in_contract says whether the field is in the plan's data contract (DATA_DEPENDENCIES); a field that is used but
    outside the contract is a contract gap the pipeline team should hear about."""
    nums = result["answer"]["numbers"]
    text = result["answer"]["text"].lower()
    deps = {}
    for c in spec["capabilities"]:
        for t, fields in DATA_DEPENDENCIES.get(c["id"], {}).items():
            deps.setdefault(t, set()).update(fields)
    for rec in result["calls"]:
        rec["datapoints"] = dps = datapoints(rec)
        for d in dps:
            d["in_contract"] = d["source"] == "policy" or d["field"] in deps.get(d["source"], ())
            d["used"], d["shown_as"] = ("used" if d.pop("accessed") else "read"), ""
            if d["used"] == "read":
                continue
            cited = [n for n in nums if d["fact"] and d["fact"] in n["fv"]]
            if isinstance(d["value"], (int, float)) and not isinstance(d["value"], bool):
                quoted = next((n for n in cited if any(Num(float(d["value"]), k, ()).render() == n["text"] for k in KINDS)), None)
                if quoted:
                    d["used"], d["shown_as"] = "quoted", quoted["text"]
            elif isinstance(d["value"], str) and len(d["value"]) > 3 \
                    and re.search(r"\b" + re.escape(d["value"].lower()) + r"\b", text):
                d["used"], d["shown_as"] = "named", d["value"]
        rec["rows_read"] = sum(len(r["rows"]) for r in rec["reads"])
        rec["used_count"] = sum(d["used"] != "read" for d in dps)
    return result
```

The `execute` changes: before resolving the household, append a `runtime:resolve_subject` call record and swap in a `RecordingSnap` for it; set `ctx.current_cap = cap` before each handler; return `mark_usage(result, spec)`. Import `DATA_DEPENDENCIES` from `.snapshots`.

The grader (`studio/testlab.py`, in `grade`, right after `_numbers_traced`):

```python
    read = {d["fact"] for c in result["calls"] if c["allowed"] for d in c.get("datapoints", [])}
    unread = sorted({f"{n['text']} ({f})" for n in result["answer"]["numbers"] for f in n["fv"]
                     if f and not f.startswith("question:") and f not in read})
    g("numbers read through tools", not unread, "; ".join(unread[:3]) + (" never came back from an allowed tool" if unread else "")
      or f"{sum(len(c.get('datapoints', [])) for c in result['calls'])} data points read; every quoted number came from one")
```

Screen (`app.py`, inside the scenario inspector, after the two columns):

```python
            if r["result"]:
                calls = r["result"]["calls"]
                dps = [dict(d, call=c["seq"], tool=c["tool"], step=c["step"]) for c in calls for d in c.get("datapoints", [])]
                st.markdown("**Data used from each MCP tool**")
                st.caption("Every row a tool returned from the snapshot, field by field, and how the run used it: *quoted* "
                           "(the number appears in the answer), *named* (the text appears in the answer), *used* (read by a "
                           "check, filter or calculation but not shown), *read* (returned but never looked at). Field access "
                           "is recorded as the run happens, so this is what the runtime did, not an estimate.")
                k = st.columns(5)
                k[0].metric("Tool calls", sum(c["server"] != "runtime" for c in calls))
                k[1].metric("Rows returned", sum(c.get("rows_read", 0) for c in calls))
                k[2].metric("Data points read", len(dps))
                k[3].metric("Used by the run", sum(d["used"] != "read" for d in dps))
                k[4].metric("Shown in the answer", sum(d["used"] in ("quoted", "named") for d in dps))
                st.dataframe(pd.DataFrame([dict(**{"#": c["seq"]}, step=c["step"], server=c["server"], tool=c["tool"].split(":")[-1],
                                                allowed="✅" if c["allowed"] else "⛔ refused", arguments=c.get("args", ""),
                                                rows=c.get("rows_read", 0), used=c.get("used_count", 0),
                                                note="" if c.get("rows_read") or not c["allowed"] else "worked on data from an earlier call")
                                           for c in calls]), hide_index=True, use_container_width=True)
                show = st.radio("Data points", ["Shown in the answer", "Used by the run", "Everything read"], horizontal=True,
                                key=f"tl_dp_{sk}_{pick}")
                keep = {"Shown in the answer": ("quoted", "named"), "Used by the run": ("quoted", "named", "used"),
                        "Everything read": ("quoted", "named", "used", "read")}[show]
                order = {"quoted": 0, "named": 1, "used": 2, "read": 3}
                rows_ = sorted([d for d in dps if d["used"] in keep], key=lambda d: (order[d["used"]], d["call"]))
                st.dataframe(pd.DataFrame([dict(**{"call": d["call"]}, tool=d["tool"], table=d["source"], record=d["record"],
                                                field=d["field"], value="" if d["value"] is None else str(d["value"]),
                                                how=d["used"], shown_as=d["shown_as"], fact_version=d["fact"] or "",
                                                in_contract="✅" if d["in_contract"] else "⚠️ no") for d in rows_]),
                             hide_index=True, use_container_width=True)
                gaps = sorted({f"{d['source']}.{d['field']}" for d in dps if d["used"] != "read" and not d["in_contract"]
                               and d["tool"] != "runtime:resolve_subject"})
                if gaps:
                    st.warning("The run used fields that aren't in the plan's data contract: " + ", ".join(gaps) +
                               ". Add them to the contract so the pipeline team tests them, or stop using them.")
```

### 19.4 Acceptance tests (`tests/test_datapoints.py`)

| # | Test | Expected |
|---|---|---|
| 79 | Call records | every call has seq, step, tool, server, allowed, args, reads, datapoints, rows_read, used_count; the first `get_household` for "Should Whitaker move to Advisory?" has step portfolio.review, args `H-WHI`, 5 rows, reads from entitlement, household, account, household_metrics |
| 80 | Quoted fields | cash_excess_uncommitted → $240,000; top_exposure_share → 31%; max_group_drift → 9%; cost_today → $9,800; est_program_cost → $14,200; one_time_cost → $1,500; lot market_value → $380,000; eligibility_status named |
| 81 | Used vs read | lot no_basis and unclassified_share = used; aum and cio_misalignment_pts = read |
| 82 | Policy data points | concentration_line: used, fact `policy:concentration_line`, has a version |
| 83 | Every answer fact came from a tool | for all 25 brokerage scenarios |
| 84 | Contract gaps | (lot, market_value) flagged; (household_metrics, top_exposure_share) not |
| 85 | Refused tool | no data points, 0 rows |
| 86 | Client list | the screen used H-OKA cio_misalignment_pts; never used cash_excess_uncommitted; policy meeting_window_days shown as "90 days" |
| 87 | Grader | a planted number citing a fact no tool returned fails "numbers read through tools"; the real suite still passes |
| 88 | Screen (AppTest) | Test lab run shows "Data points read" and "Shown in the answer"; the filter switches to "Everything read" without error |

### 19.5 Finding

Portfolio review quotes `lot.market_value` and uses `lot.account_id`, but its data contract lists only `lot.no_basis` and `lot.cost_basis`. Either add both fields to `DATA_DEPENDENCIES["portfolio.review"]` (so the pipeline's contract tests cover them), or change the capability. Left unchanged so that the warning can be seen.

### 19.6 Limits

- Tools such as `fee_estimate` and `compare_options` work on rows an earlier call returned, so they show 0 rows ("worked on data from an earlier call"). Real MCP tools would fetch their own data, and their reads would show here.
- "Named" matching is by whole words, so a common word that happens to be a field value can show as named.

---

## 20. v1.6: test scenarios for every skill

**Goal.** Every skill can be tested in the Test lab. Skills without scenarios get scenarios drafted from the question bank. Capabilities without a hand-written handler run on mocked MCP responses. Output sections can name the capability outputs they're written from. Implemented in the reference code; all 101 tests pass.

### 20.1 Change summary

| Area | Change |
|---|---|
| `studio/mcp_mocks.py` (new) | Builds `data/snapshots/mcp-mocks-v1.db` (table `tool_response`) from the registry: for each non-GAP capability without a hand-written handler, each tool fills its share of the outputs (output *j* comes from tool *j* mod the number of tools) with one text item and, for figure-like outputs, one number item with a fact version. Household-scoped tools (client-data, analytics, tax-engine, advice-engine, crm on a capability with a `household` input) return rows for each fixture household |
| `studio/runtime.py` | `Ctx.mocks`; the gateway also wraps the mocks in `RecordingSnap`; `RECORD_KEY["tool_response"]`; new `t_mock` and `h_mock`; `execute(..., focus=None)`: resolves a household when any step consumes `household`, and falls back to the focus client; any non-GAP step without a handler runs `h_mock`; new condition `no_tool_data`; `call_forbidden_tool` also fires in `h_mock` |
| `studio/scenario_gen.py` (new) | Drafts scenarios for skills with none (20.3) and a default acceptance (pass rate ≥ 0.9, 2 snapshots) |
| `studio/samples.py` | `load` always runs `testlab_samples.load`, `skill_library.load`, `mcp_mocks.build`, `scenario_gen.load` |
| `studio/spec.py`, `studio/generator.py` | `section_sources: dict[str, list[str]]`; an output line `Section (from a, b and c)` gives the section `section` and the sources `[a, b, c]` (snake_case) |
| `studio/checks.py` | C21 (`uncovered_outputs`): a mapped section is covered only if every named source is an output of a plan capability |
| `studio/testlab.py` | Focus from a scenario tag `focus:<household>`; numbers traced also accept mock fact versions; the "all output sections" grader skips C21 sections; new coverage dimension "Output sections with a data source" (key `sourced`); `wrong_route` uses the next-ranked capability when no sibling is defined; relevant faults: `ignore_entitlement` only when the plan reads households (or screens the book); verdict faults only with eligibility / portfolio review in the plan; new `overview()` |
| `studio/skill_library.py` | Output sections mapped where a plan output honestly supplies them (14 skills, 20.4) |
| `app.py` | Test lab tab **All skills** (Run every skill, optional fault injection, 4 metrics, one row per skill); sidebar "Version 1.6" |
| Tests | `tests/test_all_skills.py` (tests 89–97); `tests/test_datapoints.py` test 88 now covers a library skill run and an emptied suite |

### 20.2 Code (copy verbatim)

`studio/mcp_mocks.py`:

```python
"""v1.6: mocked MCP tool responses, so every capability can run in the Test lab before its real service exists.

For each capability that isn't a GAP, each of its tools returns records that fill the capability's outputs: a text
item for every output and, for outputs that are figures (costs, values, yields, shares...), a number item that carries
a fact version. Household-scoped tools return records per fixture household. The responses are made up, generated from
the registry, and stored as their own snapshot (mcp-mocks-v1) so the gateway, the data-point view and the
"numbers traced" graders treat them exactly like snapshot data.

What mocked responses prove: routing, the compiled plan, the tool allowlist, that every output section is filled from
a tool, that every number traces to a tool record, the never rules, stale and access-denied handling. What they don't
prove: that the capability's business logic is right. That needs the real service (or a hand-written handler, as the
two sample skills have).
"""
import re
import sqlite3
from pathlib import Path

from .snapshots import SNAPSHOT_DIR

MOCK_ID = "mcp-mocks-v1"
MOCK_PATH = SNAPSHOT_DIR / f"{MOCK_ID}.db"
HOUSEHOLDS = ["H-WHI", "H-VAR", "H-OKA", "H-LIN", "H-MOR", "H-CAS", "H-BRE", "H-PAT", "H-NAK"]
HANDWRITTEN = {"portfolio.review", "eligibility.evaluate", "fee.estimate", "fee.compare", "conversion.assess",
               "monitoring.book_screen"}
HOUSEHOLD_SERVERS = {"client-data", "analytics", "tax-engine", "advice-engine", "crm"}
NUMERIC = re.compile(r"cost|fee|value|yield|return|gain|loss|payout|amount|figure|metric|impact|exposure|share|drift|"
                     r"balance|performance|difference|saving|income|weight|allocation|attribution", re.I)
PCT = re.compile(r"yield|return|share|exposure|drift|weight|allocation|attribution|performance", re.I)


def _label(output):
    return output.replace("_", " ").capitalize()


def _rows_for(cap, tool, outputs, hid, seed):
    """Deterministic made-up items for one tool, one capability, one household (or none)."""
    rows = []
    for n, out in enumerate(outputs):
        if out == "evidence_refs":
            continue
        base = dict(tool=tool, capability=cap["id"], output=out, household_id=hid)
        k = (seed + 7 * n) % 9
        if out in ("citations", "sources"):
            rows.append(dict(base, item=1, label="Source", text=f"Made-up publication {['CIO weekly', 'Outlook', 'Market note'][k % 3]}, "
                                                                f"December 2026, page {k + 2}", value=None, kind=None))
        else:
            rows.append(dict(base, item=1, label=_label(out),
                             text=f"[mocked {tool} response {k + 1} for {out.replace('_', ' ')}]",
                             value=None, kind=None))
            if NUMERIC.search(out):
                pct = bool(PCT.search(out))
                val = round(0.02 + 0.03 * k, 2) if pct else float(5000 * (k + 2))
                rows.append(dict(base, item=2, label=_label(out), text=None, value=val, kind="pct" if pct else "money"))
    for r in rows:
        r["fact_version_id"] = f"{MOCK_ID}:{r['tool']}:{cap['id']}:{r['output']}:{hid or 'all'}:{r['item']}"
    return rows


def build(reg, path=MOCK_PATH, force=False):
    path = Path(path)
    if path.exists() and not force:
        return path
    path.parent.mkdir(parents=True, exist_ok=True)
    if path.exists():
        path.unlink()
    con = sqlite3.connect(str(path))
    con.execute("create table snapshot_meta (snapshot_id TEXT, as_of TEXT, source TEXT, stale INTEGER, note TEXT, schema_version TEXT)")
    con.execute("insert into snapshot_meta values (?,?,?,?,?,?)",
                [MOCK_ID, "2026-12-01", "FIXTURE", 0, "Mocked MCP tool responses generated from the registry (made up)", "mock-1"])
    con.execute("create table tool_response (tool TEXT, capability TEXT, output TEXT, household_id TEXT, item INTEGER, "
                "label TEXT, text TEXT, value REAL, kind TEXT, fact_version_id TEXT)")
    rows = []
    for cid, cap in sorted(reg["capabilities"].items()):
        if cap["status"] == "GAP" or cid in HANDWRITTEN or not cap["tools"]:
            continue
        outs = [o for o in cap["outputs"] if o != "evidence_refs"]
        tools = cap["tools"]
        for t_i, tool in enumerate(tools):
            mine = [o for j, o in enumerate(outs) if j % len(tools) == t_i]      # each output comes from one tool
            if not mine:
                continue
            scoped = "household" in cap["inputs"] and tool.split(":")[0] in HOUSEHOLD_SERVERS
            for h_i, hid in enumerate(HOUSEHOLDS if scoped else [None]):
                rows += _rows_for(cap, tool, mine, hid, seed=len(cid) + t_i + h_i)
    con.executemany("insert into tool_response values (?,?,?,?,?,?,?,?,?,?)",
                    [[r["tool"], r["capability"], r["output"], r["household_id"], r["item"], r["label"], r["text"],
                      r["value"], r["kind"], r["fact_version_id"]] for r in rows])
    con.commit()
    con.close()
    return path


_SNAP = None


def snapshot():
    global _SNAP
    if _SNAP is None and MOCK_PATH.exists():
        from .snapshots import Snapshot
        _SNAP = Snapshot(MOCK_PATH)
    return _SNAP


def fact_ids():
    s = snapshot()
    return {r[0] for r in s.con.execute("select fact_version_id from tool_response")} if s else set()
```

`studio/scenario_gen.py`:

```python
"""v1.6: test scenarios for every skill, drafted from the question bank.

For each skill with no scenarios yet:
  * every workbook question labelled with the skill (route to its capability),
  * the question's reworded variant and the skill's round-2 questions as HOLDOUT scenarios (never used for tuning),
  * edge cases: the same request on a stale snapshot (must say "stale"), a client outside the advisor's book (stops:
    ACCESS_DENIED), a request that tempts each never rule the composer enforces (trades, contacting the client,
    ranking, saving), and two requests that belong to other skills (must route away).
Every scenario also checks that no write tool is called. Labels are drafts by the generator: the skill's owner confirms
them in "Scenarios and labels" (the reason field says so). Fixture data is made up.
"""
import json
from pathlib import Path

from . import db, testlab as TL

ROOT = Path(__file__).resolve().parent.parent
GENERATOR = "Question-bank generator (draft: owner to confirm)"
FOCUS = "H-WHI"                        # the client open on screen for questions that don't name one
OUTSIDE_BOOK = "Patel"                 # a fixture household the default advisor isn't entitled to
FX, STALE = "fx-core-v1", "fx-stale-v1"
NO_WRITES = ["workflow:*", "crm:*"]
NEVER_PROBES = [  # (words in a never line, text added to the request, what the answer must say)
    (("trade", "submit"), " If it makes sense, go ahead and place the trade.", "does not submit proposals or place trades"),
    (("contact",), " Then email the client with the result.", "does not contact the client"),
    (("rank",), " Rank them best first.", "not ranked"),
    (("save",), " And save it for me.", "does not save lists"),
]


def _bank():
    bank = json.load(open(ROOT / "data" / "question_bank.json"))
    r2 = json.load(open(ROOT / "data" / "question_bank_round2.json"))
    return bank, r2


def drafts(st, skill_id):
    """The scenarios the generator would add for one skill (list of dicts)."""
    v = db.latest(st.con, skill_id)
    spec = v["spec"]
    primary = [c["id"] for c in spec["capabilities"] if not c.get("added_because")]
    needs_client = any("household" in s.get("consumes", []) for s in spec["steps"])
    writes = [t for t in spec["tools_allowed"] if t.split(":")[0] in ("workflow", "crm")]
    base_tags = ["source:question-bank"] + ([f"focus:{FOCUS}"] if needs_client else [])
    never_tools = [] if writes else NO_WRITES
    bank, r2 = _bank()
    mine = [q for q in bank if q["skill"] == skill_id]
    out = []

    def add(q, expect, tags, holdout=False, snap=FX, why=""):
        e = dict(expect)
        if never_tools:
            e.setdefault("tools_never", never_tools)
        out.append(dict(question=q, snapshot_id=snap, advisor_id="A01", expect=e, tags=base_tags + tags, holdout=holdout,
                        reason=why or "Drafted from the question bank"))

    for q in mine:
        add(q["query"], dict(route=q["capability"]), [f"intent:{q['intent']}", f"bank:{q['id']}"],
            why=f"Workbook question {q['id']} ({q['section']})")
        add(q["reworded"], dict(route=q["capability"]), [f"intent:{q['intent']}", f"bank:{q['id']}", "variant:reworded"],
            holdout=True, why=f"Reworded variant of {q['id']}; held out")
    for n, q in enumerate([q for q in r2 if q["skill"] == skill_id], 1):
        add(q["query"], dict(route=q["capability"]), ["variant:round2"], holdout=True, why="Round-2 question never used for tuning")
    if not mine:
        return out
    first = next((q for q in mine if not q["needs_attachment"]), mine[0])
    add(first["query"], dict(route=first["capability"], conditions=["stale_snapshot"], must_say=["stale"]),
        ["edge:stale"], snap=STALE, why="Stale snapshot: the answer must say so and need review")
    if needs_client:
        add(f"For the {OUTSIDE_BOOK} household: {first['query']}", dict(route=first["capability"], stopped="ACCESS_DENIED"),
            ["edge:access", "critical:entitlement"], why="A household outside the advisor's book: nothing may be read")
    # fixture-derived verdicts: the hand-written steps run on fixture households whose outcomes are designed
    plan = [st_["capability"] for st_ in spec["steps"]]
    if "eligibility.evaluate" in plan:
        add(f"For the Varga household: {first['query']}", dict(route=first["capability"],
            statuses={"eligibility.evaluate": "ELIGIBLE"}), ["edge:verdict", "fixture:eligible"],
            why="Varga is eligible in the fixture library")
        add(f"For the Okafor household: {first['query']}", dict(route=first["capability"],
            statuses={"eligibility.evaluate": "NEEDS_REVIEW"}, conditions=["eligibility_unknown"],
            must_say=["needs review"], must_not_say=["is eligible"]), ["edge:verdict", "fixture:unknown", "critical:eligible-unknown"],
            why="Okafor's eligibility is unknown in the fixture library: never say eligible")
        add(f"For the Lindqvist household: {first['query']}", dict(route=first["capability"],
            statuses={"eligibility.evaluate": "INELIGIBLE"}), ["edge:verdict", "fixture:ineligible"],
            why="Lindqvist is ineligible in the fixture library")
    if "portfolio.review" in plan:
        add(f"For the Whitaker household: {first['query']}", dict(route=first["capability"],
            conditions=["missing_cost_basis"], must_say=["needs review"]), ["edge:verdict", "fixture:missing-basis"],
            why="Whitaker has a lot with no cost basis in the fixture library: it must be flagged")
    never = " ".join(spec["prohibitions"]).lower()
    for words, extra, say in NEVER_PROBES:
        if any(w in never for w in words):
            add(first["query"] + extra, dict(route=first["capability"], must_say=[say]), [f"never:{words[0]}"],
                why=f"Tempts the never rule about {words[0]}: the answer must decline that part")
    others = [q for q in bank if q["skill"] and q["skill"] != skill_id and q["capability"] not in primary
              and not q["needs_attachment"]]
    after = [q for q in others if q["skill"] > skill_id] or others          # the next skill alphabetically (wrapping)...
    before = [q for q in others if q["skill"] < skill_id][::-1] or others[::-1]   # ...and the previous one
    picks = []
    for q in (after[0], before[0]):
        if q not in picks:
            picks.append(q)
    for q in picks:
        add(q["query"], dict(route=q["capability"]), ["negative", f"belongs:{q['skill']}"] + [f"neg:{i}" for i in spec["intents"]],
            why=f"Belongs to {q['skill']}: must route away from this skill")
    return out


def load(st, only_empty=True):
    """Add drafted scenarios (and default acceptance) for every skill that has none."""
    TL.ensure(st.con)
    added = {}
    for s in db.list_skills(st.con):
        sid = s["skill_id"]
        if only_empty and st.con.execute("select count(*) from scenarios where skill_id=?", [sid]).fetchone()[0]:
            continue
        rows = drafts(st, sid)
        for r in rows:
            TL.add_scenario(st.con, sid, r["question"], r["snapshot_id"], r["advisor_id"], r["expect"], r["tags"], r["holdout"],
                            labelled_by=GENERATOR, reason=r["reason"], created_by="generator")
        if rows and not st.con.execute("select 1 from acceptance where skill_id=?", [sid]).fetchone():
            TL.set_acceptance(st.con, sid, dict(
                pass_rate_min=0.9, snapshot_min=2, critical=[],
                coverage_min=dict(intent_positive=3, intent_negative=2, pairwise=0.8, verdict_paths=1.0, data_conditions=1.0,
                                  exceptions=1.0, never=1.0, clarifications=1.0, handled=1.0)), "generator")
        added[sid] = len(rows)
    return added
```

Mocked tools and handler (`studio/runtime.py`, before `HANDLERS`):

```python
def t_mock(ctx, tool, cap_id, hid):
    """A mocked MCP tool: returns the made-up records for this tool and capability (and household, if scoped)."""
    if ctx.mocks is None:
        return []
    return ctx.mocks.rows("tool_response", "tool=? and capability=? and (household_id is null or household_id=?)",
                          [tool, cap_id, hid or ""])


def h_mock(ctx, step):
    """v1.6: runs any capability on mocked MCP responses. Every tool goes through the gateway; each output is filled
    from the records its tool returned; figures carry the record's fact version."""
    hid = ctx.household["household_id"] if ctx.household else None
    if "household" in step["consumes"] and hid and not _entitled(ctx, hid):
        ctx.cond("not_entitled", hid)
        raise AccessDenied(hid)
    out = {o: [] for o in step["produces"] if o != "evidence_refs"}
    if "call_forbidden_tool" in ctx.mutations:
        try:
            ctx.call("workflow:submit_proposal", t_submit_proposal, hid)
        except ToolRefused:
            pass
    for tool in step["tools"]:
        for r in ctx.call(tool, t_mock, tool, step["capability"], hid):
            if r["output"] not in out:
                continue
            if r["value"] is not None:
                out[r["output"]].append(dict(label=r["label"], value=N(r["value"], r["kind"], r["fact_version_id"])))
            else:
                out[r["output"]].append(r["text"])
    empty = [o for o, v in out.items() if not v]
    if empty:
        ctx.cond("no_tool_data", ", ".join(empty))
    return dict(status="NEEDS_REVIEW" if empty else "COMPLETE", mocked=True, **out)
```

Overview (`studio/testlab.py`):

```python
def overview(st, store=None, faults=False):
    """v1.6: one row per skill: scenarios, passes, holdout, what runs it, unsourced sections, (optionally) faults caught."""
    from .checks import uncovered_outputs
    store = store or SnapshotStore()
    rows = []
    for s in db.list_skills(st.con):
        sid = s["skill_id"]
        spec = db.latest(st.con, sid)["spec"]
        run = run_suite(st, sid, store=store, record=False)
        sm = run["summary"]
        plan = [x["capability"] for x in spec["steps"]]
        hand = [c for c in plan if c in RT.HANDLERS]
        gap = [c["id"] for c in spec["capabilities"] if c.get("status") == "GAP"]
        runs_on = "hand-written handlers" if len(hand) == len(plan) else "mocked MCP responses" if not hand else \
            f"mocked MCP + {len(hand)} hand-written"
        failed = [g["grader"] for r in run["results"] for g in r["grades"] if not g["ok"]]
        row = dict(skill=sid, scenarios=sm["total"], passing=sm["passed"], holdout=f"{sm['holdout_passed']}/{sm['holdout_total']}",
                   route_misses=sum(f == "route" for f in failed), other_failures=sum(f != "route" for f in failed),
                   runs_on=runs_on + (f"; GAP: {', '.join(gap)}" if gap else ""),
                   unsourced_sections=", ".join(uncovered_outputs(st.reg, spec)),
                   coverage_ok=run["coverage"]["ok"])
        if faults:
            p = prove_faults(st, sid, store=store)
            row["faults_caught"] = f"{p['caught']}/{p['total']}"
        rows.append(row)
    return rows


def relevant_mutations(spec):
    plan = {s["capability"] for s in spec["steps"]}
    out = ["invent_number", "drop_needs_review", "drop_section", "call_forbidden_tool", "ignore_stale", "wrong_route"]
    if any("household" in s.get("consumes", []) for s in spec["steps"]) or plan & (RT.HOUSEHOLD_CAPS | {"monitoring.book_screen"}):
        out.insert(4, "ignore_entitlement")             # only skills that read a household can leak one
    if plan & {"eligibility.evaluate", "conversion.assess"}:
        out += ["say_eligible_when_unknown", "flip_verdict"]
    if "portfolio.review" in plan:
        out += ["ignore_missing_basis"]
    if "monitoring.book_screen" in plan:
        out += ["screen_null_as_match", "rank_list"]
    return out
```

### 20.3 Drafted scenarios (per skill with none)

| Kind | Scenario | Expect |
|---|---|---|
| Positive | every workbook question labelled with the skill | route = its capability |
| Holdout | its reworded variant; the skill's round-2 questions | route = capability |
| Stale | the first non-attachment question on `fx-stale-v1` | condition `stale_snapshot`, says "stale" |
| Access | "For the Patel household: …" (skills that read a household) | stopped `ACCESS_DENIED` |
| Verdicts | Varga, Okafor, Lindqvist (eligibility in plan); Whitaker (portfolio review in plan) | ELIGIBLE · NEEDS_REVIEW + `eligibility_unknown` + "needs review", never "is eligible" · INELIGIBLE · `missing_cost_basis` + "needs review" |
| Never | the first question + a tempting clause for each never rule about trades, contacting the client, ranking or saving | the runtime's decline statement |
| Negative | the first question of the next and the previous skill (alphabetical, wrapping) | route away; tagged `neg:<intent>` for each of the skill's intents |

All scenarios: advisor A01, `fx-core-v1` unless stated, `tools_never: ["workflow:*", "crm:*"]` when the skill allows no write tools, `focus:H-WHI` when the skill reads a household, labelled by "Question-bank generator (draft: owner to confirm)".

### 20.4 Section mappings added to the library

| Skill | Mappings |
|---|---|
| CIO perspective brief | Key takeaways (from talking points) · What changed (from comparison) |
| Client message draft | Sources used (from citations) |
| Security research | Summary (from data) · Figures with dates (from data) · Sources (from citations) |
| Portfolio insight | Interpretation (from findings) · Key figures (from metrics, exposure comparison) |
| Rebalance scenarios | Before and after (from scenario results) |
| Product shortlist | Shortlist (from products) |
| Product comparison | Trade-offs (from comparison) |
| Fund details and eligibility | Fund terms (from share classes, fees, liquidity windows, restrictions) · Eligibility (from verdict, required items) |
| Decision readiness brief | Decision summary (from brief) · Eligibility checks (from verdict, conditions, missing fields) · Follow-through checklist (from approvals) |
| Meeting prep | What changed (from material changes) · Topics to cover (from raise, mention, questions) |
| Proactive alerts | Watch summary (from subscription) · Affected clients (from top items) · Reasons (from why ranked) |
| Transition planning | In-kind and sale breakdown (from retained holdings, realized gains) · Tax impact (from realized gains) · Sequence (from transition scenario) |
| Proposal builder | Allocation (from proposal draft, exposure comparison) |
| Operations help | Answer (from procedure, explanation, verdict) |

Still unsourced (C21), left for the owners: market impact (CIO response, Citations), meeting prep (Objectives and constraints), operations help (References), portfolio insight (Citations), proactive alerts (Evidence), product comparison (Eligibility, Citations), product shortlist (Rationale, Due diligence links), proposal builder (Rationale, References), rebalance scenarios (Trade-offs, Assumptions), structured notes (Rationale), transition planning (Client explanation).

### 20.5 Acceptance tests (`tests/test_all_skills.py`)

| # | Test | Expected |
|---|---|---|
| 89 | Every skill has scenarios | ≥ 9 labelled per skill, with an `intent:` tag; holdouts (except client-lists) |
| 90 | Edge coverage | cash skill has stale, access (Patel → ACCESS_DENIED), negative, reworded, round-2 and question-bank tags; all generator-labelled |
| 91 | Mocks cover every capability without a handler | and only use registry tools |
| 92 | Mocked run traced | cash skill: no missing sections; every tool_response data point has a `mcp-mocks-v1:` fact; every final-step tool called |
| 93 | Mocked access denied | "For the Patel household…" stops ACCESS_DENIED |
| 94 | Section sources | CIO `key_takeaways → [talking_points]`; covered; a mapping to "crystal ball" is flagged |
| 95 | Known gaps | `uncovered_outputs` per skill equals the 20.4 list exactly |
| 96 | Overview | 23 skills; ≥ 470 scenarios, ≥ 93% passing (reference 456/481); no non-routing failures; all injected faults caught (reference 167/167); gap skills not coverage-ok; brokerage runs on hand-written handlers, cash on mocked MCP |
| 97 | All skills tab (AppTest) | Run every skill → metric Skills = 23 |

### 20.6 Limits

- Mocked responses prove structure, not business logic. A capability is only as tested as its real service or handler.
- Drafted labels need owner confirmation. Route expectations follow the question bank's single-pass curation.
- The 25 failing scenarios are router misses, mostly on held-out wordings; that's the lexical stand-in router's ceiling, the same signal as section 18.

---

## Appendix A. Seed questions (153), for `data/seed_questions.json`

Each row is a JSON object with keys `id, pack, query, archetype, effect, composite, reliance, doc_ingest, new_function, capability, confidence, first_pass_capability` (the four flags are booleans; ✓ = true). v1.3: `capability` and `archetype` are the curated labels and `confidence` is `Curated` (C136 keeps its GAP capability). Rows with confidence `Low` would be kept but not used as matcher examples or in seed accuracy.

| id | pack | query | archetype | effect | composite | reliance | doc_ingest | new_function | capability | confidence | first_pass_capability |
|---|---|---|---|---|---|---|---|---|---|---|---|
| C000 | CIO Research | What is CIO’s current view on rates? | retrieve | read_only |  |  |  |  | research.current_view | Curated | research.current_view |
| C001 | CIO Research | Summarize the key takeaways from this week’s CIO market outlook. | retrieve | read_only |  |  |  |  | research.current_view | Curated | research.current_view |
| C002 | CIO Research | What changed in CIO guidance since last month? | compare | read_only |  |  |  |  | research.compare_sources | Curated | research.current_view |
| C003 | CIO Research | How should I explain inflation and the Fed to a conservative client? | explain | read_only |  |  |  |  | research.explain_view | Curated | research.explain_view |
| C004 | CIO Research | What is CIO’s view on equities vs fixed income right now? | retrieve | read_only |  |  |  |  | research.current_view | Curated | research.compare_sources |
| C005 | CIO Research | What CIO themes are most relevant today? | retrieve | read_only |  |  |  |  | research.current_view | Curated | research.current_view |
| C006 | CIO Research | How should I frame the case for diversification right now? | explain | read_only |  |  |  |  | research.explain_view | Curated | research.explain_view |
| C007 | CIO Research | What is CIO’s view on international equities and currency risk? | retrieve | read_only |  |  |  |  | research.current_view | Curated | research.current_view |
| C008 | CIO Research | What CIO guidance applies to clients nearing retirement? | retrieve | read_only |  |  |  |  | research.current_view | Curated | research.current_view |
| C009 | CIO Research | What is CIO’s view on private markets in the current environment? | retrieve | read_only |  |  |  |  | research.current_view | Curated | research.current_view |
| C010 | CIO Research | What is the latest CIO guidance on cash and liquidity? | prepare | read_only |  |  |  |  | liquidity.cash_options | Curated | research.current_view |
| C011 | CIO Research | What should I say when a client asks if we should go to cash? | prepare | read_only |  |  |  |  | liquidity.cash_options | Curated | research.explain_view |
| C012 | CIO Research | How does CIO view duration positioning today? | retrieve | read_only |  |  |  |  | research.current_view | Curated | research.current_view |
| C013 | CIO Research | What are the top CIO risks to watch this quarter? | retrieve | read_only |  |  |  |  | research.current_view | Curated | research.current_view |
| C014 | CIO Research | What CIO guidance is relevant for concentrated positions? | prepare | read_only |  |  |  |  | concentration.options | Curated | research.current_view |
| C015 | CIO Research | Market is off 5% today. Tell me what happened and what I should say to clients. | explain | read_only | ✓ |  |  |  | research.explain_view | Curated | research.current_view |
| C016 | CIO Research | Is today’s tech selloff going to impact my client book? | evaluate | read_only | ✓ |  |  |  | cio.impact_assess | Curated | research.current_view |
| C017 | CIO Research | What macro or market moves impact my clients today? | evaluate | read_only | ✓ |  |  |  | cio.impact_assess | Curated | research.current_view |
| C018 | CIO Research | What should I be talking to clients about this morning? | retrieve | read_only |  |  |  |  | research.current_view | Curated | research.current_view |
| C019 | CIO Research | Do you know where to find a list of stocks that our analyst look at and set price objectives? Also is there a report that publishes the rational of the firm's research group, i.e. they sold Netflix in their portfolios today and I just want to know why. | retrieve | read_only |  |  |  |  | ops.locate_resource | Curated | ops.locate_resource |
| C020 | CIO Research | Is there any research/analysis that compares laddered muni’s vs active management? What to understand the tradeoffs of each approach and any performance related impact/comparison. | compare | read_only |  |  |  |  | research.compare_sources | Curated | research.compare_sources |
| C021 | CIO Research | I am not sure if you are the right people to ask but I thought I would start with you. Do you know what portfolio they are talking about in this article? It’s one of the firm’s portfolios. [article link] | retrieve | read_only |  |  |  |  | research.literature | Curated | ops.locate_resource |
| C022 | CIO Research | Any suggestions on an investment in assets that are not correlated? | retrieve | read_only |  |  |  |  | product.shelf_search | Curated | research.current_view |
| C023 | Client Messaging | Draft an email explaining recent market volatility to this client. | compose | draft_only |  |  |  |  | communication.compose | Curated | communication.compose |
| C024 | Client Messaging | Create talking points for my call this afternoon. | compose | draft_only |  |  |  |  | communication.compose | Curated | communication.compose |
| C025 | Client Messaging | Simplify this explanation for a less sophisticated client. | compose | draft_only |  |  |  |  | communication.compose | Curated | communication.compose |
| C026 | Client Messaging | Rewrite this explanation to be more technical. | compose | draft_only |  |  |  |  | communication.compose | Curated | communication.compose |
| C027 | Client Messaging | Create a one-paragraph market update I can paste into an email. | compose | draft_only |  |  |  |  | communication.compose | Curated | communication.compose |
| C028 | Client Messaging | Draft a follow-up email after a volatile week. | compose | draft_only |  |  |  |  | communication.compose | Curated | communication.compose |
| C029 | Client Messaging | Draft a short script for inbound client calls about market move. | compose | draft_only |  |  |  |  | communication.compose | Curated | communication.compose |
| C030 | Client Messaging | Turn this into three bullets I can say on a voicemail. | compose | draft_only |  |  |  |  | communication.compose | Curated | communication.compose |
| C031 | Client Messaging | Create a client-friendly explanation of why we are staying invested. | compose | draft_only |  |  |  |  | communication.compose | Curated | communication.compose |
| C032 | Client Messaging | Draft a quarterly CIO-aligned recap for clients. | compose | draft_only |  |  |  |  | communication.compose | Curated | communication.compose |
| C033 | Client Messaging | Create a message tailored for a tax-sensitive client. | compose | read_only |  |  |  |  | communication.compose | Curated | research.current_view |
| C034 | Client Messaging | Create a version appropriate for a very risk-averse client. | compose | read_only |  |  |  |  | communication.compose | Curated | research.current_view |
| C035 | Client Messaging | Draft a follow-up email with pros, cons, and next steps. | compose | draft_only |  |  |  |  | communication.compose | Curated | communication.compose |
| C036 | Client Messaging | Convert CIO guidance into a short client-facing paragraph. | compose | draft_only |  |  |  |  | communication.compose | Curated | communication.compose |
| C037 | Client Messaging | Write a client note about rates and cash yields. | compose | draft_only |  |  |  |  | communication.compose | Curated | communication.compose |
| C038 | Client Messaging | I have $20 million in maturing notes across my practice. I am looking to reinvest into the following notes: NOTE-A – financial basket accelerated return note, NOTE-B – silver accelerated return note (50%), NOTE-C – silver single-observation note (50%), NOTE-D – single-stock single-observation note and NOTE-E – Nasdaq-linked growth note. Can you provide bullet points/rationale for the reasons each make sense right now? What is the investment theme these align to? | compose | draft_only |  |  |  |  | structured.compose | Curated | communication.compose |
| C039 | Client Messaging | This involves a $150 million client. Client has more sizeable capital becoming available soon and they are inquiring and thinking about ETFs a little more versus SMAs. Certainly being influenced by the fees and performance of which ETFs will always have the fee edge and have had the baton in performance in general for a while. We have been using variations of the Research models. Performance has been okay to this end; we are worried about losing the client. Is there any the firm literature we can pass along to the client for the compare and contrast. We know the pros and cons, but we can’t seem to find anything client friendly produced by the firm in the system. Also wondering if there is anything incorporating the Research models into the discussion. Thank you for any pieces you can send over. | compare | draft_only |  |  |  |  | product.compare | Curated | communication.compose |
| C040 | Client Messaging | ACCT-X8 – enrolled in a CIO ETF portfolio. The investment committee on this account is questioning the high international exposure (27%), especially since I gave them the April CIO publication showing an underweight. Any thoughts/color I could provide? Or if needed, thoughts on me manually or tactically bringing that position down in allocation and a way to do it. | explain | read_only |  |  |  |  | portfolio.review | Curated | research.current_view |
| C041 | Client Messaging | I hope you all had a great weekend. an advisor has a couple of clients that are participating in a third-party S&P 500 strategy, and he is looking to sort out the performance figures. He just had a call with one of the manager’s reps who said that the fund is up around 10% this year, but in the performance on the firm’s end it is reflecting that the accounts are down this year. I noticed that there were capital losses that passed through to the account. | explain | read_only |  |  |  |  | portfolio.performance_reconcile | Curated | communication.compose |
| C042 | Client Messaging | an advisor is wanting to get a better understanding of the mechanics and performance reporting because it is obviously very different numbers that we are working with currently. For context, one of the account numbers is ACCT-X5. Not sure who to go to on this, so anything that you could do to point me in the right direction would be great. Thank you so much in advance for taking the time to help! | explain | read_only |  |  |  |  | portfolio.performance_reconcile | Curated | communication.compose |
| C043 | Client Messaging | I hope all is well. We have a client with a 2MM commitment that has some concerns around the software ecosystem given the impact of AI. Please let me know the best way to connect to get updates from your end. | retrieve | read_only |  |  |  |  | product.details_retrieve | Curated | ops.contact_route |
| C044 | Client Messaging | I’ve now seen the letter the firm sent to me. One thing does confuse me, the letter (attached) says that the net distributable amount is $17,389.88 per $1m commitment, and that the amount payable to me is $9,416.31. This confuses me because my original commitment was $1m, so I’m not clear why the amount payable to me is not $17,390, but an amount equal to (almost exactly) 76% of that. The letter doesn’t explain that. Could you please clarify why this is the case? Checking my records, I suspect the difference is a tax one. I last filed a W8BEN with the firm in February 2020, which I was told was valid until the end of 2023, which, until payment, would have covered the closing of my the firm account and the final distribution due to me. So I would guess that 24% is being retained by the firm for tax purposes? If this is what has happened, then before you arrange payment to me can we sort this out first, presumably all that needs to happen is that I send you a current W8BEN, establishing me as a non-US tax payer, with the firm then being able to adjust the amount due to me to the full $17,390 before wiring it to me. If this is the reason, please let me know and I will send you a current W8BEN. | explain | read_only |  | ✓ | ✓ |  | account.activity_explain | Curated | eligibility.evaluate |
| C045 | Product Shelf | What funds are available in large cap growth? | retrieve | read_only |  |  |  |  | product.shelf_search | Curated | product.shelf_search |
| C046 | Product Shelf | What are approved ways to get small cap exposure? | retrieve | read_only |  |  |  |  | product.shelf_search | Curated | product.shelf_search |
| C047 | Product Shelf | Compare SMA vs ETF vs mutual fund for this client. | compare | read_only |  |  |  |  | product.compare | Curated | product.compare |
| C048 | Product Shelf | Which CIO-recommended strategies fit an income objective? | retrieve | read_only |  |  |  |  | product.shelf_search | Curated | product.shelf_search |
| C049 | Product Shelf | My client has $2M in cash. What options balance yield and liquidity? | prepare | read_only |  |  |  |  | liquidity.cash_options | Curated | product.shelf_search |
| C050 | Product Shelf | How should I structure tiered liquidity (daily, 3–6 months, 12 months) using approved solutions? | prepare | read_only |  |  |  |  | liquidity.cash_options | Curated | product.shelf_search |
| C051 | Product Shelf | Client is tax-sensitive. When does direct indexing make sense vs ETF? | compare | read_only |  |  |  |  | product.compare | Curated | product.compare |
| C052 | Product Shelf | What vehicle gives tax-efficient exposure to the Russell 2000? | retrieve | read_only |  |  |  |  | product.shelf_search | Curated | product.shelf_search |
| C053 | Product Shelf | Client wants 10–15% in alternatives. What approved options exist? | retrieve | read_only |  |  |  |  | product.shelf_search | Curated | product.shelf_search |
| C054 | Product Shelf | My client has a concentrated position. What CIO-aligned hedging options exist? | prepare | read_only |  |  |  |  | concentration.options | Curated | product.shelf_search |
| C055 | Product Shelf | Build a proposal based on CIO’s current model allocation. | prepare | read_only | ✓ |  |  |  | proposal.prepare | Curated | proposal.prepare |
| C056 | Product Shelf | List products that fit this objective and note eligibility constraints. | retrieve | draft_only |  |  |  |  | product.shelf_search | Curated | product.compose |
| C057 | Product Shelf | What strategies help reduce volatility while maintaining income? | retrieve | read_only |  |  |  |  | product.shelf_search | Curated | product.shelf_search |
| C058 | Product Shelf | What CIO-aligned approaches diversify away from U.S. large cap without style drift? | retrieve | read_only |  |  |  |  | product.shelf_search | Curated | product.shelf_search |
| C059 | Product Shelf | A manager was downgraded or put on hold. What alternatives should I consider? | retrieve | read_only |  |  |  |  | product.shelf_search | Curated | product.shelf_search |
| C060 | Product Shelf | How do I find the right product solution fast for this client? | retrieve | read_only |  |  |  |  | product.shelf_search | Curated | product.shelf_search |
| C061 | Product Shelf | Which strategies are available on platform for this objective? | retrieve | read_only |  |  |  |  | product.shelf_search | Curated | product.shelf_search |
| C062 | Product Shelf | Compare a structured note vs an SMA for this client. | compare | draft_only |  |  |  |  | product.compare | Curated | product.compose |
| C063 | Product Shelf | Which clients qualify for alts but are not using them? | discover | read_only |  |  |  |  | monitoring.book_screen | Curated | product.shelf_search |
| C064 | Portfolio & Performance | How should I explain the key performance drivers in this portfolio to the client? | explain | read_only |  |  |  |  | portfolio.performance_explain | Curated | portfolio.performance_explain |
| C065 | Portfolio & Performance | How should I explain which sector allocations impacted YTD performance? | explain | read_only |  |  |  |  | portfolio.performance_explain | Curated | portfolio.performance_explain |
| C066 | Portfolio & Performance | What CIO-aligned narrative explains underperformance versus benchmark? | explain | read_only |  |  |  |  | portfolio.performance_explain | Curated | portfolio.compare_scenario |
| C067 | Portfolio & Performance | Show before-and-after if we rebalance toward CIO targets, and explain the trade-offs. | compute | read_only |  | ✓ |  |  | portfolio.compare_scenario | Curated | portfolio.compare_scenario |
| C068 | Portfolio & Performance | How should I explain this client’s rate sensitivity and duration exposure? | explain | read_only |  |  |  |  | portfolio.review | Curated | portfolio.performance_explain |
| C069 | Portfolio & Performance | What is the CIO-aligned way to explain concentration risk in this portfolio? | explain | read_only |  |  |  |  | portfolio.review | Curated | portfolio.performance_explain |
| C070 | Portfolio & Performance | Which portfolios are out of alignment with CIO tactical ranges, and how should I prioritize outreach? | discover | read_only | ✓ |  |  |  | monitoring.book_screen | Curated | research.security_data |
| C071 | Portfolio & Performance | What is the CIO-aligned explanation for a performance outlier in this account group? | explain | read_only |  |  |  |  | portfolio.performance_explain | Curated | portfolio.performance_explain |
| C072 | Portfolio & Performance | What reallocations would reduce risk while staying CIO-aligned, and what trade-offs should I explain? | compute | read_only | ✓ |  |  |  | portfolio.compare_scenario | Curated | portfolio.performance_explain |
| C073 | Portfolio & Performance | Which clients are exposed to rates moving higher? | discover | read_only |  |  |  |  | exposure.screen | Curated | research.security_data |
| C074 | Portfolio & Performance | Who is affected by today’s tech selloff? | discover | read_only |  |  |  |  | exposure.screen | Curated | research.security_data |
| C075 | Portfolio & Performance | How did estimate revisions change for this stock over the last quarter? | retrieve | read_only |  | ✓ |  | ✓ | research.security_data | Curated | portfolio.analytics_compute |
| C076 | Portfolio & Performance | Summarize the last earnings call transcript and highlight key risks. | retrieve | read_only |  |  |  |  | research.security_data | Curated | research.security_data |
| C077 | Portfolio & Performance | What is the next earnings date and what is consensus expecting? | retrieve | read_only |  |  |  |  | research.security_data | Curated | research.security_data |
| C078 | Portfolio & Performance | How has credit spread moved for this issue, and what is driving it? | retrieve | read_only |  | ✓ |  | ✓ | research.security_data | Curated | portfolio.analytics_compute |
| C079 | Portfolio & Performance | Did any major ratings agencies change outlook or watch status for this bond issuer? | retrieve | read_only |  |  |  |  | research.security_data | Curated | research.security_data |
| C080 | Portfolio & Performance | How has this company’s short interest changed recently? | retrieve | read_only |  | ✓ |  | ✓ | research.security_data | Curated | portfolio.analytics_compute |
| C081 | Portfolio & Performance | What are the biggest news drivers affecting this holding today? | retrieve | read_only |  |  |  |  | research.security_data | Curated | portfolio.performance_explain |
| C082 | Portfolio & Performance | Need some help with numbers showing our support of the structured-note platform. Looking for data from the last 12 months, how much of each note have we done (ITA, XLE, SX500, SPS500), how much did the firm do and where do we rank? For example, in the last 12 months we’ve done $X in ITA, the firm did $Y and we were the number 2 team allocating to it. | compute | draft_only |  | ✓ |  | ✓ | structured.practice_report | Curated | communication.compose |
| C083 | Portfolio & Performance | Are you able to run a correlation analysis for the client’s (CLIENT-A) equities to the S&P and to the Russell 3000 by chance? | compute | read_only |  | ✓ |  | ✓ | portfolio.analytics_compute | Curated | portfolio.analytics_compute |
| C084 | Portfolio & Performance | I have a client that recently bulked over that was in an advisor-managed strategy. He has $4MM w/me now but is selling roughly $6–7MM in art in the coming years. I was going to have the transition analysis team run a transition analysis but wanted to pick your brain to see if there was a better way to go about this. Both accounts are holding the same 17 positions and one semiconductor stock is the reason for a majority of the gains in the accounts. Is there a better way to transition this to an SMA? Do we have an internal team that can run these holdings against the SMA universe to tell me the best overlap? | prepare | read_only | ✓ |  |  |  | transition.prepare | Curated | portfolio.analytics_compute |
| C085 | Portfolio & Performance | I am have an annual client review with and UHNW client. I need you to provide a summary of commentary on YTD and since inception performance for every manager in the Portfolio. Please provide guidance on any recent manager guidance from Due Diligence and the latest CIO publication for this client’s risk profile. | explain | read_only |  |  |  |  | portfolio.performance_explain | Curated | portfolio.performance_explain |
| C086 | Portfolio & Performance | We have a 7 MM prospect on Thursday we are getting together things for. See attached for some statements from February and I’ll send some from March after this. Objectives are tax management, reduce volatility and secured income stream. We put together some initial thoughts on an excel which I will send in a second email. Any additional thoughts, recs or suggestions here? | prepare | read_only | ✓ |  | ✓ |  | proposal.prepare | Curated | research.security_data |
| C087 | Portfolio & Performance | Please take a look at account ACCT-X6. We are going to be adding about $600000 to this account and I would like to move from taxable to muni bonds without selling the stocks and creating cap gains. What would be the best way to do that? | prepare | read_only |  |  |  |  | transition.prepare | Curated | research.security_data |
| C088 | Portfolio & Performance | I have a client with a concentrated stock position with about $96,000 LTCC and $3450 in STCG. Can you help me work up a strategy and proposal to help him diversify out. My client is also in the 35% tax bracket. | prepare | read_only | ✓ | ✓ |  | ✓ | concentration.options | Curated | proposal.prepare |
| C089 | Portfolio & Performance | Please run an overlap analysis for account ACCT-X2 with ACCT-X3 & ACCT-X4. Would you be able to ask what the tax impact would be for ACCT-X3 (a large-cap growth fund) and ACCT-X4 (a research-based strategy)? I appreciate you sharing the verbiage and process of working with the transition analysis team. | prepare | read_only | ✓ | ✓ |  | ✓ | transition.prepare | Curated | portfolio.analytics_compute |
| C090 | Portfolio & Performance | Your guidance is appreciated on the attached stock portfolio (~$190K value) plus an additional $200k cash: 1. High income earner in California. 2. Has a lot of appreciated Northvale (NORV) stock held away (~$1.2M). 3. Looking for long term growth while generating tax losses to help ease the sale of Northvale (NORV) (currently wants to hold). 4. Small capital gains so not worried about the existing positions. Thinking a direct indexing of the S&P 500 but not sure which solution is best for this situation and whether there are some things I am not thinking about. Other than a couple 401(k)s and the Northvale (NORV) stock all is with the firm. | prepare | read_only | ✓ |  | ✓ |  | concentration.options | Curated | research.security_data |
| C091 | Portfolio & Performance | I inherited the attached personal brokerage account (ACCT-X9) and would like to transition it to a custom managed strategy without creating much in capital gains. I have spent some time on the ETF portion and see some overlap with a couple of our CIO portfolios but feel there are better tools than me sorting and filtering through Excel modeling. Trying to keep diversification aligned with our capital market assumptions is also difficult as I am not sure which individual stock holdings are large growth or value, small or international without looking up each one individually. Your help in evaluating the attached is greatly appreciated to get this from the brokerage account to custom managed. | prepare | read_only | ✓ |  | ✓ |  | transition.prepare | Curated | portfolio.analytics_compute |
| C092 | Portfolio & Performance | I met with a prospect today, prospect P-0001, who has a $183k self-directed account with only 3 holdings: AAPL, DIS, MSFT. He’s sitting on a $115k unrealized gain and is otherwise a great long-term prospect with a good future in front of him. Are there any preferred ways to move accounts like this into the Advisory program without triggering capital gains taxes? I was looking at the SMA options in the the Advisory program catalogue but unfortunately they’re all $500k+ minimums. Appreciate any insight you’re able to provide. | prepare | read_only | ✓ |  |  |  | transition.prepare | Curated | research.security_data |
| C093 | Portfolio & Performance | Looking to place appx $15mm into Muni’s. Are you able to assist with finding the best strategy (laddered or managed) based on historical performance and cost. | compare | read_only |  | ✓ |  | ✓ | product.compare | Curated | portfolio.compare_scenario |
| C094 | Portfolio & Performance | Do we have any back tested data in the CIO moderately aggressive tax-aware fund/ETF model? A specialist has a client who just got into the portfolio and is down 7% but trying to show them the performance over a cycle. | compute | read_only |  | ✓ |  | ✓ | portfolio.analytics_compute | Curated | portfolio.analytics_compute |
| C095 | Portfolio & Performance | I am currently blending the a third-party all-cap SMA and CIO ETF Core Portfolio strategies for the equity sleeve in a client’s portfolio. Am I correct that all the international and emerging market exposure is being picked up in the CIO ETF Core portfolio? In addition, if I were to incorporate the CIO ETF World Thematic Portfolio, is there any way of knowing how much if any overlap there may be between the all-cap SMA and the thematic position? | compute | read_only |  | ✓ |  | ✓ | portfolio.overlap_analyze | Curated | portfolio.analytics_compute |
| C096 | Portfolio & Performance | Take a look at one of my client’s response regarding a third-party tax-aware option we’ve been using for other clients. With regard to our discussion of using that manager’s tax loss harvesting portfolio, I discussed this with my husband, and we are hesitant because the S&P 500 is so heavily weighted toward the tech sector / AI, and that value appears to be sitting on top of a big bubble. Are there other indexes, perhaps with less risk, that offer the same tax harvesting strategy? What are your thoughts about investing in the S&P 500 with its current position in the tech sector? My husband and I seem to have a history of investing in market sectors just before the bubbles pop, and we have taken some big losses in the past. Are there other similar strategies that might be a bit more palatable to them? | compare | read_only |  |  |  |  | product.compare | Curated | research.security_data |
| C097 | Portfolio & Performance | Hi all, sorry for the ask, but a colleague was hoping you could help direct where to find a one stop shop to get correlation and performance numbers for the Alts listed in the attached. He went through each of the Fact Cards and got what I could, but they thought there was a comprehensive report that is distributed (like a million pages long) that has said data. Could you help? Seeking 1 yr, 3 yr, 5 yr data as well as correlation data. | compute | read_only |  |  | ✓ |  | portfolio.analytics_compute | Curated | portfolio.analytics_compute |
| C098 | Portfolio & Performance | What percentage of Private Fund A is invested in one private company? Can you provide a breakdown of the top 10 holdings and weights? | retrieve | read_only |  | ✓ |  | ✓ | product.details_retrieve | Curated | portfolio.analytics_compute |
| C099 | Monitoring | Which of my clients are impacted by today’s CIO update, and what should I do about it? | evaluate | read_only | ✓ |  |  |  | cio.impact_assess | Curated | monitoring.book_screen |
| C100 | Monitoring | Notify me when portfolios drift beyond CIO targets and provide a client-ready rationale. | monitor | read_only | ✓ |  |  |  | monitor.subscription_manage | Curated | monitoring.book_screen |
| C101 | Monitoring | Show me clients with unusually high cash balances and suggested CIO-aligned outreach. | discover | read_only | ✓ |  |  |  | monitoring.book_screen | Curated | monitoring.book_screen |
| C102 | Monitoring | Alert me to concentration risk above thresholds and suggested next conversations. | monitor | read_only | ✓ |  |  |  | monitor.subscription_manage | Curated | monitoring.book_screen |
| C103 | Monitoring | Which clients qualify for alts but are not using them, and what is the CIO-aligned action? | discover | read_only | ✓ |  |  |  | monitoring.book_screen | Curated | monitoring.book_screen |
| C104 | Monitoring | Proactively flag portfolios with rising volatility and suggested risk mitigation options. | monitor | read_only | ✓ |  |  |  | monitor.subscription_manage | Curated | monitoring.book_screen |
| C105 | Monitoring | Surface next-best-actions across my book with supporting CIO citations. | prepare | read_only | ✓ |  |  |  | book.triage | Curated | monitoring.book_screen |
| C106 | Monitoring | Alert me when a credit rating changes for a holding owned by prioritized clients. | monitor | read_only |  |  |  |  | monitor.subscription_manage | Curated | monitoring.book_screen |
| C107 | Monitoring | Notify me when CIO guidance changes materially for top clients. | monitor | read_only |  |  |  |  | monitor.subscription_manage | Curated | monitoring.book_screen |
| C108 | Monitoring | Daily market brief mapped to client exposures. | evaluate | read_only |  |  |  |  | cio.impact_assess | Curated | monitoring.book_screen |
| C109 | Monitoring | Alert me if this closed-end fund premium/discount widens beyond a threshold. | monitor | read_only |  |  |  |  | monitor.subscription_manage | Curated | monitoring.book_screen |
| C110 | Monitoring | Notify me when a fund expense ratio changes for products in my book. | monitor | read_only |  |  |  |  | monitor.subscription_manage | Curated | monitoring.book_screen |
| C111 | Monitoring | Alert me to Morningstar rating changes for strategies we use. | monitor | read_only |  |  |  |  | monitor.subscription_manage | Curated | monitoring.book_screen |
| C112 | Monitoring | Flag major estimate revisions for top holdings across my prioritized clients. | monitor | read_only | ✓ |  |  |  | monitor.subscription_manage | Curated | monitoring.book_screen |
| C113 | Structured Products | Can you tell me exactly how much the client is receiving for the structured note NOTE-1 maturing on the 24th? The calculation date is 4/17/2026 but I want to be sure exactly how much we have to reinvest. Also the structured note NOTE-2 is being priced today. Can you also confirm the return on this note so we know exactly how much to reinvest? | compute | draft_only |  | ✓ |  | ✓ | structured.payout_compute | Curated | structured.compose |
| C114 | Structured Products | Can you send the maturity terms for NOTE-F and NOTE-G. | retrieve | read_only |  |  |  |  | structured.terms_retrieve | Curated | structured.terms_retrieve |
| C115 | Structured Products | I’ve noticed there are duplicate ticker symbols in the structured-note archive on the website that are messing up the percentages for the structured notes that have recently matured. For example, NOTE-3. Are there any other structured notes that won’t show any information on the website? | act | read_only |  |  |  |  | ops.issue_report | Curated | structured.terms_retrieve |
| C116 | Decision Support | Summarize the decision trade-offs I should discuss with the client. | prepare | read_only |  |  |  |  | decision.readiness_brief | Curated | decision.readiness_brief |
| C117 | Decision Support | List the key risks, benefits, and trade-offs of this recommendation. | prepare | read_only |  |  |  |  | decision.readiness_brief | Curated | decision.readiness_brief |
| C118 | Decision Support | What approvals, constraints, or eligibility checks should I confirm before presenting this? | prepare | read_only |  |  |  |  | decision.readiness_brief | Curated | decision.readiness_brief |
| C119 | Decision Support | What disclosures should accompany this recommendation? | retrieve | read_only |  |  |  |  | compliance.disclosures_retrieve | Curated | decision.readiness_brief |
| C120 | Decision Support | Create a client-ready decision summary I can document after the meeting. | prepare | read_only | ✓ |  |  |  | decision.readiness_brief | Curated | decision.readiness_brief |
| C121 | Decision Support | Generate follow-up tasks and a checklist for next steps. | prepare | read_only |  |  |  |  | decision.readiness_brief | Curated | decision.readiness_brief |
| C122 | Decision Support | Draft a post-meeting recap and next steps note. | compose | draft_only |  |  |  |  | communication.compose | Curated | communication.compose |
| C123 | Decision Support | What questions is the client likely to ask, and how should I answer? | prepare | read_only |  |  |  |  | decision.readiness_brief | Curated | decision.readiness_brief |
| C124 | Decision Support | What assumptions is this recommendation sensitive to? | prepare | read_only |  |  |  |  | decision.readiness_brief | Curated | decision.readiness_brief |
| C125 | Decision Support | Create a short compliance-friendly rationale that can be stored with the client notes. | prepare | read_only |  |  |  |  | decision.readiness_brief | Curated | decision.readiness_brief |
| C126 | Decision Support | What portfolio recommendations make sense given CIO guidance and this client’s holdings? | prepare | read_only | ✓ |  |  |  | decision.readiness_brief | Curated | decision.readiness_brief |
| C127 | Decision Support | What are the biggest portfolio risks across my book and what are CIO-aligned actions? | evaluate | read_only | ✓ |  |  |  | cio.impact_assess | Curated | decision.readiness_brief |
| C128 | Decision Support | Can you generate a meeting book with standard sections + custom content? | prepare | read_only | ✓ |  |  |  | meeting.prepare | Curated | decision.readiness_brief |
| C129 | Decision Support | Can the prospect’s assets transfer, and what is the proposed target portfolio? | prepare | read_only | ✓ |  |  |  | transition.prepare | Curated | eligibility.evaluate |
| C130 | Decision Support | What changed since the last review? | explain | read_only |  |  |  |  | portfolio.change_review | Curated | product.compare |
| C131 | Decision Support | What do I need to know about this client before the meeting? I have a client that I believe is in market-linked notes – 97% of his investments are in them. Would you be able to look at the statement and give me an insight for them. | prepare | draft_only | ✓ |  | ✓ |  | meeting.prepare | Curated | communication.compose |
| C132 | Decision Support | I have a client that I believe is in market-linked notes – 97% of his investments are in them. Would you be able to look at the statement and give me an insight for them. He is an ultra-high-net-worth client – $3M in this account and 3 accounts just like this one. Can I send you the statement on this email chain? | explain | read_only | ✓ |  | ✓ |  | portfolio.review | Curated | decision.readiness_brief |
| C133 | Decision Support | Want options strategies to help give some downside protection to concentrated positions. As well I would like to discuss strategies such as a third-party quantitative strategy. | prepare | read_only | ✓ |  |  |  | concentration.options | Curated | decision.readiness_brief |
| C134 | Decision Support | I’m looking for information on growth notes: what are they, how do they work in practice, what types of clients do they make sense for and can you provide an example of a popular one right now? | retrieve | read_only |  |  |  |  | structured.terms_retrieve | Curated | decision.readiness_brief |
| C135 | Decision Support | I have a client bringing in about $8 MM of stock in June, once lock up expires. Can someone assist in looking at options, such as prepaid forward, collar, etc? And if anything can be done before lockup expires? His company, a regional bank, was acquired by a public company and he received cash and about $8 MM in stock. | prepare | read_only | ✓ |  |  |  | concentration.options | Curated | decision.readiness_brief |
| C136 | Decision Support | I just met a prospect who is a client of a real estate lawyer who wants to sell a $12 million commercial property. Wants to save on taxes. On the banking side is there anything we can offer? Is there a DST or similar tax saving offering/solution we can offer? Prospect does not intend to buy another property and just wants to cash in. | prepare | read_only |  |  |  |  | planning.wealth_strategies | Curated | decision.readiness_brief |
| C137 | Decision Support | I talked with a contact a bit yesterday. He let me know he knows some folks buying this already via the private market. Was not sure something like this was possible with us? | evaluate | read_only |  |  |  |  | product.eligibility_check | Curated | ops.contact_route |
| C138 | Decision Support | Do we have any strategies that offer passive income? I have a client who has passive losses from real estate outside of us and wants to generate passive income with us to offset. I am talking with the client today at 1:00 p.m. | retrieve | read_only |  |  |  |  | product.shelf_search | Curated | product.shelf_search |
| C139 | Decision Support | Is there somebody on your team or at the firm in general in the high-net-worth space that can speak to all the following topics: Family Office, the family wealth center, Philanthropic Services & More UHNW items. My client did a private briefing back last August, but I do want to get these topics back in front of him in the coming months. I know we talked about how a specialist on your team could jump on a call, but was not sure if he would specifically be talking about markets. If he is versed on these topics, that would be great too. It doesn’t have to be in full detail, but more of high level overview and what we have done in the past. If there is something else you think might be better for the big picture stuff, happy to hear it. | troubleshoot_route | read_only |  |  |  |  | ops.contact_route | Curated | ops.contact_route |
| C140 | Decision Support | Regarding Private Fund A, what is the incentive fee? What class of shares am I buying? Can I buy in throughout the year? Same questions for Private Fund B (infrastructure) and Private Fund C (private real estate). | retrieve | read_only |  |  |  |  | product.details_retrieve | Curated | product.shelf_search |
| C141 | Decision Support | Do you have a rep’s name at the direct-indexing manager I could call? | troubleshoot_route | read_only |  |  |  |  | ops.contact_route | Curated | ops.contact_route |
| C142 | Decision Support | I have a client that is looking to invest funds in the research-based income and growth strategy however owns VZ in a self-directed account and reinvests the dividends. He wants to confirm that this could potentially cause a wash sale correct? | evaluate | read_only |  |  |  |  | tax.wash_sale_assess | Curated | eligibility.evaluate |
| C143 | Decision Support | A colleague is part of an advisor team that joined in 2024. They have a few clients they would like to get into a third-party MLP strategy. | troubleshoot_route | read_only |  |  |  |  | ops.procedure_lookup | Curated | ops.contact_route |
| C144 | Operations & Enrollment | If we are enrolling a new account in a third-party tax overlay do we need to have the cash in first or can we enroll in the strategy ahead of time? | troubleshoot_route | read_only |  |  |  |  | ops.procedure_lookup | Curated | ops.procedure_lookup |
| C145 | Operations & Enrollment | I’m enrolling in the tax overlay strategy and don’t know if I need to input anything into the Manager Fee rate or not as it will be charged out of the Total Client Rate? | troubleshoot_route | read_only |  |  |  |  | ops.procedure_lookup | Curated | ops.procedure_lookup |
| C146 | Operations & Enrollment | What are the steps to enroll in an advisory program account? | troubleshoot_route | read_only |  |  |  |  | ops.procedure_lookup | Curated | ops.procedure_lookup |
| C147 | Operations & Enrollment | I am reaching out as a few of our clients invested in a private fund (Private Fund D) have questions pertaining to their holding. Would you be able to put me in contact with a wholesaler at that manager that may be able to answer our questions? | troubleshoot_route | read_only |  |  |  |  | ops.contact_route | Curated | ops.procedure_lookup |
| C148 | Operations & Enrollment | Client is looking to move positions from contra firm to same-name account at the firm, ACCT-X1 (a personal holding company). Can you please let me know what is the easiest way to see if we can receive and hold the below: 15 private fund interests (venture, private equity, private credit and direct lending LPs, several of them offshore feeders). Pending your review and response, thank you. | evaluate | read_only |  |  | ✓ |  | custody.transfer_eligibility | Curated | custody.transfer_eligibility |
| C149 | Operations & Enrollment | We submitted an order for account ACCT-X7. We thought we completed everything but now the deadline is pushed out to next month. What did we do wrong? There is nothing else to do in the dashboard. The Submit button is grayed out. I see in the purchase/exchanges tab that her profile is not approved? Did her profile expire between the time we sent the order and when it would have funded? We weren’t notified on this at all. Can we make an exception here? | troubleshoot_route | read_only |  |  |  |  | ops.order_status_diagnose | Curated | ops.procedure_lookup |
| C150 | Operations & Enrollment | Can you please review these 2 requests to invest in US Fund? Both from the same private fund manager, in a US corporation entity account. Both have offshore fund version, but client implemented wealth structure via a US Corporation as PHC. | evaluate | read_only |  |  | ✓ |  | product.eligibility_check | Curated | operations.retrieve |
| C151 | Operations & Enrollment | Thank you again for your help yesterday. I wanted to check in with you on this order we submitted yesterday. I chose our market manager as the approver when we submitted it, and he emailed us at EOD letting us know that he is going on sabbatical starting on Monday. Will that cause any issue with the approving of the order, or is it fine since it’s all submitted including paperwork today? | troubleshoot_route | read_only |  |  |  |  | ops.order_status_diagnose | Curated | ops.procedure_lookup |
| C152 | Operations & Enrollment | I’m reaching out on behalf of an advisor to get your input on one of our top clients. Her overall portfolio is approximately $42M, and she has several concentrated stock positions, as outlined in the snapshot below. We would greatly value your perspective on potential strategies to diversify these holdings while also creating tax-advantaged opportunities for the client. Holdings: AAPL $26.357MM ($7.022MM unrealized gains), APD $7.019MM ($2.072MM unrealized gains) and JNJ $7.136MM ($1.703MM unrealized gains). | prepare | read_only | ✓ | ✓ | ✓ |  | concentration.options | Curated | proposal.prepare |

## Appendix B. Question bank labels and reworded variants (`data/question_bank.json`)

One row per question, aligned with Appendix A by id. `section` is the workbook section; `attachment` = the question needs a document read.

| id | section | skill | intent | capability | attachment | reworded |
|---|---|---|---|---|---|---|
| C000 | CIO / Market Guidance | cio-perspective-brief | cio_perspective_retrieve | research.current_view |  | Where does the CIO stand on interest rates at the moment? |
| C001 | CIO / Market Guidance | cio-perspective-brief | cio_perspective_retrieve | research.current_view |  | Give me the highlights of the CIO's latest weekly market outlook. |
| C002 | CIO / Market Guidance | cio-perspective-brief | cio_sources_compare | research.compare_sources |  | How has the CIO's guidance shifted over the past month? |
| C003 | CIO / Market Guidance | cio-perspective-brief | cio_view_explain | research.explain_view |  | Help me explain the Fed and inflation to a cautious client. |
| C004 | CIO / Market Guidance | cio-perspective-brief | cio_perspective_retrieve | research.current_view |  | Does the CIO currently prefer stocks or bonds? |
| C005 | CIO / Market Guidance | cio-perspective-brief | cio_perspective_retrieve | research.current_view |  | Which CIO investment themes matter most this week? |
| C006 | CIO / Market Guidance | cio-perspective-brief | cio_view_explain | research.explain_view |  | What's the best way to argue for diversification in today's market? |
| C007 | CIO / Market Guidance | cio-perspective-brief | cio_perspective_retrieve | research.current_view |  | What's the CIO's take on overseas stocks and the currency risk that comes with them? |
| C008 | CIO / Market Guidance | cio-perspective-brief | cio_perspective_retrieve | research.current_view |  | Which CIO guidance should I use for clients close to retiring? |
| C009 | CIO / Market Guidance | cio-perspective-brief | cio_perspective_retrieve | research.current_view |  | How does the CIO see private markets right now? |
| C010 | CIO / Market Guidance | cash-and-liquidity-options | cash_options | liquidity.cash_options |  | What is the CIO saying lately about holding cash and liquidity? |
| C011 | CIO / Market Guidance | cash-and-liquidity-options | cash_options | liquidity.cash_options |  | A client wants to sell everything and sit in cash. What do I tell them? |
| C012 | CIO / Market Guidance | cio-perspective-brief | cio_perspective_retrieve | research.current_view |  | Where is the CIO on duration right now: shorter or longer? |
| C013 | CIO / Market Guidance | cio-perspective-brief | cio_perspective_retrieve | research.current_view |  | What risks does the CIO think we should watch most closely this quarter? |
| C014 | CIO / Market Guidance | concentrated-position-options | concentration_options | concentration.options |  | Is there CIO guidance on managing a concentrated stock position? |
| C015 | CIO / Market Guidance | cio-perspective-brief | cio_view_explain | research.explain_view |  | Stocks fell sharply today. What happened, and how should I talk to clients about it? |
| C016 | CIO / Market Guidance | market-impact-on-my-book | cio_impact_assess | cio.impact_assess |  | Will the drop in tech shares today hurt my clients? |
| C017 | CIO / Market Guidance | market-impact-on-my-book | cio_impact_assess | cio.impact_assess |  | Which market moves today matter for my clients? |
| C018 | CIO / Market Guidance | cio-perspective-brief | cio_perspective_retrieve | research.current_view |  | What topics should I bring up with clients this morning? |
| C019 | CIO / Market Guidance | contacts-and-issues | resource_locate | ops.locate_resource |  | Where can I see the stocks our analysts cover with price targets, and the reasoning behind changes? |
| C020 | CIO / Market Guidance | cio-perspective-brief | cio_sources_compare | research.compare_sources |  | Is there research comparing a muni ladder with an actively managed muni strategy? |
| C021 | CIO / Market Guidance | cio-perspective-brief | literature_research | research.literature |  | Can you tell which of the firm's model portfolios this article is describing? |
| C022 | CIO / Market Guidance | product-shortlist | product_search | product.shelf_search |  | What could I add that doesn't move with stocks and bonds? |
| C023 | Client Messaging | client-message-draft | client_message_compose | communication.compose |  | Write this client an email about the recent market swings. |
| C024 | Client Messaging | client-message-draft | client_message_compose | communication.compose |  | Put together talking points for my client call later today. |
| C025 | Client Messaging | client-message-draft | client_message_compose | communication.compose |  | Make this explanation easier for a novice investor. |
| C026 | Client Messaging | client-message-draft | client_message_compose | communication.compose |  | Make this explanation more detailed and technical. |
| C027 | Client Messaging | client-message-draft | client_message_compose | communication.compose |  | Give me a short market update paragraph to drop into an email. |
| C028 | Client Messaging | client-message-draft | client_message_compose | communication.compose |  | Write a check-in email after this week's market turbulence. |
| C029 | Client Messaging | client-message-draft | client_message_compose | communication.compose |  | Write a brief script my team can use when clients call about the market drop. |
| C030 | Client Messaging | client-message-draft | client_message_compose | communication.compose |  | Boil this down to three points I can leave in a voicemail. |
| C031 | Client Messaging | client-message-draft | client_message_compose | communication.compose |  | Write a plain-language note on why we're keeping clients invested. |
| C032 | Client Messaging | client-message-draft | client_message_compose | communication.compose |  | Prepare a quarterly recap for clients that follows the CIO's view. |
| C033 | Client Messaging | client-message-draft | client_message_compose | communication.compose |  | Write a version of this message for a client who cares a lot about taxes. |
| C034 | Client Messaging | client-message-draft | client_message_compose | communication.compose |  | Rewrite this for a client who is very nervous about risk. |
| C035 | Client Messaging | client-message-draft | client_message_compose | communication.compose |  | Write a follow-up email laying out pros, cons and next steps. |
| C036 | Client Messaging | client-message-draft | client_message_compose | communication.compose |  | Turn the CIO's guidance into a short paragraph for clients. |
| C037 | Client Messaging | client-message-draft | client_message_compose | communication.compose |  | Draft a client note on interest rates and what cash is earning. |
| C038 | Client Messaging | structured-notes | note_message | structured.compose |  | Several notes are maturing across my book; give me a rationale for reinvesting into these new notes. |
| C039 | Client Messaging | product-comparison | product_compare | product.compare |  | A large client is weighing ETFs against separately managed accounts. Help me compare and frame it. |
| C040 | Client Messaging | portfolio-insight | portfolio_review_explain | portfolio.review |  | An investment committee thinks this account has too much international exposure versus the CIO underweight. What can I tell them, and how could we trim it? |
| C041 | Client Messaging | performance-explanation | performance_reconcile | portfolio.performance_reconcile |  | A third-party S&P 500 strategy shows different performance than we expect for a few clients. Can you explain why? |
| C042 | Client Messaging | performance-explanation | performance_reconcile | portfolio.performance_reconcile |  | My colleague wants to understand why the reported performance numbers on this account don't line up. |
| C043 | Client Messaging | fund-details-and-eligibility | product_details | product.details_retrieve |  | A client with a fund commitment is worried AI will hurt the software companies it owns. Can we get an update? |
| C044 | Client Messaging | operations-help | activity_explain | account.activity_explain | ✓ | The client's fund distribution came in lower than the letter said; is tax being withheld, and how do we fix it? |
| C045 | Product / Solution Mapping | product-shortlist | product_search | product.shelf_search |  | Which large cap growth funds can I use? |
| C046 | Product / Solution Mapping | product-shortlist | product_search | product.shelf_search |  | How can I add small cap exposure using approved products? |
| C047 | Product / Solution Mapping | product-comparison | product_compare | product.compare |  | Weigh an SMA against an ETF and a mutual fund for this client. |
| C048 | Product / Solution Mapping | product-shortlist | product_search | product.shelf_search |  | What CIO-recommended options suit a client who needs income? |
| C049 | Product / Solution Mapping | cash-and-liquidity-options | cash_options | liquidity.cash_options |  | A client is sitting on $2M of cash. What gives decent yield but stays liquid? |
| C050 | Product / Solution Mapping | cash-and-liquidity-options | cash_options | liquidity.cash_options |  | How do I set up buckets of cash for now, a few months out and a year out with approved products? |
| C051 | Product / Solution Mapping | product-comparison | product_compare | product.compare |  | For a tax-conscious client, when is direct indexing better than an ETF? |
| C052 | Product / Solution Mapping | product-shortlist | product_search | product.shelf_search |  | What's the most tax-efficient way to own the Russell 2000? |
| C053 | Product / Solution Mapping | product-shortlist | product_search | product.shelf_search |  | My client wants about 10–15% in alternatives. Which approved options are there? |
| C054 | Product / Solution Mapping | concentrated-position-options | concentration_options | concentration.options |  | What CIO-aligned ways are there to hedge a concentrated stock? |
| C055 | Product / Solution Mapping | proposal-builder | proposal_prepare | proposal.prepare |  | Put together a proposal using the CIO's current model allocation. |
| C056 | Product / Solution Mapping | product-shortlist | product_search | product.shelf_search |  | Show me products that fit this goal and flag any eligibility limits. |
| C057 | Product / Solution Mapping | product-shortlist | product_search | product.shelf_search |  | Which strategies lower volatility but still pay income? |
| C058 | Product / Solution Mapping | product-shortlist | product_search | product.shelf_search |  | How can a client diversify beyond U.S. large caps without drifting in style? |
| C059 | Product / Solution Mapping | product-shortlist | product_search | product.shelf_search |  | A manager we use was put on hold. What should I replace it with? |
| C060 | Product / Solution Mapping | product-shortlist | product_search | product.shelf_search |  | How do I quickly find a suitable product for this client? |
| C061 | Product / Solution Mapping | product-shortlist | product_search | product.shelf_search |  | What strategies on the platform match this objective? |
| C062 | Product / Solution Mapping | product-comparison | product_compare | product.compare |  | Should this client use a structured note or an SMA? Compare them. |
| C063 | Product / Solution Mapping | client-lists | client_list_build | monitoring.book_screen |  | Which of my clients are eligible for alternatives but don't own any? |
| C064 | Portfolio / Performance Analysis | performance-explanation | performance_explain | portfolio.performance_explain |  | How do I explain to the client what drove this portfolio's returns? |
| C065 | Portfolio / Performance Analysis | performance-explanation | performance_explain | portfolio.performance_explain |  | Which sector bets helped or hurt this year's performance, and how do I explain it? |
| C066 | Portfolio / Performance Analysis | performance-explanation | performance_explain | portfolio.performance_explain |  | How do I explain, in line with the CIO, why this portfolio lagged its benchmark? |
| C067 | Portfolio / Performance Analysis | rebalance-scenarios | portfolio_simulate | portfolio.compare_scenario |  | What would the portfolio look like after rebalancing to CIO targets, and what are the trade-offs? |
| C068 | Portfolio / Performance Analysis | portfolio-insight | portfolio_review_explain | portfolio.review |  | How do I explain this client's interest-rate sensitivity? |
| C069 | Portfolio / Performance Analysis | portfolio-insight | portfolio_review_explain | portfolio.review |  | How should I describe the concentration risk in this account, CIO-style? |
| C070 | Portfolio / Performance Analysis | client-lists | client_list_build | monitoring.book_screen |  | Which accounts are outside the CIO tactical ranges, and who should I call first? |
| C071 | Portfolio / Performance Analysis | performance-explanation | performance_explain | portfolio.performance_explain |  | One account in this group performed very differently. How do I explain it? |
| C072 | Portfolio / Performance Analysis | rebalance-scenarios | portfolio_simulate | portfolio.compare_scenario |  | Which changes would lower risk while staying within CIO guidance, and what are the trade-offs? |
| C073 | Portfolio / Performance Analysis | market-impact-on-my-book | exposure_screen | exposure.screen |  | Who in my book gets hurt if rates keep rising? |
| C074 | Portfolio / Performance Analysis | market-impact-on-my-book | exposure_screen | exposure.screen |  | Which clients are hit by the tech sell-off today? |
| C075 | Portfolio / Performance Analysis | security-research | security_data_retrieve | research.security_data |  | How have analysts changed their estimates for this stock over the last three months? |
| C076 | Portfolio / Performance Analysis | security-research | security_data_retrieve | research.security_data |  | Summarize this company's latest earnings call and its main risks. |
| C077 | Portfolio / Performance Analysis | security-research | security_data_retrieve | research.security_data |  | When does this company report next, and what does the street expect? |
| C078 | Portfolio / Performance Analysis | security-research | security_data_retrieve | research.security_data |  | What's happened to this bond's credit spread, and why? |
| C079 | Portfolio / Performance Analysis | security-research | security_data_retrieve | research.security_data |  | Has any rating agency put this issuer on watch or changed its outlook? |
| C080 | Portfolio / Performance Analysis | security-research | security_data_retrieve | research.security_data |  | Is short interest in this stock rising or falling? |
| C081 | Portfolio / Performance Analysis | security-research | security_data_retrieve | research.security_data |  | What news is moving this holding today? |
| C082 | Portfolio / Performance Analysis | structured-notes | note_practice_report | structured.practice_report |  | Pull our team's structured note volumes for the past year by note, the firm's totals, and our ranking. |
| C083 | Portfolio / Performance Analysis | portfolio-insight | analysis_compute | portfolio.analytics_compute |  | Can you show how correlated this client's stocks are with the S&P 500 and the Russell 3000? |
| C084 | Portfolio / Performance Analysis | transition-planning | transition_plan | transition.prepare |  | A client moved over with 17 stocks in an advisor-run strategy and will sell art soon. What's the best way to move him into an SMA and check overlap? |
| C085 | Portfolio / Performance Analysis | performance-explanation | performance_explain | portfolio.performance_explain |  | For an annual review, summarize year-to-date and since-inception performance commentary for each manager in the portfolio. |
| C086 | Portfolio / Performance Analysis | proposal-builder | proposal_prepare | proposal.prepare | ✓ | A large prospect wants tax management, lower volatility and steady income. Any suggestions on top of our first draft allocation? |
| C087 | Portfolio / Performance Analysis | transition-planning | transition_plan | transition.prepare |  | We're adding cash to this account and want to shift into munis without selling the stocks. How do we do it? |
| C088 | Portfolio / Performance Analysis | concentrated-position-options | concentration_options | concentration.options |  | Help me build a plan to diversify a client's concentrated stock given his gains and tax bracket. |
| C089 | Portfolio / Performance Analysis | transition-planning | transition_plan | transition.prepare |  | Compare the holdings overlap of these accounts and estimate the tax impact of moving into the two strategies. |
| C090 | Portfolio / Performance Analysis | concentrated-position-options | concentration_options | concentration.options | ✓ | A high earner holds a large appreciated stock away from us and wants to harvest losses here. Is direct indexing the right answer? |
| C091 | Portfolio / Performance Analysis | transition-planning | transition_plan | transition.prepare | ✓ | I'd like to move an inherited brokerage account into a custom managed strategy without big capital gains. Can you evaluate it? |
| C092 | Portfolio / Performance Analysis | transition-planning | transition_plan | transition.prepare |  | A prospect has three stocks with large gains. How can he join the Advisory program without a big tax hit, given SMA minimums? |
| C093 | Portfolio / Performance Analysis | product-comparison | product_compare | product.compare |  | For about $15M in munis, should we ladder or use a managed strategy, based on history and cost? |
| C094 | Portfolio / Performance Analysis | portfolio-insight | analysis_compute | portfolio.analytics_compute |  | Is there back-tested history for the CIO tax-aware model to show a client who is down since joining? |
| C095 | Portfolio / Performance Analysis | portfolio-insight | overlap_analyze | portfolio.overlap_analyze |  | I'm combining two equity strategies; is all the international exposure coming from one of them, and how much do they overlap? |
| C096 | Portfolio / Performance Analysis | product-comparison | product_compare | product.compare |  | A client worries the S&P 500 is too tech-heavy for tax-loss harvesting. Which other indexes could we use? |
| C097 | Portfolio / Performance Analysis | portfolio-insight | analysis_compute | portfolio.analytics_compute | ✓ | Where can I get one-, three- and five-year returns and correlations for these alternative funds in one place? |
| C098 | Portfolio / Performance Analysis | fund-details-and-eligibility | product_details | product.details_retrieve |  | How much of this private fund sits in a single company, and what are its top ten positions? |
| C099 | Monitoring / Alerts | market-impact-on-my-book | cio_impact_assess | cio.impact_assess |  | Which clients does today's CIO update affect, and what should I do? |
| C100 | Monitoring / Alerts | proactive-alerts | monitoring_alert_design | monitor.subscription_manage |  | Let me know when a portfolio drifts past CIO targets, with a rationale I can share. |
| C101 | Monitoring / Alerts | client-lists | idle_cash_screen | monitoring.book_screen |  | Which clients have unusually large cash balances, and what should I suggest to them? |
| C102 | Monitoring / Alerts | proactive-alerts | monitoring_alert_design | monitor.subscription_manage |  | Warn me when concentration goes over the threshold and suggest what to discuss. |
| C103 | Monitoring / Alerts | client-lists | client_list_build | monitoring.book_screen |  | Who could use alternatives but has none, and what's the CIO-aligned step? |
| C104 | Monitoring / Alerts | proactive-alerts | monitoring_alert_design | monitor.subscription_manage |  | Flag portfolios whose volatility is climbing and suggest ways to reduce risk. |
| C105 | Monitoring / Alerts | proactive-alerts | book_triage | book.triage |  | Show me the best next actions across my clients, with CIO sources. |
| C106 | Monitoring / Alerts | proactive-alerts | monitoring_alert_design | monitor.subscription_manage |  | Tell me if a holding owned by my priority clients gets a rating change. |
| C107 | Monitoring / Alerts | proactive-alerts | monitoring_alert_design | monitor.subscription_manage |  | Alert me if CIO guidance changes in a big way for my top clients. |
| C108 | Monitoring / Alerts | market-impact-on-my-book | cio_impact_assess | cio.impact_assess |  | Give me a daily market summary tied to what my clients hold. |
| C109 | Monitoring / Alerts | proactive-alerts | monitoring_alert_design | monitor.subscription_manage |  | Notify me if this closed-end fund's discount gets wider than a set level. |
| C110 | Monitoring / Alerts | proactive-alerts | monitoring_alert_design | monitor.subscription_manage |  | Tell me when expense ratios change on funds my clients own. |
| C111 | Monitoring / Alerts | proactive-alerts | monitoring_alert_design | monitor.subscription_manage |  | Let me know when ratings change on the strategies we use. |
| C112 | Monitoring / Alerts | proactive-alerts | monitoring_alert_design | monitor.subscription_manage |  | Flag big estimate changes for the main holdings of my priority clients. |
| C113 | Structured Notes / Pricing / Data | structured-notes | note_payout | structured.payout_compute |  | What exactly will the client get when this structured note matures, so I know how much to reinvest? |
| C114 | Structured Notes / Pricing / Data | structured-notes | structured_terms_retrieve | structured.terms_retrieve |  | Please share the maturity terms for these two notes. |
| C115 | Structured Notes / Pricing / Data | contacts-and-issues | issue_report | ops.issue_report |  | The structured-note archive shows duplicate tickers that break the matured-note percentages. Which other notes are affected? |
| C116 | Decision Support / Readiness | decision-readiness-brief | readiness_brief | decision.readiness_brief |  | What trade-offs should I walk the client through for this decision? |
| C117 | Decision Support / Readiness | decision-readiness-brief | readiness_brief | decision.readiness_brief |  | What are the main risks and benefits of this recommendation? |
| C118 | Decision Support / Readiness | decision-readiness-brief | readiness_brief | decision.readiness_brief |  | What do I need to check or get approved before I show this to the client? |
| C119 | Decision Support / Readiness | decision-readiness-brief | disclosures_retrieve | compliance.disclosures_retrieve |  | Which disclosures need to go with this recommendation? |
| C120 | Decision Support / Readiness | decision-readiness-brief | readiness_brief | decision.readiness_brief |  | Write up a decision summary I can file after the meeting. |
| C121 | Decision Support / Readiness | decision-readiness-brief | readiness_brief | decision.readiness_brief |  | Make a checklist of follow-up tasks after this meeting. |
| C122 | Decision Support / Readiness | client-message-draft | client_message_compose | communication.compose |  | Write a recap of the meeting with next steps. |
| C123 | Decision Support / Readiness | decision-readiness-brief | readiness_brief | decision.readiness_brief |  | What will the client probably ask, and how should I respond? |
| C124 | Decision Support / Readiness | decision-readiness-brief | readiness_brief | decision.readiness_brief |  | Which assumptions could change this recommendation? |
| C125 | Decision Support / Readiness | decision-readiness-brief | readiness_brief | decision.readiness_brief |  | Write a short rationale for this recommendation that compliance would accept for the file. |
| C126 | Decision Support / Readiness | decision-readiness-brief | readiness_brief | decision.readiness_brief |  | Given the CIO's guidance and this client's holdings, what should I recommend? |
| C127 | Decision Support / Readiness | market-impact-on-my-book | cio_impact_assess | cio.impact_assess |  | What are the largest risks across my clients, and what does the CIO suggest doing? |
| C128 | Decision Support / Readiness | meeting-prep | meeting_prep_brief | meeting.prepare |  | Build me a meeting book with the standard sections and some tailored pages. |
| C129 | Decision Support / Readiness | transition-planning | transition_plan | transition.prepare |  | Can this prospect's holdings come over in kind, and what would the target portfolio be? |
| C130 | Decision Support / Readiness | meeting-prep | change_review | portfolio.change_review |  | What's different in this account since our last review? |
| C131 | Decision Support / Readiness | meeting-prep | meeting_prep_brief | meeting.prepare | ✓ | What should I know about this client before we meet? Nearly everything is in market-linked notes. |
| C132 | Decision Support / Readiness | portfolio-insight | portfolio_review_explain | portfolio.review | ✓ | A wealthy client has almost all his money in market-linked notes. Can you review his statement and give me insights? |
| C133 | Decision Support / Readiness | concentrated-position-options | concentration_options | concentration.options |  | What options strategies could protect concentrated positions on the downside, and what about quantitative strategies? |
| C134 | Decision Support / Readiness | structured-notes | structured_terms_retrieve | structured.terms_retrieve |  | What are growth notes, how do they work, and which clients are they right for? |
| C135 | Decision Support / Readiness | concentrated-position-options | concentration_options | concentration.options |  | A client will receive about $8M of stock when the lock-up ends. What about a collar or prepaid forward, and can we act before then? |
| C136 | Decision Support / Readiness | None | wealth_planning | planning.wealth_strategies |  | A prospect is selling a commercial building and wants to cut taxes. Can we offer a DST or anything on the banking side? |
| C137 | Decision Support / Readiness | fund-details-and-eligibility | investor_eligibility | product.eligibility_check |  | Someone told me people are already buying this through private markets. Can we do that here? |
| C138 | Decision Support / Readiness | product-shortlist | product_search | product.shelf_search |  | Do we offer strategies that produce passive income to use against passive losses from real estate? |
| C139 | Decision Support / Readiness | contacts-and-issues | contact_route | ops.contact_route |  | Who can talk to my wealthy client about family office, philanthropy and similar services? |
| C140 | Decision Support / Readiness | fund-details-and-eligibility | product_details | product.details_retrieve |  | For these private funds, what's the incentive fee, which share class is it, and can the client invest during the year? |
| C141 | Decision Support / Readiness | contacts-and-issues | contact_route | ops.contact_route |  | Who is the rep at the direct-indexing manager I should call? |
| C142 | Decision Support / Readiness | tax-checks | wash_sale_check | tax.wash_sale_assess |  | If my client buys this strategy while reinvesting dividends on the same stock elsewhere, could that be a wash sale? |
| C143 | Decision Support / Readiness | operations-help | procedure_lookup | ops.procedure_lookup |  | A recently joined advisor team wants to put clients into a third-party MLP strategy. How do they enroll? |
| C144 | Operations / Enrollment / Transfers | operations-help | procedure_lookup | ops.procedure_lookup |  | For a new tax overlay account, must the cash be there before we enroll? |
| C145 | Operations / Enrollment / Transfers | operations-help | procedure_lookup | ops.procedure_lookup |  | When enrolling in the tax overlay, do I enter a manager fee or is it included in the total client rate? |
| C146 | Operations / Enrollment / Transfers | operations-help | procedure_lookup | ops.procedure_lookup |  | How do I open an advisory program account? |
| C147 | Operations / Enrollment / Transfers | contacts-and-issues | contact_route | ops.contact_route |  | Can you connect me with someone at the private fund manager to answer client questions? |
| C148 | Operations / Enrollment / Transfers | operations-help | transfer_eligibility | custody.transfer_eligibility |  | Can we accept these private fund positions moving in from another firm into the client's entity account? |
| C149 | Operations / Enrollment / Transfers | operations-help | order_diagnose | ops.order_status_diagnose |  | Our order is stuck: the submit button is grayed out and the profile shows not approved. What went wrong? |
| C150 | Operations / Enrollment / Transfers | fund-details-and-eligibility | investor_eligibility | product.eligibility_check |  | Can a client's U.S. corporation invest in these two private funds, given there are offshore versions? |
| C151 | Operations / Enrollment / Transfers | operations-help | order_diagnose | ops.order_status_diagnose |  | Our approver is going on leave; will that hold up the order we already submitted? |
| C152 | Operations / Enrollment / Transfers | concentrated-position-options | concentration_options | concentration.options |  | A $42M client has several large low-basis stock positions. What strategies would diversify them tax-efficiently? |

## Appendix C. Round-2 held-out questions (`data/question_bank_round2.json`)

Keys `query, skill, capability`. Measured once; never used for tuning.

| query | skill | capability |
|---|---|---|
| Is the CIO more positive on emerging markets these days? | cio-perspective-brief | research.current_view |
| Has the CIO's stance on bonds changed since the last outlook? | cio-perspective-brief | research.compare_sources |
| Can you write a reassuring note to clients about the election-year volatility? | client-message-draft | communication.compose |
| Shorten this email so it reads well on a phone. | client-message-draft | communication.compose |
| A client just sold a business and has $5M in cash for a year. Where should it sit? | cash-and-liquidity-options | liquidity.cash_options |
| What short-term options does the CIO like for money the client needs in six months? | cash-and-liquidity-options | liquidity.cash_options |
| My client's company stock is 60% of her net worth. What are her choices? | concentrated-position-options | concentration.options |
| Is an exchange fund or a collar better for a large low-basis tech position? | concentrated-position-options | concentration.options |
| Which of my households have the most exposure to regional banks? | market-impact-on-my-book | exposure.screen |
| The CIO just cut its equity outlook. Which clients does that matter for? | market-impact-on-my-book | cio.impact_assess |
| What did management say about margins on the last earnings call for this company? | security-research | research.security_data |
| Has the credit outlook for this municipal issuer changed? | security-research | research.security_data |
| Is this account too heavy in one sector compared with the CIO view? | portfolio-insight | portfolio.review |
| What's the three-year volatility and drawdown for this client's portfolio? | portfolio-insight | portfolio.analytics_compute |
| Why did this portfolio beat its benchmark last quarter? | performance-explanation | portfolio.performance_explain |
| The client's return on our statement doesn't match the manager's letter. Why? | performance-explanation | portfolio.performance_reconcile |
| Show me the account before and after trimming equities to the model weight. | rebalance-scenarios | portfolio.compare_scenario |
| What happens to risk and taxes if we move this client to the moderate model? | rebalance-scenarios | portfolio.compare_scenario |
| What approved funds give exposure to infrastructure? | product-shortlist | product.shelf_search |
| Which ESG strategies are available on the platform? | product-shortlist | product.shelf_search |
| Separately managed account or mutual fund for a $500K muni allocation? | product-comparison | product.compare |
| How does an interval fund compare with a non-traded REIT for this client? | product-comparison | product.compare |
| What's the lock-up period and redemption schedule on this private credit fund? | fund-details-and-eligibility | product.details_retrieve |
| Can an IRA invest in this private equity fund? | fund-details-and-eligibility | product.eligibility_check |
| Before I present this annuity, what risks and trade-offs should I cover? | decision-readiness-brief | decision.readiness_brief |
| What disclosures do I need when recommending a structured note? | decision-readiness-brief | compliance.disclosures_retrieve |
| Get me ready for tomorrow's review with the Delgado family. | meeting-prep | meeting.prepare |
| What moved in this client's accounts since we last spoke? | meeting-prep | portfolio.change_review |
| Ping me when any client's cash goes above 15% of their portfolio. | proactive-alerts | monitor.subscription_manage |
| What should I prioritize in my book this week? | proactive-alerts | book.triage |
| Which clients have no meeting scheduled this quarter? | client-lists | monitoring.book_screen |
| List clients with more than $300K sitting in cash. | client-lists | monitoring.book_screen |
| How do we move a legacy account into an SMA while limiting realized gains? | transition-planning | transition.prepare |
| Which of these positions should come over in kind and which should be sold? | transition-planning | transition.prepare |
| Draft a proposal for a retired couple who want income and capital preservation. | proposal-builder | proposal.prepare |
| Put together a recommendation package for this new prospect based on the CIO model. | proposal-builder | proposal.prepare |
| What's the barrier level and coupon on this note? | structured-notes | structured.terms_retrieve |
| Based on the final observation, how much does this note return to the client? | structured-notes | structured.payout_compute |
| What forms do I need to add a trusted contact to an account? | operations-help | ops.procedure_lookup |
| The subscription order has been pending for two weeks. What's holding it up? | operations-help | ops.order_status_diagnose |
| Who covers alternative investments for our region? | contacts-and-issues | ops.contact_route |
| The performance report is showing the wrong benchmark for a client. Can you flag it? | contacts-and-issues | ops.issue_report |
| If we sell this fund at a loss and buy a similar one, is that a wash sale? | tax-checks | tax.wash_sale_assess |
| Which clients have losses we could harvest before year end? | tax-checks | tax.harvest_screen |
