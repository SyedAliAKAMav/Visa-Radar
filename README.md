# VisaRadar | Digital product case study

**Business analysis · Digital transformation · Product discovery · Agile delivery**

VisaRadar is a UK-focused visa preparation product under development as a commercial venture. Its aim is to make fragmented travel preparation easier to navigate while keeping applicants in control of the official application process.

This public portfolio documents the discovery and delivery approach, not the commercial application source code. A product walkthrough is available upon request. Prototype development and documentation were AI-assisted; founder review and external customer validation remain outstanding.

## The challenge

Travellers may need to navigate multiple sources, prepare documents manually and keep track of dates and tasks. This is a problem hypothesis based on desk research and founder experience, not a validated customer research finding.

The first prototype focuses on France short-stay tourist trip preparation for UK residents. It does not assess eligibility, verify documents, book appointments, accept payments or submit applications. Official authorities determine visa requirements and outcomes.

## Product overview

| Capability | Prototype status |
|---|---|
| Destination discovery | Implemented; France workspace only |
| Guided preparation checklist | Implemented; self-reported progress |
| Travel date consistency review | Implemented; deterministic checks, not AI verification |
| Saved preparation workspace | Implemented; browser-local storage |
| Preparation summary export | Implemented; full browser verification pending |
| Authentication, payments and AI document extraction | Future roadmap |

## Business analysis approach

The case study covers business requirements, stakeholder analysis, AS-IS and TO-BE process mapping, customer journeys, MoSCoW prioritisation, user stories, acceptance criteria, requirements traceability and proposed success measures.

### Portfolio evidence

| Artefact | What it demonstrates |
|---|---|
| [Business analysis case study](CASE_STUDY.md) | Requirements, process maps, customer journey and traceability |
| [Product walkthrough and verification](docs/PRODUCT_WALKTHROUGH.md) | Actual prototype behaviour, test evidence and limitations |
| [Delivery backlog and acceptance plan](docs/DELIVERY_BACKLOG.md) | Epics, prioritisation, acceptance checks and proposed sprint planning |
| [Jira-ready story import](docs/jira-backlog.csv) | Importable example backlog; not a live Jira export |
| [Discovery workshop board](docs/WORKSHOP_BOARD.md) | Miro-ready workshop agenda and visual process maps |
| [AI-assisted requirements review](docs/AI_REQUIREMENTS_REVIEW.md) | Worked example of critique, refinement and evidence-based acceptance criteria |
| [Commercial discovery and options appraisal](docs/COMMERCIAL_DISCOVERY.md) | Market benchmark, options assessment, research plan and success measures |

**Start here:** read the walkthrough, then review the AI requirements exercise and delivery backlog. The case study and prototype are AI-assisted and are not a commissioned client engagement. Jira and Miro materials are import-ready / board-ready examples, not evidence of actual use of those platforms.

## Market positioning

Desk research considered [Veeza AI](https://www.veeza.ai/en), [Atlys](https://www.atlys.com/) and the official [France-Visas portal](https://france-visas.gouv.fr/en/). Commercial services offer digital preparation or assistance; official channels provide authoritative guidance and handle applications. VisaRadar's proposed focus is a transparent, self-directed preparation experience. Competitor product accounts and paid transactions were not tested; differentiation and willingness to pay remain hypotheses.

## Evidence and limitations

The private prototype's 13 automated rule-engine tests passed again on 15 December 2026. Inline Chromium checks also passed for checklist progress and the fictional date-gap warning; the 390px mobile viewport had no horizontal overflow in that tested state. Normal browser navigation was blocked, so persistence, file controls and deployed end-to-end verification remain pending. No live AI integration, market traction, customer interviews, revenue or measured business impact is claimed.

## Commercial confidentiality

This repository contains public-facing documentation only. Application code, validation implementation, internal configuration and commercial operating details are intentionally excluded. A demonstration can be arranged upon request.

Documentation is provided for portfolio review; no licence to the underlying commercial product is granted.
