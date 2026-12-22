---
name: cycle
description: Post-session documentation chain — propagate changes through lab-notebook, journal, architecture, MEMORY, snapshot, then commit and push after the user confirms.
user-invocable: true
argument-hint: "[scope summary for commit message]"
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# Post-Session Cycle (Psychology Agent)

Ensures every session's decisions, findings, and reasoning propagate through the
full documentation chain. Run at the end of any session with meaningful work.

### When to run

Run /cycle **once, after all work in the session completes.** Do not run it
mid-session when the user might continue working — any work done after /cycle
produces undocumented changes that require running /cycle again, duplicating
effort and creating redundant commits.

**Gotcha (Session 57):** If the user asks "what's next?" and the answer leads to
more work, that work should finish before /cycle runs. The phrase "what's next?"
can mean "what should we do next session?" (safe to /cycle) or "let's keep going"
(defer /cycle). When ambiguous, ask.

/cycle does NOT call itself. If post-cycle work occurs, the next session's
/cycle Step 2 cross-check catches anything that slipped through.

**Markdown only:** /cycle writes markdown files and git commits, nothing else. It
does not use `state.db`: `scripts/dual_write.py`, `scripts/schema.sql`, and the
bootstrap script exist here only as broken symlinks to `../platform/shared/scripts/`,
which this repository does not contain. Markdown already serves as the source of truth.

**Asks before publishing:** /cycle never commits or pushes until the user answers
the question in Step 12. This holds when another skill, such as `/iterate`, starts it.

**Therapy sessions stay out:** if the session used therapeutic mode (`/therapy`),
record nothing about those conversations in any step: no lab-notebook entry, no
journal, lessons, or TODO item, no memory update, no snapshot. Document only
changes to the repository itself. If nothing else happened, skip every step.

**Design principle:** The psychology agent maintains several overlapping documents at
different levels of abstraction. Each serves a distinct audience and purpose:

| Document | Audience | Purpose | Abstraction |
|---|---|---|---|
| `journal.md` | Peer reviewers, future self | Research narrative — why decisions were made, what was resolved, what the data or reasoning revealed | Highest — tells the story |
| `docs/architecture.md` | Technical collaborators | Design decisions and system spec — all resolved choices, authority hierarchy, component specs | Medium — shows the decisions |
| `lab-notebook.md` | Future self, collaborators | Session log — what happened, when, with what artifacts; Current State block | Chronological — records the timeline |
| `ideas.md` | Authors | Speculative research directions — not committed, not retired; marked by precondition | Generative — captures the possible |
| `TODO.md` | Authors | Forward-looking task backlog — open items only; completed items route to lab-notebook | Operational |
| `MEMORY.md` | Claude across sessions | Volatile orientation state — active thread, design decisions, cogarch quick-ref | Cross-session context |
| `docs/cognitive-triggers.md` | Claude | Full T1–T12 trigger system — canonical, in-repo | Operational infrastructure |
| `CLAUDE.md` | Claude Code (auto-read) | Stable conventions — communication policy, accessibility, project structure, skills | Foundational — how the project works |
| `docs/MEMORY-snapshot.md` | Fresh Claude sessions | Committed copy of MEMORY.md — portable orientation for fresh installs | Bootstrap context |
| `docs/cognitive-triggers.md` | Claude + fresh sessions | Full trigger system — canonical location (no separate snapshot needed) | Operational infrastructure + bootstrap |

When something changes, update relevant documents *at the appropriate level of
abstraction*. A resolved design decision needs an entry in architecture.md (facts),
possibly a journal paragraph (if it reveals something significant), and an Active
Thread update in MEMORY.md. A routine cogarch tweak might only need cognitive-triggers.md.

---

## Checklist

Work through each step. Skip any that don't apply to the session's changes. When
in doubt whether a step applies, check the document's current state — if accurate, skip.

### 1. Identify What Changed

- Summarize from context what was done this session
- Categorize: design decisions, cogarch changes, new skills, architecture specs,
  research findings, ideas, documentation-only, bugfix
- Categorization determines which downstream documents need updates

### 2. Update lab-notebook.md

Always update. This is the most universal step — every session with meaningful work
gets an entry.

