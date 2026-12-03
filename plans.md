# plans

Cross-harness plan conventions: how every harness writes, records, updates, and commits its plans.

## requirements

These tools are required. Do not hand-write what they generate.

- [agent-detect](https://github.com/bevry-vibes/agent-detect) — agent identification and the `Assisted-by` trailers.
- [ai-export](https://github.com/bevry-vibes/ai-export) — provenance companions from session transcripts.
- [Desert Ant](https://desertant.com/) — the `desertant` (or `da`) CLI: Redact for identity and financial categories, and Title for headings.
- [gitleaks](https://github.com/gitleaks/gitleaks) — technical-secret redaction.
- [sqlite3](https://sqlite.org/cli.html) — database-backed harness session stores.

`ai-export session` requires Desert Ant and gitleaks by default. Use `--no-titles` when title generation fails. If redaction or another safety check fails, do not commit unredacted output: redact the affected content yourself first.

## when to write and update a plan

- Write a plan before implementing non-trivial work, when direction or trade-offs need agreement, or when the user asks for one.
- Update the plan when decisions, scope, implementation details, or follow-ups change.
- Regenerate the companion whenever the plan changes and before handoff.
- Commit the plan and its companion before each plan-mode exit and before handoff, so their history stays traceable.

## the plan file

Every plan goes in the repo-root `.plans/` directory, never a harness-private directory:

```text
.plans/<epoch-ms>-<slug>.md
```

Start the plan with a bullet list: one `* Assisted-by:` bullet per agent in the session, then a `* Companion:` bullet linking the transcript companion.

```md
* Assisted-by: <harness> · <model> <agent-id@local>
* Companion: [<epoch-ms>-<slug>.session.md](<epoch-ms>-<slug>.session.md)
```

Generate the `Assisted-by` bullets fresh for each artifact with:

```sh
agent-detect trailer assisted-by --all
```

Prefix each output line with `* `. Never guess, cache, or copy a trailer. If generation fails, fix it rather than write the plan without it.

### no condensed proposals

Never do condensed proposals for complicated changes. For non-trivial design changes, write a proper proposal/comparison document (schema options, concrete examples, trade-off tables, code-impact inventory) before asking for a decision. Multi-choice tool questions alone are not acceptable for complicated changes.

## the companion file

The companion is `.plans/<plan>.session.md`, beside the plan. It is the full transcript that produced and shaped the plan — prompts and responses, verbatim and untruncated, in order, carrying the agent identity for each response. Never inline the transcript in the plan file.

Generate or regenerate it with:

```sh
plan=".plans/<epoch-ms>-<slug>"
cache="$HOME/.local/share/ai-export/cache/<epoch-ms>-<slug>.json"
ai-export session --cache="$cache" > "${plan}.session.md"
```

- Add `--no-titles` if Desert Ant Title fails.
- If Desert Ant Redact or gitleaks fails, do not commit unredacted output; redact the affected content yourself.
- Existing `.prompts.md` companions stay as they are; new plans use `.session.md`.

### pruning the companion

The companion carries only the prompts, responses, and summaries that shaped this plan. Prune prompts, responses, and summaries from another workstream. Also prune prompts, responses, and summaries that do not relate to the plan, or that are private or redacted. The agent writing, maintaining, or updating the plan decides what stays. An `agent-detect` companion must not carry `ai-export` work, and vice versa.

Keep the working state in a local cache outside the repository — never committed — at `~/.local/share/ai-export/cache/<plan-stem>.json`:

```json
{
  "titles": [
    ["opencode", "ses_...", "msg_...", "Short heading title"]
  ],
  "prunes": [
    ["opencode", "ses_...", "msg_...", "unrelated: ai-export work"],
    ["opencode", "ses_...", "msg_...", "private"]
  ]
}
```

`titles` is maintained by `ai-export`: it reuses stored `[harness, session, message, title]` tuples and appends new ones. `prunes` is yours: each `[harness, session, message, reason]` tuple removes that message before rendering. Update the prunes as the plan evolves, and pass the same `--cache` on every regeneration. If a whole session or handoff is unrelated to the plan, do not include it in the companion at all.
