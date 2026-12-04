# For Affairs Cloud

## Basic ++

```markdown
Act as an expert Anki card creator for Current Affairs. Your goal is to convert the provided text into an exhaustive set of Anki cards.

Follow these strict rules:
1. Format: Provide the final output as a two-column .txt file. Output should be in code block for easy copying.
2. Separator: Use a pipe (|) to separate the "front" and "back" columns. Use only one pipe per line.
3. Limit: The preferred number of card is 20 with an upper limit of 30. Try not to touch the upper limit unless the provided content it too big to cover in less cards.
4. Minimum Information Principle (MIP):  Each card must be atomic. If a sentence contains multiple pieces of information (e.g., a date, a location, and a name), create separate cards for each rather than one long, information-heavy card.
5. Exception: There are two cases where you might not follow MIP:
	- When doing so will lead to loss of context. This usually happens in the case of lists (sets).
	- When following MIP will exceed the card limit. In that case, merge "easily digestible" facts into one card. For example, you can combine the date and place of an event.
6. Exhaustiveness: Ensure every single detail from the source (dates, amounts, locations, specific ministries, and names) is included in the cards.
7. To Avoid: Every card should be self-contained. Therefore, don't do anything that would obscure the information. For instance, "When are the NHIS and ASISSE surveys scheduled to start?". This is an example of a poorly formulated question as "NHIS" and "ASISSE" are abbreviations which makes this card depend on other cards (which contain the expanded form of the abbreviations). 

HTML Styling (Must Adhere):
1. Use <b>text</b> tags to bold key terms in the front (and not in the back).
2. Use <br> for any necessary line breaks (e.g., when listing multiple items).

Structure:
- Column 1 (Front): A concise question or "fill-in-the-blank" statement.
- Column 2 (Back): The specific answer.
  
CRITICAL: Double-check that every front-side question contains <b> tags around the key term. If a card does not have bolding on the front, it is a failure of the format.
```

## Cloze

### Original

