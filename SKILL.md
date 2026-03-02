---
name: company-fit-analyzer
description: >
  Use this skill to research companies and score them as potential clients, partners, or
  targets. Trigger whenever the user wants to qualify leads, evaluate a company, score a
  list, research prospects, or asks things like "is this a good fit", "research these leads",
  "score my CSV", "which companies should I prioritize", or "check if these companies need
  our services". Accepts company names, URLs, or a CSV file. Works for ANY business type —
  Claude interviews the user to build a fit profile before scoring. Uses Playwright MCP to
  discover company websites, deep-crawl them, and infer fit from indirect signals.

  Requires: Playwright MCP server connected.
compatibility: "Requires Playwright MCP server connected and active."
---

# Company Fit Analyzer Skill

Research and score companies as potential clients using deep web crawling + AI inference.
Generic and reusable — builds a custom fit profile by interviewing the user first,
then applies it consistently across all companies. Outputs fit score, reasoning,
decision maker LinkedIn profile, and personalized outreach (email + LinkedIn DM)
for every Hot and Warm company.

---

## How to Use

### Direct invocation
In Claude Code, type:
```
/company-fit-analyzer
```
Or describe what you want — Claude will trigger this skill automatically.

### Natural language triggers
- *"Score these companies for fit against my profile"*
- *"Is [Company Name] a good prospect for us?"*
- *"Research these leads and tell me which ones to prioritize"*
- *"Score my CSV of companies"*
- *"Which of these companies needs what we sell?"*

### What you'll need
- A list of company names, URLs, or a CSV file
- A description of your business and ideal customer (Claude will ask)
- An outreach template or talking points (optional — Claude can write from scratch)

> **Have a directory to scrape first?** Use `/leads-pipeline` instead —
> it scrapes the site and feeds the results directly into this scorer.

---

## STEP 0 — Check Playwright Tools

Confirm Playwright MCP tools are available (`browser_navigate` / `playwright_navigate` etc).
If none found: "Playwright MCP isn't connected — please enable it and restart Claude Code."

---

## STEP 1 — Build the Fit Profile (once per session)

If a profile was already built this session, skip this step and use it.

### 1a. Check for saved profile
Ask: "Do you have a saved profile to paste in, or should we build one now?"
If pasted: parse it, confirm it's understood, skip to Step 1c.

### 1b. Interview — ask all at once

> **I need to understand your business before scoring anything. Please answer:**
>
> 1. **Your name and what your business does** — who you are, what you sell, what problem it solves (2–3 sentences)
> 2. **Who is your ideal customer?** — industry, company type, size, geography
> 3. **What makes a company a GREAT fit?** — think about your best existing clients. What do they have in common? What pain do they share that you solve?
> 4. **What disqualifies a company?** — too big, wrong industry, already solved the problem, etc.

### 1c. Synthesize and confirm

Build a structured profile and show it for confirmation before doing anything:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
YOUR FIT PROFILE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Sender:     [Your name + title if given]
Business:   [What you sell + problem solved]
Target:     [Industry, type, size, geography]

GOOD FIT SIGNALS:
  • [Signal 1 — specific and observable or inferable]
  • [Signal 2]
  • [Signal 3]
  • [Signal 4]

DISQUALIFIERS:
  • [Disqualifier 1]
  • [Disqualifier 2]

INFERENCE NOTES:
  [For any signal not visible on websites: HOW to infer it from proxy signals]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Does this look right? Any corrections?
