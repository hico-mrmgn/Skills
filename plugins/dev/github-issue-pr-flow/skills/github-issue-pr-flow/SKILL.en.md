> **Note**: This is an English reference translation. The authoritative version is [SKILL.md](./SKILL.md) (Japanese). Only `SKILL.md` is loaded by the Claude Code skill runtime — this file is for human readers.

# GitHub Issue → Branch → PR Workflow (Implementation Phase)

This skill is the workflow for **implementing an issue that already exists**. It owns reading the issue, cutting a branch, implementing the change, and opening the PR.

**Direct commits to `main` and direct merges are forbidden. Only the owner runs the actual merge.**

---

## Relationship to the upstream skill

```
issue-intake            (As-Is/To-Be → file issue)
       ↓
github-issue-pr-flow    ← this skill (Issue → branch → implementation → PR)
```

**If the issue has not been filed yet, this skill does not handle it.** Call `issue-intake` first, finish filing the issue, then come back.

---

## When to use this skill

✅ **Use**:
- The user provides an issue number ("Do #42", "Implement issue 12")
- "Pick up the next one from the backlog" / "Take the next P1"
- The user says "Fix X" and an existing issue covers it
- Documentation, migrations, seed, etc. — any change that requires a commit, as long as it has an issue

❌ **Do not use**:
- A request without an issue yet → go to `issue-intake`
- Still at the idea stage and want to organize the spec → go to `pdm-design-doc`
- Read-only / research / answering questions
- Touching local temp files (`/tmp` etc.)
- Updating Claude settings (`~/.claude/...`)

---

## Standard flow

### Step 0. Check the current branch

```bash
git status
git branch --show-current
```

- If you are on a branch other than `main`, ask the user whether to keep working there or cut a new branch
- If there are uncommitted changes, always confirm what they are before moving on

---

### Step 1. Pin down the target issue

#### Pattern A: User specifies the issue number
Use it directly. Read it with `gh issue view <number>`.

#### Pattern B: "Do the next one" / "From the backlog"
Narrow down candidates and present them:

```bash
# Sort by priority label
gh issue list --state open --label "P0" --limit 5
gh issue list --state open --label "P1" --limit 5

# By type, ordered by recent creation
gh issue list --state open --label "bug" --limit 10

# Assigned to me
gh issue list --state open --assignee @me --limit 10
```

Present candidates to the user in this format:

```
Backlog candidates (open):

🔴 P0 (0)

🟠 P1 (2):
- #42 Prevent Open Redirect by validating the next param after login (created: 2026-04-01)
- #38 Strengthen MIME validation for submitted assignment files (created: 2026-03-28)

🟡 P2 (5):
- #45 ...

Which one should I implement? (specify by number)
```

Do not enter implementation until the user picks one.

#### Pattern C: "Fix X" (no issue number)
1. Search existing issues with `gh issue list --search "<keywords>" --state open --limit 10`
2. If you find a match, confirm: "Did you mean `#X`?"
3. If you find no match, **point the user to `issue-intake` so they can file one first** (this skill does not file issues)

---

### Step 2. Read the issue and confirm scope

```bash
gh issue view <number> --json title,body,labels,assignees,milestone,state
```

Points to check:

- **Title and body (As-Is / To-Be / Acceptance criteria)** are aligned with what you are about to do
- **Labels** (type / priority / area) — what kind of effort is this?
- **State** is open (if closed, confirm whether to reopen)
- **The issue isn't stale** — if it was filed months ago, the spec may have shifted. Summarize it in one sentence and ask the user "Still this?"
- **Related issues / PRs** — quickly check `#X` links in the body or any nearby branch names

**If the scope drifts from the issue, confirm with the user**:
- "The issue only mentions A. Should I also do B?"
- "Looking at the issue, A seems like it should be split into its own issue. What would you like to do?"

Do not expand scope without approval.

---

### Step 3. Cut a branch that includes the issue number

```bash
git checkout main
git pull
git checkout -b <number>-<short-english-kebab-case-description>
```

Example: Issue #42 is "Fix copy on the login screen" → `42-fix-login-copy`

**Rules**:
- The branch name starts with the issue number
- Separator is `-`
- The description is English, lowercase, kebab-case, within 5 words
- If the repo already uses prefixes like `feature/` or `fix/`, follow that convention (check with `git branch -a`)

**Note**: When patterns B/C hand you multiple issues, the rule is **1 issue = 1 branch = 1 PR**. If you want to bundle them, confirm with the user.

---

### Step 4. Implement and commit

