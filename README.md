# bb-intel-build

Unofficial Intel (x86_64) builds of [get-bb/bb](https://github.com/get-bb/bb)
desktop. Upstream ships arm64-only on purpose
([PR #1627](https://github.com/get-bb/bb/pull/1627), reverting
[PR #1137](https://github.com/get-bb/bb/pull/1137)); the codebase is
arch-agnostic, so a small patch is enough.

## How it works

`.github/workflows/build-x64.yml` runs on `macos-26-intel`:

1. resolves the latest stable `desktop-v*` upstream release (or a tag given via
   workflow_dispatch);
2. clones upstream at that tag, applies `bb-intel-local.patch` (Intel x64 +
   auto-update disable) and `bb-acp-rate-limit.patch` (local backport of
   upstream PR [get-bb/bb#8878](https://github.com/get-bb/bb/pull/8878));
3. `pnpm install` → `pnpm run dist:x64` in `apps/desktop`;
4. verifies the Electron executable and every darwin native addon
   (`better-sqlite3`, `node-pty`, `@parcel/watcher`, `fs-native-extensions`)
   is Mach-O x86_64, and loads better-sqlite3/node-pty under packaged Electron;
5. **ad-hoc signs** the bundle (`codesign -s -`, upstream entitlements +
   hardened runtime) and repacks dmg/zip around the signed app;
6. publishes a `x64-<tag>` release here with the dmg/zip + SHA256SUMS.

Cron runs twice a day; a build happens only when a new `desktop-v*` tag appears
and no `x64-<tag>` release exists yet.

The two patches are intentionally separate: the Intel patch is required to
produce the x64 artifact, while the ACP rate-limit patch is a temporary local
backport until upstream merges it. The build script skips either patch when
its exact contents are already present upstream; otherwise a patch application
failure means the patch needs a rebase for the new upstream tag.

### About the ACP rate-limit backport (PR #8878)

`bb-acp-rate-limit.patch` is a verbatim backport of
[get-bb/bb#8878](https://github.com/get-bb/bb/pull/8878). The PR was closed
automatically by upstream's bot — not for code reasons, but because external
PRs need contributor approval: post the PR link in their Discord
`#contributors` channel with a short explanation to reanimate it.

Scope notes (hard-won, keep the patch narrow):

- the patch only classifies Devin's wire error `cognition.ai/errorKind:
  resource_exhausted` as bb `errorInfo.category: "rate-limit"`;
- an earlier wider variant also synthesized a `cognition.ai/rate_limits`
  update — that was a mistake: Devin never sends such a frame, don't
  resurrect it;
- classification alone does not arm bb's retry: that needs a blocked
  `ProviderRateLimitState` with `resetsAtMs`, which Devin frames don't carry.
  The patch is still useful on its own: the error surfaces as a rate-limit
  instead of a generic provider failure.

## Install

Download `bb-*-x64.dmg` (or the `.zip`) from Releases, copy `bb.app` to
/Applications (replace the old one if present), then clear quarantine once:

```sh
xattr -dr com.apple.quarantine /Applications/bb.app
```

Or without a terminal: launch once → macOS blocks it → System Settings →
Privacy & Security → "bb was blocked" → **Open Anyway** → launch again.

Builds are **ad-hoc signed** (`Signature=adhoc` — no Developer ID, so
Gatekeeper still warns once). Ad-hoc signing avoids macOS provenance-tracking
every exec in the app's process tree. Auto-update is disabled inside the
build — the upstream feed only ships arm64, which cannot launch on Intel.
Updating = downloading the next `x64-*` release and replacing `bb.app`;
data lives in `~/.bb` and survives replacement.

## Manual trigger

Actions → "Build bb desktop for Intel Mac" → Run workflow → optional `tag`
(e.g. `desktop-v0.43.4`) / `force` to rebuild.

## Local build (no CI)

```sh
./scripts/build-x64.sh desktop-v0.43.4
# artifacts: $BB_INTEL_WORKDIR/bb/apps/desktop/release/ (or /tmp/bb-intel-*)
```

Requires Node ≥22.19. The script reads upstream's `packageManager` field and
installs that exact pnpm version into the throwaway build workdir instead of
relying on corepack (pnpm 12 support varies by corepack version/cache state).
