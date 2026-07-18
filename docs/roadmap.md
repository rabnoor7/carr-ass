# Roadmap — outcome decomposition

A fuzzy outcome, decomposed into ordered checkpoints (the layers); each checkpoint carries a
status (undecided | active | reached) and the choices that shaped it. Hand-editable.
  add a checkpoint : docs.py checkpoint add "<layer>"
  set status       : docs.py checkpoint status <n> reached|active|undecided
  record a choice  : docs.py checkpoint choice <n> --text "..."

## North star
Win the Carrum PM case study: redesign the driver lead-to-deposit-to-hub-visit journey as an app-led, low-human-touch conversion SYSTEM that cuts telecalling by at least 50% while holding or raising conversion quality, launchable in one city in 8-10 weeks, proven convincingly enough to land top-decile.

## Checkpoints
1. [reached] Research & assumption audit - surface every gap + assumption; close what external research can (benchmarks, competitor teardowns, deposit psychology, PLG/instrumentation playbook, Carrum current-state); route the rest to stakeholder discovery
   - 5 research workers done: benchmarks; competitor teardowns (Everest/Uber/Rapido/Ola/Vahan/Rafiki/Zypp); deposit psychology; PLG+instrumentation+metrics; Carrum current-state. Carrum app deep-dive still out but non-blocking (near-zero review footprint).
2. [reached] Diagnosis - with research in hand, read funnel + unit economics; the 3 walls quantified, the money, the segmentation insight, benchmarked per-stage targets
   - Hero=Deposit Wall (Interest->Deposit 2800->900, 32%): biggest recoverable pool + hardest without a human + richest behavioral surface. Key corrections: deposit is low & city-variable (Everest Rs2-4k) and a TRUST problem not a payment problem (Ola Fleet scandal; job-apps train 'deposit=scam'); cannot fully de-human (MVAG 2020 mandates police verification pre-onboarding); false urgency illegal (CCPA 2023); nobody has cracked self-serve conversion -> WhatsApp-first is the opening (Carrum has no WhatsApp/UPI today).
   - CORRECTION (Carrum deep-dive): Carrum has NO public driver app — only 'Carrum Connect' = internal staff/agent CRM (DP call logs, Add Driver Partner). Driver funnel today = website 'call today' + telecallers + internal CRM; no WhatsApp/UPI. So the Driver Partner App is GREENFIELD 0->1, not an enhancement -> WhatsApp-first MVP is necessary (native app not buildable in 8-10wk). Carrum is hiring PM + Manager Driver Acquisition + Telesales Team Lead + Android eng = this is their LIVE problem. Plans confirmed: Leasing=Plan G, Ownership(3-4yr), Salaried=Plan B (Uber Black). Deposit rupee figure unpublished=stakeholder Q (Everest Rs2-4k proxy). Founder Karan Jain ex-McKinsey/Revv; Uber-led Series A + CarDekho; ~3000 CNG/EV, 5 cities, FY25 rev Rs61Cr. Signal: field/driver AmbitionBox 1-2/5 vs HQ 5/5 = current model strains field org.
3. [reached] Thesis - the core product POV (app as trust-and-sorting machine; explicit automate-vs-escalate philosophy)
   - THESIS LOCKED: Carrum Partner = trust-and-sorting machine. WhatsApp-first (no install cliff; Vahan/Rafiki proven; 0->1 anyway), app-second. Intent-score -> auto-convert high-intent via evidence-backed trust LADDER at Deposit Wall (free docs -> free hub visit/test-drive -> tiny refundable hold -> full deposit only once seated in the car); nurture warm; drop cold; route legally-required + freed humans SURGICALLY to police-verification, hub handover, high-intent stuck at deposit. Telecalling -50%+ AND quality up via routing not cutting.
4. [active] Conversion system - redesigned funnel, intent-scoring model, stage-by-stage automate/nurture/escalate + escalation triggers
5. [undecided] Trust engineering - the Deposit Wall crux plus trust mechanics across the journey
6. [undecided] Product surface - end-to-end journey map (9 cols) + high-fidelity mockups grounded in real competitor patterns
7. [undecided] Metrics and experiments - event instrumentation, metrics tree (NSM + inputs + guardrails), first A/B tests
8. [undecided] Execution, rollout and discovery - MVP scope, 8-10 week one-city plan, ops dependencies, risks, and the stakeholder questionnaire (fed by Layer 1's stakeholder-only gaps)
9. [undecided] Packaging and narrative - deck/doc structure, narrative spine, the honest "what I deferred" slide
