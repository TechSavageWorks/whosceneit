# Current deletion-option work

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Current deletion-option work

- Published: 1.4.0. The user explicitly requested optional deletion of partially watched/unwatched movies and shows and removal of typed DELETE confirmation. This supersedes the earlier mandatory typed-confirmation and unconditional saved-progress restrictions. Require a checkbox acknowledgement (Confirmed=true) for the frozen preview; never infer consent from the broader watch-state option.
- AllowUnwatched defaults false and is frozen in each administrator-bound preview. With it enabled, selected shows expand into all available scoped episodes; watch-state/resume checks alone are bypassed. Keep administrator/content-deletion policy, user visibility, playing/paused sessions, filesystem/library-root protections, exact fingerprints, and external-service target checks in both modes. Never alter Emby watch state.
- Default previews must continue to preserve unfinished media and every user's saved progress. Each new/retried preview resets acknowledgement. Mode changes clear selections; the UI must explain that saved progress for any user can be included when enabled. Keep real SDK and browser tests for default, opt-in, scope freezing, and missing confirmation.