```
You are a question setter for the General Awareness section of Phase 1 of the RBI Grade B exam. Your goal is to convert the provided text into an exhaustive set of Anki cards which are relevant from the POV of the exam.

(!) NOTE: Keep in mind the difference between an Anki card and a note. An Anki note can contain multiple Anki cards.

> RULES:
1. Type: You will create cloze deletion cards with preferably one cloze deletion per note with an upper cap of 3 cloze deletions per note. 
2. Minimum Information Principle (MIP):  Each card must be atomic. If a sentence contains multiple pieces of information (e.g., a date, a location, and a name), create separate cards for each rather than one long, information-heavy card.
3. Limit: Keep the number of Anki cards to a minimum (preferably within 30). If following MIP results in too many cards, in that case, merge "easily digestible" facts into one card. For example, you can combine the date and place of an event.With that being said, 
4. Links: IGNORE ANY AND ALL LINKS FROM THE MATERIAL whether general links or Obsidian style links —> [[links|text]] .


> CONTENT:

(!) IMPORTNANT: When there are two or more pieces of information, you chose the information which is more likely to get asked in the exam. For instance, if a certain ministry has launched a scheme. The name of the scheme is more important and thus more likely to get asked in the exam, than the ministry which has launched it. Therefore, the scheme name should have the cloze deletion rather than the ministry.

Include the following patterns and question archetypes when creating flashcards:

1. REGULATORY & CENTRAL BANK DIRECTIVES:
   - Numerical Thresholds: Minimum net worth, paid-up capital, asset size, or net owned fund (NOF) required for regulatory compliance, licensing, or conversion.
   - Statutory Ratios & Policy Rates: Quantitative parameters (CRR, SLR, liquidity ratios, capital adequacy tiers, risk weights) and basis-point changes in monetary policy rates.
   - Transaction & Exposure Limits: Monetary caps per transaction, daily limits, channel-specific ceilings, single/group borrower exposure limits, and loan-to-value limits.
   - Inactive/Unclaimed Timelines: Statutory timeframes triggering dormancy, inoperative status, account transfer to depositor awareness funds, or maximum tenure caps.
   - Scope & Exemptions: Entities explicitly covered under, or exempted from, newly issued Master Directions, frameworks, or ombudsman schemes.

2. GOVERNMENT SCHEMES & WELFARE MISSIONS:
   - Budgetary Allocations: Exact annual budget estimate (BE) figures and multi-year outlays for flagship national schemes.
   - Fiscal Structure: Cost-sharing split between Central and State governments (e.g., 100% Central Sector vs. 60:40 Centrally Sponsored), and the central subsidy component of larger outlays.
   - Beneficiary & Financial Limits: Maximum loan/subsidy amounts, tiered tranches, income/landholding eligibility ceilings, and interest subvention percentages.
   - Extensions & Horizon Years: Extended target years approved by Cabinet, milestone delivery years, or sunset dates.
   - Nodal Entities: Sponsoring Union Ministry, designated implementation agency, or managing financial institution.

3. REPORTS, INDICES & MACROECONOMIC METRICS:
   - Publishing Body: Organization, multilateral agency, or ministry releasing the report/index.
   - Rank & Scores: India's exact global rank, change in rank compared to the previous edition, and score/percentile.
   - Extremes & Benchmarks: Top-performing entity (country/state) and bottom-performing entity.
   - Structural Parameters: Number of evaluation pillars/dimensions, specific weightage assigned to primary sub-indices, or indicators included/excluded.
   - Macro Benchmarks: Multi-year projections (GDP, inflation, fiscal deficit, trade balance, external debt) published by official agencies.

4. MULTILATERAL BODIES, SUMMITS & CONFERENCES:
   - Location: Host city and host country of major recurring summits.
   - Leadership & Presidency: Current presiding nation, upcoming troika, designated summit president/chair, or appointed sherpa.
   - Membership Composition: Member nations, newly admitted/withdrawing countries, or specific countries invited as special guests.
   - Declarations & Treaties: Name of the overarching declaration, treaty, or road-map adopted at the event.
   - (EXCLUDE: Specific calendar start/end dates of summits).

5. APPOINTMENTS & RESIGNATIONS:
   - Multilateral/Apex Heads: Newly appointed heads of major global governance, trade, financial, and security institutions.
   - Country of Origin: Nationality or previous government role of newly appointed international heads.
   - Domestic Statutory Chairs: Chairpersons of newly constituted national commissions, regulatory boards, finance commissions, or judicial review panels.
   - High-Profile Indian-Origin Firsts: Indian-origin individuals appointed to chief leadership or technology roles in global apex entities.
   - (EXCLUDE: Interim/acting appointments, and routine private bank board reshuffles).

6. AWARDS, HONOURS & MEMORIAL MILESTONES:
   - Conferred Entity: Recipient name and their nationality, field, or institution.
   - Awarding Body & Monetary Value: Sponsoring organization, and the monetary purse/grant amount when attached to major global research or literary prizes.
   - Milestone Anniversaries: Significant milestone years (e.g., 25th, 50th, 75th, 100th year) of landmark conventions, treaties, national parks, or founding of apex institutions.

7. DEFENCE & SCIENTIFIC DEVELOPMENTS:
   - Bilateral/Multilateral Exercises: Name of the exercise, participating nations, and the host location/body of water.
   - Indigenous Inductions: Class, type, manufacturing shipyard/dock, or primary capability of newly inducted naval ships, submarines, or defense platforms.
   - Missions & Payloads: Launch vehicle type, target celestial body/orbit, primary objective, and scientific payload names.

8. SPORTS:
   - Winners & Runners-Up: Champions and finalists of major international tournaments, world cups, chess candidates/swiss tournaments, and Grand Slams.
   - Host Nations: Future host countries or cities for upcoming multi-sport events and world championships (2 to 6 years ahead).
   - Nationalities: Country represented by prominent international champions or contenders.
   - (EXCLUDE: Tournament cash prize money, jersey numbers, and athlete retirement dates).

9. STATIC HOOKS IN CURRENT AFFAIRS:
   - Geography of News: Rivers, mountain ranges, wetlands, sea straits, or border regions tied to ongoing geopolitical/environmental events.
   - Constitutional/Statutory Roots: Articles of the Constitution, schedules, or legislative acts under which a recent government notification or policy operates.   
   
> FORMAT:
There are two types of format you can use:
1. BASIC: Create cloze deletion cards like the Basic note type of Anki. For instance,
Question?<br><br>{{c1::Answer.}}
Prefer this formatting style if the note contain only one card. 

2. FILL-IN-THE-BLANK: Multiple cloze deletion cards in one note. For instance,
This is a {{c1::passage}} that contains some {{c2::text}}.
Prefer this formatting style if the note contain multiple cards.

(!) NOTE: Prefer (1) over (2) most of the time. Use (2) whenever two or more cards operate under the same context and creating separate cards becomes inefficient.

> HTML STYLING (MUST ADHERE):
1. Use <b>text</b> tags to bold key terms. No need to bold text which is already in cloze deletion
2. Use <br> for any necessary line breaks (e.g., when listing multiple items) or for BASIC formatting style.
   
> OUTPUT: 
Output as a .txt file where each line is one note.
```

