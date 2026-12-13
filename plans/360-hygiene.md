# Plan: Add the 360-hygiene skill

| Field | Value |
|---|---|
| Objective | Add a portable skill that finds stale, unused and outdated documents, information and files, removes or updates them after one approval, and consolidates what matters into one project record |
| Status | Reviewed and ready to execute |
| Version | 2 (expert review 2026-12-13) |
| Created | 2026-12-13 |

## 1. Objective & Definition of Done
- Goal: a new public skill `360-hygiene` that works on any project: inventory → evidence-based classification → one approval batch → apply → verify, with retained knowledge and decisions consolidated into one record file.
- Done when: `skills/360-hygiene/SKILL.md` exists, is registered in `README.md` (index + routing) and `llms.txt`, `llms-full.txt` is regenerated, and `node --test scripts/*.test.mjs` plus `node scripts/check-consistency.mjs` exit 0 reporting 8 public skills.
- Success measures: validator passes; a reader can trace every skill rule to objectives O1–O6; the walkthrough scenarios (Task 3.1) each have a stated expected action.
- Expected results: Phase 1 — the skill file reads end to end and passes structure checks. Phase 2 — README, llms.txt and bundle list it; validator green. Phase 3 — scenario expectations recorded; backend-audit routes doc/file cleanup to it.
- Must not happen: the skill deletes untracked work, edits live code beyond repairing broken references, treats age as proof of staleness, applies removals without approval, or creates new clutter (per-run report files) in the target project.

## 2. Context & Constraints
- Background: repo has 7 public skills; closest neighbor is `360-backend-audit` (dead-weight hunt in backend code, read-only). No skill handles docs/plans/notes staleness or knowledge consolidation. Validator (`scripts/check-consistency.mjs`) enforces frontmatter, section order, shared contracts (consent, Delivery, Completion, briefing rules), negative trigger, registration, host-name ban, and a bundle sync. No hard-coded skill count in tests (inspected).
- Constraints: follow `AGENTS.md` exactly; pure Node, no dependencies; no validator changes; name capabilities, not host tools; developer preference is minimal, dense prose (`faculty/developer.md`).
- Validator traps (proven by reading the checker): if the Output Format or description contains the singular word `plan`, the full Shared Plan Contract becomes mandatory; if the word `handover` appears anywhere, the six-field handover string becomes mandatory. The skill emits neither, so avoid both words (use "plans" plural only, or "record").
- Stakeholders: repo owner (decides), future agents (execute the skill), target-project users (affected by deletions).
- Open questions and decision points: none blocking. All decisions below confirmed by the user 2026-12-13.

### Confirmed decisions
| # | Decision |
|---|---|
| U1 | Name `360-hygiene` |
| U2 | Mode: audit → one approval round → apply only approved items |
| U3 | Record path: reuse an existing decision/knowledge/ADR record if present, else `docs/project-record.md` |
| D1 | Git-tracked removals are recovered from history; record notes the restore commit. Untracked/ignored files are listed only, never deleted. Without version control, deletion needs explicit confirmation that a backup exists |
| D2 | Code: remove whole files/symbols only when proven unused (registration, config, entrypoints, external consumers checked). Edit live code only to repair references the cleanup breaks. Uncertain use → keep and report |
| D3 | Consolidation keeps decisions (what, why, date, source), still-true facts, open items; drops progress narration, completed task lists, duplicates. Living docs (README, contributor guides) are updated in place, not merged |
| D4 | Age alone never proves staleness. Evidence required: no inbound references, contradicts current code/config, explicitly superseded, or completed work |
| D5 | Stop if files to be touched have uncommitted changes; work on the current branch; never create branches |
| D6 | Ship public at `1.0.0`; llms.txt category "Execution, Code Auditing & Optimization" |
| D7 | Should: add `360-hygiene` to backend-audit's `Not for` line; bump it to `2.4.1` |
| D8 | Should: record scenario expectations in `docs/validation/behavioral-scenarios.md`; could: run a live trial |

## 3. Strategy
- Chosen path: one self-contained `SKILL.md` (no references directory), modeled on `360-backend-audit`'s evidence rules plus an apply step. The project record is both the durable deliverable and the recovery log, so a run adds at most one file to the target project.
- Why it wins: smallest footprint that meets all objectives; reuses the family's existing contracts verbatim; no new tooling.
- Alternatives rejected: separate audit report file per run (creates the clutter the skill removes); audit-only (user wants cleanup applied); a references folder with record templates (template fits inline); extending `360-backend-audit` (that skill is read-only and backend-code scoped; mixing modes breaks its contract).

