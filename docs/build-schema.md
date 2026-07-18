# Build Schema — Carrum Product-Led Driver Conversion (v0.1, to finalize)

**Purpose.** A *reusable* skeleton for the entire submission. Every deliverable (deck, mockups/prototype, journey map, questionnaire) is assembled by **populating typed records** defined here — so nothing is one-off, everything is consistent, and a single record feeds multiple artifacts (e.g., one `SCREEN` record feeds a mockup *and* a journey-map row *and* an events list).

**Operating assumptions (locked with user).**
- Solo project; **no new data will ever be added** — every record is populated ONLY from `docs/research/` + `docs/roadmap.md`.
- Judged at a harsher-than-real bar. Edge = assumption rigor + human-behaviour grounding, not surface polish.
- **Exhaustively decompose ALL layers and cover ALL bases BEFORE shipping any artifact.**
- Full submission is in scope (deck + mockups/prototype + journey map + discovery questionnaire).

---

## PART A — Submission Blueprint (what actually ships)

The final package, in narrative order. Each section is built from the record types in Part B.

| # | Artifact / Section | Built from records | Assignment req |
|---|---|---|---|
| 1 | **Cover + Thesis slide** — "trust-and-sorting machine" one-liner | THESIS | §6 |
| 2 | **Diagnosis** — 3 walls, the money, benchmarked | FUNNEL_STAGE, WALL, ASSUMPTION | §5, §10 |
| 3 | **Who the driver actually is** — behaviour, literacy, the trained-distrust schema | OBJECTION, evidence | §8, §10 |
| 4 | **The redesigned funnel** — segmentation + automate/nurture/escalate | SEGMENT, FUNNEL_STEP_REDESIGN, INTENT_SIGNAL | §11.1–2, §12 |
| 5 | **Trust engineering @ the Deposit Wall** — the ladder | DEPOSIT_LADDER_RUNG, TRUST_LEVER | §11.4, §12 |
| 6 | **The product** — journey map + hi-fi mockups (WhatsApp-first → app) | JOURNEY_STAGE, SCREEN | §7, §8 |
| 7 | **Escalation logic** — when a human steps in | ESCALATION_RULE | §11.9 |
| 8 | **Measurement** — events, NSM tree, guardrails | EVENT, METRIC | §10, §11.10 |
| 9 | **Experiments** — first tests (incl. the app-vs-telecaller measurement) | EXPERIMENT | §10, §11.12 |
| 10 | **MVP scope + 8–10wk rollout** — one city | MVP_SCOPE_ITEM, ROLLOUT_PHASE, OPS_DEPENDENCY | §6, §11.11/13/15 |
| 11 | **Risks & edge cases** — fraud, adverse selection, legal | RISK | §11.14 |
| 12 | **Discovery questionnaire** — what I'd ask, by stakeholder | DISCOVERY_QUESTION | §9 |
| 13 | **What I deliberately deferred** — the honest prioritization slide | (meta) | §10 |

**Two output forms, one schema:**
- **A. Deck-ready strategy doc** (all 13 sections) — the written submission.
- **B. Interactive prototype** — the clickable WhatsApp-first→app flow; its screens ARE the `SCREEN` records; the hero is the Deposit-Wall ladder.

---

## PART B — Reusable Record Schemas (the typed templates)

### Layer 2 · Diagnosis
- **ASSUMPTION** `{id, statement, basis: assumed|research-validated|stakeholder-only, impact: H|M|L, current_value, source}`
- **FUNNEL_STAGE** `{stage, monthly_count, step_conv%, benchmark, is_wall: bool, drop_drivers, target_conv%, target_rationale}`
- **WALL** `{id, where, leads_lost/mo, root_cause, evidence_ref, fix_lever}`

### Layer 3 · Thesis
- **THESIS** `{one_liner, automate_vs_human_principle, why_now}` (single record — already locked in roadmap.md cp3)

### Layer 4 · Conversion System
- **INTENT_SIGNAL** `{signal, bucket: Fit|Engagement|Progression|Commitment, points, recency_decay, source_event}`
- **SEGMENT** `{name: Hot|Warm|Cold|Drop|Escalate, score_range, defining_signals, routing_action, human_touch: none|nudge|call}`
- **FUNNEL_STEP_REDESIGN** `{funnel_stage, mode: auto|nurture|escalate|human-mandatory, mechanism, telecaller_job_replaced, why}`
- **ESCALATION_RULE** `{id, condition (exact), action, owner, trigger_type: user|fraud|stuck|money|ops|legal}`

### Layer 5 · Trust Engineering
- **OBJECTION** `{id, rank, objection (driver's words), funnel_stage, evidence_ref (quote/source)}`
- **TRUST_LEVER** `{id, objection_addressed, mechanism, behavioral_principle, evidence_ref, screen_ref}`
- **DEPOSIT_LADDER_RUNG** `{order, the_ask, cost_to_driver, reversibility, trust_mechanic, cheap_exit_option}`

### Layer 6 · Product Surface
- **JOURNEY_STAGE** `{stage, user_goal, user_questions, emotional_state, product_experience, trust_mechanism, dropoff_risk, escalation_trigger, success_signal}` ← the 9 columns §8 demands, verbatim
- **SCREEN** `{id, journey_stage, surface: WhatsApp|app|web, purpose, key_elements[], trust_elements[], primary_cta, events_fired[], vernacular_note, rationale, required_mockup: which of §7's 9}`

