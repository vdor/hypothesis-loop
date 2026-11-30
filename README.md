# hypothesis-loop

A skill for Claude Code that tests an answer before it gives one.

The answer an agent can state up front is usually the obvious one, and the obvious one has usually been tried. With this skill the agent writes falsifiable hypotheses instead, sends independent agents to try to kill each one, keeps what survives, and lets every result suggest the next hypotheses. It loops until something holds with high confidence or everything is falsified.

It works on any open question: a training plateau, a flaky build, a slow team, a move to another city, a side income idea. It also builds deliverables made of many checkable claims, such as a migration mapping, a design, a spec or an audit, where every row has to cite its evidence.

## Install

```bash
npx skills add vdor/hypothesis-loop -g -a claude-code -y
```

This copies the skill to `~/.claude/skills/hypothesis-loop`. Restart Claude Code (or start a new session) to pick it up. It uses the [`skills`](https://www.npmjs.com/package/skills) CLI, so you need Node.js. Drop `-a claude-code -y` to pick other agents interactively.

No Node? Clone it instead:

```bash
git clone https://github.com/vdor/hypothesis-loop ~/.claude/skills/hypothesis-loop
```

## Use

Ask for it by name (`/hypothesis-loop`), or ask for tested answers:

> Why is our build flaky? Make hypotheses and spawn agents to verify them.

> I've been stuck at 52 minutes for 10k since spring. Don't just answer, find what actually works.

> Build the mapping for this data migration, and verify every row against the code.

Claude also picks the skill up when you say things like "test hypotheses", "keep the loop" or "keep looping until you know".

## How it works

1. **Set up.** Reads what already exists, asks once for what is missing, and writes a charter: the question, the success bar, the budget and the kill criteria. For health, legal and money questions it screens for red flags first.
2. **Hypothesise.** Each hypothesis is falsifiable, names a mechanism and says what result would kill it. "The team is slow" becomes "waiting for review is more than 50% of lead time over the last 60 merged PRs".
3. **Verify.** One agent per hypothesis, in parallel, each using the cheapest test that could falsify it: desk research, existing data, people who know, a small real-world trial. Predictions and pass/fail rules are frozen before anyone looks at the evidence.
4. **Process.** Each verdict is spot-checked against its sources, then recorded. New hypotheses from the report go into the register.
5. **Converge.** The loop stops when a candidate meets the success bar, when everything is falsified, or when every remaining lead needs you.

Everything is written down, so you can follow it and pick it up later: `hypotheses.md` is the register, `decision-log.md` is append-only, and each verdict has a short report with dated sources.

There are two modes. In question mode the output is a verdict or a recommendation. In deliverable mode the output is the artefact itself, built as verdicts land and checked at the end by a blind grader.

See [SKILL.md](SKILL.md) for the full rules, [references/deliverables.md](references/deliverables.md) for deliverable mode and [references/templates.md](references/templates.md) for the charter, the agent briefs and the prediction note.

To review a finished deliverable instead of building one, use [agent-review-loop](https://github.com/vdor/agent-review-loop).

## Update or remove

```bash
npx skills update hypothesis-loop -g -y
npx skills remove hypothesis-loop -g -y
```

If you installed with `git clone`, update with `git -C ~/.claude/skills/hypothesis-loop pull` and remove by deleting that folder.

## License

[MIT](LICENSE)
