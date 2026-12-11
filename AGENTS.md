# Agent notes for bb-intel-build

## Rebasing the patches on a new upstream tag (the recurring task)

When CI fails with `patch does not apply`:

1. Clone fresh: `git clone --depth 1 --branch desktop-vX.Y.Z https://github.com/get-bb/bb`
2. Port the hunks of both patches onto the new tree by hand-editing the clone,
   then regenerate with `git diff` per file (the patches are plain `git apply`
   format, no binary/renames).
3. `bb-intel-local.patch` touches: `apps/desktop/package.json` (scripts),
   `apps/desktop/scripts/build.mjs` (define), `scripts/run-electron-builder.mjs`
   (arch override), `apps/desktop/src/main.ts` (auto-update off).
   `bb-acp-rate-limit.patch` is a verbatim backport of upstream PR #8878 —
   rebase it from the PR diff, do not re-derive it (see README scope notes).
4. Verify before committing:
   - both patches `git apply --check` clean against a pristine clone of the tag;
   - `pnpm install --frozen-lockfile` (pinned pnpm, see below);
   - `pnpm exec turbo run test --filter=@bb/provider-bridge-acp` — direct
     `pnpm exec vitest run` in the package gives visible per-test output
     (turbo hides success logs). Full suite is ~740 tests, ~4 min.
5. Check `@bb/domain` still exports what the ACP patch imports
   (`providerErrorInfoSchema`, `ProviderErrorInfo` in `packages/domain/src/provider-event.ts`).

## pnpm pitfalls (this machine AND CI)

- upstream pins `packageManager: pnpm@12.x`; **corepack cannot run pnpm 12**
  (native binary, no `bin/pnpm.cjs`) — nested `pnpm` calls in upstream's
  `prepare`/generate scripts die with MODULE_NOT_FOUND if the corepack shim
  wins PATH. Always install pinned pnpm via `npm install --prefix <tmp> pnpm@<ver>`
  and put `<tmp>/bin` first in PATH (build-x64.sh does this).
- pnpm 10+ self-switches to the pinned version regardless of which pnpm you
  invoke (`manage-package-manager-versions`) — you cannot test with pnpm 11/9
  unless the pin is removed.
- pnpm 9 cannot even read the v12 lockfile: it's a two-document YAML
  (boot document with packageManagerDependencies first).
- On this machine Little Snitch silently blocked the new pnpm 12 native
  binary once: symptom is TCP connections ESTABLISHED but zero data flow
  and 0% CPU while curl is fast. If install stalls at `resolved 1`,
  check the firewall before suspecting DNS/proxy.

## CI monitoring

`gh run list --workflow=build-x64.yml`; a patch-application failure dies in
under a minute on the `Build x64 artifact` step; full green run is ~20 min
(install ~4, electron build ~13, sign/repack/publish the rest).
