# Creator Booth — Android app (v1.4.2)

**Note (5 Dec 2026):** app 1.8.8 (chat waits 9 s for the data bank). Admin 2.2.1 and 2.2.2: the chat's "today's games" answer is built faster and lists every fixture (server side, web repo).

**Note (3 Dec 2026):** no app change. Admin 2.2.0: a morning check moves matches played on another day than the schedule (server side, web repo). App stays at 1.8.6.

**Note (2 Dec 2026):** no app change. Admin 2.1.9: broken accents repaired, match card shows fresh absentees (server side, web repo). App stays at 1.8.6.

**Note (1 Dec 2026, midday):** no app change. Admin 2.1.8: restored the Absentees action, try-anyway button (server side, web repo). App stays at 1.8.6.

**Note (1 Dec 2026, morning):** no app change. Admin 2.1.7: delayed test alert button (server side, web repo). App stays at 1.8.6.

**Note (1 Dec 2026):** no app change. Admin 2.1.6: alerts for the CB Admin app (Firebase), calmer Log (server side, web repo). App stays at 1.8.6.

**Note (30 Nov 2026, midnight):** no app change. Admin 2.1.5: alerts go to the installed CB Admin app; absentees saved automatically; request-waste fixes (server side, web repo). App stays at 1.8.6.

**Note (30 Nov 2026, late night):** no app change. Admin 2.1.3: match card venue fix (server side, web repo). App stays at 1.8.5.

**Note (30 Nov 2026, late night):** no app change. Admin 2.1.2: Absentees check on the match card (server side, web repo). App stays at 1.8.5.

**Note (30 Nov 2026, night):** no app change. Admin 2.1.1: test-notification button on Overview (server side, web repo). App stays at 1.8.5.

**Note (30 Nov 2026):** no app change. Admin 2.1.0: Matches tab shows a match card and can fetch one match's details now (server side, web repo). App stays at 1.8.5.

**Note (29 Nov 2026, evening):** no app change. Admin 2.0.9: guessed-date matches hidden from Gaps and Overview; Al-Faisaly coach change recorded (server side, web repo). App stays at 1.8.5.

**Note (29 Nov 2026):** no app change. Admin 2.0.8: Gaps no longer counts matches whose date is only a schedule guess (server side, web repo). App stays at 1.8.5.

**Note (28 Nov 2026, evening):** no app change. Admin 2.0.7: the Admin lock waits 3 minutes while a file is being chosen (server side, web repo). App stays at 1.8.5.

**Note (28 Nov 2026, afternoon):** no app change. Admin 2.0.6: match-details import preview checks names, coach, score and cards before saving (server side, web repo). App stays at 1.8.5.

**Note (28 Nov 2026, later):** no app change. Admin 2.0.5: outgoing coaches no longer flagged, Same person button, Champions League results from football-data.org (server side, web repo). App stays at 1.8.5.

**Note (28 Nov 2026):** no app change. Admin 2.0.4 sends a phone alert when API-Football refuses our requests (server side, web repo). App stays at 1.8.5.

**Note (24 Nov 2026, night):** no app change. Admin merge-everywhere fix for names that differ only by a prefix (server side, web repo). App stays at 1.8.3.

**Note (24 Nov 2026, evening):** no app change. Admin coach history fix and four outgoing coaches recorded (server side, web repo). App stays at 1.8.3.

**Note (24 Nov 2026, later):** no app change. Admin 2.0.0 keeps replaced coaches in the coach history and treats nicknames as spelling variants (server side, web repo). App stays at 1.8.3.

**Note (24 Nov 2026):** no app change. Admin 1.9.9 fixes club and coach name mix-ups in the Admin Coach check and adds name merging (server side, web repo). App stays at 1.8.3.

**Note (23 Nov 2026, later):** no app change. Admin 1.9.8 improves the coach list compare (server side, web repo). App stays at 1.8.3.

**Note (23 Nov 2026):** no app change. Admin 1.9.7 adds a Coach check on the Admin Overview page (server side, web repo). App stays at 1.8.3.

**Note (21 Nov 2026):** no app change. The fixes for wrong coach names and the finished-match card are on the server (web repo, Admin 1.9.6); the app picks them up without an update. App stays at 1.7.30.

A native shell around the same web app as creator-boot.vercel.app. The web files are bundled
inside the app, so it opens instantly and starts offline. Chats, AI and sign-in still go to the
live backend (Supabase + the Vercel API), exactly like the website.

**Updates:** every push to `main` builds the app and publishes `creator-booth.apk`, `bundle.zip` (the web files) and
`version.json` to the release "latest". Installed apps read `version.json`. When it names a newer version, the app opens an
**Update available** sheet: **Update now** downloads the web files and restarts; if that fails (or the release needs a new
app file) the sheet shows **Download update**, which opens the APK. Settings -> App updates shows the last check and any error.
Only native changes (a new plugin, permission or icon) need the APK: raise `minApkVersion` in `package.json` for such a release.

**Important, once:** the update notice itself arrives inside the app, so a phone whose old updater was not working cannot receive it
by itself. Install the APK from the v1.3.4 build ONCE (Releases -> Creator Booth (latest) -> creator-booth.apk, or `/download` on the
website). It installs over the existing app and keeps your login and chats. From then on the notice works.

## 1.8.8 — Chat waits longer for the data bank

- The chat now waits up to 9 s (was 6 s) for the data bank before answering without it. Web files update over the air, no new APK needed.

## 1.8.7 — Match screen: injured and suspended players under the line-ups

- The match screen's Line-up tab now shows an "Injured and suspended players" card under the bench: one column per club, with a red cross (injured), red card (suspended) or amber ? (doubtful), the player and the reason. Read from the absentees the data bank already saves with each match; "Nobody was listed" is shown when the list was asked and came back empty, and nothing is shown when it was never asked. Return dates are not part of the data. Web files update over the air, no new APK needed.

## 1.8.6 — Admin alerts open the Admin page

- **Tapping an admin alert (for example "API-Football is failing") now opens the Admin page** instead of the chat screen. After you unlock Admin it goes straight to the Log. Web update only (the push and browser plugins are already in APK 1.4.4+), so no new APK is needed.

## 1.8.5 — Page address spelled Creator Booth for Google

