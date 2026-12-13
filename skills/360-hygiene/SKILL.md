---
name: 360-hygiene
description: Find stale, unused and outdated documents, notes, files and dead code in any project, remove them or bring the README and key docs up to date after one approval, and consolidate the decisions and facts worth keeping into one project record. Use when docs and old plans pile up, the README or other information contradicts or omits what the current code does, or a project needs cleaning before handoff or release.
version: 1.1.0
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

- Detect version control. If any in-scope file has uncommitted changes, stop and name the files: cleanup must not mix with unsaved work. Work on the current branch; create no branches. Note the starting commit: it is the restore point for this run. Leave changes uncommitted for the user's review unless the user asked for a commit
- Set the boundary: version-controlled files minus generated and vendored trees, unless the user names another scope. Enumerate candidates from the version-control file list, not by browsing; this list is the coverage total. Disclose any part sampled rather than fully read
- Find an existing record to reuse. If `docs/` is the source of a published site (a site generator configuration is present), ask for the record path in the approval round instead of writing into it
- Mark protected items, never proposed for removal: license, changelog, security policy, the record itself, generated or vendored trees, ignored files, files referenced by build, CI or packaging, and expert and preference dossiers kept by an expert-panel skill: a `faculty/` folder at the project root or beside plans, holding `developer.md`, `roster.md`, `teams.md` or role files with an `## Expertise` section. Leave dossiers unedited and out of the record; their owning skill maintains them, and a dossier mentioning a plan does not keep that plan alive

### 2. Inventory With Evidence

Cover docs, plans, notes, reports, assets, scripts, configuration, code files, and comments that act as docs (TODO or FIXME notes about finished work). Keep one inventory row per candidate (item, kind, evidence, class), in session or in a temporary file outside the project, and continue until every row has a class; stopping early is the most common way this work fails. For each item, gather:

- Inbound references from live docs, code, build, CI, packaging and configuration
- Indirect use: registration, entrypoints, dynamic loading by name or path, reflection
- Last change in history, as context only
- Contradictions with the current code, configuration or behavior, citing the current source
- For each package, crate, module or app directory, its own inventory row: whether a workspace, build manifest or entrypoint includes it. List every directory holding a build manifest; one that nothing builds or imports is a candidate, usually `uncertain` when a plan or decision mentions it
- For the README and primary docs (getting started, contributor, release and architecture docs): check every command, version, path, link, feature and structure claim against manifests, scripts, CI and the current tree. Note critical gaps: what a reader needs to install, build, run, test, release or use a major feature, or a licensing, security or privacy fact, that the project shows but these docs omit
- Exact and near duplicates. Identical copies at paths that different tools read by convention (agent instruction files, per-host configuration) are intentional; keep them

State the search methods and boundary. An inconclusive search means uncertain use, not proven dead.

### 3. Classify

Give every item exactly one class:

- `keep`: current and used
- `update`: a living doc (README, guides, contributor docs) with outdated facts or a critical gap; fix it in place, citing the current source. Fill a gap only with facts verified in the project, matching the doc's existing style; never invent behavior or add sections no reader needs. If the README has no pointer to the record, add one line
- `consolidate`: superseded or completed material that still holds decisions, facts or open items worth keeping
- `remove`: proven unused or fully superseded, with nothing worth keeping
- `uncertain`: evidence incomplete; keep it and report it

Plans, execution ledgers, reports and working notes are `consolidate` by default; `keep` one only while its work is in progress or scheduled (recent activity, an active branch, or the user says so). A roadmap, backlog, contract or specification that still describes intended work is a living doc, not a plan: `keep` or `update` it, never consolidate it. When consolidating, carry its unfinished, blocked or on-hold tasks into the record's open items and decisions, so nothing is lost by removing the file. Every kept plan appears in the record's open items with its path and why it stays. Check a kept living doc section by section: finished checklists, outdated status lines and claims the code contradicts are `update` items.

Age alone never moves an item out of `keep`. Code is `remove` only as a whole file or symbol with no references after checking indirect use. Items that may have consumers outside the repository (published docs, public paths or URLs, exported APIs) stay `uncertain` unless the user confirms them.

### 4. Extract Into the Record

- Decisions: a choice among alternatives, with its reason, that still constrains current work. Record date, decision, why, source and status (`active` or `superseded`)
- Facts that are still true, each checked against the current project; open items still unresolved
- Drop progress narration, completed task lists and duplicates. When sources conflict, keep what current evidence supports and mark the other superseded
- Never copy secrets, credentials or personal data into the record. List files containing them under `Need from you`, noting that removal does not purge version history
- Cite live files by path. Cite a consolidated or removed source as `<path>@<restore commit>`, never by bare path, so it neither looks referenced nor becomes unrecoverable
- A completion or progress statement ("plan X done") is not a decision; omit it or reduce it to the choice it made
- Before removing a source, list its unfinished items, decisions and constraints, and check each one: it is in the record, or the exact place another live doc covers it is named. "Overlaps another doc" counts only when every item was found there
- On a rerun, merge into the existing record without duplicating entries

### 5. Ask Once for Approval

- Present every `update`, `consolidate` and `remove` item in one round: one line each with its evidence, grouped by class with counts, headed by `Classified <n> of <m> candidates`. The user may approve all, approve or exclude by group, exclude single items, or stop
- Change nothing before approval. A host setting that auto-approves tool calls is not approval of this batch; ask anyway. In a non-interactive run, write the record with a `Proposed removals` section and apply no update or removal

### 6. Apply

- Write or merge the record first, then make updates in place, then removals
- Repair links, imports and indexes the removals break; this is the only allowed live-code edit. Do not repair references inside protected dossiers
- Never delete untracked or ignored files; list them instead. Without version control, remove an item only after the user confirms a backup exists
- Log each removal in the record's cleanup log after it is applied, with its reason, the number of items extracted, and a restore point (commit or backup) confirmed to contain the item. After an interruption, reconcile the log with the files on disk before continuing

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
Project hygiene — <n> removed, <n> updated, <n> consolidated · <n>/<m> classified
Full record: <path>

Removed
- <item> — <why, in plain words>

Updated
- <doc> — now says <current fact>, or now covers <gap>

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

- Every candidate from the version-control file list has exactly one class, and the briefing states classified n of m
- No plan, ledger or working note remains unless its work is in progress or scheduled; its open tasks are in the record
- Every package or module directory was checked against build manifests and entrypoints
- Every command, version, path, link and feature claim in the README and primary docs was checked; critical gaps were filled from verified facts only or listed as uncertain
- The record cites live files by path and removed sources only as `path@commit`; no completion statement sits among decisions
- No roadmap, backlog, contract or specification describing intended work was consolidated or removed
- Every unfinished item, decision and constraint of each removed source is in the record or at a named place in a live doc
- Every kept plan is listed in the record with its reason, and changes were left uncommitted unless the user asked for a commit
- Nothing changed before approval, and only approved items changed
- Expert and preference dossiers (`faculty/`) are unchanged, unlisted for removal, and not copied into the record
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
