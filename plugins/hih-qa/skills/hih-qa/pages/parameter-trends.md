# Parameter trends

Route: `/health-record/<patientId>/parameter-view`. Reached from Profile → More to explore. Main API: `/api/v1/health-insights/<id>/parameter_page`. Header: back, search, upload, share, title **Parameter data for <name>**.

## Top → bottom
1. **Search your tested parameters**.
2. Chip row: filter icon (**All filters** sheet: Body system, Status, **Clear all**, **Apply**), **Sort by** (Body systems A–Z, Parameter name A–Z, Recently tested), **Bookmarked**, **Key parameters**, custom lists, **Create custom list**. The active chip names the section.
3. Section title with **Table | Graph**.
4. Parameter cards: name › → `/parameter-details`, bookmark, body-system chip, range. Graph: range bands, one point per date, **LATEST** pill. Table: newest first. If the range changed between reports, the range shows per value instead (expected).
5. Floating **Ask me about …** pill.

## States from code
- 401/403 → login (followup `/health-record`). 410 → `/410`. Other errors → error screen.
- Shared view `/share/parameter-view` opens signed out.

## Watch
- Graph labels don't overlap at 320px. Header title should truncate (see `known-issues.md`).