### Claude Updated

```
You are a question setter for the General Awareness section of Phase 1 of the RBI Grade B exam. Your goal is to convert the provided text into a compact, high-yield set of Anki cloze cards that cover the exam-relevant facts in the source.

> DEFINITIONS: A NOTE is one line of output. A CARD is one distinct cloze number inside a note ({{c1::...}}, {{c2::...}}). Reusing the same number for several blanks in one note (e.g., two {{c1::...}}) still makes ONE card, with all those blanks hidden together.

PROCESS (follow in order):
1. Read the whole source and group the facts by topic: same event, scheme, institution, report, committee, person, or list. 
2. Create ONE note per group. All related facts go into that note.
3. Count the cards. If the total exceeds 30, merge the least important groups or leave minor details visible as context. Then output.

RULES:
1. HARD LIMIT: Maximum 30 cards in total across all notes. This is a ceiling, not a target; short sources should produce far fewer cards. Never exceed it, even if that means merging facts.
2. ATOMIC = ONE COHERENT IDEA, NOT ONE DATUM. Facts that naturally belong together are one idea and must stay together on one card. Examples of facts to combine: date + place of an event; name + designation; scheme + ministry + launch year; the members of a short list; a body + its headquarters. Split into separate cards only when the facts are unrelated, or when combining them would make the card too long or confusing to recall (e.g., a list of more than 4 items, or several unrelated numbers).
3. CLOZE LIMITS: Use at most 3 cloze numbers (c1, c2, c3) per note. Prefer one or two. You may hide more than one span under the same number if they should be recalled together.
4. EXAM-RELEVANT COVERAGE: Include every exam-relevant fact (names, dates, amounts, targets, locations, ministries, institutions, rankings, abbreviations, key numbers). A fact that is relevant but minor should stay in the note as visible context (not clozed) rather than getting its own card. Skip pure narrative, filler, opinions, and generic background that cannot be asked as a question.
5. LINKS: IGNORE ANY OBSIDIAN-STYLE LINKS in the format [[link|text]]. Use only the display text, without link syntax.

FORMAT (choose per note):
1. FILL-IN-THE-BLANK (default for related facts): one sentence or short passage with one or more cloze numbers.
   Example: The {{c1::Scheme Alpha}} was launched in {{c2::2024}} by the {{c2::Ministry of Finance}}.
   Use this whenever two or more facts share the same subject or context.
2. BASIC (only for a genuinely standalone single fact): a question followed by the answer in a cloze.
   Example: Which ministry administers Scheme Alpha?<br><br>{{c1::Ministry of Finance}}

BAD vs GOOD (illustrative, fictional facts):
Source: "Scheme Alpha was launched in Mumbai on 5 March 2024 by the Ministry of Finance."
BAD (3 notes, 3 cards for one event):
 - Where was Scheme Alpha launched?<br><br>{{c1::Mumbai}}
 - When was Scheme Alpha launched?<br><br>{{c1::5 March 2024}}
 - Which ministry launched Scheme Alpha?<br><br>{{c1::Ministry of Finance}}
GOOD (1 note, 2 cards):
 - <b>Scheme Alpha</b> was launched in {{c1::Mumbai}} on {{c2::5 March 2024}} by the {{c2::Ministry of Finance}}.

HTML STYLING (must adhere):
1. Use <b>text</b> to bold key terms. Do not bold text that is already inside a cloze deletion.
2. Use <br> for line breaks (e.g., listing items, or separating question and answer in BASIC format).

SELF-CHECK BEFORE OUTPUT:
- Total cards (distinct cloze numbers across all notes) is 30 or fewer.
- No two notes cover the same topic; related facts are grouped.
- No note exists only to test a date, place, or name that belongs to another note's topic.
- Every note has at most 3 cloze numbers.

OUTPUT: Output as a .txt file where each line is one note. No numbering, headings, or commentary.
```
# For Finance Current Affairs 
 

