# Deliverable mode

Use this when the output is an artefact made of many checkable claims: a data-migration mapping, an API or schema
design, a refactor or rollout plan, a spec, an audit, a comparison table. The loop's job is that every claim in the
artefact is either backed by evidence or explicitly open, and that nobody has to trust the author.

## 1. Agree the shape before the work

- **Format and location.** Use the project's own format if it has one, e.g. existing docs, generated indexes,
  templates, a parser that reads the files. Check what the tooling reads before choosing a folder. If the user's
  request conflicts with it (e.g. "one file per table" next to files a script parses), propose a layout that satisfies
  both and say why. Write outside the user's repo, or ask first.
- **Row format.** Fix one table format for the claim rows before agents start, so their output merges without
  rewriting. For a mapping, for example:

  `| Source field | Class | Target | Transform | Evidence (file:line @ branch) | Conf. | Open question |`

  Class is one of: mapped / dropped (reason) / filter-only / open. Every source item gets exactly one row. Put a
  filled-in example row in every brief: format drift breaks the merge. Open questions and read-only queries live in named
  sections of the part file (`## Open questions`, `## Queries to run`); the row's Open-question cell cites the ID.
  Agents use their own temporary prefix (e.g. `Q-A2-1`); you renumber per part (`Q-users-1`, `PQ-users-1`) when
  merging, so the deliverable owns the numbering, never a report.
- **Index file.** Write one file that lists the parts, the order between them, and the open questions across parts.
- **Definition of done.** Write it into the charter (see §5 below).

## 2. Turn the artefact into hypotheses

- **Shape hypotheses**: the few claims that would change the artefact if wrong. Each gets an agent and a
  falsification test. Typical ones:
  - the path or method (e.g. "create records through the normal signup flow");
  - identity and keys (how records are matched, which id is kept);
  - order and dependencies (what must exist first; which pairs reference each other and need two passes);
  - scope (what is in and out, and who decides).
- **Row claims** ("column X → table.field") are not given numeric thresholds. Each row is verified by citation:
  - the source definition;
  - the code that writes or reads it;
  - the target definition;
  - a data check where possible;
  - the target's validation and display rules (a value the schema accepts can still be rejected on the next save,
    or shown oddly).

  Agents look for evidence against each mapping (another writer, a guarded or derived field, a different meaning in
  the code).
- **Facts vs decisions.** Business decisions (which records to keep, which plan or price, merge policy) go to the
  open questions with the options and who decides. Facts that need data only someone else can fetch get the exact
  read-only query or request.

## 3. Who writes what

- **Split the work by part** (e.g. one agent per table, or per group of fields). Each agent writes its part of the
  deliverable directly in the agreed row format, plus a short report of its shape findings and new hypotheses.
  When one part is too big for one agent, split it by ranges (e.g. column ranges); each agent writes a fragment, and
  you merge them in source order with a script that checks exactly one row per source item.
- **Agents never write the shared index, the register or the log.** The orchestrator merges, resolves conflicts and
  owns those.
- **Evidence goes in the artefact itself** (file:line), not in a working report the reader won't receive.

## 4. Checks before calling it done

1. **Spot-check.** Re-verify 2-3 cited facts per part against the source, prioritising targets and keys. If one is
   wrong, check the whole part.
2. **Replaced paths.** For every normal path the plan bypasses, list what it does (events, jobs, hooks, protected
   or derived fields, external calls, defaults) and state what happens to each.
3. **Cross-part consistency.**
   - Names and targets agree everywhere.
   - Every link resolves from the folder where the files will actually live.
   - Rules don't contradict each other across parts (e.g. a default in one file vs an inference rule in another).
   - Order is consistent: every dependency cycle is explicit, with a two-pass plan.
4. **The project's validators:** run the project's own scripts, linters, index builders and link checkers on a copy
   at the target location. If they don't cover the new files (e.g. a new subfolder), run your own link and format
   check too. If you can't write at the target location, copy what the validator reads to a scratch folder, run it
   once without the new files (baseline) and once with them, and compare.
5. **A blind grader.** A fresh agent, who doesn't know how the artefact was made, samples rows (stratified by class,
   fixed seed) and scores them against the sources: correct / wrong / unverified claim / correctly open. It also
   checks every part-level and order claim. Grade after the last content edit, and sample any rows added after
   grading. Fix anything wrong or unverified; someone other than the fixer re-checks the fixed rows (a fresh agent, or
   the grader again). Keep budget for that re-check. Fixes that couldn't be re-checked are listed as unverified in the
   handoff, and the artefact is not marked final until they are.

## 5. Definition of done

- Every source item has exactly one row.
- Every non-open row cites evidence.
- Every open row names who or what can close it.
- The index lists the order, the cycles and the open questions.
- The validators pass at the target location.
- The grader finds 0 wrong rows and no unverified claims in its sample, or each one is fixed and re-checked.

Business decisions may stay open; the artefact is done when they are clearly handed over, not when they are guessed.