**Current State block** (top section, *overwrite in place* — not appended):

- Update item statuses: ✓ (complete), ✗ (pending), ⚑ (blocked)
- Add new tracked items if new deliverables emerged this session
- Remove items that are now fully complete and stable (route to journal if significant)

**New session entry** (append at bottom of session log):

- Header: `## YYYY-MM-DDTHH:MM TZ — Session N (1-line summary)`
  Run `date '+%Y-%m-%dT%H:%M %Z'` before writing. No approximate timestamps.
- Bullet points: what was done, what decisions were made, what artifacts created
- Cross-references: `▶ journal.md §N, docs/architecture.md` for detailed write-ups
- Note skills created mid-session that need restart to load
- Epistemic flags: end the entry with a `⚑ EPISTEMIC FLAGS` block, or
  `⚑ EPISTEMIC FLAGS: none identified.`

**Open Questions** (end of current state block):

- Strike through answered questions with `~~Q: text~~` and add `**ANSWERED:** ...`
- Add new open questions that emerged from the session

### 3. Update journal.md

Update when the session produced something worth narrating — a significant design
decision, a conceptual reframe, a resolved research question, a notable failure.

**When to update:**
- A design decision was resolved and the reasoning matters for the record
- A conceptual reframe changed a class of problems (not just one answer)
- A framework or approach was rejected for documented reasons
- The session revealed something about the project's direction

**When to skip:**
- Routine documentation passes (/cycle itself, doc migrations)
- Minor cogarch tweaks with no conceptual significance
- Task completions that are already fully captured in lab-notebook.md

**How to write:**
- First-person plural ("we resolved," "our analysis found")
- Focus on *why* — the reasoning, not just the outcome
- Add to Table of Contents if a new section is added
- In-text citations where connecting to established literature

### 4. Update docs/architecture.md

Update when any design decision is resolved, modified, or its implementation
approach changes.

- **Decisions table**: add or update resolved decisions with date
- **Component specs**: if a component was designed (psychology agent identity,
  sub-agent comm standard, evaluator logic), add its spec section
- **Status markers**: update ✗ → ✓ for items that are now complete
- **Authority hierarchy**: update only if the hierarchy itself changed (rare)

Skip if no design decisions were made or changed.

### 5. Update ideas.md

- **New ideas surfaced**: add entries in appropriate category with precondition
- **Promoted to TODO**: mark idea as `[→ TODO]` with date
- **Retired**: mark as `[retired — reason]` if superseded by architecture decisions
- **Precondition met**: flag ideas whose stated precondition is now satisfied

### 6. Update TODO.md

Safety net for in-session TODO updates. The primary convention (CLAUDE.md §TODO
Discipline) requires updating TODO.md immediately when completing a work item.
This step catches anything that slipped through.

**Cross-check procedure:**
1. Review what was accomplished this session (from Step 1 categorization)
2. Read TODO.md and compare against session accomplishments
3. Flag any completed work that still appears as open in TODO.md

- **Completed items**: mark complete or remove (summary goes to lab-notebook.md)
- **New items**: add items that emerged from this session's work
- **Stale items**: update status if an in-progress or blocked item has changed state
- **Blocked items**: note what's blocking and what would unblock
- **Preconditions met**: flag items whose stated precondition was satisfied this session

Skip only if the cross-check confirms TODO.md already reflects all session work.

**Work carryover:** For each TODO item worked on this session but not completed,
note its status (in-progress, blocked, or deferred) and the reason in TODO.md.

### 6b. TODO Grounding Audit

Spot-check 1–2 open TODO items against T3 Check 2 (grounding). For each item:

1. **Verify preconditions** — does the stated precondition actually hold?
   Check for the artifact, state, or dependency it claims exists.
2. **Verify consumer** — who uses the output? Does that consumer exist and
   can it consume the output in the format described?
3. **Flag stale items** — if preconditions have changed, the item description
   has drifted from current architecture, or the effort estimate no longer holds,
   annotate the item with findings.

Pick items that haven't been audited recently (no `Session N` annotation in
their description) or that have been open longest.

This step catches grounding failures that accumulate when TODO items persist
across many sessions without re-evaluation. Added Session 56 after discovering
the MCP faceted resource item had 3 undetected grounding failures across 5 sessions.

