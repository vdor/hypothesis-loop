# Templates

Adapt the examples to the topic. Fill each `<placeholder>`; drop lines that don't apply.

## Charter (top of hypotheses.md)

```
Question: <the user's words>
Plain answer: plain-answer.md, frozen <date> (<commit or sha256>); reading and intake changed: <what, or nothing>
Success: <e.g. SUPPORTED at >= 0.8 by evidence that could have falsified it, then a 2-week real-world test passes>
The win (advice and choices): <how large a result must be to matter, in the user's units>
Budget: <rounds / hours / money / the user's time>   Kill: <e.g. 2 rounds with nothing supported, or budget spent>
Constraints: <each as it is stated now, with where and when it was last read; "(assumed)" if nobody stated it>
Agents may open: <files and documents; mail / messages / browser history / health records only if the user said so>
Red flags / professional check: <screened items; check-up recommended or done>
Real-world test required: <yes/no, why (scaled to the stakes)>
```

`plain-answer.md` (never edited after the freeze):

```
# Plain answer, written <date> before reading the user's papers and before the intake message
| # | Answer (concrete enough to act on) | Why (one line) | I would need to check |
| U1 | ... | ... | ... |
```

## Register rows (one row per ID, updated in place)

```
| ID | Hypothesis | Status | Evidence | Verdict |
| H1 | 10k plateau is from too little easy volume: +2x40 min zone-2/wk for 6 wks cuts >= 30 s | OPEN | reports/h1-easy-volume.md | |
| H2 | Caffeine after 14:00 lengthens sleep latency >= 15 min (14 alternating days) | FALSIFIED (0.7) | predictions/h2.md, reports/h2-caffeine.md | 7 vs 7 days: no-caffeine days -4 min latency [-12, +5]; screen use looked related (post hoc). New H2b |
| H5 | Build failures cluster on runner X (> 3x others over 200 runs) | SUPPORTED (0.9) | reports/h5-runners.md | X 14% vs 2-3%; holds without the worst day. New H5a (disk) |
| H7 | Renting the kit for the first month costs less than buying if use is < 6 days | PARKED – reopen when the first booking is made; review by 2026-11-30; owner: orchestrator | reports/a2-options.md | Not tested: needs the booking dates |
```

## Decision-log line

```
- 2026-10-15: H2 FALSIFIED (0.7). Caffeine timing is not the driver; screen use looked related post hoc, so opened H2b to test it (no screens after 22:30, 14 days).
```

## Agent brief: desk research or a one-phase check

```
You are a verification agent in a hypothesis loop. First read <the charter>, <the standards: the parts of the
loaded skill's §4 that apply, pasted, or that skill's path and section>, and <prior reports to reuse or not duplicate>.
User context: <constraints: location, health, schedule, budget, values, hard rules>.

HYPOTHESIS <ID>: <verbatim from the register>.

Verify:
1. <concrete question; what counts as evidence; how recent; which sources are authoritative here>
2. Look for evidence AGAINST it, not only for it.
Thresholds: SUPPORTED if <...>; PARTIAL if <...>; FALSIFIED if <...>.

Write <reports/ID-topic.md>: verdict first, sources dated and graded by quality.
Return: the verdict + confidence, key facts with sources, what a professional must decide (if any), what you
noticed outside this brief, and 0-4 NEW hypotheses that would change the decision or deliverable, numbered
<PREFIX>-1, <PREFIX>-2. Write only your report, notes and scripts: don't commit, and don't edit the register or
decision log. No irreversible or external actions (<purchases / sign-ups / messages / deploys / spending>).
```

## Agent brief: records check (optional, round 1; questions about the user's own life, work or systems)

```
You check a plain answer against one person's own records. Read <the charter> and <plain-answer.md>. You are not
given the orchestrator's hypotheses. Then read <the stores the charter says agents may open>.
Return, with file:line for every claim:
1. For each row of the plain answer: confirmed by a record / already done / already tried and dropped /
   contradicted (quote the record) / no record found.
2. What the records show that the plain answer does not: exposures with a date; money, time, rights or access that
   are not being used. No general advice, only what a record shows.
Before writing "check whether X", look for the document that shows X is already done. Never open secrets: if you
meet one, stop reading that file, say where it is, and carry on. Write only <reports/R-records.md>: don't commit,
and don't edit the register or decision log. No external actions.
```

## Agent brief: an attempt ("try it")

