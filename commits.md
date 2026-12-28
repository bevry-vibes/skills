# commits

## how to commit

Each commit must contain one logical change and only work produced in this conversation.

## push and release order

Before pushing, pull and rebase on the remote, run the project's local verification checks, and read the post-commit verification in [author.md](author.md). Push only after those pass and the remote has not moved.

Before a release, pull, verify the release commit, push `main`, then create and push the annotated tag. Watch the release workflow to completion and verify the published release before reporting it.

## commit message format

All commits MUST follow the Conventional Commits 1.0.0 specification:

- Format: `<type>(<scope>): <short summary in present tense>`
- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`.
- Breaking Changes: Append `!` to the type or include `BREAKING CHANGE:` in the body.
- Atomicity: One logical change per commit. Do not mix concerns.
- Example: `feat(api): add endpoint for user profile retrieval`

**Title** — Target ≤ 50 characters, hard cap at 72 (the limit `git log --oneline`, `git shortlog`, GitHub's PR list, and most changelog generators assume).

**Body** — A brief meaning/purpose summary of each distinct change in the commit, in the order the diff presents them — one or two lines per change.

**Shell-safe paragraphs** — Each `git commit -m` argument creates one paragraph. Do **not** put `\n` or `\n\n` inside an ordinary quoted `-m` argument: common shells pass those characters literally instead of turning them into line breaks. Use another `-m` for each paragraph, or write a complete message under `.temp/` and pass it with `git commit --file`. For example:

```text
git commit -m "docs(scope): summarize change" -m "Explain the purpose." -m "Co-authored-by: pi - MiniMax-M3 <pi-minimaxm3@local>"
```

## authorship — identities, trailers, signing

Who authored a commit and how that is stated — the author / committer identities, the `Co-authored-by:` and `Assisted-by:` trailers, the signing policy (human commits sign through 1Password; agent-made commits are never signed), and the mandatory post-commit verification — lives in [author.md](author.md). It applies to every commit in this repository.

## releases

A tagged release carries the full changelog as its body — the annotated tag's message IS the release notes:

1. **Versioning** — semver, tagged `v<major>.<minor>.<patch>`, unless the project's tweaks elect calver (see **calver** below).
2. **Version bump** — `chore: release <version> — <headline>`; bump the version in the project's manifest (`Cargo.toml`, `package.json`, `deno.json`, …) and refresh its lockfile.
3. **Drafting** — draft the notes in `.release-notes-<version>.md` at the repo root, sourced from `git log --oneline <prev-tag>..HEAD` plus the commit bodies — verify every claim against a commit message, never invent.
4. **Structure** — no H1 (the release title already renders as the header); only this release's changes, never prior releases'; then a `## What's changed since <prev-tag>` heading with themed `###` sections (new features, platform support, breaking changes, tooling — whatever the release actually contains); close with exactly one **Full Changelog** compare link: `https://github.com/<owner>/<repo>/compare/<prev-tag>...<version>`.
5. **Tag** — annotated `<version>`, carrying the notes file verbatim as its message: `git tag -a <version> --cleanup=verbatim -F .release-notes-<version>.md`. `--cleanup=verbatim` is not optional: without it git strips every `#`-prefixed line from the message as a comment, and the markdown headings never reach the release. The release title is `<version> — <headline>` — never repeat the product name.
6. **Push** — `main` + the tag; the release workflow builds, attaches the artifacts, and publishes the release with the tag's message as the body. Package registries are immutable (crates.io, npm, …): never re-cut a pushed version — cut a patch bump instead. Registry-publish steps run **before** packaging steps — packaging dirties the tree, and a dirty tree fails the publish.
7. **Notes gate** — the workflow extracts the message from the tag object (header and signature stripped), validates that it carries the notes, and **fails the job when it does not** — a naked tag publishes nothing, so the tag can be re-cut safely: `git tag -d <version> && git push origin :refs/tags/<version>`, re-annotate, push again. Do not set `generate_release_notes` anywhere in the release workflow — the tag is the changelog; a generated block would only append a second one to the body.
8. **Rewording** — after publication, wording changes go through `gh release edit <version>`; the tag stays as cut. Workflows that leave the title unset create the release named after the tag alone — set the title at create time.
9. The notes file is an artifact — delete it once the tag exists; never commit it.
10. **Verification** — the workflow runs complete (`gh run watch` / `gh run list`), then `gh release view <version>`: the body matches the tag message, not a draft or prerelease, assets present.

### calver

Calver versions follow the `<year>.<month>.<day>-<revision>` format (e.g. `2026.8.6-1`).
The date is always UTC so devs in different timezones produce the same string.
The revision resets to `1` each day and increments per release within the same day.
The tag name equals the version string exactly — no `v` prefix — so it matches the workflow's tag filter (e.g. `tags: ['*.*.*-*']`).

Maintainer runbook:

```sh
# 1. Compute today's UTC date and the next revision for that day.
today=$(date -u +%Y.%-m.%-d)        # GNU & macOS alike with %-
rev=$(git tag --list "${today}-*" | wc -l | tr -d ' ')
new_version="${today}-$((rev + 1))"

# 2. Bump `<new_version>` into the project's manifest and commit on main
#    (author.md carries the trailer and signing rules).
# 3. Draft `.release-notes-<new_version>.md` (steps 3-4 above), then tag with
#    the notes and push both.
git tag -a "${new_version}" --cleanup=verbatim -F ".release-notes-${new_version}.md"
git push origin main "${new_version}"
```
