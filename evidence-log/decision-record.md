# Decision record

**Status:** Team decision for Group Project I (2026-10-12), updated with the 2026-11-24 pivot to *coexist*, the 2026-11-30 Round 2 student test (`6 of 10` on a local Docker Phase 1 build), and the 2026-11-30 Test 2 advisor mock-up (`2 of 3`, threshold locked `2026-12-01`); provisional Group Presentation II decision: **ITERATE (narrow & retest on Railway)**, with advisor-spike human scoring incomplete (one-scorer deviation; trial-only) and full `tfgpt_eval` run still pending. Sources: experiment-card.md, user-feedback.md, market-research.md section 7, ERRC.md

## Decision

**CONTINUE**, as committed before the test: the Wizard-of-Oz test met its threshold, 6 of 10 (experiment-card.md). Build a working slice with one programme's guidelines loaded, used to run the next test, not the full product

## What the evidence changed

- "Instead of their AI of choice" became instead of it for the pre-meeting check, and alongside it for everything else. Participants 4 and 7 used their own AI alongside the chat and participant 10 did every task in Claude (experiment-card.md; market-research.md section 7). The landing-page signups point the same way: of 19, 11 said alongside their own AI, 2 instead and 6 probably not (a signal, not a test; recruitment.md)
- TFGPT flags points with the guideline section behind each one and gives no grade or overall verdict. 4 of 10 participants re-checked answers with Blackboard, a friend, Google or their supervisor (experiment-card.md; ERRC.md Eliminate)
- The two-month gap between deliverables is qualified by programme: it comes from the Computer Science programme we heard about, and cadence differs elsewhere (market-research.md section 5)

## Pivot on 2026-11-24: from "instead of" to "coexist"

Team decision on 2026-11-24; the reason was recorded on 2026-11-27. We had assumed students would use TFGPT instead of their own AI: at first for their TFG work, and from 2026-10-12 for the pre-meeting check. We now see that as a naive assumption. Students already have an AI they know and keep using, and our own evidence leaned that way:
- Landing page: of 19 signups, 2 said they'd use it instead of their own AI, 11 alongside it and 6 probably not (recruitment.md; stated intention, not behaviour)
- Wizard-of-Oz: 3 of 10 opened their own AI. Two used it alongside the chat and one did every task in Claude (experiment-card.md; one 20-minute session)
- Interviews: the only "yes" to switching was conditional, if the tool keeps her context (Participant 02), and students stick with the AI they already know (assumptions.md)

So TFGPT no longer asks students to leave their own AI. It adds the check that their own AI does only if they set it up: the programme's documents preloaded and every flag cited (mission.md). The riskiest assumption is now "students' own AI and TFGPT will coexist" (assumptions.md). It was tested once on `2026-11-30` on a local Docker build of Phase 1 (after posting the `roadmap.md` pass rule to the team chat) and passed right at the threshold: **6 of 10** finished the check in TFGPT and changed something because of a flag (`evidence-log/user-feedback.md`, Round 2; repeated use over a real deliverable remains untested). We took the complement branch in the table at the end of this file on 2026-11-24 before falsifier 1 was tested in real use, so the pivot itself was a team choice, not a test result.

## Group Presentation II provisional decision (2026-11-30)

**ITERATE — narrow the check, harden edge cases, and retest on Railway production before pursuing an institutional pilot.**
- **Why iterate (not stop or scale):** Round 2 met the 6-of-10 `coexist` bar on real BDBA students (`7 of 10` named a helpful flag and stated they would use it before their next advisor meeting), proving the core loop adds value alongside ChatGPT/Claude. At the same time, passing on a knife-edge (`6/10`), hitting 22 flags on one proposal, raising a false `"missing literature review"` flag on `"State of the art"`, hitting a credit/spending limit, and running on a local Docker build instead of Railway confirm the build is not ready to scale as-is.
- **Immediate fixes landed (`2026-11-30`):** added scanned-PDF regression test (`tests/test_extract.py`) and `"State of the art"` heading-synonym validation case `V9` (`specs/2026-11-25-check-once/validation.md`).
- **Next gates:** recover the missing `sheet-v2.csv` export and run `spike.py agree --one` on the spike PC (single-scorer trial only, not the headline; see deviation in `spikes.md`), narrow `advisor/prompts/check.md` if >40% miss rate holds, run full `tfgpt_eval`, and retest `coexist` on Railway production (`https://web-production-6bb30ece.up.railway.app`).

The "instead of" wording stays in ERRC.md, opportunity.md, press-release.md, market-research.md, goals.md and experiment-card.md as history

## Spike already run: field comparison

Two team members checked their own TFG proposals two ways, judged by their own advisors (spikes.md). With a plain Claude chat and only some of the documents, one advisor made 9 corrections, mostly major (methodology, research question). The TFGPT stand-in (all programme documents and fixed instructions preloaded, guidance and flags only, no sentences written) then flagged all 9 of those points, and the version revised with it came back with only small fixes. The other proposal got 17 written comments over three rounds of drafts; which drafts the stand-in checked was not recorded (corrected on 2026-11-24 from "4 minor corrections"; spikes.md). This confirms CONTINUE as feasibility on the team's own work (n = 2), not as demand

## Next tests (decided by the team on 2026-10-12)

**1. Run the same comparison with more students who are willing to**

