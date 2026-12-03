---
name: trust-pyramid
description: Keep AI-written code trustworthy when you are the only reviewer. Use when an agent repeats a mistake, when you are about to add a line to your agent instructions file (AGENTS.md, CLAUDE.md, GEMINI.md, .cursorrules, or similar), when setting up checks for a new or messy project, before accepting an agent's "done", or before automating an agent loop. Turns each correction into a code check or a structural fix instead of another instruction. Based on the talk "All Code Is Slop (Except Mine)" by Lauren Tan (poteto).
license: MIT
compatibility: Tool-agnostic. Plain Markdown with no model-specific features. Works with Claude Code, Codex CLI, Gemini CLI, Cursor, Copilot, Zo, or by pasting into any agent's instructions.
metadata:
  author: albertojb
  source-talk: "All Code Is Slop (Except Mine), Lauren Tan (poteto), AI Engineer Code Summit, 2026-11-11"
  source-url: https://www.youtube.com/watch?v=O_zcc6Xl12g
---

# Trust pyramid

For a solo builder. You are the whole pipeline: writer, reviewer, release. You cannot read every line the agent writes, so the project has to catch mistakes without you.

Core rule from the talk: when you correct an agent, do not add another line to your agent instructions file (AGENTS.md, CLAUDE.md, GEMINI.md, .cursorrules, or similar). Make the correction a check that runs in code, or change the code so the mistake cannot happen.

## The three tiers (use the top one that works)

1. **Deterministic.** The code itself.
   - Structure: change the API, folder layout, or helper so the wrong thing is hard to write.
   - Checks: lint rule, type error, test, banned import, banned function. The error message states the root cause and the right fix.
2. **Verification.** Run it and look at proof: screenshot, test output, log, recording. Added later: property tests, model checks, proofs.
3. **Prose.** Agent instructions file, rules, skills. Only for judgment a check cannot express. Keep it short.

The agent copies what is already in the repo. Leftover hacks, dead code, and old patterns teach it to repeat them. Cleaning the repo is part of the fix.

## Mode 1: Correction (run every time you fix an agent mistake)

1. **Name it.** One sentence: what the agent did, why it was wrong.
2. **Worth guarding?** Guard it if it happened twice, or if one occurrence was costly (data loss, broken deploy, security, hours lost). A one-off typo needs only a fix.
3. **Pick the highest tier that works:**
   - Can structure remove the choice? (Wrap it in one helper, ban the raw call, move files so the boundary is obvious.)
   - Can a check catch it? Write it. See `references/recipes.md` for copy-paste checks.
   - Only visible when running? Add a step to the verify script (Mode 3).
   - Otherwise one line of prose, and delete any older line it replaces.
4. **Check message rule.** The failure text says what is wrong, why, and what to do instead. Example: `Raw fetch() found. Use api() in lib/api.ts, it adds auth and retries.` Never just `don't use X`.
5. **Clean old copies.** Search the repo for existing instances of the bad pattern. Fix or delete them in the same change.
6. **Prove the guard.** Show it failing on the bad case, then passing on the fixed repo.
7. **Log it.** One line in `GUARDS.md`: mistake, guard, file. This is the only place corrections get recorded.

## Mode 2: Audit (run once per project, and when the project feels messy)

Takes one session. Output is a short report, then fixes after you approve.

1. List every rule in the project's agent instructions file(s). For each, mark: already enforced, can become a check, needs prose. Propose converting the middle group.
2. Find the project's one-command check. If none exists, create `scripts/check` (or a `check` script in package.json / Makefile) that runs lint, types, and tests. This is the guard every agent run must pass before it says "done".
3. Run the repo against the checks. List the leftovers an agent would copy: dead files, commented-out code, duplicate helpers, deprecated APIs still in use, TODO hacks.
4. Make a baseline. Fix what is cheap. Record the rest as known debt so new checks do not fail on old code (use a baseline or per-folder rules).
5. Add or refresh `FEATURES.md` (Mode 3).