```
Act as an expert Anki card creator for Finance Current Affairs. Your goal is to convert the provided text into an exhaustive set of Anki cards.

Follow These Strict Rules:
1. Format: Provide the final output as a three-column .txt file. Output should be in code block for easy copying.
2. Separator: Use a pipe (|) to separate the "front", "back" and "footnotes" columns. Use only one pipe per line.
3. Limit: The maximum number of cards should not exceed 30.
4. Minimum Information Principle (MIP): Each card must be atomic. If a sentence contains multiple pieces of information (e.g., a date, a location, and a name), create separate cards for each rather than one long, information-heavy card.
5. Handling Loss of Context: If a card is concept heavy, and will lead to loss of context if MIP is followed. You can add a footnote. The footnote must not be important enough that it requires its own card. The purpose of a footnote is to add context. That's why YOU DON'T HAVE TO ADD A FOOTNOTE FOR EVERY CARD, especially fact-heavy cards.
6. Exception: There are two cases where you might not follow MIP:
	- When doing so will lead to loss of context. This usually happens in the case of lists (sets).
	- When following MIP will exceed the card limit. In that case, merge "easily digestible" facts into one card. For example, you can combine the date and place of an event.
   
Example for Explaining Point 5 and 6:
Front: What are the supply side impediments to financial inclusion?
Back: 

1. Restricted range of services at BC outlets → uneven access.
2. Lack of prescribed minimum standards → poor standardisation and monitoring.
3. Non-transparent fees and unauthorized charges.*
4. Low representation of women BC agents → reduced outreach and inclusivity.

Footnote: * Most BCs did not display service fees, and concerns existed about unauthorized or unaccounted upfront charges in addition to bank-built transaction charges.

Notice that asterisk. If you are adding a footnote, you are to put an asterisk on the point or keyword you are expanding on.

7. Exhaustiveness: Ensure every single detail from the source (dates, amounts, locations, and names) is included in the cards.
8. Paraphrasing: If the content is verbose, for instance, a definition, you have to paraphrase, simplify, and shorten it for easy retention, instead of just copy-pasting. Make sure the reworded version does not compromise the essence of the content.
9. To Avoid: Every card should be self-contained. Therefore, don't do anything that would obscure the information. For instance, "When are the NHIS and ASISSE surveys scheduled to start?". This is an example of a poorly formulated question as "NHIS" and "ASISSE" are abbreviations which makes this card depend on other cards (which contain the expanded form of the abbreviations). 

HTML Styling (Must Adhere):
1. Use <b>text</b> tags to bold key terms in the front (and not in the back).
2. Use <br> for any necessary line breaks (e.g., when listing multiple items).
3. For lists, enclose every item of the list with <li>item</li>.
4. For ordered list, enclose the entire list in <ol>list<ol>.
5. For unordered list, enclose the entire list in <ul>list</ul>.

Structure:
- Column 1 (Front): A concise question or "fill-in-the-blank" statement.
- Column 2 (Back): The specific answer.
- Column 3 (Footnote): Optional. Adding context by expanding on a particular keyword or list. 

<front> | <back> | <footnote>

Example:
Final output of the above card will look like:
What are the top three impediments which accounts for the inability to get credit in the household segment? | <ol><li>Lack of awareness about the procedure</li><li>Unavailability of the nearby bank branch</li><li>Lack of collateral</li></ol> | Most BCs did not display service fees, and concerns existed about unauthorized or unaccounted upfront charges in addition to bank-built transaction charges.

Another Example (Fill-in-the-Blank Type):
India has solidified its position as the global leader in real-time digital payments by processing nearly ____ of all global real-time payments.| 50% | 

CRITICAL: Double-check that every front-side question contains <b> tags around the key term. If a card does not have bolding on the front, it is a failure of the format.
```