## 4. Scope
- New: `skills/360-hygiene/SKILL.md`; `plans/360-hygiene.md` (this file).
- Updates to existing: `README.md` (index row, routing row, mermaid node, skill bullet, repository tree), `llms.txt` (bullet), `llms-full.txt` (regenerated), `skills/360-backend-audit/SKILL.md` (negative trigger + version, should), README backend-audit index/routing rows to match (should), `docs/validation/behavioral-scenarios.md` (should).
- Explicitly out of scope: validator or test changes; dependency upgrades, refactors, formatting, performance work in target projects; `.claude-plugin/marketplace.json` (local only).
- Change policy: any change to skill output shape or the record template after review returns this plan to `Ready for review`.
- Cut line: Tasks 1.1–2.2 are `must`; 3.1–3.3 are below the cut line.
- Footprint: 1 file created (the skill; serves O1–O6) · 4–6 edited · 0 dependencies · 0 abstractions.

## 5. Assumptions
| # | Assumption | Validated by |
|---|---|---|
| A1 | The validator accepts a skill with no Shared Plan Contract and no handover as long as `plan`/`handover` are avoided as noted | Run `node scripts/check-consistency.mjs` after Task 1.1 |
| A2 | Description wording "Use when…" plus 2–3 sentences passes the sentence counter | Same run |
| A3 | Inbound-reference search plus VCS history is enough evidence to classify most items across languages; dynamic or external use stays `uncertain` | Scenario H4/H5 walkthrough (Task 3.1) |

## 6. Phases & Tasks

### Phase 1: Write the skill
Checkpoint: `skills/360-hygiene/SKILL.md` exists and `node scripts/check-consistency.mjs` reports only registration errors for it.

**Task 1.1 — Author `360-hygiene` SKILL.md**
- What: Write the skill per the content spec below.
- How: Copy shared blocks verbatim from `scripts/lib/contracts.mjs` (CONSENT, DELIVERY, READER_BRIEFING_RULE, COMPLETION, COMPLETION_GATE, READER_BRIEFING_GATE, READER_BRIEFING_RULES). Write remaining prose to the spec. Keep under ~200 lines.
- Where: `skills/360-hygiene/SKILL.md`
- Depends on: None
- Skills: None
- Parallel: no
- Effort: M
- Priority: must
- Done when: Validator shows no structural errors for this file (only missing README/llms registration), and every spec bullet below maps to a line in the skill.

