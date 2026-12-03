# prompt: File structure for generic-skills candidates

``` json
{ "harness": "zcode", "session": "sess_684c38ba-78af-45bd-a8c9-cce3072307f8", "message": "msg_mtt3mm1t_aa0a628f-2017-4a18-ab4d-2888ad86e5e7" }
```

For the generic-skills candidates:
`login-autostart.md` should go in `build.md`. 
`release-runbook.md` should also go into `commits.md`. There should already be something akin to that in the upstream `commits.md` that you can contrast and compare with me.

---

# response: Scoping deferred generic-skills follow-up

``` json
{ "agent": "zcode-zcode-glm53flash", "session": "sess_684c38ba-78af-45bd-a8c9-cce3072307f8", "message": "msg_mtt3mm4b_6f75b72a-24f2-4ddb-8902-60b699d6a84e" }
```

The user is scoping the deferred generic-skills follow-up: fold `login-autostart.md` into a new `build.md`, and fold `release-runbook.md` into upstream `commits.md` by contrasting with its existing release-notes section. I'm in plan mode — let me gather the source material from the three repos first with parallel explorers.

---

# response: Aural-keyboard release flow and notes

``` json
{ "agent": "zcode-zcode-glm53flash", "session": "sess_684c38ba-78af-45bd-a8c9-cce3072307f8", "message": "msg_mtt3q8uo_3840b23a-971b-4c72-ac67-37ac03211391" }
```

Both explorers are back. A load-bearing correction to the seed premise: **login-autostart is implemented only in aural-keyboard** — command-centre and sumba-bisa have none (and no CI/release flow at all in command-centre). So `build.md` will be: build/packaging/menu-bar patterns shared across the three repos, plus the per-OS autostart section sourced from aural-keyboard's implementation. I now have everything needed to draft the contrast the user asked for.

Here is the contrast between upstream `commits.md`'s existing release-notes section and aural-keyboard's local release-flow amendments:

| aspect | upstream `commits.md` today | aural-keyboard local `commits.md` | resolution for the merge |
|---|---|---|---|
| version bump + tag | not covered | `chore: release X.Y.Z — <headline>` commit, Cargo.toml + lock bump; annotated `vX.Y.Z` tag with one-paragraph message | upstream as generic steps (per-ecosystem manifest wording) |
| when notes are written | **wait**: `gh run watch <run-id> --exit-status`, then `gh release edit --notes-file` over the workflow's stub body | **race**: immediately `gh release create vX.Y.Z --notes-file <file>`, fall back to `gh release edit` if the workflow created it first | upstream both as valid paths to the same invariant: the final body is the full changelog |
| notes content rules | never invent, verify against commits; themed `###` sections; exact one Full Changelog compare link | no H1 (title already renders); only that release's changes; exactly one Full Changelog footer | same rules, union |
| generated notes | silent on where `generate_release_notes` lives | `generate_release_notes: true` on **exactly one** workflow job — every job that sets it appends another generated block (the v0.4.0/v0.4.1 bug) | upstream as a workflow-authoring rule |
| registries | not covered | crates.io versions immutable — never re-cut a pushed version, cut a patch bump | upstream generalized: "package registries are immutable" |
| verification | `gh release view <version>` (body, draft/prerelease, assets) | `gh run list` until runs complete + `gh release view --json assets` | union: watch runs, then `gh release view` |
| notes-file artifact | delete after upload, never commit | not mentioned | keep upstream rule |
| stays local | — | 1Password SSH signing note; `"aural X.Y.Z — <headline>"` title format; Cline trailer (stale — agent-detect works now) | local file slims to these |

Before finalizing the plan, three scope decisions are yours to make:

---

# response: Final plan for three decisions

``` json
{ "agent": "zcode-zcode-glm53flash", "session": "sess_684c38ba-78af-45bd-a8c9-cce3072307f8", "message": "msg_mtt421zv_03be3e5d-2991-4308-9a31-9dd39ee1271f" }
```