- Page address metadata now uses `creator-booth.vercel.app` (the app itself still calls the old `creator-boot.vercel.app` for data, which keeps working).
- **Owner steps (Google Search Console), for the new address `https://creator-booth.vercel.app/`:** 1) Add property -> URL prefix -> that address -> verify with the HTML file already on the site (`google2e20e9a7c27dd296.html`). 2) Sitemaps -> add `sitemap.xml` (it now lists the league and club pages). 3) URL Inspection -> the home address, `/football` and `/football/premier-league-table` -> Request indexing. 4) After a week or two search `site:creator-booth.vercel.app`.

## 1.8.4 — Search box: clubs, players, coaches and football questions answered from our own data

- **Search box** (magnifier icon in the top bar). Clubs, players, coaches and football questions are answered from our own data (`/api/bank?mode=quick`), with no AI and no API-Football request. Tap a result to open the club, player or match screen; "Ask Creator Booth" sends the question to the chat. Uses the Android back button like the other screens.
- Google: WebSite data and a `<noscript>` description added to the page (the same `index.html`).
- **Owner steps for Google (cannot be done from code):** 1) In Google Search Console open the property for https://creator-boot.vercel.app/ and check it says Verified (the file `google2e20e9a7c27dd296.html` is on the site). 2) Sitemaps -> add `sitemap.xml` and check it says Success. 3) URL Inspection -> paste the home address -> Request indexing. 4) Check later with the search `site:creator-boot.vercel.app`.

## 1.8.3 — Matches without a confirmed date show their matchday ('Matchday 14 · date to be announced') instead of a date

- A match with no confirmed date (status `postponed`, or a schedule-guess date with no kick-off) is shown by its **matchday**, e.g. "Matchday 14 · Date to be announced", on the chat card, the match screen (Round / Date rows) and in the data given to the AI (`dateUnknown`, `roundLabel` in `lib/bank-context.js`). Postponed matches are now listed in a club's chat data ("postponed, no new date announced yet").
- 9 Saudi Pro League matchday-14 matches set to `postponed` on 22 Nov 2026 (see Admin 1.9.5 notes). When the league announces dates and API-Football lists them, the daily sync is expected to move them; if not, set the date by hand.

## 1.8.2 — Match screen: 'Highest rated player' is now 'MVP' with the player's photo (initials while it loads)

- Match screen: the "Highest rated player" card is now **MVP**, with the player's round photo (API-Football image from the line-up id; initials show while it loads or if there is no photo) and the rating on the right.
- Coach check list for the 58 mismatching coaches: postponed by the owner to Monday so the busy-day API credits are not used.

## 1.8.1 — Match events: no 'yellow/red' text under cards; players going off are shown in red

- Match events: the word "yellow"/"red" under a card is removed (the coloured card icon says it); the player going off (▼) is red, so it no longer looks like the grey assist line.

## 1.8.0 — Match screen: one timeline of goals (assist by), cards and substitutions (in and out) with Half-time and Full time divider lines

- The match screen's "Goals and cards" block is now **Match events**: goals (with "assist by"), cards and substitutions (▲ in, ▼ out, with minute) in one timeline, with a **Half-time · score** line after the first half and a **Full time · score** line at the end. The separate collapsed Substitutions box is gone.
- Needs the new app file (web updates reach the app through the bundle; the installed app updates via the Update sheet).

## v1.6.6 - update sheet goes straight to the file download

The quick update failed on the phone every time, so the update sheet now shows one button, Download update, which opens the APK. `OTA_ENABLED` in `www/index.html` turns the quick update back on. Install this APK once; the phone cannot receive it over the air.

## v1.6.5 - web update: competitions, logos, colours, analysis answers

Competition cards and screens for the Champions League and the leagues, own league logos (bundled in `www/logos`), per-league brand colours, Champions League match data, and chat answers built from form, table and head-to-head instead of reputation. Delivered over the air; no new APK.

## v1.6.4 - web update: Lineup tab on one shared pitch

The Lineup tab shows both teams on one pitch (home on top, away at the bottom) with the two coaches opposite each other and the substitutes and bench in two columns. Delivered over the air; no new APK needed.

## v1.6.3 - web update (no change inside the app)

Server-side: squads from API-Football. Version raised so both repos stay in step.

## v1.6.2 - web update (no change inside the app)

Admin: in-place updates, tab memory, easier sign-in. Version raised so both repos stay in step.

## v1.6.1 - web update (no change inside the app)

Admin: duplicate-club "Needs checking" list. Version raised so both repos stay in step.

## v1.6.0 - match screen shows "Entered by hand"

Small addition to the match facts (hand-entered details are labelled). Admin gained the by-hand match details import. Version raised so both repos stay in step.

## v1.5.9 - web update (no change inside the app)

Server-side fix for the transfers job. Version raised so both repos stay in step.

## v1.5.8 - web update (no change inside the app)

Admin: Change date on the Gaps list. Version raised so both repos stay in step.

## v1.5.7 - web update (no change inside the app)

Server-side: daily API-Football transfers job (spare requests only). Version raised so both repos stay in step.

## v1.5.6 - web update (no change inside the app)

Server-side fixes for fixture dates and API requests on the website; version raised so both repos stay in step.

## v1.5.5 - web update (no change inside the app)

Admin/data change on the website; version raised so both repos stay in step.

## v1.5.4 - web update (no change inside the app)

Admin-only change on the website; version raised so both repos stay in step.

## v1.5.3 - web update (no change inside the app)

The website gained an admin tab for Transfermarkt player profiles and "may have left" flags. The app's web files are the same as the website's; nothing changes on screen yet. Version raised so both repos stay in step.

## v1.5.2 - web update (daily data sync now 02:00 Nigerian time)

Server-side timing change only; nothing visible in the app.

## v1.5.1 - download fixes (web update)

The update files bucket in Supabase was private, so the quick update and the download link always used GitHub. It is public now. The website's "Get the app" box also works when Chrome is in "Desktop site" mode.

## v1.5.0 - match screen (web update, no new APK)

Tap the fixture card under a chat answer to open the match screen: Facts, Lineup, Table, Stats and Play-offs. The table highlights both clubs and colours qualification and relegation places. Tabs with nothing to show say "No data available". Line-ups and statistics are collected once after full time (1 API credit per match) and saved. Arrives over the air like every web update; the installed APK keeps working and does not need replacing. The Android back button closes the screen.

## v1.4.7 - web update (results checked after each match), no new APK

## v1.4.6 - web update (player import fix), no new APK

