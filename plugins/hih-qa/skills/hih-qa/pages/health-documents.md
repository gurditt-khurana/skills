# Health documents (from Profile)

Open each **Your Health Documents** tile and walk down to a detail page. If the patient has no data for a type, switch to a member who does. Every listing ends with "Showing 1 - N of N", **That's all folks!**, **Back to top**, and a sticky upload CTA. An empty listing shows "No … available" and the upload CTA.

## Lab reports
- **Listing** `/health-record/<patientId>/test-reports` (`default-patient` alias works). API `/api/v5/user/health-record/patient/<id>/lab-reports`. Search by parameter; cards with a status row that expands out-of-range parameters. Card → detail.
- **Unmapped nudge** (only when uploads aren't assigned to a member): cards → `/health-record/test-report/<id>`. A parameter row or **Read more** opens the **Confirm report details** gate (pick a member, then verify details, then **Save report to <member>**). Saving is irreversible: never save without asking the user.
- **Detail** `/health-record/<patientId>/test-reports/<reportId>`. API `/api/v7/health-record/patient/<id>/order/<reportId>/test-report-page`. Report overview counts, Parameter overview groups (row → `/parameter-details`, **Show N more**), feedback, **Next steps** (**See All** → `?tab_value=improve`).
- Errors: listing "We tried fetching your test reports but failed / Click on retry to fetch again!! / Try again"; detail "We're having trouble loading this test report. Please try again.", 401 → login.
- Must agree: overview counts equal the rows in each group.

## Prescriptions
- **Listing** `/health-record/<patientId>/prescriptions`. API `/api/v5/user/health-record/patient/<id>/prescriptions`. Digitised cards (doctor, date, expandable medicines) or a status title: Sent For Digitization, Digitisation Failed, Prescription Invalid.
- **Detail** `/health-record/<patientId>/prescription/<rxId>`. API `/api/v1/health-record/patient/<id>/<rxId>/prescription-detail`. Sticky tab row jumps to each widget present. Pending and failed states show **View prescription**.
- Created by us = only Medications + Disclaimer. Any other widget = user upload we digitised. Say which kind you tested.
- Must agree: listing medicines match the Medications widget. No widget heading without items.
- Errors: listing "We tried fetching your prescriptions but failed"; detail generic error screen.

## Radiology
- **Listing** `/health-record/<patientId>/radiology-reports` → **Detail** `/radiology-report/<reportId>` (scan, date, **Download report**, summary, **Key findings**). Errors: generic error screen.

## Vaccination
- **Tracker** `/health-record/<patientId>/vaccination-tracker`. API `api/v1/vaccine_tracker/<id>/vaccine-overview`. Summary counts (Done, Partial, Overdue, No Record) must equal the tiles. **+ Add Vaccine** form: "<label> is required", "Date cannot be in the future", name required for "Others"; save failure snackbar "Something went wrong. Please try that again!".
- **Vaccine page** `/book-vaccine/<VACCINE>`: dose history (Delete), products (With Administration | Medicine Only, **Add to Cart**), **Add External Dose**, **Go to cart**.

## Upload More
`/health-record/choose-report-prescription/<patientId>`: lab report, prescription and radiology options. Upload rules and error strings are in `uploads.md`.

## Watch
- Units render without mojibake (`Âµg/dL`).

## Analytics
Each listing fires a page event (name from the API); Lab reports also pushes a GA `Page View Event`. Upload from a listing fires `hih_upload_bottomsheet_viewed`.