- Follow normal editing rules while implementing
- Match commit-message style to existing history (check with `git log --oneline -20`)
- Do not stuff too much into a single PR. If scope balloons, split off another issue (file the extra issue with `issue-intake`)
- If there is a project `CLAUDE.md`, always read it (typecheck / lint / build completion criteria, etc.)

#### Step 4-b. Adding E2E tests (required)

When you **add a feature, add a screen, change UI, or change a business flow**, **add the matching E2E tests in the same PR.** Do not split tests into a separate PR.

**Procedure**:

1. **Check whether the project has an E2E environment**
   - Look for `package.json` / `playwright.config.*` / `cypress.config.*` / an `e2e/` directory etc.
   - If none → skip the E2E obligation (but **always report to the user**: "E2E environment is missing, so no tests were added")

2. **Check whether the change is already covered by existing tests**
   - `grep` or filename-search for `*.spec.ts` corresponding to the affected pages/components
   - Existing test exists and behavior changes → update that test
   - Existing test exists but the new code path is uncovered → add cases
   - No corresponding test at all → create a new `*.spec.ts`

3. **Minimum cases to cover**
   - Happy path (the normal flow runs to completion)
   - At least one of: a major validation error / a permission error / an empty state
   - If there is role-based access control → role-switching cases

4. **Test approach**
   - **Always reference** a skill like `playwright-test` if the project has one
   - Prefer `getByRole` / `getByLabel` for locators. `data-testid` is a last resort
   - Reuse the existing Page Object Model (POM) if available

5. **Run the tests**
   - Run the added/updated tests locally and confirm they are green
   - Also run related existing tests to confirm no regressions

**Cases where E2E does not need to be added** (only when applicable):
- A pure refactor with zero changes to behavior or UI
- Documentation-only changes
- Build / CI / dependency maintenance with no behavior impact
- Backend internal re-implementation where end-to-end observable behavior does not change (covered by unit tests like Vitest)

**Cases where E2E should be added but cannot** (time / technical constraints):
Always write "E2E test not added (reason: ...)" in the PR body and file a follow-up issue via `issue-intake`. Tell the user verbally too. Do not silently skip.

#### Step 4-c. Updating user-facing documentation (required when the project has it)

When you change UI or user-visible behavior, **update the related documentation in the same PR**. Do not push it to a follow-up PR.

**Procedure**:

1. **Check whether the project has any of the following**
   - An operations manual (`app/manual/*` / `docs/manual/*` / a usage section in README, etc.)
   - Release notes / CHANGELOG (`app/release-notes/*` / `CHANGELOG.md`, etc.)
   - Screenshots (`public/manual/images/*` / `docs/screenshots/*`, etc.)
   - If the project `CLAUDE.md` documents a dedicated procedure, **that takes top priority** (project-specific rules like file paths, capture resolution, template structure)

2. **What to update**
   - Manual body text (description and steps for the affected page)
   - Release notes (if the change is user-visible, add an entry; category should follow project convention — `feature` / `improvement` / `security` / `fix`, etc.)
   - Screenshots (always re-capture when UI changes — log in as the appropriate role and state)

3. **Cases where no update is needed**
   - Pure internal refactor / type cleanup
   - CI / dependencies / lint config / build config
   - Changes only to developer-facing docs (CLAUDE.md, README, .env.example, etc.)
   - Backend internal re-implementation where end-to-end observable behavior does not change

4. **When you decide no update is needed**, always write "manual / release notes update not needed (reason: ...)" in both the PR body and the completion report. Do not silently skip.

5. **When UI changes but the screenshot refresh does not fit**, write "screenshot not refreshed (follow-up)" in the PR body and file the follow-up as a separate issue via `issue-intake`.

**Judgment-call cases**:
- Backend-only security hardening → decide on "is this worth telling users?". If yes, add a `security`-category release note; if no, omit
- Minor copy / color / margin tweaks → omit when isolated; include when bundled in a polish PR

#### Step 4-d. Secret / PII scan for commit messages and PR body (required)

**Run this both right before committing and right before composing the PR body.** Once pushed, commit messages and PR bodies are visible to anyone on a public repo and remain in history even if you edit them later, so pre-submit is the only real defense.

##### What to scan for