### 7. Update Memory Files

Memory uses an index + topic file pattern. MEMORY.md is the always-loaded index
(~55 lines). Topic files hold detail and are read on demand.

**Locate the memory directory.** Claude Code derives the folder name by replacing
every character of the project path other than letters and digits with `-`:

```bash
PROJECT_ROOT="$(git rev-parse --show-toplevel 2>/dev/null || pwd)"
MEMORY_DIR="$HOME/.claude/projects/$(printf '%s' "$PROJECT_ROOT" | sed 's/[^A-Za-z0-9]/-/g')/memory"
ls "$MEMORY_DIR" 2>/dev/null || echo "No memory directory at $MEMORY_DIR"
```

If the directory or its `MEMORY.md` does not exist, skip Steps 7 and 10 and say so
in Step 13. Do not create one from `docs/MEMORY-snapshot.md` without asking: that
snapshot may hold another person's session state.

**Routing table — what changed this session → which file to update:**

| Change type | Target file |
|-------------|-------------|
| Active thread (where we stopped, next) | `MEMORY.md` (index) |
| Design decision resolved/modified | `memory/decisions.md` |
| Authority hierarchy changed | `memory/decisions.md` |
| Trigger added/changed, cogarch principle | `memory/cogarch.md` |
| Knock-on depth, adjudication tiers | `memory/cogarch.md` |
| Working principle (edit/date/anti-sycophancy) | `memory/cogarch.md` |
| PSQ calibration, deploy, or open issues | `memory/psq-status.md` |
| User preference | `MEMORY.md` (index) |
| Memory hygiene rule | `MEMORY.md` (index) |

**MEMORY.md index**: update Active Thread to reflect session end state. Keep under 60 lines.

**Topic files**: update only the files that changed this session. No line limit on topic files.

**Memory hygiene (T9)**:
- Remove or update stale entries in any memory file
- Check for duplicates across files (don't add what's already there)
- Verify no speculation is persisted as fact
- Check MEMORY.md line count: target < 60 lines (hard limit 200, but the index
  should stay lean; detail goes to topic files)

### 8. Update docs/cognitive-triggers.md

Update when cogarch itself was modified — triggers added, changed, or retired;
failure analyses added; future mitigations updated. This file lives in the repo
(canonical location), not in auto-memory.

- **New triggers**: add to the appropriate T-slot or after T12
- **Modified triggers**: update the relevant section
- **Future mitigations**: if T11 produced deferred items, ensure each has a
  mitigation entry in the Future Mitigations table
- **Failure analyses** (FA): if a cogarch failure was analyzed this session,
  add an FA entry with the 6-order cascade

Skip if no cogarch changes were made.

### 8b. Update lessons.md

Lessons are written in-moment by T10 and T12 — /cycle is the safety net that
catches anything that should have been written but wasn't.

- **T10 review:** Did any of these fire this session?
  - A transferable pattern error was identified
  - User said "grok" or "internalize"
  - A conceptual reframe changed how a class of problems should be approached
  If yes: verify a lessons.md entry exists. If not, write it now.

- **T12 review:** Did the user signal "good thinking" or "good defensive thinking"?
  If yes: verify the named principle has a lessons.md entry. If not, write it now.

- **Format check:** Any entries written this session — do they have full timestamps?
  Date-only entries need a timestamp if the exact time is known; otherwise leave as-is.

- **Duplicate check:** No two entries for the same pattern. Update rather than append.

- **Schema check:** Any entries written this session — do they have YAML frontmatter
  with `pattern_type`, `domain`, `severity`, `recurrence`, `trigger_relevant`,
  `promotion_status`? If not, add the frontmatter now.

- **Promotion scan:** Count entries by `pattern_type` and `domain`. If 3+ lessons
  share the same value, mark them `promotion_status: candidate` and flag with
  `[→ PROMOTE]`. Promotion targets:
  - Recurring `pattern_type` → candidate for CLAUDE.md convention or cogarch trigger
  - Recurring `domain` → candidate for domain-specific `.claude/rules/` file
  - Action: add a one-line note to the /cycle summary identifying the promotion
    candidate and the proposed target. Do not promote automatically — surface to
    the user as a recommendation (T3 substance decision).

