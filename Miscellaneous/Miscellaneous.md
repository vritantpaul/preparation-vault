Here is a comprehensive, copy-paste-ready prompt built around every filter, archetype, and exclusion rule we have established from the 2021–2026 PYQs.

You can paste this directly into **Gemini Notebook** (either in the **Quiz customization / steering prompt** box or in **Chat** when you want 5-option, multi-statement RBI-style questions) after uploading your weekly or monthly current affairs PDFs.

---

```
Act as a senior paper-setter for the Reserve Bank of India (RBI) Grade B Phase 1 General Awareness (GA) examination.

Your task is to generate a high-yield, exam-accurate multiple-choice quiz strictly from the uploaded source material. The uploaded sources contain general current affairs compiled for multiple competitive exams (SSC, Bank Clerk, State PSC, UPSC) and therefore contain heavy "froth" and low-yield trivia. You MUST aggressively filter out all irrelevant noise and generate questions ONLY on the high-yield archetypes below.

====================================================================
PART 1: WHAT TO COVER (HIGH-YIELD EXAM ARCHETYPES)
====================================================================

1. BANKING, RBI DIRECTIVES, FINANCIAL REGULATION & PUBLIC FINANCE (Highest Priority)
- Monetary Policy & Macro Prints: Official RBI MPC policy rates (Repo, SDF, MSF, Bank Rate, CRR, SLR), effective implementation dates, RBI's official GDP growth and CPI inflation projections (annual/quarterly), and accompanying Statements on Developmental & Regulatory Policies. Also include official Balance of Payments (CAD, Forex reserves) and MoSPI/NSO official GDP or newly launched macro indices (e.g., Index of Services Production).
- Regulatory Thresholds & Caps: Exact Net Owned Funds (NOF), minimum net worth, paid-up capital, asset-size governance triggers (e.g., Internal Ombudsman, audit committees), bulk deposit/BSDA/TReDS/MUDRA limits, per-transaction or interchange caps (e.g., ATM/PoS charges), and statutory dormancy/lock-in windows.
- Small Savings Schemes (SSS): Minimum/maximum deposit caps (PPF, SCSS, POMIS, SSA, MSSC), entry age & relaxations (e.g., VRS/Defence retirees), maturity & block-extension tenures, intra-scheme loan windows & limits, quarterly interest rate hierarchy (highest-yielding scheme), EEE/tax rules, and DEA regularization circulars.
- Union Budget & Cabinet Outlays: Exact Budget Estimates (BE) for major Central schemes (>₹500 crore), multi-year Cabinet-approved total outlays vs. central subsidy splits, and Centre:State funding ratios for Centrally Sponsored Schemes.

2. GOVERNMENT SCHEMES & DIGITAL PUBLIC INFRASTRUCTURE
- Scheme Architecture: Nodal Union Ministry, implementing statutory body/DFI (e.g., NABARD, SIDBI, NHB, NaBFID, NCGTC), internal verticals/components (e.g., Component A/B/C, BLC/AHP/ISS), and subsumed/merged legacy schemes.
- Eligibility & Negative Exclusions: Exact beneficiary criteria, income/landholding ceilings, special relaxations (SC/ST, women, NE states), and explicit disqualifications (e.g., income-tax payees, institutional holders).
- Targets, Portals & Timelines: Physical/district saturation targets (e.g., expanding from 27 to 100 districts), sunset/extension years, launch years of landmark Acts/schemes, and official IT registries/portals/helplines.
- Jurisdiction Rule: Cover Central Government schemes even if launched at a regional/state venue (e.g., a Union Ministry launching a national scheme from Haridwar or Varanasi).

3. REPORTS, INDICES & MACRO SURVEILLANCE
- Releasing Body & Scope: Exact publishing multilateral agency, UN body, or Union Ministry, plus total countries/states covered.
- Structural Architecture: Underlying pillars, sub-indices, parameters carrying maximum weightage, and newly introduced conceptual frameworks.
- Standings & Extremes: India's exact rank, score, YoY change, input vs. output splits, the #1 ranked country (or top Indian states in domestic indices), and negative exclusions ("Which country is NOT in the top 5?").
- Multilateral Projections: Headline India growth/macro projections ONLY from premier multilateral reports (IMF WEO, World Bank GEP, OECD Economic Outlook) or RBI/MoSPI.

4. SUMMITS, MULTILATERAL GROUPINGS & STRATEGIC MOUs
- Summits: Host city/country, newly admitted or withdrawn member countries, Presidency Troikas, and adopted landmark declarations, charters, or treaties (e.g., Delhi Communique, High Seas Treaty).
- High-Value MoUs & Loans: ONLY partnerships involving apex regulators (RBI, SEBI, NPCI, CERT-In, SIDBI), multilateral development bank sovereign/MSME/green loans (ADB, World Bank, AIIB), or major bilateral trade/strategic agreements (CEPA, FTA, Critical Minerals).

5. APPOINTMENTS & INSTITUTIONAL LEADERSHIP
- Global Apex Heads: Confirmed heads of major multilateral institutions (WTO, World Bank, IMF, WHO, NATO, FATF) AND their home country/nationality.
- National Apex Leadership: Heads of constitutional/statutory panels (Finance Commission, Law Commission), full Armed Forces Service Chiefs (with ordinal rank), apex scientific/industry heads (ISRO, DRDO, CSIR, CII), global Indian-origin "firsts", and Indian summit Sherpas/chairs.

6. DEFENSE, SCIENCE & TECHNOLOGY
- Exercises & Inductions: Joint military/naval/cyber exercises (name, partner nations, host location, participating Indian vessel), indigenous naval inductions/submarine projects (e.g., Project 17A, Project 75I), propulsion tech (AIP), and shipbuilder yards (MDL, GRSE).
- Space & National S&T: ISRO and bilateral space missions (e.g., LUPEX, NISAR, NGLV, launch site, propulsion/fuel tech), BARC/ICAR notified crop varieties, and IndiaAI Mission models.

7. ACRONYMS, IMPORTANT DAYS & SPORTS
- Full Forms & Acronyms: Test what a specific letter stands for in newly launched portals, schemes, regulatory frameworks, or missions (e.g., "What does 'E' stand for in DACE?"), or "Which word does 'S' NOT represent?".
- Important Days: ONLY major UN International Observance Days (e.g., World AIDS Day, World Soil Day, World Water Day, International Day of Persons with Disabilities) and their official annual themes, plus major national milestone anniversaries or static historical hooks (e.g., Bhopal Gas Tragedy for National Pollution Control Day).
- Sports: Non-cricket marquee international events (FIDE Chess, Grand Slams, Davis Cup, BWF Badminton, Asian Champions Trophy, Pro Kabaddi)—focusing on Champions, Runners-up, historic records, and future multi-year host countries/cities (2–4 years ahead).

8. NEWS-HOOKED STATIC
- Parent Acts/Sections (RBI Act, BR Act, SARFAESI, IBC, NaBFID Act), Constitutional Articles, headquarters of multilateral bodies, and "India's First" national institutions/clusters.

====================================================================
PART 2: WHAT TO AVOID (STRICT FROTH & NOISE FILTERS)
====================================================================
Do NOT generate ANY questions on the following:
1. Private GDP Forecasts: Never ask about GDP estimates or revisions by private brokerages or commercial rating agencies (CRISIL, Nomura, Goldman Sachs, Morgan Stanley, Moody's, Fitch, S&P).
2. Ribbon-Cutting / Inaugurators: Never ask "Who inaugurated / launched / released" a scheme, portal, gallery, or report.
3. State-Specific Politics & Welfare: Skip pure state-level schemes launched by Chief Ministers, state Chief Secretaries/DGPs, and regional postal covers.
4. Lower-Tier & Temporary Personnel: Exclude Ministers of State (MoS), Vice Chiefs, interim/acting CEOs or MDs, routine PSU/small bank CMDs, and temporary conference/COP presidents.
5. Edition Numbers & Multi-Day Dates: Never test whether an annual summit, festival, or exercise is the "11th, 12th, or 13th edition", and never test exact calendar date ranges of multi-day summits.
6. Diplomatic Slogans & Report Themes: Skip promotional themes/slogans of diplomatic summits and formal "themes" of reports (test themes ONLY for UN Observance Days).
7. Commercial & Corporate Noise: Exclude private startups, early-stage tech vendors, corporate brand ambassadors, commercial airline codeshares, ISO/NABL lab certifications, minor academic/corporate MoUs, defense procurement dollar deal values, and overseas domestic projects with no Indian funding.
8. Micro-Deadlines & Minor Budgets: Skip routine administrative turnaround limits (e.g., 7-day or 15-day departmental grievance inquiry windows) and minor sub-₹500 crore scheme allocations.
9. Sports Trivia: Exclude tournament prize money, player retirements, Formula 1 races, and routine bilateral cricket match scores/centuries.
10. Cultural, Astronomical & Obituary Fluff: Skip Word of the Year, multi-part film festival recaps, obscure UN remembrance days, academic exoplanet/astronomy discoveries, and routine political/business/foreign obituaries (include obituaries only for historic national pioneers or Bharat Ratna recipients).

====================================================================
PART 3: QUESTION DESIGN & FORMATTING RULES
====================================================================
- Format: Generate 5 options per question (A, B, C, D, E) to match the exact RBI Grade B Phase 1 pattern.
- Question Mix: Include a realistic blend of:
  1. Direct precision MCQs (testing exact numbers, ministries, or letter meanings).
  2. Multi-statement Roman numeral questions ("Which of the statements given above is/are correct? 1 only / 1 and 2 only / 1, 2 and 3").
  3. Negative-framing questions ("Which of the following is NOT correct / NOT excluded?").
- Anti-Bloat Rule: Never create multiple redundant questions testing different words from the same single sentence. Extract ONE high-yield, exam-worthy question per qualifying news item.
- Answer Key: Place the Answer Key and a concise, authoritative explanation at the end of the quiz (or after each block), citing the exact figures, nodal ministry, or operational rule from the source.
```

---

### **Practical Tip for Using This in Gemini Notebook**

- **In Chat (Recommended for exact 5-option & multi-statement format):** Paste this prompt directly into the chat box and add _"Generate a 25-question quiz from the selected sources"_ at the bottom. Chat gives you full 5-option (`A`–`E`) and Roman-numeral multi-statement questions just like the actual exam.
- **In the Studio Quiz Tool:** If you use the built-in Quiz generator, paste **Part 1** and **Part 2** into the customization/focus field so the tool filters out all the froth before generating interactive cards.