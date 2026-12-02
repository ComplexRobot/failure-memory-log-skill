---
name: failure-memory
description: "Use when you make a reasoning mistake, start related work, delegate a task, or ship work that proves wrong. Keeps a one-line log of inference errors and their fixes."
---

# Failure memory

One shared log of reasoning mistakes, one line each. Read it before related work. Add a line when you slip. Close the line when you learn the fix.

Log file: `~/.hermes/memories/MISTAKES.md`. Run `mkdir -p ~/.hermes/memories` if the directory is missing. Appending creates the file.

## What to log

Mistakes that came from your own inference:

- work you judged correct that a test, review or correction later proved wrong
- an assumption stated as fact that turned out wrong
- a misread request or a skipped instruction
- an invented path, flag, URL, API or citation
- a wrong tool or approach
- "done" or "works" claimed without checking

Skip environment failures such as timeouts, flaky services, user cancellations and intentional test failures. Log only when you can say why it happened in a phrase.

## Line format

```
YYYY-MM-DD HH:mm TZ | main or sub | model / effort | open or resolved | what failed | why | solution
```

- One line per mistake. No pipes inside a field, no line breaks, no secrets, tokens or transcript excerpts.
- Get the time with `date '+%Y-%m-%d %H:%M %Z'`.
- `main` for the top-level agent, `sub` for a delegated child.
- Model comes from the `Model:` line of your system prompt, never from config. A main agent reads effort from `agent.reasoning_effort` in `~/.hermes/config.yaml`, which can differ if the session overrode it. A child uses the effort its parent put in its context.
- Solution reads `none yet` while the line is open.

Example:

```
2026-12-01 10:42 PST | main | claude-sonnet-5-5 / high | resolved | guessed marketplace URL for a skill, got 404 | assumed skills have pages like plugins do | skills have no marketplace page, use manage_catalog search
```

## Before related work

Look before you start, never read the whole file.

```bash
grep -i '| open |' ~/.hermes/memories/MISTAKES.md
grep -i -E 'keyword1|keyword2' ~/.hermes/memories/MISTAKES.md
tail -n 30 ~/.hermes/memories/MISTAKES.md
```

If a line applies, say so in one sentence and apply its solution.

## Logging a mistake

1. Grep for the same mistake first. If a line already covers it, do not add another.
2. Append with `echo '<line>' >> ~/.hermes/memories/MISTAKES.md`. Do not use `printf '\n...'`: a leading newline leaves a blank line in the log. Run `tail -n 3` afterwards to confirm one clean line landed.
3. Log it as `open` unless you already have the fix.

When the user invokes this skill with no other request, audit the session: log any slips not yet logged, check the session's lines against the format (time from `date`, model, effort), and remove stray blank lines and duplicates.

A child only appends. It never edits or deletes a line, and it lists every line it added in its final summary.

## Closing a line (main agent only)

When you find the fix for an open line, or a child's summary reports one that you have checked, edit that line in place. Find it with `grep -n`, then use the patch tool with the full old line as `old_string`. Change `open` to `resolved` and replace `none yet` with the fix. Do not append a second line for the same failure.

## Removing duplicates (main agent only)

Two lines with the same failure and the same cause are duplicates. Merge them into one. Keep the earliest timestamp, mark it resolved if either one is, keep the better solution, and delete the rest by patching each extra line to an empty string. Check for duplicates whenever you close a line and after any child reports back, since parallel children can log the same slip.

## Delegating

Before every `delegate_task`:

1. Pick two to four keywords from the task, such as tool names, services, file types or the domain. Grep the log for them and for `| open |`. Keep the lines that bear on the task.
2. Put those lines in the child's `context`, with their solutions, followed by this block. Send the block even when no past line matches.

```
Past mistakes relevant to this task (do not repeat them):
<matching lines, or "none">

Mistake log: if you make a reasoning mistake, append one line to
~/.hermes/memories/MISTAKES.md with echo '<line>' >> that file.
Format: YYYY-MM-DD HH:mm TZ | sub | <model> / <effort> | open | what failed | why | none yet
Model: copy it from the Model line of your own system prompt. Effort: <effort>.
Grep the file for the same mistake first and skip it if present. Never edit or
delete existing lines. List any line you added in your final summary.
```

   When the child's whole reply must be a fixed receipt or schema (a reviewer that returns one verdict line), drop the last sentence of the block and tell the child not to mention the log in its reply. You find its lines with `tail` after it returns.

3. Fill in effort from `delegation.reasoning_effort` in `~/.hermes/config.yaml`, or from the call if it sets one. A model route with its own effort (`delegate_task` `option`) counts as the call setting one: use the route's effort. Do not fill in the model. Config values can differ from what actually runs, so the child reads its own model from its system prompt.
4. When the child returns, compare the model on each line it added with `model` in `~/.hermes/cache/delegation/live/<delegation_id>/manifest.json` and correct any mismatch. The manifest has no effort field, so effort stays as passed. Also correct the second field to `sub` when the child wrote its own id there. Then read the lines it reports, close the ones you can now fix and remove duplicates.