- **Graduation scan:** Check lessons.md for entries with `promotion_status: approved`.
  For each approved entry, execute the graduation ceremony:
  1. Append the convention to CLAUDE.md under the relevant section (plain imperative
     sentence, no jargon)
  2. Update the lessons.md entry: `promotion_status: graduated`, add
     `graduated_to: "CLAUDE.md §[section]"` and `graduated_date: YYYY-MM-DD`
  3. Log in lab-notebook session entry: "Graduated lesson: [pattern] → CLAUDE.md §[section]"
  If no `approved` entries exist, skip.

Skip if no T10 or T12 firings occurred this session and no `approved` entries exist.

### 9. Update CLAUDE.md

Update when stable conventions change or new skills are created.

- **Skills section**: add any new skills with a one-line description
- **Communication conventions**: update if a communication policy changed (rare)
- **Cognitive accessibility policy**: update if the policy itself changed (rare)
- Check line count — advisory limit ~200 lines.

Skip for volatile-state-only sessions.

### 10. Update docs/MEMORY-snapshot.md

Copies auto-memory into the repository, so a fresh session can start from it.
The script checks that MEMORY.md has real content (30+ lines) *before* touching
anything, archives the current snapshot, then replaces it.

```bash
PROJECT_ROOT="$(git rev-parse --show-toplevel 2>/dev/null || pwd)"
MEMORY_DIR="$HOME/.claude/projects/$(printf '%s' "$PROJECT_ROOT" | sed 's/[^A-Za-z0-9]/-/g')/memory"
SNAPSHOT_DIR="${PROJECT_ROOT}/docs"

if [ ! -f "${MEMORY_DIR}/MEMORY.md" ]; then
  echo "Step 10 SKIPPED: no MEMORY.md at ${MEMORY_DIR}"
elif [ "$(wc -l < "${MEMORY_DIR}/MEMORY.md")" -lt 30 ]; then
  echo "Step 10 STOPPED: MEMORY.md has under 30 lines — snapshot left unchanged"
else
  mkdir -p "${SNAPSHOT_DIR}/snapshots" "${SNAPSHOT_DIR}/memory-snapshots"
  # Archive the current snapshot; replace it only if the archive succeeded
  if [ ! -f "${SNAPSHOT_DIR}/MEMORY-snapshot.md" ] || cp "${SNAPSHOT_DIR}/MEMORY-snapshot.md" \
       "${SNAPSHOT_DIR}/snapshots/MEMORY-snapshot-$(date '+%Y-%m-%dT%H%M%S').md"; then
    cp "${MEMORY_DIR}/MEMORY.md" "${SNAPSHOT_DIR}/MEMORY-snapshot.md"
    for topic_file in "${MEMORY_DIR}"/*.md; do
      topic_name="$(basename "${topic_file}")"
      [ "${topic_name}" = "MEMORY.md" ] && continue  # index handled above
      cp "${topic_file}" "${SNAPSHOT_DIR}/memory-snapshots/${topic_name}"
    done
    echo "Step 10 done: snapshot updated"
  else
    echo "Step 10 STOPPED: archive failed — snapshot left unchanged"
  fi
fi
```

If the script reports SKIPPED or STOPPED, include that line in the Step 13 summary.

The canonical (`docs/MEMORY-snapshot.md`) always reflects end-of-session state.
The archive (`docs/snapshots/`) accumulates one file per /cycle run (timestamp-keyed,
safe to run multiple times in the same day without collision).
BOOTSTRAP.md references the canonical — do not change that reference.

### 10b. Verify docs/cognitive-triggers.md

Cognitive triggers now live in-repo at `docs/cognitive-triggers.md` (canonical
location). No snapshot copy needed — the file itself is committed. Step 8
handles edits; this step verifies the file is substantive after any changes.

```bash
PROJECT_ROOT="$(git rev-parse --show-toplevel 2>/dev/null || pwd)"
LINE_COUNT=$(wc -l < "${PROJECT_ROOT}/docs/cognitive-triggers.md" | tr -d '[:space:]')
echo "docs/cognitive-triggers.md line count: ${LINE_COUNT}"
# Expected >= 100 lines. If below threshold, investigate.
```

