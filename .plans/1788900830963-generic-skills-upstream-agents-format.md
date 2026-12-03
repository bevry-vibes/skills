# Generic-skills upstreaming + AGENTS.md normalization

Prompts: [1788900830963-generic-skills-upstream-agents-format.prompts.md](1788900830963-generic-skills-upstream-agents-format.prompts.md)

Status: **executed 2026-09-09** — the follow-up batch to
[1788893298000-bevry-vibes-org-conventions-sweep.md](1788893298000-bevry-vibes-org-conventions-sweep.md).

## What landed

- **All 12 sweep PRs merged** (merge commits, branches deleted; aural-keyboard's CI-failure fix 7eab004 included).
- **bevry-vibes/skills#2** — new `build.md` (menu-bar/tray build + packaging + login-autostart; absorbs the `login-autostart.md` candidate), `commits.md` "release notes" extended to the full release flow (version bump, annotated tag, `vX.Y.Z — <headline>` title rule, immutable registries, exactly-one-`generate_release_notes`-job rule, no-H1/only-own-changes; wait-then-edit kept canonical — the aural race was evaluated and deliberately **not** upstreamed), and the README now documents the canonical `AGENTS.md` shape and the canonical local `<name>.md` tweaks shape.
- **aural-keyboard#3** — local `commits.md` **deleted** after maintainer review: the crates.io clean-tree constraint and the 1Password signing note were upstreamed, the rest restated upstream rules. `AGENTS.md` points straight at the upstream commits.md. CI green.
- **skills#2 refinement** — release-flow placeholders generalized to `<version>` (projects differ in version strategy; X-style placeholders violate the splat-naming rule anyway); title rule loses its qualifier; `generate_release_notes` is simply not set anywhere (we write our own notes); drafting/structure steps precede the body edit; **the stub rule dropped entirely** — the workflow body is the repo's own choice (agent-detect sets an explicit one-line stable-release pointer, aural ships a blank body until the edit); the structure note no longer says to lead with the stub line. The edit step now also applies the title rule mechanically (`--title "<version> — <headline>"`), since workflows that create the release without a name leave it as the bare tag.
- **Release-process audit** — aural (workflow: crates.io publish before packaging, no generator, artifact naming, ubuntu-22.04 pin ✓) and agent-detect (no generator, calver title = tag, body without product name, latest/prerelease channels ✓) both follow the conventions; agent-detect's `release: <version>` bump prefix is its repo-wide `<area>:` commit style, left as local.
- **aural-keyboard#3 refinement** — after a consequences review, kept the generator drop as-is (option 1: blank stub for a few minutes; aural's generated block was near-empty anyway since it pushes without PRs); AGENTS.md summary de-stubbed. CI green.
- **agent-detect#2 final shape** — the local `commits.md` carries a `## releases` tweaks section with **only the deltas**: calver versioning (UTC, daily revision, no `v` prefix, tag = `build.zig.zon` version) and the `release: <version>` bump commit (repo's `<area>:` style). No runbook, no flow restatement, **no workflow-set bodies** (removed from both jobs — the body is the maintainer's edit). CONTRIBUTING's cut-a-release section is a pointer to `commits.md`. Branch rebuilt clean: two commits on the footer removal.
- **Channels upstream + aural nightly** — `commits.md` "releases" gains the **versioning rule** (semver `v`-prefixed by default; calver is an elected tweak) and the **channels rule** (every releasing project publishes `latest` — tagged releases, `latest: true`, never prerelease — and `nightly` — every push to `main`, `prerelease: true`, `latest: false`). aural gained `.github/workflows/nightly.yml` (push to `main` + dispatch): the three platform build jobs upload artifacts and a single `publish` job attaches them to the `nightly` release — no races, no crates.io, no body. CI green.
- **Nightly dropped** — the upstream channels rule (latest + nightly) was reverted to cut-releases-only: skills removed the Channels bullet, aural deleted its just-added nightly.yml, and agent-detect removed its rolling-nightly job plus the now-idle main-push trigger. The versioning rule (semver default, calver election) stays upstream.

- **Calver upstreamed** — `commits.md` "releases" gains a `### calver` section (format `<year>.<month>.<day>-<revision>`, UTC, daily revision reset, bare tag = version string, and a generalized maintainer runbook); bullet 1 points at it. agent-detect's local `commits.md` keeps the election + local specifics (`build.zig.zon`, tag filter, `release: <version>` bump style) and the post-cut local version check.

- **Merged (2026-09-09)** — skills#2, aural-keyboard#3, agent-detect#2, and all nine AGENTS.md-normalization PRs merged (merge commits, remote branches deleted); aural `main` CI green post-merge. Post-review refinements before the merge: bump-commit bullet dropped from agent-detect's tweaks; the version check happens before the tag; nightly dropped everywhere (cut releases only) with the versioning rule (semver default, calver election) kept upstream.

- **AGENTS.md normalization PRs** (`conventions/agents-format` branch in each): command-centre#2, image-cleanup-for-icons#2, zig-sqlite-compare#2, kagi-assistant-client#2, windows-battery-safety#2, windows-natural-scrolling#2 (intro completion), agent-detect#2, automate-apple-shortcuts-automations#2, tts-comparison#2, sumba-bisa#2 (footer removal + intro reflow). sumba CI green.
- **Retroactive release retitling** — aural-keyboard's 7 releases now `vX.Y.Z — <headline>`.

## Decisions

- The "This file is not policy — it is a pointer." footer is **dropped** org-wide: it misdescribes extended agent files (agent-detect's own harness-configuration rule) and is redundant with the intro's reference-remote-URLs-only sentence. README's "pure pointer" sentence reworded accordingly.
- The race-the-workflow release flow is **not upstreamed** — cosmetic benefit only (notes visible pre-CI), nondeterministic second writer. aural adopts upstream wait-then-edit; no release.yml change needed.
- **Exceptions**: package-managers' `AGENTS.md` stays bespoke (it is the project's own governance doc, not a skills pointer — ratified in the sweep); add-to-plex and icon-maker-* are not bevry-vibes repos (untouched).
- Base-config-drift candidate: still deferred (recorded in the sweep plan).
