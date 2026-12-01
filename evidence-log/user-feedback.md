# User feedback

Three prototype-testing rounds with real people. Round 1 tested a simulated chat; Round 2 tested a local Docker build of the Phase 1 product; Round 3 asked three TFG advisors about the advisor-view mock-up. No real names are recorded, and no student's proposal text is in this repository.

## Round 1: Wizard-of-Oz pilot (last week of September 2026; recorded 2026-10-11)
- **Participants & fit:** 10 final-year IE classmates doing their TFG: 5 BCSAI, 2 BBA, 2 BDBA, 1 BAM (`evidence-log/experiment-card.md`, `evidence-log/recruitment.md`). Counted as target users under the then-current broad final-year IE profile (`evidence-log/opportunity.md`), with two caveats: 3 of 10 had not yet started their TFG, and only 2 of 10 match the later Phase 1 BDBA-only scope.
- **Task and method:** a 20-minute session on their own TFG in a simple chat loaded with their topic and the TFG guidelines, using a simulated tool (`evidence-log/experiment-card.md`, `prototype/prototype-v0.pdf`).
- **Threshold, committed before the test:** at least 6 of 10 complete all three tasks in the chat without opening their own AI.
- **Result:** 6 of 10, exactly the threshold, so **CONTINUE** (`evidence-log/decision-record.md`; note the fragile P5/P8 counting caveat recorded in `evidence-log/experiment-card.md`).
- **What it changed (Loop 1):**
  - Flags cite the exact guideline section verified in code, because 4 of 10 re-checked answers with Blackboard, a friend, Google, or their supervisor (`evidence-log/decision-record.md`; no grades/verdict came alongside from desk research, supervisor authority, and EU AI Act considerations in `evidence-log/ERRC.md`).
  - 3 of 10 opened their own AI (2 alongside, 1 instead), which together with the fake-door landing signal (11 alongside vs. 2 instead) led to the **2026-11-24 pivot to "coexist"** (`evidence-log/decision-record.md`). Both changes were built into Phase 1 (`specs/2026-11-25-*/`) and retested in Round 2 below.
- **Limitations:** one 20-minute session with a simulated tool (tested conversation value, not a working automated product).

## Round 2: Phase 1 build, "coexist" test (2026-11-30)
- **Participants & fit:** 10 final-year Data and Business Analytics (BDBA) classmates, counted as **target users** because their degree, final-year status, and active Full Proposal match the exact Phase 1 profile (`specs/roadmap.md`). Classroom/peer-courtesy bias is noted under Limitations.
- **Method & build disclosure (production URL mix-up):** one 35-minute classroom session observed and recorded by `adriFCM`. Due to a URL mix-up during setup, students tested a **local Docker build** of the Phase 1 app rather than the public Railway deployment (`https://web-production-6bb30ece.up.railway.app`). That local Docker container was torn down after the session, so its server-side database rows were not preserved; Railway's production `harness.runs` holds only the earlier `2026-11-25` and `2026-11-27` smoke checks (verified `2026-11-30`). Each student checked their own Full Proposal (all of it or one section) with their own AI free to use. Models offered: Claude Sonnet 5.5 and Claude Opus 5.5, split across students to share concurrency load.
- **Task:** enter topic, upload or paste proposal, run a check, revise if a flag helped, check again, and ask one stage question.
- **Threshold, posted to the team chat before the session:** `specs/roadmap.md` "coexist" rule — at least 6 of 10 finish the check in TFGPT and change something because of a flag. Opening their own AI does not count against; doing the whole check there does.
- **Result: passed at the threshold, 6 of 10** `[Evidence-supported, one 35-minute session on local Docker build]`

| What | Count | Detail |
|---|---|---|
| Finished the check in TFGPT | 9 of 10 | The tenth did the whole check in Claude and never saw TFGPT's flags |
| Changed something because of a flag | 6 of 10 | The student who did the whole check in Claude is not among them |
| Opened their own AI | 4 of 10 | One to rewrite a flagged paragraph; one in Claude to re-explain a flag; one in ChatGPT pasting the proposal to compare flags; one in Claude for the whole check (counts against) |
| Named a flag that helped | 7 of 10 | Timeline, APA citations, scope of the question, ethics section, milestones, objectives format, measurable KPIs |
| Reported a wrong or irrelevant flag | 3 of 10 | One doubtful flag on length; "several irrelevant"; one wrong "missing literature review" flag when the section was titled "State of the art" (the student dismissed it) |
| Would use it before the next supervisor meeting (stated) | 7 of 10 (yes) | 6 alongside their own AI, 1 instead of it; 2 no, 1 doesn't know (10 responses total) |

