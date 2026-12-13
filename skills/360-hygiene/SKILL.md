---
name: 360-hygiene
description: Find stale, unused and outdated documents, notes, files and dead code in any project, remove or update them after one approval, and consolidate the decisions and facts worth keeping into one project record. Use when docs and old plans pile up, information contradicts the current code, or a project needs cleaning before handoff or release.
version: 1.0.0
---

# 360 Hygiene

## Purpose

Leave a project with only current, used material and one record of what is worth remembering. Change live code only to repair references the cleanup breaks.

## When to Use

- Docs, plans, notes or reports have accumulated and nobody knows which are current
- Documentation contradicts the current code, configuration or behavior
- Orphaned files, assets, scripts or whole unused modules clutter the tree
- Decisions are scattered across old plans, notes and threads
- Before a handoff, release or onboarding, when the project must read cleanly
- Not for auditing backend correctness or performance (`360-backend-audit`), toolchain and speed tuning (`360-optimize`), or planning new work (`360-blueprint`)

## Core Principle

Remove only what evidence proves dead, keep everything worth remembering in one record, and make every removal recoverable.

## Workflow

### Entry: Optional Token Efficiency

Reuse this session's approval or refusal of `360-token-efficiency`. If unknown and not yet offered, ask once, in the same question round as any other entry question, and keep the overlay off until answered. Explicit user invocation is approval; a plan that lists the skill is not. On approval, load it through the host's skill mechanism, reusing instructions already loaded; if unavailable, say so briefly and continue without installing it. Refusal turns the overlay off, not ordinary efficient work. Revocation takes effect immediately. Consent lasts this session only and never authorizes cross-session memory writes.

### Delivery

Write the deliverable to a recoverable file when the host supports it, at the existing path or the default below. Honor explicit user output requests. Without files, deliver the same complete structure in chat labeled `in-session only; not persisted`, and never claim a file was saved. With a saved file, chat carries the Reader's Briefing and the path. In a non-interactive run where no one can answer, do not wait: record each open question, apply only reversible defaults, mark readiness honestly, and deliver.

Judge completion by observable acceptance checks. A structural or format check does not prove behavior or accuracy; state what was not verified.

The deliverable is the project record: reuse an existing decision log, ADR folder or knowledge file when the project has one; otherwise `docs/project-record.md`. Write no separate report file, because per-run reports become the clutter this skill removes.

### 1. Preflight

- Detect version control. If any in-scope file has uncommitted changes, stop and name the files: cleanup must not mix with unsaved work. Work on the current branch; create no branches
- Set the boundary: version-controlled files minus generated and vendored trees, unless the user names another scope. Disclose any part sampled rather than fully read
- Find an existing record to reuse. If `docs/` is the source of a published site (a site generator configuration is present), ask for the record path in the approval round instead of writing into it
- Mark protected items, never proposed for removal: license, changelog, security policy, the record itself, generated or vendored trees, ignored files, and files referenced by build, CI or packaging

### 2. Inventory With Evidence

Cover docs, plans, notes, reports, assets, scripts, configuration, code files, and comments that act as docs (TODO or FIXME notes about finished work). For each item, gather:

- Inbound references from live docs, code, build, CI, packaging and configuration
- Indirect use: registration, entrypoints, dynamic loading by name or path, reflection
- Last change in history, as context only
- Contradictions with the current code, configuration or behavior, citing the current source

State the search methods and boundary. An inconclusive search means uncertain use, not proven dead.

### 3. Classify

Give every item exactly one class:

- `keep`: current and used
- `update`: a living doc (README, guides, contributor docs) with outdated facts; fix it in place, citing the current source
- `consolidate`: superseded or completed material that still holds decisions, facts or open items worth keeping
- `remove`: proven unused or fully superseded, with nothing worth keeping
- `uncertain`: evidence incomplete; keep it and report it

Age alone never moves an item out of `keep`. Code is `remove` only as a whole file or symbol with no references after checking indirect use. Items that may have consumers outside the repository (published docs, public paths or URLs, exported APIs) stay `uncertain` unless the user confirms them.

### 4. Extract Into the Record

- Decisions: a choice among alternatives, with its reason, that still constrains current work. Record date, decision, why, source and status (`active` or `superseded`)
- Facts that are still true, each checked against the current project; open items still unresolved
- Drop progress narration, completed task lists and duplicates. When sources conflict, keep what current evidence supports and mark the other superseded
- Never copy secrets, credentials or personal data into the record. List files containing them under `Need from you`, noting that removal does not purge version history
- On a rerun, merge into the existing record without duplicating entries

### 5. Ask Once for Approval

- Present every `update`, `consolidate` and `remove` item in one round: one line each with its evidence, grouped by class with counts. The user may approve all, approve or exclude by group, exclude single items, or stop
- Change nothing before approval. In a non-interactive run, write the record with a `Proposed removals` section and apply no update or removal