| Category | Example patterns |
|---|---|
| Credentials | `sk-[A-Za-z0-9]{20,}` (OpenAI etc.), `ghp_` / `gho_` / `ghs_` / `ghu_` / `github_pat_` (GitHub), `xox[baprs]-` (Slack), `AKIA[0-9A-Z]{16}` (AWS), `Bearer\s+[A-Za-z0-9._-]{20,}`, `password\s*[:=]\s*\S+`, `api[_-]?key\s*[:=]\s*\S+`, `secret\s*[:=]\s*\S+`, `-----BEGIN .*PRIVATE KEY-----` |
| Personal info | Email `[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}`; phone numbers `0\d{1,4}-?\d{1,4}-?\d{3,4}` / `\+\d{1,3}[-\s]?\d{6,14}`; real personal names (full names or kanji names that clearly identify an individual) |
| Internal URLs / IPs | Private IPs (`10\.\d+\.\d+\.\d+`, `172\.(1[6-9]\|2\d\|3[01])\.\d+\.\d+`, `192\.168\.\d+\.\d+`); internal TLDs like `*.internal` / `*.local` / `*.corp` / `*.intra` / `*.lan`; local paths like `/Users/<name>/` / `/home/<name>/` |

##### Procedure

1. **Collect the text to scan**
   - Commit: the full commit message you are about to pass to `git commit -m` / HEREDOC
   - PR body: the full body you are about to pass to `gh pr create --body` (including boilerplate lines like `Closes #N`)

2. **Run pattern matching**
   - Write the text to a temp variable / file and run `rg` (ripgrep) or `grep -E` for each category
   - Example:
     ```bash
     printf '%s' "$body" | rg -n -i \
       -e 'sk-[A-Za-z0-9]{20,}' \
       -e 'ghp_[A-Za-z0-9]{30,}' -e 'github_pat_[A-Za-z0-9_]{50,}' \
       -e 'xox[baprs]-[A-Za-z0-9-]{10,}' \
       -e 'AKIA[0-9A-Z]{16}' \
       -e '(password|secret|api[_-]?key)\s*[:=]\s*\S+' \
       -e 'Bearer\s+[A-Za-z0-9._-]{20,}' \
       -e '-----BEGIN .*PRIVATE KEY-----' \
       -e '[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}' \
       -e '\b0\d{1,4}-?\d{1,4}-?\d{3,4}\b' \
       -e '\b10\.\d{1,3}\.\d{1,3}\.\d{1,3}\b' \
       -e '\b192\.168\.\d{1,3}\.\d{1,3}\b' \
       -e '\.(internal|local|corp|intra|lan)\b' \
       -e '/(Users|home)/[^/[:space:]]+/'
     ```

3. **When something matches**
   - Show the user the **line number and the matched fragment**
   - Have the user choose one of:
     - **Proceed**: the value is safe to publish (public domain, sample dummy value, `example.com`, etc.)
     - **Fix**: redact / remove / refactor the fragment, then re-scan
     - **Abort**: cancel the commit / PR creation
   - **Claude must not auto-mask the value** — false positives can produce unintended replacements, so the human owns the call