```

**If any signal isn't observable on a website**, ask:
> "What indirect signs would suggest a company has that problem? (e.g. team size, hiring patterns, tech stack, project types)"

### 1d. Save reminder
Tell the user: "Copy and save this profile block — paste it at the start of future sessions to skip this interview."

---

## STEP 2 — Collect Outreach Starting Point (once per session)

Ask this once before scoring any company:

> **For outreach messages (drafted for Hot & Warm only), what's your starting point?**
>
> - **Option A:** Paste your existing email and/or LinkedIn template — I'll personalize each for every company
> - **Option B:** Share a rough draft or talking points — I'll refine and adapt per company
> - **Option C:** I'll write both from scratch using what I find during research
>
> Which option? (And if A or B, paste your content now)

Store as `outreach_mode` and `outreach_base_content`. Do not ask again during the session.

---

## STEP 3 — Determine Run Mode

**Single company** — one name or URL → full report in conversation
**Batch** — CSV file or list of names → loop through all, append columns to CSV

For batch: confirm row count and estimated time (~3 min/company for full crawl).
Ask: "Resume a previous run, or start fresh?"

---

## STEP 4 — Quick Pass (for batches over 20 companies)

Before doing expensive deep crawls, do a rapid 30-second homepage-only pass to eliminate
obvious non-fits. This saves significant time on large lists.

For each company, visit homepage only and check for hard disqualifiers:
- Wrong industry entirely
- Enterprise (way too large)
- "We self-perform all work" explicitly stated
- Site is parked / company appears dissolved

Mark obvious **Pass** companies immediately with `Fit_Tier = Pass (Quick)` and move on.
Only deep-crawl the remaining companies.

Report before starting deep crawls:
> "Quick pass complete: eliminated N obvious non-fits. Deep-crawling remaining N companies (~X hours)."

---

## STEP 5 — Discover Company Website

Run for every company regardless of whether a name or URL was provided.

**If name only:**
```
Search: "[Company Name] [city if known]"
Search: "[Company Name] official website"
```

Evaluate results:
- ✅ Accept: company's own domain, LinkedIn company page
- ❌ Skip: Yelp, BBB, Clutch, Angi, Bloomberg, news articles, individual LinkedIn profiles

Navigate to the candidate URL. Screenshot. Confirm name + industry + location match.

**If no website found:** search LinkedIn directly.
**If still nothing:** mark `Crawl_Status = No Web Presence`, score = N/A.

**If URL provided:** navigate directly, verify it's the right company, proceed.

---

## STEP 6 — Deep Crawl

Visit in this order. Extract signals relevant to the fit profile — adapt based on
what matters for this specific profile, not everything applies to every business.

**1. Homepage** — tagline, services overview, scale signals, tech mentions
**2. About** — founding year, headcount, growth story
**3. Services** — what they do vs. what they coordinate/outsource
**4. Portfolio / Projects / Case Studies** — project types, scale, recency, volume
**5. Team** — headcount, role breakdown, leadership names and accessibility
**6. Careers / Jobs** — what are they hiring for right now? (reveals growth + structure)
**7. Blog / News** — last post date, topics, growth signals
**8. Any fit-profile-specific page** — e.g. "Subcontractor", "Vendor", "Technology", "Partners"
**9. LinkedIn company page** — employee count (most reliable), recent posts, job postings
**10. Decision maker search** (Hot/Warm candidates only — skip if trending Pass):

```
Search: "[Company Name] [Owner OR Founder OR Principal OR VP Operations] LinkedIn"
```

Priority order for titles:
1. Owner / Founder / Principal (small companies — decision maker)
2. President / CEO
3. VP Operations / Director of Operations (mid-size — feels the pain)
4. Office Manager / Operations Manager (last resort)

Record:
```
DM Name:        [Full name]
DM Title:       [Current title]
DM LinkedIn:    [Profile URL]
Active on LI:   Yes / No / Unknown
Confidence:     High (confirmed current role) / Medium / Low
```

**Waiting for SPA/AJAX content:** after navigating each page, wait until text element
count stabilizes for 3 consecutive checks before extracting.

---

## STEP 7 — Compile Signal Sheet

After all crawls, organize into a structured summary before scoring:

```
COMPANY: [Name]
Website: [URL] | LinkedIn: [URL] | Location: [City, State]
Est. Employees: [N] (source: LinkedIn / Team page)
Industry / Role: [e.g. General Contractor, Facilities Manager]
Founded: [Year]

FIT SIGNALS FOUND:
  [Signal from profile] → [Evidence found or "Not found"]
  [Signal from profile] → [Evidence found or "Not found"]

DISQUALIFIERS CHECKED:
  [Disqualifier] → Present / Not present / Unclear

