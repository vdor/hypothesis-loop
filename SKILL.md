---
name: hypothesis-loop
description: Answer open questions, or build a deliverable whose claims must each be verified (migration/mapping plan, design, spec, audit), on any topic (health, sport, money, work, life, debugging, business, anything) with a loop of falsifiable hypotheses that parallel agents try to kill, instead of answering or planning up front. Keeps a register and log, freezes predictions before evidence, uses the cheapest falsifying test, and loops until something holds with high confidence or all is falsified. Use when the user says "make hypotheses", "test hypotheses", "spawn agents to verify", "verify the hypotheses", "keep the loop", "keep looping until you know", "don't just answer", "find what actually works", "build/verify hypotheses", or a project has hypotheses.md / decision-log.md for this method. Offer the loop first for open questions where the obvious answer is probably wrong. Not for factual lookups, simple how-tos, mathematical proofs, or reviewing a finished deliverable (use agent-review-loop).
---

# Hypothesis loop

An answer you can state up front is usually the obvious one, and the obvious one has usually been tried, whether the
question is "how do I break my 10k plateau", "why is the build flaky", "should we move city" or "why am I tired every
afternoon". This skill replaces answering with a loop:
1. State falsifiable hypotheses.
2. Have independent agents try to kill them.
3. Keep what survives.
4. Let each result suggest the next hypotheses.

The most useful finding is often a side result.

**Two modes.** In *question mode* the output is a verdict or recommendation. In *deliverable mode* the output is an
artefact (a mapping, plan, design, spec) made of many claims: the risky claims become hypotheses, every row cites its
evidence, and the artefact is built as verdicts land. For deliverable mode also read `references/deliverables.md`.
The loop is only worth something if two things hold:
- **It is honest.** Predictions and pass/fail rules are frozen before the evidence is seen. Confirming evidence is
  suspect until checked, and verdicts follow the rules even when they disappoint.
- **The user can follow it.** Every claim lives in a register, every decision in a log, every verdict in a short report.

## 1. Set up (once per question)

Look for an existing setup first (`AGENTS.md`, `HANDOFF.md`, `hypotheses.md`, `decision-log.md`) in the project the
question is about (not just the current directory, which may belong to another project) and follow it. Read
the earlier verdicts so you don't re-test what already failed; if a register looks stale (rows still TESTING), take
the verdicts from its reports and decision log.

- **Read first, then ask once.** Take everything you can from files, records and the request. Then ask, in a single
  message, only what is still unresolved, from:
  - their baseline (current state, numbers, routine);
  - what they already tried, and how it went;
  - what records they have;
  - their constraints and priorities. If several people are involved, ask the user to collect each person's answers
    separately;
  - for health, or legal or money questions with real exposure, the red-flag questions below.

  Their answers are evidence of their kind. With no user channel (e.g. you are a sub-agent), record the assumptions and
  put the questions in the deliverable's open questions or HANDOFF.md.
- **Screen for red flags (in that same message).** For health, and for legal or money questions with real exposure, list
  the warning signs that need a professional now. For health: the symptoms, how long they've lasted, recent changes,
  medication. Ask about them, and recommend the check-up (e.g. a GP and basic bloods) before or alongside any
  self-trial. Record it in the charter. Self-trials never replace it. If an urgent sign is present, pause the loop and
  advise prompt professional care; resume only once the user confirms it has been ruled out.
- **Where to keep it.** Use a folder such as `hypothesis-loop/<slug>/`; all paths below are relative to it. Inside a
  codebase, ask before adding files. As a sub-agent, write where you were told, mirroring the target layout so links
  and validators can be checked before copying. If the project has its own document format, generated indexes or
  validators, the deliverable lives in that format and the loop's files sit beside it; run the validators and link
  checks as acceptance tests. If the user's spec conflicts with the project's tooling, propose a layout that satisfies
  both before writing. Keep personal or sensitive data (health, finances, named people) out of shared repos, or
  gitignore it, and never commit it without asking. Git is optional (§3 Fallbacks).
- **The charter.** Write it at the top of the register:
  - the question, in the user's words;
  - the success bar, e.g. SUPPORTED at confidence ≥ 0.8, and whether a real-world test is required (scaled to the
    stakes);
  - the budget: rounds, hours, money, the user's time;
  - the kill criteria, e.g. "2 rounds with nothing supported, or the budget is spent";
  - the constraints and red flags;
  - for code or data work: which version is the truth for each system (branch or commit, e.g. the remote target
    branch, not a stale local checkout).
