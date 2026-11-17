---
name: pr
description: Use when opening or preparing a pull request or merge request — writing the PR/MR title and description from the branch diff, summarizing changes for review, or when the user says "write a PR description", "open a PR", "prepare an MR", "sync upstream", or "get this ready for review".
---

# Writing PR / MR Descriptions

Generate a review-ready **title + description** from the branch diff. Output it for the user to review — **never open or push it** unless the user explicitly asks.

## Step 1 — Gather the diff

- **Base branch:** the default branch. Detect it: `git rev-parse --abbrev-ref origin/HEAD` (falls back to `main`, then `master`).
- **Changes:** `git diff <base>...HEAD --stat` for the shape, `git diff <base>...HEAD` for detail.
- **Commits:** `git log <base>..HEAD --format='%s'` — the commit subjects are the outline of the story. Then the release footers: `git log <base>..HEAD --format=%b | grep -E '^(BREAKING[ -]CHANGE|Release-As):'`.
- **Release job:** check CI/CD as `dd:git:commit` says (Release job). If one exists and the diff tags, bumps a version, or edits `CHANGELOG.md`, flag it to the user.
- If a `~/.context/<project>/*.md` flow doc covers this work, read it to understand the **"why"** — but it's a private, local note. Fold that understanding into the Summary prose; never cite its path or slice numbers in the output (see Step 3).

## Step 2 — Detect the host

`git remote get-url origin`:
- contains `github.com` → it's a **PR** (open with `gh pr create` only if asked).
- contains `gitlab` → it's an **MR** (open with `glab mr create` only if asked).
- neither / unknown → still write the description; just say which tool to paste it into.

## Step 3 — Write it

**Title:** one line, conventional-commit style (`type(scope): subject`) — reuse the `dd:git:commit` rules, its types and their release levels. Imperative, ≤72 chars.

- **The title is the changelog line.** A release tool lists the PR in the changelog under its title.
- **The release is the highest of the title and its commits.** A release tool can count every commit in the PR (`!` > `feat` > `fix` / `perf`). If a commit outranks the title — a `fix:` title over a `feat:` commit releases a minor — say so. Real feature → raise the title. Mistyped commit → propose a reword; it rewrites history, so ask first.
- **Never pick the title to steer the version**, up or down.
- **`Release-As:` goes in a commit footer** (see `dd:git:commit`), never in the description.

**The description is an index, not the documentation.** A reviewer reads it to learn what changed and why — then they read the diff. Anything that *explains the code* belongs in the code as a comment, not here. A long description is not thorough; nobody reads it.

**Two sections, nothing else: `## Summary` and `## Changes`. Budget: ~150 words.** Over that, **cut whole bullets** — never compress them into denser prose or abbreviations.

| Section | Budget | What goes in |
|---|---|---|
| `## Summary` | **≤4 sentences + optional visual** | The problem, its effect, and what this does about it. The only place prose is allowed. |
| `## Changes` | **≤6 bullets, one line each** | Grouped by intent, never a file list. |

- **A visual, when the shape of the change is the point.** At most one, in Summary, under the sentence it supports. It sits outside the word budget, but keep it to ~12 lines and only the nodes the point needs.

| The change… | Visual |
|---|---|
| moves a flow between services or components | Mermaid `sequenceDiagram` / `flowchart` |
| changes the control flow inside one service | call tree in a `text` block |
| adds a module layout or is a broad refactor | shallow file tree, one `# role` comment per entry |
| adds an algorithm or state logic | pseudocode in a `text` block |

Skip it when it repeats the Summary or the change sits in one function. **Never** a `diff`-shaped tree (`+`/`-` lines on a tree), and never a full code block — the diff already shows the code.

- **No Test plan, no Notes for reviewer, no Risks.** CI already shows tests, clippy, and fmt. Rejected alternatives, deliberate omissions, and invariants go in code comments next to the code they explain.
- **One exception — a one-way door.** If a revert cannot undo the change (a destructive migration, a public API removal, a changed on-disk or wire format, deleted data), add one line after Changes: `**One-way door:** <what a revert cannot bring back>`. A two-way door gets no line.
- **One line per bullet — no paragraph under a bold lead.** That shape is the main way a description doubles in size. If a bullet needs a paragraph, the explanation belongs in a code comment.
- **Every line carries a fact the reader can't get from the diff.** Background on how the system works, a walkthrough of code you didn't touch, and self-narration ("the thing to watch here is…") pad a description most.
- **Link only what reviewers can open** — a ticket/issue id, a related MR/PR. **Never** reference local flow docs, `~/.context/` paths, or internal slice/task numbers that live only on your machine — they're useless to other devs.

### Upstream sync PR

A PR that merges a new upstream release into a fork. Spot it: the branch merges an `upstream/*` ref or tag, or the user says "sync upstream".

- **Its own PR.** The release counts only a sync PR's title, so our own changes inside it never reach the changelog. Conflict fixes for the merge stay.
- **Title:** `fix(upstream): sync vX.Y.Z` (patch), `feat(upstream): sync vX.Y.Z` (minor), or `feat(upstream)!: sync vX.Y.Z` (major). `vX.Y.Z` is the upstream tag.
- **The user picks the level — ask.** Show upstream's version jump as context, but don't read the upstream commits: the fork keeps its own version line.
- **Merge commit, never squash.** A squash drops the upstream history, so the next sync loses its merge base.
- **Summary** names the upstream versions (from → to) and any upstream change that affects the fork.

### Release cases

| Change | Title | Release |
|---|---|---|
| adds a webhook endpoint | `feat(api): add webhooks` | minor |
| fixes an RPC timeout | `fix(rpc): retry on timeout` | patch |
| removes the legacy auth API | `feat(api)!: remove legacy auth` | major |
| docs only | `docs: describe the bridge flow` | none |
| `fix:` title, one `feat:` commit inside | `fix(api): …` | **minor** — raise the title or fix the commit type |
| upstream sync, upstream has breaking commits | `feat(upstream): sync v0.25.0` | minor — only the title counts; merge commit |
| fork starts its version line, user asked | any commit with footer `Release-As: 1.0.0` | 1.0.0 |
| can't tell if users must change anything | — | ask before adding `!` |

## Step 4 — Hand off

Print the title and description in a code block so the user can copy it. If the description holds a visual, fence the outer block with four backticks so the inner fence does not close it. Under the block, state the release the title gives — `Release: minor` or `Release: none` — and for an upstream sync add "merge commit, not squash". Then offer — don't do it — to open it (`gh pr create` / `glab mr create`). Opening a PR/MR is an outward-facing action: get an explicit yes first. If the user asks you to merge a sync PR, use `gh pr merge --merge` / `glab mr merge` without `--squash`.

## Step 5 — If you opened it, print the URL

The first thing the user does next is open the PR, so **always end with the full URL on its own line** — never just "PR created" or a bare number.

- `gh pr create` / `glab mr create` print the URL as the last line of their output — reuse it.
- If it scrolled past or the PR already existed, ask the tool: `gh pr view --json url -q .url` / `glab mr view -F json | jq -r .web_url`.
- Same when you only pushed and the remote printed a "create a pull request" link — surface that URL too.
- If CI posts a release preview comment, it is the source of truth. When its level differs from the one you stated, fix the title or the commit types.
