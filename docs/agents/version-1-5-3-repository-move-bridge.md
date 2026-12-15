# Version 1.5.3 repository-move bridge

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Version 1.5.3 repository-move bridge

- Unpublished patch 1.5.3 prepares for the transfer of this repository to the TechSavageWorks organization. It changes only updater trust (both owners, bounded feed redirects, github.com owner-to-owner download redirect) and release scripting (publish to $GITHUB_REPOSITORY; release notes from docs/CHANGELOG.md, read before tagging). Plugin ID, AppId, assembly name, feed URL, and manifest links are unchanged. Test-only next-patch fixture is 1.5.4.
- Publish 1.5.3 and let installations take it before the repository is transferred. Copies older than 1.5.3 reject the new owner's URLs.