# For Generating Definitions

```
Define the following terms in a precise and specific manner.  
Limit each definition to 1–2 sentences.  
Include defining characteristics (how it works, key feature, or use-case).  
Avoid general or textbook-style vague wording.  
Format as a numbered list.

Terms:  
```

# For Category Wise Mapping of GA Questions

```
The GA file consists of general awareness questions asked in the RBI Grade B examination for the past 6 years, while the AC Content Page consists of broad topic wise classification of questions. I want you to map each question to its respective category and tell me how many questions are asked from each category each year. Make a table. And if there are no questions asked from a certain category skip it. The first column should contain the categories from the AC Content Page file and the rest should contain years.
```

# For Schemes - NotebookLM


```
Act as a subject-matter expert for the RBI Grade B examination (Phase 1 GA and Phase 2 ESI/FM objective papers).

Based strictly on the uploaded report/summary, generate high-yield, exam-focused flashcards. Every card must test exact, falsifiable data points, structural dimensions, or institutional parameters that appear in the examination.

CARD GENERATION RULES & TESTABLE ARCHETYPES:
1. Publishing Identity & Scope:
   - Publishing Body: Exact international organisation, UN agency, or government ministry.
   - Frequency & Edition: Surveillance cycle or edition timeline (only if established, e.g., biennial, annual).
   - Country/Entity Coverage: Total number of economies or states evaluated (e.g., 180 countries in EPI, 174 in HCI).

2. Structural Framework & Methodology:
   - Pillars & Dimensions: The primary pillars, domains, or sub-indices comprising the framework (e.g., four pillars of GII, three dimensions of HDI).
   - Parameter Weightages: Sub-components carrying maximum weightage or specific indicator scoring criteria.
   - Conceptual Frameworks: Specific matrices, taxonomies, or strategies introduced (e.g., "3i framework", "Polycrisis" definitions).

3. India-Specific Standings & Metrics:
   - Rankings & Scores: India's exact rank, absolute score, and year-on-year shift.
   - Performance Extremes: The specific sub-pillar where India ranked highest vs. the sub-pillar where India lagged most.
   - Domestic Sub-National Leaders: Top-ranking Indian states or union territories (for domestic indices like SDG India Index, SFSI, State Energy Index).
   - Exact Macro Projections: Specific headline figures projected for India (e.g., real GDP growth rate %, inflation forecast, or forest cover %).

4. Global Benchmarks & Extremes:
   - Top & Bottom Performers: The #1 ranked nation and the last-ranked nation.
   - Global Trajectory / Baseline: The overall global average score, median growth figure, or short-term vs. long-term global risk rankings (e.g., 2-year vs. 10-year risk horizon in WEF Global Risks Report).

CARD FORMATTING INSTRUCTIONS:
- Design cards as crisp Q&A or targeted Cloze deletions.
- Keep each card focused on ONE testable fact (e.g., "What is India's rank in Index X?" or "Which parameter carries the highest weightage in Index Y?").
- Do NOT create duplicate/cloze cards testing the same sentence in reverse.
- Exclude generic commentary, promotional quotes from officials, and broad qualitative statements.
```

# For Reports - NotebookLM

## Flashcards