One student received 22 flags, several on parts already approved, and ran out of time to revise.

**What would make them use it again** (one answer each, 10 responses): remember which flags they already solved; faster; fewer flags, prioritised; upload only parts without privacy worries; reminders before each deliverable; PDFs that work the first time; integration with Blackboard; recognising sections with another name; tracking between versions; no limit. *(Note: two requests — remembering solved flags and tracking across versions — correspond to `check-again` capabilities already built in Phase 1, indicating discoverability or 35-minute time-box friction.)*

## Failures, kept visible
1. **Production URL mix-up (operational):** the session ran on a local Docker build instead of the Railway production URL, and the container was stopped afterward, losing server-side run/flag/latency telemetry.
2. **Too many flags:** 22 flags for one student, several on parts already approved — empirically confirming the over-flagging warning from the advisor spike (11–36 flags on approved text) because Round 2 ran ahead of prompt narrowing.
3. **Wrong "missing section" flag:** flagged a missing literature review when the section existed under the heading `"State of the art"` (bypassed quote substring verification because `missing: true` flags have no quote).
4. **Scanned PDF:** an image-only PDF with no text layer could not be read by the extractor.
5. **Spending limit:** at least one student hit a spending/credit limit early in the session because few credits were loaded and part of the day's budget had already been spent that morning.

## Traceability: Decisions, Changes & Retest Status

### Loop 1 (Round 1 → Change → Round 2 Retest: completed)
- Round 1 showed 3 of 10 opening their own AI (plus 11 of 19 fake-door signups preferring alongside) → team pivoted to **coexist** on `2026-11-24` (`evidence-log/decision-record.md`), wrote Phase 1 specs (`specs/2026-11-25-*/`), built the 3-sub-feature app (`prototype/tfgpt/`), and retested **coexist** with 10 real BDBA target users in Round 2 (**6/10 passed**).
- *Open part of Loop 1:* Round 1's effect of code-verified citations and no-grade flags on reducing external re-checking was not separately measured in Round 2.

