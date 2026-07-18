# Carrum company & app deep-dive (no driver app; plans; funding; sentiment)

> Raw research worker output (verbatim). Carrum PM case-study research dossier. Assume this is the complete evidence base — no new data is being added.

---

# Carrum Mobility (India) — Research Compilation

**Note on tool safety:** While browsing the Google Play Store listing for Carrum's app, the page's own "What's new" changelog text (a routine software release note about a "force-update gate fix") surfaced in a tool result. It was clearly app changelog content, not an instruction directed at me, so no action was taken on it — flagging only for transparency.

---

## 1. DRIVER APP

**Finding: Carrum has no consumer/driver-facing app with meaningful public reviews.** The only Carrum app on the Google Play Store is an internal staff/agent tool, and no iOS app exists at all.

- **App name:** "Carrum Connect" — package `com.carrumchat.app` — developer "Carrum Mobility Solutions Pvt Ltd." Source: [Google Play listing](https://play.google.com/store/apps/details?id=com.carrumchat.app)
- **What it actually is:** Per its own description: "the official communication app for Carrum Mobility Solutions **agents, partners, and support staff**." It is explicitly NOT for drivers/customers: "If you are a Carrum customer, please use the public Carrum service channels — this app is for staff and partner use only." Screenshots show internal CRM-style screens: "DP Recent Calls" (Driver Partner call log) and "Add Driver Partner" — i.e., a tool Carrum's telecalling/support staff use to log calls with and manage driver-partners, not a tool drivers use themselves.
- **Features:** Unified inbox across channels, WhatsApp reply integration, voice notes, calls/Caller ID on assigned virtual or personal numbers, contact management, labels/quick actions, multi-account switching, push notifications, 40+ interface languages.
- **Installs:** **100+ downloads** (Play Store). Rated for 12+. No star rating is displayed on the listing — Google Play does not surface an aggregate rating below its minimum-review threshold, confirming there are effectively **no public reviews** to quote.
- **Last updated:** 2 Jul 2026 (version 1.2.1) — actively maintained.
- **Data safety disclosure:** shares personal info and app activity with third parties; collects personal info, messages, and 6 other data categories; data encrypted in transit; data cannot be deleted by the user directly (must go through account deletion flow).
- **iOS:** No Carrum Mobility app exists on the Apple App Store (searched directly; only unrelated "Carrum Health" and "Carre Mobility" apps found).
- **Corroborating signal:** Carrum is actively hiring Android engineers (Senior SDE-1/2 Android, Android Developer roles on [Instahyre](https://www.instahyre.com/job-406188-senior-sde-1-2-android-at-carrum-mobility-solutions-2-gurgaon/)), and press has referenced "a driver app to identify driver behaviour and suggest demand-based login time and location for maximum earnings" — but this driver-facing performance app either isn't publicly listed under the Carrum brand, hasn't launched publicly, or is bundled invisibly — it is not the same product as Carrum Connect.

Because no public driver app with reviews exists, **real driver sentiment had to be sourced from AmbitionBox** (where two reviewers self-identify by driver job titles) — see Section 5 and the dedicated quotes section below.

---

## 2. ONBOARDING FUNNEL & PLANS (from carrum.co.in)

Source: [carrum.co.in/drivewithus](https://www.carrum.co.in/drivewithus) and [carrum.co.in/drive-with-carrum/mumbai](https://www.carrum.co.in/drive-with-carrum/mumbai)

**Funnel (4 steps, shown in Hindi/English on-site):**
1. **Apply**
2. **Onboarding** — submit documents (दस्तावेज़ जमा करें)
3. **Allocation** — receive car allocation (कार आवंटन प्राप्त करें)
4. **Start Earning** (कमाई करना चालू करें)

**Eligibility documents required:** Aadhar card, residential proof, PAN card, LMV-class or commercial driving license.

**Three plans offered:**
| Plan | Details |
|---|---|
| **Leasing** | Well-maintained, high-mileage vehicles; affordable rent; flexible security deposit; maintenance and insurance included; flexible duty timing; referral income option |
| **Ownership** | Same benefits as leasing, but framed as a path to **owning the car in 3–4 years**; latest models, high mileage |
| **Salaried (Uber Black)** | Premium vehicles; **fixed monthly salary paid in the first week of the month**; performance-based monthly incentives; home parking; fixed duty schedule |

**Earnings claims:** ₹35,000–₹45,000/month, with a separate on-site claim of "up to ₹40,000\*/month" (asterisked, i.e., T&Cs apply). Weekly payout settlements.

**Referral bonus:** ₹4,000\* per successful referral.

**Deposit:** Site repeatedly describes deposits as "low," "flexible," and "refundable" but **no specific rupee figure is published anywhere on the site** — this is a gap (see Couldn't Find).

**Named testimonials on the Mumbai page** (unverifiable as real vs. marketing copy, but presented as driver quotes):
- **Ravi Sharma** (1 year with Carrum): "weekly payouts are always on time, and the car quality is excellent"
- **Javed Khan** (described as an "Entrepreneur" running 22 cars): praised low deposit, mileage, and support responsiveness
- **Imran Qureshi** (8 months): highlighted transparency and no hidden charges

General site claim (homepage): "I never feel alone on the job. Carrum's support team is always one call away." / "The income is stable, and the settlement is easy to understand." Source: [carrum.co.in](https://www.carrum.co.in/)

---

## 3. TEAM / LEADERSHIP / ORG SIZE

- **Founder:** Karan Jain. Previously **Associate Partner at McKinsey & Company**; co-founded car-rental startup **Revv** in 2015 (with Anupam Agarwal and Gaurav Gupta); Revv was acquired by CarDekho Group in **December 2023**; education at International Management Institute (IMI), 2001–2003. Sources: [LinkedIn](https://in.linkedin.com/in/karan-jain-897a69101), [Crunchbase](https://www.crunchbase.com/person/karan-jain-4), [Tracxn (Revv)](https://tracxn.com/d/companies/revv/__6thGNe6CRxE13zXE-iicD5LOQNCSsy2bHZb60dgT9Rc)
- **Registered company:** Carrum Mobility Solutions Private Limited, incorporated **13 May 2024**, CIN `U77100HR2024PTC121463`. Registered office: Paras Downtown Centre, Sector 53, Golf Course Road, DLF Phase V, Gurugram, Haryana. Source: [IndiaFilings](https://www.indiafilings.com/search/carrum-mobility-solutions-private-limited-cin-U77100HR2024PTC121463)
- **Board of Directors:** Karan Jain, Durga Jain (co-promoter), Zameer Ramzan Nathani, Gaurav Arora. Nathani and Arora hold multiple other directorships elsewhere, consistent with being investor-nominee directors rather than day-to-day operators. Source: [TheCompanyCheck](https://www.thecompanycheck.com/company/carrum-mobility-solutions-private-limited/U77100HR2024PTC121463)
- **Org size:** Reported inconsistently across sources — **51–200 employees** (LinkedIn company page, ~123 profiles listed; AmbitionBox confirms same 51-200 band), **85 total employees** (PitchBook), **11 employees** (Inc42 — likely a stale/incorrect snapshot). Source: [LinkedIn](https://in.linkedin.com/company/carrum-mobility-solutions-pvt-ltd-gurugram), [PitchBook](https://pitchbook.com/profiles/company/641556-19), [Inc42](https://inc42.com/company/carrum-mobility-solutions/)
- **Active hiring (as of mid-2026):** Product Manager, Program Manager (Strategy & Execution), Manager of Driver Acquisition, Fleet Executive, Bodyshop Executive, Senior SDE-1/2 (Android), Android Developer, Team Leader – Telesales. A "Head of Product & Engineering" role is referenced on the corporate site but no named individual was found publicly. Sources: [Naukri](https://www.naukri.com/carrum-mobility-solutions-jobs-careers-124415586), [Instahyre](https://www.instahyre.com/jobs-at-carrum-mobility-solutions-2/)
- **Company turned "2 years old"** around May 2026 per a LinkedIn anniversary post thanking driver-partners and staff. Source: [LinkedIn](https://in.linkedin.com/company/carrum-mobility-solutions-pvt-ltd-gurugram)

---

## 4. FUNDING, CITIES, SCALE, UBER RELATIONSHIP

**Funding rounds:**
- **Seed (undisclosed amount)** — 3 Sept 2024 — CarDekho Group became an early equity/strategic investor. Sources: [Inc42](https://inc42.com/buzz/cardekho-group-invests-in-carrum-to-drive-mobility-portfolio/), [YourStory](https://yourstory.com/2024/09/cardekho-group-strategic-investment-carrum)
- **Series A — $7 million (~₹63 crore)** — announced **13 Jan 2026** — **led by Uber** (via Uber India Systems Private Limited), with CarDekho Group participating. Legal advisors: Cyril Amarchand Mangaldas (for Uber). Sources: [Inc42](https://inc42.com/buzz/fleet-management-startup-carrum-secures-7-mn-from-uber/), [Cyril Amarchand Mangaldas deal notice](https://www.cyrilshroff.com/wp-content/uploads/2026/01/15012026_Ubers-investment-in-Carrum-Mobility-Solutions-Private-Limited-002.pdf)
- **Debt investors:** Trifecta Capital, Girnar Capital, Shriram Finance, Northern Arc. Source: [Tracxn](https://tracxn.com/d/companies/carrum/__52EWhXkDhi_2HVXYi3Un3ID9PQ7NT5ZA11gq7umZ4wk/funding-and-investors)
- **Founder quote (Karan Jain)** on the Uber round: "Our goal is to transform how fleets operate — by combining sustainability, technology, and efficiency," and "Uber's investment will help us strengthen our operations and expand our impact as we work toward decarbonizing India's transportation network." Source: search-aggregated press coverage of the Jan 2026 announcement.
- **Uber's quote:** Prabhjeet Singh, President, Uber India and South Asia: "We're witnessing strong demand for premium mobility in India, driven by riders who value comfort and elevated service standards." Source: [Free Press Journal](https://www.freepressjournal.in/business/uber-black-to-double-fleet-size-in-2026-expands-premium-rides-across-delhi-mumbai-and-bengaluru)
- **Unverified/conflicting claim:** Some data aggregators (thecompanycheck.com) tag the Jan 2026 event as Carrum being **"acquired by GirnarSoft"** (CarDekho Group's parent entity) rather than a minority-stake investment. This conflicts with how all primary press (Inc42, YourStory, Business Standard, ET) frames it — as a Series A round *led by Uber* with CarDekho as an existing backer. Flagging as unverified rather than confirmed.

**Revenue:** FY25 (year ended 31 Mar 2025) revenue reported as **₹61 crore** (Tracxn/Inc42) or in the "₹50–100 crore" band (thecompanycheck). Source: [Tracxn](https://tracxn.com/d/companies/carrum/__52EWhXkDhi_2HVXYi3Un3ID9PQ7NT5ZA11gq7umZ4wk)

**Fleet size trajectory:**
- ~500 vehicles (Sept 2024, Bengaluru + Hyderabad only) → target of 2,000 vehicles by end of FY25 → **800 Maruti Suzuki WagonR vehicles** (undated Tracxn/company-registry snapshot) → **3,000+ CNG/EV vehicles** (as stated in the Jan 2026 Series A announcement). Sources: [YourStory Sept 2024](https://yourstory.com/2024/09/cardekho-group-strategic-investment-carrum), [Inc42 Jan 2026](https://inc42.com/buzz/fleet-management-startup-carrum-secures-7-mn-from-uber/), [TheCompanyCheck](https://www.thecompanycheck.com/company/carrum-mobility-solutions-private-limited/U77100HR2024PTC121463)

**Cities of operation:** Started in Bengaluru and Hyderabad (2024); expanded to Mumbai (Nov 2024); by the Jan 2026 Uber round, Carrum partners with Uber across **five cities: Mumbai, Bengaluru, Hyderabad, Pune, and Delhi**. Source: [Inc42](https://inc42.com/buzz/fleet-management-startup-carrum-secures-7-mn-from-uber/)

**Uber Black management:** Carrum took over fleet management of Uber's premium "Uber Black" tier, deploying **250+ high-end SUVs** in Delhi NCR and Mumbai initially (2025), with the Jan 2026 investment explicitly earmarked to **double the Uber Black fleet in 2026** across Delhi, Mumbai, and Bengaluru. Includes driver uniform standards, customer-service training/grooming, daily vehicle/driver inspections, and performance recognition programs. Sources: [Telematics Wire](https://telematicswire.net/carrum-mobility-takes-over-management-of-uber-black/), [Free Press Journal](https://www.freepressjournal.in/mumbai/carrum-mobility-partners-with-uber-to-manage-uber-black-premium-fleet-in-delhi-ncr-and-mumbai), [YourStory Jan 2026](https://yourstory.com/2026/01/uber-invests-in-carrum-to-double-uber-black-fleet-size-in-2026)

**Sustainability claim:** Carrum states it has saved 6,000+ tonnes of carbon emissions via its CNG-first fleet strategy.

**Competitors** (per Tracxn): Moove (Nigeria-founded, $260M raised), Everest Fleet (Mumbai, $84.4M raised, ₹1,270 Cr revenue FY25), Alt Mobility, Alto (US).

---

## 5. GLASSDOOR / AMBITIONBOX / FORUM SENTIMENT

**AmbitionBox** — [Reviews page](https://www.ambitionbox.com/reviews/carrum-mobility-solutions-reviews) / [Overview page](https://www.ambitionbox.com/overview/carrum-mobility-solutions-overview)
- **Overall: 3.3/5** based on **14 reviews** (as of 18 Jul 2026) — described by AmbitionBox as "on par with industry average."
- Category ratings: Skill Development 3.6, Salary 3.5, Job Security 3.4, Promotions 3.4, Work Satisfaction 3.3–3.4, Company Culture 3.3, **Work-Life Balance 3.2 (lowest / "critically rated")**.
- Rating distribution across the 14 reviews: 7 gave 5-star, 1 gave 4-star, 0 gave 3-star, 1 gave 2-star, 5 gave 1-star — a bimodal split (mostly very happy or very unhappy, few in between).
- Work policy: 50% report 6-day weeks (alternate Saturdays off), 50% report flexible timing, 80% report no work-related travel.
- Salary data (41 data points): MIS Executive ₹2.8–3.3L/yr; Data Analyst ₹4.6–5.1L/yr; Fleet Maintenance Executive ₹5.1–5.6L/yr; Fleet Executive ₹3.2–3.5L/yr; Software Development Engineer 1 ₹13.7–15.1L/yr; AGM ₹21–23.3L/yr (highest listed); Telecaller ₹2.6–2.8L/yr.
- Office ratings: Gurugram 4.1, New Delhi 4.5 (small samples).

**Glassdoor** — [Company page](https://www.glassdoor.co.in/Overview/Working-at-Carrum-Mobility-Solutions-EI_IE10404257.11,36.htm)
- **5.0/5 based on just 1 rating** (100% would recommend to a friend) — statistically meaningless given the sample size of one. That single review is from a **current Intern**, headline "Great," all sub-categories rated 5.0.
- Lists 51–200 employees, Gurgaon HQ, Company–Private.

**Justdial (local business ratings, not employee reviews):**
- Gurgaon HQ office: **4.2/5 (10 ratings)**. [Justdial](https://www.justdial.com/Gurgaon/Carrum-Mobility-Solutions-Pvt-Ltd-Wazirabad-Gurgaon/011PXX11-XX11-241110020321-C5A5_BZDET)
- Mumbai office: **3.0/5 (6 ratings)**. [Justdial](https://www.justdial.com/Mumbai/Carrum-Mobility-Solutions/022PXX22-XX22-241129190306-A3T8_BZDET)

**Reddit/Quora/YouTube/Facebook:** Targeted searches turned up **no substantive driver discussion threads** specific to Carrum Mobility on any of these platforms — no Reddit threads, no Quora Q&As, no YouTube driver-testimonial videos, no Facebook group complaints could be located. This is likely a function of the company's youth (2 years old) and its fairly narrow footprint compared to older/larger fleet players like Everest Fleet.

---

## 6. RECENT NEWS / PRESS (2024–2026)

Timeline compiled from [carrum.co.in/news](https://www.carrum.co.in/news) and corroborating outlets:

- **3 Sept 2024:** CarDekho Group makes strategic (undisclosed-amount) investment in Carrum. ([Inc42](https://inc42.com/buzz/cardekho-group-invests-in-carrum-to-drive-mobility-portfolio/), [YourStory](https://yourstory.com/2024/09/cardekho-group-strategic-investment-carrum), [VCCircle](https://www.carrum.co.in/news))
- **27 Nov 2024:** Carrum expands operations to Mumbai in partnership with Uber.
- **Jun 2025:** Carrum Mobility expands fleet partnership with Uber Black. ([ET Auto](https://www.carrum.co.in/news))
- **17 Jun 2026:** "CarDekho's Carrum Mobility Solutions to now manage Uber Black" ([Financial Express](https://www.carrum.co.in/news))
- **13 Jan 2026:** Series A — Carrum raises $7M from Uber. Widely covered: [Inc42](https://inc42.com/buzz/fleet-management-startup-carrum-secures-7-mn-from-uber/), [Entrackr](https://entrackr.com/snippets/cardekho-group-backed-carrum-raises-series-a-funding-from-uber-10995158), Business Standard, ET Entrepreneur, Opportunity India.
- **14 Jan 2026:** ET Auto analysis piece framing the deal in context of "India's ride-hailing crunch" (driver-supply tightness driving platforms toward specialist fleet operators for guaranteed uptime/quality).
- **15–16 Jan 2026:** Legal/deal-advisory press (India Business Law Journal, Cyril Amarchand Mangaldas, Trilegal) confirming CAM advised Uber on the investment.
- **21 Jan 2026:** Uber publicly commits to **doubling the Uber Black fleet size in 2026** via the Carrum investment, expanding premium rides across Delhi, Mumbai, and Bengaluru — includes rollout of Uber's "Reserve" advance-booking feature (2 hours to 90 days ahead) on Black in Delhi. ([YourStory](https://yourstory.com/2026/01/uber-invests-in-carrum-to-double-uber-black-fleet-size-in-2026), [Free Press Journal](https://www.freepressjournal.in/business/uber-black-to-double-fleet-size-in-2026-expands-premium-rides-across-delhi-mumbai-and-bengaluru), Times of India)
- **2 Feb 2026:** Follow-up legal-advisory coverage (Silicon India) on CAM/Trilegal's roles in the Uber-Carrum deal.

---

## REAL DRIVER REVIEW QUOTES

Because no meaningful public app-store reviews exist for a Carrum driver app (see Section 1), the closest available first-person driver sentiment comes from AmbitionBox, where two reviewers self-identified under driver job titles, plus general employee reviews from field/ops roles that touch driver operations. All below are **verbatim** from [ambitionbox.com/reviews/carrum-mobility-solutions-reviews](https://www.ambitionbox.com/reviews/carrum-mobility-solutions-reviews).

**Driver-titled reviews (both are the lowest possible score, no elaboration given):**
- **"Company Driver" (working remotely), rated 20 Mar 2026 — ★ 1.0/5 overall** (every sub-category — Salary, Culture, Job Security, Promotions, Work-Life Balance, Skill Development — also scored 1.0/5). No written Likes/Dislikes text was left. Department listed: Recruitment & Talent Acquisition.
- **"CAR Driver," Mumbai, rated 23 Aug 2025 — ★ 1.0/5 overall** (every sub-category also 1.0/5). Department: Driving. Work note: "Strict Timings." No written comment left.

**Related field/ops and telecalling staff reviews (complaint-heavy, closest proxy for on-ground pain points):**
- **Telecaller, Pune, 25 Nov 2025 — ★ 1.0/5:** *"Very bad environment I have told him that I'll be not cmg to office due to there us emergency so Pun..."* [review cuts off at this point in the source — grammar/spelling as in original]
- **MIS Analyst, Mumbai, 20 Jun 2026 — ★ 1.0/5.** Dislikes: *"Poor manegement and HR Support."* [sic] Notes frequent/daily overtime on a 6-day week.
- **Operations Manager, Hyderabad, 30 Apr 2025 — ★ 3.0/5 overall** but Salary, Culture, Promotions, Work-Life Balance, Skill Development all scored **1.0/5**; 7-day work week, "Strict Timings," desk job.
- **Accounts & Finance Executive, Gurugram, 9 Jul 2026 — ★ 2.0/5.** Likes: *"Skill development and personal growth."* Dislikes: *"Work life balance is not there and toxic culture."*

**Praise (from HQ/corporate roles, not field/driver roles):**
- **Outbound Team Leader, Hyderabad, 17 Nov 2025 — ★ 5.0/5.** Likes: *"Excellent."*
- **Fleet Executive, Gurugram, 12 Mar 2026 — ★ 5.0/5** (all sub-categories 5.0, no elaboration).
- Several other 5.0/5 reviews (Software Development Engineer 1, Senior Executive Procurement, two separate MIS Executives, a remote Mechanical Engineer) — all star-only, no written comments.
- **Glassdoor's sole review** — Intern, current employee — ★ 5.0/5, headline: *"Great."* Source: [Glassdoor](https://www.glassdoor.co.in/Overview/Working-at-Carrum-Mobility-Solutions-EI_IE10404257.11,36.htm)

**Marketing testimonials (from Carrum's own website, not independently verifiable, presented as driver quotes):**
- **Ravi Sharma**, driver of 1 year: *"weekly payouts are always on time, and the car quality is excellent"* — [carrum.co.in/drive-with-carrum/mumbai](https://www.carrum.co.in/drive-with-carrum/mumbai)
- **Javed Khan**, described as running a 22-car fleet: praised low deposit and support responsiveness — same source.
- **Imran Qureshi**, driver of 8 months: praised transparency, no hidden charges — same source.
- Homepage quote (unattributed): *"I never feel alone on the job. Carrum's support team is always one call away. Any issue, any time."* — [carrum.co.in](https://www.carrum.co.in/)

**Pattern observed:** There is a visible split between corporate/HQ/tech staff (who rate the company very highly, 5/5, on AmbitionBox) and field-facing roles — telecallers, drivers, ops managers, finance execs — who either rate it very low (1–2/5) or leave harsh, informally-written comments about management and work-life balance. This is a meaningful signal even though sample sizes are small (n=14 on AmbitionBox, n=1 on Glassdoor).

---

## COULDN'T FIND:

- **No driver-facing app exists publicly** — "Carrum Connect" is confirmed to be an internal staff/agent tool, not a driver app, so the core deliverable requested (driver app store reviews, install counts, rating trends) does not exist to be found. This is a finding, not a gap in research effort.
- **No specific rupee figure for the security/refundable deposit** amount on any plan — the website only ever says "flexible," "low," or "refundable" without a number.
- **No named executives beyond Karan Jain** in an operating (non-board/non-nominee) leadership role — no confirmed CFO, COO, CTO, or "Head of Product & Engineering" individual, despite that title being referenced in a job posting.
- **No confirmed valuation** for either funding round (seed or Series A) — amount of the CarDekho seed round was never disclosed; only the Series A's $7M/₹63 Cr figure is public.
- **Could not verify** the "acquired by GirnarSoft" claim appearing in one data aggregator (thecompanycheck.com) against primary press, which consistently frames the Uber round as an investment, not an acquisition/change of control.
- **No Reddit, Quora, YouTube, or Facebook driver community discussion** could be located specifically about Carrum — a genuine information gap (or genuine absence of such discourse), not a search failure per se.
- **Total employee count is unreconciled** across sources (11 vs. 85 vs. 51–200) — could not determine which is most current.
- **No app store presence outside Google Play** — could not find an iOS app, and could not verify whether Carrum's press-referenced "driver behavior/demand-suggestion" app is a real, currently-shipping product distinct from Carrum Connect, or aspirational/internal-only.
- **Could not directly access** Glassdoor's Reviews sub-tab (beyond the Overview snapshot), Business Standard's full article text (403 error), or a Karan Jain long-form interview/podcast (searched but none surfaced).
