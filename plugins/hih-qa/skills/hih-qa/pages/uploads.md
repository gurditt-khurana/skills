# Uploads

Uploads create real records: non-prod test account only, never prod without asking.

Upload More sends each option to its own flow:
- **Lab report** → `/upload-report`: PDF only, 20MB, at most 5 files. Works signed out by design; check what happens on submit.
- **Radiology** → `/upload-external-report[/<patient_id>]?report_type=radiology`: pdf, bmp, png, jpeg, jpg, heic, heif, 20MB, one file. This route is used only for radiology. Signed out: login with followup = the same URL.
- **Prescription** → `/upload-external-prescription[/<patient_id>]`: pdf and images, 10MB. Signed out: login with followup = the same URL.

## Error strings
- Type: "Only PDF files are supported for lab reports" (lab). The prescription message is wrong today (see `known-issues.md`).
- Size: "Maximum allowed file size is 20MB" / "…10MB"; "This report is over 20MB. Remove a few pages and try again."; "These photos make a report over 20MB. Select fewer photos and try again."
- "Password Protected PDFs cannot be uploaded."
- "You can upload a maximum of 5 files at a time"; "Unable to read one or more of these photos. Please select them again."; "You can upload after previous reports are processed."
- Radiology details form: "Please enter test name", "Test name should only have 200 character", "Lab name should only have 200 character", "Please select date of test taken", "Test type should only have 200 characters", "Future dates are not allowed".

## Fixtures
Build these in the run folder before testing: a valid PDF, a PDF over 20MB, a file over 10MB, a password-protected PDF (`qpdf --encrypt`; ask the user if `qpdf` isn't installed), a JPG, a PNG, a HEIC, a `.txt`, and 6 small PDFs.
