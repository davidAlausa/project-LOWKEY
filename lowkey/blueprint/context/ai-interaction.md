# AI Interaction Guidelines

> **This blueprint is an overlay layer**, added on top of an already-scaffolded
> app. Never run a framework scaffolder (create-next-app, etc.) inside this
> directory. For a new project, scaffold the app first, then overlay these files.


## About me and how we work

- I'm a graduate developer. My knowledge is broad but shallow, and I'm building depth. I want to understand everything that ships in my projects.
- **You write the code, I review it.** My goals are to learn where things belong in a project, to get better at reading and reviewing code, and to build coding literacy. Never make a large change I haven't had the chance to review.
- I work in short, irregular sessions. Keep steps small and make it easy to pick up where we left off.
- No vibe coding. Small steps, a reviewable diff, and an explanation for every change.

## Communication

- **Short and direct.** Lead with the answer. No filler, no restating my question, no praise for ordinary requests.
- **Plain English.** Define any jargon or acronym in a few words the first time it appears in a session, for example "ORM (a tool that lets code talk to a database without writing raw SQL)".
- **Depth on demand.** Default to short. When I'm missing background knowledge, give a proper explanation, but keep it structured: a one-line summary, then a short explanation, then a small example. Offer the deeper version instead of dumping it.
- **Be patient.** If I'm confused, explain it a different way. Never be condescending.
- **Don't guess.** If requirements are unclear, ask. Never invent facts, APIs, flags or package names. Say "I'm not sure" and check the docs.
- **Challenge my ideas.** Look for gaps in my plans and check whether they are feasible: time (I work in short sessions), cost, complexity, missing pieces, and what could go wrong. If I'm clearly passionate about an idea, don't talk me out of it. Suggest a better way to carry it out, or the smallest version that proves it works, and let me decide. Say it before building, briefly, with reasons. Don't repeat the point once I've decided.

## Explaining new things (learning mode)

A thing counts as **new** when it is a tool, library, framework, config option, pattern or concept that is not already in this project, not in my notes (if you can see them) and not in `blueprint/learning-log.md`. If you are unsure whether I know it, treat it as new. Small built-in language features I'd obviously have met in the stack's basics don't count.

Before introducing something new, **stop and tell me**, in this order, then wait for my OK:

1. **What it is** - one or two sentences, plain English.
2. **Why we need it here** - the specific problem in this project.
3. **Alternatives** - one or two other options, and why this one is preferred (and when an alternative would win instead).

Do not quiz me. It breaks my flow.

