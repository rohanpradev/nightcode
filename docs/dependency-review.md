# Dependency review

## November 24 refresh

The runtime minimum, package manager, Bun types, and CI now use [Bun 1.4.5](https://bun.com/blog/bun-v1.4.5).
Both sides of the HTTP API use [Hono 4.13.21](https://github.com/honojs/hono/releases/tag/v4.13.21).
The CLI uses OpenTUI Core and React 0.9.9 with React 19.3.1, the current stable React release.
The server and shared packages use AI SDK 7.0.181. The server uses MCP 2.0.104 and dotenv 18.0.10,
and the workspace linter uses Biome 2.6.8.

Drizzle ORM and Kit both advanced to 1.0.0-rc.6 on the repository's existing v1 release-candidate channel.
Their npm `latest` tags still point to the older 0.x migration tooling.

## October 25 refresh

Registry checks on October 25 found four new patch releases, now selected in the frozen lockfile:

| Dependency               | October 24 | Selected October 25 |
| ------------------------ | ---------- | ------------------- |
| `ai` (server and shared) | 7.0.152    | 7.0.153             |
| `@ai-sdk/mcp`            | 2.0.83     | 2.0.84              |
| `hono` (CLI and server)  | 4.13.13    | 4.13.14             |
| `@biomejs/biome`         | 2.6.2      | 2.6.3               |

Bun remains at 1.4.4. Its [extended glob support](https://bun.com/blog/bun-v1.4.4#bun-glob-supports-extglob-and-brace-ranges)
is now described and tested through the actual glob and grep tools, including excluded test-file
patterns, brace ranges, and canonical-root protections. Indexing and default grep also discover
modern `.mts`, `.cts`, `.mjs`, and `.cjs` modules consistently.

The functionality review additionally replaces whole-line buffering in line-range reads, bounds
NDJSON events by UTF-8 bytes, and adds shell process-tree cleanup on timeout or Stop. See
[architecture](architecture.md) for behavior and [evaluation](evaluation.md) for validation.

## October 24 refresh

The October 24 refresh adopts [Bun 1.4.4](https://bun.com/blog/bun-v1.4.4) and updates the
runtime minimum, package-manager pin, Bun types, and Windows/Linux CI together. Direct package
updates preserve the existing version-range styles and paired OpenTUI versions.

| Dependency                                 | October 20 baseline | Selected October 24 |
| ------------------------------------------ | ------------------- | ------------------- |
| Bun project minimum / package manager / CI | 1.4.3               | 1.4.4               |
| `@types/bun`                               | 1.4.3               | 1.4.4               |
| `@biomejs/biome`                           | 2.5.15              | 2.6.2               |
| `@opentui/core`, `@opentui/react`          | 0.6.6               | 0.6.8               |
| `ai` (server and shared)                   | 7.0.146             | 7.0.152             |
| `@ai-sdk/mcp`                              | 2.0.80              | 2.0.83              |
| `dotenv`                                   | 18.0.8              | 18.0.9              |
| `drizzle-orm`, `drizzle-kit`               | 1.0.0-rc.4          | unchanged           |

Bun's formatter now owns formatting, with the shared style configured under `[fmt]` in
`bunfig.toml`. `bun run format` writes formatting changes and `bun run format:check` runs
`bun fmt --check` without writing. `bun fmt --changed` formats files that differ from the
default branch. Biome remains the linter, with its formatter disabled to avoid competing output.
Formatting respects the repository's `.gitignore`, skips lockfiles by default, and excludes
generated Drizzle `snapshot.json` files through `[fmt].ignorePatterns`.

Workspace type checks and checked builds already use Bun's built-in checker and benefit from
the new release. The root scripts check now uses
`bun check --no-script --project scripts/tsconfig.json`; `--no-script` bypasses the root's
combined `check` script. CI also uses the release's configurable HTTP retry backoff, set to
250 ms initially, to tolerate longer transient registry failures.

Bun 1.4.4 changes skipped-code coverage accounting and Linux optional-package selection by
libc. Validation must therefore include the existing coverage floors, native UI smoke checks,
and both CI platforms. The validation results in the historical sections below describe their
respective baselines, not this refresh.

October 24 validation passed locally on Windows x64 with Bun 1.4.4:

- `bun ci`: frozen lockfile accepted.
- `bun audit`: no vulnerabilities across 120 audited packages.
- `bun outdated --recursive`: no outdated direct dependencies reported.
- `bun run verify`: formatter, Biome lint, workspace and script type checks, migration validation,
  261 tests, coverage floors, and all production bundles passed.
- Weighted coverage: 80.68% lines and 68.70% functions, above the unchanged 65% / 55% floors.
- `bun run test:stress`: 783 passes, zero failures (seed 578552922).
- `bun run test:cli:smoke` and `bun run test:cli:bundle`: native UI startup and shutdown passed.

CI runs exposed platform issues addressed in this refresh. `.gitattributes`
now enforces LF for text checkouts, preventing Windows formatting failures. Startup tests launch
Unix servers in an isolated process group and kill that group during cleanup, so Bun's watch
supervisor cannot leave the test waiting on open output pipes. Hosted Windows and Linux outcomes
are reported by the pull request's Verify checks. Rollback fault-injection fixtures also
canonicalize their temporary directory, matching the production boundary's real paths when a
Windows runner exposes a shortened path such as `RUNNER~1`.

## October 20 refresh

All workspace dependencies were checked against npm release tags on October 20, 2026.
Only AI SDK and its MCP adapter have newer stable releases than the October 15 baseline.
Bun's [official release notes](https://bun.com/blog/bun-v1.4.3) still identify 1.4.3 as the
current runtime; the installed runtime, minimum, package-manager pin, types, and CI agree.

| Dependency                            | October 15 baseline | Selected October 20 |
| ------------------------------------- | ------------------- | ------------------- |
| `ai` (server and shared)              | 7.0.141             | 7.0.146             |
| `@ai-sdk/mcp`                         | 2.0.76              | 2.0.80              |
| `@ai-sdk/provider` (transitive)       | 4.0.27              | 4.0.31              |
| `@ai-sdk/provider-utils` (transitive) | 5.0.60              | 5.0.64              |
| `@ai-sdk/gateway` (transitive)        | 4.0.114             | 4.0.119             |
| `undici` (transitive)                 | 7.30.0              | 7.30.1              |
| `undici-types` (transitive)           | 8.9.0               | 8.12.3              |
| CI `actions/upload-artifact`          | 7.0.1               | 7.0.2               |

The [AI SDK changelog](https://github.com/vercel/ai/blob/main/packages/ai/CHANGELOG.md)
documents improved OpenAI custom-tool input streaming and an experimental low-memory stream
entry point. The [MCP changelog](https://github.com/vercel/ai/blob/main/packages/mcp/CHANGELOG.md)
records provider dependency alignment. Registry metadata and the installed lockfile confirm the
selected release versions. The harness retains its standard stream-consumption behavior.
The SDK and MCP adapter resolve to a single matching provider and provider-utils pair.

The CI artifact action is pinned to the full commit for
[v7.0.2](https://github.com/actions/upload-artifact/releases/tag/v7.0.2), which improves retry
handling for rate-limited artifact downloads. Checkout 7.0.1 and setup-bun 2.2.0 were already
at their current stable releases. Existing SHA pins remain in use.

Drizzle stays on the matching `rc` release 1.0.0-rc.4. The registry's `latest` tags are still
older 0.x releases, and the separate `rc5` tag remains a commit-suffixed development build.
The [v1 upgrade documentation](https://orm.drizzle.team/docs/upgrade-v1) confirms the migration
folder and relations changes already used by this repository. A channel switch or downgrade
would require a separate database migration review.

Final October 20 validation passed a frozen install, the full verification gate, 261 tests, and
783 randomized test executions. The registry reported no outdated direct dependencies and no
vulnerabilities across 118 audited packages. Full results are in [evaluation](evaluation.md).
The final workspace uses Windows x64 / Bun 1.4.3.

Network registry checks and fixture tests used host permissions after sandbox DNS resolution
failed. These checks are local; they do not establish Linux CI results, provider-account access,
or live model quality. The whole-repository verification recorded below belongs to the October 15
baseline; the evaluation document records the current verification separately.

## October 15 baseline upgrade

Versions were checked against npm release tags and official package documentation on October 15, 2026. The installed runtime was already Bun 1.4.3 (`c6da4a4d3`); the project minimum,
`packageManager`, Bun types, and Windows/Linux CI now agree on 1.4.3.

## Versions

| Dependency                        | Before          | Selected                     |
| --------------------------------- | --------------- | ---------------------------- |
| Bun project minimum / CI          | 1.4.2           | 1.4.3                        |
| `@types/bun`                      | 1.4.2           | 1.4.3                        |
| `@opentui/core`, `@opentui/react` | 0.5.14          | 0.6.6                        |
| `react`                           | 19.3.0          | 19.3.1                       |
| `@types/react`                    | 19.3.0          | 19.3.0 (current latest)      |
| `ai`                              | 7.0.130         | 7.0.141                      |
| `@ai-sdk/mcp`                     | 2.0.69          | 2.0.76                       |
| `zod`                             | 4.6.5           | 4.6.7                        |
| `dotenv`                          | 18.0.6          | 18.0.8                       |
| `hono`, `@hono/zod-validator`     | 4.13.13 / 0.9.1 | unchanged (current latest)   |
| `@biomejs/biome`                  | 2.5.15          | 2.5.15 (current latest)      |
| `typescript`                      | 7.0.2           | 7.0.2 (current latest)       |
| `drizzle-orm`, `drizzle-kit`      | 1.0.0-rc.4      | unchanged (current `rc` tag) |

`bun update --recursive --latest` updated all workspace manifests and refreshed transitive
dependencies. Exact pins and caret-range styles are preserved. Shared AI SDK and Zod versions
remain aligned across packages, and OpenTUI Core and React are pinned together.

Drizzle's npm `latest` tags remain on ORM 0.45.4 and Kit 0.31.11. This repository already uses
v1 relations and v3 migration folders, so downgrading would be incompatible. Both packages remain
on the matching `rc` release, 1.0.0-rc.4. The separate `rc5` tag points to a commit-suffixed build;
this upgrade does not opt into that development channel. No database schema or migrations changed.

## Bun integration

The [Bun 1.4.3 release notes](https://bun.com/blog/bun-v1.4.3) introduce a built-in TypeScript
checker and checks before bundling. Workspace scripts now use `bun check --project tsconfig.json`,
and every production build enables the new check (`--check` or `Bun.build({ check: true })`).
These additions keep direct build commands from silently bundling type errors.

The [type-checking documentation](https://bun.com/docs/runtime/check) explains that a package's
`check` script takes precedence over the checker. The root already uses that name for formatting,
linting, and type checking, so its scripts-only type check uses
`bun --check --tsconfig-override scripts/tsconfig.json`. Workspace checks still use each package's
own configuration. TypeScript 7.0.2 remains installed for editors, matching Bun's checker.

Workspace discovery is now simply `packages/*`. Redundant exclusions for deeper `test` and
`template` folders caused workspace script commands to fail with `error: Unexpected` on this
Windows/Bun installation; those folders were never selected by the one-level workspace glob.

The [update command documentation](https://bun.com/docs/pm/cli/update) documents recursive
workspace updates, preserving version-range styles, and retaining prereleases ahead of `latest`.
The refreshed lockfile passes `bun ci` without changes.

## Package compatibility

The [OpenTUI 0.6 migration notes](https://opentui.com/docs/releases/0.6.0/) require waiting for
`renderer.closed` after `destroy()`. Normal shutdown and UI smoke shutdown now wait before exiting.
Normal shutdown also reports restoration errors with a failing exit status and still restores the
terminal after a session-save failure. Three subprocess regression tests cover those behaviors.
The application uses standard built-in React renderables rather than the removed custom paint,
raw-pointer, or Yoga-node APIs.

The [0.6.6 release](https://github.com/anomalyco/opentui/releases/tag/v0.6.6) also resets omitted
layout props to their constructor defaults. The UI smoke test exercises the new native renderer.
The JavaScript bundle exposed a relative native-library path passed directly to `dlopen`.
Its build now wraps the selected native-package import and resolves the emitted asset against
`import.meta.url`, so the bundle starts from a working directory outside `dist`. This preserves
the emitted native asset and leaves executable embedding unchanged. The
[deployment guidance](https://opentui.com/docs/ship/deploy/) describes shipping all bundle assets;
the new `test:cli:bundle` smoke check also runs in CI after the build.
React 19.3.1 satisfies OpenTUI's `react >=19.2.0` peer range; the
[React version reference](https://react.dev/versions) is the upstream release reference.

The [AI SDK introduction](https://ai-sdk.dev/docs/introduction) and
[MCP tools documentation](https://ai-sdk.dev/docs/ai-sdk-core/mcp-tools) were reviewed alongside
the published package metadata. AI SDK and MCP share provider 4.0.27 and provider-utils 5.0.60 in
the refreshed lockfile. Their Zod peer ranges accept the selected Zod 4.6.7. Existing mock-model,
tool-loop, routing, streaming, cancellation, and MCP cleanup tests pass without API changes.

The [Zod 4 release notes](https://zod.dev/v4),
[Hono Bun guide](https://hono.dev/docs/getting-started/bun), and
[Hono validation guide](https://hono.dev/docs/guides/validation) cover the existing schema and
HTTP integration. Hono's validator accepts Zod 4 and Hono >=4.11.2; no adapter migration is needed.

The [dotenv documentation](https://github.com/motdotla/dotenv#readme) covers explicit paths,
parent-environment precedence, and quiet loading. Trusted environment regression tests continue
to pass with 18.0.8. [Biome's upgrade guidance](https://biomejs.dev/installation/upgrade-to-biome-v2/)
and [Drizzle's release reference](https://orm.drizzle.team/docs/latest-releases) were also checked;
their selected versions require no additional configuration changes.

## Verification

Validated locally on Windows x64 with Bun 1.4.3:

- `bun ci`: lockfile accepted, no changes.
- `bun run verify`: formatting, lint, all workspace and script type checks, migration validation,
  187 tests, coverage floors, and all production bundles passed.
- Weighted source coverage: 78.91% lines and 68.80% functions (floors: 65% and 55%).
- `bun run test:stress`: 561 passes, zero failures; randomized seed 1846548198.
- `bun run test:cli:smoke`: native terminal UI started and shut down successfully.
- `bun run test:cli:bundle`: built JavaScript UI started from the project root, loaded its emitted
  native library, and shut down successfully.
- `bun run build:cli:compile` and `bun run build:cli:bytecode`: both standalone builds succeeded.
- `bun audit`: no vulnerabilities found across 118 checked packages.
- `bun outdated --recursive`: no outdated dependencies reported.

The Windows sandbox blocks filesystem canonicalization and loopback connections needed by some
tests; the full verification and repeat suite passed when run with host permissions. Linux remains
in the existing CI matrix and was not run locally. Windows Application Control blocked launching
the newly compiled executable even with host permissions, so standalone runtime smoke testing
could not be completed. Live model/Gateway requests were not part of this upgrade check.
