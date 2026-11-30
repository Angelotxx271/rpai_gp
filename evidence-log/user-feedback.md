# User feedback

Two prototype-testing rounds with real people. Round 1 tested a simulated chat; round 2 tested the built Phase 1 product. No real names are recorded, and no student's proposal text is in this repository

## Round 1: Wizard-of-Oz pilot (October 2026)
- **Participants:** 10 final-year IE classmates doing their TFG: 5 BCSAI, 2 BBA, 2 BDBA, 1 BAM (experiment-card.md)
- **Task and method:** a 20-minute session on their own TFG in a simple chat loaded with their topic and the TFG guidelines, a simulated tool (experiment-card.md, prototype-v0.pdf)
- **Threshold, committed before the test:** at least 6 of 10 complete the task in the chat without opening their own AI
- **Result:** 6 of 10, exactly the threshold, so CONTINUE (decision-record.md)
- **What it changed:** flags cite the guideline section and give no grade or verdict, because 4 of 10 re-checked answers elsewhere (decision-record.md); 3 of 10 opened their own AI, which later fed the pivot to "coexist" (decision-record.md, "Pivot on 2026-11-24"). Both are in the Phase 1 specs (`specs/2026-11-25-*/`)
- **Limitations:** one session with a simulated tool, so it tested the conversation, not a working product

## Round 2: Phase 1 build, "coexist" test (2026-11-30)
- **Participants:** 10 final-year Data and Business Analytics students, the Phase 1 target profile (degree and year match)
- **Method:** one 35-minute classroom session on the live Railway build, observed and recorded by adriFCM. Each student checked their own Full Proposal (all of it or one section), with their own AI free to use. Models: Claude Sonnet 5.5 and Claude Opus 5.5, split between students to share the load
- **Task:** give the topic, upload or paste the proposal, run the check, change something if a flag helped, check again, ask one question about the stage
- **Threshold, posted to the team chat before the session:** roadmap.md "coexist": at least 6 of 10 finish the check in TFGPT and change something because of a flag. Opening their own AI doesn't count against; doing the whole check there does
- **Result: passed at the threshold, 6 of 10** [Evidence-supported, one session]

| What | Count | Detail |
|---|---|---|
| Finished the check in TFGPT | 9 of 10 | The tenth did the whole check in Claude and never saw TFGPT's flags |
| Changed something because of a flag | 6 of 10 | The student who did the whole check in Claude is not among them |
| Opened their own AI | 4 of 10 | To rewrite the flagged paragraph; Claude, to explain a flag in other words; ChatGPT, pasting the proposal to compare flags; Claude, for the whole check (counts against) |
| Named a flag that helped | 7 of 10 | Timeline, APA citations, scope of the question, ethics section, milestones, objectives format, measurable KPIs |
| Reported a wrong or irrelevant flag | 3 of 10 | One doubtful flag on length; "several irrelevant"; a "missing literature review" flag when it was under the heading "State of the art" (the student dismissed it) |
| Would use it before the next supervisor meeting (stated) | 10 | 6 alongside their own AI, 1 instead of it, 2 no, 1 doesn't know |

One student got 22 flags, several on parts already approved, and ran out of time to revise

**What would make them use it again** (one answer each): remember which flags they already solved; faster; fewer flags, prioritised; upload only parts without privacy worries; reminders before each deliverable; PDFs that work the first time; integration with Blackboard; recognising sections with another name; tracking between versions; no limit

## Failures, kept visible
1. **Too many flags:** 22 for one student, several on parts already approved
2. **Wrong "missing section" flag:** the literature review was there under "State of the art"
3. **Scanned PDF:** a PDF exported as an image, with no text layer, which the extractor couldn't read
4. **Spending limit:** at least one student hit it early in the session. Few credits were loaded and part of the day's budget had been spent that morning

## What it could change (AI-proposed; the team decides)
- **Fewer, prioritised flags:** the narrowing option in decision-record.md ("narrow the check to what it flags reliably")
- **Sections under other names:** a new validation case in `specs/2026-11-25-check-once/validation.md` (literature review = "State of the art")
- **Scanned PDFs:** tell the student the file has no readable text and ask for a text PDF or a paste
- **Credits:** load enough before any test. "No limit" stays a cost trade-off (pricing-and-metrics.md)

**Retest:** not run yet. Each change needs its validation case rerun, and the "coexist" test repeated after narrowing

## Limitations
- One 35-minute session with one observer; the counts come from adriFCM's notes
- "Would use it" answers are stated intentions, not use over a real deliverable (ERRC.md falsifier 1 asks for real use)
- It passed exactly at the threshold: one student fewer and it would have failed
- The build's exact commit for the session isn't recorded here; the Railway deploy log shows it
- One degree, one class: it doesn't cover other programmes
