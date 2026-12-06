---
name: new-driver
description: Write a JSON recipe driver for a new router brand/model from a recording (.har file from the app's Record feature) or from the router's web page source. Use when the user shares a HAR file, names a router from Catalog.models that has no driver, or asks to support another router.
argument-hint: "[path to .har file] [catalog id, e.g. zte-f670l]"
---

# Write a router driver

Goal: a recipe in `app/src/main/assets/drivers/<driverId>.json` that logs in, lists devices,
lists the block list, blocks and unblocks — using only what the recording shows. The format is in
`docs/DRIVERS.md`; the engine is `data/RecipeDriver.kt` (read it for exact step keys and parse options).

## How to read the recording

- A HAR is JSON: `log.entries[]` with `request.method/url/postData.text` and `response.content.text`.
  Write a short script to list entries as `METHOD path status mime size` first; don't read the whole file at once.
- Find, in order: the login request (and any token/nonce it needs from an earlier page), the
  devices page or API, the block action, the block list, the unblock action, logout.
- Login secrets are often transformed in page JS (base64, md5, sha256 of password+token).
  Find the JS that builds the login form and reproduce it with `set` functions (`md5 sha256 b64 lower upper`).
  If it needs something the engine can't do (RSA, AES, custom hash), stop and say what engine feature is missing
  instead of faking it.
- Passwords in the HAR are `<redacted>` and MACs may be masked (`xx:xx:..`). Write the recipe with variables
  (`{password}`, `{mac}`), never with values copied from the recording.

## Rules

- Paths relative (`/...`) only; every login must have an `expect` + human `error` so a wrong password gives a clear message.
- Always include `logout` — the router allows one admin session.
- Lowercase MACs in parsers (`"lower": ["mac"]`); the app compares lowercase.
- `"status": "experimental"` until the owner confirms it works on a real router.
- The id must match the `driverId` in `data/Catalog.kt`; add a Catalog entry if the model is new.

## Done means

1. The recipe passes `Recipe.parse` rules (check them by reading `data/Recipe.kt`: schema 1, id regex, required
   sections, step limits, valid regexes).
2. Build is green (`/check`).
3. Tell the owner exactly what to test on the phone: sign in, refresh, block one device, unblock it — and which
   parts of the recipe are guesses because the recording didn't show them.

## Gotchas

- Many ONTs (ZTE, FiberHome) return the device list inside JS variables or HTML tables, not JSON: use the `regex` parser
  with `split: "quoted"` and test the regex against the real response text from the HAR with a quick script.
- Some routers need a `Referer` (set it with the step's `headers`) or `X-Requested-With` (`ajax: true`) on API calls or they return the login page.
- If the response after login is the login page again, the token or cookie step is wrong, not the password.
