# design

Every project keeps a repo-root `DESIGN.md`: the evergreen reference for its product, architecture, and hard-won technical decisions.

## why

Plans record how a project reached a decision. `DESIGN.md` records what is true now and why.
A future agent or maintainer needs one stable document to read before changing the system.
Without it, the same decisions are re-litigated, and the reasons behind them are lost when the session ends.

## required shape

Use these sections, adapted to the project. Drop a section only when it does not apply.

1. **Problem and goals** — the user problem, the goals, and the non-goals.
2. **Architecture** — the main components, their boundaries, and the reason for each choice.
3. **Protocol and data decisions** — external interfaces, value ranges, transport rules, and privacy rules.
4. **Hard-won lessons and revisions** — what was tried, why it failed, what replaced it, and the evidence.
5. **Decision register** — one row per decision, with the reason and the trigger that would reopen it.
6. **Open items** — work that is planned, shelved, or unverified.

Add project-specific sections when they carry evergreen knowledge, such as UI behaviour, build rules, or packaging.

## what belongs

- Decisions that should remain true across releases.
- Constraints from hardware, firmware, operating systems, or upstream services.
- Measurements and hardware facts that are expensive to rediscover.
- Failed approaches when the failure explains the current design.
- Revisions, including the date and the reason, when an earlier decision was reversed.
- Links to protocol notes, plans, upstream issues, and prior art.

## what does not belong

- Dated session logs, changelogs, or release notes. Put those in `.plans/` or the release history.
- Prompts or conversation transcripts. Put those in the plan's `.prompts.md` companion.
- Copies of upstream skills or vendor documentation. Link to them.
- Speculation presented as fact. Mark each claim as verified, inferred, or unverified.

## maintenance

- Update `DESIGN.md` in the same change that changes an evergreen decision.
- Keep the current truth first. Record a reversal in the lessons or decision register; do not silently rewrite history.
- Add the date when a decision is agreed or revised, if the date is observable.
- Keep the document readable in one pass: short sections, tables for comparisons, and links for detail.
- Write in ASD-STE100 style and do not hard-wrap prose, per [conventions.md](conventions.md).
- Reference `DESIGN.md` from the project's `AGENTS.md` and `README.md`.

## agent authorship

Start the document with the session's `Assisted-by` trailer from [author.md](author.md).
Update that line when a new session makes a substantive change.
The trailer rules, including how to generate it, live in [author.md](author.md); never cache or guess it.
