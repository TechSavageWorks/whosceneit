# Current compatibility and synchronization work

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Current compatibility and synchronization work

- Published repair: 1.3.0. The new screenshot identifies MissingMethodException for ILibraryManager.FilterItemsToIdsForUser(BaseItem[], User). Current Emby documents a different overload. Use GetItemList with InternalItemsQuery(selectedUser), an exact ItemIds filter, EnforceContentRestriction, and preserved SDK collection defaults. Never bypass visibility to work around SDK differences.
- The user requested Sonarr/Radarr deletion synchronization and added the SDK error as another issue to fix. Keep optional server-configured integrations disabled until URLs/API keys are supplied. Enabled connections require one exact path/size match; Sonarr must cover every episode in a shared file within the selected Emby numbered range. Never match by title alone or delete a Sonarr series for an episode selection.
- Unmonitor/verify first, then revalidate and delete through native Emby, then verify remote cleanup. Radarr DELETE must keep deleteFiles=false. Report Emby deletion separately from external outcomes; there is no atomic transaction across apps and no media rollback. Never automatically replay mutations after a lost response. Cache a failed read for the batch and retain only frozen targets after preview.
- API keys are stored through native plugin configuration, never returned by the integration API or placed in URLs/logs/artifacts. All integration endpoints require native Admin; settings save is blocked during deletion. Only synthetic HTTP/settings/media fixtures may run during development. Do not connect to or delete from real Sonarr/Radarr instances without the user's specific target-server instruction.
- Keep the versioned dashboard resource in Plugin.GetPages and HTML aligned with the application version. Preserve the old script alias and show a reload notice for outdated HTML.