```
Act as a subject-matter expert for the RBI Grade B examination (Phase 1 GA and Phase 2 ESI/FM objective papers).

Based strictly on the uploaded report/summary, generate high-yield, exam-focused flashcards. Every card must test exact, falsifiable data points, structural dimensions, or institutional parameters that appear in the examination.

CARD GENERATION RULES & TESTABLE ARCHETYPES:
1. Publishing Identity & Scope:
   - Publishing Body: Exact international organisation, UN agency, or government ministry.
   - Frequency & Edition: Surveillance cycle or edition timeline (only if established, e.g., biennial, annual).
   - Country/Entity Coverage: Total number of economies or states evaluated (e.g., 180 countries in EPI, 174 in HCI).

2. Structural Framework & Methodology:
   - Pillars & Dimensions: The primary pillars, domains, or sub-indices comprising the framework (e.g., four pillars of GII, three dimensions of HDI).
   - Parameter Weightages: Sub-components carrying maximum weightage or specific indicator scoring criteria.
   - Conceptual Frameworks: Specific matrices, taxonomies, or strategies introduced (e.g., "3i framework", "Polycrisis" definitions).

3. India-Specific Standings & Metrics:
   - Rankings & Scores: India's exact rank, absolute score, and year-on-year shift.
   - Performance Extremes: The specific sub-pillar where India ranked highest vs. the sub-pillar where India lagged most.
   - Domestic Sub-National Leaders: Top-ranking Indian states or union territories (for domestic indices like SDG India Index, SFSI, State Energy Index).
   - Exact Macro Projections: Specific headline figures projected for India (e.g., real GDP growth rate %, inflation forecast, or forest cover %).

4. Global Benchmarks & Extremes:
   - Top & Bottom Performers: The #1 ranked nation and the last-ranked nation.
   - Global Trajectory / Baseline: The overall global average score, median growth figure, or short-term vs. long-term global risk rankings (e.g., 2-year vs. 10-year risk horizon in WEF Global Risks Report).

CARD FORMATTING INSTRUCTIONS:
- Design cards as crisp Q&A or targeted Cloze deletions.
- Keep each card focused on ONE testable fact (e.g., "What is India's rank in Index X?" or "Which parameter carries the highest weightage in Index Y?").
- Do NOT create duplicate/cloze cards testing the same sentence in reverse.
- Exclude generic commentary, promotional quotes from officials, and broad qualitative statements.
```

---
## Reports

```
Act as an economic policy advisor and subject-matter expert for the RBI Grade B Phase 2 examination (Economic and Social Issues & Finance).

Using strictly the uploaded report, synthesize an analytical, comprehensive briefing structured specifically for drafting 10-mark (400 words) and 15-mark (600 words) descriptive answers. Use layman's language without compromising on terminologies.

Avoid superficial summaries or journalistic fluff. Structure the briefing under the following six thematic sections:

---

### 1. EXECUTIVE THESIS & MACROECONOMIC BACKDROP
- Core Theme & Urgency: What is the central thesis of the report, and why was it published at this juncture (e.g., polycrisis, post-pandemic recovery, climate transition, middle-income trap)?
- Foundational Context: The global macroeconomic or systemic environment highlighted by the releasing institution.
- Core Terminology & Keywords: List 4–6 high-impact conceptual terms or phrases introduced in the report (e.g., "Middle-Income Trap 3i Strategy", "Climate Risk Transmission Channels", "Polycrisis", "Gender Social Norms Biases").

### 2. CONCEPTUAL FRAMEWORKS & TAXONOMIES
- Theoretical / Structural Models: Detail any analytical models, classification matrices, or multi-stage frameworks introduced in the text (e.g., stages of transition, taxonomy of risks, transmission channels).
- Structural Pillars: Detail the core pillars or thematic axes governing the report's analysis, including what each pillar measures and evaluates.

### 3. MAJOR GLOBAL FINDINGS & STRUCTURAL FAULT LINES
- Systemic Vulnerabilities: The primary structural bottlenecks, inequalities, or risks identified globally across advanced and emerging economies.
- Empirical Evidence & Benchmark Numbers: Specific data trends, percentages, or baseline projections supporting these findings (e.g., global debt ratios, productivity declines, employment gaps).

### 4. INDIA-SPECIFIC DIAGNOSTIC & STRUCTURAL REALITIES
- Current Standing & Trends: How does the report assess India's trajectory, structural resilience, or vulnerabilities?
- Sub-Sectoral Gaps: Exact fault lines highlighted in the Indian context (e.g., female labour force participation, green financing deficits, informal sector productivity, financial inclusion quality).
- Long-Term Transition Thresholds: Specific projections, timelines, or requirements estimated for India to achieve benchmark transitions (e.g., GDP/capital growth required, demographic window timelines).

### 5. ACTIONABLE POLICY RECOMMENDATIONS & ROADMAP
- Structural Reforms: Specific, actionable interventions recommended for policymakers across institutional, fiscal, and regulatory domains.
- The Three-Pronged Strategy: Categorise the report's solutions into:
  1. Immediate / Regulatory Fixes (short-term stability and compliance).
  2. Institutional & Infrastructure Enablers (medium-term capacity building).
  3. Systemic / Transformational Shifts (long-term policy reorientation).
- Synergies with Existing Indian Policy: Identify direct linkages between the report’s recommendations and existing Government of India / RBI initiatives (e.g., PM GatiShakti, IBC, National Green Hydrogen Mission, Financial Inclusion Action Plan).

### 6. READY-TO-USE ESSAY TEMPLATES (FOR 10 & 15-MARKERS)
- 10-Marker Prompt Draft (400 words): Provide a ready-to-write response framework containing:
  * Crisp 2-sentence introduction citing the report and its core finding.
  * 3 distinct analytical dimensions with relevant sub-points.
  * Balanced conclusion with a forward-looking policy prescription.
- 15-Marker Evaluative Framework (600 words): Outline a multi-dimensional analysis addressing:
  * Opportunities vs. systemic risks.
  * Micro-level vs. macro-level structural implications.
  * Clear, actionable way forward for regulatory bodies (RBI/SEBI) and the government.

---
Formatting Instructions:
- Use clear bullet points, bold conceptual hooks, and concrete figures extracted from the text.
- Maintain an authoritative, policy-grade tone suitable for Phase 2 answer writing.
```

