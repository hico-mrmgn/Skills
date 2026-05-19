> **Note**: This is an English reference translation. The authoritative version is [SKILL.md](./SKILL.md) (Japanese). Only `SKILL.md` is loaded by the Claude Code skill runtime — this file is for human readers.

# Issue Intake (As-Is / To-Be → Issue) Skill

This skill is responsible **only for the issue-filing phase**. It is the entry point for PdMs, CS members, or anyone who wants to ticket a request before doing anything else. It does not step into the implementation phase.

---

## When to use this skill

✅ **Use**:
- Input already structured as "As-Is: ... / To-Be: ..."
- Vague requests such as "I want to be able to do X", "X is buggy", "It would be nice if X"
- "Please make this a ticket", "Create an issue", "I want to file a request"
- Multiple requests you want to file together (apply the skill once per request)

❌ **Do not use**:
- The issue number is already decided → go to `github-issue-pr-flow` (implementation phase)
- You are still at the idea stage and want to organize the spec → go to `pdm-design-doc`
- Chat, research, or read-only tasks

---

## Relationship to upstream/downstream skills

```
pdm-design-doc          (idea → Design Doc / spec)
       ↓
issue-intake            ← this skill (As-Is/To-Be → Issue)
       ↓
github-issue-pr-flow    (Issue → branch → implementation → PR)
```

Each skill **passes work forward one way only**. Never circle back into implementation.

---

## Standard flow

### Step 1. Organize the input as As-Is / To-Be

Branch by input pattern.

#### Pattern A: As-Is / To-Be is explicit
Use it as-is. Confirm any ambiguous parts one sentence at a time.

#### Pattern B: Bug-report style ("X is broken", "X doesn't work")
- As-Is = the current broken behavior
- To-Be = the working behavior
- Type label = `bug` candidate

#### Pattern C: Feature-request style ("It would be nice if X", "I wish I could X")
- As-Is = "Currently X is not possible / X does not exist"
- To-Be = the requested behavior
- Type label = `enhancement` candidate

#### Pattern D: Too vague ("UX feels off", "It's hard to use")
- Do not guess — **ask the user** to make it concrete
  - "Which screen and which action feels off, and how?"
  - "Who is having trouble, and in what situation?"
  - "What would 'good enough' look like?"
- If you cannot make it concrete, do not file — instead point them to `pdm-design-doc`

#### Additional intake: target user / usage scenario

To capture "who is struggling and when" in a structured way even when a non-engineer is filing the issue, ask about the following in addition to As-Is / To-Be.

- **Target client**: the user persona with the highest need for this issue (e.g. "Admins in the X industry", "New staff", "First-time users")
- **Usage scenario**: when, where, and during what activity the problem occurs (e.g. "While rushing to enter monthly reports just before the deadline", "While switching between multiple cases that are open at the same time")

If the input already covers these, just extract them. If not, ask the user. If you still cannot pin them down, it is fine to proceed with them blank (Step 4-c will drop the empty sections).

Required level by type label:
- `enhancement`: **strongly recommended** (high-value material for the PdM to decide "build it or not / priority")
- `bug`: **optional** (repro steps usually cover the same ground; write only what is easy)
- Other: optional

**After organizing, always confirm with the user** before moving on:

```
I'm planning to file the following. Is this OK?

As-Is: <summary>
To-Be: <summary>
Target user: <summary or blank>
Usage scenario: <summary or blank>
Estimated label: <type label>
```

Do not proceed to Step 2 without user approval.

---

### Step 2. Lightly inspect the code and locate the relevant area

**Goal**: provide material that lets the PdM decide whether to implement this issue. **Do not** investigate implementation approaches or full impact analysis (that is the job of `github-issue-pr-flow`).

#### Do (keep it lightweight)
- Run `grep` or filename search 1–2 times on the keywords from As-Is / To-Be (screen names, feature names, UI elements, error messages)
- Note 1–2 likely files or components
- Pick up vocabulary (function names, component names) that will sharpen the duplicate-check keywords in Step 3