- **The artefacts.** A small question needs only the first three.
  - `hypotheses.md`, the register. One row per hypothesis, updated in place:
    `| ID | Hypothesis | Status | Evidence | Verdict |`.
    - Status is OPEN / TESTING / SUPPORTED / PARTIAL / FALSIFIED / PARKED / MERGED (into <ID>), with the confidence
      in brackets. Use "OPEN – needs <data or decision> from <who>" when only someone else can close it; a
      hypothesis that turns out to hinge on a choice rather than a fact gets this status, not FALSIFIED (record any
      verdict on its fact part alongside).
    - Child hypotheses get suffixed IDs (`H3` → `H3b`).
  - `decision-log.md`. Append-only, one dated line per decision and why. Correct a line with a new one; never rewrite it.
  - `reports/<id>-<topic>.md`: verdict first, sources dated.
  - `predictions/<id>.md`: one per test that measures something (§3).
  - `data/` and `scripts/`: only when there is analysis. Downloads are untrusted; never execute them.
  - `HANDOFF.md`: for multi-session work — what's running, how to resume it, what waits on the user.

**Confidence anchors:** 0.9 = strong evidence that could have falsified it, confirmed out of sample; 0.8 = consistent
good sources or a trial that replicated; 0.7 = one good source or one clean trial; 0.5 = mixed or anecdotal.

**Scale to the stakes.** Desk checks are enough for a cheap, reversible choice. Use frozen predictions and a
real-world trial for anything costly, risky or hard to undo.

## 2. Write hypotheses, not answers

A good hypothesis is falsifiable, names a mechanism, and says what result would kill it.

| Topic | Weak | Falsifiable |
|---|---|---|
| Sport | "Train harder." | "The plateau is from too little easy volume: +2×40 min zone-2/week for 6 weeks cuts ≥ 30 s off a 10k time trial on the same course." |
| Health | "Something hurts my sleep." | "Caffeine after 14:00 lengthens sleep latency ≥ 15 min, over 14 alternating days." |
| Work | "The team is slow." | "Waiting for review is > 50% of lead time over the last 60 merged PRs." |
| Life choice | "Valencia is better." | Value: "In both our last 2 moves we chose the shorter commute over bigger or cheaper; falsified if either went the other way." Fact: "≥ 5 Valencia listings give ≤ 25 min door-to-door at ≤ €X rent." |
| Debugging | "The build is flaky." | "Failures cluster on runner X: > 3× the other runners' rate over 200 runs." |
| Money | "Side income is possible." | "Offer A gets ≥ 3 paid pre-orders from 100 targeted contacts in 2 weeks." |

- **Read what already failed, and why.** A new idea that fails for the same reason isn't new.
- **Prefer mechanisms** (a cause, constraint, incentive or rule) over "try harder". In work questions, prefer process
  and system causes to blaming people. Hypotheses about named individuals need the user's explicit OK.
- **For choices between options,** write hypotheses about what matters to each person (check them against past
  choices or a trial) and about the facts per option. The decision stays with the user.
- **Separate facts from decisions,** up front (split a hypothesis that mixes both). Facts get verified. Decisions only
  the user, a client or the business can make (scope, policy, what to keep) are never "verified" into a guess: list
  them as open questions with the options and who decides. Keep markers like "(guess)" until someone decides.
- **In deliverable mode,** hypotheses are the risky claims that would change the artefact's shape: the path or
  method, identity and keys, order and dependencies, scope. Row-level claims are verified by citation, not by numeric
  thresholds (see `references/deliverables.md`).
- **Rank candidates** by value to the user, cost (money, time, effort), risk, reversibility and speed of checking.
  Never propose anything unsafe, illegal or against the user's values.

Register every hypothesis before launching its agent, and log the round.

## 3. Verify: choose the cheapest test that could falsify it

**The evidence ladder.** Climb only as far as needed:
1. **Desk research.** Grade sources: systematic reviews and official data > primary studies and documentation >
   experienced practitioners > forums and anecdotes. Look for evidence *against* the idea.
2. **Existing data and systems:** the user's records, logs, exports, statements, public datasets. For software and
   data: the schema or DDL, the code that actually runs (right branch, live not legacy class), data profiles, and a
   dry run on a copy. Facts only someone else can fetch (e.g. production data): write the exact read-only query or
   request for them, and mark the claim open until it comes back.