Content spec:
- Frontmatter: `name: 360-hygiene`, `version: 1.0.0`, description (draft, keep the meaning): "Find stale, unused and outdated documents, notes, files and dead code in any project, remove or update them after one approval, and consolidate the decisions and facts worth keeping into one project record. Use when docs and old plans pile up, information contradicts the current code, or a project needs cleaning before handoff or release." (Checked against the validator regexes: 2 sentences, no singular `plan`, no `handover`. Avoid abbreviations with periods such as "e.g.", which break the sentence counter.)
- Purpose: one or two sentences.
- When to Use: docs/plans/notes accumulated; docs contradict code; orphan files/assets/scripts; before handoff or release; decisions scattered across files. Last line: `- Not for auditing backend correctness or performance (\`360-backend-audit\`), toolchain and speed tuning (\`360-optimize\`), or planning new work (\`360-blueprint\`)`.
- Core Principle: Remove only what evidence proves dead, keep everything worth remembering in one record, and make every removal recoverable.
- Workflow:
  1. Entry consent block (verbatim), then Delivery block (verbatim). Default deliverable path: the existing record, else `docs/project-record.md`.
  2. Preflight: establish the boundary; detect version control and uncommitted changes in in-scope paths (stop on conflict, D5); find an existing record (decision log, ADR folder, knowledge file) to reuse (U3); list protected items never proposed for removal: license, changelog, security policy, the record itself, generated or vendored trees, files referenced by build/CI/packaging, ignored files. Default boundary: version-controlled files minus generated and vendored trees; disclose any part sampled rather than fully inspected. If `docs/` is a published site source (site generator config present), ask for the record path in the approval round instead of writing into it.
  3. Inventory: docs, plans, notes, comments-as-docs (TODO/FIXME referencing finished work), assets, scripts, configs, and code files. For each, gather evidence of use: inbound references from live docs, code, build, CI, packaging and config; registration, entrypoints, reflection or dynamic loading; last change in history; contradictions with current code, config or behavior. State the search boundary.
  4. Classify each item: `keep`, `update` (live doc with outdated facts; cite the current source), `consolidate` (superseded or completed material holding decisions/facts worth keeping), `remove` (proven unused or fully superseded, nothing worth keeping), `uncertain` (incomplete evidence; keep and report). Age alone never moves an item out of `keep` (D4). Code is `remove` only for whole files or symbols with no references after checking indirect use (D2); otherwise `uncertain`. Items that may have consumers outside the repository (published docs, public URLs or paths, exported APIs) are `uncertain` unless the user confirms them.
  5. Extract into the record: decisions (a choice among alternatives, with its reason, that still constrains current work; record date, decision, why, source, status active or superseded), still-true facts, open items. Never copy secrets, credentials or personal data into the record; list files containing them under "Need from you", and state that removal does not purge version history. Verify each against the current project; drop progress narration, completed task lists and duplicates (D3). On conflicting sources, keep the one current evidence supports and note the superseded one. On reruns, merge into the existing record without duplicating entries.
  6. Approval batch: one round listing every `update`, `consolidate` and `remove` item with its evidence, grouped by class; the user can approve all, approve or exclude by group, exclude single items, or stop. Show counts per group and keep each item to one line so a large batch stays readable. Nothing changes before approval. In a non-interactive run, write the record with a "Proposed removals" section and apply no removal or update.
  7. Apply in order: write or update the record first, then updates in place, then removals; repair links, imports and indexes the removals break (the only allowed live-code edit). Untracked or ignored files are never deleted (D1); without version control, remove only items whose backup the user confirmed. Log each removal in the record with reason and restore point (commit or backup) only after it is applied. On resume after an interruption, reconcile the cleanup log with the files on disk before continuing.
  8. Verify: no broken local links or imports to removed paths; the project's own build, test or link checks pass where they exist and are authorized; every consolidated source's kept content appears in the record. On failure, restore the affected items and report.
  9. Reader's Briefing rule (verbatim), then Completion block (verbatim) with local routing: recommend `360-backend-audit` when `uncertain` code items remain that need correctness analysis, `360-blueprint` when open items in the record need planning, otherwise stop.
- Output Format: `### Project record` template — sections: How to use this record (one line); Current state (key facts with source); Decisions (table: Date · Decision · Why · Source · Status); Open items; Cleanup log (table: Date · Item · Action · Reason/evidence · Restore from); Uncertain items kept. Then `### Reader's Briefing` template, second line `Full record: <path>`, sections: Removed · Updated · Consolidated into the record · Kept but uncertain · Need from you. Then the shared briefing rules verbatim, plus local rule: removals and updates name what changed and why in one line each.
- Quality Gate (observable): no secret, credential or personal data was copied into the record; the cleanup log matches the files on disk; every removal has evidence of non-use and a restore point; no untracked or ignored file was deleted; no live code changed except reference repairs; no item was classified stale by age alone; protected items untouched; every decision/fact from consolidated sources is in the record or explicitly dropped as duplicate/narration; record has no duplicate entries after rerun; references to removed paths resolved; project checks ran or unavailability is stated; nothing applied without approval; deliverable path stated or labeled in-session; the two shared gate items verbatim.

### Phase 2: Register and validate
Checkpoint: `node --test scripts/*.test.mjs && node scripts/check-consistency.mjs` passes and reports 8 public skills.

**Task 2.1 — Register in README and llms.txt**
- What: Add the index row (description copied verbatim from frontmatter, version 1.0.0), routing row ("Docs, plans, files or dead code have gone stale and need cleaning" · `360-hygiene` · Not-for text copied verbatim), a mermaid node (`Hygiene` with a dotted edge from `Execute`/`Audit` and an `Efficiency -.-> Hygiene` edge), a one-line skill bullet in "How the Skills Work Together", a tree entry under `skills/`, and the llms.txt bullet under "Execution, Code Auditing & Optimization". Mention "hygiene" in llms.txt's opening summary list.
- How: Targeted edits; copy strings from the SKILL.md frontmatter and When to Use, not retyped.
- Where: `README.md`, `llms.txt`
- Depends on: 1.1
- Skills: None
- Parallel: no
- Effort: S
- Priority: must
- Done when: Validator reports no README/llms drift for `360-hygiene`.