## v1.4.5 - fixture card (web update, no new APK)

Delivered over the air. Nothing to install.

## v1.4.4 - push notifications (NEW APK REQUIRED)

- Adds `@capacitor/push-notifications`, the notification permission, and a build step that writes `android/app/google-services.json` from the GitHub secret **`GOOGLE_SERVICES_JSON`**. The build stops with a clear error if the secret is missing or is for a different package than `com.creatorbooth.app`.
- Install the APK from Releases (Creator Booth (latest) -> creator-booth.apk, or `/download`) ONCE; it installs over the old app and keeps login and chats. Allow notifications when asked.
- `minApkVersion` stays 1.3.0 so older app files keep receiving web updates (they just have no push).

## v1.4.3 - Script Studio plan/Start and background script jobs

Web update delivered over the air; no new APK needed. Real push notifications (app closed) arrive in a later release and will need a new APK.

## v1.4.2 - chats ordered by last use, orange loading logo

- The chat list is sorted by when a chat was last used (message sent, edited or regenerated), so the app opens the chat you used last.
- The loading logo on launch is orange instead of white.
- Mode chips (Script, Match analysis, …) replace editable starter text; the chat now receives coach, squad and form facts from the data bank.
- Web-only changes: this release is delivered to installed apps as a small over-the-air update (no new APK needed). Run `4-chats-last-used.sql` in Supabase once.

## v1.3.8 — updates from Supabase Storage (needs a one-time setup)

Why: on some phones the update download from GitHub fails or crawls (version check worked, file download did not). Now the build also uploads the update files to a public Supabase bucket, which the app already reaches. The app uses whichever host has the newest version and falls back to the other.

One-time setup (about 5 minutes):
1. Supabase -> Storage -> New bucket -> name exactly `app-updates` -> turn **Public bucket** ON -> Create.
2. GitHub -> this app repo -> Settings -> Secrets and variables -> Actions -> New repository secret. Add `SUPABASE_URL` = `https://krmjvfemsufduqdofuqy.supabase.co` and `SUPABASE_SERVICE_KEY` = the secret/service key (the same one used in Vercel).
3. Upload this folder's files to the app repo and wait for the green build. In the build log, the step "Upload update files to Supabase Storage" should print `upload ... -> HTTP 200` three times. If it prints a warning, the secrets or bucket are missing; the build still succeeds and updates fall back to GitHub.
4. Install the new APK once (older app versions only know the GitHub path). After that, updates download from Supabase.

No native change: `minApkVersion` stays `1.3.0`.

## v1.3.6 — web only

Gemini 2.5 is the main AI; Groq live research is gone (retired by Groq); the chat now reads our data bank. The admin page (`admin.html`) is website-only and is not copied into the app (`prepare-www` bundles `index.html` only). No native change: `minApkVersion` stays `1.3.0`. Details are in the website README.

## v1.3.5 — web only

The "no live web search" note shows why research failed. No native change, so the v1.3.4 app file is fine; the update notice delivers this.

## v1.3.4 — update notice, honest research (web + this repo)

- New update sheet and **Settings -> App updates** (see "Updates" above). The check compares the app's own version number
  (`APP_VERSION`) with `version.json`, so it no longer depends on GitHub's run counter. `version.json` now carries `web` and `minApk`.
- The build warns (yellow annotation) if the app-file version was not stamped into `build.gradle`.
- Web side: debated topics always get the multi-search research model; a no-search answer that "corrects" the person is not shown.
  Details are in the website README.
- No native change in this release: `minApkVersion` stays `1.3.0`.

## What changed in v1.3

- **One native change:** the status bar plugin (`@capacitor/status-bar`). Installed apps need ONE new APK for the
  status bar to match the app colour; everything else in v1.3 arrives as a normal web update.
- Appearance setting (System / Light / Dark), short/deep reply toggle, offline-first chat loading,
  profile name + Google photo in the sidebar, no auto-scroll while a reply types out, new thinking animation.

## v1.2.5 — header under the status bar (fix)

The StatusBar plugin draws the app under the phone's status bar by default, which hid the top of the header.
Fixed two ways: the web code now turns that off at startup (arrives as a normal in-app update), and
`capacitor.config.json` sets it off natively (needs the new APK, once). Android 15+ phones are handled by
`adjustMarginsForEdgeToEdge: "auto"`.

## v1.2.6 — web only