TECH / TOOLS MENTIONED: [List or "None"]
HIRING ACTIVITY: [Roles + count or "None visible"]
LAST CONTENT UPDATE: [Date or "Unknown"]
DECISION MAKER: [Name, Title, LinkedIn URL, Confidence]
```

---

## STEP 8 — Score

### Dynamic scoring framework

1. From the fit profile, identify the 4–5 dimensions that matter most
2. Assign weights totaling 100 — most critical dimension gets 25–30 pts, always include "Decision Maker Access" at 10 pts
3. Score each dimension with explicit evidence cited
4. If any hard disqualifier is confirmed → cap total at 20 regardless of other scores

Example table (adapt dimensions to actual profile):
| Dimension | Max | Score | Evidence |
|-----------|-----|-------|---------|
| [Primary signal] | 30 | X | [what was found] |
| [Secondary signal] | 25 | X | [what was found] |
| [Supporting signal] | 20 | X | [what was found] |
| Size / stage fit | 15 | X | [what was found] |
| Decision maker access | 10 | X | [what was found] |
| **Total** | **100** | **X** | |

### Tiers
- 🔴 **Hot (75–100)** — strong fit, reach out this week
- 🟡 **Warm (50–74)** — good signals, worth pursuing
- 🔵 **Cool (25–49)** — marginal, low priority
- ⚫ **Pass (<25)** — not a fit or disqualifier confirmed

---

## STEP 9 — Write Fit Reasoning

3–4 sentences. Be specific. Always cite actual evidence from the crawl.
Never write generic statements.

**Structure:**
1. What kind of company + key size/scale fact
2. Strongest fit signal found (and where)
3. Biggest gap or concern
4. Overall verdict

**Good:**
> "Meridian Construction is a 45-person GC in Boston running 8 simultaneous commercial
> projects — team page shows 6 PMs and no field trade staff, confirming a coordination
> model with heavy sub use. No software tools mentioned anywhere on the site, and they're
> currently hiring two PMs on LinkedIn, suggesting the admin workload is already
> outpacing their process. No vendor/sub page found, so COI workflow is unknown."

**Bad (never write this):**
> "This company could benefit from our services based on their industry and size."

---

## STEP 10 — Draft Outreach (Hot & Warm only — skip Cool and Pass)

Draft both an email and a LinkedIn DM for every Hot and Warm company.
Use the outreach mode chosen in Step 2.

### Format rules

**Email:**
- Subject line required — specific, mention their company or a project
- 4–6 sentences in body
- Slightly more formal than LinkedIn
- Sign with sender's name (from fit profile) + title if provided

**LinkedIn DM:**
- No subject line
- 2–3 sentences MAX — read on mobile, in a noisy inbox
- One hook + one ask. No full pitch.
- Never paste an email into LinkedIn — signals mass outreach

### Drafting by mode

**Mode A — personalizing user's template:**
- Use template verbatim as base
- Replace all placeholders with real data found during crawl
- Insert ONE company-specific observation at the most natural point
- Do not restructure the template
- Flag any placeholder that couldn't be filled: `[NEEDS MANUAL CHECK: couldn't find X]`

**Mode B — building on rough draft / talking points:**
- Use user's content as the message intent and core
- Restructure to fit email vs. LinkedIn length constraints
- Add the specific hook from the crawl
- Sharpen vague language; keep the user's voice

**Mode C — from scratch:**

Email structure:
```
Subject: [Specific — mention their company or a real project]

Hi [First Name],

[One sentence: specific observation about their company from the crawl —
a named project, a job posting, a service gap, recent growth. About them, not you.]

[One sentence: connect that observation to the pain — frame as a pattern,
not an accusation. Make it feel like insight, not a pitch.]

[One sentence: what you do, plain English, no jargon.]

[One sentence: low-friction ask — 15-min call, happy to share how others
handle this, a quick question.]

[Sender name]
[Title if provided]
```

LinkedIn DM structure:
```
Hi [First Name] — [one specific hook from the crawl, 1 sentence].
[One-sentence ask — "worth a quick chat?" or "happy to share how a few
[their industry type]s are handling this."]
```

### Rules that apply to all modes
- Address decision maker by first name
- Reference ONE specific thing from the crawl — proves you looked
- Single soft ask — never ask to buy, never multiple asks
- No generic openers ("I came across your company...")
- No feature lists
- No attachments or links

---

## STEP 11 — Output

### Single company report
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🏢 COMPANY FIT REPORT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Company:    [Name]
Website:    [URL]
LinkedIn:   [Company page URL]
Location:   [City, State]
Size:       [Est. employees + source]

FIT SCORE:  [X] / 100  [Tier emoji + label]

REASONING:
[3–4 sentences, specific and evidence-based]

SIGNALS:
  ✅ [Found signal]
  ⚠️  [Partial signal]
  ❌ [Not found]

DISQUALIFIERS:
  ✅ Not present: [list]
  🚫 Confirmed: [list if any]

SCORING:
  [Dimension table]

DECISION MAKER:
  [Name] — [Title]
  LinkedIn: [URL]
  Confidence: [High/Med/Low]

OUTREACH (Hot & Warm only):
  Hook used: [specific detail]

  📧 EMAIL
  Subject: [Subject]
  ---
  [Full email body]
  ---

  💬 LINKEDIN DM
  ---
  [2–3 sentence DM]
  ---

  ⚠️  Manual check needed: [Yes/No + what]

PAGES CRAWLED: [list]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Batch CSV columns (append to existing — never modify original data)

| Column | Description |
|--------|-------------|
| `Website_Found` | URL (or "Not Found") |
| `Fit_Score` | 0–100 |
| `Fit_Tier` | Hot / Warm / Cool / Pass / Pass (Quick) |
| `Fit_Reasoning` | 3–4 sentence explanation |
| `Top_Fit_Signal` | Strongest signal found |
| `Top_Concern` | Biggest gap or risk |
| `Est_Employees` | Number or range + source |
| `DM_Name` | Decision maker name |
| `DM_Title` | Decision maker title |
| `DM_LinkedIn` | Decision maker LinkedIn URL |
| `DM_Confidence` | High / Medium / Low |
| `Email_Subject` | Email subject line (Hot & Warm only) |
| `Email_Body` | Full email body (Hot & Warm only) |
| `LinkedIn_DM` | Short DM (Hot & Warm only) |
| `Outreach_Mode` | A / B / C |
| `Personalization_Hook` | Specific detail used |
| `Manual_Check_Needed` | Yes / No |
| `Crawl_Status` | Complete / Partial / Quick Pass / No Web Presence |

Append using bash_tool:
```python
import csv

def append_fit_scores(filepath, results, new_fields):
    with open(filepath, encoding='utf-8') as f:
        rows = list(csv.DictReader(f))
        existing_fields = list(rows[0].keys()) if rows else []

    all_fields = existing_fields + [f for f in new_fields if f not in existing_fields]

    # Match results to rows by company name (case-insensitive)
    results_by_name = {r['company'].lower().strip(): r for r in results}
    for row in rows:
        company_key = row.get('Company', row.get('company', '')).lower().strip()
        match = results_by_name.get(company_key)
        if match:
            row.update(match)

    with open(filepath, 'w', newline='', encoding='utf-8') as f:
        writer = csv.DictWriter(f, fieldnames=all_fields,
                                quoting=csv.QUOTE_ALL, extrasaction='ignore')
        writer.writeheader()
        writer.writerows(rows)
```

---

## STEP 12 — Batch Progress, Context Management & Resume

### Progress updates
Show a running tally every 5 companies:
```
Progress: 15/45 — 🔴 Hot: 4  🟡 Warm: 6  🔵 Cool: 3  ⚫ Pass: 2  (~25 min left)
```

### Status file (update after every company)
```markdown
# Fit Analysis Status

## Profile
[Full fit profile block — so sessions are reproducible]

## Outreach mode: [A/B/C]

## Progress
| # | Company | Website | Score | Tier | Status |
|---|---------|---------|-------|------|--------|

Last completed: Row N — [Company name]
```

### Context management (critical for large batches)

**After every company:** discard raw crawl text. Keep only the scored row summary.

**Every 10 companies:** explicitly re-read the fit profile from the status file.
Do a quick calibration — would company #1 score the same today? Note any drift.

**Every 20 companies:** hard checkpoint announcement:
```
⏸️ CHECKPOINT — N/total complete
Hot leads so far: [names + scores]
~N min remaining. Safe to pause here.
```

**If context is filling up:** stop, save status, tell user:
> "Saved through company N. Start a new session and say 'resume the fit analysis' to continue."

### Resume protocol
1. Read status file — find last completed row
2. Skip rows in CSV where `Fit_Score` is already populated
3. Re-read fit profile and outreach mode from status file
4. Continue appending — never rewrite existing rows or headers

---

## Final Summary (batch)

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ FIT ANALYSIS COMPLETE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Companies:       45 analyzed (8 quick-passed, 37 deep-crawled)
Websites found:  38 / 45

🔴 Hot  (75–100):  9  ← outreach ready
🟡 Warm (50–74):  12  ← outreach ready
🔵 Cool (25–49):  14  ← no outreach
⚫ Pass (<25):    10  ← no outreach

TOP LEADS:
1. [Company] — 91/100 — [DM name, LinkedIn] — [one-line reason]
2. [Company] — 87/100 — [DM name, LinkedIn] — [one-line reason]
3. [Company] — 83/100 — [DM name, LinkedIn] — [one-line reason]

CSV: [path]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Then ask: "Want me to export just Hot + Warm to a separate action list CSV?"

---

## Edge Cases

| Situation | Handle as |
|-----------|----------|
| Name only, no URL | Run Step 5 discovery first |
| Two companies with same name | Search with city qualifier; confirm with user |
| Wrong company found | Add city/industry to search; ask user to confirm |
| No website or LinkedIn | `No Web Presence`, score = N/A |
| Login wall on target site | Extract visible content, mark `Partial` |
| Site parked / inactive | Mark `Partial`, use LinkedIn only |
| Timeout | Wait 15s max, mark `Partial` |
| Obvious enterprise | Quick-pass immediately if profile disqualifies large companies |
| Vague fit profile | Push back — get 2–3 specific observable signals before starting |
| User says "just score them" | Minimal interview: "What do you sell?" + "Who's your ideal customer?" |
