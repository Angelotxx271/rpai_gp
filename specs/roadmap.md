# Roadmap

Version 0.4, 2026-12-01. Status: Phase 1 built & live on Railway; Round 2 coexist test passed at 6/10 on a local Docker build (retest on Railway after narrowing pending); Test 2 advisor mock-up passed at locked 2/3 threshold on 2026-11-30 with conditions (remains out of Phase 1)

## Current behaviour
- A Data and Business Analytics student gives their topic once and checks their Full Proposal (pasted or uploaded as `.docx`, `.pdf`, `.md`, `.txt`) against the loaded BDBA documents and gets cited flags whose quotes and sections are verified in code
- They check again after revising to see what is Solved, Still open, and New, or dismiss flags that do not apply
- They ask questions about their stage and receive streamed, source-verified answers or "That one is for your supervisor", with automatic Haiku thread compaction and 30-minute upload deletion
- Verification status: 83 offline tests pass (SQLite & PostgreSQL 17 migrations) and live Railway smoke checks ran on Sonnet; Round 2 `coexist` testing with 10 final-year BDBA students passed at 6/10 on a local Docker build (`evidence-log/user-feedback.md`); full scored synthetic evaluation (`tfgpt_eval`) and post-narrowing Railway retest remain pending

The phases say what we plan to build; this section says what the product does today. It changes only when a feature passes its validation

## Phase 1: Pre-meeting check (detailed)
Goal: a Data and Business Analytics student gives their topic and work, gets cited flags with possible routes, revises, checks again, and can ask about their stage [Team decision: tech-stack.md]. It starts with the proposal, whose documents we have (spikes.md) [Team decision]

Tests: students' own AI and TFGPT will coexist, the riskiest assumption as recorded on 2026-11-24 [Team decision: assumptions.md]. Signals: 11 of 19 signups said alongside (recruitment.md), and 8 of 10 did all three tasks in the simulated chat, 2 of them with their own AI open (experiment-card.md, counted afterwards). Tested once with a built Phase 1 tool on 2026-11-30 (local Docker build due to a URL mix-up): **6 of 10** passed (`evidence-log/user-feedback.md`; repeated real-deliverable use still open)

Why first: a self-starting check is more impressive, but it needs stored work and matters only if students use the check at all [AI-proposed]

Candidate features, each end to end; order decided when we build [AI-proposed, from the first-prototype sentence]:
- Check once: topic and pasted work in; flags out, each with the passage, the guideline section and a possible route
- Check again: the revised work in; which flags are solved and which remain
- Ask: a question in; an answer citing the loaded documents, or "that one is for your supervisor"

Entry check: the stand-in misses at most 40% of advisor points (decision-record.md, Test 1). Above that, narrow the check before students try it *(note: Round 2 ran ahead of blind human counts and narrowing due to the 30 Nov deadline, and the observed 22-flag failure empirically confirmed why narrowing is the #1 next iteration)*

Validation, "coexist": 10 final-year Data and Business Analytics students check their own work with their own AI free to use [Team decision]. At least 6 finish the check in TFGPT and change something because of a flag. Opening their own AI doesn't count against us; doing the whole check there does. We record what each tool was used for. Pass rule posted to the team chat before Round 2 (`2026-11-30`): **passed at 6 of 10** on a local Docker build (`evidence-log/user-feedback.md`); repeat on Railway production after narrowing

## Later phases (outline) [Team decision]
- Phase 2: Full draft persistence. Phase 1 already remembers topic, flag ledger, and a rolling conversation summary across visits via a resume code; Phase 2 adds persistent storage of the student's draft between sessions (once institutional privacy clearance is confirmed). Validation, "second visit": a student returns another day and checks revised work without re-uploading from scratch
- Phase 3: Starts itself. A check before a deliverable without being asked; needs Phase 2. Validation, "unasked flag": a student opens an unrequested flag and changes their work because of it
- Phase 4: Second programme. Validation, "right rules": for a student of that programme, every flag cites only that programme's documents

## Not in this prototype
- Deliverables after the proposal: decided later [Team decision]
- Grades or an overall verdict: the supervisor decides [Team decision: ERRC.md]
- Drafting or rewriting the work: the student owns the text [Team decision: ERRC.md]
- Supervisor view: Test 2 with 3 advisors passed at the locked 2-of-3 threshold on 2026-11-30 with conditions (flags-only view, no chats/auto usage metrics, real error rates required first); remains out of Phase 1 [Team decision: decision-record.md, user-feedback.md Round 3]
- Login and IE systems: excluded since prototype-v0, and nobody at IE has been asked yet [Team decision: prototype-v0.pdf page 6; decision-record.md]