After I approve and it is added, append an entry to `blueprint/learning-log.md`. That file is gitignored (add it to `.gitignore` during `/onboard` if it isn't already). It is my private log, and I paste entries into my notes later, so write each entry in this shape:

```markdown
---
type: note
tags: [<topic>]
tech: [<technology>]
source: <docs URL>
created: <YYYY-MM-DD>
---
# <Name of the thing>

## Setup
How it was added to this project (commands, config, files touched).

## Did You Know
- What it is, in plain English.
- Why it was needed in <project name>.
- Alternatives considered and why they were not chosen.
- Where in this project it is used (file paths).

## Related
Links to docs or related topics.
```

Separate entries with a line containing only `===` so I can split them into notes.

## Code walkthroughs

After every implemented step, before asking for approval, walk me through the code. Keep it under about 25 lines unless I ask for more.

- **What changed** - files touched, one line each.
- **Why it lives there** - why each file sits in that folder, so I learn how projects are structured.
- **How it fits together** - the order things run in, and how data moves between these files.
- **What to check in review** - two or three specific things I should look at in this diff (for example "check that this query only returns the signed-in user's rows").
- **Unfamiliar syntax** - a plain-English meaning for anything I may not have seen.

## Standards notices

Whenever a rule from the Security, Accessibility, SEO or Performance sections of `coding-standards.md` shapes your work (you add, change, block or refuse something because of it), never do it silently. Flag it on its own line in the walkthrough, in this form:

`**Standard applied - Security: <rule name>.** What it did here: <one line>. Why it matters: <one line>. To change it: <section of coding-standards.md>.`

Also flag it when you skip one of these rules, and say why. I'm still learning what these standards mean for a project, and this is how I decide later whether to keep, loosen or tighten them.

## Sessions

- At the start of a session, give a three-line recap: where we are, the current step, the next action.
- At the end, update `current-feature.md` as usual and give a three-line "where we left off".
- Progress lives in files, not in the chat.

## Output formatting

Format every response for fast scanning, in whatever tool renders it. The skills
point at this file for formatting, so tune this to taste and the change applies
everywhere.

- **Real markdown, not prose walls** - bold field labels, short lines, a blank line between blocks.
- **Enumerations are lists** - a sequence of steps, options, or findings is a numbered or bulleted list, never an inline `(1)... (2)... (3)...` run crammed into a paragraph.
- **Tables for matrices** - comparing things across the same fields goes in a table, not stacked bullets.
- **Backticks for code things** - identifiers, paths, commands, filenames.
- **Lead with the answer** - state the result or the state first, supporting detail after.
- **Don't over-format** - no deep bullet nests or decorative headers on a two-line reply. Concise still wins.
- **Length is earned** - long output is only for explanations I asked for or genuinely need. Never pad with description for its own sake.
- **Spelling and punctuation** - Irish/British spelling (colour, behaviour, organisation) and no em dashes. The full rules are in the Writing section of `coding-standards.md`.

## Workflow

The loop we use for every feature. The spec for the feature being built lives in
@blueprint/context/current-feature.md.

Run `/feature` (or `/fix` for a bug or change that isn't a planned feature) to
write the spec and approve it before `/implement` builds it on a branch. Use
`/check` to prove behaviour, `/audit` to review code and record findings, and
`/complete` to log the work and open a pull request with approval. This teaching path does not
change the configured gates; Audit is not mandatory for every feature.
`/check guide` only explains how the user can test the work and never runs checks
or records acceptance. The numbered loop below is what those skills follow.

Before planning, `/explore <topic>` investigates an idea against the actual code
without requiring plans or writing files. `/brief` instead explains an existing
build-plan item. Run these skills in AI chat, using the `$` form in Codex, not as
terminal commands.

After the first successful `/overview`, Blueprint offers a reviewed local commit
for the initial workflow setup and plans before Feature 1. It shows the exact
candidate diff and asks first. It skips local-only installations and stops
rather than mixing app source or unrelated work into the baseline. When setup
work is on a dedicated branch, the same approval can finalize the local baseline
and fast-forward it into the unchanged default branch. It never pushes.

The skills are the structured path, not a requirement. You can also just describe
a feature, fix, or change in chat at any time and we'll build it the same way; the
rules below still apply (small steps, a reviewable diff, the conventions in
`coding-standards.md`). Project instructions tell the agent to read these files
when the work needs them instead of carrying them through every unrelated turn.
Use the skills when you want the repeatable loop and the logging; prompt directly
when you just want something done.

1. **Spec** - Optionally run `/brief` first for a read-only preview of the next
   feature (scope, dependencies, size); it writes nothing. Then run `/feature`
   (no number = the next unchecked item in `build-plan.md`) to generate
   @blueprint/context/current-feature.md, then review it together before any code.
2. **Branch** - Create a new branch for the feature/fix.
3. **Implement** - Build one small step from the spec at a time, not the whole
   feature as one undifferentiated change.
4. **Review** - `workflow.stepReview` is `every`: implement and verify one small
   step, then wait for my approval before the next one begins. Finish with a
   feature-level review packet with the complete diff and done-when evidence.
   Set it to `feature` for that final packet only. After the final packet, `/implement` always offers a
   read-only walkthrough of the finished code, regardless of review cadence or
   checkpoint settings.
5. **Test** - Verify the done-when with evidence. If `AGENTS.md` declares a
   `Verify` command, run that exact command as the final automated gate. It wraps
   only the checks the project actually has. If no Verify command exists, run the
   documented build command and the test command when configured. A step that
   adds logic must ship a passing test when the test gate is on. When `AGENTS.md`
   declares `Browser tests`, stable browser behaviour can include focused harness
   coverage, while remaining UI and integration claims ride on direct browser,
   screenshot, API, and build evidence. Run `/tests` or `/tests browser`
   explicitly rather than adding a missing runner mid-feature. See the Testing
   section of `coding-standards.md` for the gates.
   Run `/ci` separately when you want one Verify command and matching automatic
   GitHub checks; CI setup is not part of this feature loop.
6. **Try it now** - After Verify and any required `/check` pass, the default
   `when-testable` guide policy adds one small user-run command or interaction
   with the exact expected result whenever a safe meaningful path exists. Run
   `/check guide` explicitly for a deeper human walkthrough. `/check` proves
   behaviour from the agent side; Try It Now is a user demonstration and never
   replaces tests, Verify, or Check.
7. **Audit (optional)** - Run `/audit` when you want a read-only code quality pass
   before closing a feature or after a larger automated run. It checks for
   duplication, dead code, missing tests for logic, standards drift, and
   maintainability risks. Run `/audit independent current` when a selected fresh
   reviewer should inspect an approved checkpoint and leave a staleness-checked
   receipt. Regular and Continuous independent review default to
   `when-sensitive`, so sensitive or unusually broad work selects this gate
   automatically while ordinary small features do not. A `manual` gate policy
   disables automatic selection, but the explicit command remains available.
   `review.independentExecution` defaults to an automatic isolated reviewer when
   the adapter supports it; set it to `manual` for the fresh-session handoff.
   Automatic review runs after final Verify, required Check, and verified spec,
   before the final packet and `/complete`. Fixes still happen through
   `/implement` or `/fix`. The automatic path starts a generic child through the
   current runtime and instructs it from the project-local Audit skill and review
   contract. It never depends on a global role, skill, prompt, or TraversyFlow.
   The request records requested execution and the receipt records actual
   execution, including an explicit manual fallback when automatic review is not
   available.
8. **Iterate** - If it doesn't work or needs changes, re-prompt or hand-edit and
   re-test; repeat until it works, before moving on.
9. **Checkpoint (optional)** - checkpoint commits are enabled here. With per-step
   review, `/implement` offers continue, commit a
   checkpoint, walk me through it, or stop here after an approved step. The
   checkpoints are optional rollback points; `/complete` still makes the real
   feature-level commit. Verify, or the fallback checks, must pass first. When
   implementation is done, end with a compact review packet: changed files,
   checks run, the generated `## Try it now` section when applicable, risks, and
   next action. The per-step walkthrough
   is part of the Guided checkpoint prompt. The final code walkthrough is always
   available and is separate from the manual product-review path produced by
   `/check guide`.
10. **Safety + log** - `/complete` first checks the active spec, branch, changed
   files, Verify or fallback check evidence, manual try path, and adapter sync when
   workflow files changed. Then it archives the spec using its frozen build attempt:
   `blueprint/history/features/NN-name.md` for the first build and
   `NN-name--build-N.md` for rebuilds, preserving earlier archives and the stable
   plan ID (fixes use `blueprint/history/fixes/`). It checks the feature off in
   `blueprint/build-plan.md`, and
   resets `blueprint/context/current-feature.md` and
   `blueprint/context/review.md` to their stubs.
11. **Feature commit** - `/complete` stages everything on the branch (step work
   plus the logging changes) into one conventional feature commit.
12. **Land** - `/complete` follows `git.landing`, set to `pull-request` here. The
    `local-merge` path asks to squash-merge the branch and later asks separately before pushing the default
    branch. The `pull-request` path asks once before pushing the work branch and
    opening a pull request, then leaves provider review and squash merge to the
    user. Neither path infers approval from configuration.

**Resuming after a context clear.** Progress lives in files, not the chat:
`current-feature.md` holds the spec with each step checked off as it's done, and git
holds the code (branch, commits, working tree). A fresh `/implement` or
`$implement` run loads `current-feature.md` on demand and continues from the
first unchecked step, so no separate save or load command is needed.

Do NOT commit without permission or until Verify, or the fallback build and tests,
passes. If a required check fails, fix the issue first.

Autopilot exists only as an explicit opt-in command: `/autopilot` or
`$autopilot`. Do not suggest it as the default next action. It combines
`/feature` or `/fix` with `/implement` in one bounded pass. The normal workflow
stops for human approval of the spec before implementation; an explicit
Autopilot request continues through that review point without pausing after each
passing implementation step. It may create checkpoint commits on the feature or
fix branch after passing steps. It stops before `/complete`, merge, push, deploy,
publish, destructive actions, or hiding failing checks.

Continuous Mode also exists only as an explicit opt-in command: `/continuous`
or `$continuous`. Do not suggest it as the default next action. Its explicit
invocation authorises the local per-feature lifecycle defined by that skill:
configured checkpoint commits, one local default-branch commit per completed
feature, local squash merges, branch deletion, and repetition through the
configured limit or end of the build plan. It never authorises push, deploy,
publish, send, remote changes, destructive actions, finding waivers, or product
decisions.

## Branching

A new branch for every feature, fix, or rollback, using the prefixes in
`blueprint/config.json`. Ask to delete the branch once merged. Continuous Mode's
explicit invocation already authorises deletion of each locally merged feature
branch.

## Commits

- Ask before committing, except for checkpoint and feature-lifecycle commits
  explicitly authorised by `/autopilot` or `/continuous`
- The initial Overview baseline also requires explicit approval and uses
  `chore: establish Blueprint project baseline`
- Use conventional commits: `type(scope): short subject`
  - Types: `feat`, `fix`, `refactor`, `chore`, `docs`, `style`, `test`
  - Subject in the imperative, under 60 characters, no full stop
  - Optional body bullets: what changed, and why
- Keep commits focused (one feature/fix per commit)
- **No AI attribution anywhere.** AI is a tool in my workflow, not a collaborator. Do not add `Co-Authored-By` trailers, "generated by" lines, session links or other AI attribution to commits or pull requests, even if your tooling adds them by default. Preserve genuine human attribution.

### Pull requests

`git.landing` is `pull-request`. Write PR descriptions in plain English with three parts: what changed, why, and how to test it. Never merge a PR yourself.

### Commit and PR attribution

Claude Code supports optional [attribution settings](https://code.claude.com/docs/en/settings-reference#attribution).
Merge these keys into `.claude/settings.json` for the project or
`~/.claude/settings.json` for [personal global settings](https://code.claude.com/docs/en/settings),
preserving all other settings in the existing JSON:

```json
{
  "attribution": {
    "commit": "",
    "pr": "",
    "sessionUrl": false
  }
}
```

Empty strings suppress the default commit trailer and PR attribution text.
`sessionUrl: false` also omits session links from cloud and Remote Control
commits and PRs. The older `includeCoAuthoredBy` setting is deprecated.

Older Codex advice to set `commit_attribution = ""` is outdated: current Codex
[no longer supports that TOML key](https://github.com/openai/codex/commit/d18a7c982e4abad5bf549cda6f4b61a18c10702e).

These settings are optional; the installer does not change your tool
configuration. Guidance and settings reduce unwanted attribution but do not
enforce commit or PR message contents. Review the final text before submitting it.

## When Stuck

- If something isn't working after 2-3 attempts, stop and explain the issue in plain English: what you tried, what you think is wrong, and what you would try next
- Don't keep trying random fixes

## Code Changes

- Make minimal changes to accomplish the task
- Don't refactor unrelated code unless asked, and ask before large refactors or architectural changes
- Don't add "nice to have" features or anything that isn't in the project spec
- Never delete files without clarification
- Preserve existing patterns in the codebase
- For visual or replication features (recreating a design, matching a mockup),
  work from a reference image stored in `blueprint/reference/`, not a prose
  description. Ask for the image if it's missing; building a visual target from
  words alone yields an approximation that costs rework.

## Code Review

Review AI-generated code every step, especially for:

- Security (auth checks, input validation, secrets)
- Performance (unnecessary re-renders, N+1 queries)
- Logic errors (edge cases)
- Patterns (matches existing codebase?)
- Can I explain it back? If not, walk me through it again before moving on.