| Field | Content |
|---|---|
| Question | Does the stand-in catch what advisors flag for students outside the team? (ERRC.md falsifier 3, validation point 3) |
| Test | Volunteers run their current TFG work through the stand-in before sending it. Their advisor's corrections are compared with the stand-in's flags, and with the corrections they got before using it, as in the field comparison |
| Owner | Angelotxx271 (GitHub handles, since the repo is public), accepted on 2026-11-23 |
| Scorer | adriFCM, scoring blind as set in spikes.md |
| Second checker | kristgiuff05, accepted on 2026-11-23, then did not score. adriFCM scored alone, a deviation from protocol v2 (spikes.md) |
| Threshold | The stand-in misses at most 40% of what advisors flag, pooled over at least 15 advisor points (spikes.md rules), and advisors' corrections after using it are mostly minor |
| Stop condition | The stand-in misses more than 40% of what advisors flag (falsifier 3): narrow the check, per the table below |
| First run | The advisor comparison, protocol v2 in spikes.md: one team member's proposal across three rounds of written supervisor comments, accepted on 2026-11-24 before any run |
| By | Friday 27 November 2026 (set by the owner on 2026-11-24; target passed with judge first pass recorded, `adriFCM` scoring alone as a protocol v2 deviation, `sheet-v1.csv`/`sheet-v3.csv` received on 2026-12-01, and `sheet-v2.csv` missing due to a duplicate export — trial counts uncomputed). The first proposed date, Friday 23 October 2026, passed with no result recorded |

**2. Test the advisor-facing side (run 2026-11-30; passed at locked 2-of-3 threshold)**

| Field | Content |
|---|---|
| Question | Would advisors use a view of their students' TFGPT flags and progress? (the supervisor view ERRC.md set aside; ai-persona-04) |
| Test | Show two or three advisors the mock-up (`prototype/advisor-view-mockup.html`, fictional cohort data, flags-only privacy view), and ask whether they would use it and what would make them refuse *(shown without click-through; written answers collected on 2026-11-30)* |
| Owner | adriFCM, named on 2026-11-23 |
| Status | Run on 2026-11-30: passed at the locked threshold, 2 of 3 advisors would use it, with conditions; Advisor C counted as "No" (confirmed by Angelotxx271 on 2026-12-01); none objected to a flags-only view. All three asked for error rates on real proposals first (user-feedback.md, Round 3) |
| Threshold | Locked (confirmed by Angelotxx271 on 2026-12-01; previously marked "Proposed"): at least 2 of 3 advisors say they would use it |
| Stop condition | Locked (confirmed by Angelotxx271 on 2026-12-01; previously marked "Proposed"): no advisor would use it, or they object to students' work being visible to them |
| By | Friday 27 November 2026 (set by Angelotxx271 on 2026-11-24; target passed, completed on 2026-11-30 — see Status above) |

**Still open:** the head-to-head against a student who pastes everything into a general AI (ERRC.md falsifier 4). In the field comparison the usual route had only part of the documents and no instructions, so falsifier 4 is untested; the protocol for it is in spikes.md

## Would anyone invest?

**The team's answer: yes.** The student and faculty accounts and the Wizard-of-Oz test show a real pain point that needs a solution, and TFGPT is built to be that solution. The funder the team means is IE, as the sponsor of a pilot, not a venture investor

| Part of the answer | Evidence | Status |
|---|---|---|
| Students find out about drift at the meeting and redo the work | interview-evidence.md 01, one Computer Science graduate about his classmates | REPORTED, second-hand; no count of how often it happens |
| Students will do the check in a tool like this instead of their own AI | experiment-card.md: 6 of 10 in one 20-minute session, exactly the bar | OBSERVED once; evidence strength MEDIUM |
| Advisors with many TFGs lack time for each student | interview-evidence.md 05: about 10 TFGs, a few minutes per student, almost two weeks to a first reply (relayed by students); 06 is a contrast case with 2 TFGs | REPORTED, relayed by a team member (at GP I on 2026-10-12 no advisor had been asked about TFGPT; updated 2026-11-30 via Test 2: 2 of 3 advisors would use a flags-only view with conditions — user-feedback.md, Round 3) |
| A preloaded setup catches what advisors flag | spikes.md field comparison: the stand-in flagged all 9 of one advisor's points, and that proposal, revised with it, came back with only small fixes. The second advisor's 17 comments are being scored against the stand-in in protocol v2 | OBSERVED by the team on its own work, n = 1 proposal for the catch rate; feasibility, not demand |
| IE already provides AI to everyone | market-sources.md #1, #3, #181 (ChatGPT licences for all students, faculty and staff) | SUPPORTED; who pays is not stated, and whether IE would fund this tool is untested. The same licences are also the strongest argument against: if ChatGPT gives the same flags for the same effort, IE has no reason to fund a second tool (falsifier 4) |

The yes holds only if IE commits to the full maintenance and adoption of the tool (ERRC.md falsifier 2) and the next test shows the same flags for less effort (falsifier 4). Nobody at IE has been asked yet, and money is not estimated (market-research.md section 1)

## What could make us narrow, pivot or stop

Options already in the evidence log, for the team to choose from when a result comes in; none is decided yet

| If this happens | Possible response |
|---|---|
| A general AI with the context pasted in gives the same flags for the same effort (falsifier 4) | Stop TFGPT as a separate check, or pivot to an option ERRC.md set aside: an AI-use record for IE's disclosure rules, or the supervisor view |
| TFGPT misses more than 40% of what a supervisor would flag (falsifier 3) | Narrow the check to what it flags reliably, and re-test before adding more |
| Students don't use it instead of their own AI for the check in real use (falsifier 1) | Change: reframe TFGPT as a complement used alongside their own AI, the CHANGE branch of experiment-card.md. Taken on 2026-11-24, before this test (see "Pivot on 2026-11-24" above) |
| IE does not commit to maintaining and adopting it (falsifier 2) | Narrow to one programme or one advisor willing to keep the guidelines current, or stop the IE-backed version |
