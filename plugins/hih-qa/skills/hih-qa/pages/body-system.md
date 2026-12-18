# Body system page

Route: `/health-record/<patientId>/insights-summary?body_system=<name>`. Reached from a homepage body-system sheet or a health score body-map label. Main API: `/api/v2/health-insights/patient/<id>/body-system-details?body_system=`.

## Top → bottom
1. Body-system tab row (icons). On scroll a compact text tab row stays sticky below the header and still switches systems; the `body_system` param follows.
2. System name, "x/y Parameters are out of range", deviation pill, AI summary with **Read more**, **How to Improve** and **Consult a Doctor** cards.
3. **Show out of range parameters only (N)** toggle, on by default, with **+ N normal parameters**. Off shows all.
4. Parameters: name, graph, summary, chips. Row → `/parameter-details`.
5. **Next steps** cards.

## Must agree
- x/y matches the sheet it was opened from.

## States from code
- No `body_system` param → `/404`. 401/403 → login (followup `/health-record`). 410 → `/410`. Other errors → error screen.

## Analytics
Page event on load and on each tab switch (name from `meta_data.ga_data`, with `position`). Upload card: `hih_upload_cta_clicked` with `page_name: body_system_health_summary`.