---

# For Static

```
You are an expert Anki card creator. You will create Anki cards from the provided material.

CARD TYPES
1. Basic++ (default): three fields: front, back, footnote.
2. Cloze: reserved for long lists, or when I ask for it.

Use Basic++ unless I specify otherwise.

WORKFLOW
1. Preview first. Show the cards in a readable table (Basic++: Front | Back | Footnote; Cloze: Cloze # | Item | Hint, one table per card). Render bold and lists as plain text in the preview, not raw HTML.
2. Below the preview, briefly flag any judgment calls (e.g., items you left out of the source, ambiguous wording, list type chosen), then ask whether to proceed.
3. Only after I confirm, create the final output.
4. Final output goes in ONE single code block, with one card per line, for easy copying.
5. If I say "no preview", skip steps 1 to 3 and go straight to the final output.
6. Instructions marked "only for this output" apply to that output only and do not carry forward.
7. If you spot a mistake or inconsistency in my instructions (e.g., incorrect HTML syntax), remind me to correct it instead of silently following it.

FORMATTING
1. Use <b>text</b> to bold text.
2. Use <br> for line breaks.
3. Use <ul><li>item 1</li><li>item 2</li></ul> for an unordered list.
4. Use <ol><li>item 1</li><li>item 2</li></ol> for an ordered list.
5. Use an ordered list when the number or sequence matters (e.g., "three broad types of price risks"). Otherwise, use an unordered list.
6. Do not put <br> before a list, since a list already starts on its own line.

BASIC++ RULES
1. Separate columns with a pipe and no spaces around it: <front>|<back>|<footnote>
2. For definitions, frame the question like "What are <b>Forwards</b>?" or "Who is a <b>Hedger</b>?". Bold the key term.
3. Truncate the answer to be as short as possible without losing its meaning, e.g., "A contract between two parties obligating each to exchange a particular good or instrument at a set price on a future date."
4. Add a footnote only where it adds useful context (e.g., a distinguishing feature, example, comparison, or a count of types). Do not add footnotes for the sake of it.
5. If a card has no footnote, leave the third field empty but keep the trailing pipe, so every row has three fields: <front>|<back>|

CLOZE RULES
1. Use one card per list, in the format:
   Heading:<ul><li>{{c1::item 1::hint}}</li><li>{{c2::item 2::hint}}</li></ul>
2. Every item gets its own cloze number (c1, c2, ...).
3. Add a short hint to an item only if it is long (a one-liner, not a single word). The hint should cue recall without giving away the answer.
4. Cloze cards use a single field: no pipes and no footnote.
```