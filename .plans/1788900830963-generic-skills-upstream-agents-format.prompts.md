# Prompts — generic-skills upstreaming + AGENTS.md normalization (1788900830963)

The maintainer's directives that produced
[1788900830963-generic-skills-upstream-agents-format.md](./1788900830963-generic-skills-upstream-agents-format.md),
paraphrased compactly in order; wording follows the session (which resumed
the executed conventions sweep).

1. **Candidate placement** — `login-autostart.md` should go in `build.md`;
   `release-runbook.md` should go into `commits.md`, contrasting with the
   release-notes section already upstream.
2. **What is `generate_release_notes`? Is there any advantage to the silly
   race and double write and revision of the aural-keyboard flow?** —
   answered: no; upstream wait-then-edit kept canonical, race dropped.
3. **Title format** — change `"aural X.Y.Z — <headline>"` to
   `"vX.Y.Z — <headline>"` (don't duplicate the name); retroactively apply
   to prior releases.
4. **Merges** — all prior PRs are good; merge them if not already merged.
5. **AGENTS.md consistency** — same format re introduction, references,
   descriptions, and local file conventions.
6. **Local variation files too** — the local skill variation files
   (`agent-detect`'s four, `aural-keyboard`'s `commits.md`) also get a
   consistent introduction/format.

(Plan iterations: rev 1 scoped one-PR-two-commits + aural slim + dropping
the base-config-drift candidate; rev 2 dropped the race; rev 3 added the
title change + retroactive retitles; rev 4 added the merges + AGENTS.md
normalization; rev 5 — approved — added the footer drop after the
maintainer questioned its purpose.)
