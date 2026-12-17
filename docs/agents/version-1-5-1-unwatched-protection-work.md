# Version 1.5.1 unwatched protection work

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Version 1.5.1 unwatched protection work

- Published version 1.5.1. Local checks passed 84 quick compiled and 39 complete browser checks; exact-source hosted Windows/Linux each passed 85 compiled, with all 39 Linux browser checks. Publication, public assets/feed/source, and actual 1.5.0-to-1.5.1 updater checks passed. The user requested the ability to find and protect unwatched movies/shows/episodes. Ongoing public source and release publication remain authorized.
- The dashboard defaults to All watch states. Unwatched (not started) is a display filter; it does not enable deletion. Keep the prior Started filter available.
- Selection is independent of deletion eligibility. Row/page checkboxes select any unprotected movie/show/episode for Never delete. The selection map retains each report row across pages. Ordinary bulk deletion filters those snapshots through existing completed-only eligibility before creating a fresh native preview. Do not broaden AllowUnwatched or change saved viewing data. Refresh selected row snapshots on successful report reload.
- Keep protected rows out of selection and inherited show protection intact. The 1.5.1 dashboard controller requires watchStateHelp to reject old cached HTML; retain existing script aliases.
- The unpublished next-patch fixture is 1.5.2. Public 1.5.1 must be built from the actual maintained source, never the historical 1.5.0 source's same-numbered fixture. Post-publication transport checks pin the actual public 1.5.0 updater.