All three decisions locked. Here's the final plan.

---

# prompt: Advantages of a simple `commits.md` format

``` json
{ "harness": "zcode", "session": "sess_684c38ba-78af-45bd-a8c9-cce3072307f8", "message": "msg_mtt47cxf_5f96d2ab-bcb8-4c36-800a-4d8c7e54990d" }
```

What is `generate_release_notes`, it seems that the upstream `commits.md` is simpler for release notes flow - is there any advantage to the silly race and double write and revision of aural-keyboard flow?

---

# response: Upstreaming GitHub release notes

``` json
{ "agent": "zcode-zcode-glm53flash", "session": "sess_684c38ba-78af-45bd-a8c9-cce3072307f8", "message": "msg_mtt47cxq_0ab00020-9636-433f-bfe2-83e7bd53ba38" }
```

`generate_release_notes` is GitHub's auto-generated release notes: set it (via `gh release create --generate-notes`, the API's `generate_release_notes: true`, or `softprops/action-gh-release`'s input of the same name) and GitHub appends a machine-generated block to the release body — the list of PRs/commits since the previous tag with author credits, plus an auto-computed "Full Changelog" compare link. The gotcha aural-keyboard hit in v0.4.0/v0.4.1: **every** workflow job that sets it appends its own copy of that block, so three release jobs meant three footers. Hence the "exactly one job may set it" rule — that part is genuinely worth upstreaming.

On the race: I agree with your read, and there's no real advantage. The only thing racing buys is that the full changelog is visible the moment the tag lands instead of a few minutes later when the 3-platform build finishes — purely cosmetic. Against that it creates a nondeterministic second writer (whoever creates the release first "wins", the end state depends on timing and on how a third-party action mutates an existing release's body), and it was exactly this generate/append machinery that produced the duplicated-footer bugs in the first place. The upstream wait-then-edit flow — workflow deterministically creates the stub, `gh run watch`, one `gh release edit` with the full notes — is simpler and has one write path. The race should not be upstreamed; aural-keyboard should drop it and align to the upstream flow instead.

I've revised the plan accordingly: the contrast table's "resolution" column now keeps upstream's flow canonical and merges only the orthogonal pieces (version bump/tag steps, immutable-registry rule, single-`generate_release_notes`-job rule, no-H1/only-own-changes rules, verification union), and aural's local slim becomes a realignment that deletes the race.

---

# prompt: Change title format to `"vX.Y.Z — <headline>" title format

``` json
{ "harness": "zcode", "session": "sess_684c38ba-78af-45bd-a8c9-cce3072307f8", "message": "msg_mtt4ce9o_19eb9824-f024-4165-93e5-523c2bf94a83" }
```

