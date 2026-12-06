# Router Guard

Android app (Kotlin + Jetpack Compose) to manage a home router from the phone: list devices,
block/unblock, remember devices, new-device alerts, block schedules, network health tools.
Built-in verified driver: Huawei HG8546M / HG8xxx. Other brands use JSON "recipe" drivers.
Goal: work with any common router (see `data/Catalog.kt`, aimed at Pakistani ISPs).

## Build and verify

- There is **no `gradlew`** in the repo (only `gradle/wrapper/gradle-wrapper.properties`).
  Build with Android Studio, a local Gradle 8.9 (`gradle assembleDebug`), or CI.
- CI: `.github/workflows/build.yml` runs `gradle assembleDebug` on every push to `main`.
  A `v*` tag (or manual run with `release_tag`) also publishes `RouterGuard-vX.Y.apk` as a GitHub release.
- The owner works from **Windows PowerShell**. Give commands that work there.
- No tests exist yet (`app/src/test` is missing, despite the claim in `docs/DRIVERS.md`).
  So a change is only verified once it compiles: run `/check` before saying it's done.
- Stack: AGP 8.7.2, Kotlin 2.0.21, compileSdk/targetSdk 35, minSdk 26, Java 17, OkHttp 4.12, WorkManager.

## Layout (`app/src/main/java/app/routerguard/`)

- `MainActivity`, `MainViewModel` (device list, connect, block, settings), `HealthViewModel`
- `ui/`: one file per screen (`LoginScreen`, `MainScreen`, `HealthScreen`, `SettingsScreen`, `RouterWebScreen`), `Theme`, `Common`
- `data/RouterDriver.kt`: the interface every router implements (`login/logout/snapshot/block/unblock`)
- `data/RouterClient.kt`: Huawei driver + `RouterClient.session { }` wrapper
- `data/Recipe.kt` + `RecipeDriver.kt` + `DriverRegistry.kt`: JSON driver engine and loader
- `data/RecordingProxy.kt` + `HarExport.kt` + `RecorderHub.kt`: record a router session for writing new drivers
- `data/Models.kt`: `Device`, `LiveDevice`, `Snapshot`, `Merge.merge()`
- `data/Storage.kt` (devices + encrypted credentials), `Settings.kt` (prefs, schedules),
  `Background.kt` (WorkManager checks, notifications, schedules), `Diagnostics.kt` (latency/DNS/speed)

## Rules that must hold

- **Always go through `RouterClient.session(driver) { ... }`.** These routers allow one admin
  login at a time; `session` logs out afterwards even on errors. Never call `login()` without it.
- Network calls run off the main thread (`Dispatchers.IO`) and bind to the Wi-Fi `Network` when one is given.
- Credentials stay in `CredentialStore` (encrypted). Never log passwords or put them in recordings.
- Recipe drivers are data, never code. See `.claude/rules/drivers.md` before touching the engine.
- Keep user-facing text short and plain; errors go through `MainViewModel.friendly()`.

## Gotchas

- Recent commits were compile fixes for missing imports (e.g. Compose `getValue`/`setValue`
  delegate imports). After editing a Composable, check every `by remember { }` has those imports.
- `android:usesCleartextTraffic="true"` is intentional: router admin pages are plain HTTP.
- `Catalog.models` lists driver ids (`zte-zxhn`, `tplink-web`, ...) whose JSON files don't exist yet;
  `app/src/main/assets/drivers/` doesn't exist either. Add files there to ship a driver.
- Release needs `versionCode` +1 and a new `versionName` in `app/build.gradle.kts`. Use `/release`.

## Workflow

- Plan first for anything touching more than one screen or the driver engine.
- Small, focused commits with clear messages. Don't commit `local.properties`, keystores or HAR recordings with real data.
