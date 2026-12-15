# VisaRadar — Business analysis and product delivery

Public portfolio edition | December 2026 | AI-assisted prototype and documentation; discovery hypotheses pending validation.

## 1. Business objective and scope

Create a guided preparation experience that helps a UK-based traveller understand the next step, manage self-reported tasks and identify obvious date inconsistencies before proceeding through official channels. Initial scope: France short-stay tourist preparation. Excluded: eligibility decisions, application submission, booking, payment, identity document uploads and verified case status.

| Stakeholder | Need | Proposed discovery method |
|---|---|---|
| Traveller | Clarity, continuity and progress visibility | Moderated interviews and usability sessions |
| Product owner | Evidence of demand and viable delivery | Funnel review and willingness-to-pay research |
| Operations | Manageable exceptions and clear handoff | Workflow walkthrough |
| Engineering | Testable requirements and feasible delivery | Backlog refinement and test review |
| Privacy/legal reviewer | Appropriate service scope and minimal data | Pre-launch review |

These activities are proposed; external interviews and workshops have not yet taken place.

## 2. AS-IS and TO-BE process maps

Hypothesis maps, not observations of a commissioned client process.

```mermaid
flowchart TD
 A[Choose destination] --> B[Search official guidance]
 B --> C[Collect documents and record tasks manually]
 C --> D[Compare dates and preparation requirements]
 D --> E{Gaps identified?}
 E -- Yes --> C
 E -- No --> F[Proceed through official channels]
```

```mermaid
flowchart TD
 A[Open guided preparation workspace] --> B[Review official guidance and record trip]
 B --> C[Track preparation tasks]
 C --> D[Review consistency warnings]
 D --> E{Further review needed?}
 E -- Yes --> C
 E -- No --> F[Export preparation summary]
 F --> G[Proceed through official channels]
```

## 3. Customer journey

| Stage | Hypothesised pain point | Design response | Validation question |
|---|---|---|---|
| Discover | Fragmented information | Official source handoff | Can users locate authoritative guidance? |
| Plan | Inconsistent records | Guided trip entry | Can users create a plan independently? |
| Prepare | Lost task progress | Saved checklist | Can users resume accurately? |
| Review | Unnoticed date inconsistencies | Clear warnings | Can users resolve a planted issue? |
| Submit | Confusion about official status | Explicit preparation-only boundaries | Do users understand what has not been submitted? |

## 4. Prioritisation and requirements traceability

Selected public requirements. Implementation internals and detailed commercial backlog remain private.

| ID | MoSCoW | User story | Acceptance criteria | Business value / evidence |
|---|---|---|---|---|
| BR01 | Must | As a traveller, I want to record a trip | Invalid date combinations display a clear warning | Reduce avoidable planning errors; rule tests passed |
| BR02 | Must | I want to find authoritative guidance | Official links are available and no eligibility verdict is presented | Trust; UI verification pending |
| BR03 | Must | I want to resume preparation | Self-reported progress persists on reload in the same browser | Continuity; browser test pending |
| BR04 | Must | I want to review consistency | Inconsistent entered dates prompt a review; no document verification claim | Error visibility; rule tests passed |
| BR05 | Must | I want to retain or remove my plan | Export and clear controls are available | User control; browser test pending |
| BR06 | Must | I want to understand my progress | Preparation status is distinguished from official booking or approval | Trust; rule tests passed, UI verification pending |
| BR07 | Should | I want to understand available services | Proposed options are clearly distinguished from live services | Demand exploration; landing-page prototype |
| BR08 | Could | I want assisted metadata review | Extraction and manual confirmation would require validation and security review | Future delivery; not implemented |
| BR09 | Won't now | I want official submission assistance | Current prototype does not book or submit applications | Scope and risk control |

## 5. SWOT and risks

| Strengths | Weaknesses |
|---|---|
| Focused workflow, transparent official handoff | Unvalidated demand, limited destination coverage |
| Opportunities | Threats |
| Additional preparation journeys and administrative tools | Changing official rules, free alternatives and established competitors |

Key risks include misinterpretation of preparation status, changing requirements, privacy and regulatory scope. Proposed mitigations are clear disclaimers, official-source handoff, minimal data collection, usability testing and appropriate legal review before commercial launch.

## 6. Proposed KPIs and validation

The next step is to validate usability with fictional-trip tasks and interview potential users. Measures include independent task completion, time to prepare a plan, resolution of planted errors, understanding of official versus unofficial status and willingness to pay. Compare against a manual baseline before claiming efficiency gains. All success measures are prospective; there are no observed customer or commercial outcomes yet.

## 7. Delivery and lessons

The initial delivery covered destination discovery, followed by a France preparation workspace, deterministic validation and automated engine tests. A future iteration would address browser smoke testing, customer validation and backlog refinement before additional capabilities are considered. The project illustrates the importance of linking each proposed feature to a user need, acceptance criteria and measurable value instead of treating technology as the objective.

The artefacts were produced in Markdown and Mermaid, not in Jira or Miro. This is an AI-assisted independent portfolio case study, not a client engagement. Commercial source code is excluded; product demonstration available upon request.
