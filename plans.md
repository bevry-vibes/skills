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

The companion is `.plans/<plan>.companion.md`, beside the plan. It is the full transcript for the plan — prompts and responses from the workstream that produced and shaped it, verbatim and untruncated, in order, carrying the agent identity for each response. Never inline the transcript in the plan file.

Generate or update it with:

```sh
plan=".plans/<epoch-ms>-<slug>"
ai-export companion "${plan}.companion.md"
```

- The current session is added automatically; use `--no-inherit` to prevent that. Existing sessions in the companion are hydrated when their store is available locally.
- Entry bodies are immutable. Missing `time` and title metadata are filled in as machines with the canonical session data run the command.
- Do not sort manually. `companion` sorts automatically once every entry has a timestamp.
- `--no-titles` skips missing title generation.
- If Desert Ant Redact or gitleaks fails, do not commit unredacted output.
- `--json --dry-run` previews the JSON representation; `--json` writes and prints it.
- Legacy `.plans/<plan>.session.md` and `.plans/<plan>.prompts.md` companions remain valid in place and are not renamed.

### surgical companions

If you wish to surgically make a companion (e.g. from only specific messages), you can use `ai-export view --json` first to find the messages you want, then amend the companion with only them via:

```sh
ai-export companion "${plan}.companion.md" --no-inherit \
  --message=ses_.../msg_... \
  --message=ses_.../msg_...
```

- `--no-inherit` stops the current session from being added automatically.
- `--message` adds only the selected messages. Repeat it for more messages; selections are additive.
- `--session` adds a whole session. Repeat it for more sessions; `--session` and `--message` combine.
- A bare message id resolves through the current session and local stores. Use a session-qualified selector when the id is ambiguous.
- The `--[no-]inherit` option is global. It applies to `companion`, `view`, and `inspect`.
- This is the preferred flow for retrospective plans and for adding a few messages to an existing companion.
- `view` output is for inspection only. Never redirect it into the companion.

### pruning the companion

The companion carries only the prompts, responses, and summaries that shaped this plan. Prune prompts, responses, and summaries from another workstream, or that are private or unrelated. The agent writing, maintaining, or updating the plan decides what stays.

Prune ids are sensitive and are never committed. The local per-companion prune cache lives outside the repository at `<data>/ai-export/companions/<plan-stem>.prune.json`, where `<data>` is the platform data directory (`~/.local/share` or `$XDG_DATA_HOME` on Linux, `~/Library/Application Support` on macOS, `%LOCALAPPDATA%` on Windows). Use commands instead of editing it:

```sh
ai-export companion "${plan}.companion.md" --prune=<message-id> --reason="unrelated workstream"
ai-export companion "${plan}.companion.md" --unprune=<message-id>
ai-export companion "${plan}.companion.md" --prunes
```

- `--prune` records the id and removes that entry from the companion.
- `--unprune` removes the id and restores the message when its session is available.
- `--prunes` lists the full local cache as JSONL.
- The cache is the source of truth: an entry in the cache is removed, and a missing non-pruned message from a locally available session is added.
- Legacy title/prune caches at `<data>/ai-export/cache/<plan-stem>.json` are imported once and then deleted.