Change the title format from "aural X.Y.Z — <headline>" title format to `"vX.Y.Z — <headline>" title format - as we don't need to duplicate the name. Retroactively apply this to prior releases.

---

# response: Checking current release titles

``` json
{ "agent": "zcode-zcode-glm53flash", "session": "sess_684c38ba-78af-45bd-a8c9-cce3072307f8", "message": "msg_mtt4ce9y_c48ae0d3-a965-47db-a2ac-033fc12dd01a" }
```

Let me ground the retroactive step by checking the current release titles (read-only).

---

# response: Naming convention for seven releases

``` json
{ "agent": "zcode-zcode-glm53flash", "session": "sess_684c38ba-78af-45bd-a8c9-cce3072307f8", "message": "msg_mtt4d6qv_e08ed93a-1067-4d51-b18a-5a88249ba58d" }
```

All seven releases follow the `aural X.Y.Z — <headline>` pattern; they'll be retitled to `vX.Y.Z — <headline>` (keeping headlines verbatim, including v0.6.0's "aural system install" feature name, which is the feature, not the product prefix). Updating the plan with the new title convention — recorded upstream as a generic rule, applied locally, and retroactively applied to the seven existing releases.

---

# prompt: PR merge and AGENTS.md format

``` json
{ "harness": "zcode", "session": "sess_684c38ba-78af-45bd-a8c9-cce3072307f8", "message": "msg_mtt4l4dl_19fc0a84-9566-418a-b606-aa127574c79a" }
```

All the prior PRs are good, merge them if they haven't been already. Also make sure in this batch that AGENTS.md has the same format re introduction, references, descriptions, and local file conventions.

---

# response: New directives for AGENTS.md

``` json
{ "agent": "zcode-zcode-glm53flash", "session": "sess_684c38ba-78af-45bd-a8c9-cce3072307f8", "message": "msg_mtt4l4e1_89d8f644-2e70-48cc-a0ff-2e888004b6ca" }
```

Two new directives folded in: merge the sweep PRs, and normalize every AGENTS.md to one format (introduction, references, descriptions, local-file conventions). We're in good shape to plan the full sequence now — merges first so later branches build on updated mains. Here's the revised plan.

---

# prompt: Purpose of the extension of AGENTS.md

``` json
{ "harness": "zcode", "session": "sess_684c38ba-78af-45bd-a8c9-cce3072307f8", "message": "msg_mtt4r6o4_45f608ca-4069-48ca-b507-e21012f82eb5" }
```

What is the purpose of "This file is not policy — it is a pointer." - how does that work when AGENTS.md is extended with a lot more things?

---

# response: Reviewing org README for local tweaks

``` json
{ "agent": "zcode-zcode-glm53flash", "session": "sess_684c38ba-78af-45bd-a8c9-cce3072307f8", "message": "msg_mtt4r6pw_2ed95843-50c2-4b4f-8bb8-189e0f5133eb" }
```

Good question to pin down before finalizing. Let me check where that line actually appears across the org and what the README's local-tweaks pattern says about it.

---

# response: Removal of the remote-file authority line

``` json
{ "agent": "zcode-zcode-glm53flash", "session": "sess_684c38ba-78af-45bd-a8c9-cce3072307f8", "message": "msg_mtt4s708_29b71f39-44d7-4f07-b4b2-a49a01f3f929" }
```

That line is the sentence form of the local-tweaks pattern's core claim — `skills/README.md:34` says the pattern "keeps the remote files authoritative and the tweaks visible separately (so they can be upstreamed), while `AGENTS.md` stays a pure pointer." Its purpose is anti-drift: authority lives in the referenced skill files (remote for the rules themselves, local `<name>.md` for tweaks), so upstream skill updates propagate without edits and the tweaks stay visible and separable. The line tells the reader not to treat AGENTS.md as a self-contained rulebook.

But you've hit the exact place it breaks: it's only true while the file is genuinely just references. agent-detect's own AGENTS.md disproves it — alongside its pointer bullets it carries a genuinely normative inline section (the harness-configuration hard rule: never touch a harness's config/auth files). A file that says "I am not policy" directly above a hard rule invites the reader to downweight precisely the rules that live only there. Once a project extends AGENTS.md with repo-specific sections — which the format should encourage, not forbid — the disclaimer is false, and it's also redundant: the intro's "reference their remote URLs only — do not pull their contents into this file" already does the anti-inlining work, and the local-tweaks pattern keeps authority upstream on its own.

So the resolution for the batch: **drop the line from the canonical format.** Pure-pointer files don't need it; extended files must not say it. Two knock-ons go into the plan: (1) the README's "pure pointer" sentence gets reworded to acknowledge that AGENTS.md may carry the project's own sections while remote skills stay authoritative for the rules themselves; (2) the four files currently carrying the line (agent-detect, automate-apple-shortcuts-automations, tts-comparison, sumba-bisa) get it removed in the normalization round.

---

# response: Executing the plan with retitles

``` json
{ "agent": "zcode-zcode-glm53flash", "session": "sess_684c38ba-78af-45bd-a8c9-cce3072307f8", "message": "msg_mtt4ujgu_5d8492f2-3d6b-468e-84e6-f67281ecb9fe" }
```

Plan approved. Executing: Step 0 (retitles) first.

