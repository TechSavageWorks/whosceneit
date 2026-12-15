# Report-query repair

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Report-query repair

- Published repair: 1.2.1. The user's screenshot confirms 1.2.0 is loaded but its report request fails. The 1.2.0 unscoped report sets AncestorIds to null instead of retaining the SDK's default empty array. Preserve native collection defaults; set AncestorIds only for a validated show scope. The SDK regression test catches the old code. The screenshot does not show a native stack trace, so do not claim another server cause is excluded.
- Display structured Emby errors and HTTP status safely as plain text, retain 401/403 guidance, and never acknowledge dashboard health from an unsuccessful or stale report. Keep test coverage for normal and show-scoped queries.
