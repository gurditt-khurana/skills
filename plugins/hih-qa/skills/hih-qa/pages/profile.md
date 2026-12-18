# Profile page

Route: `/health-record?tab_value=records`, via **Profile** in the bottom nav. Main API: `/api/v6/health-record/patient/overview`. Header: back, **My Profile**, upload icon (→ Upload More).

## Top → bottom
1. Patient card: name with switcher chevron, age • gender, avatar with edit pencil, **View your family**, **Create/Link ABHA ID**.
2. **Merge duplicate profiles** nudge (if eligible, dismissible). **Request them to share your reports** → `/records-import/request`.
3. **Your Health Documents**: Lab Reports, Prescriptions, Radiology scans, Vaccination tiles with counts → listings (see `health-documents.md`). **Upload More**.
4. **Health Data**: completion %, vitals pills, edit pencil → vitals form, **+ N more data**.
5. **Talk to your health data**: suggested questions and **Ask anything** → chatbot.
6. **More to explore**: Consult a doctor, Parameter trends, Clinician Insights, Your family view, Health recommendations, Request a feature.

## Must agree
- Each document tile count matches its listing's "Showing 1 - N of N".
- Row subtitles (consult price, report count, member count) match their pages.

## Forms
- Vitals (limits from the server): "Answer is not valid, only numbers or decimal numbers are allowed", "<label> should not be greater than <max>", "…less than <min>", "Please enter <label>".
- Member add/edit: submit shows only when name, DOB, gender and relation are filled and something changed. Future DOB: "Please select valid date".

## Watch
- Last rows and footer scroll clear of the bottom nav and 1voice pill.

## Analytics
`health_record_page_viewed` on load; `banner_impression` / `banner_clicked`; `bottomsheet_viewed` / `bottomsheet_clicked`.
