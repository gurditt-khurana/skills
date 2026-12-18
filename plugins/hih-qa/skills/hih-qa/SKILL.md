---
name: hih-qa
description: Use when asked to test, QA, audit, or verify HIH (Health Records) flows on mweb in a browser. Runs the same general checks on every HIH page (controls, empty and signed-out states, API failures and retry, bad IDs in the URL, double tap, reload and back, keyboard, slow network, viewports, analytics, console errors, sensitive data), using short page maps for what each page should contain. Covers the homepage, health score, body system, profile, health documents, uploads, consult a doctor, parameter trends, family view and share links, explores HIH pages that have no map yet, runs UX audits of animations with short recordings, and publishes audits to Confluence.
---

# HIH QA

Drive the browser with whatever browser-use or computer-use tool you have (e.g. the Playwright MCP in Claude Code). URL: prod `https://1mg.com/health-record`, else `https://<env>.1mg.com/health-record` (e.g. stag, earth).

Playwright MCP notes: `browser_run_code_unsafe` has no `fs` or `require`, so you can't write files from it. Emulate mobile with `page.context().newCDPSession(page)` (`Emulation.setUserAgentOverride`, `setDeviceMetricsOverride` with `mobile: true`, `setTouchEmulationEnabled`) and re-apply the metrics after a navigation if the viewport looks wrong. `locator.tap()` fails without a `hasTouch` context, so use `click` or `page.mouse.click`. `page.screencast.start({ path, size: { width: 375, height: 844 } })` / `stop()` records a clip server-side, so use it for recordings (the path must be under the MCP's allowed roots).

This skill is the audit. A step-by-step sanity suite that anyone can run by hand lives on Confluence: https://1mgtech.atlassian.net/wiki/spaces/HEA/pages/5653692483. Don't run that suite case by case unless the user asks.

## Run scope

- **Default: one page or flow that's about to be released.** Run the general checks and the UX audit on that page or flow only, plus the entry point that leads into it. If the user hasn't named a page or flow, ask which one. If they give a PR or branch, map its changed files to pages and confirm the list with them.
- **Full audit: only when the user asks for it,** e.g. for a major mweb release, about once a month. Cover every page in **Pages**, every interaction with motion, and every HIH page you reach that has no map. Prefer stag or earth with the test account, so the run doesn't stop for a prod OTP.

## Viewport (mobile only)

Test HIH only in mobile view: mobile user agent, touch enabled, and mobile request headers. Never test it in desktop layout.

Repeat key pages across the combinations below and flag any UI break, e.g. overflow, horizontal scroll, clipped or overlapping text, wrapped CTAs, or a sticky element covering content.

- **Width:** only these common portrait CSS widths:
  - 320px: compact and older devices (iPhone SE 1st gen, small legacy Android).
  - 360px: most widespread budget and mid-range Android (Galaxy S24, Infinix).
  - 375px: modern iPhone baseline (iPhone SE 3rd gen, iPhone 15/16).
  - 390px, 393px: modern flagships and upper-midrange (iPhone 15/16 Pro, Pixel).
  - 412px, 414px: larger Android flagships and phablets (Pixel Pro, Galaxy Ultra, iPhone Plus/Max).
- **Height:** 640, 844px.
- **Page zoom:** 100% only.

Never test other widths or zoom levels, and never resize on purpose to make the UI break.

## Sign in (skip if already signed in)

Static sign-in page → tap bottom button → bottom sheet with number input.

- **Non-prod:** number `9140942009` (unless the user gives another) → **Get verification code** → OTP `123456` (type it into the first box; it fills all six) → **Continue**. Button labels change, so match on role and visible text, not on this list.
- **Prod:** test creds don't work. Ask user for number → **Send OTP** → get OTP: if Gmail is signed in on this browser, open the latest "OTP for Tata 1mg" mail in a new tab; else ask the user → enter OTP → tap bottom button.

To sign out quickly, delete the `loggedIn` and `authToken` cookies (`page.context().clearCookies({ name: 'authToken' })`, then the same for `loggedIn`) and reload. This only ends the session in the browser. To test the real logout flow (server logout, storage cleanup), use the navigation drawer or `/my-account`; HIH pages have no logout of their own.

## Safety

- Anything that creates or changes data (uploads, adding a member or vaccine dose, deleting a dose, editing vitals, saving feedback) only on non-prod with the test account. On prod, ask first.
- Checks that need a second account (cross-account access, account switch) are low priority. Don't ask for one; run them only if the user gives a second account, otherwise list them under **Not covered**.