3. **Asking people who know:** experts, communities, the people affected. Count it as testimony, not proof.
4. **A small real-world trial:** n-of-1 with a baseline period (alternating or crossover where possible), a pilot, a
   prototype, a pre-sale, a trial stay. It must be safe, reversible and approved by the user.

   Trials that share an outcome (the same 10k time, the same afternoon energy) run **one at a time** or in a planned
   crossover, ranked by cost and prior. Only desk and data checks run in parallel.
5. **A forward test before any big commitment:** the real thing at small scale, with a fixed end and pass/fail
   written down.

**Spawn the agents.** Use one agent per independent hypothesis, launched in one message so they run in parallel. Plan
the rounds within the total agent budget, keeping room for a grader and a re-check of fixes. Run them in the
background (as a sub-agent, see §5.6), and **never report or predict a result before its notification arrives.**

Every brief contains (templates in `references/templates.md`):
1. **The standards:** paste the parts of §4 that apply to this task (or give this skill's path and section); the
   charter; prior reports; for deliverables, the agreed row format.
2. **The hypothesis,** verbatim, with its context and the user's constraints.
3. **What to verify:** concrete questions, which rung of the ladder, and the pass/fail thresholds.
4. **Where to write,** and the shared limits (budget, API rate, the user's time).
5. **What to return:** a verdict (SUPPORTED / PARTIAL / FALSIFIED) with confidence, key facts with sources, and **0-4
   new hypotheses** that would change the decision or the deliverable, numbered with the agent's own ID prefix (e.g.
   `A3-1`) so IDs never collide. For deliverables, include a literal example row of the agreed format.
6. **Boundaries:**
   - Write only your report, prediction note and scripts. Don't commit, and don't edit the register or the decision
     log; you review and commit.
   - No irreversible or external actions without the user's approval: no purchases, sign-ups, messages to people,
     deploys, medical or legal steps, or spending. No ToS or law violations.

**Freeze the prediction first.** A test that measures something (a data analysis, a trial, a pilot) needs
`predictions/<id>.md`, frozen before any outcome is seen. It holds:
- what is measured, and how;
- the comparison (the null, §4);
- the thresholds (at most 3 variants, one primary);
- the confirmation slice;
- what was already seen.

Never edit a frozen note in place. Changes are dated amendments that say what had been seen by then. Desk research
needs only the thresholds in its brief.

Before the first look at any data, set aside the slice that will confirm (a later period, another group, future
days). Look at the rest freely to *generate* hypotheses. Anything already looked at can't confirm.

**Data tests run in two phases:**
1. **Phase 1.** The agent checks feasibility (coverage, counts, how things are measured), writes the note and
   **stops**. It computes no outcome on any slice.
2. **You review the note.** If anything is missing, send it back to the same agent (SendMessage). Then freeze it:
   commit, or hash it as below. Log it, including any poor prior that phase 1 revealed.
3. **Phase 2.** Resume the same agent with the freeze reference. It runs as written, labels deviations "post hoc", and
   applies §4 to any positive.

**Fallbacks:**
- **No git:** log `shasum -a 256 <file>` and a timestamp, then `chmod a-w` the file. For an amendment, make it
  writable, append, and log the new hash.
- **No SendMessage:** start a fresh phase-2 agent with the note path, its hash and the phase-1 scripts.
- **No subagents:** verify the hypotheses yourself, one at a time, freezing each prediction before looking. Tell the
  user this is weaker than independent verification.

## 4. Standards for any topic

- **Compare against a null, never against nothing.** Ask what would have happened anyway: a baseline period or a
  control group or day, the plain alternative, a placebo or random timing, regression to the mean, seasonality,
  novelty, or other changes made at the same time.
- **Treat confirming evidence as suspect until checked:**
  - **Look-ahead:** did it use information that wasn't available at decision time?
  - **Selection and survivorship:** do you only hear from those it worked for?
  - **One story dominating:** show the result without the top 1-3 cases, with equal prominence.
  - **Variants tried:** how many were tried before one "worked"?
  - **Confounders:** did the conditions, the measuring tool or the definitions change?
  - **Incomplete data:** truncated exports, missing pages, capped queries. Check counts against the source.
  - **Sources:** who pays for them, how old they are, whether they apply to this user.
  - **Feasibility:** can the user actually do it?
- **Code and document evidence:** cite file:line (and branch or version) for every claim; confirm the cited code is
  what actually runs; when agents disagree, read the source yourself. When a plan replaces a normal path (a signup
  flow, a service, a manual process), list everything that path does (events, jobs, hooks, protected fields, side
  effects) and say what happens to each. Compare the local checkout with the remote target branch and cite the
  commit. A value the schema accepts may still fail the app's validation or display oddly: check those paths too.
- **Count independent units, not repeated observations.** Count people, events, days or matches, not every
  measurement of the same one. Compute ranges at the unit level, report n in units, and say when n is small.
- **Confirm out of sample:** generate on one part, confirm once on another, then run a small real-world test before
  any big commitment.
- **Report costs honestly:** money, hours, effort, risk, side effects, reversibility and opportunity cost, against the
  user's realistic alternative.
- **Know when an expert is needed.** For health, legal, tax or safety questions, cite authoritative sources, flag
  where a professional must decide, and never suggest a risky self-experiment.
- **Real-world tests:** pass/fail written down, a fixed end, a dry run first, a log that survives interruptions, the
  resume steps in HANDOFF.md, and an early stop if a safety limit is hit.

## 5. Process each result as it lands

1. **Read the verdict critically.** The rule-letter verdict can differ from the substance: "PARTIAL" carried by one
   lucky case is noise. Record both, labelled.
2. **Spot-check before accepting.** Check 2-3 of the report's cited facts against the source yourself, starting with
   those that drive the deliverable or the decision. A wrong fact found means checking the rest of that report. When
   two agents disagree, register the conflict as its own hypothesis and settle it from the source.
3. **Update the register row**, and **add the new hypotheses**. Park low-prior ones, with the reason. In desk-only
   rounds you may batch the register and log updates once per round.
4. **Append to the decision log:** the verdict, the lesson, and what runs next.
5. **Save or commit** following the folder's convention. With git, `git add` explicit paths, never a whole folder: it
   may sweep in an agent's unreviewed draft.
6. **Tell the user in a few lines:** the verdict, key facts, what it means for them, and what runs next. When an agent
   only reports "still waiting", answer in one line. If you are yourself a sub-agent, ending your turn ends the task:
   launch agents in the foreground (several in one message still run in parallel) where the tool allows it; if they
   can only run in the background, wait for their completion notifications without ending your turn. An output file
   existing doesn't mean its agent has finished.
7. **Pick the next step.** Look especially at:
   - the **reverse direction** of a falsified idea. Ask for it in briefs.
   - **a case that worked:** it is post hoc, so re-test it as a new hypothesis; never promote it directly.
   - **cheap follow-ups on evidence already gathered.**

When leads need the user (records, a trial they must run, a go/no-go, personal facts), batch them into one short
request. Use the project's convention, or `human-input.md` for long work. Ask only what changes the next step.

## 6. Converge

Stop when one of these holds:
- a candidate meets the charter's success bar, including the real-world test if the charter requires one;
- every candidate is falsified or parked, and the kill criteria are met;
- every remaining lead needs the user (hand them over in one batched request).

In question mode, only then write the plan or recommendation. In deliverable mode, mark the artefact final only when
its definition of done passes (`references/deliverables.md`): every source item accounted for, every claim cited or
open with who decides, cross-file consistency checked, validators pass, and a blind grader's sample has 0 wrong and
no unverified claims (or each was fixed and re-checked). Close with:
- a table of ID, idea, verdict and key fact;
- the main lesson;
- what is still running and when it ends;
- what the user must decide or do;
- the handoff and memory notes updated.

## Lessons from practice

- **Planning before testing:** answering, or drafting a plan or milestones before anything is tested, is what this
  skill replaces. A plan that IS the deliverable is built from verified claims, not written up front.
- **The documented plan was wrong:** in a migration plan, asking for evidence against "create via the normal signup"
  showed signup always calls a billing provider; and a blind grader found the replacement skipped the signup's sync
  events. Both came from checking the path being replaced.
- **Rule letter vs substance:** a verdict labelled PARTIAL by its rules was carried by a single tiny case. Record the
  label, and say it is noise.
- **Ask for the reverse direction:** a test asked whether an outside signal could beat a source. Its reverse check
  showed the source was already as accurate as the best benchmark, so the next hypothesis used the source as the
  reference.
- **Re-litigating user facts:** agents sometimes flag a constraint the user already resolved. Note it; don't reopen it.
