# Possibility pass (optional)

A wider search for options outside the plain answer. Use it only when the user asks to think wider, or asks what is
possible or what they are missing, and accepts the cost: 6 to 8 extra agents. Skip it for lookups, for questions
with a closed list of options, and whenever the plain answer and the user's records already answer the question.

**Its record: one trial, not supported.** On 2026-12-10 the pass was run on two of one user's past questions (both
had been in the audit that shaped it, so they were not held out). Three generators per question returned 42
candidates, 31 of them outside the plain answer. Of the four that were verified, one died on a checked rule, one
could not be settled, and two survived in a narrower form. In one question a survivor met the bar and was new
against both a blind up-front answer and the earlier loop on that question; a blind judge still gave it 3 out of 5
for value, below four items from those two baselines. In the other question nothing reached the bar: the selector's
first pick turned out to be the earlier loop's own top finding, re-found without access to that loop, and its second
ended at 0.65. Tell the user this before running the pass, and treat it as a way to widen the search, not as a
source of better answers. The procedure below is not exactly the one that was trialled: it was amended afterwards,
and the amendments are untested.

**Why it was built.** In six audited loops, 20 of 23 options in round 1 were already in the answer a fresh agent
gave from the charter. Of the 30 final lines that were new, 19 came from agents and 6 from one round the user opened
by asking to think wider (a description of where they came from, not a tested cause); 22 of the 30 are in a single
loop.

## 1. Before anyone generates

- **Order.** The plain answer is frozen (SKILL.md §1). If a records check is going to run (SKILL.md §2), run it
  first and give the generators part 2 of its report only: what the records show that the plain answer does not.
- **Fix the selection criteria now, in a line under the charter:** the ranking list of SKILL.md §2 (value: what it gives if it
  works and the odds; cost; risk; reversibility; speed of checking), plus who carries it after day one: an agent, a
  schedule, another person, an external date, or the user's willpower.
- **What may be opened** is the rule in SKILL.md §1: files and documents by default; mail, messages, browser history
  and health records only with the user's OK; secrets never.
- **Budget:** three generators (four with the wildcard), one selector, two or three verifiers.

## 2. Generate: a different brief for each generator

Several agents with the same brief return the same ideas, and separate contexts alone make the pool narrower than
one long list. What widens it is a different brief and a different place to look for each generator, with no
contact between them before the merge.

| Lens | Where it looks | What it brings back |
|---|---|---|
| **Inside** (drop it if a records check ran; use that report) | The user's own records, systems and machine, within what may be opened. | Means described by what they are, not by their usual use. Money, time, rights and access that are not being used. Exposures with a date. What the user already does without being pushed. |
| **Walls** | Every "can't", "assumed", "already established" and "not re-tested" in the charter and in earlier loops. | For each: the sentence that states it at its source (what exactly is forbidden, what stays allowed, what the usual wording leaves out) and the nearest variant just inside it. Limits nobody stated, flagged as assumed. |
| **Outside** | Who has already solved the same structure: another field, country, scale or decade. What became cheap or possible in the last two years. | What they did that is not done here. What would be done here if that cost were zero. For each idea, a search for prior art. |
| **Wildcard** (optional, untested) | One arbitrary constraint or one distant field, and no direction from the orchestrator. | Whatever survives its own check. |

Every generator brief says:
- Read the charter and the records you are allowed to open. You are **not** given the plain answer or anyone else's
  candidates. The answers any competent adviser would give first are covered elsewhere (the brief names them in
  general terms): leave them out.
- Work in three steps: list at least 12 titles; revise until no two are alike and none is first-answer advice; then
  write up the best 7 at most.
- One row per candidate, in this format:

  `| # | Candidate (one concrete thing that could be done) | Why it would work | What it gives if it works (size, range) | Odds | Who carries it after day one | Cheapest test (an attempt, if an agent can try it) | Evidence (file:line or URL) |`
- What the user has decided stays decided and is never a candidate.
- The boundaries of SKILL.md §3: write only your own file; nothing is sent, bought, booked or published.

Do not paste named creativity methods into the briefs and do not add a "make it bolder" pass over a finished list:
in the studies found, neither widened the pool.

## 3. Merge and select

1. **Merge (orchestrator).** Cluster duplicates and note how many generators produced each cluster. Mark every
   candidate IN or OUT of the plain answer: IN when the plain answer names the same action, even if the candidate
   adds specifics. IN candidates join the check of the plain answer. Mark also what an earlier loop already tested,
   and carry its verdict instead of testing again.
2. **Select (someone who did not generate).** A fresh selector agent gets the OUT list with the generator labels
   and the generators' own odds removed, and the charter's criteria. It compares candidates pairwise and passes on
   three: the winner, the runner-up and one wildcard (the candidate furthest from standard advice that still has
   real value), each with the single fact that would kill it fastest. This removes the author's bias; it does not
   make the choice good. Model judges agree with experts on idea quality barely above chance, so the wildcard is
   kept on purpose and verification decides.
3. **Register what happens to each candidate.** The three picks become OPEN hypotheses. Any other candidate you
   want to keep becomes a PARKED row with its trigger, review-by date and owner. The rest are listed in one line
   each under the table, with the basis for leaving them.

With no subagents, generate lens by lens yourself, select by the written criteria, and tell the user that the pool
is narrower and the selection less independent.

## 4. Verify a possibility

Write each selected candidate as a falsifiable hypothesis with its size and its kill condition. The verifier
returns SUPPORTED, PARTIAL or FALSIFIED as in SKILL.md §3, or says it could not be settled and what would settle
it. Then:

- **Check prior art first.** Does it already exist? Has the user already done it, tried it or turned it down? Their
  records answer faster than research does.
- **Try it, when trying is the cheaper test** (SKILL.md §3). Make the first run small enough to finish in a tenth of
  the time box.
- **Go to the source first, when the blocker is a rule or the step is irreversible or slow.** Then the test is the
  exact boundary, read from the primary source and from the user's own documents.
- **A kill needs a checked blocker.** FALSIFIED needs the blocker named (a rule, a price, physics, access, demand),
  checked against a source or an attempt, and the nearest variant considered. An attempt that failed without
  isolating a blocker shows only that the attempt failed: the row stays "OPEN – needs <the missing fact> from <who
  holds it>", and is parked (trigger, review-by date, owner) only if nobody will supply that soon.
- **"Nobody does this" is a question, not evidence.** Look for which it is: tried and failed (how, and does that
  reason still hold), never tried (why), or newly possible (since when). This is a search prompt with no controlled
  evidence behind it; until one branch is found it moves the odds in neither direction.
- **Expect to be wrong in both directions.** Judgments made without trying under-rate what tools can now do and
  over-rate how useful the result will be in practice.

## 5. Solo version (no agents)

When there is no budget for generators, answer three questions in the register, a few lines each, before writing
hypotheses:
1. What in their own records or systems bears on this and has not been used?
2. Which "can't" or "assumed" in my plain answer have I not read at its source?
3. Who has already solved this elsewhere, and what would I try here if a hundred attempts were free?

If one of them gives a candidate, it enters round 1 like any other hypothesis. If none does, say so in one line.

## 6. At the close

Close as SKILL.md §6 says. Tell the user which final lines came from the pass, and whether any of them ended above
the plain answer's own best line.
