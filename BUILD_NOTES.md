# City Drive: Mission X — APK build notes (2026-12-02)

## What this is
A Capacitor wrapper around the City Drive: Mission X game
(Three.js, fully offline). The APK opens the game full-screen in a WebView.
Game files are bundled locally in `www/` — no URL, no internet needed.

- App display name: **City Drive: Mission X**
- Package ID: **com.saleem.citydrive**
- Version: **1.0.0** (versionCode 1)
- Game source: `~/workspace/ts-spaces/city-drive-mission-x/.space-build/`
  — copied verbatim into `www/` (PACKAGING GATE: v27, not v26 — see the build spec).

## Project layout
- `capacitor.config.json` — appId com.saleem.citydrive, appName
  "City Drive: Mission X", webDir www. NO `server` key (local www only).
- `www/index.html` + `www/assets/` — the game, copied verbatim from the final
  v27 build. Do NOT edit.
- `android/` — the Capacitor Android project (minSdk 24, compileSdk 36,
  targetSdk 36, AGP 8.13.0, Gradle wrapper 8.14.3, JDK 21 in CI).
- No `keystore/` — debug builds need no signing. If a release build is ever
  wanted, generate a NEW keystore for com.saleem.citydrive; never reuse another
  app's keystore.

## Toolchain (mirrors the proven Capacitor build)
- GitHub Actions: Node 20, `npm ci`, `npx cap sync android`, JDK 21 (Temurin),
  Android SDK 36 + build-tools 36.0.0, `./gradlew assembleDebug`.
- Artifact: `city-drive-debug` → `android/app/build/outputs/apk/debug/app-debug.apk`.

## Build results
- v27 packaged 2026-12-02 ~13:31 PKT (gate passed — see below). GitHub repo + CI run: (fill in: run number, date, artifact size, `aapt dump badging` output)

## Publish status (2026-12-02 ~13:35 PKT) — WORKFLOW FILE BLOCKED, repo otherwise live
- Repo: https://github.com/saleem12399/city-drive-apk (public). Commit dde19c50 — 98 files pushed (all of www/, android/, package.json, package-lock.json, README, BUILD_NOTES). Verified in the repo tree: www/ complete (15 files), android/gradlew present, NO .github/ yet.
- BLOCKER: the classic PAT has only `repo` scope (no `workflow` scope). Both API routes for `.github/workflows/android.yml` return 404: Git Data API tree creation (blob created OK, tree 404) AND Contents API create-file (404). GitHub rejects any tree/commit containing a workflow file without `workflow` scope.
- NEXT STEP (needs a browser-capable agent or Saleem in the web UI): repo → Add file → Create new file → path `.github/workflows/android.yml` → paste contents of `.github/workflows/android.yml` → Commit directly to main. That push triggers the Actions run (Node 20 → npm ci → cap sync → JDK 21 → SDK 36 → assembleDebug → upload `city-drive-debug`). Then poll the run, download the artifact, and verify with `aapt dump badging` (expect package com.saleem.citydrive, versionCode 1, versionName 1.0.0, label "City Drive: Mission X", ~5–6 MB).
- Do NOT retry the API push for the workflow file — it will keep 404ing until the token gains `workflow` scope (new PAT, expires ~26 Dec 2026 for the current one).

### v27 package truth (verified 2026-12-02, replaces all v26 reference values)
- `manifest.json`: `{"asset_count": 13, "built_at": "2026-12-02T08:21:26.127116856+00:00", "content_sha256": "46cde0b5b654c824c9c5387ea896d234dce074596220f8b7014daeafcf682749", "entrypoint": "index.html", "format": "static-html-v1"}` — built_at NEWER than v26's `2026-12-02T07:43:59Z`.
- `diff -r .space-build/ www/` — empty (verbatim copy). `npx cap sync android` run; synced `android/app/src/main/assets/public/` matches `www/` (diff empty, excluding cordova.js/cordova_plugins.js).
- Sizes: `index.html` 41,635; `assets/game.js` 174,133 (changed vs v26's 172,426 — cockpit camera fix present); `assets/three.min.js` 670,016 (unchanged); JPGs unchanged vs v26 (asphalt 75,261; facade-a 55,566; facade-b 51,096; facade-brick 82,610; facade-glass 70,301; facade-office 55,622; grass 115,134; sand 58,168; sidewalk 61,991; sky 68,808; water 84,037). Total `www/` 1,664,602 bytes (15 files: index.html + manifest.json + 13 assets).
- sha256: `index.html` f8040c51db27f7f4ad71010a1feb04c99b9c8e321e97fb024a2a4bdd8e619648; `assets/game.js` 8e3465c0a970f96629cb8ab7361930237416b76217653b071d40bdf6a7c861ce; `assets/three.min.js` 2e0c9f1afb5afaf99c41cd272a6cf9f4e81e930cef6d771dc6bd448bd69073ea.
- Offline proof: `index.html` 0 `http` occurrences; `game.js` 0 URLs and 0 fetch/XHR/import/WebSocket/EventSource; no remote src/href anywhere. The only `https?://` strings in all of `www/` are 4 inert literals inside `three.min.js` (XML namespace `http://www.w3.org/1999/xhtml` + 2 Three.js doc comments) — no network loads. (Spec §7.3 check 5 as literally written would flag the stock library; the substance — zero remote loads — passes.)
- §7.1 identity + §7.2 structure checks: all PASS (no FB strings, com.saleem.citydrive + "City Drive: Mission X" + 1.0.0 in the right files, no server key, Capacitor core 8.6.3, gradlew executable, wrapper jar 43,764 bytes, no `preferences` refs, no keystore/local.properties/app/build).

## Do NOT
- Edit the game files in `www/` or in
  `~/workspace/ts-spaces/city-drive-mission-x/.space-build/`.
- Copy anything from `~/workspace/fb-agent-apk/` except the files listed in the
  build spec (`~/workspace/city-drive-apk-spec.md`) — in particular never the
  FB `www/index.html` redirect shell, the FB keystore, or the FB package id.
- Publish to the Play Store (no account/review — direct .apk install).
