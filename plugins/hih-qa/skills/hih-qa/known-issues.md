# Known issues

Bugs already reported. On every page in scope, re-check the ones listed for it:
- **Still present:** list it under **Known issues still present** in the report, not as a new issue.
- **Fixed:** say so in the report and suggest removing it here.

Add an issue here only after the user has seen it in a report. Source: **browser** (seen in a run) or **code** (read in the code, not yet seen in a browser; confirm it before reporting).

## Homepage
- Any 4xx from the patient API other than 410/423 (including 401 and an unknown patientId) goes to `/500`, not a login prompt or not-found. Code, Dec 2026.
- A `None` patientId has no handling and is sent to the API as-is (all pages). Code, Dec 2026.

## Body system and parameter details
- Skeleton is a single grey block: CLS ≈ 0.76 on the body system page and ≈ 0.86 on parameter details. Cause: `SkeletonTransitionWrapper` stacks skeleton and content in normal flow. Browser, Nov 2026.
- `/<patient_id>/parameter-details/<parameter_id>` signed out: after sign-in the followup goes to `about-health-score`, not back to the parameter (`NewParameterDetails/actions.js:98`). Code, Dec 2026.

## Health score, documents, vaccination
- No 401 handling on the health score page, prescription detail, radiology detail, vaccination tracker and lab reports listing: a 401 shows the generic error screen instead of a login prompt. Code, Dec 2026.
- Lab reports listing (`/test-reports`) has no signed-out handling: it shows "We tried fetching your test reports but failed". Code, Dec 2026.

## Parameter trends
- Header title **Parameter data for <name>** wraps to 3 lines at 375px and 4 at 320px once the header compacts, instead of truncating. Browser, Nov 2026.

## Profile
- The header upload icon's accessible name is "Three Dots". Browser, Nov 2026.

## Uploads
- Prescription upload accepts images too, but the wrong-type message says "Only pdf files are supported for prescription". Code, Dec 2026.
- Radiology details form: the 200-character errors on test name and lab name don't block submit (`UploadExternalTestReportDigitisation.js:1377`). Code, Dec 2026.
- Multi upload: the password check gives up after 15s and treats the file as readable. Code, Dec 2026.

## Session and analytics
- HIH storage keys survive logout: sessionStorage `personalized_qna_completed`, `animated_chat_bot_icon`; localStorage `hih_1voice_hint_seen`. Code, Dec 2026.
- Many events send `patient_name` (homepage, share). Code, Dec 2026.
- `RUDDER_KEY` is empty in the staging config; if it isn't injected at deploy, no events send on stag or earth. Code, Dec 2026.
