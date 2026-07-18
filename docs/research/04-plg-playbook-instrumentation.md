# PLG conversion playbook + intent scoring + events + metrics tree

> Raw research worker output (verbatim). Carrum PM case-study research dossier. Assume this is the complete evidence base — no new data is being added.

---

# Product-Led Conversion Playbook: Uber Driver Vehicle Rental (India)

**Assumed funnel** (grounded in how real fleet operators like Everest Fleet and Moove actually run this in India — [Everest Fleet](https://everestfleet.com/drive-with-us/), [Moove India](https://www.moove.io/en-IN/drive-with-us)):

`Lead → Educated → Eligibility-Checked (Green/Yellow/Red) → Plan-Selected → KYC-Complete → Deposit-Paid → Hub-Visit-Booked → Vehicle-Handed-Over → First-Trip → Week-1-Activated → Retained/Renewed`

This is a **regulated, deposit-and-asset-backed, high-fraud-risk funnel** (real vehicle, real money, real police-verification law), not a SaaS trial — so "self-serve" here means *automated but auditable*, never *unmonitored*.

---

## 1. Replacing Telecaller Jobs With Product

| Telecaller job | Product replacement mechanism |
|---|---|
| Education/pitch | In-app calculator + micro-video |
| Pre-screening | Instant API-based eligibility check |
| Plan pitch | Rules-based plan recommender |
| Objection handling | Contextual FAQ + WhatsApp bot |
| Urgency push | Real, operational scarcity signals |
| Follow-up calls | Triggered multi-channel nudges (§3) |

### In-app education
- **Earnings Estimator**: driver enters city + hub + hours/week + car type (hatchback/sedan/EV/CNG) → shows projected weekly gross, rent/EMI deduction, fuel/charging cost, and net take-home, benchmarked against **real anonymized cohort data** ("842 drivers in your Whitefield hub averaged ₹X net last month"). This is the single highest-leverage replacement for the telecaller's "how much can I earn" pitch.
- **60-second vertical video modules**, not text walls — Uber's own engineering team found up to **25% of the adult driver population in India is functionally illiterate**, which is why video/audio-first (regional language, subtitled) beats forms and T&Cs ([Uber Engineering](https://www.uber.com/en-IN/blog/driver-onboarding-funnel/)).
- **Contextual, not upfront**: explain *why* at the point of ask (e.g., "why we need your Aadhaar" inline on that exact field) rather than a front-loaded document dump — matches the general fintech-onboarding principle of progressive disclosure ([EngineerBabu](https://engineerbabu.com/blog/fintech-ux-and-onboarding-checklist/)).
- **WhatsApp as a first-class surface**, not just the app — drivers live in WhatsApp; push education there where open rates run 90–98% vs 15–25% for email ([Sinch](https://sinch.com/blog/notifications-messaging-apps-guide/)).

### Self-serve eligibility checking
- **Soft-check first, hard-docs later**: a 60-second pre-check (DOB, city, DL number, DL type, years driving) instantly validated against DL/RC databases before any document upload — the same pattern fintechs use for **soft-pull credit pre-qualification** that doesn't commit the user or ding anything ([NerdWallet](https://www.nerdwallet.com/credit-cards/learn/credit-cards-that-offer-preapproval-without-a-hard-pull)).
- **Digilocker/e-KYC pull** for DL, RC, Aadhaar, PAN instead of photo uploads where possible; video-KYC (passive/active liveness) for identity, which cuts KYC turnaround by up to 90% and takes 3–5 minutes ([M2P Fintech](https://m2pfintech.com/blog/transform-digital-onboarding-with-vkyc/), [Cashfree](https://www.cashfree.com/blog/what-is-video-kyc/)).
- **Non-negotiable regulatory layer, automated but not skippable**: India's Motor Vehicle Aggregator Guidelines 2020 require police verification of the driver completed (and on written record) **before onboarding**, ≥2 years driving experience *or* mandatory training, no cognizable-offence conviction in the last 3 years, and KYC bank/Jan Dhan details on file ([iPleaders](https://blog.ipleaders.in/everything-need-know-new-motor-vehicle-aggregator-rules/), [MoRTH](https://morth.gov.in/sites/default/files/notifications_document/Motor%20Vehicle%20Aggregators27112020150046.pdf)) — automate the *workflow* (digital police-verification vendor, live status tracker: Submitted → In Review → Cleared) but never auto-waive the check itself.
- **Tiered, explained outcomes** — Green (auto-proceed), Yellow (one more doc / manual review, e.g., DL expiring <30 days), Red (ineligible *with a specific reason and remediation path*, e.g., "renew your DL, reapply in X days"). A real gig-onboarding case study showed application-to-approval conversion rise from **82% → 91%** simply by removing a friction fee and automating verification ([Bureau.id](https://bureau.id/resources/blog/turbopass-fraud-proof-onboarding)).

### Plan recommendation logic
Mirrors what fleet operators already offer as distinct plans — lease/fixed-rental, revenue-share, and drive-to-own ([Everest Fleet](https://everestfleet.com/ride-hailing-business/)). Turn this into a simple, transparent rules engine (no black-box ML needed):

| Driver signal | Recommended plan |
|---|---|
| Low cash-on-hand, unproven earning consistency, new to ride-hailing | **Revenue-share** (₹0–low deposit, cost scales with earnings) |
| Confident on utilization, wants predictable cost, some savings | **Fixed weekly rental** (moderate deposit, flat rent) |
| Long tenure intent, strong credit/alt-data signal, existing driver track record | **Lease-to-own / EMI** (higher deposit, builds ownership) |
| EV-hub availability + high daily km intent | **EV plan**, framed on fuel-savings math from the earnings calculator |

Present as a **3-card comparison** (like insurance/phone-plan pickers) with one plan pre-highlighted as "Recommended for you," plus a per-plan breakeven line ("You need ~18 trips/week to cover this plan"). Never hide the other options — this is what makes the recommendation trustworthy instead of steering.

### Objection handling
- Build a **WhatsApp/in-app bot answering the top 20–30 actual telecaller call reasons** (deposit refund timeline, breakdown/insurance coverage, early exit, "is this legit," background-check-failed explanations, competitor comparisons) — surfaced **contextually at the exact screen where the objection historically arises** (e.g., refund-policy collapsible directly above the deposit "Pay" button), not buried in a generic help center.
- Trust signals at the moment of doubt: verified operator badges, real fleet size/rating, refund-guarantee copy, driver testimonial videos from the *same hub/city*.
- Bot is a funnel into human support, not a wall — see §4 for exactly when it must hand off.

### Urgency/scarcity — done honestly
Only use urgency that is **operationally real and verifiable**, because India's CCPA **Guidelines for Prevention and Regulation of Dark Patterns, 2023** explicitly names "False Urgency" (fake scarcity/countdown claims) as a banned dark pattern ([Trilegal](https://trilegal.com/wp-content/uploads/2023/12/Guidelines-for-Prevention-and-Regulation-of-Dark-Patterns-2023.pdf), [ThePressPad](https://www.thepresspad.com/post/dark-patterns-india-ccpa-13-dark-patterns-explained)), and because 76% of users now detect fake urgency and it erodes trust ([Stan.vision](https://www.stan.vision/journal/exploring-dark-patterns-ux-how-they-affect-user-experiences)):
- **Live inventory count** pulled from the actual hub yard system ("3 Wagon Rs left in Whitefield this week") — refreshed in real time, never hardcoded.
- **Time-boxed inventory hold**: "Hold this car for 2 hours" once a driver reaches plan selection — a real, expiring soft-lock (same mechanic as flight/hotel booking), not a fake timer.
- **Real demand proof**: "23 drivers applied for this hub this week" — true cohort data, not manufactured social proof.
- **Genuine appointment scarcity** for hub visit slots, since yard capacity is a real physical constraint.

### Follow-up (telecaller's callback role)
Replace with triggered, stage-aware nudges that resume exactly where the driver left off (deep-link to the exact screen, not app home) — full design in §3. The core UX pattern that eliminates the *need* for a callback: **always save and visibly resurface progress** ("You're 1 step from your first ride — resume") rather than making the driver re-navigate.

---

## 2. Lead Intent Scoring & Segmentation

Use a **simple, explainable, additive point model** — not opaque ML — because this is a regulated, deposit-based decision that must be auditable to drivers, ops, and (if ever asked) regulators. Product-qualified-lead scoring generally converts 2–3x better than static/demographic scoring alone because it reflects actual behavior, not declared intent ([ProductLed](https://productled.com/blog/lead-scoring-model-to-uncover-pqls), [Foundation Inc](https://foundationinc.co/learn/product-qualified-leads/)).

**Score (0–100), rebuilt on every event, not batch:**

| Bucket | Signal | Points |
|---|---|---|
| **Fit** (max 25) | Hub in driver's city has open inventory in preferred segment | +10 |
| | Age 21–45 and DL vintage > 12 months | +8 |
| | Prior ride-hailing driving experience | +7 |
| **Engagement** (max 25, recency-weighted) | Used earnings calculator with plausible inputs | +5 |
| | ≥2 education videos watched / FAQ dwell >3 min | +5 |
| | ≥2 sessions within 48h | +5 |
| | Started eligibility check | +5 |
| | Asked a specific (not generic) question via bot/WhatsApp | +5 |
| **Progression** (max 35) | Eligibility = Green (+15) / Yellow (+8) / **Red = hard stop, exit scoring** | up to 15 |
| | Plan selected + car reservation/hold started | +10 |
| | KYC fully uploaded and verified | +10 |
| **Commitment** (max 15) | Hub-visit slot booked | +8 |
| | Deposit payment initiated | +7 |

Apply a **recency multiplier** to the Engagement bucket only: ×1.0 if active <24h, ×0.6 if 24–72h, ×0.3 if >72h (classic RFM-style decay) — this is what keeps "Warm" leads from staying falsely Hot after they've gone quiet.

**Overrides (bypass the score entirely):**
- Blacklist/watchlist hit (cross-operator or Uber's own) → pull out of self-serve scoring, route straight to Trust & Safety.
- 2 failed OTP/payment attempts in one session → −10 and flag for fraud review if repeated.
- Background-verification flagged → −15, route to manual underwriting, never auto-reject silently.

**Routing bands:**

| Band | Score | Action |
|---|---|---|
| **Hot** | ≥70 | Auto-convert path: real-time push/WhatsApp nudges toward the next step only; zero telecaller unless stuck >24h |
| **Warm** | 40–69 | Automated nurture sequence, stage-specific objection content, 1 touch/day |
| **Cold** | 15–39 | Low-frequency monthly remarketing only, no dedicated nurture spend |
| **Drop** | <15 or Red/blacklisted | Suppress from active outbound; keep passive re-engagement eligibility (e.g., auto-retrigger when DL renews) |
| **Escalate (any band)** | Score ≥40 **and** zero stage progression for >24h **and** past Eligibility-Green | Force into human queue regardless of tier — this is the "stuck-high-intent" rule (§4 has the full trigger table) |

**Defensibility/calibration**: weights above are starting hypotheses. Once ~500+ outcomes accumulate, recalibrate monthly against **two** outcomes, not one — conversion rate *and* 90-day default/vehicle-return rate — so the model can't be gamed into over-approving risky drivers just to hit a conversion target. Keep the linear-additive structure even after recalibration (fit coefficients, don't swap in a black box) so any rejection or de-prioritization can be explained in one sentence. Note: if alternate/behavioral data (telecom, UPI, bank-statement signals) is added to Fit scoring, it needs explicit consent under India's DPDP Act, 2023.

---

## 3. Automated Nudge/Reminder Design

**Channel selection:**

| Channel | Use for | Strength | India-specific constraint |
|---|---|---|---|
| Push | Real-time in-session nudges (hold-expiry, "resume where you left off") | Free, instant | Unreliable delivery on Xiaomi/Vivo/Oppo (OEM battery-optimization kills background apps); app-installed users only |
| WhatsApp | Highest-value personalized nudges — stage-specific objection-busting, doc reminders, appointment confirmations | 90–98% open rate, 2-way, supports buttons/video/PDF ([Sinch](https://sinch.com/blog/notifications-messaging-apps-guide/)) | Marketing templates capped at **~2/user/day, pooled across all senders** (Meta 2026 rule), throttled further by account quality rating (Green/Yellow/Red), re-evaluated every 6 hours ([Uptail](https://www.uptail.ai/blog/how-many-messages-can-you-send-on-whatsapp-business-limits-explained-for-2026), [CleverTap](https://clevertap.com/blog/navigating-whatsapps-new-marketing-message-limits-a-comprehensive-guide/)) — so bias spend toward **utility/transactional templates** (unrestricted) for status updates, and ration the 1–2 marketing slots for the highest-EV nudge only |
| SMS | Fallback for feature phones/no data, OTP, critical transactional alerts (auto-debit failure) | Universal reach | All templates pre-registered on **TRAI's DLT platform**; promotional SMS only **10 AM–9 PM IST**; consent must be logged via a DLT Consent Template + OTP; since Oct 2024 any URL/link in the message must also be pre-whitelisted on DLT or the message is auto-scrubbed ([Exotel](https://support.exotel.com/support/solutions/articles/3000096504-trai-regulations-on-commercial-communications-dlt-portal-sms-in-india), [Message Central](https://www.messagecentral.com/sms-guideline/india)) |
| Automated IVR / missed-call | Low-literacy or non-smartphone segments, as a step *before* a human callback | Reaches everyone with a phone number | Higher cost than text; reserve for high-value stuck moments only |

**Cadence** (mirrors the standard hot/warm/cold nurture pattern plus the "act within the first hour" cart-recovery finding — [Braze](https://www.braze.com/resources/articles/abandoned-cart-email), [ConvertCart](https://www.convertcart.com/blog/abandoned-cart-recovery-email-examples)):

| Tier | T+0 | T+1h | T+24h | T+72h | T+7d |
|---|---|---|---|---|---|
| **Hot** | Instant push, same session | WhatsApp utility + 1-tap resume link | WhatsApp #2: stage-specific objection-buster + real inventory/slot status | **Escalate to human call** if still stuck | — (already escalated) |
| **Warm** | Push if app open | — | WhatsApp/SMS #1: education content matched to the exact stall point | WhatsApp/SMS #2: real urgency (hold expiry / live inventory count) | Demote to Cold if still no response |
| **Cold** | — | — | — | — | Monthly remarketing tied to a real trigger (new hub opens, festival demand spike, fuel-price move) |

**Content principles:**
1. One message = one next action, deep-linked to the exact screen left (never app home).
2. Address the single most likely objection for *that* stall point, pulled from the objection library in §1 — not generic "come back!" copy.
3. Personalize with what's already known (their city, chosen car, projected earnings) — never a blast.
4. Frame urgency around something real and already theirs (their reserved car, their in-progress KYC) — never invented scarcity (see CCPA note in §1).
5. Enforce a **cross-channel weekly frequency cap per user** (not just per-channel) to protect WhatsApp quality rating and SMS list health, and respect TRAI's quiet hours.

---

## 4. Escalation-to-Human Triggers

Concrete, rule-based — not "whenever the bot feels stuck" ([Cobbai](https://cobbai.com/blog/chatbot-escalation-best-practices), [Quidget](https://quidget.ai/blog/ai-automation/when-should-chatbots-escalate-to-human-agents-with-real-examples/)):

| # | Condition (exact) | Action | Owner |
|---|---|---|---|
| 1 | User explicitly asks for a human at any point ("agent," "call me," taps *Talk to us*) | Immediate handoff, no bot loop, full context passed (score, funnel stage, history) | Tele-assist |
| 2 | Same automated check fails **twice** for an ambiguous/fixable reason (unreadable document, name mismatch across Aadhaar/DL) | Auto-escalate to human-assisted verification | Ops/verification |
| 3 | Score ≥40 (Warm+) **and** zero stage progression for **>24h** **and** stage ≥ Eligibility-Green | Outbound callback auto-queued | Tele-assist (sales) |
| 4 | Eligibility result = **Yellow** (DL near expiry, address mismatch, thin-file/self-employed, ambiguous prior blacklist signal) | Route to human underwriting, never auto-reject | Risk/underwriting |
| 5 | Fraud signal: document-tampering flag, blacklist/watchlist hit, multiple identities on one device/number | Escalate to Trust & Safety, block automated approval entirely | Trust & Safety |
| 6 | Sentiment/keyword trigger: "scam," "cheated," "refund," "police," "accident," "fraud," or detected frustration | Immediate handoff regardless of stage or score | CX support |
| 7 | Any money-movement exception: refund request, disputed auto-debit, early/mid-lease exit | Always human — never auto-resolved given reversibility/liability | Finance/CX |
| 8 | Physical/ops blocker: hub-visit no-show ×2, handover fails at yard (vehicle mismatch/damage) | Local ops human engages | Hub ops |
| 9 | New hub or new plan type — first N conversions | Mandatory human-in-the-loop review regardless of score, until the automated model's precision is validated against real outcomes | Risk (temporary rollout guardrail) |
| 10 | Deposit paid but no hub-visit booked within 48h | Proactive human call — money is at risk, likely a genuine blocker or cold feet worth diagnosing | Tele-assist |

Handoff quality bar (from escalation best practice): the human should receive a **conversation/context summary + score + stage + reason code**, not a cold transfer ([Cobbai](https://cobbai.com/blog/chatbot-escalation-best-practices)).

---

## 5. Event Instrumentation (Example Taxonomy)

Naming convention: `snake_case`, `object_action`, present tense, one canonical event per funnel step with properties for variants — keeps the tracking plan in the 10–30-event range that answers ~90% of funnel questions rather than a 200-event graveyard ([Amplitude](https://amplitude.com/docs/data/data-planning-playbook), [digitalapplied](https://www.digitalapplied.com/blog/product-analytics-event-taxonomy-tracking-plan-2026)).

**Acquisition**
- `lead_created` {source, campaign, city, referral_code}
- `signup_started` {channel} → `identify()` bind on anonymous session
- `otp_verified` {city}

**Education**
- `earnings_calculator_viewed` {city, car_type, hours_input}
- `education_video_played` {video_id, pct_completed}
- `objection_article_viewed` {topic, funnel_stage_at_view}

**Eligibility**
- `eligibility_check_started`
- `eligibility_check_completed` {result: green/yellow/red, reason_codes[]}
- `document_uploaded` {doc_type, capture_method: digilocker/camera}
- `kyc_verification_completed` {method: video_kyc/e_kyc, status}
- `background_check_status_changed` {status: submitted/in_review/cleared/flagged}

**Plan selection**
- `plan_options_viewed` {plans_shown[], recommended_plan_id}
- `plan_selected` {plan_type: revenue_share/fixed_rental/lease_to_own, deposit_amount, weekly_rent}
- `inventory_hold_started` {hub_id, vehicle_model, expires_at}
- `inventory_hold_expired`

**Conversion / booking**
- `deposit_payment_initiated` {amount, method}
- `deposit_payment_completed` / `deposit_payment_failed` {failure_reason}
- `hub_visit_slot_booked` {hub_id, slot_time}
- `hub_visit_completed` / `hub_visit_no_show`

**Handover & activation**
- `vehicle_handover_completed` {vehicle_id, hub_id, agreement_signed}
- `driver_first_online` (first time online on the Uber driver app)
- `first_trip_completed` {time_since_handover}
- `week1_trip_target_met` {trip_count}

**Retention/risk**
- `weekly_rent_debit_succeeded` / `weekly_rent_debit_failed`
- `vehicle_returned` {reason: voluntary/upgrade/involuntary}
- `plan_upgraded` (e.g., to drive-to-own)
- `driver_churned` {reason_code}

**Program/automation (cross-cutting — track the substitution itself)**
- `lead_score_updated` {score, tier, prior_tier}
- `nudge_sent` {channel, template_id, funnel_stage, trigger_reason}
- `nudge_responded` {channel, cta_clicked}
- `human_escalation_triggered` {trigger_rule_id (from §4 table), funnel_stage, score_at_escalation}
- `support_handoff_to_human` {reason_code}

---

## 6. Metrics Tree

**North Star Metric**: **Weekly New Activated Renter-Drivers** — new drivers who complete vehicle handover **and** complete ≥5 Uber trips within 7 days of handover. This deliberately isn't "signups" or "deposits paid," because a handed-over car that never drives is a real failure mode in vehicle leasing (idle asset, still-owed rent).

**Companion Program KPI** (tracks the actual ask — telecaller substitution, not just growth): **Self-Serve Conversion Share** (% of activations with zero human touch) and **Cost per Activated Driver**, split blended vs. self-serve-only vs. human-assisted — this is the number that proves automation is *displacing* telecaller cost, not just running in parallel to it.

```
NORTH STAR: Weekly New Activated Renter-Drivers
│
├── Acquisition
│     ├─ Leads captured/week, cost per lead
│     └─ Lead → signup rate
├── Education/Intent
│     ├─ Calculator/education engagement rate
│     └─ Time-to-first-value-content
├── Eligibility
│     ├─ Eligibility-check completion rate
│     ├─ Green-pass rate / Yellow-review rate + TAT / Red-reject rate (by reason)
├── Plan Selection
│     ├─ Plan-selection rate (post-eligibility)
│     ├─ Recommended-plan acceptance rate
│     └─ Time-to-plan-selection
├── Payment/Booking
│     ├─ Deposit conversion rate (eligible → paid)
│     ├─ Payment failure rate
│     └─ Hub-visit booking rate + show-up rate
├── Handover/Activation
│     ├─ Handover completion rate (booked → handed over)
│     ├─ Time-to-Vehicle (lead → handover, funnel velocity)
│     └─ First-trip activation rate within 48h
├── Retention
│     ├─ Week-4 retention, 90-day churn
│     ├─ Weekly rent-debit success rate
│     └─ Lease-to-own upgrade rate
└── Program/Automation
      ├─ Self-serve conversion share (%)
      ├─ Escalation rate + escalation→conversion rate
      └─ Cost per activated driver (blended / self-serve / assisted)
```

**Guardrail metrics** (must not regress while optimizing the above — these matter more here than in a typical SaaS PLG motion because real deposits and real vehicles are at stake):
- **Default/absconding rate** (driver disappears with the vehicle) — the single most important guardrail; must not rise as eligibility automates.
- Deposit chargeback/dispute rate; vehicle damage-at-return / early write-off rate.
- Fraud rate caught post-hoc vs. pre-hoc (proxy for whether automated checks are actually working).
- **Police-verification/background-check completion rate before activation** — must stay effectively 100%, non-negotiable per MoRTH aggregator guidelines, never traded for speed.
- Driver CSAT/NPS, specifically for self-serve-only journeys vs. assisted ones (must not be materially worse).
- WhatsApp quality rating / template block rate, SMS opt-out rate, app-notification opt-out rate (nudge-fatigue and channel-health guardrails).
- 30/90-day churn or return rate for the self-serve-approved cohort vs. the human-assisted cohort — the check for adverse selection (are we approving worse-fit drivers just to hit an automation target?).

---

### Sources
- [McKinsey — From product-led growth to product-led sales](https://www.mckinsey.com/industries/technology-media-and-telecommunications/our-insights/from-product-led-growth-to-product-led-sales-beyond-the-plg-hype)
- [ProductLed — Self-serve vs. sales-driven vs. hybrid](https://productled.com/blog/pros-and-cons-of-self-serve-sales-driven-hybrid-model)
- [ProductLed — Lead scoring model for PQLs](https://productled.com/blog/lead-scoring-model-to-uncover-pqls)
- [Foundation Inc — Product Qualified Leads](https://foundationinc.co/learn/product-qualified-leads/)
- [Sinch — Notifications for messaging apps guide](https://sinch.com/blog/notifications-messaging-apps-guide/)
- [CleverTap — WhatsApp marketing message limits](https://clevertap.com/blog/navigating-whatsapps-new-marketing-message-limits-a-comprehensive-guide/)
- [Uptail — WhatsApp Business message limits 2026](https://www.uptail.ai/blog/how-many-messages-can-you-send-on-whatsapp-business-limits-explained-for-2026)
- [Everest Fleet — Drive with Uber](https://everestfleet.com/drive-with-us/) / [Ride-hailing business](https://everestfleet.com/ride-hailing-business/)
- [Moove — Drive with us, India](https://www.moove.io/en-IN/drive-with-us)
- [Uber Engineering — Scaling global driver onboarding](https://www.uber.com/en-IN/blog/driver-onboarding-funnel/)
- [Uber Engineering — Unifying mobile onboarding](https://www.uber.com/en-IN/blog/mobile-onboarding/)
- [Amplitude — Data planning / taxonomy playbook](https://amplitude.com/docs/data/data-planning-playbook)
- [digitalapplied — Product analytics event taxonomy](https://www.digitalapplied.com/blog/product-analytics-event-taxonomy-tracking-plan-2026)
- [growthmethod — North Star Metric](https://growthmethod.com/the-north-star-metric/)
- [siftfeed — North Star and guardrail metrics](https://siftfeed.com/guides/north-star-guardrail-metrics)
- [Cobbai — Chatbot-to-human escalation best practices](https://cobbai.com/blog/chatbot-escalation-best-practices)
- [Quidget — When chatbots should escalate to humans](https://quidget.ai/blog/ai-automation/when-should-chatbots-escalate-to-human-agents-with-real-examples/)
- [NerdWallet — Soft-pull pre-qualification](https://www.nerdwallet.com/credit-cards/learn/credit-cards-that-offer-preapproval-without-a-hard-pull)
- [EngineerBabu — Fintech UX/onboarding checklist](https://engineerbabu.com/blog/fintech-ux-and-onboarding-checklist/)
- [Braze — Abandoned cart email best practices](https://www.braze.com/resources/articles/abandoned-cart-email)
- [ConvertCart — 4-step cart recovery framework](https://www.convertcart.com/blog/abandoned-cart-recovery-email-examples)
- [Bureau.id — Gig onboarding conversion case study](https://bureau.id/resources/blog/turbopass-fraud-proof-onboarding)
- [M2P Fintech — Video KYC](https://m2pfintech.com/blog/transform-digital-onboarding-with-vkyc/) / [Cashfree — Video KYC guide](https://www.cashfree.com/blog/what-is-video-kyc/)
- [iPleaders — Motor Vehicle Aggregator Rules explainer](https://blog.ipleaders.in/everything-need-know-new-motor-vehicle-aggregator-rules/) / [MoRTH official guidelines PDF](https://morth.gov.in/sites/default/files/notifications_document/Motor%20Vehicle%20Aggregators27112020150046.pdf)
- [Trilegal — India Dark Patterns Guidelines 2023 (PDF)](https://trilegal.com/wp-content/uploads/2023/12/Guidelines-for-Prevention-and-Regulation-of-Dark-Patterns-2023.pdf) / [ThePressPad — CCPA's 13 dark patterns explained](https://www.thepresspad.com/post/dark-patterns-india-ccpa-13-dark-patterns-explained)
- [Stan.vision — Dark patterns and false urgency research](https://www.stan.vision/journal/exploring-dark-patterns-ux-how-they-affect-user-experiences)
- [Exotel — TRAI DLT regulations for SMS in India](https://support.exotel.com/support/solutions/articles/3000096504-trai-regulations-on-commercial-communications-dlt-portal-sms-in-india) / [Message Central — India SMS/DLT compliance guide](https://www.messagecentral.com/sms-guideline/india)