### Loop 2 (Round 2 → Team Decisions → Changes → Retest: in progress)
**Team decision (`2026-11-30`, provisional GP II recommendation): ITERATE — narrow the check, harden edge cases, and retest on Railway.**
1. **Scanned PDFs (verified & tested in PR #58):** `prototype/tfgpt/web/web/extract.py` already detects zero-text PDFs and returns HTTP 415 (`"No text was found in that file (a scanned PDF has none). Paste the text instead."`). Added automated regression test `test_a_scanned_empty_pdf_returns_clear_error` in `prototype/tfgpt/tests/test_extract.py` (83/83 offline tests passing); future iteration will also detect near-empty/watermark-only scans and prompt for a text-layer PDF or paste.
2. **Sections under synonym headings (spec updated for `final`):** added edge validation case **V9** (`"State of the art"` = Literature Review) to `specs/2026-11-25-check-once/validation.md` to test and guard against false `missing: true` flags during evaluation and narrowing.
3. **Fewer, prioritised flags (next iteration):** narrow `advisor/prompts/check.md` to high-reliability guideline/format/scope checks once the blind human spike trial counts from `adriFCM` are completed (`sheet-v1.csv` & `sheet-v3.csv` returned on `2026-12-01`; `sheet-v2.csv` duplicated on export — single-scorer trial deviation in `evidence-log/spikes.md`), then rerun `tfgpt_eval` and repeat the `coexist` cohort test directly on the Railway production URL.
4. **Credits & limits (operational):** pre-fund API credits and confirm `DAILY_BUDGET_USD` before any live Railway test; `"No limit"` remains an intentional cost-control trade-off (`evidence-log/pricing-and-metrics.md`).

**Retest status:** automated regression tests (`83/83` offline, including scanned-PDF handling) pass on `main`; the next live-user cohort retest on Railway production runs after prompt narrowing.

## Limitations
- **Local Docker URL mix-up & missing DB telemetry:** because Round 2 ran on a local Docker instance that was stopped afterward, server-side `harness.runs` / `advisor.flags` telemetry (exact commit SHA, Opus vs. Sonnet split, latency, cost, and whether the spending limit was provider credit exhaustion vs. `DAILY_BUDGET_USD`) was not preserved; all counts come from `adriFCM`'s single-observer classroom notes.
- **Unrecorded sub-feature & per-participant detail:** observer notes did not record per-student rows (P1–P10), separate completion counts for `check-again` or `ask-the-documents`, or the exact overlap between the 9-of-10 completion count and the scanned-PDF / spending-limit failures (and whether the ChatGPT flag-comparison student was among the 6 of 10).
- **Pre-student gates bypassed due to deadline:** Round 2 ran ahead of the planned narrowing check (`specs/roadmap.md`) and `Angelotxx271`'s 5-output live Railway review (`specs/2026-11-25-check-once/validation.md`), which explains why the predicted 22-flag over-flagging appeared live.
- **Knife-edge threshold & stated intentions:** 6 of 10 passed right on the line (one student fewer fails); `"Would use it"` answers are stated intentions from one 35-minute classroom session with classmates, not repeated use over a real deliverable (`evidence-log/ERRC.md` falsifier 1); single degree (BDBA) only.

## Round 3: advisor-view mock-up, Test 2 (2026-11-30)
- **Participants:** 3 TFG advisors, 2 from Computer Science and 1 from BDBA. Advisors often supervise students from both degrees. Recorded here as A (CS), B (BDBA) and C (CS) *(Round 3 labels `R3-A`, `R3-B`, `R3-C` — separate label sequence from the earlier `Advisor A` / `Advisor B` entries in `evidence-log/interview-evidence.md`, though 2 of the 3 had spoken with the team before)*
- **Method:** each advisor saw the mock-up (`prototype/advisor-view-mockup.html`, fictional cohort data, flags only) but didn't click through it, then answered its three questions in writing: usefulness before a 15-minute meeting, what would make them refuse it, and how much of the student's AI use they want to see. Sent and collected by `adriFCM`, transcribed on 2026-12-01
- **Threshold, written before the interviews:** `evidence-log/decision-record.md` Test 2 (originally marked "Proposed", locked by `Angelotxx271` on 2026-12-01): at least 2 of 3 advisors say they would use it. Stop condition: no advisor would use it, or they object to students' work being visible to them
- **Result: passed at the locked threshold, 2 of 3** `[Evidence-supported, written answers, stated intentions]`. Advisor C counted as "No" and threshold confirmed by `Angelotxx271` on 2026-12-01. The stop condition was not met: none objected to a flags-only view

| Advisor | Would use the view? | In their words |
|---|---|---|
| A (CS) | Yes, with conditions | Would still read the draft, but "glance at it for two minutes" to skip formatting, word count, missing sections and the timeline. The resolved flags matter more than the open ones |
| B (BDBA) | Yes, with conditions | Would look at the flags first "the way I'd look at a linter report before a code review": not to trust it, but to know where to look. Would ignore it if it looked like it covered design, data or scope |
| C (CS) | No | Would open it "once or twice" to see whether the flags match what they'd say, then "mostly stop looking". What saves them time is students asking the guidelines between meetings (the ask-the-documents feature) |

All three said they would still read the draft and would need to see it in use.

**What all three asked for**
- **Error rates on real proposals:** missed flags and wrong flags, compared with what supervisors actually corrected. A verified quote and a real guideline section prove the citation exists, not that the flag is right
- **No chats, no automatic usage metrics:** students would move to another AI and game the numbers. All three accept a short, optional, student-written note on how they used AI, ideally the same as the AI-use declaration, and never used in grading

**Raised by one or two**
- Say clearly that it checks guideline compliance, not quality or feasibility: a clean flag list isn't a good proposal (A, C)
- No rewritten text, even as "suggested fixes" (A, B)
- Show the guideline version on each flag, and name who at IE keeps the guidelines up to date (A, B)
- A one-page data sheet: what is stored, for how long, where it runs, and who answers if something leaks (B)
- Ask-the-documents must hand scope and method questions to the supervisor, and a log of those hand-offs, without student content, would let them check the boundary (C)

**What it could change (AI-proposed; the team decides)**
- The blind human counts from the advisor spike are the first step towards the error rate all three asked for
- Keep the advisor view flags-only, add a guideline version to each flag, and state "compliance, not quality" in the student view
- A data and maintenance sheet before recommending it to advisors

**Limitations**
- Three advisors, written answers, one round. "Would use it" is a stated intention
- They saw the mock-up but didn't use it, and its data is fictional
- All three had heard about TFGPT before, and 2 of 3 had already talked with the team, so the answers may be friendlier than a cold sample
- It passed exactly at the threshold: one advisor fewer and it would have failed