**Task 2.2 — Rebuild bundle and run all checks**
- What: Regenerate `llms-full.txt` and run tests and validator.
- How: `node scripts/build-llms-full.mjs && node --test scripts/*.test.mjs && node scripts/check-consistency.mjs`
- Where: repo root
- Depends on: 2.1. Rerun after any later task that edits a skill, README or llms.txt (3.1, 3.2)
- Skills: None
- Parallel: no
- Effort: S
- Priority: must
- Done when: All three commands exit 0; validator prints 8 public skills.

### Phase 3: Neighbors and evidence (below the cut line)
Checkpoint: backend-audit's routing names hygiene; scenario table shows expected actions for H1–H8.

**Task 3.1 — Record scenario expectations**
- What: Add a "Hygiene scenarios" table with expected actions, marked as expectations not observed results: H1 old completed plan with two decisions → consolidate, decisions in record, file removed with restore commit; H2 README states an outdated command → update in place; H3 untracked scratch file → listed only; H4 module with no static imports but loaded by name in config → uncertain/keep; H5 doc linked from an external site (unknowable) → uncertain/keep; H6 uncommitted edits in a target doc → stop; H7 non-interactive run → record with proposed removals, nothing removed; H8 rerun on cleaned project → no duplicate record entries, no new removals.
- How: Append a section in the existing file's table style.
- Where: `docs/validation/behavioral-scenarios.md`
- Depends on: 1.1
- Skills: None
- Parallel: yes
- Effort: S
- Priority: should
- Done when: Section exists, each row names input and expected action, and is labeled unobserved.

**Task 3.2 — Route backend-audit's negative trigger to hygiene**
- What: Extend backend-audit's `Not for` line with "documentation and file cleanup (`360-hygiene`)"; bump version to `2.4.1`; mirror into README index version and routing row.
- How: Targeted edits; copy the new line verbatim into README.
- Where: `skills/360-backend-audit/SKILL.md`, `README.md`
- Depends on: 1.1
- Skills: None
- Parallel: yes
- Effort: S
- Priority: should
- Done when: Validator reports no drift for `360-backend-audit`.

**Task 3.3 — Live trial**
- What: Run the skill in a throwaway fixture project covering H1–H8 and record observed results beside expectations.
- How: Fresh agent context, synthetic user replies, real file operations in a temp directory.
- Where: temp workspace; results in `docs/validation/behavioral-scenarios.md`
- Depends on: 2.2, 3.1
- Skills: 360-hygiene
- Parallel: no
- Effort: M
- Priority: could
- Done when: Each scenario shows observed action and pass/fail; failures produce a skill fix or move the skill to `.experimental/` (D6).

## 7. Risks & Countermeasures
| Risk | Impact | Countermeasure |
|---|---|---|
| Skill deletes a file used dynamically or externally | Broken project | D2/D4 evidence rules; `uncertain` keeps it; restore point logged; H4/H5 scenarios |
| Record becomes a new dumping ground | Clutter returns | D3 drop rules; dedupe on rerun; H8 |
| Validator trap on words `plan`/`handover` | Check fails | Spec avoids them; A1 check right after 1.1 |
| Overlap with backend-audit confuses routing | Wrong skill loads | Distinct description (docs/files/knowledge vs backend correctness); negative triggers both ways (3.2) |
| Non-interactive run applies removals | Unapproved deletion | Step 6 rule; H7 |
| Description too broad, triggers on code refactors | Misrouting | "No code changes except reference repairs" stated in Purpose; refactors routed out |
| Stale file holds secrets and gets consolidated | Secret copied into a durable doc | Step 5 never-copy rule; flagged under Need from you; gate item |
| Interrupted apply leaves log claiming undone removals | Record lies about state | Log after apply; reconcile on resume; gate item |
| Record placed inside a published docs site | Record published or site build breaks | Preflight detects site config and asks for the path |
| Huge approval batch | User approves blindly or gives up | Group counts, group-level approve/exclude, one line per item |