### 6. Apply

- Write or merge the record first, then make updates in place, then removals
- Repair links, imports and indexes the removals break; this is the only allowed live-code edit
- Never delete untracked or ignored files; list them instead. Without version control, remove an item only after the user confirms a backup exists
- Log each removal in the record's cleanup log after it is applied, with its reason and restore point (commit or backup). After an interruption, reconcile the log with the files on disk before continuing

### 7. Verify

- Search for references to removed paths; none may remain outside the cleanup log
- Run the project's own build, test or link checks where they exist and are authorized; state which were unavailable
- Confirm every kept decision, fact and open item from consolidated sources appears in the record
- On a failed check, restore the affected items, log the restoration, and report it
- Print the Reader's Briefing in chat before any next-action question; when the host sends one message, the briefing comes first

### Completion: Choose the Next Action

- Deliver and verify the current result first, with its location. An unanswered suggestion never reopens finished work, and a blocked job is not complete
- Recommend one next action from the local routing below, based on the result, project stage, open risks and prior instructions. Skip stages that do not apply; recommend stopping when no useful work remains
- Ask with the host's interactive question tool, or with numbered choices in chat when there is none: the recommendation first with its reason, a stop option, and a free-text option for any direction, inside or outside the 360 skills. This prompt is separate from the briefing and is not a list of open task questions
- An explicit next-step instruction answers this prompt, and an explicit stop or request for no suggestions suppresses it. Otherwise wait for the user's choice; in a non-interactive run, state the recommendation and stop. Silence, a preselected recommendation, and elapsed time are not authorization. On a choice, clarify only what is missing, load a selected skill through the host's mechanism without installing it (offer an equivalent if it is unavailable), and carry forward paths, decisions, verification, risks and session consent

Local routing: Recommend `360-backend-audit` when uncertain code items need correctness analysis, `360-blueprint` when open items in the record need new work organized, or reviewing excluded items later; otherwise recommend stopping.

## Output Format

### Project record

```markdown
# Project Record

How to use: current facts and active decisions for this project; the cleanup log says what was removed and how to restore it.

## Current state
- <fact> — source: <path or commit>

## Decisions
| Date | Decision | Why | Source | Status |
|---|---|---|---|---|

## Open items
- <item> — source: <path>

## Cleanup log
| Date | Item | Action | Reason and evidence | Restore from |
|---|---|---|---|---|

## Uncertain items kept
- <item> — <what is unknown> — next check: <check>
```

Keep existing sections and entries when merging into an existing record. `Action` is `removed`, `consolidated` or `updated`. Omit an empty section except `Cleanup log`.

### Reader's Briefing

Print this in chat. Follow the Delivery rules for file or in-session output.

```text
Project hygiene — <n> removed, <n> updated, <n> consolidated
Full record: <path>

Removed
- <item> — <why, in plain words>

Updated
- <doc> — now says <current fact>

Consolidated into the record
- <source> — kept <decisions or facts>

Kept but uncertain
- <item> — <what is unknown>

Need from you
- <decision, backup confirmation, or secret to rotate>
```

Briefing rules:

- Write for a reader who has not seen the full artifact; define or drop any term of art
- One line per bullet, 20 words or fewer; the whole briefing fits one screen (about 25 lines)
- Outcomes and decisions, not mechanics: no task IDs, phases, priorities, status tables, executor notes or skill names
- Keep new things and changes to existing things in separate sections
- Confidence is proven (evidence in hand), likely (strong reason), possible (suspected), or uncertain (hypothesis). Never numbers; never proven without evidence
- The second line names the full artifact's path, or says `in-session only; not persisted`
- Omit empty sections unless this skill marks one as always present
- When items exceed one screen, show the largest groups and point to the cleanup log for the rest

## Quality Gate

The cleanup is complete only when every answer is yes:

- Nothing changed before approval, and only approved items changed
- Every removal cites evidence of non-use or supersession and a restore point in the cleanup log
- No item was classified stale by age alone; protected, untracked and ignored files are untouched
- Live code changed only to repair references broken by the cleanup
- Items with possible outside consumers or inconclusive evidence stayed and are listed as uncertain
- Every kept decision, fact and open item from consolidated sources is in the record; dropped material was narration, finished task lists or duplicates
- No secret, credential or personal data was copied into the record
- The record has no duplicate entries, and its cleanup log matches the files on disk
- No reference to a removed path remains outside the cleanup log
- The project's own checks ran and passed, or their unavailability is stated
- The record is saved at the stated path, or honestly labeled in-session only
- The briefing follows the briefing rules
- The Reader's Briefing was printed in chat before any next-action question
- Completion offered one recommended next action with stop and free-text options, or followed an explicit instruction or the parent skill's prompt; an unanswered suggestion does not block the finished deliverable
