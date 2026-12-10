# Meu Preço

<!--toc:start-->

- [Meu Preço](#meu-preço)
  - [Scope and status](#scope-and-status)
  - [UI Flow](#ui-flow)
  - [API docs](#api-docs)
  - [Configuration](#configuration)
  - [Visual system and icons](#visual-system-and-icons)
  - [Local validation](#local-validation)
    - [Start a local API](#start-a-local-api)
    - [Quality gates](#quality-gates)
    - [Builds](#builds)
      - [Android](#android)
      - [Web](#web)
      - [MacOS](#macos)
    - [Android signing](#android-signing)
    - [Release assumptions](#release-assumptions)
    - [Web deployment and limitations](#web-deployment-and-limitations)
  - [GitHub Actions and releases](#github-actions-and-releases)
    - [Workflow overview](#workflow-overview)
    - [Pages deployment](#pages-deployment)
    - [Release workflow](#release-workflow)
    - [Versioning and tags](#versioning-and-tags)
    - [Local pre-push tag check](#local-pre-push-tag-check)
    - [Required variables and secrets](#required-variables-and-secrets)
    - [Release approval and verification](#release-approval-and-verification)
    - [Rollback and retries](#rollback-and-retries)
    - [Reproduce a release locally](#reproduce-a-release-locally)
  - [Architecture](#architecture)
  - [Documentation](#documentation)

<!--toc:end-->

A Flutter front end for the Meu Preço API, supporting Android and Web first,
with iOS build validation kept available.

## Scope and status

- [x] Login, registration, secure session restoration, logout, and token
      refresh.
- [x] Runtime server selection and persistent API configuration.
- [x] NFC-e QR/manual input, camera fallback, preview, captcha, line resolution,
      dry-run, commit, and cleanup.
- [x] Product search, product details, exact decimal price history, and graph.
- [x] Admin users, role management, review queue, and batch assignment.
- [x] Light/Dark/System theme selection with persisted preference.
- [x] Centralized Material 3 visual system seeded from the brand icon, with
      Android/Web/iOS/macOS launcher icons generated from
      `assets/main_icon.png`.
- [x] Portuguese localization, responsive layouts, and accessibility-oriented
      loading/error/empty states.
- [x] Code-quality, accessibility, localization, and release audit.
- [ ] Consistent screen/component animations with reduced-motion support.
- [x] Local signed Android release APK builds with reproducible, secret-free
      signing configuration.
- [ ] Google Playstore publish? - This is a maybe step. will check this later
- [x] GitHub Actions CI, signed Android/Web release artifacts, and unsigned iOS
      validation.

## UI Flow

```text
<On initial app boot, the user should be presented with a 'select server' screen>
user log-in
|    |
|   ▼
|   Home Page
|      └─► Scan new NFCe ─► User presented with either Scan QR with camera or paste the NFCe key/QR code content
|     └─► Search for product ─► User can search for product
|                                └─► Product page ─► graph of historical prices + list of prices
▼
Admin Page
    └─► Register user screen
    └─► needs_review screen
    └─► Products screen (manage/edit products)
    └─► Merge products screen
```

## API docs

This front end uses [Meu Preço](https://github.com/pedromarquetti/meu-preco) as
a backend. The Swagger docs can be also found
[here](https://pedromarquetti.github.io/meu-preco)

## Configuration

The app talks to a single
[Meu Preço API](https://github.com/pedromarquetti/meu-preco) origin. No origin
is built into the app: on first boot every fresh installation (Android, Web,
iOS, macOS, Windows, Linux) asks for a server on the **select server** screen,
saves it, and only moves on to login after `GET /healthz` succeeds. Later
launches reuse the saved origin. The origin can be changed on the Settings page
without rebuilding; changing or clearing it signs out the current session so a
token issued by one server is never sent to another.

Optional build-time tuning with `--dart-define`:

```sh
flutter build apk --dart-define=API_TIMEOUT_SECONDS=30
```

- `API_TIMEOUT_SECONDS` — request timeout (defaults to `20`).

The versioned prefix `/api/v1` is applied automatically; a pasted origin that
already contains it is normalized so it is never duplicated.

## Visual system and icons

The Material 3 color schemes, typography, shape, spacing, elevation, input,
button, and focus styles are centralized in `lib/core/theme/app_theme.dart`.
Feature widgets use `Theme.of(context)` roles and never introduce raw brand
colors of their own. The palette is derived from the app icon
(`assets/main_icon.svg`), whose background is a green-to-blue gradient:

- `AppTheme.brandGreen` `#00C853` (gradient start)
- `AppTheme.brandBlue` `#0091EA` (gradient end, used as the Material 3 seed)
- `AppTheme.brandGradient` — the brand's signature green→blue gradient

Light and dark schemes are both generated from the brand seed.
`ThemeMode.system` is the default; the user's System/Light/Dark choice is
persisted and survives a cold start. `AppTheme.cameraOverlay` is the single
overlay color for content drawn on top of the live camera preview.

Launcher icons for Android (including adaptive icons), Web (favicon + PWA
icons), iOS, macOS, and Windows are generated from `assets/main_icon.png` using
`flutter_launcher_icons`. Regenerate them after changing the source icon:

```sh
dart run flutter_launcher_icons
```

## Local validation

### Start a local API

The app expects a [Meu Preço API](https://github.com/pedromarquetti/meu-preco)
and only proceeds past the **select server** screen after `GET /healthz`
succeeds. Run the backend locally (default `http://localhost:8080`) and enter
that origin on first boot; the app saves it and reuses it afterwards.

The test suite ships a complete in-process fake API
(`test/fake_api_server.dart`) bound to a loopback port, so integration tests
never require the real backend. To run only the fake-server integration tests:

```sh
flutter test test/fake_server_integration_test.dart
```

The fake server seeds a known account used by the integration tests:

- **Identifier:** `ada@example.com` (also accepted as the account name)
- **Password:** `secret123`

These are test-only fixtures and must never be reused in a real deployment.

### Quality gates

Run the same quality gates used by CI:

```sh
flutter pub get --enforce-lockfile
dart format --set-exit-if-changed lib test
flutter analyze
flutter test
```

### Builds

#### Android

Build an Android validation artifact:

```sh
flutter build apk --debug
```

#### Web

Build the reproducible GitHub Pages bundle used by Actions:

```sh
scripts/build_web_pages.sh
```

The script derives `--base-href` from `GITHUB_REPOSITORY` in Actions or from the
local `origin` git remote, so forks deploy under their own Pages path without
editing the repository name. It also:

- verifies the installed Flutter version matches `pubspec.yaml`;
- builds with `--release`, the derived `--base-href`, and no API origin baked in
  (browser users choose their own server);
- bundles CanvasKit locally with `--no-web-resources-cdn`; the checked-in
  `web/flutter_bootstrap.js` loads without registering the deprecated Flutter
  service worker, so a rebuild cannot serve a stale bundle from browser cache.
  Flutter still emits `flutter_service_worker.js` as a self-unregistering stub,
  so browsers that kept an older registration drop it on their next visit;
- replaces the development CSP in `web/index.html` with the stricter production
  policy through `scripts/apply_web_csp.sh`;
- verifies `index.html`, `flutter_bootstrap.js`, and `main.dart.js` exist, that
  `index.html` uses the expected base href, and that the production CSP is
  present and does not allow eval or inline scripts;
- serves the bundle under the derived base path with a local Pages-style server
  and verifies the shell, bootstrap, entrypoint, and assets resolve while
  missing paths return a real 404 instead of the application shell;
- rejects public source maps and common credential formats in the bundle.

Each browser chooses the API origin on first launch; the choice is stored in
browser storage and reused on later visits.

For custom hosting, override the derived base path with `BASE_HREF` or
`--base-href` (it must start and end with `/`).

For local development and local release checks:

```sh
# Debug build with hot reload; uses the development CSP in web/index.html.
flutter run -d chrome

# Local release bundle at the root path.
flutter build web --release --no-web-resources-cdn
python3 -m http.server 8000 --directory build/web
# Open http://localhost:8000/
```

`flutter run` and a plain local release build use the development CSP, which
allows the debug loader's inline scripts/eval and localhost WebSocket
connections. The published bundle is tightened by `scripts/build_web_pages.sh`.
To test the published bundle locally, run the script and serve the parent
directory so the derived base path exists:

```sh
scripts/build_web_pages.sh
mkdir -p /tmp/pages && ln -s "$PWD/build/web" /tmp/pages/REPOSITORY
python3 -m http.server 8000 --directory /tmp/pages
# Open http://localhost:8000/REPOSITORY/
```

To reach the app from another device on the LAN, bind the server to `0.0.0.0`.
The app renders over LAN HTTP, but browsers only expose the camera in a secure
context (`https://` or `http://localhost`). Camera scanning therefore requires
HTTPS or a localhost origin; on plain LAN HTTP the app falls back to pasting the
QR payload or typing the access key.

GitHub Pages is static hosting, so the Web build uses Flutter's hash URL
strategy: `/REPOSITORY/#/products/42`. Loading `/REPOSITORY/`, refreshing a
nested route, and opening a hash deep link all request only the repository root,
so they work without a `404.html` rewrite. Path-based URLs such as
`/REPOSITORY/products/42` are intentionally not supported; they return a normal
404 and never the application shell. Do not call `usePathUrlStrategy()` for
Pages. To verify routing against an existing bundle:

```sh
scripts/verify_web_routing.sh build/web /REPOSITORY/
```

#### MacOS

Unsigned iOS validation builds (macOS only):

```sh
flutter build ios --release --no-codesign
```

The debug APK does not require a project release keystore and is suitable for
development or device testing. The first release target is a directly
installable signed APK, not Google Play. A release APK requires a stable Android
upload/release key.

### Android signing

Release signing reads `android/key.properties`, which is ignored by Git and must
never be committed alongside the keystore, passwords, or signing secrets. When
the file is absent the release build falls back to the debug signing key and
emits a build warning, so local and CI debug builds keep working without
secrets. `key.properties` should define:

```properties
storeFile=/absolute/path/to/upload-keystore.jks
storePassword=...
keyAlias=upload
keyPassword=...
```

`storeFile` may be an absolute path (developer machine) or a path relative to
`android/` (portable, CI workspace). Version code and version name are read from
`pubspec.yaml` and must increase monotonically for distribution.

To generate a new upload keystore with `keytool` (use a strong password and
store it in a password manager; keep an encrypted backup outside the
repository):

```sh
keytool -genkeypair -v \
  -keystore android/upload-keystore.jks \
  -storetype JKS \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -alias upload
```

Build and verify the signed release locally before adding GitHub Actions release
jobs:

```sh
flutter clean
flutter pub get
flutter build apk --release
scripts/verify_android_apk.sh
```

`-PrequireReleaseSigning=true` turns the debug-key fallback into a hard failure,
which CI should pass so a real release can never be produced without signing
material:

```sh
flutter build apk --release -PrequireReleaseSigning=true
```

R8 reported missing Google Play Core classes from Flutter's deferred component
integration. This app does not use deferred components (no `deferred-components`
configuration exists), so only the minimal, reviewed `-dontwarn` suppressions
are kept in `android/app/proguard-rules.pro`; no Play Core dependency is added
and no runtime classes are required. Re-review those rules if the Flutter
embedding is upgraded.

`scripts/verify_android_apk.sh [apk]` checks that the artifact exists, is
signed, is **not** signed by the Android debug key, and reports/exposes its
package id, version, and label without printing any secret.

### Release assumptions

- Production builds talk to the HTTPS origin each user selects at runtime; the
  release network security configuration trusts only system certificate
  authorities and blocks cleartext. The debug build allows cleartext to
  `localhost`, `127.0.0.1`, and `10.0.2.2` for local development.
- Android releases use a stable upload key with the same identity retained for
  upgrades; losing it prevents updating an already-installed app. Google Play
  App Signing and Play Console publishing are intentionally deferred — the
  current release target is a signed, directly installable APK (an AAB is added
  later in CI).
- iOS is validated as an unsigned release build on macOS. Signed distribution
  requires Apple Developer credentials, provisioning profiles, and macOS
  signing; it is intentionally not automated here.
- No credentials or environment secrets are committed;
  `/android/key.properties`, keystores, and `.env` files are ignored.

### Web deployment and limitations

- **API origin** — nothing is baked into the bundle. Each browser enters the API
  origin on first launch, it is saved in browser storage, and later visits reuse
  it. Users can change or clear the server in Settings at any time.
- **CORS** — the backend must allow the exact Web origin (scheme, host, and
  port) and the methods and headers used by the app, including `Authorization`
  for bearer tokens and `Content-Type`. Preflight `OPTIONS` requests must also
  succeed; the browser enforces these rules and the app cannot bypass them.
- **HTTPS** — camera access requires a secure context, so serve the bundle over
  HTTPS (GitHub Pages) or from `http://localhost`. A bundle served from a plain
  LAN IP over HTTP still renders, but browsers will not expose `getUserMedia`
  there. When the camera is denied or unavailable, the app falls back to pasting
  the QR payload or typing the access key manually.
- **Camera permission** — the Web scanner does not query
  `navigator.permissions.query({name: 'camera'})`, because Firefox rejects that
  name, and it does not open the camera before showing the preview. The preview
  is the only caller of `getUserMedia`, so the browser prompts once and the
  device is opened exactly once. This matters on Firefox for Android, which
  fails with `NotReadableError` when `getUserMedia` runs again right after a
  stream is stopped (Mozilla bug 1667635). If the camera cannot start, the
  preview reports the failure and the screen shows the matching recovery state.
  On Chromium, `BarcodeDetector` is used when available; other browsers fall
  back to the reviewed `zxing-wasm` helper loaded from `cdn.jsdelivr.net`
  (allowed by the CSP).
- **Sub-path hosting** — `scripts/build_web_pages.sh` derives the base href from
  the GitHub repository (or the local git remote). Override it with
  `BASE_HREF=/custom-path/` when the bundle is served from a different path.
- **Routing** — Web uses hash-based routes (`/REPOSITORY/#/settings`), so GitHub
  Pages static hosting can refresh and deep-link without server rewrites or a
  `404.html` fallback. The bundle never publishes the application shell as
  `404.html`, so missing assets stay real 404s instead of being masked as HTML.
  Deep links (including a stale `#/login` in the address bar) are also gated by
  the configured server: without one, every route opens server selection, so a
  browser URL can never bypass the first-run setup.
- **Browser storage** — session and preferences use browser storage
  (localStorage-backed), which is per-origin and can be cleared by the user or
  the browser, unlike the platform keystore used on Android. Changing the
  configured API origin clears the stored session before the new origin is
  saved. The session document is encrypted with `WebCrypto`, which browsers
  expose only in a secure context: over plain HTTP (for example
  `http://192.168.0.107:3000`) signing in works for the current page, but the
  tokens cannot be stored, so a reload requires signing in again and the home
  screen shows a warning. Serve the bundle over HTTPS (or use `localhost`) to
  keep sessions across reloads.

## GitHub Actions and releases

CI installs the exact Flutter version declared in `pubspec.yaml`
(`environment.flutter`), restores cached Flutter/Pub dependencies, and runs
`flutter pub get --enforce-lockfile` before the remaining Flutter commands.

### Workflow overview

| Workflow      | Triggers                                                          | Output                                                                                                    |
| ------------- | ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `ci.yml`      | Pull requests; pushes to `master`; tags `v*.*.*`; `workflow_call` | Format, analysis, tests, Android debug build, Web build; exposes `web-build-<run_id>` artifact            |
| `pages.yml`   | Tags matching `v*.*.*`                                            | Calls `ci.yml`, builds and validates the Pages bundle, uploads the Pages artifact, deploys `github-pages` |
| `build.yml`   | Manual dispatch; `release: published`                             | `android-debug-<run_id>` and `web-<run_id>` workflow artifacts                                            |
| `release.yml` | Tags matching `v*.*.*`; manual dispatch                           | Shared version check, calls `ci.yml`, signed APK, CI-validated Web asset; GitHub Release on tag refs      |

`ci.yml` is the single validation definition. Other workflows call it with
`uses: ./.github/workflows/ci.yml` instead of duplicating Flutter setup or
dependency installation. Its `workflow_call` outputs expose the validated Web
artifact name (`web-artifact-name`) and path (`web-artifact-path`).

`pages.yml` uses that reusable call as its gate: a failing CI check prevents the
Pages build and deployment from starting. It triggers only on `v*.*.*` tags;
there is no manual dispatch path that can publish Pages.

`release.yml` calls the same workflow and reuses the validated Web artifact for
the GitHub Release instead of running a second Web build. Signing and
publication use the protected `android-release`, `web-release`, and `release`
environments.

`build.yml` also runs after a release is published to rebuild debug/Web
validation artifacts; it never modifies the release or Pages.

### Pages deployment

- **Trigger:** only pushed tags matching `v*.*.*`. Pull requests and `master`
  pushes run CI but never deploy Pages.
- **Version check:** `scripts/verify_release_tag.sh` runs before CI and rejects
  a tag that does not match `pubspec.yaml`; `release.yml` runs the same script.
- **Gate:** `pages.yml` calls the reusable `ci.yml` for the same tag commit. If
  formatting, analysis, tests, the Android debug build, or the Web build fails,
  the Pages build and deploy jobs do not run.
- **Bundle:** `scripts/build_web_pages.sh` builds with the repository-derived
  `--base-href`, the pinned Flutter toolchain, and no baked API origin. The
  workflow then re-runs `scripts/verify_web_bundle.sh` and
  `scripts/verify_web_routing.sh` before uploading.
- **Deploy:** the build job uploads `build/web` with
  `actions/upload-pages-artifact@v4`; a separate `deploy` job runs in the
  `github-pages` environment with only `pages: write` and `id-token: write`.
- **Public shell hardening:** `index.html` includes the required responsive
  viewport. It ships a development/local CSP baseline so `flutter run` and a
  plain local release build work, and `scripts/apply_web_csp.sh` replaces it
  with the stricter production policy before upload. The production policy
  permits same-origin assets, HTTPS API origins selected at runtime, localhost
  HTTP only for local testing, and the reviewed `mobile_scanner` Web camera
  helper from `cdn.jsdelivr.net`. It disables `eval`, inline scripts, plug-in
  content, and broad HTTP/WebSocket sources. The bundle shell itself has no
  third-party script tags. Bundle checks reject source maps, credential-like
  values, unexpected external shell scripts, eval, and inline scripts. GitHub
  Pages cannot emit custom response headers, so this CSP is defense-in-depth
  rather than a replacement for dependency hygiene, short token lifetimes, and
  server-side revocation.
- **Post-deployment check:** after `deploy-pages`, the workflow performs a
  non-destructive HTTPS/200 smoke test against the deployment URL. It checks the
  repository base href, viewport/CSP metadata, bootstrap and compiled entrypoint
  availability, source-map absence, and credential-like values. It never
  contacts the configured API or sends user credentials.
- **One-time setup:** in Settings → Pages → Build and deployment, set **Source**
  to **GitHub Actions**. The deployment URL is shown in the `github-pages`
  environment and in the workflow run.
- **Backend CORS:** allow the exact deployed Pages origin (scheme, host, and
  port; normally `https://OWNER.github.io` for an organization site or
  `https://OWNER.github.io` with the repository path not included for CORS),
  plus `Authorization` and `Content-Type` headers and the required methods. CORS
  origins contain the origin, not the `/REPOSITORY/` path.
- **Rollback:** tags are immutable. Publish a newer corrective tag with a higher
  version code instead of moving or deleting an existing one. Re-run the Pages
  workflow only to redeploy the same immutable tag; use a new corrective tag
  when the source or public shell must change.

### Release workflow

- **Trigger:** a pushed tag matching `v*.*.*`, or a manual `workflow_dispatch`.
- **Version check:** for tag pushes, `scripts/verify_release_tag.sh` rejects a
  tag whose name (without the leading `v`) does not equal the base version in
  `pubspec.yaml` (the part before `+`). Pages uses the same script, so a tag
  cannot pass one workflow and fail the other.
- **Validation gates:** `release.yml` calls the reusable `ci.yml`, so
  formatting, analysis, tests, the Android debug build, and the Web build are
  identical to normal CI and Pages. The signed Android, Web, and unsigned iOS
  jobs run only after that call succeeds.
- **Artifacts:** the Android job uploads `android-release-apk` containing
  `app-release.apk`. The Web job downloads CI's validated `web-build-<run_id>`
  artifact, re-verifies it, and uploads `web-release` without rebuilding, so the
  GitHub Release asset and the Pages deployment come from the same build inputs.
- **Publication:** only tag pushes create a GitHub Release. Manual dispatch
  builds and uploads workflow artifacts without publishing a release or
  deploying Pages. Release assets are `app-release.apk` and `web-release.zip`;
  re-running a release updates the existing release and overwrites its assets.
- **iOS:** `macos-latest` runs an unsigned validation build. Signed iOS
  distribution requires Apple credentials in a protected environment and is not
  automated here.

### Versioning and tags

`pubspec.yaml` is the single source of truth:

```yaml
version: 1.4.2+17
```

- `1.4.2` is the user-visible version name.
- `17` is the Android version code (`versionCode`). It must increase
  monotonically for every distributed build of `com.app.meupreco`; never reuse a
  version code, even after a failed release.
- Tags use `v<version-name>`: `v1.4.2`. The release workflow rejects a tag whose
  name (without the leading `v`) does not equal the version name before `+`.
- Tags are immutable. Do not move or delete a published tag; ship corrections as
  a new version with a higher version code.
- Prerelease suffixes work when `pubspec.yaml` and the tag match exactly, for
  example `1.4.2-beta.1+18` with tag `v1.4.2-beta.1`.

### Local pre-push tag check

Enable the repository hook once per clone:

```sh
git config core.hooksPath .githooks
```

`.githooks/pre-push` checks every pushed release tag (`v` followed by a digit)
against `pubspec.yaml` **at the tagged commit** by calling
`scripts/verify_release_tag.sh <tag> <commit>`. It also checks release tags
pointing at the tip of every pushed branch, so a plain `git push` cannot publish
a tagged commit whose tag disagrees with `pubspec.yaml` even when the tag ref
itself is not part of that push.

Using the tagged commit means uncommitted version changes or another
checked-out branch cannot mask a mismatch. Tag deletions and non-release tags
are ignored. To avoid publishing the branch before a mismatched tag is rejected,
push both refs atomically:

```sh
git push --atomic origin master vX.Y.Z
```

Hooks are local and can be bypassed with `git push --no-verify`, so CI remains
the authoritative check.

### Required variables and secrets

Configure these in the repository settings and protected environments. Never
commit or log their values.

| Name                      | Kind      | Used by           | Purpose                                                  |
| ------------------------- | --------- | ----------------- | -------------------------------------------------------- |
| `ANDROID_KEYSTORE_BASE64` | secret    | `android-release` | Base64-encoded upload keystore                           |
| `STORE_PASSWORD`          | secret    | `android-release` | Keystore password                                        |
| `KEY_ALIAS`               | secret    | `android-release` | Signing key alias                                        |
| `KEY_PASSWORD`            | secret    | `android-release` | Signing key password                                     |
| `GITHUB_TOKEN`            | automatic | `release`         | Creates or updates the GitHub Release; no setup required |

Create the keystore secret value locally without committing it:

```sh
# Linux
base64 -w0 upload-keystore.jks
# macOS
base64 -i upload-keystore.jks
```

Paste the output directly into the `ANDROID_KEYSTORE_BASE64` environment secret.

Configure these protected environments (Settings → Environments):

| Environment       | Used by              | Recommended protection                               |
| ----------------- | -------------------- | ---------------------------------------------------- |
| `android-release` | Signed APK job       | Required reviewers; restrict deployment to `v*` tags |
| `web-release`     | Web bundle job       | Required reviewers; restrict deployment to `v*` tags |
| `release`         | GitHub Release job   | Required reviewers; restrict deployment to `v*` tags |
| `github-pages`    | Pages deployment job | Optional reviewers; restrict deployment to `v*` tags |

The unsigned iOS job uses no environment because it handles no secrets.
`github-pages` is created automatically on the first Pages deployment; add
protection rules if deployments should pause for approval.

### Release approval and verification

1. Update `pubspec.yaml` (`version: x.y.z+n`), commit, and push to `master`.
2. Create and push the matching tag: `git tag vX.Y.Z && git push origin vX.Y.Z`.
3. `pages.yml` and `release.yml` both run `scripts/verify_release_tag.sh` for
   the tag, then call the reusable `ci.yml` (formatting, analysis, tests,
   Android debug build, and Web build).
4. Approve the paused `android-release` and `web-release` deployments in the
   Actions run. The signed Android job verifies the APK signature and package
   identity before uploading it; the Web job reuses CI's validated bundle.
5. The unsigned iOS job builds on `macos-latest`.
6. Approve the paused `release` environment deployment. Only then does the
   workflow publish `app-release.apk` and `web-release.zip` on the tag. Unless
   `github-pages` has reviewers, Pages deploys as soon as its build succeeds.
7. Verify the result:
   - download the `android-release-apk` artifact and run
     `scripts/verify_android_apk.sh app-release.apk`;
   - inspect `web-release.zip` for `index.html`, `main.dart.js`, and the
     compiled assets;
   - open the `github-pages` deployment URL and confirm the shell, server
     selection, login, persistence, and camera access on the deployed origin;
   - install the APK on a clean device and check `com.app.meupreco`, version,
     icon, HTTPS API connectivity, server selection, camera fallback, and an
     upgrade over the previous version;
   - confirm the GitHub Release contains exactly `app-release.apk` and
     `web-release.zip`.

### Rollback and retries

- **Before publication:** if validation, signing, iOS, or artifact verification
  fails, no GitHub Release is created. Fix the cause and re-run the failed jobs.
  Artifact uploads use `overwrite: true`, so a re-run replaces stale artifacts.
- **After publication:** treat tags as immutable. Delete the GitHub Release (and
  its assets) to withdraw it, but keep the tag:

  ```sh
  gh release delete vX.Y.Z --yes
  ```

  Then re-run the workflow for the same tag after fixing the cause, or dispatch
  it directly:

  ```sh
  gh workflow run release.yml --ref vX.Y.Z
  ```

  Publication is idempotent and overwrites existing assets. Alternatively,
  publish a new patch release with a higher version code.
- **Pages:** dispatching `release.yml` never deploys Pages. Re-run the `Pages`
  workflow for the same tag to redeploy that commit, or publish a new corrective
  tag to replace it. Tags remain immutable either way.
- **Version code:** never reuse `+n`. If an APK was distributed, the corrective
  build must use a higher `+n` so Android accepts it as an upgrade.
- **Concurrency:** runs for the same ref are serialized and never cancelled;
  different tags may run concurrently. Re-running a job that uses a protected
  environment may require approval again.
- **Known-good fallback:** retain the previous signed APK and Web zip. Android
  rejects installing a lower version code over a higher one, so a rollback
  artifact must use a version code at least as high as the installed build.

### Reproduce a release locally

Prerequisites: the Flutter version declared in `pubspec.yaml`, JDK 17+, Android
SDK build-tools (`apksigner`, `aapt2`), and `zip`.

```sh
flutter pub get --enforce-lockfile
scripts/verify_release_tag.sh vX.Y.Z
dart format --set-exit-if-changed lib test
flutter analyze
flutter test
```

Signed Android (supply signing material from a password manager; never commit
it). Back up any existing `android/key.properties` first, because this
overwrites it:

```sh
export KEYSTORE_PATH="$HOME/secure/upload-keystore.jks"
export STORE_PASSWORD='...'
export KEY_ALIAS='upload'
export KEY_PASSWORD='...'

umask 077
{
  printf 'storeFile=%s\n' "$KEYSTORE_PATH"
  printf 'storePassword=%s\n' "$STORE_PASSWORD"
  printf 'keyAlias=%s\n' "$KEY_ALIAS"
  printf 'keyPassword=%s\n' "$KEY_PASSWORD"
} > android/key.properties

flutter build apk --release -PrequireReleaseSigning=true

scripts/verify_android_apk.sh build/app/outputs/flutter-apk/app-release.apk
rm -f android/key.properties
unset STORE_PASSWORD KEY_PASSWORD
```

Web bundle and the release zip:

```sh
scripts/build_web_pages.sh
(cd build/web && zip -qr ../web-release.zip .)
```

Unsigned iOS (macOS only):

```sh
flutter build ios --release --no-codesign
```

The release workflow calls the same CI checks and reuses CI's validated Web
bundle; the CI-specific parts are secret decoding, environment approval, and
artifact publication.

Google Play publishing is deliberately deferred. The first CI/CD milestone is a
signed APK that can be installed directly. App Bundle generation, Play App
Signing, Play Console upload, and store release automation will be planned
separately after the APK pipeline is stable.

## Architecture

The code is organised by feature with a shared `core`:

- `lib/core/{config,http,errors,storage,ui}` — runtime configuration, the HTTP
  pipeline, typed failures, storage abstractions, and shared UI primitives.
- `lib/features/{auth,home,server,settings,nfce,products,admin}` — one folder
  per user-facing flow.
- `lib/app` — composition root (dependency injection), router, and app shell.

All API configuration lives in a single immutable `AppConfig`, created at the
app boundary so tests can substitute fakes for storage, health checks, and
networking.

## Documentation

- API documentation can be found
  [here](https://pedromarquetti.github.io/meu-preco)
