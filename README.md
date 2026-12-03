# trust-pyramid

An agent skill for solo builders. When an AI agent makes a mistake, you turn the fix into a code check instead of adding another line to your instructions file. You are the only reviewer, so the project has to catch mistakes without you.

It works with any model and any coding agent. It is plain Markdown and needs only the ability to read files, edit files, and run shell commands.

## Credit

This skill is based on the talk **"All Code Is Slop (Except Mine)"** by **Lauren Tan ([@poteto](https://github.com/poteto))**, given at the AI Engineer Code Summit.

Watch it: https://www.youtube.com/watch?v=O_zcc6Xl12g

The ideas come from her talk. The wording is mine, and I copied none of her code or text. The solo-builder parts (`GUARDS.md`, `FEATURES.md`, `scripts/check`, the "is this worth a guard" test, the audit mode) are my additions. Her own agent skills are in [pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT). Go look at those too.

## What it does

Three tiers, top first:

1. **Deterministic.** Change the structure so the mistake is hard to write, or add a lint rule, type, or test whose error message names the root cause and the right fix.
2. **Verification.** Run it and look at proof (screenshots, test output) before accepting "done".
3. **Prose.** Instructions files, only for judgment calls a check cannot express.

Three modes:

- **Correction.** Run it each time you fix an agent mistake.
- **Audit.** Run it once per project. It converts instruction-file rules into checks and finds leftovers an agent would copy.
- **Verify.** Run it before merging. Review proof first, diff second.

`references/recipes.md` has copy-paste checks for any stack (grep), JS/TS (ESLint), and Python (ruff).

## Install

**One command** (needs Node, works with most agents): `npx skills add albertojb/trust-pyramid`

Or copy by hand:

Copy the `trust-pyramid/` folder to wherever your tool reads skills.

| Tool | Location |
|---|---|
| Claude Code | `.claude/skills/` (project) or `~/.claude/skills/` (global) |
| GitHub Copilot CLI | `~/.copilot/skills/` (on Windows `%USERPROFILE%\.copilot\skills\`), then `/skills reload` |
| Zo Computer | `Skills/` |
| Codex, Gemini CLI, Cursor, Windsurf, others | Paste `trust-pyramid/SKILL.md` into your rules, or add a line to AGENTS.md pointing to it |

If your tool has no skills folder, or you are unsure where it reads them, use the paste option. Check your tool's docs for "skills" or "custom instructions".

On Windows, run the bash check scripts with Git Bash and install ripgrep (`rg`).

Then ask your agent: "Use the trust-pyramid skill. Run Audit mode on this repo." With smaller models, name one mode per request.

## Limits

The talk's numbers (about 11,000 PRs in a month from one team, about 0.5% reverted) are the speaker's team's own claims. Her team took about six months and built a custom framework. This skill is the small, solo version. Start with one recurring mistake.

## License

MIT. See `LICENSE`.