#### Do not
- Investigate implementation approaches in detail
- Map the full impact surface
- Read internal logic at the function level
- Suggest refactors or "while you're at it" fixes

#### How to use what you found
- Reinforce keywords for the duplicate check in Step 3
- In the "Notes" section of the issue body (Step 4), list 1–2 of the relevant files / components
- Sharpen even a vague request to something like "around the X button on the Y screen" so the PdM can decide

#### When you cannot locate it / there are too many candidates
- Cannot find a target → As-Is is probably too vague. Go back to Step 1 and ask the user
- Too many hits to narrow down → ask the user "Roughly which area is this about?"
- If still unresolvable → write "target area not identified" and proceed (defer to PdM judgment)

#### When the project is not using issues / is not a code repository
- Skip this entire step and go to Step 3

---

### Step 3. Duplicate check against existing issues

Search with `gh issue list --search "<keywords>" --state all --limit 20`.

#### How to build keywords
- Extract 2–3 key nouns/verbs from To-Be / As-Is
- Try synonyms and related terms (e.g. "notification" + "alert" + "email")
- Narrow with `--label <label>` when useful

#### Format for presenting results

```
Duplicate check results:

🔴 Strong candidate (open):
- #12 Notification improvements on the X screen (created: 2026-04-01, labels: enhancement, P2)

🟡 Weak candidate (closed):
- #23 Send X notification by email (created: 2026-03-10, closed: 2026-03-15)

Options:
a) Add to #12 (post additional info as a comment)
b) File a new issue
c) Reopen #23 and use it
d) Stop
```

**Do not file until the user chooses.**

#### When too many hits make a call impossible
- Suggest narrowing by label or time window
- If still unresolvable, ask the user "Should I look only at the last month?" or "Without a specific label?"

---

### Step 4. File the issue (only when option b is chosen)

#### 4-a. Label check

Get the existing label list:

```bash
gh label list --limit 100
```

**A type label is required.** Infer from the To-Be:
- Bug → `bug`
- New feature / improvement → `enhancement`
- Documentation → `documentation`
- Internal refactor → `refactor` or `tech-debt`
- Security → `security`
- Adding tests → `test`

If a matching label does not exist, **confirm with the user**: "I plan to use `X`. Should I create a new label `Y`?" Never run `gh label create` without approval.

Priority / area labels (`P0` / `P1` / `ux` / `manual`, etc.) only when the user has explicitly stated them.

#### 4-b. Title