```
... (as the desk brief) ...
CLAIM, in its scope: <what exactly should work, on what input, at what scale>.
PASS/FAIL CHECK (fixed by the orchestrator, not by you): <the check>. Time box: <minutes or tool calls>; make the
first run small enough to finish in a tenth of it. Null: <what a plain alternative gives>.
Attempt it in <sandbox / copy / scratch folder> only: no credentials, nothing external.
Return: what ran, what a human would still have to do, the raw result for the check, the blocker if it failed
(named, and whether you checked it or only met it), and what you noticed outside this brief. You do not grade your
own attempt: <the orchestrator or agent X> does.
```

## Agent brief: two-phase test (data analysis, personal trial, pilot)

```
... (as above) ...
PHASE 1 (do now, then STOP and return):
- Feasibility: <what data or measurements exist, coverage, how it is measured, what changed over time>.
- Set aside the confirmation slice (<later period / other group / future days>) before looking at anything.
- Write <predictions/ID.md> BEFORE computing ANY outcome. It must fix: what is measured and how, the comparison
  (null), thresholds (max 3 variants, one primary), the confirmation slice, who collects the measurement and when,
  the costs and risks, and what was already seen.
Return: feasibility, the note's path, blockers. Do NOT compute outcomes. Don't commit.
```

Phase-2 message (SendMessage to the same agent):

```
The prediction note is frozen (<commit or hash>). Run phase 2 exactly as written; label any deviation "post hoc".
Treat positives as suspect until checked: <the specific biases for this test>. Write <reports/ID-topic.md> with the
verdict first. Return: the verdict + confidence, the effect vs the null with a range (n in independent units), the
result without the top case(s), the cost to the user, what you noticed outside this brief, 0-4 NEW hypotheses
(prefixed IDs), and <the reverse-direction question>.
```

## Possibility pass briefs (optional; see `possibilities.md`)

Generator (one per lens; the briefs must differ):

```
You are one of <n> generators; each looks in a different place and you have no contact. Your lens: <inside /
walls / outside / wildcard>: <where to look and what to bring back, from the table in possibilities.md §2>.
Read <the charter> and <the stores the charter says agents may open>. You are NOT given the plain answer or other
candidates. The answers any competent adviser would give first (<name them in general terms>) are covered
elsewhere: leave them out.
Steps: (1) at least 12 titles; (2) revise until no two are alike and none is first-answer advice; (3) write up
the best 7 at most, one row each:
| # | Candidate | Why it would work | What it gives if it works (size, range) | Odds | Who carries it after day one | Cheapest test | Evidence |
What the user has decided stays decided. Never open secrets: if you meet one, stop reading that file, say where it
is, and carry on. Write only <path>: don't commit, don't edit the register. No external actions. Time box: <...>.
```

Selector (generated nothing; labels and the generators' odds removed):

```
Here are <n> candidates for <the question> and the criteria fixed in the charter: <value if it works and the odds,
cost, risk, reversibility, speed of checking, who carries it after day one>. Compare them pairwise on those
criteria only. Return three, each with the comparison that decided it and the single fact that would kill it
fastest: the winner, the runner-up, and one wildcard (of the rest, the one furthest from standard advice that still
has real value). For the winner and the runner-up, how new an idea seems is not a criterion.
Write only <path>. Read nothing but the charter and the list.
```

## Prediction note skeleton (predictions/<id>.md)

```
# <ID> prediction: <title> (written <date>, before any outcome was seen)
Question:
Already seen (honest disclosure):
Measurement: what, how, when, by whom; known biases
Comparison (null): <baseline / control / placebo / plain alternative>
Variants (max 3; primary marked) and thresholds: SUPPORTED / PARTIAL / FALSIFIED
Who collects the measurement, from where, on what date (or: "unverifiable as designed")
Confirmation slice: <kept unseen until now>
Costs, risks, safety limits; stop early if <...>
Amendments (dated, with what had been seen by then)
```

## Real-world or forward test checklist

- The prediction note is frozen, with a fixed end date and pass/fail rules.
- A dry run first (one day, one session, one pipeline pass); a dated amendment if it changed anything.
- A log that survives interruptions (a dated note, a sheet, an append-only file).
- If it runs unattended: a fixed end that a restart never extends, and the resume and summary steps in HANDOFF.md.
- Safe, reversible, approved by the user; stop early if the safety limit is hit.
