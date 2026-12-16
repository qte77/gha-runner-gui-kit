# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `action.yml` + `scripts/macos.sh`: composite action core — download, install,
  launch by path, screenshot, best-effort scripted interaction, screenshot,
  upload as artifact. macOS path verified against a real notarized DMG.
- `scripts/windows.ps1` + `scripts/linux.sh`: structural mirrors of the macOS
  script for the other two runner OSes. **Unverified** — no confirmed
  consumer yet, not run against a real target.
- `installer-path` input (`action.yml` + `scripts/macos.sh`): an alternative
  to `download-url` for an installer already on the runner (e.g. one the
  same job just built and signed) instead of always curling a URL. Takes
  precedence over `download-url` when both are given. Verified for real
  against a DMG on `macos-14`. macOS only — no Windows/Linux consumer yet.
  Motivated by exploring how a separate project (a Ghostty fork with a
  release pipeline that builds/signs/notarizes in-job, nothing to curl)
  could use this action as a post-build smoke test.

### Fixed

- The three workflows now limit the `GITHUB_TOKEN` to `contents: read`, which only the
  checkout step uses. README shows the same block for callers.
- `scripts/linux.sh`: the `sleep 2` after backgrounding Xvfb was a race, not a
  wait — a backgrounded Xvfb is not necessarily listening by the time the
  shell returns. Replaced with polling `xdpyinfo`. Also: both `scrot` captures
  ran unconditionally with nothing checking what actually rendered, so a
  window that maps and paints nothing produced the same-looking artifact as a
  working app. `identify -format '%k'` now warns (not fails — this action
  treats an unexpected UI as information, not grounds to abort) when a
  capture looks blank. Found and fixed while building a similar probe against
  a real GTK4 app; the technique (not this action's own download/install
  path) was verified against it — still `UNVERIFIED` end-to-end here.
- `.github/workflows/example.yml`: end-to-end usage example (macOS).
- `.github/workflows/yappy-dictation-probe.yml`: dictation-only probe against
  Yappy (virtual audio loopback + synthesized speech + push-to-talk hotkey
  trigger). **Unverified**, and its account-free premise is now known wrong
  — see file header.
