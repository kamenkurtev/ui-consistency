# Git rules

## Every change starts as an issue
- **Open the issue before the branch exists**, and put it on the board in `Todo`.
  The branch is named after it, the PR references it, and it closes when the PR
  merges.
- This is not ceremony. The board is the only place that shows what was decided
  and why without reading the diff, and the branch naming below already assumes
  an issue number exists.
- **Every issue carries acceptance criteria** — a `## Acceptance criteria`
  section of short, checkable statements (`- [ ]`) saying what is true when the
  work is done. Without them nobody can tell whether the PR finished the issue
  or only touched it.
  - They say **what** to verify, never where or on which projects it is tested:
    the repository is public.
  - **They name only what the pull request itself can meet.** None waits on
    later work, a later run, or feedback that has not come yet.
  - The PR says which criteria it meets. A criterion the work cannot meet is
    changed or dropped on the issue, visibly, before the merge.
- If the issue is from a user (`uic-issues.md`), its criteria go in the pull
  request instead.
- **An issue closes, and goes to `Done`, when its PR merges.** It never stays
  open waiting on anything after that.
- If the issue is from a user, it closes with the release that carries its fix,
  and waits in `Awaiting release` until then (`uic-issues.md`).
- **Whether a change works in practice comes from feedback** — the owner's or
  another user's. Whether that feedback becomes a new issue is decided when it
  arrives, never in advance.
- **No issue needed** for a change made *inside* an issue already in progress and
  covered by its scope — a typo in the code you just wrote does not need its own
  number.
- If the work turns out bigger than the issue it started under, **widen the issue
  visibly** — edit its description and criteria — or open a new one. Never widen
  it silently.
- Work that starts as "while I'm here" is exactly what this rule is for.

## Branches
- **Never commit directly to `main`.** Always branch first.
- **Branch naming:** `<username>/<issue-number>-<short-description>`
  - Example: `kkurtev/1-contract-extraction`
  - Lowercase, words separated by `-`, keep the description short.
- One logical change per branch — don't mix unrelated work.

## Commits
- Write clear, imperative messages: `Extract prop conventions from reference`, not `fixed stuff`.
- Reference the issue when relevant — `#12`.
- Commit and push on the issue branch as the work goes. Nothing reaches `main`
  except through a merged PR.

## Versions
- **Semantic versioning, for a plugin made of text:**
  - **patch** — a fix or clearer wording; the agent does the same;
  - **minor** — the agent does something new or different;
  - **major** — something a user depends on breaks: a skill renamed or removed,
    a different way to install.
- **A PR that changes what ships adds its line under `## Unreleased`** in
  `RELEASE-NOTES.md`, saying what somebody who installed the plugin will
  notice, and leaves the version alone.
  - Put the line under a `###` heading for the skill or part it changes: the
    skill's name, *Session hook*, a harness's name, *Listings*. Add the heading
    if it is not there yet.
  - Start the line with one sentence in bold: what somebody who installed the
    plugin now sees. Then, in at most three plain sentences, what happened
    before and why it changed. End with the issue number.
  - Explain any term of the plugin's own the line uses, or leave the term out.
  - The gate fails on a branch touching `hooks/`, `skills/`, `USING.md`,
    `GEMINI.md` or a manifest with nothing under *Unreleased*. `USING.md` and
    `GEMINI.md` are what Gemini CLI loads; `hooks/` is what an install from
    the repository runs. Docs, scripts and rules alone need no line.
- **A release is cut when the owner decides**, as a PR of its own.
  - `scripts/bump.sh` (`minor` / `major` as above) moves the version in every
    file that carries it, and turns *Unreleased* into the new version's section.
    Do not edit the version by hand.
  - Open the new section with a sentence or two on what matters most in it,
    for somebody who uses the plugin. Leave released sections as they are:
    each is already a GitHub Release.
  - The gate fails on a moved version with no section, or with lines left under
    *Unreleased*.
  - Its body has one `Closes #<n>` for each issue labelled `awaiting-release`
    (`uic-issues.md`).
  - If it moves `release` (`MOVE_RELEASE`, below, is `yes`), then before it
    merges, push the branch and validate the repository at that branch in
    Anthropic's directory portal (claude.ai/directory/manage), without
    submitting it. Fix a policy hold or a block on a file `release` carries,
    then run the gate and validate again: the directory holds every version
    that has one.
  - The pull request that sets `MOVE_RELEASE` back to `yes` moves `release` too,
    and is validated the same way. No other pull request is.
  - After it merges, go through every issue it closed: the release comment,
    the label off, and `Done` (`.claude/skills/uic-triaging/SKILL.md`,
    *When a release is cut*).
