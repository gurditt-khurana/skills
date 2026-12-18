# Health score page

Route: `/health-record/<patient_id>/health-score`. Reached from the homepage score, delta or percentile pill. Main API: `api/v1/health-insights/<id>/health-score`. Header: back, share icon.

## Top → bottom
1. Score card: previous → current score, delta badge, "N key parameters impacted this change". Impact chips → `/parameter-details`. **See what changed your health score** → chatbot.
2. Percentile line → sheet: age group, score, percentile, histogram with your score marked, sample size.
3. Filter chips (All, Needs Improvement, Looks Good, Untested Systems) with counts; each narrows the body map.
4. Body map: labels with status dots. Tested → body system page. Untested (grey) → `/labs/search/all?q=…`.
5. **Health recommendations** → `/recommendations`. **Get AI insights…** → Upload More.
6. **What is health score?** → `/about-health-score`. **Check your score accuracy** → sheet with tested / untested system counts.
7. Floating **Share progress** pill: image card (Change in score | Single score), WhatsApp, Instagram, Save. No link.
8. Header share → "Share your health score data" sheet (toggles, 2/15/30-day expiry, **Share**) → `POST …/insights/share` → `1-mg.in` link. See **Share flow** in `SKILL.md`.

## Must agree
- Score and delta match the homepage widget.
- Impact chip count matches N.
- Counts agree across the filter chips, body-map labels, score-accuracy sheet and homepage Body System Overview.

## States from code
- 410 → `/410`. Other errors → error screen with **Try again**. No 401 handling (see `known-issues.md`).
- Shared view (`/share/health-score`) opens signed out.

## Watch
- Connector lines land on the figure; labels don't clip at 320px.

## Analytics
Page event on load (name from the API), `widget_impression` for the share CTA, `hih_upload_cta_clicked` with `page_name: health_score_page`. Share event names come from the API: flag any `undefined`.
