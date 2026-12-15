# AI-assisted requirements review

A worked example of using a language model as a business-analysis drafting and critique tool, not as an authoritative visa adviser. Conducted in this ChatGPT session using fictional requirements and the existing prototype. No real applicant data or production API calls were used. Founder/stakeholder approval is pending.

## Input and method

Draft requirement: "The platform should check documents and tell the user if they are ready to apply."

Review instruction: identify ambiguity, unsupported guarantees, privacy risks and missing acceptance criteria; preserve the France preparation-only scope; propose testable replacements; distinguish facts from assumptions. Do not invent official requirements.

## AI review and analyst decision log

| Issue identified by AI review | Proposed resolution | Evidence / disposition |
|---|---|---|
| "Check documents" implies authenticity or content verification | Check only entered date consistency | Existing prototype and rule tests support this narrower behaviour |
| "Ready to apply" could imply eligibility or approval | Display self-reported preparation progress and warnings | Existing UI and stage rules; comprehension research pending |
| Missing failure handling | Flag partial or inconsistent date ranges | Existing rule tests cover gaps and incomplete ranges |
| Sensitive documents unnecessary for this scope | No passport or financial document uploads; use synthetic data in testing | Prototype scope; privacy review needed for future features |
| No authoritative source | Link to official guidance; user confirms checking it | Existing UI; route-specific requirements remain external |
| No measurable acceptance criteria | Link each replacement to a test or discovery task | BR01–BR06 / VR-01–08 |

## Revised requirements and examples

R1: the workspace shall show a review warning when an entered insurance range does not span the intended travel dates. Given a fictional trip 10–14 February 2027 and insurance 11–14 February, when dates are entered, then a review warning is visible. Engine and inline browser DOM test passed.

R2: the workspace shall present checklist progress as self-reported, not official approval. Given one of nine tasks marked Reviewed, when the status is updated, then the UI shows 1 of 9 reviewed. Inline browser DOM test passed.

R3: the workspace shall link to official guidance and avoid eligibility determinations. Given a user reviews a plan, then official guidance is available and the preparation-only boundary is visible. UI inspection supports this; comprehension testing pending.

## Quality gate

AI suggestions are drafts. Cross-check them against prototype behaviour, source material, privacy scope and stakeholder feedback. Reject any recommendation that implies guaranteed outcomes, unsupported rules or collection of unnecessary identity data. Keep a versioned change log and obtain owner sign-off before release. This demonstration shows actual AI-assisted requirements refinement, not a claim that the VisaRadar product itself uses a live LLM.
