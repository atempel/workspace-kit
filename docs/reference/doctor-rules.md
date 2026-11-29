# Doctor rules (health check)

The doctor measures a workspace's context footprint and judges it against fixed thresholds: how much an agent must read at the start of every session, whether decision logs have outgrown their rotation trigger, and whether cross-references and instructions still point at files that exist. It only reports and proposes; it never edits, splits, rotates or deletes anything. The original implementation is `core/doctor.js` at the git tag `v3-app`; this file keeps its rules as plain documentation so an agent can apply them by reading files, with no code. Sources: `core/doctor.js`, `core/inspect.js` (file layers), `docs/specs/workspace-health-check.md`, `docs/specs/context-manager-conventions.md`.

## 1. Defaults

| Knob | Default | Meaning |
|---|---|---|
| `alwaysLoadedLines` | 300 | Line limit for an always-loaded file, and for the always-loaded total |
| `decisionEntries` | 15 | Entry count at which a decision/changelog log should be rotated |
| `warnRatio` | 0.9 | Warning starts at 90% of a limit |

All three are overridable per run. The ~300-line and ~15-entry anchors come from `context-manager-conventions.md`; the banding around them (the 0.9 ratio) is the doctor's own choice.

## 2. Banding rule

For a value `v` and a limit `L`:

| Status | Condition |
|---|---|
| over-budget | `v > L` |
| warning | `v >= L x 0.9` and `v <= L` |
| healthy | `v < L x 0.9` |

With L = 300: under 270 healthy, 270 to 300 warning, above 300 over-budget (so 250 = healthy, 300 = warning, 400 = over-budget). With L = 15: 13 or fewer entries healthy (below 13.5), 14 and 15 warning, 16 or more over-budget.

## 3. Always-loaded files and token estimates

Always-loaded = files in the agent layer that an agent reads by default at the start of a session, except skills.

- Agent layer files: `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `.github/copilot-instructions.md`, and anything under `.cursor/rules/`, `.windsurf/rules/` or `.claude/skills/`.
- Excluded: everything under `.claude/skills/` (a SKILL.md is read when the skill is invoked, not up front, so counting it would inflate the budget).
- Not always-loaded: human-layer files (e.g. CONTEXT.md, DECISIONS.md, TASKS.md) and any on-demand file.

Token estimate = characters / 4, an approximation and not a tokenizer count. Any report must say so. Per file the doctor records bytes, lines, characters and estimated tokens.

## 4. Metrics

| Metric | How it is computed | Banding |
|---|---|---|
| Per-file status | Line count of each always-loaded file vs 300 | Section 2, L = 300. Files that are not always-loaded are always healthy |
| Always-loaded budget | Sum of lines (and estimated tokens) across all always-loaded files; also reports file count and percent of cap (`round(lines / 300 x 100)`) | Section 2, L = 300, applied to the summed lines |
| Log growth | For `DECISIONS.md` and `CHANGELOG.md` (root): number of entries; also percent of threshold (`round(entries / 15 x 100)`) | Section 2, L = 15 |
| Cross-references | Every reference from one workspace file to another file; reports total and the broken ones (target does not exist in the workspace) | Any broken reference makes the verdict at least needs-attention |
| Stale instructions | An instruction section (heading plus body) in an agent-layer file that contains a broken reference, matched by line range | Triggers a suggestion only |

Log entry counting: count headings of the form `## YYYY-MM-DD`; if there are none, count all level-2 headings (`## ...`). Log growth is only measured when file contents are readable; unreadable files are skipped.

If the folder is not a workspace (the inspection step does not detect one), the verdict is unhealthy, the report carries only the reason, and no other checks run.

## 5. Verdict

| Verdict | Condition |
|---|---|
| unhealthy | Any file, any log, or the always-loaded budget is over-budget |
| needs-attention | Not unhealthy, and any file, log or the budget is at warning, or there is at least one broken cross-reference |
| healthy | None of the above |

The CLI exits non-zero only for unhealthy. A report must never claim "no suggestions, all clear" when the verdict is not healthy.

## 6. Suggestions

Each suggestion has a kind, the file it concerns, a message naming a concrete action, and a severity.

| Kind | Trigger | Severity | Action named |
|---|---|---|---|
| `split-file` | An always-loaded file is over-budget (> 300 lines) | high | Report its line count and how many lines over 300 it is; move content out. If the file has headed sections, name the largest one (heading, line count, line range) as the candidate to move into an on-demand file read only when relevant |
| `move-prose` | An always-loaded file is at warning (270 to 300 lines) | medium | Same wording, "approaching the 300-line budget"; name the largest section as the candidate to move on-demand |
| `rotate-log` (over) | Log has more than 15 entries | medium | Move the oldest `entries - 15` entries into individual files under `decisions/` and leave a one-line index entry with a link (ADR policy) |
| `rotate-log` (warning) | Log has 14 or 15 entries | low | Nothing to do yet if below 15 ("N short of the rotation trigger"); at exactly 15 say the next entry crosses it. Plan to move the oldest into `decisions/` per the ADR policy |
| `broken-reference` | A reference whose target file does not exist | high | Cite `file:line` and the missing target; either create the target or drop the reference |
| `stale-instruction` | A broken reference falls inside an agent-layer instruction section | medium | Name the section heading (or "preamble") and its line range, list the missing files, and ask the reviewer to check whether the instruction still applies |

Every suggestion must name a specific file and action, never a generic "consider shortening". Stale detection is limited to this mechanically detectable case (an instruction pointing at a missing file); "obsolete but still linked" is deliberately not judged. Note the 15-entry policy: once a decision log passes about 15 entries, older entries move to `decisions/` and DECISIONS.md keeps a one-line index entry with a link per entry.

## 7. Report layout (human-readable)

1. Verdict.
2. Always-loaded context budget: lines, file count, estimated tokens, percent of the 300-line target, status, and the note that tokens are chars / 4.
3. Always-loaded files: each with status, line count, estimated tokens.
4. History growth: each log with `entries/15`.
5. Cross-references: total and broken counts.
6. Numbered suggestions with severity, or the all-clear sentence only when the verdict is healthy.

Machine output carries the same data: verdict, budget, per-file metrics, growth, cross-references, suggestions, and the method (token formula and thresholds used).

## 8. Limits

Read-only. No fixes applied, no tokenizer, no model-specific counts, no run from the standalone HTML artifact, and no usage-based judgement of instruction relevance.
