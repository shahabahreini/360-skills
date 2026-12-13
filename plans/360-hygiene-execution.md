# Execution: Add the 360-hygiene skill

Plan: `plans/360-hygiene.md` (Reviewed and ready to execute). Mode: lean, current model, no delegation. Token efficiency: approved this session.

## 1. Coverage ledger
| ID | Task | Priority | Acceptance check | Status | Evidence |
|---|---|---|---|---|---|
| 1.1 | Author SKILL.md | must | Validator shows only registration errors | done (verified) | Validator before registration: 4 errors, all README/llms/bundle registration |
| 2.1 | Register in README and llms.txt | must | No drift for 360-hygiene | done (verified) | Validator: 0 problems |
| 2.2 | Rebuild bundle, run checks | must | All three commands exit 0; 8 public skills | done (verified) | build ok; tests 103/103 pass; "8 public skills, 0 experimental … consistent" |
| 3.1 | Scenario expectations | should | Section with H-rows, labeled unobserved | done (verified) | `docs/validation/behavioral-scenarios.md` H1–H10 |
| 3.2 | Route backend-audit to hygiene | should | No drift for 360-backend-audit | done (verified) | Not-for line extended; 2.4.0 → 2.4.1 in skill and README; validator 0 problems |
| 3.3 | Live trial | could | Observed results per scenario | pending | Not run; below cut line |

## 2. Delegation
None.

## 3. Deviations
- 3.1 added H9 (secrets) and H10 (interrupted apply) to cover review findings F1 and F2. Within change policy; no approval needed.

## 4. QC results
- `node scripts/build-llms-full.mjs`: ok. `node --test scripts/*.test.mjs`: 103 pass, 0 fail. `node scripts/check-consistency.mjs`: 8 public skills, consistent (rerun after 3.1 and 3.2).
- Regression sweep: diff limited to README, llms.txt, llms-full.txt, backend-audit SKILL.md, behavioral-scenarios.md, new skill and plans/. Mermaid diagram not rendered visually.
- Not verified: agent behavior when running the skill (structural checks only).

## 5. Unfinished items
- 3.3 live trial: pending (could, below cut line).

## 6. Handover summary
- Context: 360-skills repo; 360-hygiene 1.0.0 added and registered as the 8th public skill.
- Decisions: U1–U3, D1–D8 from the plan; review fixes F1–F9 applied in the skill text.
- State: done — 1.1, 2.1, 2.2, 3.1, 3.2; pending — 3.3; blocked — none. Changes are uncommitted.
- Remaining tasks: 3.3 — run the skill in a temp fixture covering H1–H10 and record observed results in `docs/validation/behavioral-scenarios.md`; on failure fix the skill or move it to `skills/.experimental/`.
- Verification: `node scripts/build-llms-full.mjs && node --test scripts/*.test.mjs && node scripts/check-consistency.mjs`.
- Risks and how to detect them early: misclassifying dynamically used files (watch H4/H5 in trial); record duplication on rerun (H8); description over-triggering on refactor requests.
