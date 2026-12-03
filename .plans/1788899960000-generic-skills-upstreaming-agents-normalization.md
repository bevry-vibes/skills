# Generic-skills upstreaming + AGENTS.md normalization (rev 5)

* Assisted-by: ZCode · GLM 5.3 Flash <zcode-zcode-glm53flash@local>
* Companion: [1788899960000-generic-skills-upstreaming-agents-normalization.session.md](1788899960000-generic-skills-upstreaming-agents-normalization.session.md)

Status: historical revision — superseded by [1788900830963-generic-skills-upstream-agents-format.md](1788900830963-generic-skills-upstream-agents-format.md).

Directives accumulated across review: `login-autostart.md` → new **`skills/build.md`**; release-runbook → **`skills/commits.md`** with wait-then-edit canonical (aural race removed at source); release titles → **`"vX.Y.Z — <headline>"`** (retroactive to aural's 7 releases); **merge the 12 sweep PRs**; **AGENTS.md normalized to one format**; the "This file is not policy — it is a pointer." footer is **dropped** — it misdescribes any extended AGENTS.md (agent-detect's own file carries inline hard rules) and is redundant with the intro's "reference remote URLs only" sentence. Base-config drift candidate stays dropped.

## Step 0 — retroactive release retitling (GitHub-side, ordered explicitly)

`gh release edit <tag> --title …` on `bevry-vibes/aural-keyboard`, stripping the `aural ` prefix, headlines verbatim: v0.1.0 — initial release (Windows) · v0.2.1 — macOS support 🍎 · v0.3.0 — macOS menu-bar app · v0.4.0/v0.4.1 — Linux support 🐧 · v0.5.0 — caps lock swaps the letter registers · v0.6.0 — aural system install: one command sets everything up. Verify with `gh release list`.

## Step 1 — merge the 12 sweep PRs

`gh pr merge --merge --delete-branch` per repo, run inside each local clone (gh then switches locals back to default and pulls). `--merge` preserves the per-repo conventional commits + co-author trailers. Pre-merge: aural #2 CI green, sumba-bisa #1 passing, other ten have no checks.

## Step 2 — skills batch (branch `skills/build-and-release` from updated `main`; one PR, two commits)

**Commit 1 — `skills/build.md` (new) + README updates.** build.md is lean/imperative: (1) scope — build/packaging/login-autostart for menu-bar/tray apps (Tauri v2 or native Rust), pointers to aural-keyboard/command-centre/sumba-bisa as worked examples; (2) toolchain — deno.json tasks via `npm:@tauri-apps/cli`, `npm:` specifiers, Vite `strictPort` pinning, Tauri build bridge, Rust `[profile.release]` strip/lto/codegen-units=1; (3) menu-bar apps — `ActivationPolicy::Accessory`/`LSUIElement` no-Dock-icon, tray built in code (`tray-icon` Tauri feature / native crate with GTK on Linux), empty `windows: []`, RGBA PNG (color-type 6) tray icons, .icns via sips+iconutil committed once, `windows_subsystem` attr, Linux CI pins ubuntu-22.04 + three -dev packages; (4) **login-autostart** — install invariant (stop → stable path via unlink-then-copy → enable login → launch; uninstall reverse), macOS bundle + LaunchAgent plist with stable-signing/TCC-cdhash note, Windows Run key + `%LOCALAPPDATA%\Programs` stable path, Linux XDG autostart / hardened systemd unit, symmetric enable/disable/status; (5) artifacts — `<app>-<os>-<arch>` + sha256 sidecars, `ditto -c -k --keepParent`, release flow → commits.md.
README: add build.md to the skill list; add the canonical AGENTS.md skeleton (below) to the local-tweaks section; reword the "pure pointer" sentence (line 34) to: remote skills stay authoritative for the rules themselves; AGENTS.md may also carry this project's own sections — those are project rules, never copies of upstream skills.

**Commit 2 — `skills/commits.md` merge.** Extend "## release notes" to the full flow, wait-then-edit canonical: version bump (`chore: release X.Y.Z — <headline>`, manifest+lock) → annotated `vX.Y.Z` (one-paragraph message) → push (registries immutable, patch-bump) → **release title `vX.Y.Z — <headline>`, never repeating the product name** → workflow stub → `gh run watch` → `gh release edit --notes-file` → notes rules (verify-vs-commits, stub lead line, no H1, only-own-changes, themed `###`, one Full Changelog link) → exactly one `generate_release_notes` job → notes file deleted after upload → `gh release view` verification.

## Step 3 — aural-keyboard batch (new branch from updated `main`; one PR, two commits)

1. `commits.md` realign: delete the race (wait-then-edit canonical; no release.yml change), title `vX.Y.Z — <headline>`, keep 1Password signing + crates.io-placement locals, trailer section fixed to `agent-detect trailer co-author`.
2. `AGENTS.md` → canonical format.

## Step 4 — AGENTS.md normalization round (per-repo PRs)

Canonical format (documented upstream in step 2):

```markdown
# AGENTS.md

This project conforms to Bevry's skills.
Reference their remote URLs only — do not pull their contents into this file.
When a referenced skill applies with this project's tweaks, the local `<name>.md` file at this repo root references the remote URL and lists the tweaks underneath;
this process is documented in the upstream repo's [local tweaks pattern](https://github.com/bevry-vibes/skills#local-tweaks-pattern).

- https://github.com/bevry-vibes/skills/blob/main/<skill>.md — **applies** [when …]. <description>
- [<name>.md](./<name>.md) — **applies**, with this project's tweaks (<summary>)
```

…plus optional repo-specific sections after the bullets (the project's own rules). No footer line. Normalization rules: H1 `AGENTS.md`; the 3 intro sentences; `blob/main` reference bullets (not raw URLs, not `@./`); bold **applies**/**not applied** gating + em-dash descriptions; local tweaks as `[name.md](./name.md)` links; **remove the "not policy" footer where present**.

Files needing real work: **command-centre, image-cleanup-for-icons, zig-sqlite-compare, kagi-assistant-client** (older intros/URL styles), **aural-keyboard** (step 3), **windows-battery-safety + windows-natural-scrolling** (get the intro sentence they lack). Footer-only removal: **agent-detect, automate-apple-shortcuts-automations, tts-comparison, sumba-bisa** (otherwise conforming).

## Step 5 — bookkeeping

Sweep plan file dispositions updated (build.md ← login-autostart; commits.md ← release-runbook minus race + title rule; AGENTS.md normalization incl. footer removal; base-config drift still deferred). Conventional commit style per repo, agent-detect trailers, assisted-by PR footers. Session plan + companion under `skills/.plans/` (untracked).

Verification: `gh release list` retitled; 12 sweep PRs merged; new PRs green where CI exists; grep across `~/Projects/vibes/*/AGENTS.md` shows no `raw.githubusercontent`/`@./`/`not policy` residue and each file diffs clean against the skeleton.