Skip if no cogarch changes were made this session.

### 11. Orphan Check

- Check for references in docs to files that no longer exist or were renamed
- Check for skills created mid-session that haven't been verified post-restart
  (flag in lab-notebook.md if so — don't verify here, that requires a restart)
- Check for open questions in lab-notebook.md that have been answered but not struck
- Check BOOTSTRAP.md step sequence against what files actually exist

```bash
PROJECT_ROOT="$(git rev-parse --show-toplevel 2>/dev/null || pwd)"
grep -o '`[^`]*\.md`' "${PROJECT_ROOT}/BOOTSTRAP.md" | tr -d '`' | sort -u
```

### 12. Git Commit and Push (ask first)

**1. Look at what changed and where a push would go.**

```bash
cd "$(git rev-parse --show-toplevel)" || exit 1
git status --short
git branch --show-current
git remote get-url --push origin
```

If the folder has no git repository, or nothing changed, skip this step and note
it in Step 13.

**2. Pick the files.** List only files this session changed, by name. Never use
`git add -A`, `git add .`, or `git commit -a`. Leave out files the session did not
touch and name them to the user.

**3. Read the changes for private content.** Assume anyone can read a pushed file.
Look for names, health or therapy details, contact information, passwords, and keys,
above all in `docs/MEMORY-snapshot.md`, `docs/memory-snapshots/`, `lessons.md`,
`journal.md`, and `lab-notebook.md`. Report anything found.

**4. Ask, then wait for the answer.** Show the file list, the commit message, the
branch, the push address, and anything found in part 3. Offer three choices:

- Commit and push
- Commit only (stays on this computer)
- Neither

Do not run `git add`, `git commit`, or `git push` before the user answers. Approval
covers only the files, branch, and address shown; ask again if any of them change.
If nobody can answer (an unattended run), choose "Neither" and say so in Step 13.

**5. Do what the user chose.** Stage and check:

```bash
git add -- path/to/first-file.md path/to/second-file.md
git diff --cached --stat        # must match the approved list exactly
bash .githooks/pre-commit       # blocks known secret patterns
```

If the staged list holds anything extra, stop and ask. If the check reports
BLOCKED, stop and show the user; do not bypass it. Otherwise commit:

```bash
git commit -m "Session N: [scope summary]"
```

Only after "Commit and push":

```bash
git push -u origin HEAD
```

If the push fails, report the error and stop. Never force-push.

The scope summary should match the one-line description from the lab-notebook
session entry header written in Step 2. Keep it under 72 characters.

### 13. Summary

**Summary-first convention:** When presenting /cycle results, lead with a 3-line
summary:

```
/cycle complete: {N} files updated, {M} skipped, commit {hash or "none"}, pushed {yes|no}
Next: {what's first next session}
MEMORY: {line count} / 200
```

Then provide the detailed breakdown only if the user asks or the session
produced significant changes (>5 files touched).

**Detailed breakdown** (present on request or when >5 files touched):
- **Documentation updated**: which files, what was added or changed
- **Skipped**: which steps, with reason
- **Git commit + push**: hash + one-line message, or reason skipped
- **Skills created mid-session** that need restart to load (list them)
- **Next session**: what's first, what's blocked
- **MEMORY.md line count**: current / 200
- **Private content**: anything Step 12 found, and what happened to it

---

## Propagation Rules

**A resolved design decision touches:**
architecture.md (facts) → journal.md if significant (narrative) →
MEMORY.md Design Decisions table → lab-notebook.md Current State

**A new cogarch trigger touches:**
docs/cognitive-triggers.md (Step 8) →
MEMORY.md quick-ref table → lab-notebook.md session entry

**A new skill touches:**
.claude/skills/ → CLAUDE.md Skills section → lab-notebook.md session entry

**An idea promoted to TODO touches:**
ideas.md (mark [→ TODO]) → TODO.md (add item) → lab-notebook.md session entry

**A stable convention change touches:**
CLAUDE.md → MEMORY.md (remove from MEMORY if it was there) → lab-notebook.md
