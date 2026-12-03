# Changelog

All notable changes to this project are documented in this file. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the
release workflow is defined in `AGENTS.md`.

## [Unreleased]

### Changed

-Removed Android (Termux) from the Quick Install section in README.md and README.vi.md. The `curl -fsSL ... | bash` command now only covers Linux/mOS.

### Security

- Added video file extension validation to block dangerous extensions (php, phtml, pht, shtml, cgi, pl, py, rb, sh, bat, cmd) in upload handling.

## [1.4.0] - 2026-12-03

## [1.3.0] - 2026-12-03

### Changed

- Registration now accepts any valid email address; the Gmail-only requirement
  and Gmail-specific UI and error wording were removed. Existing accounts,
  email verification and standard login continue to work unchanged.

### Fixed

- Restored the missing `symfony/cache` and `psr/cache` directories in the
  bundled `vendor/` tree so a fresh clone runs without Composer; narrowed
  `.gitignore` so only the app's root `/cache/` directory is ignored.
- Documented the real runtime requirement as PHP 8.4.1+ (required by the
  bundled Symfony components) and aligned `composer.json`, both README files
  and the start/install scripts with it.

### Patch

- Version bump to 1.3.1 (chore release).

### Security

- Updated `symfony/security-core` to 7.4.25 and `symfony/validator` to 8.1.13
  to address CVE-2026-133753 and CVE-2026-123125, and regenerated the bundled
  `vendor/` tree.

## [1.2.0] - 2026-08-14

### Added

- Dedicated upload page (`/upload`) and a "My videos" management page
  (`/my-videos`): uploading no longer lives in a modal on the home page; on
  "My videos" you can delete, hide or show your own uploads.
- Hide videos: a hidden video leaves the public library (home page, search and
  JSON API) for everyone, stays visible to its owner on the "My videos" page,
  and can be shown again at any time. Non-owners get a 404 on the watch page,
  the API and media streaming (`videos.is_hidden`, additive migration to
  `PRAGMA user_version = 2`).
- Hide/unhide is owner-only like delete, enforced by `VideoVoter::HIDE` (the
  `admin` role can act on any video).
- AI agent support: `CLAUDE.md` imports `AGENTS.md` for Claude Code;
  `.agents/rules/general.md` points Google Antigravity (CLI and IDE) at it;
  Cline CLI, Codex CLI and OpenCode read `AGENTS.md` directly (single source
  of truth).

### Changed

- The `AGENTS.md` release workflow no longer depends on subagents: every phase
  is executed directly by the main agent, and subagents are at most optional
  helpers for research or verification.

### Fixed

- Deleting a video now removes the stored file(s) from `uploads/` together
  with the database row — no orphaned files are left behind.

## [1.1.2] - 2026-08-14

### Changed

- Release workflow in `AGENTS.md` now covers testing, security/error-control
  review, migration checks, a code-review subagent, preview (unstable)
  releases, a rollback procedure, and the changelog.

## [1.1.1] - 2026-08-14

### Changed

- README (EN + VI) note that the project's tech stack may change at any time.

## [1.1.0] - 2026-08-14

### Added

- gzip compression for HTML pages, JSON API responses, and text-based static
  assets (`Vary: Accept-Encoding`); media streams stay raw for Range requests.
- Shared 10-second video-library cache, invalidated immediately on upload and
  delete.
- SQLite tuning: WAL journaling, `synchronous=NORMAL`, in-memory temp tables,
  query-plan indexes, and one-time migrations via `PRAGMA user_version`.
- OPcache with tracing JIT enabled by default in the start scripts.
- `src/accounts.php`: shared account service used by both the server-rendered
  forms and the JSON API.

### Changed

- Media streaming reads 256 KB chunks instead of 8 KB.
- `hls.min.js` is only loaded on HLS watch pages and cached for a year.
- Symfony Validator instance is created once and reused.

## [1.0.0] - 2026-08-13

### Added

- Initial release: pure-PHP successor of
  [video-player-bun](https://github.com/fhfjjfjd/video-player-bun) with
  register/login, email verification, video upload and streaming, search,
  shareable per-video URLs, signed media tokens, per-IP rate limiting, and
  role-based authorization.
