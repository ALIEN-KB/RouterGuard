---
description: Bump the version and publish a new APK release on GitHub
argument-hint: "[new version, e.g. 1.4] (optional, defaults to next minor)"
allowed-tools: Bash(git *), Bash(gh run *), Bash(gh release *), Read, Edit
---

Publish a new Router Guard release. Version requested: $ARGUMENTS

1. Make sure the working tree is clean and on `main`, and the last CI build on `main` is green. If not, stop and say why.
2. In `app/build.gradle.kts`: `versionCode` +1, `versionName` = the requested version (or next minor, e.g. 1.3 → 1.4).
3. Write a short changelog from `git log <last tag>..HEAD --oneline` in plain language a phone user understands.
   Update the version heading in `README.md` if a feature section mentions the version.
4. Show me the version and changelog and **wait for my OK** before pushing anything.
5. Commit "Release vX.Y", create tag `vX.Y`, push the commit and the tag. CI builds and publishes the release.
6. Watch the run (`gh run watch`), then set the release notes: `gh release edit vX.Y --notes "<changelog>"`.
7. Give me the release link.
