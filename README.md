# failure-memory-log

**A short notebook your AI agents keep about their own mistakes, so they stop making the same ones twice.**

When an agent misreads a request, invents a file path or says "done" without checking, it writes one line to a shared log. Next time it starts similar work, it reads that line first. Subagents get the relevant lines handed to them before they begin.

It is a single skill file. There is no plugin, no database and no background process.

---

## What you get

- **One log, one line per mistake.** Easy to read, easy to grep, easy to edit by hand.
- **Fix tracking.** A new mistake starts as `open`. When someone finds the fix, the same line is updated to `resolved` with the solution written in.
- **Model and effort on every line.** You can see which model, at which effort level, made which kind of mistake.
- **Subagents included.** Before delegating, the main agent looks up past mistakes that relate to the task and passes them to the child. Children log to the same file.
- **No duplicates.** The main agent merges repeat entries instead of letting the file grow.

## What the log looks like

```
2026-12-01 10:42 PST | main | claude-sonnet-5-5 / high | resolved | guessed marketplace URL for a skill, got 404 | assumed skills have pages like plugins do | skills have no marketplace page, use catalog search
2026-12-02 14:05 PST | sub  | claude-sonnet-5-5 / max  | open     | reported tests passing without running them | trusted the code diff instead of the output | none yet
```

Each line has seven fields.

| Field | Meaning |
|---|---|
| Time | When it happened |
| `main` or `sub` | Top-level agent or a delegated subagent |
| Model / effort | What made the mistake |
| `open` or `resolved` | Whether a fix is known |
| What failed | The mistake, in a phrase |
| Why | The cause, in a phrase |
| Solution | The fix, or `none yet` |

## Install

This skill is written for [Hermes Agent](https://hermes-agent.nousresearch.com/docs). Clone it into your skills folder.

```bash
git clone https://github.com/ComplexRobot/failure-memory-log-skill ~/.hermes/skills/failure-memory-log
```

Start a new session and the skill is available as `failure-memory`.

The log lives at `~/.hermes/memories/MISTAKES.md`.

## Use it

You don't have to do anything. The skill tells the agent when to act.

| Moment | What the agent does |
|---|---|
| Starts related work | Searches the log for open lines and keyword matches, then applies any fix it finds |
| Makes a reasoning mistake | Checks the log for the same mistake, then appends one line |
| Finds a fix | Edits that line in place, from `open` to `resolved` |
| Delegates a task | Greps the log, puts the relevant lines in the child's context, and tells the child how to log. If the child must return a fixed reply (such as a one-line verdict), the child is told not to mention the log and the parent reads its lines with `tail` |
| A child finishes | Checks the child's model against the delegation manifest, fixes the `main`/`sub` field if the child wrote its own id, closes fixable lines and merges duplicates |
| You invoke the skill with no other request | Audits the session: logs slips not yet logged, checks lines against the format, and removes blank lines and duplicates |

### Make it automatic

A skill loads when the agent decides it matches. To make logging a habit in every session, add a line to your agent's memory such as:

> Before every task and before delegating, I check the `failure-memory` log (~/.hermes/memories/MISTAKES.md) for related past mistakes. When I make a reasoning mistake, I add it to the log.

### Check the log yourself

```bash
grep '| open |' ~/.hermes/memories/MISTAKES.md    # unsolved mistakes
tail -n 20 ~/.hermes/memories/MISTAKES.md         # most recent
```

## What counts as a mistake

The log is for errors in the agent's own reasoning.

- Work judged correct that a test, review or correction later proved wrong
- A wrong assumption stated as fact
- A misread request or a skipped instruction
- An invented path, flag, URL, API or citation
- A wrong tool or approach
- "Done" or "works" claimed without checking

Timeouts, flaky services, cancelled commands and intentional test failures stay out.

## Good to know

- **Effort is not verified.** A delegation manifest records the child's model but not its effort. The effort field is the value the parent passed in. When a delegation uses a model route with its own effort, that route's effort is the one logged.
- **Appending carefully.** Agents append with `echo`, not `printf '\n...'`, because a leading newline leaves a blank line. They run `tail -n 3` afterwards to confirm one clean line landed.
- **Only the main agent edits.** Children append and never change existing lines. This keeps parallel subagents from overwriting each other.
- **Plain text.** Open the file, fix a line, delete one. The skill doesn't care.

## Where this comes from

This started as the [failure-memory-log](https://clawhub.ai/voidlight00/failure-memory-log) skill (v1.0.0) by voidlight00 on ClawHub. The original logged environment errors in a multi-field template. This version was rewritten for Hermes. It logs reasoning mistakes only, uses one line per entry, tracks whether each is fixed, and feeds past mistakes to subagents. It is an independent copy and isn't affiliated with the original.

## License

[MIT-0](LICENSE). Use it however you like, no attribution required.