Search tags and website-only visitor counts were added to `index.html`. The visitor-count script never runs in the
app (its address is https://localhost). No new APK needed.

## v1.3.3 — thinking leak fixed, richer research, Debate mode (web only)

- The model's own working-out ("The user's request appears to be...") no longer shows in answers. Extra text
  parts that look like planning are dropped, thought parts are ignored, and parts are never glued together.
- Live research now covers facts AND what pundits, players, fans and media are saying (who said what, where),
  the main camps, rumours/theories and what is unverified. It knows the earlier question for context and keeps
  look-alike events apart (e.g. a farewell match versus a final).
- Deep reply setting and Debate mode use the multi-search research model (groq/compound), falling back to
  groq/compound-mini. Short uses the fast one.
- New **Debate** mode (tap the mode pill): theories, hidden stories, who is saying what, and content angles.
  Claims are labelled confirmed / reported / speculation.

## v1.3.2 — honest reason when Gemini fails (web only)

When the search request is refused and the plain request ALSO fails, the orange note now shows the plain request's
reason (for example "Gemini busy" or "Gemini request limit reached") instead of the search refusal.

## v1.3.1 — loading screen and sturdier search (web + Vercel)

- A black loading screen with the animated logo now covers the app until the last chat is ready, so the empty
  "New chat" screen no longer flashes first. It disappears by itself after at most 5 seconds.
- If Gemini cannot answer at all (limit reached), the app now does the live web research FIRST and then lets the
  backup AI write the answer with it, instead of answering with no search.
- The Gemini proxy also moves to the next model in `GEMINI_MODEL` when a model's own free quota is used up.

## v1.3.0 — live web research (web + Vercel)

- If Gemini's own search is refused (common on free keys), the app asks Groq's search model to research the
  question, then writes the answer with that research and its sources. Remembered for 3 hours. Short chit-chat
  skips it. If research fails, the answer carries an honest "No live web search this time" note.
- Football proxy fixed (it was losing the endpoint name and API-Football answered "NOT AUTORIZED"); only the
  endpoints the app uses are allowed.
- Gemini proxy accepts a list of models (`GEMINI_MODEL=a,b,c`) and moves to the next one if a model is gone or busy.
- Web update only: no new APK needed.

## v1.2.9 — honest backup AI (web only)

When the backup AI answers (no web search), it is now told it cannot confirm recent events, so it no longer says
things like "that final never happened". It says it cannot verify and suggests trying again.

## v1.2.8 — Gemini model change (web + Vercel)

`gemini-2.5-flash` is being shut down by Google on 16 Oct 2026. The website's `/api/gemini` now uses `gemini-3.5-flash`
(set `GEMINI_MODEL` in Vercel to change it without code). The "Backup AI used" note now says why Gemini failed.
Needs a Vercel deploy of the website; the app uses the same endpoint, so no new APK.

## v1.2.7 — modes and fixes (web only)

- Real **Analysis / Banter** modes with a visible switcher on the composer. New chats always start in Analysis;
  each chat remembers its own mode on that device.
- Banter takes the profile's favourite club's side, and searches before joking.
- Club-name lookup and chat titles now use Groq first, so each message spends one Gemini request instead of two or three.
- AI requests time out instead of hanging; errors are plainer and stay on screen longer.
- No new APK needed.

## One-time setup

1. **Repo.** Create a new **public** GitHub repo (e.g. `creator-booth-app`) and upload the
   contents of this zip to its root (including the hidden `.github` folder). It must be public:
   download links for releases in private repos need a login.
2. **Keystore** (needs Java's `keytool`; install Temurin JDK 21 from adoptium.net):
   ```
   keytool -genkeypair -v -keystore release.keystore -alias creatorbooth -keyalg RSA -keysize 2048 -validity 10000
   ```
   Back up `release.keystore` and both passwords somewhere permanent. If you lose them you can
   never ship an update that installs over the existing app. Never commit the file.
3. **GitHub secrets** (repo → Settings → Secrets and variables → Actions):
   | Name | Value |
   |---|---|
   | `ANDROID_KEYSTORE_BASE64` | Linux/Mac: `base64 -w0 release.keystore` · Windows PowerShell: `[Convert]::ToBase64String([IO.File]::ReadAllBytes("release.keystore"))` |
   | `ANDROID_KEYSTORE_PASSWORD` | keystore password |
   | `ANDROID_KEY_ALIAS` | `creatorbooth` |
   | `ANDROID_KEY_PASSWORD` | key password |
4. **Supabase → Authentication → URL Configuration → Redirect URLs.** Keep your existing entries and add:
   ```
   https://localhost/**
   com.creatorbooth.app://**
   ```
5. **Build.** Actions tab → *Build Android APK* → *Run workflow*. First run takes several minutes.
   The result is a release named `latest` with three files:
   - `creator-booth.apk` — the install file
   - `bundle.zip` + `version.json` — what installed apps download to update themselves

   Your permanent download link (put it on the website):
   ```
   https://github.com/<username>/<repo>/releases/download/latest/creator-booth.apk
   ```

## Shipping an update later

Copy the new website `index.html` over `www/index.html` (leave the other files), commit and push to
`main`. The workflow rebuilds automatically. Installed apps pick up the new web files the next time
they are opened; new downloads of the APK get them too. You don't change anything else.

If you change anything native (`package.json` plugins, `assets/` icons, `capacitor.config.json`,
`scripts/patch-android.mjs`), also tell users to install the new APK.

## Version numbers

Count like an odometer. Each release raises the **last** number by one. When the last number would pass 9, it goes back to 0 and the **middle** number goes up by one. When the middle number would pass 9, it goes back to 0 and the **first** number goes up by one.

1.3.3 → 1.3.4 → 1.3.5 → 1.3.1 … 1.9.9 → **2.0.0**

Change it in `package.json` and in `APP_VERSION` in `index.html`. The Android version name is read from `package.json`; the build number (version code) is added automatically on every build.

## What's in here

- `www/` — copy of the website (the build script patches it inside the build only)
- `assets/` — logo files; icons and splash screens are generated from them
- `scripts/prepare-www.mjs` — bundles Supabase + native plugins locally, stamps the build number
- `scripts/patch-android.mjs` — registers the `com.creatorbooth.app://` sign-in return link
- `.github/workflows/build-android.yml` — builds, signs and publishes everything

## Not on the Play Store

Android shows an "unverified developer" warning for any app installed outside the Play Store.
Suggested wording for the download page: *"This app isn't on the Play Store yet, so Android may
warn that it's from an unverified developer. That's expected. Tap Install anyway."*

## Known limits

- Built and tested here: the web logic, the build scripts and every build step up to Gradle. Not
  tested here (no Android SDK/device): the Gradle build itself, Google/email return into the app,
  and the real download of an update. Test those on a phone after the first build.
- Update checks use GitHub's release download URL; updates need internet, the app works without it.
- The update plugin's usage stats are switched off (`statsUrl` is empty in `capacitor.config.json`).

## 1.6.7
Player card (tap a name on a competition's stats tab) with season totals, match list and the Creator Booth rating, plus a Rating list. Install the APK once: quick update is off.

## 1.6.8
Sends the login token and a per-message id with every AI call; a guest who used the 3 free messages sees the sign-in screen. Install this APK before AI_GUARD is switched to enforce on the server.

## 1.6.9
Fixes the app not responding (a syntax error in the chat instructions since 1.6.5). Install this APK; skip 1.6.8.

## 1.6.10
Club crests next to club names (table, fixtures, club stats); an "Incomplete" note on the player lists showing how many played matches they cover.

## 1.6.11
Top scorers now show full-season totals from football-data.org (games and penalties under each name).

## 1.7.2
Top scorers now land on the right club (Barcelona fix), the "Incomplete" banner is removed, and a scorer's card shows the football-data.org season total. Web content only; no new APK is needed beyond the usual rebuild.

## 1.7.3
Quick (web-files-only) update switched back on for testing. Install this APK once; the next update tests the quick path.

## 1.7.4
New player card (photo, rating ring, form, colours), a table head-to-head note, and a fix that queues missed matches for line-ups. Web files only.

## 1.7.5
Player cards show age, nationality and birth date from the stored squads. Web files only.

## 1.7.6
Admin tool to fill missing birth dates and nationality from football-data.org. Web files only.

## 1.7.7
Overwrite / preview / fill modes for the football-data.org player-details tool. Web files only.

## 1.7.8
Fill gaps is the default for the football-data.org player tool; Korea spelling fix. Web files only.

## 1.7.9
Player-details preview lists up to 80 conflicts per league. Web files only.

## 1.7.10
The conflict preview is saved to Supabase. Web files only.

## Data note 2026-11-09
Player data clean-up (conflicts resolved, duplicate clubs merged, gaps filled). No app change.

## 1.7.11
The player tool saves the players it could not match. Web files only.

## 1.7.12 — line-up screen redone (FotMob style), club crests on the match screen
- Line-up: no green pitch any more (dark neutral pitch). Each player is a round photo from API-Football (`media.api-sports.io/football/players/<id>.png`); with no id, or if the photo fails to load, a blank portrait stays.
- A rating shows only for players who played (rating above 0 and minutes not 0). Unused substitutes show none.
- Substitutions: red arrow + minute = subbed off, green arrow + minute = subbed on (minutes from the match events, e.g. 90+1). A legend under the line-up explains the icons.
- Bench is one grid like FotMob: players who came on first, then the unused ones, each with shirt number and position.
- Club crests: `lib/crests.js` finds a club's API-Football id by exact name, then `bank_aliases`, then its distinctive words ("Leipzig" finds "RB Leipzig"). Used by the competition screen and the match screen (head and line-up bars); a letter badge stays when no id is known.
- Clubs with no crest yet are mostly European-cup clubs from outside our five leagues (about 80). Their ids arrive when their fixtures are fetched from API-Football.
- Tests: `tests/crests.test.mjs`, `tests/lineup-ui.test.mjs`.

## 1.7.13 — update failures now explain themselves
- Settings > App updates now shows a **Detail** line after a failed update: every field the phone's updater returned (name, code, message, status, data) plus the `downloadFailed` event if one fired.
- The connection test now also downloads the real `bundle.zip` with the phone's own HTTP and reports status, size and time. If that works but the update still fails, the updater itself is the problem; if it fails, the phone's network is.
- Server side was checked on 2026-11-10: the release has `bundle.zip` (valid zip, `index.html` at the top) and `version.json`; the download works.
- To see the new lines: install the APK of this version once, then press the update button and open Settings > App updates.

## Test: upcoming Champions League matches from StrikerAPI

`striker-test.html` has a new button "Test: does it give upcoming matches? (2 credits)" (admin action `striker-bulk`, step `upcoming`, `lib/striker.js`). It asks StrikerAPI's list for status `scheduled`, shows how many matches come back, the dates and a sample, and saves nothing (so it cannot replace the saved season list). If matches come back, a later step can put them into the app as upcoming fixtures. Test: `tests/striker-upcoming.test.mjs`.

## Admin 1.9.4 (server only) — export players with missing data

Server change in the web/API repo, no app change (APP_VERSION stays 1.7.29, `www/index.html` unchanged). Admin → Players has a new "Export players with missing data (CSV)" button: one row per player that lacks nationality, birth date, shirt number, position, transfer history or market value, with a column saying what is missing.

## Admin 1.9.3 (server only) — export players & coaches

Server change in the web/API repo, no app change (APP_VERSION stays 1.7.29, `www/index.html` unchanged). Admin → Players has a new "Export players & coaches (CSV)" button: name, role (Player/Coach), club, league and season for everything in the data bank.

## Admin 1.9.2 (server only) — coverage watch

Server change in the web/API repo, no app change (APP_VERSION stays 1.7.29, `www/index.html` unchanged). The admin Overview now has a "Coverage watch" banner: finished matches without details and due matches without a result, with the hours left before API-Football's free window (yesterday to tomorrow) closes for them. The 20-minute job logs a `coverage-watch` line when something is closing or past the window, and asks the oldest day first. No API requests are spent on the watch.

## Release rule — version numbers and README are now automatic

- **Version numbers.** The last number only goes 0-9; after 9 it carries (`1.7.9` -> `1.8.0`, `1.9.9` -> `2.0.0`). `node tools/bump-version.mjs app "what changed"` raises `APP_VERSION` in `index.html`, updates `../creator-booth-app` (`package.json` and the `www/index.html` copy) and adds the README heading in both repos; `... admin "what changed"` does the same for `ADMIN_VERSION` in `admin.html`. The current `1.7.30` is above 9, so the next app bump gives `1.8.0`.
- **Pre-commit hook (`tools/hooks/pre-commit`).** If `index.html` or `admin.html` is committed without a new version, the hook bumps it. Any commit that changes code without changing `README.md` is refused, so the README cannot be forgotten.
- **Once per fresh clone:** `sh tools/install-hooks.sh` (sets `core.hooksPath`). Git does not copy hooks by itself, so a new session must run it before the first commit.
- Limits: the hook cannot commit the app repo for you; it only updates its files. Tests: `tests/version.test.mjs`.

## 1.7.30 — fix: edit-message box froze after a long-press (Send, Cancel and copy/cut did nothing)

- **Symptom.** After editing a message, the text box accepted typing but Send, Cancel and the phone's copy/cut pop-up did nothing.
- **Cause.** Opening the long-press menu sets a flag (`lpFired`) that makes the next touch-end cancel the tap that would follow a long-press. The flag was only cleared by the next touch on a message bubble, and touches inside the edit box returned early before clearing it, so every tap in the edit box (buttons, selection handles) was cancelled.
- **Fix.** Every new touch clears the flag first; touch-end never cancels taps inside the edit box, buttons, links or inputs, and always clears the flag; opening the edit box clears it too. Test: `tests/longpress-edit.test.mjs`. Not verified on a real phone: the cause was found by reading the code and matches the symptoms; please test editing a message.
- Version 1.7.30 (`APP_VERSION`, `package.json`); `www/index.html` is an exact copy. The Android app needs a new build to get it; the web version updates with the deployment.

## 1.7.29 (server) — bulk match files in Admin > Match details
- Admin > Match details has a new **Choose a ZIP or JSON files** button: pick one ZIP of match-JSON files (read in the browser with JSZip 3.10.1 from cdnjs, loaded only when a ZIP is chosen) or several JSON files, every match is checked first (ready / kept as is / problems), then **Save all checked files** saves them in groups of 30 through the same `importDetails` action (so the same rules: API-Football details are kept unless "replace API details" is ticked).
- `tools/convert_to_match_json.py` turns match page-data files, downloaded once in a while by hand in Colab, into our own match JSON (events with minutes, assists, cards, substitutions, statistics, line-ups with formation, coach, shirt numbers, `grid`, ratings, minutes, referee, stadium). Own goals are filed under the side the goal counts for. A match page that is not the match asked for (same two teams, another fixture) is skipped by the Colab script and the converter. Nothing from that source is kept except our own match JSON; it is a manual, occasional fill, not a data source.
- Aliases added for the club names these files use (AGF, FC København, Jagiellonia Białystok, NK Celje, Sparta Prague).
- Found on the way: the bank has duplicate rows for a few matches (UCL Leipzig / RB Leipzig v Man City; UECL Midtjylland v Sint-Truidense / St. Truiden; UEL Rennes v Olympiacos twice and Celta / Celta Vigo v Union SG). That is why we hold 73/74/55 matches where the source has 72/72/54. To merge later.

## 1.7.29 (server) — retry missing line-ups (Highlightly)
- 9 matches saved from Highlightly in La Liga, Ligue 1 and Serie A have events but no line-ups: Highlightly's own answer had empty line-ups when they were fetched (formation "Unknown"). Nothing else in our stack has line-ups for those August dates (API-Football's free plan only reaches a few days around today; StrikerAPI is Champions League only).
- New Highlightly page button **Retry missing line-ups** (`highlightly-sync` step `lineups`, `hlRefetchLineups`): asks only `/lineups/{id}` again (1 request each, up to 12 a press, inside the daily cap) and saves when both teams have 9+ starters; otherwise nothing changes and the match is counted as still empty.
- The 3 goals-differ matches (Villa–Arsenal, Rennes–Le Mans, Levante–Athletic) are applied by the existing "Fetch 15 matches now" button (it re-converts from saved data first, no requests); they have no line-up data at Highlightly at all.
- **Timeout fix (60 s):** the first versions of the re-apply and line-up retry read every saved match one by one (hundreds of queries) and timed out on Vercel. They now do one query per league for matches and details, and read a raw Highlightly answer only for a match that needs it (`store.strikerRowFor`).
- Highlightly page: the "Retry missing line-ups" result was wiped by the page reload that follows it (looked like "it just loads"). The result text is now shown after the reload and stays.
- Test: `tests/highlightly.test.mjs`.

## 1.7.29 (server) — `get_events` answers are converted
- The `get_events` answer is the whole play-by-play in ONE answer (e.g. 83 events, `next_offset` null): goals carry `is_goal`, cards, substitutions, VAR decisions, shots. `importStriker` now prefers it (`store.strikerEvents()`) over `key_events`, keeping goals, cards and substitutions only.
- Still never guessed: events are saved only when the goals add up to the final score; a game with an own goal is left without events (the answer does not say which side an own goal is filed under).
- StrikerAPI credits: real balance 120 of 500 (refills to 500 on 3 December); the earlier "about 470" came from an old header. 3 games were fetched (30 credits); with the 60-credit reserve 6 more can be fetched now, 29 more after the refill.
- Test: `tests/striker-import.test.mjs`.

## 1.7.29 (server) — full goal lists for the Champions League games StrikerAPI left short
- New StrikerAPI test-page button "Fetch full goal lists" (`striker-bulk` step `events`): asks `get_events` (10 credits) only for saved games whose `key_events` goals do not add up to the score, 3 per press, never below the 60-credit reserve, each game once. Answers are saved raw in `striker_results` (tool `get_events`).
- The converter for the `get_events` answer is written after the first saved answer is inspected (its shape is not documented here), so nothing is guessed.
- Test: `tests/striker.test.mjs`.

## 1.7.29 (server) — Champions League events from the StrikerAPI answers we already saved
- Correction to an old note: StrikerAPI's `get_game` answer DOES carry `key_events` (goals with minute and assist, penalty/own-goal flags, cards, substitutions). `lib/striker-import.js` `eventsFromKey()` now converts them, no extra credits.
- But `key_events` is only a subset: in our 63 saved games the goals add up to the final score in 25 only. A game's events are saved only when the goals add up (nothing guessed); the other 38 keep line-ups and stats but no event list. Filling them needs `get_events` (10 credits a game).
- To apply: StrikerAPI test page, "import" button again (it re-saves StrikerAPI-sourced details only, never other sources).
- Test: `tests/striker-import.test.mjs`.

## 1.7.29 (server fixes) — coach-watch error, goals-differ matches
- **Log error fixed** ("null value in column club of bank_coach_watch"): the coach watch saved "last checked" as a partial upsert, which Postgres rejects before it reaches the conflict. Partial updates are now PATCHed. Before the fix the watch could not record that it had checked Manchester United, so it spent 1 request every 10 minutes (about 50 wasted today).
- **Goals differ (Highlightly):** it lists a VAR-cancelled goal twice (a "VAR … Cancelled" row plus a nameless Goal). The nameless goal is now ignored when the same team has a cancelled row. Fixes Aston Villa 0-1 Arsenal and Rennes 3-2 Le Mans.
- Levante 3-1 Athletic: Highlightly lacks the 4th goal. Added by hand from a named report in `lib/data/goal-patches.js` (Karl Etta Eyong, stoppage time, minute marked approximate); only used when the source is short by exactly that goal.
- `hlReapply` re-converts saved raw answers with no requests. The Highlightly page's fetch buttons now send `reapply: true`.
- Tests added to `tests/highlightly.test.mjs`.

## 1.7.29 — player trophies, fetched only for players people open
- Opening a player card now shows a **Trophies** block: his club trophies grouped by club (like Messi's page in FotMob), with the count and the seasons of each.
- How it is worked out: his transfer history (`transfers?player=ID`, 1 request, only when somebody opens him; kept 60 days in `bank_player_career`) gives the clubs and dates; every club trophy we store (European + 7 domestic leagues) is credited for the seasons he was at that club at the end of the season (left in January = not credited; loans count for the loan club).
- Free-plan safety: at most `PLAYER_CAREER_DAILY_CAP` (default 25) player fetches a day, never below the 15-request reserve; over that the card says "queued". These requests also count in the coach daily cap.
- Limits (stated on the card): counted by seasons at the club, not games played; no national-team trophies and no personal awards yet; clubs outside our stored trophies show nothing.
- Files: `lib/player-trophies.js`, `lib/player-career.js`, `playerTransfersGetter` in `lib/apisports.js`, `GET /api/competition?trophiesof=<api id>`, table `bank_player_career`, test `tests/player-trophies.test.mjs`.

## 1.7.28 — coach chain (follow a vacancy down the line)

When a club loses its coach it goes on a WATCH list (table `bank_coach_watch`: Manchester United is on it now, since Carrick left on 12 Nov 2026). The cron checks each vacancy at most twice a day (1 API-Football request, `coachs?team=`). When a new coach shows up we:
1. record him (`bank_coach_spells`: start date and the club he came from, from his career in the same API answer);
2. if he came straight from another club or a national team (his last job ended no more than 90 days before the new one, or is still listed), that job is now vacant, so it goes on the watch list and the chain continues (Man United -> Chelsea -> Barcelona -> ...);
3. if he was a free agent (no job for more than 90 days, or no earlier job), the chain ends and the log says so.
Every move is written to the Log tab as `coach-watch`. The team screen shows "Joined <date> from <club>" under the current coach.
Also: every club's coach is re-checked every 14 days (at most 8 requests a day, none on busy match days) so a sacking nobody told us about is noticed; the same daily coach cap (`COACH_DAILY_CAP`, default 72) covers photos, watch and re-checks, and the 15-request reserve is kept. Rumours are not stored: only facts.

## 1.7.27 — domestic league titles on the Trophies tab

Added top-flight champions for England (1888-89 on), Spain (1928-29 on), Italy (1898 on), Germany (1902-03 on, the German championship, Bundesliga from 1963-64), France (1932-33 on), Saudi Arabia (1976-77 on), plus the MLS Cup (1996 on) and the MLS Supporters' Shield. 655 rows in `lib/data/domestic-trophies.js` with the source of each list.
Rules: wartime and abandoned seasons are left out; revoked titles are not counted (Italy 1926-27 and 2004-05; France 1992-93); the Spezia 1944 decoration is not counted; Italy 1921-22 lists both Novese (FIGC) and Pro Vercelli (CCI); Germany 1940-41 lists Rapid Wien, who were the German champions that year.
To load it: StrikerAPI test page > "Load league titles (no credits)" (admin action `trophies-seed`, safe to press again). No API-Football or StrikerAPI requests are used.
Totals checked against the known counts, for example Liverpool and Manchester United 20 each, Real Madrid 36 in LaLiga, Juventus 36, Bayern 35, PSG 14.

## 1.7.26 — Trophies tab (European club trophies)

New table `bank_club_trophies` (competition, season, club, runner-up, source) with every final of: European Cup / Champions League (1955-56 to 2025-26, 71), UEFA Cup / Europa League (1971-72 to 2025-26, 55), Conference League (2021-22 to 2025-26, 5) and the UEFA Super Cup (1972 to 2026, 52; not held 1974, 1981, 1985). Friendlies are not stored; the Inter-Cities Fairs Cup and the Cup Winners' Cup are not included.
Sources: Wikipedia lists (UEFA Cup/Europa League), a Champions League winners list up to 2022-23, RSSSF (Conference League, Super Cup), and news reports for the 2023-24 to 2025-26 Champions League finals (Real Madrid, PSG, PSG). Totals were checked against the known all-time counts (for example Real Madrid 15 Champions League titles, Sevilla 7 Europa League titles).
Team screen > Trophies: for each competition the number of wins and the seasons, newest first. A club name is matched through a small alias list (AC Milan/Milan, Inter Milan/Internazionale Milano, Olympiacos/Olympiakos, and so on). Domestic leagues and cups, and the player trophies, are the next step.

## 1.7.25 — coach history (nobody is erased when a coach leaves)

Before: `bank_coaches` kept one row per club and season, so a new coach overwrote the old name and nothing said when or why he left.
Now: a new table `bank_coach_spells` (club, coach, role, started_on, ended_on, end_reason, source). It is filled by:
- the sync: when the source shows a different coach for a club, the old coach's spell is closed (date = the day we noticed, reason says "exact date and reason not recorded yet") and the new coach's spell opens;
- the admin action `coach-spell` (club, name, league, started_on, ended_on, end_reason) which sets the real dates and reason and wins over the automatic note.
Already recorded by hand from news reports: Rúben Amorim (Manchester United, left 5 Jan 2026) and Michael Carrick (left 12 Nov 2026, the club cited a disappointing start to the season).
Team screen > Overview > Coach: shows the coach in charge, "Left <date> · <reason>" when the stored coach has left and no successor is listed yet, and a "Previous coaches" list.

## 1.7.24 — team screen: dates, last starting XI, boot icon

- Team > Matches: every row now shows the date (for example "Sat 21 Nov") with the competition, not only the time.
- Team > Overview: "Best XI by rating" became "Last starting XI". It uses the line-up and formation of the club's last match whose line-up we hold (formation worked out from the pitch grid when the source gives none). Each player shows the SEASON average rating, goals and assists, not that match's rating. If no line-up is stored yet it falls back to the best-rated players in a 4-3-3.
- Assists are now shown with a boot icon (like FotMob) instead of the letter A, on the pitch and in the legend.

## 1.7.23 — upcoming Champions League matches from StrikerAPI

On the StrikerAPI test page there is a new button "Save the upcoming matches (2 credits)". It asks StrikerAPI for the scheduled 2026 Champions League matches and adds the ones we do not hold as `scheduled` matches. Rules: only club names we already know (by name or alias) are used, an unknown name is listed and skipped, a match we already hold (same two clubs within 3 days) is left alone, and finished matches are never changed. Safe to press again.

## 1.7.22 — transfer sync paused

The transfer sync (the part of the 5-minute cron that asks API-Football for player transfers) is now OFF by default. Each run logs "transfers paused". To turn it back on, set the Vercel env var SYNC_TRANSFERS to `on` (you set the value yourself) and redeploy. Squads, coach photos and match syncs are not affected.

## 1.7.21 — stop the squad refresh, coach photos in two days

- **Squad refresh stopped:** the 5-minute scheduler made the old weekly squad refresh run all day (3 clubs per run, 39 requests in one morning), and it only compared the answer with the stored squad and kept the old one. `REFRESH_DAYS` is now 60. Clubs that were never fetched are still done; the saved squads (with player photo ids) stay.
- **Coach photos, split over two days (`lib/sync-coaches.js`):** 1 `coachs?team=` request per club that has no coach id yet (about 144 clubs). At most 72 requests a day (`COACH_DAILY_CAP`, half the clubs), 3 per run, never below 15 requests left, and nothing on match days (15 or more matches today and tomorrow). The result is stored in `bank_coaches.api_id` (0 means the API has no coach, so it is not asked again). Logged as `sync-coaches` in the Log tab; the due-check answer has a `coaches` line.
- Test: `tests/sync-coaches.test.mjs`.

## 1.7.20 — team screen polish

- **Squad photos for the whole squad:** the squad list now takes each player's photo id from the API-Football squad we already saved for the club (id + shirt + name), so no new API requests. Players it cannot match show initials.
- **No more duplicate players:** a player stored twice (abbreviated API name without a birth date, plus the full Transfermarkt name) is shown once, the complete one.
- **Coach photo:** the coach row and the Overview coach card show a photo when `bank_coaches.api_id` is known (new column). `compactCoach` now keeps the coach id, so each club's next squad refresh (1 coach request) stores it. Clubs without it show initials.
- **Initials circles** in the squad list were drawn too large when a photo failed to load; fixed.
- **Matches tab order:** results first (oldest to newest), upcoming below, and the tab opens at the next match; scroll up for results.
- **Champions League upcoming:** we hold no scheduled UCL fixtures (only the 73 finished ones; Europa and Conference League have theirs). API-Football's free plan refuses UCL 2026. A football-data.org fixture import for UCL is the proposed next step.

## 1.7.19 — team screen fix

The team screen failed with "Cannot read properties of undefined (reading 'toUpperCase')": a player known only from goal events (no line-up position) broke the position check in `lib/team-view.js`. Every stored squad player (4,497) has a position. A missing line-up position is now handled and filled from the stored squad list. Test added to `tests/team-view.test.mjs`. Server-only fix: it works without a new APK (version number bumped for the record).

## 1.7.18 — team screen

Tap a club (the crest or name at the top of a match, a row in any table, or a club in a competition) to open its team screen. Back returns to where you were.
- **Overview:** form, next match, last 5 results (oldest to newest), best XI by Creator Booth rating (4-3-3, players with 2 or more rated matches, photos from API-Sports), coach.
- **Matches:** upcoming and results across every competition we store, with a filter per competition.
- **Table:** a dropdown of the competitions the club is in, with the Short / Full / Form views; the club's row is highlighted; tapping another club opens its team.
- **Stats:** record per competition (P, W, D, L, goals, clean sheets) and player leaders (rating, goals, assists, yellow cards); tapping a player opens the player card.
- **Squad:** coach and players grouped by position with shirt, nationality and age (age worked out for today).
- No trophies tab (we hold no trophy data). Ratings and player stats come only from matches whose details we hold; each screen says how many.
- Server: `GET /api/competition?team=<club>` (no new function file, so the 12-function limit is unchanged), built by `lib/team-view.js`; `lib/player-card.js` now also exposes the season's matches. Test: `tests/team-view.test.mjs`.

## 1.7.17 — league table: Short, Full and Form views, crests on every row

- The table now has a **Short / Full / Form** switch (your choice is remembered). Short: P, GD, Pts. Full: P, W, D, L, goals for-against, GD, Pts. Form: each club's last five results as W/D/L badges, oldest first, newest underlined. Form comes from `formByTeam` in `lib/match-view.js` (finished matches only, sorted by date). Test: `tests/table-form.test.mjs`.
- The match screen's table now shows a crest for every club, not just the two playing (the server sends crest ids for all clubs of the competition).
- Next up: a full team tab (overview, matches, table, stats, squad) and the player card in the chat. No trophies tab: we hold no trophy data.

## 1.7.16 — the backup AI now reads our data bank about players

- **Player facts (lib/player-facts.js):** when a question names a player, the chat adds a `PLAYER (data bank)` line: club, position, shirt, nationality, birth date, age worked out for today, loan, and this season's appearances, goals, assists and average rating from the stored matches. A name counts only when it matches exactly one stored player (a surname shared by two players adds nothing). It goes to every answering AI, so Groq (the backup) no longer invents age or club. Test: `tests/player-facts.test.mjs`.
- **Honest backup note:** without live search the AI is told not to give exact ages, heights, stats, fees or a current club unless they are in the data bank block.
- **More Gemini rotation:** when every listed model is over its quota (429), gone (404) or busy, the server now tries other stable Flash models the key can use (each has its own free quota), not only after 404.

## Backup / Gemini model retirement (api/gemini.js)

The chat showed "Backup AI used (Gemini model unavailable)": every model in `GEMINI_MODEL` answered 404 ("no longer available"), so the weaker backup (Groq, from memory) answered and made mistakes (e.g. Raphinha's foot). Google has been retiring Gemini 2.5 models early (reported from 9 July 2026). Now, when every listed model answers 404, the server asks Google for the Flash models the key can use, tries the newest stable ones, remembers the one that works for an hour and skips 404 models for an hour. `GEMINI_MODEL` still wins when its models work. Test: `tests/gemini-discover.test.mjs`.

## 1.7.15 — why the app update failed, and the fix

**Cause:** the update plugin (Capgo 7.51.23) refuses any bundle download that has no SHA-256 checksum. It throws "Checksum required" before touching the network, and the app only showed the generic "Failed to download from…". That is why the connection test showed bundle.zip reachable (200, 287 KB) while the update still failed.

**Fix:** the build workflow now computes the SHA-256 of `bundle.zip` and writes it into the published `version.json` (`checksum`, on both Supabase and the GitHub release). The app passes it to the download. Install this APK once; updates after it can download.

## 1.7.14 — fixture cards stay current, crests on the cards, 18-yard boxes on the pitch
- Fixture cards under a chat answer were snapshots: a card made before a match stayed "Upcoming" after it was played. They now refresh themselves from our data bank (`GET /api/match?cards=...`, no new function file, still 12 in `api/`): score and "Full time", "Postponed", or "Result pending" when the date has passed but no result is saved yet. A card checks when it appears, when the app comes back to the front, and every 3 minutes while open; finished cards are checked once.
- The same call returns the clubs' API-Football ids, so the cards show club crests (kept in the phone for next time); the letter badge stays where no id is known yet.
- Line-up pitch: 18-yard and 6-yard boxes at both ends, and the centre circle now scales with the pitch.
- `lib/match-view.js` `cardStates()`; test `tests/cardstate.test.mjs`.