## General checks (every page)

Run these on every page in scope, whether or not it has a map. The page map (see **Pages**) says what should be there; these checks say how to test it.

1. **Map:** every section in the page map is present, every control leads where the map says, and every **Must agree** number matches. A missing section is Medium; wrong data is High.
2. **Controls:** tap every visible control once. Each one does something sensible: opens its target, sheet or state. Flag dead taps, wrong targets, and sheets you can't close.
3. **States:**
   - **Empty:** switch to a member with no data for the page. Expect an empty state with a next step, not blank widgets, `NaN`, `null` or `undefined`.
   - **Signed out:** open the page's URL in a fresh signed-out context. Expect the login sheet in place, or a redirect to `/auth/login?followup=<this page>`. After sign-in you should land back on the same page. A crash, blank page or wrong followup is Medium.
   - **Loading:** watch the skeleton → content swap. Flag a noticeable layout shift and suggest a better-matched skeleton.
4. **API failure:** find the page's main API (in the map, or from the network log). Using **Failure injection**, make it return a 500, abort it (network error), and return `200` with `{}`. Expect an error state with a way to retry, and retry recovering once the route is removed. A 401 should lead to login; a 410 to `/410`. Then fail each action the page has (share, bookmark, save, upload, feedback): expect an error, and no change on screen as if it had worked. An endless loader, a blank page or a false success is Medium; losing the user's data is High.
5. **Bad IDs:** open the page with an unknown `patientId` (or report/rx/share ID) and with `None`. Only if the user gave a second account, also open a patient URL that belongs to the other account. Never another patient's data (High). A crash, `/500` or endless loader is Medium.
6. **Repeat and navigation:** double tap CTAs, toggles and submits: one request, one record, one page. Reload: same page and data, no flash of another patient. Back through the flow: previous page with its tab and toggle state kept.
7. **Keyboard:** focus every input (searches, Ask anything, forms). The keyboard must not hide the input or the sticky CTA.
8. **Slow network and offline:** cold load on slow 3G: skeleton, then content, no double submits. Go offline, tap something, go back online: an error or offline state, then recovery without a full reload.
9. **Validation:** for every form, try each required field empty, out-of-range values, wrong formats and future dates. Expect a clear message and nothing saved. Use the exact strings in the map or `pages/uploads.md` where they exist.
10. **Viewports:** see **Viewport**.
11. **Analytics:** see **Analytics events**.
12. **Console and network:** no uncaught console errors. List any 4xx/5xx response you didn't inject.
13. **Sensitive data:** no phone numbers, patient names or raw health values in URLs (beyond IDs), console logs or analytics payloads. High unless the user confirms it's intended.
14. **Visual polish:** look for pixel-level issues, e.g. a corner radius that isn't applied, a gradient that's off, or nested elements with the same border radius where the parent's padding leaves visible gaps at the corners (the inner radius should be the outer radius minus the padding).

## Failure injection

All of it is client-side, so it's safe on any environment. Remove every route after each check, and before reporting a finding, reload and reproduce it with no instrumentation attached.

- **API errors:** `await page.route('**/api/v6/health-record/patient?*', r => r.fulfill({ status: 500, contentType: 'application/json', body: '{}' }))`. Use `status: 401`, `410`, or `200` with `'{}'` for the other cases, and `r => r.abort()` for a network error. Clear it with `page.unroute(...)`.
- **Offline:** `page.context().setOffline(true)`, then `false`.
- **Slow 3G:** CDP `Network.emulateNetworkConditions` with `{ offline: false, latency: 2000, downloadThroughput: 50000, uploadThroughput: 50000 }`. Reset with `latency: 0, downloadThroughput: -1, uploadThroughput: -1`.
- **Session expiry:** delete the `authToken` and `loggedIn` cookies (see **Sign in**), then interact without reloading. You'll need to sign in again afterwards, so do these checks last.
- **Signed out:** a new browser context with no cookies (`browser.newContext()`, or CDP `Target.createBrowserContext`) with the same mobile viewport and user agent.

## Pages

Each page has a short map under `pages/`: route, main API, sections top → bottom and where each control leads, numbers that must agree, states seen in the code, and analytics. Read only the maps for the pages you're testing. Maps are for orientation, not exact copy: a label that changed is not a bug unless it's wrong.

