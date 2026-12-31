---
name: new-release-description
description: Load when the user asks what is on main, wants a release description or GitHub release body for the upcoming release of this repository, or asks what is unreleased since the latest vX.Y.Z tag (e.g. "write the release description", "what changed on main", "what is unreleased since v3.1.0"). Compares main with the latest release, proposes the next version and produces brief, paste-ready Markdown. Never publishes.
---

# Release description

Describe `main`: everything it carries that the latest published `vX.Y.Z`
release does not, and which version that delta warrants. The tag is the baseline,
not the subject. Print the Markdown; do not publish, tag, push or write a file.

## 1. Establish the baseline and the delta

```bash
git fetch --tags origin                             # local clones lag behind
git describe --tags --abbrev=0 origin/main           # baseline: newest release on main
git log --oneline <baseline>..origin/main            # the delta under review
git diff --stat <baseline>..origin/main
```

- The baseline is the newest tag reachable from `main`, not the newest tag in the
  repository: a tag cut on another branch is not a release of `main`.
- An empty delta leaves nothing to describe and no version to propose. Say so in
  one line and stop; do not dress up an empty release.
- The description covers the delta. Name the baseline tag in a `Since <tag>`
  line under the title, so the reader knows what it is compared against.

## 2. Read the sources, never guess

This repository has no changelog and no docs directory: the delta itself is the
only source, and the contracts in `src/` are the product.

- `git show <sha>` for every commit in `<baseline>..origin/main`, and
  `git diff <baseline>..origin/main -- src/` for the method-level truth. A
  commit message can say `feat:` while the diff only rewords a docblock, or say
  `fix:` while removing a method.
- Read the `require` section of `composer.json` at both ends of the delta
  (`git show <baseline>:composer.json`): a PHP floor bump changes who can
  install the package and belongs in the description.
- `composer.lock` and `.github/workflows/` diffs are housekeeping, never
  features of their own. A README change only matters when it documents a
  requirement that also changed in `composer.json`.

## 3. Separate user-facing from housekeeping

User-facing: every commit touching `src/` — this package is nothing but its
interfaces, so a new, changed or removed method is the release — plus PHP
requirement changes in `composer.json`. Housekeeping: `chore:` (lock file,
formatting, metadata), `ci:`, `skill:`, `test:`, README-only refreshes. Only
user-facing work earns a real bullet.

## 4. Propose the next version

Bump the baseline by semantic versioning, from the highest signal in the delta:

| Highest signal present | Bump | From `v3.1.0` |
| --- | --- | --- |
| a removed or renamed method, a changed signature or namespace, a PHP floor bump | major | `v4.0.0` |
| a new method on a contract | minor | `v3.2.0` |
| docblock-only fixes, housekeeping | patch | `v3.1.1` |

- Judge the diff, not the commit prefix: this repository tagged a `fix:` that
  removed a deprecated method as `v3.0.0` (major) and additive `feat:` commits
  as `v2.2.0` and `v3.1.0` (minor).
- Compute it rather than eyeballing it: parse `<major>.<minor>.<patch>` from the
  baseline, bump exactly one field, zero the ones after it.
- A delta with nothing user-facing earns a patch at most. An empty delta earns
  no version at all.
- When the delta mixes signals, name each of them in the `Since` line so the
  maintainer can override the call.
- If the user already named a version, use theirs and say so instead of arguing.

## 5. Shape the description

```markdown
# vX.Y.Z

One sentence on what the release changes.

Since `vA.B.C`, a <patch|minor|major> bump: <the signal that decided it>.

## Added
## Changed
## Fixed

## Breaking changes

## Housekeeping
```

- The title is the proposed version, not the baseline. The `Since` line names the
  baseline, the bump size, and the one signal that decided it, so a human can
  override the call.
- One fact per bullet, brief sentences, sentence case. Include only the sections
  that have content, in the order above.
- `## Breaking changes` gets one bullet per behaviour that breaks code written
  against the baseline: removed or changed methods (name the old and the new
  signature), namespace changes, and PHP floor bumps (name the versions that can
  no longer install).
- A new interface method forces every implementer to add it. Say so in its
  bullet; this repository has still tagged such additions as minor, so flag the
  impact rather than silently escalating the bump.
- Keep `## Housekeeping` terse: one line per item, or a single collapsed line
  when it is all lock file and CI edits.
- At most one short PHP code block, and only when prose cannot show the change
  (a new or changed interface signature).
- Target roughly 250 words of prose. A reader must learn what breaks within 30
  seconds.

## 6. Check before printing

- Every claim traces to a commit or diff you actually read. No invented version
  numbers, dates, links, contributor credits or advisory IDs.
- The `Since` line carries the tag `git describe --tags --abbrev=0 origin/main`
  returned, and the description mentions nothing that is already in that tag.
- The proposed version differs from the baseline in exactly one field, and that
  field is the highest signal the delta actually contains.
- Every method named in the description appears in
  `git diff <baseline>..origin/main -- src/`, with the signature quoted from the
  diff, not from memory.
- If the description claims a PHP floor, confirm it against the `require`
  section of `composer.json` on `origin/main`.

## 7. Output

Print the Markdown inside a fenced `markdown` block, with at most one line of
context before it and one line of caveats after it. Stop there: no
`gh release create`, no `gh release edit`, no tag, no push.