- Within 70 characters
- A verb phrase rooted in the **To-Be**, like "Make it possible to do X for Y" / "Show X when Y happens"
- Match the style of existing issues in the repo (check with `gh issue list --limit 10`)
- Prefix examples: `feat:` `fix:` `docs:` `refactor:` `chore:` (follow the repo's convention)

#### 4-c. Body template

```markdown
## As-Is
<Current state in 1–3 sentences>

## To-Be
<Desired state in 1–3 sentences>

## Target user
<The user persona with the highest need, in 1–2 sentences. Example: "Managers who batch-enter monthly reports right before the deadline." Delete the whole section if blank>

## Usage scenario
<When / where / during what activity the problem occurs, in 1–2 sentences. Example: "While working with multiple cases open at the same time and switching between them." Delete the whole section if blank>

## Acceptance criteria
- [ ] <Conditions that, when met, mark this as done>
- [ ] <Phrased to be as verifiable as possible>
- [ ] (If UI changes are involved) Manual / release notes / screenshots updated in the same PR
- [ ] (If applicable) E2E tests added or updated

## Notes
<Related issues / URLs / screenshots / reference implementations / files & components identified in Step 2. Delete the section if blank>
```

**Acceptance criteria are strongly recommended.** Locking down "what counts as done at implementation time" at intake prevents downstream misalignment. If you cannot write them, note "the user will fill these in later" and file anyway.

**Target user / usage scenario**: if Step 1 collected them, copy them over. Strongly recommended for `enhancement` (PdM decision input), optional for `bug` (repro steps usually substitute). If blank, drop the whole section when filing (do not leave empty sections).

The **manual / release notes / E2E** items naturally drop out for projects that do not have those workflows (uncheck the box at filing time). If the project's `CLAUDE.md` documents manual / release-note rules, it is helpful to point to that in the Notes section.

#### 4-d. Run `gh issue create`

```bash
gh issue create \
  --title "<title>" \
  --label "<type label>" \
  --label "<additional label (optional)>" \
  --body "$(cat <<'EOF'
<body template>
EOF
)"
```

#### 4-e. Confirm label assignment

```bash
gh issue view <number> --json labels
```

An empty labels array is an error. Add a label with `gh issue edit` before continuing.

---

### Step 5. Comment on an existing issue (only when option a is chosen)

```bash
gh issue comment <number> --body "$(cat <<'EOF'
Additional info:

## As-Is
...

## To-Be
...

(Related: added via the issue-intake skill)
EOF
)"
```

If labels or priority should change, confirm with the user and update with `gh issue edit`.

---

### Step 6. Reopen (only when option c is chosen)

```bash
gh issue reopen <number>
```

Then add a comment as in Step 5. Include one sentence in the comment explaining whether the reopen reason is "closed too early" or "regression".

---

### Step 7. Report completion

Report the following to the user and **stop**:

- Issue URL
- Labels applied
- Status (newly filed / comment added / reopened)
- **A handoff line: "For implementation, hand `#<number>` to `github-issue-pr-flow`."**

**Prohibited**:

🚫 Do not cut a branch from here
🚫 Do not proceed into implementation
🚫 Do not bundle in "while we're at it" fixes
🚫 Do not create new labels without user approval

If the user wants to push through to implementation, they must explicitly say "implement this" as the next input. At that point it becomes `github-issue-pr-flow`'s job.

---

## Edge cases

### Input contains multiple problems
- Split into one problem at a time, then go back to Step 1
- Ask: "This looks like it could split into 3 issues. File them separately or bundle them?"

### A similar issue already exists and the user wants the priority raised
- Don't file; instead use `gh issue edit <number> --add-label P0` or similar
- Report: "Changed priority from P2 → P0."

### Screenshots / attachments are involved
- `gh issue create` does not support attachments, so after filing ask the user to **attach manually in the issue edit UI**
- Put a one-liner in the body noting the planned file name and purpose (e.g. `Screenshot: error-toast.png (the screen at reproduction)`)

### Repositories that do not use issues
- Confirm: "Does this repository use issues?"
- If not, this skill does not apply. Point to the edge-cases section of `github-issue-pr-flow`.

### CLAUDE.md / project-specific rules exist
- If there is a `CLAUDE.md` at the repo root, read it before filing (it may contain project-specific label rules or template requirements)

---

## Do not

🚫 File while As-Is / To-Be is still unclear (always confirm with the user)
🚫 File without a duplicate check
🚫 Proceed into implementation right after filing
🚫 Create new labels without user approval
🚫 Cut a branch / open a PR yourself (implementation is `github-issue-pr-flow`'s responsibility)
🚫 Unilaterally choose "file a new one just in case" when a duplicate candidate exists

---

## Checklist (at end of work)

- [ ] As-Is / To-Be confirmed with the user
- [ ] (For `enhancement`) Target user / usage scenario confirmed (blank is OK)
- [ ] Relevant code area lightly inspected (or "not a code repo / could not locate" stated)
- [ ] Duplicate check against existing issues performed
- [ ] Followed the user's choice (a/b/c/d)
- [ ] At least one label applied (verified with `gh issue view --json labels`)
- [ ] Issue URL returned to the user
- [ ] Handoff line "implementation goes to `github-issue-pr-flow`" delivered
- [ ] No branch cut, no PR opened