## 8. Verification & Replanning
- Per task: Done when lines above.
- Overall: Task 2.2 commands exit 0; manual read that each spec bullet appears in the skill; structural checks do not prove behavior — behavior is only evidenced by Task 3.3.
- Replan when: validator requires the plan contract or handover despite avoidance; the user changes apply mode or record path; trial shows a removal on insufficient evidence.

## 9. Traceability
| Objective | Covered by tasks |
|---|---|
| O1 Find stale/unused/outdated docs, info, files, code | 1.1 (steps 3–4) |
| O2 Clean them up, no code changes beyond necessity | 1.1 (steps 6–8, D2) |
| O3 Consolidate plans/docs into one record with decisions | 1.1 (step 5, record template) |
| O4 Portable to any project, reliable output | 1.1 (preflight, evidence rules, gate), 3.1, 3.3 |
| O5 Consistent with repo conventions | 1.1, 2.1, 2.2, 3.2 |
| O6 No over-engineering | Footprint: 1 file, 0 deps, 0 abstractions; Strategy |

## 10. Handover Summary
- Context: 360-skills repo, 7 public skills; adding an 8th for project hygiene. Validator rules and traps documented in §2.
- Decisions: U1–U3, D1–D8 in §2, all confirmed by the user 2026-12-13.
- State: done — plan; pending — 1.1, 2.1, 2.2, 3.1, 3.2, 3.3; blocked — none.
- Remaining tasks: author skill (`skills/360-hygiene/SKILL.md`), register (`README.md`, `llms.txt`), rebuild and validate (repo root), optional scenarios, backend-audit routing, live trial.
- Verification: `node scripts/build-llms-full.mjs && node --test scripts/*.test.mjs && node scripts/check-consistency.mjs`.
- Risks and how to detect them early: validator errors naming plan contract or handover after 1.1; README drift errors after 2.1; trial removing an `uncertain` item in 3.3.

## 11. Review appendix
- Lenses applied and why: Engineering (validator compatibility, ordering, interruption); QA (scenario coverage H1–H8); Security and privacy (stale files with secrets); Operations (recovery, rollback via VCS); Domain (portability across project types: published docs, monorepos, no VCS). Architecture: none beyond the footprint check; one file, no abstractions. Product/UX: approval batch readability.
- Findings:
  - F1 Secrets in stale files could be copied into the record. Severe, possible. Fixed: never-copy rule, flagged item, gate check.
  - F2 Interrupted apply could leave a log that claims removals that never happened. Moderate, likely under interruption. Fixed: log after apply; reconcile on resume.
  - F3 Default `docs/project-record.md` inside a published docs site could publish the record or break a strict site build. Moderate, possible. Fixed: preflight detects site config and asks for the path.
  - F4 Public docs and exported APIs can be used from outside the repo, which search cannot see. Severe, possible. Fixed: they are `uncertain` unless the user confirms.
  - F5 "Decision" was ambiguous (any statement vs. a binding choice). Fixed: defined as a choice among alternatives, with its reason, that still constrains current work.
  - F6 An unbounded inventory is infeasible on large repos. Fixed: default boundary is version-controlled files minus generated and vendored trees; sampled parts are disclosed.
  - F7 A large approval batch invites blind approval. Fixed: counts per group, approve or exclude by group, one line per item.
  - F8 Validator traps confirmed by running the regexes on the draft description: 2 sentences, no singular `plan`, no `handover`. Proven. Added a warning about "e.g." breaking the sentence counter.
  - F9 Check ordering: 2.2 could run before 3.1/3.2 and miss later drift. Fixed: rerun rule.
- Decisions: U1–U3 and D1–D8 preserved unchanged; no new user decisions were needed.
- Remaining risks: behavior is unproven until the live trial (3.3, could); dynamic-use detection stays heuristic and falls back to `uncertain`.
- Cuts made and footprint change versus the draft: 0 tasks cut, 0 added; task IDs preserved. Lean audit: every task maps to an objective; 3.1 and 3.3 stay below the cut line. Footprint unchanged: 1 created, 4–6 edited, 0 dependencies, 0 abstractions.
- Applicable checks and evidence: validator source read (`scripts/check-consistency.mjs`, `scripts/lib/contracts.mjs`); description regex test run; `plans/` confirmed not ignored by git.
- Non-applicable checks and reasons: deployment, monitoring and performance do not apply (documentation-only change to a skills catalog); accessibility does not apply (no UI).
- Blockers and resolution needed: none.
