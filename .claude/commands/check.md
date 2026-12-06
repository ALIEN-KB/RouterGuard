---
description: Make sure the app still compiles before calling a change done
allowed-tools: Bash(gradle *), Bash(git status*), Bash(git diff*), Bash(git push*), Bash(gh run *)
---

Verify the current changes compile. There is no gradlew, so:

1. If `gradle` and an Android SDK are available locally, run `gradle assembleDebug --no-daemon` and read the errors.
2. Otherwise, push the current branch and watch CI: `gh run watch` on the latest "Build APK" run
   (`gh run list --workflow build.yml --limit 1`). Pull the failing step's log with `gh run view --log-failed`.
3. Fix every compile error, then repeat until the build is green.

Before building, scan the diff for the usual causes of failure in this repo:
missing imports (especially `androidx.compose.runtime.getValue` / `setValue` for `by remember`),
renamed functions still called elsewhere, and new `when` branches on sealed classes like `DriverStatus`.

Report: build passed or failed, and what you fixed. Don't say "done" on a red build.
