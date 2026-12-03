# Plan — bevry-vibes org-wide conventions sweep

Status: **executed and merged 2026-09-09** — all 12 actionable repos swept; one PR per repo, all merged. Branch everywhere: `conventions/wrap-reflow`. The reusable tooling now lives in its own repo: [bevry-vibes/reflow](https://github.com/bevry-vibes/reflow) (`reflow.py`, `rebreak.py`, `lessons.md`) — skills' `.temp/` copies were removed as superseded.

| repo | PR | what landed |
|---|---|---|
| skills | bevry-vibes/skills#1 | minimax.md re-flow |
| aural-keyboard | bevry-vibes/aural-keyboard#2 | 16-file re-flow (md + Rust comments) + AGENTS.md kilo→plans/conventions; `.zcode` stale draft removed; local commits.md flagged stale (pins a Cline trailer, says agent-detect unavailable — it works now). **CI:** first run failed all 3 platforms — the re-break dropped the 2-space doc-list continuation indent in system.rs (clippy `doc_lazy_continuation`, `-D warnings`); fixed in 7eab004, CI green |
| automate-apple-shortcuts-automations | bevry-vibes/automate-apple-shortcuts-automations#1 | 3 md re-flow + .gitignore dup CUSTOM dropped |
| image-cleanup-for-icons | bevry-vibes/image-cleanup-for-icons#1 | DESIGN.md + process.py re-flow (compileall green) + bevry-labs→bevry-vibes refs |
| package-managers | bevry-vibes/package-managers#1 | PLAN.md re-flow only; **origin retargeted bevry-labs→bevry-vibes** |
| tts-comparison | bevry-vibes/tts-comparison#1 | AGENTS.md org refs |
| sumba-bisa | bevry-vibes/sumba-bisa#1 | AGENTS.md org refs (default branch is `master`) |
| zig-sqlite-compare | bevry-vibes/zig-sqlite-compare#1 | org refs (incl. AGENTS.md) + .editorconfig/.gitattributes pulled + .gitignore base+CUSTOM; **origin had a typo: `bevry-vibe`** |
| command-centre | bevry-vibes/command-centre#1 | AGENTS.md kilo.md→plans.md; `.zcode` stale draft removed; plan archive renamed to the epoch convention (`.plans/1788549940000-implementation-plan.md` + companion; epoch = file creation date 2026-09-05) with AGENTS.md pointers updated |
| kagi-assistant-client | bevry-vibes/kagi-assistant-client#1 | skills URLs /blob/master/→/blob/main/ |
| windows-battery-safety | bevry-vibes/windows-battery-safety#1 | minimal AGENTS.md added |
| windows-natural-scrolling | bevry-vibes/windows-natural-scrolling#1 | AGENTS.md + configs restored base+CUSTOM + missing .gitignore + menu.ps1 stale org URL |

agent-detect: no-op (already conformant). `.kilo/plans/` no longer existed anywhere; `.zcode/plans/` remnants were gitignored drafts superseded by landed `.plans/` copies. Tooling fixes this run (see `.temp/lessons.md`): reflow.py now treats `//!` as a distinct marker and blockquotes as structural.

## Goal

Two things, applied across every repo in the `bevry-vibes` GitHub org (13 repos, none archived):

1. Retroactively apply the `conventions.md` wrapping rule — unwrap all width-driven prose wrapping and re-break at sentence/clause boundaries for legibility.
2. Bring each repo up to date with the current `bevry-vibes/skills` conventions (AGENTS.md pointers, base config files, plan-archive layout, splat naming).

## Survey snapshot (2026-09-09)

| repo | lang | wrap class | conventions-sync needed |
|---|---|---|---|
| agent-detect | Zig | mixed (root docs DONE; `.plans/` archives wrapped) | none (already conformant this session) |
| skills | — | mixed (`minimax.md` wrapped) | source — re-flow its own `minimax.md` |
| aural-keyboard | Rust | wrapped (DESIGN/README/meta) | stale `kilo.md` ref, old `meta.md` pattern, `.kilo/plans/` |
| automate-apple-shortcuts-automations | Python | wrapped (DESIGN/README/AGENTS) | dup CUSTOM block in `.gitignore` |
| image-cleanup-for-icons | Python | mixed (DESIGN wrapped) | stale `bevry-labs/skills` + wrong `agent-detection` slug |
| package-managers | Python | mixed (PLAN.md only) | bespoke governance (light-touch: PLAN.md only) |
| tts-comparison | HTML | long-line (conformant) | stale `bevry-labs/skills` org |
| sumba-bisa | TypeScript (master) | long-line | stale `bevry-labs/skills` org |
| command-centre | TypeScript | long-line | retired `kilo.md` ref |
| kagi-assistant-client | Python | long-line | `/blob/master/` URLs |
| zig-sqlite-compare | Zig | long-line | stale org; missing `.editorconfig`+`.gitattributes`; bespoke `.gitignore` |
| windows-battery-safety | PowerShell | long-line | no AGENTS.md |
| windows-natural-scrolling | PowerShell | long-line | no AGENTS.md; MODIFIED `.editorconfig`/`.gitattributes`; missing `.gitignore` |

## Decisions (ratified with maintainer)

- **Deliver**: branch + PR per repo (`gh pr create` against the default branch). Do not merge.
- **Work surface**: operate in the local clone `~/Projects/vibes/<repo>` (clone there first if absent); `git pull` latest before branching; leave each local repo on its PR branch.
- **Wrap scope**: authored prose only. LICENSE text, plan archives (`.plans/`, `.kilo/plans/`, `.zcode/plans/`), and `*.prompts.md` / session-summary transcripts stay verbatim.
- **Repo scope**: all 13, light-touch special cases — skills (only `minimax.md`), package-managers (only `PLAN.md`, leave its bespoke governance), the two PowerShell repos (add a minimal AGENTS.md + sync configs).
- **Re-break model**: `deepseek` provider / `deepseek-v4-flash` model, via the `pi` CLI (`--no-tools --no-session --no-context-files --thinking off`). Not ollama/glm.
- **Plan archives**: every repo — `git mv` tracked `.zcode/plans/*` and `.kilo/plans/*` into `.plans/` (check both dirs in EVERY repo; the survey did not enumerate `.zcode/plans/`).
- **Generic skills candidates**: collect (do not upstream) — see the tracking section.

## Pipeline (recreate once, reuse per repo)

1. `cd ~/Projects/vibes/<repo>`; `git checkout <default>`; `git pull`; branch `conventions/wrap-reflow`. Re-measure the repo's state on this fresh pull (survey is stale, especially aural-keyboard).
2. Plan-archive consolidation: `git mv` tracked `.zcode/plans/*` and `.kilo/plans/*` → `.plans/`; update path references; drop now-empty dirs if nothing else tracked.
3. Deterministic unwrap — join width-wrapped blocks (signature: multi-line, longest raw line 50–100), preserving fences/tables/lists/headings; **markdown mode** for `.md`, **comment mode** for code comments (`#` for Python/PowerShell, `//`/`///`/`//!` for Rust, `//` for Zig, `/** */` for TypeScript). Exclude LICENSE + plan archives + transcripts by path/name.
4. `deepseek-v4-flash` re-breaks joined segments at sentence/clause boundaries via `pi --provider deepseek --model deepseek-v4-flash …` with numbered `<<<SEG id>>>`/`<<<END id>>>` markers, "output between markers, nothing else", and per-segment validate/retry/fallback (strip any code fences pi wraps the reply in).
5. Whitespace-normalization invariant at every stage — normalized content byte-equal to the original (only break positions change). Any mismatch aborts the file.
6. Conventions sync (per repo below); then commit using that repo's own `commits.md` convention + `agent-detect trailer co-author` from `/Users/balupton/Projects/vibes/agent-detect/zig-out/bin/agent-detect`; `git push -u origin <branch>`; `gh pr create`.

## Per-repo actions

### Re-flow + sync (5)
- **skills** — re-flow `minimax.md` only.
- **aural-keyboard** (Rust) — re-flow `DESIGN.md`, `README.md`, `meta.md` (if it still exists); sync: `.kilo/plans/`→`.plans/`; replace retired `kilo.md` ref with `plans.md`; add `conventions.md`/`plans.md` pointers; **`meta.md` is already resolved into `commits.md` in recent commits** — on fresh pull, fold any leftover and retire it, noting anything generic as an upstream candidate. Measure + re-flow Rust code comments if wrapped.
- **automate-apple-shortcuts-automations** (Python) — re-flow `DESIGN.md`, `README.md`, `AGENTS.md`; sync: remove duplicated empty CUSTOM block in `.gitignore`; `.kilo/plans/`+`.zcode/plans/`→`.plans/`. Python `#` comments if wrapped.
- **image-cleanup-for-icons** (Python) — re-flow `DESIGN.md`; sync: `bevry-labs/skills`→`bevry-vibes/skills`, `bevry-labs/agent-detection`→`bevry-vibes/agent-detect` in AGENTS.md; plan-archive migration if applicable.
- **package-managers** (Python) — re-flow `PLAN.md` only; leave bespoke AGENTS.md/configs untouched; plan-archive migration if applicable.

### Sync only (7, already long-line conformant)
- **tts-comparison**, **sumba-bisa**, **zig-sqlite-compare** — `bevry-labs/skills`→`bevry-vibes/skills` (and zig-sqlite-compare's `bevry-labs/agent-detect` slug); zig-sqlite-compare also: pull `.editorconfig`+`.gitattributes` from bevry/base, make its bespoke `.gitignore` base+CUSTOM.
- **command-centre** — retired `kilo.md` ref → `plans.md`; plan-archive migration if applicable.
- **kagi-assistant-client** — `/blob/master/` URLs → `/blob/main/`.
- **windows-battery-safety** — add a minimal AGENTS.md referencing skills.
- **windows-natural-scrolling** — add AGENTS.md; restore `.editorconfig`/`.gitattributes` to base+CUSTOM; pull missing `.gitignore`.

### No-op
- **agent-detect** — already conformant this session; its `.plans/` archives stay untouched per the records exclusion.

## Generic skills candidates — dispositions (upstreamed 2026-09-09)

Executed in [1788900830963-generic-skills-upstream-agents-format.md](1788900830963-generic-skills-upstream-agents-format.md):

- `build.md` — landed upstream (skills#2) with the login-autostart candidate folded in. Note: the seed's "shared by all three" premise was half-wrong — login-autostart is implemented only in aural-keyboard; command-centre contributes Tauri/tray patterns, sumba-bisa the `deno compile` sidecar + strictPort conventions.
- `release-runbook.md` — folded into upstream `commits.md` "releases" (version bump, tag, `vX.Y.Z — <headline>` title rule, immutable registries, one-`generate_release_notes`-job rule). The race-the-workflow variant was **not** upstreamed (evaluated: cosmetic benefit, nondeterministic second writer); aural-keyboard's local file realigned to the upstream wait-then-edit flow.
- AGENTS.md normalization — every bevry-vibes repo's AGENTS.md now follows the canonical shape documented in the skills README (the "not policy" footer was dropped org-wide); local variation files follow the canonical `<name>.md` tweaks shape.
- Base-config drift runbook — still deferred (not part of this batch).

## Order

skills → aural-keyboard → automate-apple-shortcuts-automations → image-cleanup-for-icons → package-managers → the 7 sync-only repos.

## Verification (per repo)

Invariant passes on every touched file; `git diff --stat` shows zero changes to excluded paths (LICENSE, plan archives, transcripts); residue scan (mid-sentence breaks outside fences/tables) is clean; build/test only where code comments were touched (`cargo build`, `python -m compileall`, `zig build` as applicable); PR title/body note scope + "whitespace-invariant-verified".

## Notes

- Follow each repo's own `commits.md` commit convention (upstream skills = Conventional Commits `type(scope):`; agent-detect/skills = `<area>:`).
- aural-keyboard is the only judgment-heavy repo (fresh-pull re-measure + `.kilo/plans/`→`.plans/` + already-done meta.md→commits.md); no new upstream `rust.md` — Rust specifics stay in a local pointer.
- package-managers' tracked `backups/` and `.temp/` AGENTS copies are left alone.
- Local `~/Projects/vibes/*` repos are pulled latest before work and left on their PR branch.

## Resume

Read this file + `.prompts.md`; start at the Order above. The reusable scripts live in [bevry-vibes/reflow](https://github.com/bevry-vibes/reflow) (`reflow.py` for unwrap/assemble/invariant, `rebreak.py` for the model batch calls, `lessons.md` for the gotchas).