- `.github/workflows/yappy-google-login-probe.yml`: step 1 of scripting
  Yappy's mandatory Google sign-in gate. Run for real (10 dispatches): the
  click is confirmed working (`button 1 of window 1`, no accessible name).
  Past the click is **likely not automatable on GitHub-hosted macOS
  runners specifically** — Yappy's embedded-WebKit auth webviews finish
  loading successfully then go invisible ~6-7s later with nothing logged
  as an error; a tight 6s poll ruled out "hides too fast to catch"; no
  crash report exists; the runner's own unified log shows RunningBoard
  process-role messages (WindowServer in role `Background`) consistent
  with this session type never promoting the resulting modal/sheet window
  to visible. No credentials typed anywhere. See file header for full
  evidence and the two remaining options (self-hosted runner, or capture
  + restore Yappy's post-login persisted state).
- `.env.example`: template for local secrets (`GMAIL_PW`), values never
  committed.
- `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, `LICENSE` (Apache-2.0).

### Changed

- All three workflows run on `macos-15` instead of the deprecated `macos-14`.
  `example.yml` on `macos-15` (2026-11-22, [run](https://github.com/qte77/gha-runner-gui-kit/actions/runs/45071072637)) produced both
  screenshots with no consent dialog on the second `screencapture -x`.
  `macos-26` stays unusable (see the README).
- `.github/workflows/example.yml`: added a descriptive `User-Agent` header to
  the release-URL `curl` call, per `yappy.biz/agents.md`'s explicit ask of
  automated clients.
- `.gitignore`: added `.env*` (with `!.env.example` exempted), `*.swp`, and
  `.tmp-artifacts/` — `.env` (holding `GMAIL_PW`) was untracked but not
  ignored, one `git add -A` away from landing in history.

### Fixed

- Corrected a wrong claim (mine, sourced from yappy.biz's own docs) that
  Yappy's core dictation feature needs no account. Running `example.yml`
  and inspecting the actual screenshots showed a mandatory "Sign in with
  Google" gate on first launch — the docs don't match the shipped app.

### Decided

- **Closing the Yappy Google-login automation attempt as out of scope for
  this action on GitHub-hosted macOS runners.** Not "blocked, more work
  planned" — 11 dispatches of evidence (see
  `yappy-google-login-probe.yml`'s header) point to a structural limit of
  the runner's session type (RunningBoard process-role assignment), not a
  fixable script bug. Also tried, per two web-research leads, and neither
  changed the result: disabling App Nap before launch, and relaunching via
  `launchctl asuser` instead of plain `open`. Remaining paths (a
  self-hosted runner, or capturing and restoring Yappy's post-login state)
  both need macOS hardware this repo doesn't have access to, and aren't
  being pursued here. `yappy-dictation-probe.yml` is kept for reference
  only — not runnable without a signed-in Yappy.
- **Closing `macos-26` as unusable for this action, staying on `macos-14`
  for now.** Bumping the runner image (on a parked, unmerged branch,
  `chore/bump-macos-26`) surfaced a second, unrelated regression: a second
  `screencapture -x` call in the same job now triggers an unclickable
  "bash is requesting to bypass the system private window picker" consent
  dialog, breaking this action's "after" screenshot for every consumer on
  `macos-26` — confirmed with `example.yml`, which has zero
  `interact-script`, so not Yappy-specific. This is a known, already
  publicly reported, unresolved problem (Apple Developer Forums thread
  806451: identical popup blocking GitHub Actions UI tests on macOS 15,
  zero replies) with no sanctioned headless fix — `ScreenCaptureKit` /
  `SCContentSharingPicker` is itself an interactive picker. Staying on
  `macos-14` until its 2026-11-02 deprecation forces a revisit, or
  Apple/GitHub ships a fix.

### Fixed

- **`runs-on: macos-26` briefly landed on `main`** in all three workflow
  files via squash-merging a branch (`fix/linux-xvfb-race-and-blank-render`)
  that had been built on top of the parked `chore/bump-macos-26` commit —
  its unrelated `scripts/linux.sh` fix was reviewed and correct, but the
  full diff (including the workflow files it carried along) wasn't
  checked before merging, so the already-decided "stay on `macos-14`"
  call from the entry above got silently reverted for a few minutes.
  Caught immediately after merge by re-checking `main`'s actual file
  content (not just CI status). Reverted here; `yappy-google-login-probe.yml`'s
  header also had stale "PENDING RE-VERIFICATION" text from that same
  commit, corrected to point at the `macos-26` closure instead.

### Added

- `.github/dependabot.yml`: weekly `github-actions` ecosystem updates,
  grouped into `actions-security-updates` (`applies-to: security-updates`,
  all patterns) and `actions-version-updates` (`applies-to: version-updates`,
  all patterns, `minor`/`patch` only — majors stay as separate PRs). No
  `github-codeql-action` group — this repo doesn't run CodeQL. No other
  ecosystem present (no package manifests).

### Security

- Pinned every `uses:` action reference (`actions/checkout` in the three
  workflows, `actions/upload-artifact` in `action.yml`) to the full-length
  commit SHA its tag currently resolves to, with a trailing `# <tag>`
  comment — required by the repo's updated Actions policy (actions must be
  SHA-pinned; only qte77-owned, GitHub-created, or Marketplace-verified
  actions allowed). No version upgrades: `checkout@v5` and
  `upload-artifact@v4` are pinned to what those tags point at today
  (`v5.1.0` and `v4.6.2` respectively), not bumped. Both actions are
  GitHub-created (`actions/*`), already compliant with the creator
  restriction.
