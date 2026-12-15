# Product walkthrough and verification

The France pilot is a functional local prototype. A recruiter walkthrough can be arranged without sharing source code. The public repository contains documentation and no application runtime.

## Example scenario (fictional)
1. Open the France workspace and enter travel dates 10–14 February 2027.
2. Mark the application form task Reviewed; progress should show 1 of 9.
3. Enter insurance dates 11–14 February; a review warning should appear because the entered range does not span the trip.
4. Correct the dates; inspect the updated consistency state. A date match is not verification of actual evidence.
5. Review official guidance and export the preparation summary; no application has been booked or submitted by VisaRadar.

## Verification evidence — 15 December 2026

- Re-ran the actual Node rule-engine test suite: 13 passed, 0 failed.
- Rendered actual HTML, CSS and JavaScript inline in headless Chromium; checked the fictional date-gap warning and checklist progress. Both passed; no JavaScript page exceptions observed.
- At 390px viewport, document width was 390px (no horizontal overflow in that tested state).
- Screenshots were captured from the rendered prototype with fictional dates. The inline test is not a deployed or full end-to-end test. Normal browser navigation was blocked by the environment; persistence, download, import, reset and live hosting remain to be smoke-tested.

## Public-safe walkthrough diagram

```mermaid
flowchart LR
 A[Trip plan] --> B[Checklist progress]
 B --> C[Entered-date review]
 C --> D[Preparation summary]
 D --> E[Official channels]
```

No AI verification, official booking, application submission or payment is implemented. No customer outcomes or commercial revenue are asserted.
