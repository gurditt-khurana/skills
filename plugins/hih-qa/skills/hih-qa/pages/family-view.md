# Family view

Route: `/health-record?header_toggle=family` (also `/family-hub/overview`). Reached from the **You | Family** toggle or Profile → **Your family view**. APIs: `/api/v1/health-record/family-hub/summary`, `/api/v6/health-record/patient-list?source=family-hub`.

## Top → bottom
1. Podium: top 3 members by score, highest in the middle. Name → that member's homepage.
2. **Health overview** cards: score badge, percentile, **How to improve it?** → `/recommendations`. Ends with **Add member** (member form, see `profile.md`). Floating share button.
3. **Body system** block per member: tiles → sheet (out-of-range parameters, **See all parameters**). **N more** tile → member's homepage. A member without reports shows "Upload a report" and placeholder tiles.
4. **Upload Report** → lab upload flow (target URL comes from the API; expect `/upload-report`).

## Must agree
- Podium order matches the scores in Health overview.

## States from code
- 401 → login (followup to the overview). 410 → `/410`. Other errors → error screen ("Please try again").
- Shared view `/<shareId>/share/family-hub` opens signed out.

## Watch
- Avatars are empty circles until images load; flag only if still empty after load.
- The floating share button doesn't cover card content.