| Page                                                                              | Route                                                                                                     | Map                         |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------- |
| Homepage: Latest report overview, Clinician insights                              | `/health-record`                                                                                          | `pages/homepage.md`         |
| Body system page                                                                  | `/health-record/<patientId>/insights-summary?body_system=…`                                               | `pages/body-system.md`      |
| Health score page, What is health score?                                          | `/health-record/<patientId>/health-score`                                                                 | `pages/health-score.md`     |
| Profile                                                                           | `/health-record?tab_value=records`                                                                        | `pages/profile.md`          |
| Health documents: lab reports, prescriptions, radiology, vaccination, Upload More | `/health-record/<patientId>/test-reports`, `/prescriptions`, `/radiology-reports`, `/vaccination-tracker` | `pages/health-documents.md` |
| Uploads: rules, error strings, fixtures                                           | `/upload-report` (lab), `/upload-external-report?report_type=radiology`, `/upload-external-prescription`  | `pages/uploads.md`          |
| Consult a doctor                                                                  | `/health-record/<patientId>/tele-consultation`                                                            | `pages/consult-a-doctor.md` |
| Parameter trends                                                                  | `/health-record/<patientId>/parameter-view`                                                               | `pages/parameter-trends.md` |
| Family view                                                                       | `/health-record?header_toggle=family`                                                                     | `pages/family-view.md`      |

### Pages without a map

When you reach an HIH page that has no map (e.g. recommendations, report highlights, parameter details, chat, records import), still run the general checks on it. Then draft a map in the same format as the others in the run folder (`page-maps/<page>.md`) and list it in the report under **New page maps**. Don't add it to `pages/` yourself; the user reviews it first.

## Known issues

`known-issues.md` lists bugs already reported. Read the entries for the pages in scope before you start. Report those still present in their own section, not as new issues, and say which ones look fixed.

## Share flow

Test every share entry point you come across, e.g. the share icon in the Parameter trends header, the floating share button on Family view, and the header share icon and **Share progress** pill on the Health score page.

1. Tap share and follow the flow until it produces a link. Note what the UI shows on the way: options, loader, the "link copied" toast or share sheet. Flag anything broken.
2. Capture the link from the clipboard, the share sheet, or the network response. Flag it if no link is produced.
3. Open the link in a fresh, signed-out context of the same browser: an incognito window, or a new browser context with no cookies or storage (e.g. Playwright `browser.newContext()`, CDP `Target.createBrowserContext`). Use the same mobile viewport and user agent.
4. Check that the shared page loads without asking to sign in. It should show the same data as the source (patient name, parameters, values, dates) and render without errors or broken layout. Also flag a 404, an error page, an endless loader, or a redirect to sign-in.
5. Open the link with a tampered share ID: expect an invalid or expired state, never another patient's data.
6. Close the incognito tab or context when done.

On prod the link exposes real health data. Ask the user before generating one.

## Analytics events

HIH tracks with RudderStack (forwarded to Mixpanel) through `sendMixpanelPageEvent` / `sendMixpanelTrackEvent`, plus a few legacy GA events pushed to `window.dataLayer`. Inside the 1mg app WebView events go to the native app instead, so check them in the mobile-emulated browser.