4. **Common false positives** (typical "proceed" cases)
   - Documentation dummy emails like `example@example.com` / `user@example.com`
   - `localhost` / `127.0.0.1` / `0.0.0.0` (private, but ubiquitous)
   - Already-public product domains or URLs the repo already publishes
   - Public-key fingerprints of OSS projects
   - Content already in past commits (removal doesn't erase history, so unless new info is being added it is fine to proceed)

##### When skipping is allowed

- Only when the user **explicitly** says "Skip the secret scan" / "No need to scan"
- Otherwise never skip — run the scan even for one-line commit messages

##### Hard rules for Claude

🚫 Do not skip user confirmation on a hit and proceed thinking "this is probably fine"
🚫 Do not silently rewrite the matched fragment and submit
🚫 Do not assume "I can edit the PR body later to remove it" — git history retains it
✅ When in doubt, stop and show the user

---

### Step 5. Push and open the PR

**Before running `gh pr create`, run the Step 4-d secret / PII scan against the PR body as well.** Even if commits passed the scan, the PR body is independent text that needs its own pass.

```bash
git push -u origin HEAD
gh pr create --title "<concise title>" --body "$(cat <<'EOF'
## Summary
- <1–3 lines summarizing the change>

## Changes
- <change 1>
- <change 2>

## Test plan
- [ ] <verification item 1>
- [ ] <verification item 2>

Closes #<issue number>

🤖 Generated with [Claude Code](https://claude.com/claude-code)
EOF
)"
```

**Important**:
- Always include `Closes #<issue number>` in the body (required for the auto-close behavior described below)
- Align the PR title with the issue title, or make it more specific
- Whether to use `--draft` depends on the situation. Use draft when you want CI to run while continuing work

#### How GitHub auto-closes issues (must read)

GitHub automatically closes the referenced issue **when the PR is merged into the default branch (= `main`)** if any of the following keywords appears in the PR body or a commit message.

- `Closes #<number>` / `Close #<number>` / `Closed #<number>`
- `Fixes #<number>` / `Fix #<number>` / `Fixed #<number>`
- `Resolves #<number>` / `Resolve #<number>` / `Resolved #<number>`

**Rules**:
- In this skill we standardize on `Closes #<number>` (do not invent verb variants)
- When a PR closes multiple issues, **repeat the keyword for each one**: `Closes #12, Closes #34` (`Closes #12, #34` does not work)
- To close an issue in another repo, use `Closes owner/repo#number`
- Auto-close fires on merge even for draft PRs (only the merge condition matters)
- Works with Squash / Rebase / Merge
- Auto-close **does not** fire when:
  - The PR is merged into a branch other than main
  - The keyword only appears in the PR title / review comments / code comments (it must be in the PR body or commit body)
  - The keyword sits inside a code block or quote

**Verification**: After creating the PR, run `gh pr view <PR number>` and visually confirm that `Closes #<number>` is in the body. If it is missing, fix it with `gh pr edit <PR number> --body "..."`.

---

### Step 6. Report completion

Report the following to the user and **stop**:

- Issue URL
- PR URL
- List of changed files (bulleted)
- What you intentionally did **not** touch
- Whether manual / tests were updated (always state this when the project's CLAUDE.md requires it)

**Do not**:

🚫 Run `gh pr merge`
🚫 `git push origin main` or otherwise push directly to `main`
🚫 Force-merge a PR with `--admin`
🚫 Rebase / force-push `main` without permission
🚫 **Run `gh issue close`** (see below)

Only execute the merge if the user **explicitly** says "merge it" / "please merge". Otherwise do not merge.

---

## When to close issues (strict)

**The moment the PR is merged into `main`, GitHub detects the `Closes #N` keyword and auto-closes the issue. Claude is forbidden from closing it manually.**

🚫 **Forbidden actions**:
- Running `gh issue close <number>`
- Telling the user to press "Close issue" in the GitHub Web UI
- Pre-closing because "implementation is done"
- Closing the issue when you create the PR (closing before merge)
- Closing the issue alone when the change went through some other path (direct commit / cherry-pick, etc.) without merging the PR

✅ **Correct behavior**:
- After creating the PR, **leave the issue OPEN**
- The owner merges into main
- GitHub auto-closes the issue (the PR is recorded in `closedByPullRequestsReferences`)
- Claude does not touch issue closure at all

**Exception**:
Only run `gh issue close` when the user **explicitly** says "Close issue #N". "Implementation is done" / "PR is up" / "It's been merged" are not grounds — auto-close still owns those cases.

**When an issue should be closed for non-implementation reasons** (e.g. duplicate / spec change made it unnecessary):
Claude still does not close it. Ask the user "This issue looks unneeded — close it?" and wait for an explicit "close it".

---

## Edge cases

### Issue has not been filed yet
This skill does not file issues. Tell the user **"Call `issue-intake` first to file the issue, then come back."** Do not invoke `gh issue create` on your own.

### Repository does not run on issues
Ask the user "Does this repository use issues?" If not, skip the issue step and proceed with branch + PR only (write the change description directly into the title / body).

### Urgent fix that wants to skip the flow
Only when the user explicitly says "Push directly to main" / "Just open a PR without an issue", follow the instruction. Do not propose skipping on your own.

### Mid-work branch already exists
If there is an in-progress branch, ask the user whether to continue on it or cut a new one. Do not switch branches on your own.

### Scope grows during implementation
- If the work needs to exceed the original issue's scope, **stop implementing and confirm with the user**
- "Should the extra work be split into a separate issue? Or update this issue to include it?"
- If you split, file the new issue via `issue-intake` and work on a separate branch

### Issue body diverges from reality (stale / vague)
- If the As-Is / To-Be in the issue body does not match the current state, **ask the user whether to update the issue itself before implementing**
- Do not silently rewrite the body

---

## Checklist (at end of work)

- [ ] Pinned down the target issue and agreed on scope with the user
- [ ] Cut a branch that includes the issue number
- [ ] Commit messages follow the repo's style
- [ ] **Added or updated E2E tests** (or stated "not needed / no environment / not added + reason" in the PR body)
- [ ] Added/updated E2E tests are green locally
- [ ] **Updated manual / release notes / screenshots** (or stated "not needed / feature does not exist / not done + reason" in the PR body)
- [ ] **Ran the Step 4-d secret / PII scan on the commit messages and the PR body** (zero hits, or any hits explicitly approved by the user)
- [ ] `Closes #<number>` is in the PR body (verified via `gh pr view`)
- [ ] Did **not** merge into main
- [ ] Did **not** manually close the issue (left OPEN, awaiting PR merge)
- [ ] Reported the Issue URL and PR URL to the user
- [ ] Told the user "the issue will auto-close when the PR is merged into main"