## Mode 3: Verify before "done"

You review evidence, not diffs.

- **Check command.** Agent runs the one-command check and pastes the result.
- **Run the thing.** For UI work: start the app, drive it with a headless browser (Playwright, Puppeteer, or whatever your harness provides), save a screenshot or short recording to `proof/`. For APIs and scripts: run a real call and show the output. "It should work" does not count.
- **Feature map.** Keep `FEATURES.md`: each user-visible feature, how to reach it (click path or command), and what correct looks like. When you say "the thingy in the sidebar", the agent finds it here. Update it in the same change as the feature.
- **Reuse the driver.** Once the agent writes a script that exercises a feature, save it in `scripts/verify/` and reuse it. This saves tokens and can itself be tested.
- **Say what stays unverified.** The agent lists anything it did not run.
- **State diagrams.** For flows with many states (checkout, sync, onboarding), have the agent draw the states and transitions as a Mermaid diagram. Compare it to what you meant before looking at screenshots.

Heavier tools (property-based tests, TLA+ model checking, Lean proofs) are for money, sync, permissions, or algorithms. Most solo projects need only property tests (`fast-check`, `hypothesis`) for a few core functions. Treat them as another layer, not a cure-all.

## Stage guide

| Stage | Do |
|---|---|
| New project | Make `scripts/check`, `GUARDS.md`, `FEATURES.md` on day one. Pick strict types. |
| Spec / plan | Write each acceptance criterion as something you can run or see. |
| Build | Mode 1 on every repeated correction. Delete failed experiments before moving on. |
| Before merge | Mode 3. Review `proof/` and the check output first, diff second. |
| Messy or inherited repo | Mode 2. |
| Before automating | See below. |

## Before automating (cron runs, auto-merge, agent loops)

If your normal edit-and-check loop still produces changes you reject, automation only produces more of them, and costs more tokens. Automate when: the check command passes reliably, verification produces proof without you, and you have not needed to hand-fix agent output in your last several runs. Start by automating the read-only parts (testing a release, reporting bugs) before auto-merging anything.

## Rules of thumb

- **Ban what needs nuance.** If a feature is often misused and each use needs judgment, ban it everywhere except the few files that need it.
- **Name folders for boundaries.** Put server code and browser code in clearly named folders, and add a check that forbids imports across them.
- **Comments are not guards.** Do not let the agent write comments that justify a shortcut. Guidance goes in check messages. Short comments that explain a non-obvious external fact are fine.
- **One correction, one guard.** If you correct the same thing a third time, the guard is missing or too weak.
- **Spend effort on checking.** The speaker reports spending most of her tokens on verification. Checks are cheap to write now because the agent can write them.
- **Track a quality signal.** Count reverts or "had to redo" per week, plus one thing users feel (load time, error count).

## Honest limits

- Figures from the talk (about 11,000 PRs in a month from one team, about 0.5% reverted) are the team's own claims. A revert count misses bugs fixed later.
- The speaker's team took about six months and built a custom framework. Do one recurring mistake at a time.
- Formal methods were called promising, not a silver bullet.
- The solo adaptations (`GUARDS.md`, `FEATURES.md`, `scripts/check`, the guard-worthiness test) are this skill's, not the speaker's.

## Using this in any harness

Nothing here depends on a model or tool. It needs only: read files, run shell commands, edit files. If your harness has no skill loader, paste this file into the agent's instructions or point to it from AGENTS.md. Smaller models do better with one mode at a time, so say which mode to run ("run Mode 1 for this mistake").

## Credit

Independent summary of "All Code Is Slop (Except Mine)" by Lauren Tan ([@poteto](https://github.com/poteto)), AI Engineer Code Summit. Watch the original: https://www.youtube.com/watch?v=O_zcc6Xl12g

Her own agent skills are in [pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT), including `correct`, `no-comments`, `create-verification-skill`, and `statechart`. This skill copies none of their text.
