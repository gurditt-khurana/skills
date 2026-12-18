# Homepage

Route: `/health-record`, `/health-record/<patientId>`. Main API: `/api/v6/health-record/patient?patient_id=…` (206 = member with no data).

Header: back, patient name with **Switch Profile**, upload icon (→ Upload More), **You | Family** (→ Family view). Tabs: **Latest Report Overview** | **Clinician Insights**. Floating: bottom nav (Insights | Improve | Ask me | Trends | Profile) and the **1voice** pill.

## Latest Report Overview (top → bottom)
1. Latest report name and booked date. **Download report** (opens the PDF); **Report highlights** → `/report-highlights` when eligible.
2. **Key parameters only** toggle: switches the counts and lists.
3. Out-of-range and within-range counts, then a list for each. Row → `/parameter-details`. **Show N more**. "Summarise…" → chatbot. Improvement plan link → `/recommendations`.
4. **Merge duplicate profiles** nudge (if eligible), **Did a family member book a lab test for you?** → `/records-import/request`.
5. **Improvement Plan** card → `/recommendations`. **Talk to your latest report** questions → chatbot.

## Clinician Insights (top → bottom)
1. Activity-data strip (only if a wearable is linked).
2. Health score: lock with no number, or number with a stable / ↑ green / ↓ red trend. Nothing else is valid. Score, delta and percentile pill → `/health-score`.
3. AI report summary: **Read More** → sheet with **Listen** and **Consult a doctor**.
4. Body System Overview: Out of range / Normal / Untested groups with counts. Tested tile → sheet → `/insights-summary?body_system=…`. Untested tile → `/labs/search/all?q=…`.
5. Improvement Plan → recommendations. Next steps. Activity data (if linked). **Get AI insights…** → Upload More.

## Must agree
- Report name and date match the Lab Reports listing.
- Score and delta match the health score page.
- Body-system counts match the health score page chips and score-accuracy sheet.

## States from code
- 5xx: "Something went wrong / Please try again in sometime / Try again".
- 410 → `/410`, 423 → `/423`. Any other 4xx → `/500` (see `known-issues.md`).
- Signed out: intro screen with **Continue to sign in** (opens the login sheet).

## Watch
- Patient name stays on one line with ellipsis at 320–390px.

## Analytics
`health_record_page_viewed` on load and on each tab or You | Family switch, plus each tab's page event (name from `ga_data`). `toggle_clicked`, `bottom_navigation_clicked`.