- Six files carry the version: the manifest of each harness and the
  marketplace entry. Only `.claude-plugin/plugin.json` is read when a plugin
  updates, so the other five drift with nothing to complain — which is why the
  script exists.
- **Merging a release tags it.** `.github/workflows/release.yml` tags
  `v<version>`, publishes its section as a GitHub Release, and points the
  `release` branch at the files an install uses from that tag. An installed
  copy updates when `plugin.json` names a new version, so users receive
  releases, not every merge.
  - `release` moves only while `MOVE_RELEASE` in the workflow is `yes`. With
    `no`, the version is still tagged and published as a GitHub Release, and
    every install from `release` — the directory's, Codex's — stays on the last
    version `release` carries. The release section says so.
  - The pull request that sets it back to `yes` moves `release` to the current
    version when it merges.
- **OpenAI's plugin directory takes a ZIP, not the repository.**
  - Every version uploaded is a new package version, which OpenAI reviews
    again before it is published.
  - Upload one when the skills change in substance, as with cursor.directory.
  - It refuses lifecycle hooks, so the package leaves `hooks/` out. It carries
    only the Codex manifest, the skills, the icon and the licence:
    `git archive --format=zip -o ui-consistency-<version>.zip v<version> -- .codex-plugin skills .claude-plugin/icon.svg LICENSE README.md`
- **Nobody commits to `release`.** Development stays trunk-based on `main`;
  `release` only ever carries a release — the last one, unless `MOVE_RELEASE`
  holds it back — and Anthropic's directory follows it.
  - It holds what an install uses — the `SHIPPED` list in
    `scripts/version-check.sh`, the readme and the licence — and nothing else:
    from an organisation it has not verified, the directory accepts only
    Markdown, text, JSON, YAML and images.
  - It carries no hook: the directory holds a command hook from an organisation
    it has not verified. `hooks/` stays out of `SHIPPED`, so an install from
    `release` — the directory's, Codex's — runs none, and one from `main` runs
    it. `scripts/check-packaging.sh` fails on a hook `release` would carry.
- **To work on the latest**, add the local clone as the marketplace
  (`CONTRIBUTING.md`): every change applies at the next session, with no
  release.

## Pull requests
- What happens before a PR is opened, and in what order, is `uic-pr.md`.
- Open the PR against `main` with the template filled in.
- **Merge it once `scripts/gate.sh` and the GitHub `gate` check pass**, the body
  names the three reviews and the run of a change to what an agent loads
  (`uic-pr.md`, step 9), and, where it moves `release`, the directory's
  validation found no hold or block on a file `release` carries (*Versions*).
  The owner reads that as the review; do not stop to ask for permission to
  merge. Squash, with the PR number in the subject.
- `gh pr create` and `gh pr merge` go through GitHub's GraphQL API, whose limit is
  shared by every tool on the account. When it is exhausted, the REST API
  (`gh api repos/<owner>/<repo>/pulls`, `…/pulls/<n>/merge`) still works.
- If a session runs `superpowers:finishing-a-development-branch`, its choice is
  *push and create a PR*, merged as above.

## Cleanup
- After a branch is merged, delete it **only on the remote** (`origin`).
- **Keep the local branch** — never run `git branch -d` locally for cleanup.

## Project board
Work is tracked on GitHub Project #3 (`Todo` / `In Progress` / `Awaiting release`
/ `Done`). `Awaiting release` holds only an issue from a user whose fix merged,
until the release that carries it (`uic-issues.md`).

- **When you start working on an issue, move it to `In Progress`.** Do this before the first commit, not after.
- **When its PR is merged, close the issue and move it to `Done`**, with the criteria as they stand on it. Both — a closed issue left in `Todo` is as misleading as an open one sitting in `Done`.
- If the issue is from a user, move it to `Awaiting release` instead, and to
  `Done` when the release closes it.
- Every issue you open goes on the board, in `Todo`.
- The board is GraphQL only. When the limit is exhausted, note the moves owed and
  make them when it resets.