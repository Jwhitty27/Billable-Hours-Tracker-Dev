# Billable — personal hours planner

A static, responsive web app with no build step or third-party dependencies.

## Deploy on GitHub Pages
1. Create a new repository, e.g. `Billable-Hours-Tracker`.
2. Upload `index.html`, `style.css`, `app.js`, and this README to the root of the main branch.
3. Open Settings → Pages → Build and deployment → Deploy from a branch → main → /(root) → Save.
4. Use the Pages URL shown by GitHub. For local testing open index.html or run `python -m http.server 8000` in this directory.

## Behavior
- Billing years run December 1 through November 30 and are named by their ending year.
- Example targets are 1,800 and 2,000 hours; change them in Settings for each year.
- Monday–Friday are working days except manually marked holidays and PTO. Weekend and time-off billing still counts toward targets.
- Remaining working days include today, if eligible. Required daily pace = max(0, annual goal − total recorded hours) / remaining working days. Monthly additional targets = required daily pace × remaining working days in that month. Zero remaining days with an unmet target is shown as an undefined daily pace.
- A monthly override replaces (not adds to) daily totals. Clearing it restores the daily totals. For a partial month update the override as more hours are billed.
- Browser localStorage saves separate years. Backups can be exported/imported in Settings. No server, account login, synchronization, automatic holidays, or client data collection. Different browsers/devices have separate data; URLs on the same origin can share storage unless explicitly namespaced. Clearing browser storage may erase data. Import replaces all years after confirmation.

## Files
- index.html: application structure
- style.css: responsive interface
- app.js: calendar, data persistence, calculations and controls

## Development and production (v1.1.0)
- Make changes on the production repository's `features` branch and copy them to the DEV repository's `main` branch for testing. Synchronization is manual.
- The app detects the `Billable-Hours-Tracker-Dev` URL path, localhost or file previews. DEV has a visible orange banner, a -dev version suffix, separate icon and backup filename, and its own `billable-tracker-dev-v1` storage key. Production retains the original `billable-tracker-v1` key; no migration or reset is required.
- DEV starts empty unless its own data exists. Do not import confidential production backups into test environments. Existing data entered in the old shared environment remains under the original production key.
- Icons: icon.svg and icon-dev.svg for browsers; icon.png and icon-dev.png for Apple home-screen bookmarks. Previously installed bookmarks may need to be re-added to refresh the icon.

## v1.2.0 DEV Firebase setup
Publish the contents of firestore.rules in the DEV Firebase project's Firestore Rules tab. Enable email/password and authorize jwhitty27.github.io. DEV requires verified email and uses the Firebase project billable-hours-tracker-dev; production remains local-only until its own project is configured. Each account has a records subcollection with separate day, month and annual target documents. Same-record edits use last-write-wins; separate records do not overwrite each other. Import missing records only (up to 500 per transaction), with original local data retained. Offline writes are held in memory while the tab is open; do not close the page until saved. No persistent Firestore disk cache is enabled. Rules and live account flows require console and browser testing before production release.

## v1.2.1 production cloud activation
Production and DEV now use separate Firebase projects selected by exact GitHub Pages host and repository path. Local previews use DEV only; unknown hosts are blocked. Existing local storage keys are unchanged and legacy records may be imported explicitly without overwriting cloud records. Production project: billable-hours-tracker-a48d4. Publish firestore.rules independently in both projects. Accounts are independent. Release assets and dynamic cloud module are versioned to prevent mixed-cache startup. No Firebase SDK upgrade in this release.

## v1.3.0 interface refresh
Responsive dashboard with overview, calendar and monthly plan navigation; refreshed goal cards, sign-in, account controls and dialogs. Billing calculations, Firestore rules, project selection and record format remain unchanged.

## v1.3.1 layout refinements
Billable wordmark without punctuation, scales of justice icon, account controls inside Settings, top-level sync status, and compact five-column monthly plan. Authentication, data and calculations unchanged.

## v1.3.2 mobile numeric entry
Request the decimal keypad for daily billable hours, monthly totals, and annual minimum and bonus targets; retain existing numeric validation.