### Layer 7 · Metrics & Experiments
- **EVENT** `{name (snake_case), properties[], funnel_stage, purpose}`
- **METRIC** `{name, type: NSM|input|guardrail, definition, formula, target}`
- **EXPERIMENT** `{id, hypothesis, funnel_stage, control_vs_variant, primary_metric, success_criteria, priority}`

### Layer 8 · Execution / Rollout / Discovery
- **MVP_SCOPE_ITEM** `{capability, decision: MVP|later|never, rationale, dependency}`
- **ROLLOUT_PHASE** `{phase, week_range, scope, entry_gate, exit_gate}`
- **OPS_DEPENDENCY** `{dependency, owner_team, why_blocking, mitigation}`
- **RISK** `{id, risk, type: fraud|ops|legal|UX|adverse-selection|trust, likelihood, impact, mitigation, guardrail_metric}`
- **DISCOVERY_QUESTION** `{stakeholder (1 of 8), question, why_it_matters, decision_it_informs, priority}`

### Layer 9 · Packaging
- **DELIVERABLE_ARTIFACT** `{artifact, source_records[], status: todo|drafted|final}`

---

## PART C — Coverage Matrix (proof all bases are covered)

| Assignment requirement | Covered by | 
|---|---|
| §5 Funnel diagnosis | FUNNEL_STAGE, WALL |
| §6 Objective / 8–10wk / 1 city | THESIS, ROLLOUT_PHASE, MVP_SCOPE_ITEM |
| §7 Deck/doc + 9 mockups | Blueprint A/B + SCREEN (maps each of 9) |
| §8 Journey map (9 columns) | JOURNEY_STAGE (fields = the 9 columns) |
| §9 Discovery questionnaire (8 stakeholders) | DISCOVERY_QUESTION |
| §11.1 Redesign w/ minimal human touch | FUNNEL_STEP_REDESIGN, SEGMENT |
| §11.2 Automated vs human stages | FUNNEL_STEP_REDESIGN.mode |
| §11.3 Educate/qualify/persuade/convert | SCREEN, TRUST_LEVER |
| §11.4 Trust without a telecaller | TRUST_LEVER, DEPOSIT_LADDER_RUNG |
| §11.5 Eligibility + plan rec | FUNNEL_STEP_REDESIGN, SCREEN |
| §11.6 Objections | OBJECTION, TRUST_LEVER |
| §11.7 Nudge to deposit + booking | ESCALATION_RULE, EVENT (nudge_sent) |
| §11.8 Data / intent signals | INTENT_SIGNAL, EVENT |
| §11.9 When to escalate | ESCALATION_RULE |
| §11.10 Success measurement | METRIC |
| §11.11 MVP scope | MVP_SCOPE_ITEM |
| §11.12 Experiments | EXPERIMENT |
| §11.13 Operational dependencies | OPS_DEPENDENCY |
| §11.14 Risks / edge cases | RISK |
| §11.15 Rollout | ROLLOUT_PHASE |
| §12 Telecaller→product replacement (10 rows) | FUNNEL_STEP_REDESIGN.telecaller_job_replaced |

Every assignment ask maps to at least one record type. **No base uncovered.**

---

## PART D — Build order (vertical slices, hero first)

Ship as **thin vertical slices** (a slice = records across all layers for one part of the journey), hero first:
1. **Slice 1 — Deposit Wall** (the hero): OBJECTION+TRUST_LEVER+DEPOSIT_LADDER_RUNG+SCREEN(deposit)+EVENT+METRIC+RISK.
2. **Slice 2 — Reach & activate** (WhatsApp-first top-of-funnel): SEGMENT+INTENT_SIGNAL+SCREEN(welcome/eligibility/earnings).
3. **Slice 3 — Plan discovery + trust**: FUNNEL_STEP_REDESIGN+SCREEN(plan/trust).
4. **Slice 4 — Hub booking + escalation + nudges**: SCREEN(hub/objection/nudge/escalation)+ESCALATION_RULE.
5. **Slice 5 — Measurement + experiments + rollout + risks + questionnaire**: METRIC/EVENT/EXPERIMENT/ROLLOUT/RISK/DISCOVERY_QUESTION.
6. **Assemble** DELIVERABLE_ARTIFACTs (deck + prototype).

---

## PART E — Open assumptions to LOCK before populating (need user sign-off)

| # | Assumption | Proposed value | Why it matters |
|---|---|---|---|
| E1 | Plan G security deposit (unpublished by Carrum) | **₹5,000 refundable, city-variable (₹2k–8k band)** — anchored on Everest ₹2k(Blr)–₹4k(Hyd) + doc charge | Sets the entire ladder + de-risk design |
| E2 | Pilot city | **Bengaluru** (Carrum origin city, high volume, tech-forward drivers) | Rollout + hub assumptions |
| E3 | MVP surface | **WhatsApp-first + lightweight web/PWA; native app deferred** | 8–10wk feasibility; matches "no driver app exists" |
| E4 | Hero deliverable | **Interactive prototype + deck-ready strategy doc** (both from this schema) | What "ship" means |
