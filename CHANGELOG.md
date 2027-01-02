# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.16.15] - 2027-01-02

### Changed

- SQLite gem bumped from 2.10.2 to 2.12.0, which moves the bundled SQLite from 3.54.1 to 3.55.0. Zeitwerk bumped from 2.8.3 to 2.8.4.
- Test-only: WebMock 5.1.0 to 6.0.0 and Mocha 3.1.0 to 4.0.0.

## [1.16.14] - 2026-12-28

### Security

- Puma bumped from 8.2.0 to 8.2.1, which stops a client sending very small chunked request bodies from stalling other requests ([GHSA-g9rf-rjhq-wqqj](https://github.com/puma/puma/security/advisories/GHSA-g9rf-rjhq-wqqj), high).

## [1.16.13] - 2026-12-28

### Security

- Ruby bumped from 4.0.7 to 4.0.10 (`.ruby-version`, Dockerfile default), which fixes seven memory-safety flaws in Regexp and String case conversion, including CVE-2026-132825. See the [Ruby security advisory](https://www.ruby-lang.org/en/news/2026/11/18/multiple-vulnerabilities-in-regexp-and-string/).

### Changed

- Includes the Dependabot gem and DaisyUI updates merged since 1.16.12.

## [1.16.9] - 2026-11-02

### Fixed

- Short-lived upstream outages no longer page `#app-status`. Reddit's `/sync` rate limiting (`429 M_LIMIT_EXCEEDED`) and network blips (`Faraday::ConnectionFailed` and friends) routinely outlast the ~1 minute in-tick backoff and then clear on their own, which still produced a "Sync loop gave up after retries" CRITICAL each time. Transient upstream errors now only alert once the outage has lasted 10 minutes; streaks that clear sooner recover quietly with no CRITICAL and no "Sync recovered" INFO. Unexpected errors still alert immediately.

## [1.16.8] - 2026-10-29

### Fixed

- Reddit's Matrix homeserver answering `/sync` with `429 M_LIMIT_EXCEEDED` ("This server is handling too many sync requests") no longer posts a "Sync loop crashed" CRITICAL to `#app-status` plus a "Sync recovered" INFO to `#app-logs` on every occurrence. 429s now raise `Matrix::RateLimited` and are retried in-tick with the same backoff as 5xx errors, honoring the server's `retry_after_ms` hint when present. An alert only fires if the rate limit outlasts the full backoff budget.

## [1.16.7] - 2026-10-23

### Changed

- Ruby bumped from 4.0.6 to 4.0.7 (`.ruby-version`, Dockerfile default). Bundler and all gems updated to their latest versions.

## [1.16.6] - 2026-10-16

### Fixed

- A failed Matrix token auto-refresh no longer floods `#app-logs` while the bridge is paused. The refresh is retried at most every 5 minutes instead of every tick, and the "Auto-refresh failed" warning is only posted when the error message changes.

## [1.16.5] - 2026-10-10

### Security

- Bumped transitive `source-map-js` 1.2.1 → 1.2.2 (via `@tailwindcss/cli`) to fix an event-loop DoS in indexed source-map section offsets (Dependabot alert #4). Build-time only; no JS ships in the runtime image.

## [1.16.4] - 2026-10-04

### Changed

- Dependency bumps: `activemodel`/`activerecord`/`activesupport` 8.1.3.1 → 8.1.4, `faraday` 2.14.3 → 2.14.4, `bigdecimal` 4.1.2 → 4.1.3, `json` 2.21.2 → 3.0.2, and `daisyui` 5.7.16 → 5.7.47.

## [1.16.3] - 2026-09-02

### Changed

- Bumped Ruby to 4.0.6 (`.ruby-version`, `Dockerfile`) and Bundler to 4.0.20, and updated all other gem dependencies to their latest compatible versions (notably `rubocop` 1.88 → 1.90, `sqlite3` 2.9.5 → 2.9.6, `rack` 3.2.6 → 3.2.7, `webmock` 3.26.2 → 3.26.4).
- CI now reads `.ruby-version` and passes it as a `RUBY_VERSION` Docker build-arg instead of relying solely on the `Dockerfile`'s hardcoded default, so a future Ruby bump only needs to touch `.ruby-version` to affect the published image.
- Fixed a new `Style/DirectiveScope` rubocop offense (from the rubocop 1.90 upgrade) by switching three single-statement `# rubocop:disable`/`# rubocop:enable` pairs to `# rubocop:disable-next`.

## [1.16.2] - 2026-08-07

### Changed

- Dependency bumps: `activemodel`/`activerecord`/`activesupport` 8.1.3 → 8.1.3.1, `i18n` 1.14.8 → 1.15.2, `json` 2.19.9 → 2.21.2, `zeitwerk` 2.8.2 → 2.8.3, `daisyui` 5.7.4 → 5.7.15, and the `docker/login-action` CI action v4.5.2 → v4.6.0.

## [1.16.1] - 2026-08-01

### Changed

- Dependency bumps: `concurrent-ruby` 1.3.7 → 1.3.8, `discordrb` and `discordrb-webhooks` 3.7.2 → 3.8.0, `@tailwindcss/cli` 4.3.1 → 4.3.3, `daisyui` 5.5.23 → 5.7.4, and `docker/login-action` v4 → v4.5.2 in CI.

## [1.16.0] - 2026-06-19

### Added

- Category spillover for Discord's 50-channel-per-category limit. When the "Reddit DMs" category fills, the bridge auto-creates overflow categories (`Reddit DMs 2`, `3`, … derived from the primary category's name) and routes new `#dm-*` channels there instead of silently dropping them. Each overflow category copies the primary category's permission overwrites, so it stays private and its channels inherit those perms. New `Discord::CategoryAllocator` detects the `CHANNEL_PARENT_MAX_CHANNELS` 400, mints the next category, persists the IDs in `discord_dms_spillover_category_ids`, and retries. A new `Auto spillover categories` toggle in `/settings` (on by default) gates it; when off, a full category warns loudly rather than dropping the DM. If the guild-wide 500-channel cap is hit, a critical `#app-status` alert fires instead of a silent drop. Fixes #17.
- History cutoff levers in `/settings`: a rolling `History lookback (days)` and an absolute `History cutoff date`, usable separately or together (the later boundary wins). Events older than the cutoff are skipped before a Room or channel is created, so old dormant DMs don't each claim a Discord channel on the initial sync. Blank/0 = bridge everything (the default). Explicit per-room "Restore history" / unarchive backfills bypass the cutoff.
- Setup guide now has a "Step 06 · Reddit session" section walking through grabbing the `reddit_session` cookie and pointing to the auth page, so the Reddit half of setup isn't easy to miss.

### Changed

- The bot invite now requests the **Manage Roles** permission so spillover categories can copy your private category's permissions. Existing installs must re-invite the bot (Step 03 of the setup guide) before spillover can keep overflow categories private.
- Full resync now restores archived rooms too: it unarchives and rebuilds them so a from-scratch resync is complete. Ended (terminated/hidden) chats still stay hidden until explicitly restored.
- Rebuild and full resync now log each per-room failure to the journal (`/events` + `#app-logs`) instead of only returning an error count, so a batch of failures is diagnosable.

## [1.14.2] - 2026-05-12

### Fixed

- iOS Safari no longer renders the pause / resume / log-out / warning glyphs (`⏸`, `▶`, `↪`, `⚠`) as blue Apple Color Emoji. The eight occurrences across `layout.erb`, `dashboard.erb`, and `actions.erb` now carry the Unicode Text Variation Selector (U+FE0E) immediately after the glyph, which forces text-style rendering across iOS Safari, macOS Safari, Chrome, and Firefox. macOS Safari was already rendering them as text from the system font; iOS would substitute the emoji font without an explicit hint. The fix is byte-level (HTML entity), no CSS change, and has no visual effect on platforms that already rendered the glyphs as text.

## [1.14.1] - 2026-05-12

### Fixed

- PWA test job no longer 404s on a fresh checkout. `test/test_helper.rb` now stages the runtime-served `app/assets/built/` payload at boot (symlinks the committed icon PNG sources into `built/icons/`, touches a stub `application.css` if Tailwind hasn't run). Previously the PWA route tests assumed a prior local build, which v1.14.0's CI run did not have. v1.14.0 never shipped a published image as a result; v1.14.1 is the first release on the PWA branch.

## [1.14.0] - 2026-05-12

### Added

- Web admin UI is now an installable Progressive Web App. New `/manifest.webmanifest`, `/sw.js`, and `/offline.html` ship from `app/assets/`, served by explicit Sinatra routes so each carries the right content-type (`application/manifest+json` for the manifest, `Cache-Control: no-cache` for the service worker). Chrome/Edge/Firefox install it from the address-bar prompt; Safari's "Add to Dock" (macOS) and "Add to Home Screen" (iOS) use the new 180×180 `apple-touch-icon` and the `apple-mobile-web-app-*` meta tags. Android adaptive-icon renderers use a maskable 512×512 variant with safe-zone padding.
- Offline-aware fallback. The service worker uses network-first for navigation requests and falls back to the styled `/offline.html` ("Bridge unreachable") page only when the network rejects. Same-origin static assets (CSS, icons, manifest) are cache-first; POST and cross-origin requests are pass-through and never cached, so data is never shown stale.
- `bin/build-icons` regenerates new PWA icon sizes (180, 192, plus a 512-maskable variant with ~20% transparent safe-zone padding) from `app/assets/icon.svg` alongside the existing 128/256/512/1024 exports.

### Changed

- PWA + stylesheet cache invalidation is now tied to the project `VERSION`. The service worker's cache name uses a `__BUILD_VERSION__` token that the `/sw.js` route substitutes from `Bridge::BuildInfo.version` at request time. The layout references `/application-<version>.css`, served by a new Sinatra route that returns the real stylesheet with `Cache-Control: public, max-age=31536000, immutable`. Every `VERSION` bump rotates both URLs automatically, so installed PWAs and regular browsers both pick up CSS changes on next reload without manual cache-clear or a separate `sw.js` constant bump.

### Notes

- Service workers register only on HTTPS or `localhost`. Operators running the bridge over plain LAN HTTP will see no PWA install affordance or offline behavior — terminate TLS at the reverse proxy or use Tailscale Funnel / cloudflared to get a secure context.

## [1.13.0] - 2026-05-11

### Added

- Supervisor now emits a single `Sync recovered after N failed attempts (Xh Ym)` info line to the journal once a tick succeeds after one or more failed ticks. Bookends the existing `Sync loop gave up after retries` CRITICAL so the `/events` page (and `#app-logs` via the Discord logger) has a clear close-of-incident marker. Previously the only signal that an outage cleared was the *absence* of new CRITICALs.

### Changed

- Supervisor de-dupes repeated CRITICAL alerts during sustained upstream outages. Within a single tick the backoff wrapper already collapses N retries into one alert, but a multi-hour Reddit-side incident (e.g. Synapse intermittently returning `M_INVALID_ARGUMENT_VALUE: unable to get streaming token`) would previously fire one identical CRITICAL per tick, roughly every 65 seconds, for the duration of the outage. The supervisor now alerts only on the *transition* into a given failure mode; a different error message or a recovery in between resets the gate.

## [1.12.6] - 2026-04-26

### Changed

- Bumped Ruby to 4.0.3 across `.ruby-version`, `Dockerfile`, and the docs/badges that name a specific runtime version. The container image build now pulls `ruby:4.0.3-slim` as its base layer.
- Dropped the `ruby "..."` directive from `Gemfile`. `.ruby-version` is the single source of truth for the required Ruby version; bundler reads it directly and the Gemfile pin was just a duplicate that had to be kept in sync.
- Refreshed transitive gems via `bundle update --all`: `bigdecimal` 4.1.1 to 4.1.2, `http-cookie` 1.1.4 to 1.1.6, `irb` 1.17.0 to 1.18.0. No first-party dependencies moved.
- Unraid Community Applications template moved to a dedicated repository at [mmenanno/unraid-templates](https://github.com/mmenanno/unraid-templates) per Squid's [Docker FAQ submission requirements](https://forums.unraid.net/topic/57181-docker-faq/#comment-566084) (CA expects template XML to live in a repo separate from the upstream project source). New raw URL: `https://raw.githubusercontent.com/mmenanno/unraid-templates/main/reddit_chat_bridge.xml`. `<Category>` updated to the official Unraid CA values (`Network:Messenger Tools:System Status:Stable`).

## [1.12.5] - 2026-04-26

### Fixed

- Web app boot no longer crashes every request with `ArgumentError: invalid secret: 0, must be >=64` when `SESSION_SECRET` is defined as an empty string in the environment. Unraid's template (and `docker-compose` with `environment: SESSION_SECRET:`) ships the var blank when the operator leaves the field empty, and Ruby's `||` chain treated `""` as a value. The session_secret resolver now uses `.presence` so a blank ENV value falls through to the persisted AppConfig value (or auto-generates one on first boot, the documented behavior).

## [1.12.4] - 2026-04-26

### Added

- Container now honors `PUID`, `PGID`, and `UMASK` env vars at startup. Defaults match the previous baked `USER 1000:1000` behavior when unset, so existing deployments are unchanged. Unraid users can set `PUID=99 PGID=100` to align with the host's `nobody:users` and skip the manual `chown` step.
- New `bin/init` entrypoint runs as root, adjusts the `app` user's uid/gid to match `PUID`/`PGID`, chowns `/app/state` and `/app/log` only when their current owner doesn't match, applies the requested umask, then drops privileges via `gosu` before exec'ing `bin/start`.
- Unraid Community Applications template at `.github/unraid/reddit_chat_bridge.xml`. Defaults to `PUID=99 PGID=100` so `/mnt/user/appdata/reddit_chat_bridge` works out of the box. The raw URL is `https://raw.githubusercontent.com/mmenanno/reddit_chat_bridge/main/.github/unraid/reddit_chat_bridge.xml`; submission to the Unraid forum's "Adding New Applications" thread is the next step.

### Changed

- Dockerfile drops the static `USER 1000:1000` directive; the container starts as root and `bin/init` handles the privilege drop. `gosu` added to the runtime image (~1.5 MB).
- `README.md` docker run example drops `--user 1000:1000`. Existing host directories owned by `1000:1000` keep working under the new defaults; the entrypoint chowns automatically when ownership differs.
- `docker-compose.yml` drops the `user: "1000:1000"` pin and gains a commented-out `environment:` block showing `PUID`/`PGID`/`UMASK`.
- `bin/init` falls back to a no-privilege-drop path when started under a forced `--user` flag (or compose `user:`), so operators who explicitly pin runtime uid still get a working container.

## [1.12.3] - 2026-04-26

### Added

- `/resync` slash command restored after a one-version detour. The command was removed in 1.12.0 on the assumption it overlapped fully with `/rebuild`, but the niches it covers are real: re-fetching pending invites in one shot, and re-establishing a fresh sync baseline in the rare cases where the checkpoint is stale. `/rebuild` is per-room `/messages` backfill (heavier hammer, doesn't touch invites or sync state). `/resync` is the lighter "I think the sync state itself is off" lever. The Discord embed now also surfaces the cadence so operators know what "next /sync" means.

### Changed

- `/status` description now includes a **Cadence** line surfacing the bridge's `/sync` rhythm: long-poll with a 10-second idle timeout (real-time when events arrive). Previously the cadence was implicit; operators had to guess what "next iteration" meant.
- Web UI `/actions` Resync card copy clarified: explains the 10-second long-poll cadence, names the situations where Resync uniquely helps (sync-state staleness, pending-invite re-fetch), and steers the operator toward Rebuild for the more common "missing events" case.
- README Slash-command reference: `/resync` row restored, `/status` row mentions the new cadence line, and a paragraph after the Global commands table explains the long-poll model so the cadence vocabulary is consistent across the Discord embed and the docs.
- Bot-setup guide's "Use Slash Commands" example list updated to include `/resync` again.

## [1.12.2] - 2026-04-26

### Changed

- Dockerfile: collapsed five small `COPY` layers in the final stage (lib, app/views, db/migrate, bin/start, config.ru+Gemfile+Lock+VERSION) into one consolidated layer via an intermediate `source` stage. Each of those was shipping under 10 KB compressed, where per-layer overhead exceeded the content. The legitimately-separate layers (gems, icons, grain.png, application.css, useradd) are unchanged. Pulls now fetch one ~80 KB layer instead of five tiny ones, with the same cache invalidation semantics on view-edit / lib-edit / lockfile-bump.

## [1.12.1] - 2026-04-26

### Changed

- CI release-notes step now falls back to the `## [Unreleased]` section when `## [<VERSION>]` doesn't exist in `CHANGELOG.md`. Previously the awk extract returned an empty body in that case, so the GitHub Release showed only the Container image trailer (no actual changelog). Future releases get useful notes even if the changelog wasn't sectioned before the VERSION bump.
- `/status` embed restructured to scan more cleanly: sync state and Matrix auth move into the description, last sync batch and Reddit cookie become block-style fields (one per row) so long timestamps no longer wrap awkwardly across an inline 3-column layout, and the bridge version moves to the embed footer.
- Web UI surfaces (Actions page, Settings page, bot-setup guide) and README updated to reflect the slash-command surface change shipped in 1.12.0: `/resync` and `/test_discord` no longer in the global slash command list (still on the `/actions` page as web-only buttons), `/unarchive` and `/restore` added.

## [1.12.0] - 2026-04-26

### Added

- New `/unarchive <query>` slash command. Substring-fuzzy-matches the query against archived rooms' Reddit usernames and surfaces an action-row picker: zero matches returns an error embed, one match jumps to a Yes/Cancel confirm, multiple matches present a numbered button list (capped at 4 + Cancel) where each click drops into the same confirm. Confirm calls `Admin::Actions#unarchive_room!(backfill: true)` so the operator gets a fresh channel with recent history preloaded.
- New `/restore <query>` slash command. Counterpart of `/unarchive` for terminated (hidden) chats. Same fuzzy + confirm flow; calls `Admin::Actions#restore_chat!`.
- `/status` now surfaces a colored description warning when the Reddit cookie is within 7 days of expiry (yellow), within 24h (red), or already expired (red). The cookie field also shows a relative "Nd left" alongside the absolute ISO timestamp.
- Shared `Discord::Colors` module + `Discord::SlashEmbed` builder. Slash command responses now render as ephemeral embeds in the bridge's color palette (ember/moss/rust/amber/slate) instead of plain content strings.

### Changed

- Every slash command response is now an ephemeral embed instead of a plain content string. Commands use level-appropriate colors (success / info / warn / error / diagnostic) and structured key-value fields where they have multiple data points to surface (e.g. `/status`, `/room`, `/reconcile`, `/rebuild`, `/refresh`).
- `/reconcile` reports a four-way breakdown: `renamed`, `unchanged`, `skipped`, `errors`. Previously every room that went through the rename code path was counted as "renamed", even when Discord already had the right name and no API change happened. `Reconciler#reconcile_room` now fetches the current channel state and short-circuits to `:unchanged` when slug+topic already match. Idempotent re-runs now report 0 renamed instead of misleadingly inflated counts.
- `/rebuild` no longer touches archived or terminated rooms. Previously the iteration was unscoped, so backfill ran against archived rooms, and the Poster auto-unarchives on the first event it sees, which silently un-archived every archived room. The rebuild stat now includes a `Skipped (archived/hidden)` count alongside `Refreshed` and `Errors`.
- `Matrix::InviteHandler#find_preview_body` now tries multiple event-type shapes (`m.room.message` first, then `com.reddit.chat.type`, then any event with a non-empty `content.body` as a last-resort fallback). When no preview is extracted, the handler journals the event types it saw under source `invite_handler` so the operator can inspect `/events` and identify a future Reddit shape change. Addresses the missing message-snippet on Discord message-request cards.
- `/status`, `/ping` now include the bridge version (`v<VERSION>`) for at-a-glance build identification.
- `Discord::MessageRequestNotifier` color constants moved to the shared `Discord::Colors` module so embed identity is consistent across all bridge-authored Discord messages.
- CI now skips the per-arch build matrix and the publish job entirely on release-irrelevant pushes. The exemption covers docs (`*.md`, `LICENSE`), any path under `.github/**` (workflows, dependabot config, issue templates, screenshot assets), and any path under `.githooks/**` (local pre-push hook, not in the runtime image). None of those affect the released container image, so re-running both arch builds and re-pushing the same manifest list was wasted work. The same set of paths is also exempt from the `VERSION` bump rule, both in CI and in the local pre-push hook. `version-bump-check` exposes a `skip_build` output that downstream jobs gate on. Dependabot exemptions still rebuild, since `Gemfile.lock` and `package-lock.json` bumps do affect the image.
- CI: bumped `actions/upload-artifact` from v4 to v7 and `actions/download-artifact` from v4 to v8, both of which moved to Node 24. Resolves the Node 20 deprecation warnings GitHub now emits on every run.

### Removed

- `/resync` and `/test_discord` removed from Discord. Both remain accessible from the web UI's `/actions` page, which is the right surface for them: `/test_discord` posts to `#app-status` to verify Discord works, but the slash command itself reaching the bridge already proves that; `/resync` (clear sync checkpoint) is rarely needed and overlaps with `/rebuild` for the typical recovery scenarios. Operators with the previous workflow should re-register slash commands after deploying so Discord drops them from autocomplete.

## [1.11.6] - 2026-04-26

### Added

- Multi-arch GHCR images. Every release now publishes `linux/amd64` and `linux/arm64` under one manifest list, so Docker resolves the right arch automatically when you `docker pull` on a Pi, NAS, ARM VPS, or Apple Silicon Mac.
- GitHub Release bodies now include a "Container image" trailer with both a tag-based and a digest-pinned `docker pull` command, plus a link to the GHCR package page.

### Changed

- CI release pipeline split into a per-arch matrix (`build-per-arch`) and a manifest-merge job (`publish`). The matrix uses GitHub's free native ARM runner (`ubuntu-24.04-arm`) instead of QEMU emulation, so wall-clock for the release stays close to the previous amd64-only timing.
- Per-arch images are pushed by digest (`push-by-digest=true`); only the manifest list carries the human-readable tags (`:latest`, `:v<version>`, `:sha-<short>`). Standard multi-arch convention; produces two intentionally-untagged digest-only entries in GHCR per push that the manifest list points at.

## [1.11.5] - 2026-04-26

### Added

- README Screenshots section now includes the Discord side: a bridged `#dm-*` channel showing the persona-rewritten webhook posts under each sender's Reddit identity, and a message-request card from `#message-requests` showing the Approve/Decline workflow. Reddit usernames and avatars are blurred for privacy.
- Screenshots section split into "Admin web UI" and "Discord side" subsections.

## [1.11.4] - 2026-04-26

### Added

- README Screenshots section showing the admin web UI's dashboard, bot-setup wizard, auth page, and operator controls (`/actions`) in a 2x2 grid. PNGs live in `.github/assets/screenshots/` and are captured by driving Playwright against an isolated local bridge instance with a temp database.

## [1.11.3] - 2026-04-25

### Fixed

- CI `Tag release` step now checks the remote (`git ls-remote --exit-code`) instead of the local clone (`git rev-parse`). The runner's checkout doesn't fetch tags, so the local check always claimed the tag was missing and the subsequent push failed when the remote already had it. Every docs-only push triggered this. The release step is now idempotent against pre-existing remote tags.

### Changed

- Documentation: split `CONTRIBUTING.md` out of `README.md` so the README focuses on what the bridge does and how to run it. Architecture diagrams, local development setup, stack list, and the contribution conventions live in `CONTRIBUTING.md`. Redundant License section dropped from the README; the badge and `LICENSE` file remain authoritative.
- Documentation: dropped Contributing and Security sections from the README. GitHub auto-surfaces `CONTRIBUTING.md` and `SECURITY.md` in the contributors sidebar and the Security tab respectively, so the README pointers were redundant.
- Documentation: hoisted the Slash command reference up so it follows Features. Reads as a feature showcase rather than a deep-dive after setup.
- Repository: backfilled git tags for every historical `VERSION` value (`v1.0.0` through `v1.11.0`) so GitHub's Releases page and the version compare links in this changelog now resolve.

## [1.11.2] - 2026-04-25

### Fixed

- CI `version-bump-check` job now also exempts pushes whose every non-merge commit in the diff range was authored by dependabot. The original actor check fired only on dependabot's PR-branch runs, not on the merge-to-main run (where `github.actor` becomes the merger).

### Changed

- Dependencies: rubocop family (rubocop, rubocop-minitest, rubocop-performance, rubocop-thread_safety) bumped via dependabot.
- Dependencies: minitest bumped from 5.27.0 to 6.0.5 via dependabot.
- Dependencies: npm frontend group bumped via dependabot.

## [1.11.1] - 2026-04-25

### Added

- `SECURITY.md` describing the private-disclosure channel, supported versions, and in-scope and out-of-scope categories.
- `CHANGELOG.md` (this file), seeded retroactively from `VERSION` bump commits.
- `.github/dependabot.yml` covering bundler, npm, github-actions, and docker ecosystems with grouped patch and minor updates.
- `.github/assets/screenshots/` directory with a README documenting the expected screenshot filenames and capture conventions. Screenshots themselves land as a follow-up.
- CI: `build-and-push` now pushes a matching `v<version>` git tag and creates a GitHub Release whose body is sourced from this changelog.
- CI: new `version-bump-check` job enforces the `VERSION` bump rule on GitHub, with carve-outs for dependabot authorship and docs-only diffs.

### Changed

- `.githooks/pre-push` no longer blocks docs-only pushes (changes limited to `*.md` or `LICENSE`).
- `README.md` Contributing section documents the changelog-bump convention and the new docs-only and dependabot exemptions.
- `CLAUDE.md` light public-tone pass for the open-source launch.

## [1.11.0] - 2026-04-24

### Added

- Settings: validate snowflake IDs on save and rebuild the app when configuration changes.

## [1.10.7] - 2026-04-23

### Changed

- Discord: surface HTTP 400 field errors in the raised exception message so failures are diagnosable from the journal.

## [1.10.6] - 2026-04-23

### Changed

- Views: break the Full-resync blurb into a three-stage stepper.

## [1.10.5] - 2026-04-23

### Changed

- Docker: split final-stage `COPY` so the icon layer caches across builds.

## [1.10.4] - 2026-04-23

### Changed

- Views: extract the empty-state partial and DRY up status-pill sizing.

## [1.10.3] - 2026-04-23

### Changed

- Guide: ship only the 1024x1024 bot icon.

## [1.10.2] - 2026-04-23

### Fixed

- Guide: ship the bot-icon PNGs and wire the probe card to POST.

## [1.10.1] - 2026-04-23

### Changed

- Guide: revise the bot-setup walkthrough and retire the old markdown mirror.

## [1.10.0] - 2026-04-23

### Added

- Interactive Discord bot-setup walkthrough at `/guide/bot-setup`, with live tracking of missing config and a generated invite URL.

## [1.9.4] - 2026-04-23

### Changed

- Login: drop the Tailscale mention from the intro paragraph.

## [1.9.3] - 2026-04-23

### Changed

- Actions panel: reorder Safe and Routine sections by logical flow.

## [1.9.2] - 2026-04-23

### Added

- Settings: confirm auto-provisioning with a result summary.

## [1.9.1] - 2026-04-23

### Fixed

- Settings: keep the Save button visible after an auto-provision failure.

## [1.9.0] - 2026-04-23

### Added

- Settings: auto-provision system channels under a second category.

## [1.8.2] - 2026-04-23

### Changed

- Documentation: record read-receipt and counter-sync quirks in `CLAUDE.md`.

## [1.8.1] - 2026-04-23

### Removed

- Dashboard: drop the Reddit unread counter tile (the underlying counters are only available on initial sync).

## [1.8.0] - 2026-04-23

### Added

- Matrix: send read markers (`m.fully_read` plus `m.read` plus `m.read.private`) so Reddit's unread count clears.

## [1.7.1] - 2026-04-23

### Added

- Auth: enrich the Current State tile with a Reddit identity chip.

## [1.7.0] - 2026-04-23

### Added

- Settings: float the Save button behind a dirty-state dock.

## [1.6.5] - 2026-04-23

### Changed

- Tests: align operational-log pagination tests with the 10-per-page default.

## [1.6.4] - 2026-04-23

### Changed

- Events: cap the operational log ring buffer at 250 rows.

## [1.6.3] - 2026-04-23

### Fixed

- Events: default operational log page size to 10.

## [1.6.2] - 2026-04-23

### Removed

- Discord: drop the HTTP interactions endpoint and the public-key setting.

## [1.6.1] - 2026-04-23

### Fixed

- Web: drop the dead setup-guide link on `/settings`.

## [1.6.0] - 2026-04-23

### Changed

- Dashboard: rebalance the bridge-thread and matrix-auth tiles.

## [1.5.0] - 2026-04-23

### Added

- Events: paginate the operational log.

## [1.4.5] - 2026-04-23

### Fixed

- Actions panel: fold the pause control into the sync-loop card.

## [1.4.4] - 2026-04-23

### Changed

- Docker: move the user-setup `RUN` back to the end of the final stage.

## [1.4.3] - 2026-04-23

### Fixed

- Web: drop the max-width on the rooms-section note so descriptions fill the header width.

## [1.4.2] - 2026-04-23

### Changed

- Replace em dashes with hyphens in user-facing text.

## [1.4.1] - 2026-04-23

### Fixed

- Web: widen the rooms-section note so archived and hidden descriptions stop wrapping early.

## [1.4.0] - 2026-04-23

### Added

- Actions: let the operator pause and resume the sync loop.

## [1.3.1] - 2026-04-23

### Fixed

- Web: redirect after every POST so a reload stops re-submitting the form.

## [1.3.0] - 2026-04-23

### Added

- Dashboard: break the rooms tile down by active, archived, and hidden.

## [1.2.3] - 2026-04-23

### Fixed

- Docker: drop the bundle cache mount that collided with cleanup.

## [1.2.2] - 2026-04-23

### Fixed

- Docker: un-exclude build-time inputs from `.dockerignore`.

## [1.2.1] - 2026-04-23

### Changed

- Repackage release. No functional changes.

## [1.2.0] - 2026-04-23

### Added

- Layout: single-line navigation that fits all labels inline at wide widths and collapses to a burger panel below 1200px.

## [1.1.7] - 2026-04-23

### Fixed

- Layout: lift the primary nav out of the flex-wrap row so it never overflows.

## [1.1.6] - 2026-04-23

### Fixed

- Auth: unbreak the "how to grab" list by removing grid-on-li overlap.

## [1.1.5] - 2026-04-23

### Fixed

- Layout: drop the primary nav to its own scroll-strip row so it collapses cleanly at every width.

## [1.1.4] - 2026-04-23

### Changed

- Auth: rebuild the "how to grab" list as an explicit grid.

## [1.1.3] - 2026-04-23

### Changed

- Auth: reflow browser cookie paths as an aligned reference grid.

## [1.1.2] - 2026-04-23

### Changed

- Auth: split the `reddit_session` cookie steps per browser.

## [1.1.1] - 2026-04-23

### Fixed

- Auth: switch the JWT bookmarklet to `ClipboardItem(promise)` for iOS Safari.

## [1.1.0] - 2026-04-23

### Added

- Auth: no-DevTools token flows (single `reddit_session` field plus a JWT bookmarklet).

## [1.0.17] - 2026-04-22

### Fixed

- Supervisor: ride out transient network errors instead of paging.

## [1.0.16] - 2026-04-21

### Changed

- CI: disable provenance and SBOM attestations.

## [1.0.15] - 2026-04-21

### Changed

- Repackage release to repopulate the registry.

## [1.0.14] - 2026-04-21

### Changed

- Repository: prep for open-sourcing (LICENSE, scrub personal IDs).

## [1.0.13] - 2026-04-21

### Changed

- Gateway: silence socket-error warnings on routine connection drops.

## [1.0.12] - 2026-04-19

### Changed

- Gateway: silence routine reconnect logs.

## [1.0.11] - 2026-04-19

### Changed

- Journal: tighten the bridge-online line by dropping the SHA, ref, and Matrix user.

## [1.0.10] - 2026-04-19

### Changed

- CI: set `MINITEST_WORKERS=4` so forked tests use all four vCPUs.

## [1.0.9] - 2026-04-19

### Changed

- Tests: drop bcrypt cost to `MIN_COST` in `test_helper`.

## [1.0.8] - 2026-04-19

### Changed

- CI and tests: switch to `npm ci` and forked parallel minitest; revert build cache mode.

## [1.0.7] - 2026-04-19

### Changed

- CI release: drop QEMU and switch the build cache to `mode=min`.

## [1.0.6] - 2026-04-19

### Changed

- Logomark: bar layout with a hairline rule and an ember version.

## [1.0.5] - 2026-04-19

### Changed

- Guides: align markdown tables and drop a trailing space in a code span.

## [1.0.4] - 2026-04-19

### Changed

- VS Code: route CSS through the tailwindcss language mode.

## [1.0.3] - 2026-04-19

### Changed

- Events: canonical width utilities on the events table headers.

## [1.0.2] - 2026-04-19

### Changed

- UI: canonicalize Tailwind utilities and logomark spacing; patch lint.

## [1.0.0] - 2026-04-19

### Added

- Initial release: bidirectional Reddit Chat to Discord bridge with per-conversation `#dm-*` channels, webhook-backed persona rewrites, message-request gating, archive and end-chat lifecycles, idempotent inbound and outbound dedup, auto Matrix JWT refresh, in-app admin web UI with first-run setup wizard, and Discord slash command surface.
- `VERSION` file plus `.githooks/pre-push` bump gate plus version surfacing in the UI logomark.

[Unreleased]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.12.5...HEAD
[1.12.5]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.12.4...v1.12.5
[1.12.4]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.12.3...v1.12.4
[1.12.3]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.12.2...v1.12.3
[1.12.2]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.12.1...v1.12.2
[1.12.1]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.12.0...v1.12.1
[1.12.0]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.11.6...v1.12.0
[1.11.6]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.11.5...v1.11.6
[1.11.5]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.11.4...v1.11.5
[1.11.4]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.11.3...v1.11.4
[1.11.3]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.11.2...v1.11.3
[1.11.2]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.11.1...v1.11.2
[1.11.1]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.11.0...v1.11.1
[1.11.0]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.10.7...v1.11.0
[1.10.7]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.10.6...v1.10.7
[1.10.6]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.10.5...v1.10.6
[1.10.5]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.10.4...v1.10.5
[1.10.4]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.10.3...v1.10.4
[1.10.3]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.10.2...v1.10.3
[1.10.2]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.10.1...v1.10.2
[1.10.1]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.10.0...v1.10.1
[1.10.0]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.9.4...v1.10.0
[1.9.4]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.9.3...v1.9.4
[1.9.3]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.9.2...v1.9.3
[1.9.2]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.9.1...v1.9.2
[1.9.1]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.9.0...v1.9.1
[1.9.0]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.8.2...v1.9.0
[1.8.2]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.8.1...v1.8.2
[1.8.1]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.7.1...v1.8.0
[1.7.1]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.6.5...v1.7.0
[1.6.5]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.6.4...v1.6.5
[1.6.4]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.6.3...v1.6.4
[1.6.3]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.6.2...v1.6.3
[1.6.2]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.4.5...v1.5.0
[1.4.5]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.4.4...v1.4.5
[1.4.4]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.4.3...v1.4.4
[1.4.3]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.4.2...v1.4.3
[1.4.2]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.4.1...v1.4.2
[1.4.1]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.3.1...v1.4.0
[1.3.1]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.2.3...v1.3.0
[1.2.3]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.1.7...v1.2.0
[1.1.7]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.1.6...v1.1.7
[1.1.6]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.1.5...v1.1.6
[1.1.5]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.1.4...v1.1.5
[1.1.4]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.0.17...v1.1.0
[1.0.17]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.0.16...v1.0.17
[1.0.16]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.0.15...v1.0.16
[1.0.15]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.0.14...v1.0.15
[1.0.14]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.0.13...v1.0.14
[1.0.13]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.0.12...v1.0.13
[1.0.12]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.0.11...v1.0.12
[1.0.11]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.0.10...v1.0.11
[1.0.10]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.0.9...v1.0.10
[1.0.9]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.0.8...v1.0.9
[1.0.8]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.0.7...v1.0.8
[1.0.7]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.0.6...v1.0.7
[1.0.6]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.0.5...v1.0.6
[1.0.5]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/mmenanno/reddit_chat_bridge/compare/v1.0.0...v1.0.2
[1.0.0]: https://github.com/mmenanno/reddit_chat_bridge/releases/tag/v1.0.0
