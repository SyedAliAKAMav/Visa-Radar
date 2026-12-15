# Delivery backlog and acceptance plan

Public, Jira-ready example — not an export from a live Jira project. Estimates and sprint allocations are proposals, not historical team velocity. Status is based on inspection of the prototype and tests on 15 December 2026.

| Epic | Story | MoSCoW | Points | Status | Acceptance / evidence |
|---|---|---|---:|---|---|
| E1 Discovery | VR-01 Record trip dates (BR01) | Must | 3 | Prototype implemented | Valid dates entered; invalid ordering flagged; engine tested |
| E1 Discovery | VR-02 Link official guidance (BR02) | Must | 2 | Prototype implemented | UK guidance and official wizard links visible; no eligibility verdict |
| E2 Preparation | VR-03 Update checklist (BR03) | Must | 3 | DOM checked | Given one item reviewed, progress shows 1 of 9 |
| E2 Preparation | VR-04 Resume workspace (BR03) | Must | 3 | Verification pending | Given a saved trip, reload restores dates and statuses |
| E3 Review | VR-05 Flag date coverage gap (BR04) | Must | 3 | Engine and DOM checked | Given insurance starts after departure, review warning appears |
| E3 Review | VR-06 Distinguish preparation from approval (BR06) | Must | 2 | Engine checked | Reviewed items never imply visa approval or official submission |
| E4 Control | VR-07 Export summary (BR05) | Must | 2 | Engine checked; browser pending | Export includes disclaimer and preparation status |
| E4 Control | VR-08 Restore/delete local data (BR05) | Must | 3 | Verification pending | Valid import restores state; deletion clears stored data after confirmation |
| E5 Validation | VR-09 Run observed usability sessions | Must | 5 | Proposed | Participants complete fictional tasks without facilitator intervention; capture failures |
| E5 Validation | VR-10 Test commercial demand | Should | 3 | Proposed | Interview participants about alternatives and willingness to pay without leading questions |
| E6 Future | VR-11 AI metadata review (BR08) | Could | 8 | Discovery only | Explicit user confirmation, privacy review and source verification required |
| E6 Future | VR-12 Official application submission (BR09) | Won't now | — | Out of scope | No automated portal submission or queue circumvention |

## Proposed sprint plan
Sprint A: close VR-04, VR-07, VR-08 verification gaps; review keyboard navigation and error handling. Sprint B: VR-09 and VR-10; refine requirements from evidence and decide whether to advance commercial discovery. Sprint C: only if evidence supports it, investigate VR-11 feasibility.

Definition of ready: clear user need, scope, acceptance criteria, dependencies and risk identified. Definition of done: agreed acceptance checks passed, traceability updated, no unresolved critical defects and product owner review recorded. Prototype implementation is not equivalent to done.

## Prioritisation decision
Rank proposed work 1–5 for user value, risk reduction and effort (higher effort is worse). Score = value + risk reduction − effort. This is a workshop starting point, not customer-validated scoring.

| Work item | Value | Risk reduction | Effort | Score |
|---|---:|---:|---:|---:|
| Persistence / export verification | 5 | 5 | 2 | 8 |
| Usability and comprehension research | 5 | 5 | 3 | 7 |
| Improve error copy | 4 | 4 | 2 | 6 |
| AI extraction feasibility | 3 | 2 | 5 | 0 |

Decision: verify the existing journey before expanding AI functionality. Revisit scoring after research.
