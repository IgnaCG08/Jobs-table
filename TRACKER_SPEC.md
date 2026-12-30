# Tracker specification — approved v1

The approved reference is the 30 December 2026 tracker with 24 unique opportunities. Its exact row content is in data/latest.json for the initial run and dated snapshots thereafter. Reproduce the presentation and interactions below with fresh data on subsequent searches.

## Interface

Title: **Your job application tracker**

A single tracker card:
- Three equal summary counters in one row: **Opportunities** (total dataset size), **Applied** (green), **Discarded** (red).
- Thin horizontal progress bar: green portion Applied / total; red portion Discarded / total; neutral remainder. Caption: "[N] opportunities remaining to review".
- Filter dropdown: All opportunities (default), Recommended to apply (recommendation = Apply and status unset), Not yet reviewed (status unset), Applied, Discarded.
- Sort dropdown: Highest match (default, descending), Company name (ascending).
- Table with exactly four columns, in this order:

| Status | Company / Position | CV match | Decision |
|---|---|---|---|
| ○ | **Digital Forms** — Senior Product Owner; Poland · Remote; B2B confirmed; [Application link](https://www.linkedin.com/jobs/view/4501995425/) | **97%** · Recommend; thin green rating bar; Excellent fit: SaaS, AI-assisted development, client management and backlog ownership. | Apply / Skip buttons |

### Each row

1. **Status:** narrow leading column with an empty neutral circle until reviewed, green circled check if Applied, red circled cross if Discarded. Do not rely on color alone.
2. **Company / Position:** company in bold on first line, position second line, location/work setup third line, contract/rate fourth line, then a clearly clickable "Application link" opening the canonical job listing in the browser. Preserve link in every row including skips.
3. **CV match:** large percentage, recommendation badge ("Recommend" for Apply; "Skip" for Skip), thin percentage-width bar, short individualized fit analysis. Percent/bar green for 85–100, amber for 75–84, neutral gray for 0–74. Recommend badge green; Skip badge neutral. Recommendation is not status.
4. **Decision:** two stacked buttons "✓ Apply" and "× Skip". Clicking Apply means the user has already applied; set status to Applied. Clicking Skip means discarded; set status to Discarded. Both are mutually exclusive, can replace each other, and change the circle, counters, progress bar and filter results immediately. Display the selected status below buttons and visually distinguish the selected button. Never click the actual application submit button or dismiss a job on LinkedIn. Unreviewed is represented by null, not a third decision button. Clicking the job link does not change status.

Show "No opportunities in this category yet." when filtering to an empty list. Keep the table ranked by score by default, with stable tie order. No automatic skipping. Use compact layout and the normal light/dark theme of the conversational surface.

## Scoring and recommendation

A score is an informed 0–100 estimate of overall match and application priority, not the chance of being hired. Do not use personal characteristics unrelated to qualifications. The original ratings are the approved reference examples, not measured probabilities.

For consistent future scoring, start with these approximate evaluation weights (guidance, not retroactively computed components):
- 35 points: role, seniority and direct responsibilities.
- 30 points: overlapping CV experience, skills, technologies and domain. Account for must-have qualifications and unsupported experience.
- 20 points: B2B/independent contractor suitability and availability.
- 15 points: practical geography, remote/hybrid setup and language.

Use judgment to adjust for substantial issues or clear duplicate listings. Existing reference scores should not be silently recalculated just to conform to this future rubric.

Interpretation:
- 90–100: outstanding fit, prioritize.
- 85–89: strong fit, normally apply.
- 75–84: reasonable fit, review the identified trade-off.
- Below 75: generally skip unless the user wants a stretch opportunity.

Recommendation values: Apply or Skip. Strong role relevance can justify Apply even while B2B or relocation is uncertain; explicitly note it. An explicit unmet mandatory language or specialist requirement, duplicate likely same project, non-preferred contract or significant practical incompatibility may justify Skip even at a higher score. Never label uncertain qualifications as satisfied. Use 1–2 concise sentences of analysis, specific to the candidate and role. Prefer defensible qualitative judgments over false precision.

Original reference priorities: professional experience in senior technology project delivery, product ownership, SaaS, AI-assisted development, automation, stakeholder management and international teams. B2B preferred, Kraków/Poland/EU remote favored. Re-read the current CV every time rather than freezing these facts as a permanent profile.

## Data contract

Store UTF-8 JSON, schema_version 1.0, in data/latest.json. Each run has run_date (YYYY-MM-DD, user's local date), source metadata (platform, search query, region, page numbers screened, total results reported by site, raw listing count, unique_rows and duplicates), ranking_note and status_note, plus jobs array. Each job has:
- job_id: stable string from LinkedIn.
- company: displayed company.
- position: concise, accurate title.
- location: location plus work arrangement.
- contract: explicit contract/rate when known; otherwise "Confirm B2B" or other accurately qualified term.
- application_url: exact clean canonical LinkedIn job link, https://www.linkedin.com/jobs/view/<job_id>/.
- match_score: integer 0–100.
- recommendation: "Apply" or "Skip".
- analysis: short original explanation of match, and key blockers/uncertainties.
- status: null, "Applied" or "Discarded"; null means decision not yet recorded.

Keep job IDs and URL stable across runs. Keep recommendation and status independent. Source duplicate records include canonical and alternate IDs, alternate URL, reason. Preserve existing status decisions where confirmed; do not manufacture statuses from UI interaction not visible to the agent. Store private CV only in the user's private storage, never in the public repo. See AGENTS.md for archiving and publication.

## Initial run facts

25 visible cards on page 1, 212 total shown by LinkedIn, 24 displayed rows. INFUSE's Kraków and Poland listings were consolidated; EngiFlex and The Missing Piece were kept separately but the first was recommended Skip due to a probable duplicate underlying project. The display has 16 Apply recommendations and 8 Skip recommendations, with all statuses initially null. Note that listings are time-sensitive and the first run was not exhaustive beyond that page.
