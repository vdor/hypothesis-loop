# Templates

Adapt the examples to the topic. Fill each `<placeholder>`; drop lines that don't apply.

## Charter (top of hypotheses.md)

```
Question: <the user's words>
Success: <e.g. SUPPORTED at >= 0.8 by evidence that could have falsified it, then a 2-week real-world test passes>
Budget: <rounds / hours / money / the user's time>   Kill: <e.g. 2 rounds with nothing supported, or budget spent>
Constraints: <location, health, schedule, values, rules not to break>
Red flags / professional check: <screened items; check-up recommended or done>
Real-world test required: <yes/no, why (scaled to the stakes)>
```

## Register rows (one row per ID, updated in place)

```
| ID | Hypothesis | Status | Evidence | Verdict |
| H1 | 10k plateau is from too little easy volume: +2x40 min zone-2/wk for 6 wks cuts >= 30 s | OPEN | reports/h1-easy-volume.md | |
| H2 | Caffeine after 14:00 lengthens sleep latency >= 15 min (14 alternating days) | FALSIFIED (0.7) | predictions/h2.md, reports/h2-caffeine.md | 7 vs 7 days: no-caffeine days -4 min latency [-12, +5]; screen use looked related (post hoc). New H2b |
| H5 | Build failures cluster on runner X (> 3x others over 200 runs) | SUPPORTED (0.9) | reports/h5-runners.md | X 14% vs 2-3%; holds without the worst day. New H5a (disk) |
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
Return: the verdict + confidence, key facts with sources, what a professional must decide (if any), and 0-4 NEW
hypotheses that would change the decision or deliverable, numbered <PREFIX>-1, <PREFIX>-2. Write only your report, notes and scripts: don't commit, and don't edit the register or decision log. No
irreversible or external actions (<purchases / sign-ups / messages / deploys / spending>).
```

## Agent brief: two-phase test (data analysis, personal trial, pilot)

```
... (as above) ...
PHASE 1 (do now, then STOP and return):
- Feasibility: <what data or measurements exist, coverage, how it is measured, what changed over time>.
- Set aside the confirmation slice (<later period / other group / future days>) before looking at anything.
- Write <predictions/ID.md> BEFORE computing ANY outcome. It must fix: what is measured and how, the comparison
  (null), thresholds (max 3 variants, one primary), the confirmation slice, the costs and risks, and what was
  already seen.
Return: feasibility, the note's path, blockers. Do NOT compute outcomes. Don't commit.
```

Phase-2 message (SendMessage to the same agent):

```
The prediction note is frozen (<commit or hash>). Run phase 2 exactly as written; label any deviation "post hoc".
Treat positives as suspect until checked: <the specific biases for this test>. Write <reports/ID-topic.md> with the
verdict first. Return: the verdict + confidence, the effect vs the null with a range (n in independent units), the
result without the top case(s), the cost to the user, 0-4 NEW hypotheses (prefixed IDs), and <the reverse-direction question>.
```

## Prediction note skeleton (predictions/<id>.md)

```
# <ID> prediction: <title> (written <date>, before any outcome was seen)
Question:
Already seen (honest disclosure):
Measurement: what, how, when, by whom; known biases
Comparison (null): <baseline / control / placebo / plain alternative>
Variants (max 3; primary marked) and thresholds: SUPPORTED / PARTIAL / FALSIFIED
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