- **Capture:** filter network requests on `/v1/page` and `/v1/track` (host `rudderapi.1mg.com`). Each is a POST with a JSON body: `type`, `event` (track) or `name` (page), and `properties`. The SDK loads after `window.load` and flushes earlier calls then, so wait a few seconds before you call an event missing. For GA, read `window.dataLayer` (`event`, `eventCategory`, `eventAction`, `eventLabel`). If you can't read request bodies, wrap `window.rudderanalytics.track` and `.page` after load to log each call into an array, and re-apply after a full reload.
- **Expect:** one page event per page load or tab switch (e.g. `health_record_page_viewed`), and one track event per tap on a tracked control (e.g. `hih_upload_cta_clicked`). Back navigation doesn't re-fire most page events; that's by design.
- **Flag:**
  - **Missing:** no event for a page load or tracked tap. Medium unless the user says otherwise.
  - **Duplicate:** the same event twice for one interaction. Medium.
  - **Malformed:** name empty, `undefined` or `null` (many HIH names come from the API's `ga_data`, so a missing backend field shows up here); `patient_id` (where the event has one) `null`, `"undefined"` or `"None"`, or not the patient on screen; `page_name` that doesn't match the page. Undefined values are dropped from the JSON, so a missing key means it was undefined at the call site. Medium.
  - **Sensitive data:** patient names (`patient_name` or any other name field), raw health values (parameter values, scores, report text) or phone numbers in a payload. Don't assume it's intentional: flag it High (exposes data) unless the user confirms it is. Many HIH events send `patient_name` today; report it once per run, listing the events that carry it, not once per event.
- In the report, give each analytics issue type `analytics`, with the interaction, the event name, and the captured payload (patient data redacted).

## Severity

Give every finding, functional or UX, one severity:

- **High:** blocks a core task, loses or exposes data, or shows clearly wrong health data (e.g. wrong score, wrong report, another patient's data).
- **Medium:** visibly wrong or broken but the user can carry on: counts that disagree between screens, a link that goes to the wrong place, no error state or retry on a failed request, a blank or glitching transition, a sheet that blocks taps.
- **Low:** polish: copy and typos, small jumps, minor alignment.

Mark an issue **unconfirmed** if you saw it once and could not reproduce it. Do not drop it.

## Evidence

- Save everything from a run (screenshots, scripts, logs) in one folder on the user's desktop: `~/Desktop/hih-qa-audits/<pages-tested>_<YYYY-MM-DD>/` (create it if missing). Never save audit files inside the repo. If that folder already exists, add a suffix: `-2`, `-3`, and so on.
- **Media is for issues only.** Take a screenshot or recording only when it shows a finding. Never keep media of a flow that works. Say that it works in text, in the "What is fine" list. Inspect everything else with DOM snapshots and frame sampling.
- Save screenshots as JPEG at 80% quality (e.g. `type: 'jpeg', quality: 80`), never full-quality PNG.
- Write a `report.md` in the same folder for functional and layout bugs. Put each screenshot in it with a caption directly below the image saying what's breaking, e.g. `![](home-320.jpg)` followed by _"320px: Download report CTA wraps to 2 lines and overlaps Report highlights."_
- Lay out `report.md` and `ux-audit.md` so a reader sees what is broken before anything else:
  1. **Summary first:** the issue count per severity (e.g. "7 issues: 0 High, 4 Medium, 3 Low"), a one-line verdict, and a table with one row per issue: number, severity, one-line title, where, type (bug, UX, copy, analytics, error handling, auth, data).
  2. **Issues next, grouped by severity** (High, then Medium, then Low), each headed with its number and severity. Under it: where, what the user sees, how to reproduce (including any injected failure), evidence (the screenshot or clip, if any), likely cause, expected behaviour.
  3. **Known issues still present,** one line each, and any that look fixed.
  4. **What is fine,** as a short text-only list of what you checked and found working, per page and per general check (including which share flows work). No media here.
  5. **New page maps,** if any.
  6. **Not covered,** one line (e.g. checks that needed a second account).
- Never put an item that works in the issues section, and never put an issue in the "What is fine" list.
- Write UX findings (animations, transitions, interaction feel) in a separate `ux-audit.md`, each with a short screen recording in `recordings/`. See **UX audit** below.

## UX audit

On every page you test, run each interaction that has motion: sheets, steps inside sheets, tabs, toggles, skeleton → content, and page transitions. Follow `ux-audit.md`, which covers how to measure, how to record and trim short clips, and the file format. Recordings are the most important evidence here. Keep each clip a few seconds long, with no dead time.

## Publish to Confluence

When the run is done, publish it to the **Health Records** Confluence space (key `HEA`) in the folder **HIH Mweb QA & UX Audits**.

1. Find the folder with CQL: `space = HEA AND type = folder AND title = "HIH Mweb QA & UX Audits"`. Create it at the space root only if it doesn't exist.
2. In that folder, create one page per run, titled `<pages tested> – QA & UX audit – <DD Mon YYYY>`. Use the same layout as the files: summary table with severity lozenges first (`<span data-type="status" data-color="yellow">Medium</span>`; use red for High, yellow for Medium, neutral for Low), then issues by severity, then known issues, then the "What is fine" panel (`panel-success`). Don't publish `report.md` and `ux-audit.md` as two separate halves.
3. Upload only the screenshots and recordings that are attached to an issue, as attachments to that page (`createConfluenceAttachment` returns a curl upload command; its bearer token works for every file on that page for a few minutes, so upload the whole batch with one token), and embed each one next to its finding. The Atlassian MCP can't delete attachments, so don't upload anything you won't embed.
4. Reply with the page link.

If the run used a real user's account rather than a test account, the screenshots and recordings show real health data. Ask the user before publishing.

## Teardown (when done)

Leave nothing that would block another agent's sanity run: remove every `page.route`, reset network emulation, clear all cookies and storage in the browser (closing the page does not sign you out; the Playwright profile keeps its cookies), close every tab and the browser session, and stop any dev server or background process you started.
