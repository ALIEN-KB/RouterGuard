---
paths:
  - "app/src/main/java/app/routerguard/data/Recipe*.kt"
  - "app/src/main/java/app/routerguard/data/DriverRegistry.kt"
  - "app/src/main/java/app/routerguard/data/HttpSession.kt"
  - "app/src/main/java/app/routerguard/data/MiniJson.kt"
  - "app/src/main/assets/drivers/**"
  - "docs/DRIVERS.md"
---

# Driver engine safety

Users install driver JSON files from other people, so the engine is a security boundary.

- A recipe is only ever interpreted. Never add a step type that runs code, shell, JS, or loads classes.
- Every `get`/`post` path must start with `/` and not `//`: a driver may only talk to the user's own router.
  `Recipe.parse` enforces this; keep the check when adding new step types or URL fields.
- Keep the size limits in `Recipe.parse` (40 steps per section, 120 total) and validate every regex at parse time.
- New features in the format must be documented in `docs/DRIVERS.md` in the same change, and keep `"schema": 1`
  backward compatible (old recipes must still load).
- Shipped drivers go in `app/src/main/assets/drivers/<id>.json`; the id must match an entry in `Catalog.models`
  and the regex `[a-z0-9][a-z0-9-]{1,40}`. Mark untested ones `"status": "experimental"`.
