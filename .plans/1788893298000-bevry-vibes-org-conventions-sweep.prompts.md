# Prompts — bevry-vibes org-wide conventions sweep (1788893298000)

The maintainer's directives that produced
[1788893298000-bevry-vibes-org-conventions-sweep.md](./1788893298000-bevry-vibes-org-conventions-sweep.md),
paraphrased compactly; wording follows the session.

## Original request

Apply the retroactive wrapping-rule convention change (from
`bevry-vibes/skills` `conventions.md`) to all `bevry-vibes/*` projects,
and make sure each project is up to date with the bevry-skills repo
conventions. Give a plan before implementing.

## Survey findings (used to scope the plan)

13 repos, none archived. Five need wrapping re-flow, ten need
conventions-sync, agent-detect already done this session.

## Clarifying answers

1. **Delivery** — Branch + PR per repo (not direct-to-main).
2. **Wrap scope** — Prose only: skip LICENSE text, `.plans/`/`.kilo/plans/`
   plan archives, and `*.prompts.md`/session-summary transcripts.
3. **Repo scope** — All 13, light-touch special cases (skills = minimax.md
   only; package-managers = PLAN.md only; PowerShell repos = minimal
   AGENTS.md + config sync).

## Follow-up directives (in order)

1. Use `deepseek` / `deepseek-v4-flash` for re-breaking, not
   `ollama/glm-5.3-flash:cloud`.
2. Keep the local `~/Projects/vibes/*` repos up to date during the
   process (work in the local clones, not throwaway `/tmp` clones).
3. Track repo-agnostic patterns that could become generic skills —
   e.g. a `build.md` for the Tauri/menubar/open-at-login work shared by
   aural-keyboard, command-centre, and sumba-bisa — and handle those
   upstream in a follow-up after this batch (do not upstream mid-sweep).
4. In every repo, move `.zcode/plans/*` and `.kilo/plans/*` into
   `.plans/*`.
5. aural-keyboard has moved a lot since the survey — its `meta.md` is
   already resolved into `commits.md`; note anything generic in it as an
   upstream candidate rather than re-migrating it.
6. Save this plan (and the session's temp scripts/notes) into the skills
   repo so a fresh session can resume: the plan under `.plans/`, the
   tooling + lessons under `.temp/`.
