# Watch-progress behavior

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Watch-progress behavior

- Published version: 1.2.1. The user explicitly requested episode full/partial detection, related features, and publication. Read saved Played, PlaybackPositionTicks, and RunTimeTicks without changing them. A saved position alone never implies completion or a proven rewatch. Keep unknown durations unknown, complete show denominators, scoped episode drilldowns, and watch-state filtering before paging/export.
- Partial playback or saved resume positions for any current user must block ordinary media deletion, including after preview, unless that frozen preview explicitly opted into AllowUnwatched. Never automatically clear progress or change a watch flag to make media deletable.
