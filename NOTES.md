# OneLine change log

Newest first. One entry per commit: date, version/build, what changed and why.

- 2027-01-01: App code, for the version after 1.2.5 build 11 (branch claude/trial-line, pull request, NOT merged, no build). The trial line on the upgrade screen.
  - What changed: src/screens/Paywall.tsx: the line under the headline no longer falls back to the words "3 days free". It says "Start with 3 days free." only when the App Store reports a free trial on the weekly plan, and leaves that sentence out otherwise (also while the plans are still loading).
  - Why: The six older apps carried those words fixed in the code. They are true today (the weekly plan has a 3 day trial in App Store Connect, checked Jan 1), but the screen would have gone on promising a trial if one were ever ended, as was done on Signature Maker and HTML Viewer. Still open: someone who already used a trial is shown trial wording and is charged at once; the newer apps check for that and this one does not yet.
  - Before merging: raise ios.buildNumber (and the version) in app.json; this branch leaves them alone. Merging touches src/, so it builds.
  - Noticed, not changed: AUDIT.md numbers 2, 4 and 5 are still true or half true (Jan 1 check).
  - Checked: npx tsc --noEmit passes. Not run in the simulator or on a phone. No purchases code, product id or database code touched.
- 2027-01-01: Website only, no app build (app.json still 1.2.5 build 11; branch claude/site-dashes, pull request, merged on Brian's word the same evening). Every em dash on the site pages is gone (docs/index.html docs/privacy.html): each one became a comma, a colon, a full stop or a pair of brackets, and the page titles use a bar before the app name. No sentence changed its meaning; the privacy page says exactly what it said.
  - Why: the Jan 1 health check found the site text still carried em dashes (the rule for text other people read is none).
  - Noticed, not changed: Nothing new.
  - Checked: no em dash or &mdash; left in the changed pages (script count), the page's structured data still parses, tag counts unchanged, npx tsc --noEmit passes. .eas/workflows/deploy.yml does not list these files, so the merge starts no EAS build.
- 2026-12-28: Version 1.2.5 build 11 (from 1.2.4 build 10; branch claude/1.2.5-keyword-release, pull request, NOT merged). Keyword release, no feature or design changes: only app.json (version 1.2.5, ios.buildNumber 11) and this file. The store listings for it (ten listings where there were three) are entered in App Store Connect, not here.
  - This build is to be made on Brian's Mac, not in Expo's cloud: `eas build --platform ios --local` with Xcode 26.6, from a fresh clone of this branch, then `eas submit`. When the pull request is merged after that, the merge commit message must carry `[eas skip]`, or the EAS workflow builds number 11 a second time and the upload fails.
  - Noticed, not changed (simulator sweep, Dec 27): a line typed on Today and not saved is lost when another tab is tapped (the page is thrown away on each tab change, App.tsx); AUDIT.md number 2 is the same loss with the Face ID lock. A free user can still type in Search after closing the upgrade page, and nothing happens. The reminder switch goes back to off without saying why when notifications are refused.
  - Checked: npx tsc --noEmit passes with no errors. The repo has no unit tests.

- 2026-11-03: Website only, no app build (app.json still 1.2.4 build 10). Support address on the website changed from the personal Gmail to bkdigitalleads@gmail.com in docs/index.html, docs/privacy.html. App source, app.json and store/ untouched; the in-app support address changes in the next release.
  - Checked: .eas/workflows/deploy.yml only runs on pushes to main that touch app.json, eas.json, package*.json, App.tsx, index.ts, src/ or assets/, so this commit (website files and NOTES.md only) starts no EAS build or submit. git grep shows no brianwkershner left in the changed files.
- 2026-10-17: Version 1.2.4, build 10. Fixed AUDIT findings 1 and 3.
  - Finding 1 (Today kept yesterday's date after resume): Today now reloads when the app becomes active on a new local day. Save also checks the day first; if midnight passed while the screen was open, it reloads for the new day instead of writing to yesterday, and keeps the unsaved text in the box (when today has no entry yet) so the user can tap Save again. Why: resuming a suspended app could overwrite yesterday's line or file today's line under yesterday.
  - Finding 3 (Pro only checked at launch): state.tsx registers a RevenueCat CustomerInfo update listener after setup, and refreshes Pro whenever the app returns to the foreground. The foreground refresh keeps the current Pro value if the lookup fails (for example offline), so a paying user never loses Pro on resume. purchases.ts, the `pro` entitlement and product ids are unchanged. Why: offer code redemptions, Ask to Buy approvals, late purchase confirmations and lapsed trials were missed until a relaunch.
  - Checked: `npm ci`, `npx tsc --noEmit` (no errors). Still to check on device via TestFlight: leave the app on Today overnight and resume; redeem or restore and switch back.
- 2026-10-15: Added CLAUDE.md, AUDIT.md (read-only bug check from Cowork) and this log. No app code changed. Live version 1.2.3 build 9.

## Noticed, not changed

- Today: if midnight passes while the Today screen stays open in the foreground, the date header stays on the old day until the next save or resume. Save is protected, so no data is at risk.
- state.tsx launch check: `getIsPro()` returns false on any error, so a lookup failure at launch shows Pro as locked until the listener or the next foreground refresh corrects it. RevenueCat normally answers from its cache, so this should be rare. Left alone because purchases.ts logic is off limits without Brian asking.