## v1.3.3 iPhone app experience
Use 16px mobile input text to prevent Safari's automatic focus zoom, preserve pinch zoom, respect safe areas, and provide environment-specific standalone web app manifests. Network access remains necessary for initial account loading and cloud sync; no service worker or offline persistence added.

## v1.3.4 personalized account names
Collect given and family names on registration and store the combined name in Firebase Authentication displayName. Existing accounts can set or update their name in Settings. Sign-in remains email/password. No Firestore schema or rules changes.

## v1.3.5 billing year settings
Move the year selector into Settings, keep the active date range on the dashboard, and load the selected year's targets before saving. Cancel leaves the active year unchanged.

## v1.3.6 default holidays
Calendar-year 2027 matches the supplied Boutin Jones holiday schedule, including weekday-only Juneteenth. Other years use inferred recurring rules: nearest weekday for fixed holidays, weekday-only Juneteenth and New Year's Eve, Thanksgiving Thursday/Friday, and observed Christmas plus preceding weekday. Defaults are calculated, not persisted; explicit holiday/PTO/normal-day overrides use existing record schema. Restore default schedule removes the override. Existing entered hours are preserved. No Firestore rules changes.

## v1.3.7 monthly required daily pace
Each monthly minimum and bonus target card shows additional hours and required hours per remaining workday. Daily pace uses the unrounded proportional monthly allocation and excludes holidays, PTO and weekends. Months without remaining workdays display a dash.

## v1.3.8 monthly total editing
Saving a monthly override clears daily hour values in that month after confirmation, preserving day types and labels. Clear removes only the monthly override and resumes daily totals. Daily hour entry is disabled while an override is active; holiday/PTO editing remains available. Existing overrides are not silently migrated. Clearing an override does not recover previously deleted hours.

## v1.3.9 monthly workload correction
Allocate the remaining annual target across months with remaining working days using full-month weekday capacity excluding holidays (before PTO). Subtract actual logged hours from each active month's allocated gross workload; redistribute surplus from months already above their allocation. Closed or fully unavailable months roll outstanding workload into active months. Monthly daily pace is monthly additional hours divided by remaining workdays (today included). Show full-month available days after holidays/PTO and remaining days. Annual target and annual pace stay unchanged. No stored data or Firestore schema changes.

## v1.3.10 appearance
Settings offers Light, Dark and Automatic (device system appearance). The choice applies immediately, persists in local browser storage, and is independent of billing data and authentication. Automatic reacts to OS appearance changes. Theme is applied before the stylesheet to minimize flashing. No Firebase changes.

## v1.3.11 dashboard navigation
Personalized local-time greeting (morning before noon, afternoon until 6 pm, evening thereafter), three-option daily Day Type menu, and vertical snap navigation with persistent header/tabs and a compact mobile calendar. Oversized sections remain scrollable. Default holidays remain calculated; bulk Manage days off can restore the default schedule. No billing formula or Firebase rule changes.

## v1.3.12 section indicator
Select the section occupying the largest visible area of the scroll viewport, with animation-frame updates during scrolling and final checks after snapping or resizing. Avoid relying on exact top-edge alignment.

## v1.3.13 current-month overview
Add a compact progress card below annual targets showing the actual current calendar month's billed hours (monthly override, if present, otherwise daily sum). It reads the correct billing-year record independently of calendar browsing and refreshes on renders, focus, visibility changes and a one-minute timer. No schema or billing formula changes.

## v1.3.14 header clarity
Use explicit opaque theme-aware backgrounds, native text at integer font sizes and line heights, a slightly larger high-contrast subtitle, and a vector brand mark without filtering. Retain safe-area spacing and section snapping. Physical iPhone rendering requires verification; browser/OS status bar effects are not controlled by app CSS.

## v1.3.15 installed iOS header experiment
Detect iOS/iPadOS standalone display mode (including navigator.standalone fallback) before paint. Only installed Apple web apps receive a 16 CSS pixel buffer beyond existing safe-area padding, opaque background, isolated header/navigation and contained overscroll. Normal Safari tabs retain the existing layout. Native status-bar blur is controlled by iOS and this is a mitigation experiment, not a guaranteed fix; confirm on a physical device. No change to manifest identity, authentication or billing records.
