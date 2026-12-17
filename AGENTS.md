# Who Scene It - read first

## Where the full rules are

This file holds only what every change needs. The detailed rules, gotchas and feature notes that used to be here were moved word for word to [`docs/agents/`](docs/agents/README.md) on 2026-12-15; they still apply. **Before you change a feature, search `docs/agents/` for the feature, file or function you are touching and read what it says.** New detailed rules go there too, as numbered rules in `docs/agents/rules/` with a line in [the index](docs/agents/README.md); keep this file under 16,000 characters (CI checks it, `docs/REPOSITORY_STANDARDS.md` section 5).

## Standing release rules

Follow the [shared release standard](https://github.com/TechSavageWorks/.github/blob/main/docs/CROSS_AGENT_HANDOFF.md#standing-release-rules) for every release. Where this app ships on Windows, build, validate, sign as required, publish, and verify its Windows release before starting the related README, tour, screenshots, or demo. Required release metadata stays in the release path. For apps without a Windows deliverable, ship the primary deliverable first.

Reduce runner wait, reuse only matching verified results, cache pinned dependencies and compiler outputs where safe, and run independent work in parallel. Aim for 5–8 minutes from release start to verified publication where feasible, without skipping required tests, signing, or platform checks.

Read this file and DEVELOPMENT_HANDOFF.md before editing. Then inspect the current repository, release feed, and releases. This is an Emby Server plugin, not a Windows desktop executable, PowerShell app, hosted website, or Jellyfin plugin.

## Scope and baseline

- Repository: https://github.com/TechSavage1989/whosceneit
- The repository was public with only an initial README at commit c653762c30b37f3bb72ea3a3ac6b68aa7e8eb4b5 when work began.
- Latest maintained/published application: 1.5.2 preview, tag v1.5.2 at 8379e23ce8a55f5d596d2a33961f1b2001468316. Hosted Windows/Linux each passed 87 compiled checks; Linux passed 42 browser checks. Publication 40241415852 succeeded. All six public assets, canonical feed, 63 source files/69 preview hashes, and actual public 1.5.1-to-1.5.2 memory-loaded SDK updater installation/cleanup are verified, including every saved rule field and both state files. Live Emby/Sonarr/Radarr deletion and native event delivery remain unverified.
- User-confirmed working baseline: 1.0.0, tag v1.0.0 at 59d6cfe49406446ee76ca52abc5dd40cc8e91d9a. The user confirmed it works on October 25, 2026. Version 1.1.0 adds the explicitly requested media deletion feature.
- Public source publication and release publication require the user's explicit approval. A repository URL alone does not override that instruction. Do not change visibility, create credentials, or embed tokens.
- Preserve the stable assembly name and installed filename WhoSceneIt.dll and plugin ID b6405a2e-52e6-4218-a014-00a46a65f1f8 across versions. Use the assembly's actual installed location for updates so custom filenames survive.
- Keep reports read-only. The user explicitly approved individual and bulk deletion of watched media and publication of the new build. Deletion must use Emby's native policy checks and library deletion API, an administrator-bound expiring preview, exact-path revalidation, explicit checkbox confirmation, and progress/error reporting. Never delete a TV show folder to implement watched-episode deletion. Never grant permissions or change watch state to make an item eligible. Every plugin endpoint must require Emby's native Admin role.
- No server setup, Codex CLI automation, unattended workers, payment setup, or API-account setup. GitHub CI and an explicitly invoked release workflow are part of the requested build/release scope.

## Build and test

Use .NET SDK 8 or newer. The plugin must target netstandard2.0. Emby supplies its own runtime and SDK assemblies; install only WhoSceneIt.dll.

    dotnet build src/WhoSceneIt/WhoSceneIt.csproj -c Release
    python scripts/test.py --real-timer
    npm ci
    npx playwright install chromium
    npm run test:ui -- --real-timers
    python scripts/package.py

The C# test runner generates an unpublished next-patch DLL to exercise upgrades from the current version (1.5.4 for the 1.5.3 source). Never publish a test-artifacts fixture. Version 1.5.3 must be built from this source; never publish an upgrade-test fixture. The real timer test takes about five minutes. Browser tests use synthetic data and never connect to a user's Emby server. After publication, --published-upgrade reproduces the public 1.0.0 memory-loaded entry-point failure and one-time manual bootstrap, then exercises the actual public 1.5.1 memory-loaded updater installing the current release, preserving complete saved-rule state and its backup. It never starts Emby.

CI's Windows leg runs on the self-hosted runners (`[self-hosted, Windows, server2025]`) when `USE_SERVER2025` is on. Their service accounts are not admin, so tool installs must go to writable folders: `setup-dotnet` gets `DOTNET_INSTALL_DIR` under `runner.tool_cache` (it otherwise tries `C:\Program Files\dotnet` and fails). `actions/setup-python` runs the python.org installer, which needs admin rights, so on Windows `scripts/install-python.ps1` puts the pinned nuget.org CPython (SHA-256 checked) into the tool cache instead; a new Python version needs its new hash. Keep the fork-PR guard that keeps forks off those runners.

## Updates and releases

- User-reported 1.0.0-to-1.1.0 installation failed because the entry point used an empty Assembly.Location. Emby may load DLL bytes into memory. The previous explicit-target fixture missed this. Keep the patched lazy target provider and PluginPathResolver: prefer matching native IPlugin.AssemblyFilePath, then a unique matching DLL in PluginsPath, and reject wrong/duplicate/shadow-cache targets. Affected old installations need a manual DLL replacement once; do not claim a feed change repairs already loaded old code.
- Feed: https://raw.githubusercontent.com/TechSavage1989/whosceneit/main/update-manifest.json
- Repository move (1.5.3 bridge): the repository will move from the TechSavage1989 account to the TechSavageWorks organization with the same name. From 1.5.3 the updater trusts exactly these two owners (UpdateIntegrity.TrustedRepositories, case-sensitive like the rest of the URL checks): the manifest Repository with release links under that same repository, github.com release-download hops under either owner (GitHub's old-to-new redirect), and at most three raw.githubusercontent.com feed redirects under either owner's /whosceneit/ path. Every other owner, host, scheme, port, and extra hop is rejected. Keep UpdateIntegrity.Repository, FeedUrl, and package.py's manifest Repository/links on TechSavage1989 until installations older than 1.5.3 no longer matter: they accept only that owner and rely on GitHub's redirects. scripts/release.py publishes to $GITHUB_REPOSITORY (either owner only).
- Use three-part release versions, four-part matching assembly/file versions, and immutable vMAJOR.MINOR.PATCH tags. Never replace assets under a published version.
- The server-owned timer checks on startup and every five minutes. Browser focus checks require two minutes since the last attempt; manual checks have a 30-second cooldown. Preserve single-flight, ETags, cached results, backoff, and Retry-After behavior.
- No automatic downloads or unsolicited restarts. Installation is an explicit administrator action. Block installation/restart during playback, library scans, running scheduled tasks, and active plugin reports.
- Validate the exact repository, HTTPS URLs and redirect hosts, size, SHA-256, PE DLL header, assembly name, and version. A digest is not publisher signing. Updates use a single DLL, never an archive.
- Stage on the destination filesystem, verify before and after atomic replacement, restore the old DLL on replacement failure, and retain one rollback DLL in Emby's data directory. The updater must never remove settings or media data. The separately confirmed media-deletion feature has no media rollback.
- Do not claim an Emby update is healthy merely because a file was replaced. Disclose the limits of server load checks, browser checks, and platform testing.
- The release workflow is manually invoked after approval. It creates a draft, uploads and verifies all assets, publishes, verifies the public DLL hash, then advances the feed. No feed may point at a missing asset.

## Handoff and validation

Update DEVELOPMENT_HANDOFF.md, docs/CHANGELOG.md, and docs/VALIDATION.md after meaningful changes. Record source/ref, version, feed, settings/data paths, checks actually performed, and limitations. Keep credentials, runtime downloads, test servers, local absolute paths, and test data out of release artifacts.

Automated Emby startup validation was blocked by automatic approval review because Emby attempted an external public-IP lookup. Do not bypass that rejection or silently repeat the blocked test. The user subsequently confirmed 1.0.0 works. Automated live Emby deletion/authentication/restart, loaded-DLL behavior on Windows, and Docker/NAS remain unverified. SDK and temporary-file deletion checks do not constitute a real-library deletion test. See DEVELOPMENT_HANDOFF.md for release state and exact checks.

## Repository layout contract

Keep the root limited to the entries in `scripts/check_layout.py`. Put implementation in the existing source directories, tests in `tests/`, automation in `scripts/` or `tools/`, and longer documentation/evidence in `docs/`. Do not add generated builds, logs, dependency trees, or versioned notes to the root. Any deliberate layout change must update the guard, all build/test/package path consumers, and this handoff in the same change. Run `python scripts/check_layout.py` before committing; CI and packaging enforce it. Preserve public executable/DLL/archive names and update endpoints.

## Repository standards (all contributors and AI tools)

This repository follows the shared TechSavage1989 standard in [`docs/REPOSITORY_STANDARDS.md`](docs/REPOSITORY_STANDARDS.md), the same file in every app repository. Read it before changing anything. In short:

- **README:** centered header (real icon, one `<h1>`, tagline, quick links Download · Get started · Features · Screenshots · Updates · Development, hero image), then the standard section order. Update it in the same pull request as any user-visible change.
- **Screenshots:** real captures with fictional data in `docs/images/` (`hero.png` + kebab-case names). Recapture any screenshot a UI change makes stale, in the same pull request.
- **Layout:** compact root; respect the root allowlist and checks above. Never commit build output, binaries, archives, logs, caches or secrets.
- **Branches:** short-lived `feat/` `fix/` `docs/` `chore/` `release/` branches, one focused change per pull request, merge only on green checks, delete the branch after merging.
- **Instructions:** this file is the single source of project rules for every tool; `CLAUDE.md` imports it. Add new rules and gotchas here.

Where this file's project-specific rules differ from the shared standard, this file wins; an enforced check script wins over both.

## Cloud agent handoffs

For Claude Code and Codex Cloud, follow the [shared handoff standard](https://github.com/TechSavageWorks/.github/blob/main/docs/CROSS_AGENT_HANDOFF.md). Record approved project scope in the issue or draft PR before editing. Push small, reviewed checkpoints during the work and before long builds; include actual test results, blockers, and the next step. Have one writer per task branch, and preserve this repository’s existing release rules. The GitHub checkpoint captures pushed work only.

## Moved topics

- [Version 1.5.3 repository-move bridge](docs/agents/version-1-5-3-repository-move-bridge.md)
- [Version 1.5.2 rule list and preservation work](docs/agents/version-1-5-2-rule-list-and-preservation-work.md)
- [Version 1.5.1 unwatched protection work](docs/agents/version-1-5-1-unwatched-protection-work.md)
- [Version 1.5.0 protection and cleanup work](docs/agents/version-1-5-0-protection-and-cleanup-work.md)
- [Current deletion-option work](docs/agents/current-deletion-option-work.md)
- [Current compatibility and synchronization work](docs/agents/current-compatibility-and-synchronization-work.md)
- [Deletion feedback repair](docs/agents/deletion-feedback-repair.md)
- [Report-query repair](docs/agents/report-query-repair.md)
- [Watch-progress behavior](docs/agents/watch-progress-behavior.md)
