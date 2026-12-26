# Task Progress

## Configurable export depth — 2026-12-26

- Objective/status: allow each `compileSource` page to lower export nesting depth while preserving the 64-level safety maximum. Status: complete.
- Baseline: `node --check src/serializer.js`, `src/compiler.js`, and `test/weld.test.js` passed; `git diff --check` passed; depth/export focused tests passed 4/4 in 76.4515 ms. Node v26.13.1 satisfies >=20.
- Changed `createBudget(limit, maxDepth)` to carry and validate the depth policy, threaded `compileSource({ maxDepth })` through all render paths, updated public types, and added deterministic acceptance/rejection coverage for 1, 2, 0, 65, and fractional values.
- Updated README, full docs, TODO, and changelog. Default behavior remains 64 and direct `serialize`/`assertSerializable` calls remain source-compatible.
- Existing manually constructed internal `Budget` objects without `maxDepth` retain the 64 default, avoiding a runtime break for low-level consumers.
- Verification: serializer/compiler syntax checks passed. The depth and export regression group passed 8/8 twice (111.1403 ms and 109.7731 ms). Full `node --test` passed 166/166 in 8019.1557 ms. `git diff --check` passed and no attribution strings were found.
- Review/limits: reviewed the complete runtime, test, type, README, full-doc, TODO, changelog, and progress diff. The default remains 64; values above 64 are refused. Existing custom budget objects without `maxDepth` remain compatible. No migration or serialized-format change is involved. `TASK_PROGRESS.md` remains unignored.
- Rollback: remove the `maxDepth` budget field and compile option, then revert its tests/types/docs/changelog entries; no data migration is required.

## Syntax stability decision — 2026-12-26

- Objective/status: resolve the `<weld>` syntax TODO after the user selected stable-now semantics. Status: complete.
- Policy: `<weld>`, supported attributes, block behavior, and `window.weld.<name>` are stable before 1.0. Any change requires a documented breaking release; no near-miss or legacy-tag warning is added.
- Baseline: `node --test test/examples.test.js` passed 10/10 in 230.2813 ms; `git diff --check` passed.
- Files changed: README and full docs were aligned, the open syntax decision was removed from TODO, and the Unreleased changelog records the stability policy. No runtime, scanner, test, or dependency behavior changed.
- Verification: `node --test test/examples.test.js` passed twice (10/10 in 201.1486 ms and 10/10 in 227.4708 ms). `git diff --check` passed. The complete policy diff was reviewed; README examples, Weld block syntax, Express docs, and attribution checks passed. No runtime or API behavior changed.
- Review/limits: the older changelog entry describing the browser contract as undecided remains as historical record and is intentionally not rewritten. `TASK_PROGRESS.md` remains unignored.
- Rollback: revert the stability paragraph and changelog entry, and restore the open syntax decision in `TODO.md`; no code/data migration is involved.

## Express integration testing — 2026-12-26

- Objective/status: replace the stub-only Express coverage with a real local integration test while keeping Express development-only. Status: complete.
- User approval: explicitly approved adding Express as a dev dependency.
- Baseline: repository is on Node v26.13.1; `package.json` declares Node >=20, CommonJS, and no runtime dependencies. No open PRs were reported. `git diff --check` passed and the current load-focused baseline passed 20/20.
- Installed Express 5.3.0 as `devDependencies`, creating `package-lock.json`; `node_modules/` is now gitignored. `npm audit --omit=dev` reported 0 vulnerabilities, and `npm ls express --depth=0` resolved `express@5.3.0`.
- Added a real loopback HTTP test in `test/examples.test.js` covering Weld page middleware, route params, Express static delivery, and an atomic 500 response. The focused test passed twice: 30.6002 ms and 29.4914 ms for the test itself, 194.6162 ms and 192.4974 ms process duration.
- Updated README, TODO, and changelog to state Express is development-only and remove the resolved integration gap. The project remains runtime-dependency-free for consumers.
- Verification: `node --check test/examples.test.js` passed. The full example suite passed twice (10/10 in 238.9082 ms and 10/10 in 194.5403 ms); the integration assertion itself took 25.4363 ms and 25.8072 ms. Full `node --test` passed 165/165 in 8404.9075 ms.
- Package verification: `npm pack --dry-run --json` exited 0 with the intended 11 published files and no lockfile, tests, examples, or dev dependencies; `npm ls --omit=dev` was empty. `npm audit --omit=dev` reported 0 vulnerabilities, `git diff --check` passed, and no attribution strings were found in changed task files.
- Review/limits: reviewed the dependency, test, docs, TODO, changelog, and lockfile diff. Express remains absent from production dependencies and published package contents. `node_modules/` is ignored. This local integration covers Express 5.3.0 behavior, not Express 4 or a production deployment.
- Rollback: remove Express from `devDependencies` and delete `package-lock.json`, the integration test, and matching docs/TODO/changelog entries; no runtime data migration is involved.

## Lazy page loading — 2026-12-26

- Objective/status: add `load(filename, true)` for deferred first-use compilation while preserving eager `load(filename)` behavior. Status: complete.
- Baseline: Node v26.13.1 satisfies the declared Node >=20 runtime. No open PRs were reported. `node --check src/compiler.js`, `node --check test/weld.test.js`, and `git diff --check` passed. The load-focused baseline passed 20/20.
- Changed `src/compiler.js` to validate a boolean lazy argument and skip the kickoff compile when true; all existing `ready`/handler/render paths still trigger compilation. Updated `types/index.d.ts`, README, full docs, TODO, and changelog.
- Tests: added one deterministic read-count test proving no compilation occurs during `load(filename, true)` and exactly one occurs on first render; extended boundary validation for a non-boolean lazy argument.
- Verification: `node --check src/compiler.js` and `node --check test/weld.test.js` passed after editing. Lazy/eager load tests passed 4/4 twice (296.9466 ms and 309.5171 ms). `node --test test/examples.test.js` passed 9/9 twice (81.8741 ms and 86.511 ms). Full `node --test` passed 164/164 in 7698.1101 ms. `git diff --check` passed and no attribution strings were found in changed task files.
- Review/limits: reviewed runtime, tests, declarations, README, docs, TODO, changelog, and progress diff. The public signature is additive (`lazy?: boolean`); eager behavior remains the default. No dependency, migration, secret, or serialized-format change. `TASK_PROGRESS.md` remains unignored.
- Rollback: remove the `lazy` argument and kickoff guard from `src/compiler.js`, then revert its test/type/docs/changelog entries. No data migration is involved.

## Vanilla server listener — phase 1 — 2026-12-26

- Objective/status: add a safe vanilla Node `page.listener()` without changing Express `handler()` behavior. Status: complete.
- Baseline: the public gap is documented in `TODO.md`; `page.handler()` without `next` returns a rejection, so direct use with `http.createServer` can terminate on failure.
- Changed: compiled and loaded pages expose `listener(request, response)`. It delegates normal rendering, logs caught errors, returns a plain 500 before headers, and destroys an already-started response rather than writing an invalid second response.
- Tests added: successful listener rendering, pre-write block failure with 500, post-write failure destruction, response-completion failure destruction, destruction failure containment, and loaded-page compile failure handling. No public signature was changed; one requested method was added.
- Phase 1 verification: `node --check src/compiler.js` and `node --check test/weld.test.js` passed. The listener-focused tests passed twice after the final error-hardening edit: 6/6 in 87.7233 ms and 6/6 in 82.7032 ms.
- Phase 2: simplified the README quick start to `http.createServer(page.listener)`, documented listener behavior and removed the unsafe manual wrapper from the API reference, removed the resolved gap from `TODO.md`, and added an Unreleased changelog entry.
- Final verification: `node --test test/examples.test.js` passed twice (9/9 in 101.766 ms and 9/9 in 95.7529 ms); `node --test` passed 163/163 in 7647.6899 ms; `package.json` parsed; `git diff --check` passed. The edited JavaScript syntax checks passed. No attribution strings were found in the changed tracking, docs, runtime, test, type, or TODO files.
- Review/limits: reviewed the complete listener runtime/type/test/docs diff and updated only directly related surfaces. `handler()` behavior remains unchanged; `listener()` is additive. No real external HTTP/browser integration was added beyond the existing tests. `TASK_PROGRESS.md` remains unignored.
- Rollback: revert `listener()` from `src/compiler.js`, its type declaration, tests, and matching docs/TODO/changelog entries; no data migration or serialized-format change is involved.

## Compile retry backoff — 2026-12-26

- Objective/status: prevent persistently broken `load()` pages from recompiling on every request while preserving automatic recovery. Status: complete.
- Baseline: `node --check src/compiler.js` and `node --check test/weld.test.js` passed; `git diff --check` passed. The known behavior was every request retrying a failed compile.
- Changed `src/compiler.js` to cache a failed compile error for 250 ms before retrying, clear the cached failure on success or `invalidate()`, and continue reporting each actual compile failure. Added a deterministic test with a fake clock and read counter, and updated recovery tests to advance the clock past the delay. Aligned the `LoadedPage.ready` declaration comment in `types/index.d.ts`.
- Updated `README.md` and `docs/index.html` for the retry behavior, moved the resolved item out of `TODO.md`, and added an Unreleased `Fixed` changelog entry.
- Initial full suite: 156 passed, 1 failed. The watcher recovery test called `waitForOutput()` immediately after a corrected file write and observed the intentionally cached failure before the 20 ms watcher debounce/next compile. Kept the runtime backoff and updated the polling helper to treat transient render rejection as “not yet matching,” matching how that helper is used for eventual watcher recovery.
- Verification: `node --check src/compiler.js` and `node --check test/weld.test.js` passed. Retry-focused tests passed 4/4 twice. The watcher recovery regression passed twice. The full suite passed 157/157 in 6987.6198 ms, including the HTTP benchmark smoke test. `git diff --check` passed.
- Review/limits: reviewed the full runtime, type, test, documentation, TODO, and changelog diff. The change preserves the public signatures and successful-compile cache; it only bounds failed compile retries. No dependency, migration, secret, or API-return-shape change. The unrelated `.github/workflows/ci.yml` deletion and `.github/` ignore remain untouched. `TASK_PROGRESS.md` remains unignored.
- Rollback: revert the 250 ms failure cache in `src/compiler.js` and its focused test/docs entries if request-by-request retries must be restored; no data migration is involved.

## Release-blocker test repair — 2026-12-26

- Objective/status: fix the highest-priority verified release blocker from the project review. Status: complete.
- Root cause: `example/page.html` intentionally moved browser code into `example/public/users.js`, but `test/weld.test.js` still required rendered HTML to contain literal `weld.users`.
- Changed: updated the shipped-example test name and removed only the stale inline-consumer assertion. The test still proves server-side row export and loading of the external client asset; `test/examples.test.js` separately executes that asset against `weld.users`.
- Baseline: `node --check test/weld.test.js` passed; the focused test failed 0/1 on the stale assertion before the fix.
- Verification: `node --check test/weld.test.js` passed. The repaired focused test passed twice (1/1 in 77.3627 ms and 84.2078 ms). `node --test` passed the full suite: 156/156, 0 failed, in 8204.9453 ms. `git diff --check` passed.
- Remaining/limits: the unrelated deletion of `.github/workflows/ci.yml` remains untouched and means CI remains absent from the working tree until the user restores or replaces it. No runtime code or public behavior changed; no changelog entry is required.

## Ignore GitHub metadata — 2026-12-26

- Objective/status: add a repository `.gitignore` that excludes the entire `.github/` directory. Status: complete.
- Files created/modified: created `.gitignore` with `.github/`; updated `TASK_PROGRESS.md`.
- Verification: `git check-ignore` confirms `.github/` is ignored. The existing tracked deletion of `.github/workflows/ci.yml` remains visible because ignore rules do not affect already tracked files.
- Tests: no tests added or run; this change only affects Git ignore behavior.

## Project learning refresh — 2026-12-26

- Objective/status: refresh project knowledge after the `AGENTS.md` rule update and persist reusable WeldJS guidance. Status: complete.
- Inspected: current `AGENTS.md`, `CLAUDE.md`, `package.json`, `README.md`, `TODO.md`, `CHANGELOG.md`, `.gitattributes`, all `src/*.js` modules, `types/index.d.ts`, representative and enumerated tests, examples, benchmark test wiring, docs structure, git status/branches/log, and open PRs. No existing `.github/skills` or `.agents/skills` content was present. No open remote PRs were reported.
- Confirmed architecture: byte scanner -> include expansion/setup compilation -> static buffers plus concurrent request handlers -> validated namespaced client exports. File router and watcher operate from startup state; `shared()` caches process resources; setup scope is request-shared trusted code.
- Files changed/created: updated `AGENTS.md` with confirmed project facts and repository conventions; created `.github/skills/weldjs-development/SKILL.md`; appended this progress section. No runtime, API, dependency, generated, or user-visible documentation behavior changed; no changelog entry is required.
- User policy fields: the structured clarification request for unconfirmable generated/off-limits/branch-rule details was cancelled. Those fields remain `FILL IN`; no assumptions were introduced.
- Baseline verification: `git diff --check` exited 0. `node --test` ran 156 tests on Node 26.13.1: 155 passed and 1 pre-existing test failed (`the shipped example page compiles and exports its rows`), because that assertion expects literal `weld.users` in `example/page.html` although the client code now lives in `example/public/users.js`. This is not caused by the documentation-only changes. No tests were added or updated.
- Working-tree safeguards: preserved the user's existing `AGENTS.md` modification and unrelated deletion of `.github/workflows/ci.yml`. No commits, staging, pushes, or dependency/lockfile changes.
- Post-edit verification: `git diff --check` exited 0; skill frontmatter validation printed `skill frontmatter: ok`; `node --test test/examples.test.js` passed 9/9 in 85.4413 ms. The complete new skill and task-progress section were reviewed, and the modified `AGENTS.md` facts were reconciled against the full current file. No new runtime error was found.
- Remaining/limits: none for project familiarization. The baseline full-suite failure remains unresolved and is outside this learning task. SQLite/Express/browser integration, cross-platform watcher behavior, and benchmark capacity were not reverified; `TASK_PROGRESS.md` is not ignored and remains visible in the working tree by design.

## Pre-commit documentation and example audit — 2026-10-17

- Objective/status: complete with explicit integration limits below. README, full docs, and shipped examples now match current behavior; all available pre-commit checks passed. Existing uncommitted watcher/HTTP benchmark work and snapshot deletion preserved; main matches cached origin/main, no other branches. Remote PR check remains unavailable (gh not installed).
- Inspected: AGENTS.md, package.json, README, full example servers/pages/partials, docs overview/tutorial/compile/export/include/CSP/API/security sections, TODO, changelog/progress, public exports/types, compiler static-buffer implementation, serializer emission, and existing example/HTTP tests. Node v20.20.2 / npm 10.8.2; Express absent, node:sqlite unavailable. Test runner is node --test; no formatter configured.
- Confirmed mismatches: README counts two blocks where its quick start has one and claims source slices remain retained; tutorial omits SQLite runtime requirement and misstates load() caching; example strict CSP blocks its browser script and docs inline assets; demo watches only /users rather than its includes example. Reported before editing.
- Scope: correct prose and complete Express snippet; move the existing example display script to a shared static asset served by both demo servers; retain strict CSP and allow only hashes of trusted documentation inline assets; watch the includes demo in development. Add focused example tests, with real SQLite/Express limitations explicit. No dependencies or core API changes.
- Files modified in this audit: `README.md`, `docs/index.html`, `TODO.md`, `CHANGELOG.md`, `TASK_PROGRESS.md`, `example/server.js`, `example/express-server.js`, `example/page.html`, `test/weld.test.js`, and the stale buffer-ownership comment in `src/compiler.js`. Created `example/public/users.js` and `test/examples.test.js`; no audit deletions. A concurrent unrelated deletion of CLAUDE.md was observed and preserved, without staging it or including it in suggested commit commands.
- Fixes: both demos serve the existing display logic at /assets/users.js; Express preserves strict CSP, adds exact hashes for the docs inline script/style, and watches both /users and /with-partials in development. README covers routes, asset serving, startup hash/restart behavior, runtime/Express requirements, imports, namespace stability, and benchmark scope. Docs correct caching, source ownership, namespace use, include expansion, compile errors, nonce padding, SQL binding, and trusted compiler input; historical coverage is labeled as such.
- Focused verification: initial example tests passed 8/8; added a ninth syntax test after finding README annotations were not JavaScript comments. `node --test test/examples.test.js`: 9 pass, 0 fail (209.0428 ms). Tests use stub server/Express wiring, actual asset bytes and docs hashes, VM execution of client code, caught asset/docs/render errors, actual compile/render plus VM execution of the README HTML snippet, and syntax parsing of its annotated weld examples. Shipped SQLite test also asserts its external asset tag, still conditional on node:sqlite.
- Tool note: one multi-file patch reported a missing source-comment context; inspection showed that comment and TODO edits had applied, while the SQLite-test assertion had not. Applied the missing assertion separately; no runtime/test failure occurred.
- Final checks: full suite before the ninth test: 154 pass / 0 fail / 1 SQLite skip (155 total, 15051.5003 ms). Final npm test: 155 pass / 0 fail / 1 SQLite skip (156 total, 18323.4232 ms). node --check passed for all 14 JS files; 3 README JS snippets and 1 docs inline script parse. Verified all docs anchor targets (25 IDs). All example HTML files were scanned and executable weld bodies syntax-parsed without executing SQLite. package.json parses; npm pack --dry-run --json exited 0 with exactly 11 intended package files and no fixtures. git diff --check passed. No configured formatter/linter/build script.
- Cleanup/limits: `.weld-docs-temp` contains only task-created fixtures and npm dry-run cache and is removed after verifying its absolute repository-local path. No dependencies installed, staging, commits, pushes, or history changes performed. No real SQLite/Express or browser/CSP integration run: current Node 20 lacks node:sqlite and Express is absent. Example wiring/client code and CSP hashes were tested with stubs/VM; HTML prose and tags were manually reviewed, not validated by a full HTML parser or browser. No claim of cross-platform integration verification.

## HTTP load measurement and watcher scaling — 2026-10-17

- Objective: measure a real 1,000-page HTTP project under concurrent small/large-export requests and slow readers, then reduce development watcher handle growth. Status: complete, verified, and ready for review.
- Inspected: current AGENTS.md, package.json, benchmark.js, compiler watcher implementation, router startup, watcher and HTTP test inventory/helpers, watcher type declarations, README benchmark section, docs hot-reload section, changelog/progress records. Test command remains `npm test` / `node --test`; Node v20.20.2 and npm 10.8.2 meet the declared runtime. No formatter/build/lint configuration.
- Git: existing uncommitted work preserved; main matches cached origin/main and no other branches are present. Remote PRs remain unverified because gh is unavailable. No commits or branch changes authorized.
- Scope: share directory watch handles across pages while retaining per-file dependency filtering, missing-file diagnostics, reconciliation, and close semantics. Add a separate HTTP benchmark using a child server process so server CPU/memory are not conflated with load generation; no dependencies or public API additions.
- Planned verification: baseline/full suite, focused watcher tests (handle sharing/release, event filtering, atomic replacement, null filenames, failure recovery), benchmark success and caught failure checks, JavaScript syntax and whitespace checks. All task fixtures remain inside the repository.
- Files changed this task: `src/compiler.js`, `test/weld.test.js`, `package.json`, `README.md`, `docs/index.html`, `TODO.md`, `CHANGELOG.md`, `TASK_PROGRESS.md`; created `benchmark-http.js` and `test/benchmark-http.test.js`. No dependencies, lockfiles, exports, or types changed. Prior uncommitted serializer/CPU benchmark work and user AGENTS.md edit preserved.
- Watcher implementation: shared directory records dispatch only to matching filenames (case-insensitive on Windows), with a conservative all-subscriber fallback for filename-less events. Per-page reference counts retain shared handles through include reconciliation and repeated close; last subscription closes the handle. Missing-file/open errors keep existing diagnostics; pinned directory dependencies retain their previous behavior. Existing page replacement keeps working after repeated atomic renames.
- Tests: added directory sharing/release across 100 pages, targeted/Buffer/null filename dispatch, repeated atomic replacement, caught ENOSPC retry, pinned directory dependencies, and Windows filename-alias reference counts. Updated the handle-reuse assertion from two file handles to one directory handle; the first focused run failed only that obsolete implementation assertion (expected 2, actual 1), assessed and updated to the intended new requirement. Next focused run: 15 pass, 0 fail; expanded watcher run: 19 pass, 0 fail. Six new benchmark tests cover success and caught startup, request, premature-child-exit, fixture, and corrupt-body errors.
- HTTP benchmark: separate child server per workload mounts and precompiles 1,000 generated file-routed pages. Uses keep-alive concurrent clients, independent expected response bytes with page/user identity, Content-Length checks, latency percentiles, child-process CPU, 10 ms sampled RSS/heap, process lifetime peak RSS, and drain counts. Smoke and caught startup/request/fixture/child-exit failures passed; added a corrupt-body rejection test. Fixtures are created inside the repository and cleaned even on errors.
- Verification: baseline npm test 134 pass / 0 fail / 1 SQLite skip (5670.3585 ms). HTTP benchmark test file initially 5 pass / 0 fail (11474.6084 ms). Intermediate full suite: 143 pass / 0 fail / 1 skip (11510.5518 ms); after two edge-case tests: 145 pass / 0 fail / 1 skip (18805.1072 ms). Final full suite including Windows alias coverage: 146 pass / 0 fail / 1 SQLite skip, 147 total (15429.276 ms). Syntax checks pass after each JavaScript edit; package.json and the docs inline script parse, git diff --check passes. No configured formatter/linter/build script. HTML prose/tags manually reviewed; attempted Python HTML tokenization could not run because the installed python.exe is an inaccessible Windows Store launcher and no py launcher exists. No HTML layout/browser verification performed; only prose was edited.
- Full `npm run bench:http` exited 0. Small: 2,000 requests, concurrency 32, 4415.01 verified requests/s, p50/p95/p99 6.307/11.476/25.970 ms, server CPU 625 ms, sampled peak RSS/heap 83.62/19.79 MiB, process peak RSS 84.52 MiB. Large rows: 256 requests, concurrency 32, 99.90 requests/s, 298.436/357.769/365.227 ms, CPU 2687 ms (~105% of one core), sampled RSS/heap 121.50/54.72 MiB, process peak RSS 123.35 MiB, 256 drains. Slow readers: 64 requests, concurrency 8, 38.29 requests/s, 197.879/237.061/256.693 ms, CPU 563 ms, sampled RSS/heap 97.34/31.86 MiB, process peak RSS 97.36 MiB, 64 drains. All 2,320 measured responses verified; zero client/server errors. Warmups excluded; slow readers deliberately pause 10 ms after every received chunk.
- Actual OS handle comparison: loaded 1,000 real pages sharing one partial in a second directory. Saved pre-change compiler opened/closed 2,000/2,000 handles; current compiler opened/closed 2/2. No handle leak observed in this lifecycle check.
- Concurrent Git change: commit 13019b4 arrived externally during this task, including some in-progress watcher work and the generated `.weld-scale-temp/compiler.before.js` snapshot. Main and origin/main remain aligned. No commits/history edits were performed by this agent. The snapshot was unchanged from our generated baseline; it is removed as task-fixture cleanup, leaving a reviewable deletion rather than rewriting the external commit.
- Documentation/changelog: README explains the new command and metric limits; docs describe shared handle release and filename-less events; TODO moves per-file watcher scaling to Done; changelog records completed changes. Cleanup removes `.weld-scale-temp` after verifying its absolute repository-local path, including the generated baseline and 1,000-page comparison fixture.
- Final check: cleanup completed; all 12 JavaScript files pass node --check, package.json parses, and git diff --check reports no errors. Final status has the eight modified files, two new benchmark files, and the generated snapshot deletion listed above; main/origin/main remain 0 ahead / 0 behind. No agent commits, staging, pushes, or dependency changes.
- Findings/limits: large row exports consume roughly one server core in this synthetic workload; no database or external service is modeled. Throughput includes client verification work and local contention; client/server are separate processes on one Windows/Node 20 machine, not deployment capacity figures. CPU percent can exceed 100 with Node's other threads; sampled memory may miss short peaks and process peak RSS includes startup. macOS watcher CI remains advisory and was not reproduced; SQLite and Express examples are not exercised here.

## Large-project performance implementation — 2026-10-17

- Objective: improve large-project compilation and large-export performance with measured gains, preserving existing APIs, emitted bytes, validation, limits, and atomic errors. Status: complete, verified, and uncommitted.
- Inspected: current `AGENTS.md`, `package.json`, `TODO.md`, changelog/progress history, `src/serializer.js`, `src/scanner.js`, compiler compile/render paths, existing `benchmark.js`, representative serializer/limit/HTTP tests, README security contract, and CI runtime matrix. No nested instructions or formatter/linter configuration found.
- Git: main matches cached origin/main; no other branches present. Existing user AGENTS.md edit and earlier progress notes preserved. Open PRs cannot be checked with gh (not installed); remote state not refreshed.
- Runtime/test method: Node v20.20.2 satisfies >=20; `npm test` is `node --test`. Fixtures and baseline snapshots will be confined to `.weld-performance-temp` inside this repository and removed at completion.
- Experiment: in-memory escape lookup prototype produced identical sample bytes and reduced HTML-text export time from 5.00–5.16 to 3.23–3.31 ms over three alternating rounds; ordinary rows had no consistent gain. Initial probe replacement failed before execution; corrected probe succeeded, with no source edits or product failure.
- Changes: fixed escape lookup replaces per-character hexadecimal formatting; clientScript measures only the wrapper after serialize charges the JSON bytes. Compiler reuses the existing parse when no includes need expansion; expanded documents retain their final scan and existing diagnostics. No dependencies, new runtime functions, or public API changes.
- Files modified this task: `src/serializer.js`, `src/compiler.js`, `test/weld.test.js`, `benchmark.js`, `README.md`, `CHANGELOG.md`, `TASK_PROGRESS.md`. README documents benchmark scope; changelog records completed optimizations and expanded benchmark. Earlier user AGENTS.md edit remains untouched. No persistent files created/deleted.
- Tests added: large mixed-character strings/keys round-trip and exact escapes; multi-block nonce-inclusive exact/one-byte-over limits, matching render bytes and browser namespace, zero writes on failure; 64-page setup/request isolation with string/Buffer inputs; empty/static/setup-only inputs retain their compiled bytes after the source Buffer changes.
- Checks: pre-change `npm test`: 130 pass / 0 fail / 1 SQLite skip (4014.5103 ms). Focused serializer checks: 38 pass / 0 fail / 95 filtered/skipped. Focused compile/include checks: 30 pass / 0 fail / 103 filtered/skipped. Full suite after all four added tests: 134 pass / 0 fail / 1 SQLite skip, 135 total (3922.0409 ms). `node --check` passed after each JavaScript edit; `git diff --check` passed. No configured formatter/linter/build script.
- Measurements so far: three alternating clientScript rounds, identical bytes: HTML text 5.51–6.07 -> 3.42–3.52 ms; Unicode 1.358–1.365 -> 1.081–1.135 ms; ASCII and rows essentially unchanged. 1,000-page compile prototype: warmed baseline 63.77–64.19 ms vs 57.90–59.91 ms; first round 135.41 vs 105.96 ms includes JIT/cache effects. Broader benchmark now covers four large payloads, renderToBuffer/render with a no-socket sink, and a retained 1,000-page collection.
- Final benchmark: `npm run bench` exited 0 and completed every scenario. An alternating three-round A/B run used the same extended benchmark with saved original compiler/serializer sources loaded in memory at their original module paths (other modules unchanged). Output byte counts matched in every scenario. Warmed 1,000-page compilation: before 69.539/67.199 ms, after 53.969/51.785 ms (about 23% less time). Median no-socket render: HTML text 5.805713 -> 3.668343 ms (37% less); Unicode 1.402164 -> 1.073706 ms (23% less); rows 2.414665 -> 2.332121 ms (3%, not a substantial gain). Small-export results were noisy (rounds varied in sign); no speedup claimed for them. Buffer-render median: HTML text 5.933164 -> 3.708007 ms; Unicode 1.583940 -> 1.135805 ms. First compile round excluded from warmed claim because of JIT/function-cache effects.
- Final review: all 10 JavaScript files pass `node --check`; `git diff --check` passes. Reviewed complete changed statements, escape literals, object/array delimiters, call sites for changed internal return shape, unused helper removal, and source-buffer ownership. Public behavior unchanged, so no API/type/doc contract changes required. README and changelog are current. Markdown has no configured parser/formatter.
- Cleanup: removed `.weld-performance-temp` and all task-created snapshots/fixtures after verifying the absolute path was inside this repository; final git status contains only the seven listed task files and the preserved user AGENTS.md edit.
- Remaining/limitations: none for this scoped optimization. Benchmarks isolate local CPU work on Windows/Node 20; no production HTTP load or other runtime/platform performance testing. Existing real HTTP/backpressure/disconnect/isolation tests passed in the full suite. SQLite example unavailable on Node 20; Express integration not executed. Watcher handle scaling, application database work, caching policies, and macOS advisory CI are unchanged. Remote PR state remains unverified.

## Performance assessment — 2026-10-17

- Objective/status: identify evidence-based speed improvements; assessment complete, no implementation changes requested or made.
- Inspected: `benchmark.js`, `package.json`, `src/compiler.js` render paths, `src/serializer.js`, and historical performance measurements in this file. Git still shows main tracking origin/main, with only the existing AGENTS.md edit and this progress file modified; remote PR state remains unverified (gh unavailable).
- Measurements on Node v20.20.2: `npm run bench` exited 0; 70,098-byte source, compile 2.88 ms, 10,000 renders in 389.502 ms, 25,674 renders/sec, mean 0.03895 ms. This benchmark uses renderToBuffer and does not measure HTTP throughput.
- Inline exploratory probe exited 0, three rounds: approximately 70 KB of static HTML plus one tiny export took 43.58–61.55 microseconds/render with renderToBuffer and 2.82–4.82 microseconds/render with render against a fake response that always accepts writes. Serializing 2,000 rows (227,781 JSON bytes) took 2.26–2.68 ms/call. Probe performed no filesystem writes; fake-response numbers exclude socket, header, and backpressure costs and are not capacity estimates.
- Priorities: measure HTTP workloads with representative data; use the existing handler/render path when a full Buffer is unnecessary; reduce or appropriately cache application query results; benchmark removing repeated UTF-8 scans in clientScript while retaining exact payload limits; consider precomputed static lengths and a static-page fast path if profiles justify them. A hand-written serializer was historically slower; preserve single-read snapshots and atomic error behavior.
- Files changed: `TASK_PROGRESS.md` only. Tests added/updated: none. Runtime code unchanged; no fresh correctness suite required for these read-only probes (previous baseline: 130 pass, 1 SQLite skip). `node --check` passed for compiler.js, serializer.js, and benchmark.js; `git diff --check` passed with no output. Markdown has no configured parser or formatter. No changelog entry required for investigation.
- Limitations: no CPU profile, production workload, HTTP load test, cache implementation, or optimization speedup measured. Baseline variability prevents inferring a regression from historical results. No outstanding work for this assessment; implementation requires choosing a measured target.

## Project familiarization — 2026-10-17

- Objective: learn the current project, architecture, public contracts, tests, and known work without changing runtime behavior.
- Status: complete; implementation and documentation inspected, baseline verified.
- Inspected: `AGENTS.md`, `CLAUDE.md`, `package.json`, `README.md`, `TODO.md`, `CHANGELOG.md`, this file, `.gitattributes`, `.github/workflows/ci.yml`, all six `src/*.js` modules, `types/index.d.ts`, `benchmark.js`, both example servers, example pages and partials. Reviewed the test inventory and representative lifecycle, serializer, watcher, and HTTP tests in `test/weld.test.js`; inspected documentation headings and API reference in `docs/index.html`.
- Architecture: scanner identifies byte ranges; compiler expands includes, executes setup once, and retains static buffers plus request handlers. Render resolves request blocks concurrently and serializes all exports before writing. Serializer snapshots plain data and escapes scripts with depth and per-render byte limits. Router builds its table at startup; watch reconciles include dependencies; shared caches process-wide resources.
- Contracts: CommonJS, no dependencies, Node >=20; client exports use `window.weld`; setup state is shared across requests; template code is trusted Node code. SQLite example requires Node >=22.5.
- Git: local `main` and cached `origin/main` match (0 ahead / 0 behind); no other local or remote-tracking branches. Existing user modification to `AGENTS.md` preserved. Open PR check unavailable: `gh` is not installed; remote state was not refreshed.
- Files modified this task: `TASK_PROGRESS.md` only. No source, tests, dependencies, or public documentation changed. No tests added or updated; no changelog entry required for internal familiarization.
- Verification: Node v20.20.2 and npm 10.8.2 satisfy the declared runtime. `npm test` exited 0: 131 tests, 130 passed, 0 failed, 1 skipped (SQLite example requires Node >=22.5), duration 4397.5063 ms. `node --check` passed for all 10 JavaScript files (six source modules, test file, benchmark, two example servers). `git diff --check` passed with no output. No formatter, lint, or build script is configured; Markdown has no configured parser/checker.
- Test fixtures: redirected TMP/TEMP to `.weld-learning-temp` inside the repository; all task-created fixtures and that directory were removed after verifying the absolute cleanup target. No persistent files created or deleted.
- Known limitations: macOS watcher CI remains advisory; watcher handle count grows per file; setup is eager; failed compiles retry per request; Express is optional and its example is not integration-tested. Earlier sections below are historical and include superseded claims; `TODO.md` reflects later work more accurately.
- Remaining: none for familiarization. Not run: SQLite example, Express integration, benchmarks, browser checks, other Node/platform versions, or remote CI/PR verification. No performance or cross-platform guarantees inferred from this baseline.

## Objective

Make the WeldJS prototype fast, memory-light, and secure, without expanding the
`<weld>` API surface. Scope agreed with the user: fix confirmed defects plus a
performance/memory pass. Framework features (router, hot reload, sessions) were
explicitly out of scope. A follow-up instruction required avoiding unbounded loops.

## Status

Complete through the twenty-second pass. 131 tests; all pass on Node 25, and 130
pass with 1 skipped on Node 20 (the example needs node:sqlite, Node 22.5+).

One item outstanding: the new CI workflow has never been executed, which requires a
push. Recorded in `TODO.md`.

## Files inspected

- `src/index.js`, `src/scanner.js`, `src/compiler.js`, `src/serializer.js`, `src/shared.js`
- `test/weld.test.js`, `example/server.js`, `example/page.html`
- `benchmark.js`, `package.json`, `README.md`, `AGENTS.md`

## Files changed

- `src/serializer.js` — rewritten as a validate-and-copy walk feeding native `JSON.stringify`; added depth cap and `__proto__` rejection; five chained regex escape passes collapsed to one.
- `src/compiler.js` — added `buildRuntimeParts`, which merges runs of static HTML and drops setup placeholders; both render paths now write a precomputed buffer.
- `src/scanner.js` — `findOpeningTag` converted from `while (true)` to a length-bounded loop.
- `src/index.js` — exports `MAX_DEPTH`.
- `test/weld.test.js` — added 7 tests.
- `CHANGELOG.md` — created.
- `TASK_PROGRESS.md` — created.
- `README.md` — documented the new export restrictions and linked the docs page.
- `docs/index.html` — created. Single self-contained documentation page (tutorial, guide,
  `req`/`res` access, Express, API reference, security, limitations). No external assets.
  Verified in a browser: 20 nav links, 0 broken anchors, 14 sections, no horizontal overflow.
  Markdown drafts (`docs/README.md`, `docs/tutorial.md`, `docs/guide.md`) were consolidated
  into it and removed to avoid two sources of truth.

## Defects found and fixed

Each was confirmed by a probe script before fixing and re-verified after.

1. **Validation was not binding on emitted output.** `assertSerializable` walked the
   value, then `JSON.stringify` walked it again. Probe: an accessor validated as
   `"safe"` and emitted `</script><script>alert(1)</script>`. The character escaping
   still blocked that specific breakout, so this was not a proven XSS, but every
   export restriction was bypassable. Fixed by reading each property exactly once
   into a plain-data copy and serializing the copy.
2. **`__proto__` reached a live object literal.** Probe confirmed the emitted
   `const x = {"__proto__":{...}}` replaced the prototype on the client
   (`Object.hasOwn(x, '__proto__') === false`). Escaping the key was tested and does
   **not** work. Fixed by rejecting the key.
3. **No depth limit.** Deeply nested data threw `RangeError: Maximum call stack size
   exceeded`, failing the request. Fixed with `MAX_DEPTH = 64`.

## Second pass: edge-case debug sweep

A 29-check sweep covering scanner boundaries, UTF-8/CRLF handling, backpressure,
serializer limits, and client-side validity of the emitted script. 27 passed
immediately; 2 found real defects, both now fixed in `src/scanner.js`:

- **Duplicate `var` names** across blocks emitted `const x=1; const x=2;` — a
  client-side `SyntaxError` that disables every script on the page while the server
  still returns 200. Now rejected at compile time.
- **Reserved words** (`class`, `let`, ...) were accepted as `var` names because only
  the identifier shape was validated. Same silent-breakage result. Now rejected.

Confirmed working by the same sweep: empty input, `<weldfoo>` not matching, a bare
trailing `<weld`, nested/unclosed rejection, UTF-8 and CRLF preserved across merged
static runs, `Object.create(null)` accepted, `Date`/`Map` rejected, `__proto__` caught
when nested and inside arrays, array holes rejected explicitly, depth boundary exact at
64 accepted / 65 rejected, and the backpressure path resuming correctly on `drain`.

## Tests

Added to `test/weld.test.js`:

- accessor properties are read exactly once
- `__proto__` keys are rejected
- over-deep nesting yields a `TypeError`, not a stack overflow
- nesting at the depth limit still serializes
- line separators and ampersands are escaped
- adjacent static html is merged into one buffer per run
- `render` and `renderToBuffer` produce identical bytes
- duplicate client variable names rejected at compile time
- reserved words rejected as client variable names
- distinct variable names still compile
- emitted client script parses as valid JavaScript (`vm.Script`)

Result: `node --test` → 17/17 pass, 0 fail. Edge-case sweep → 29/29.

## Measurements

| Measurement | Before | After |
| --- | --- | --- |
| Page renders/sec (`npm run bench`) | 34,291 | 31,360–34,707 across 5 runs |
| Serialize 2,000-row payload | 1.94 ms | 2.61 ms |
| Streaming writes, 12 interleaved setups | 15 | 3 |
| Streaming writes, `example/page.html` | 4 | 3 |

Page render throughput is unchanged: the 34,291 baseline falls inside the observed
post-change range, so the benchmark cannot distinguish them.

## Third pass: rename to WeldJS

Project renamed from NodeHTML to WeldJS; delimiter `<node>` → `<weld>`;
`NodeHtmlSyntaxError` → `WeldSyntaxError`; internal part type `'node'` → `'weld'`;
`test/nodehtml.test.js` → `test/weld.test.js`; package name → `weldjs`.

The rename was applied by an explicit ordered rule set rather than a blanket
find-and-replace, so `node:` builtin specifiers, "Node.js", and the `node` binary were
left untouched. One assertion (`!first.includes('<node')`) would have been left passing
vacuously by a naive rename and was corrected to `'<weld'`.

Verified after rename: 17/17 unit tests, 29/29 edge-case sweep, example server returns a
correctly escaped page over real HTTP, benchmark at 36,333 renders/sec.

## Fourth pass: second edge-case sweep

A 24-check sweep of areas the first sweep did not reach: `shared()`, attribute parsing,
empty/degenerate blocks, real concurrency, and further serializer cases. 23 passed; 1
found a real defect, now fixed in `src/compiler.js`:

- **Export errors did not identify the failing block.** A page with many blocks reported
  only `Cannot export function at $`, with no way to tell which one. Errors are now
  wrapped with the variable name and page path, preserving the original as `error.cause`.

`shared()` was previously untested and passed all five checks: the factory runs once for
concurrent callers, the resolved value (not the promise) is cached, a rejected factory is
evicted and can be retried, concurrent callers all observe the rejection, and invalid
keys/factories are rejected.

Also confirmed: concurrent renders of one page stay isolated (alice/bob/carol did not
cross), a Proxy is read exactly once by the serializer, a throwing getter propagates
cleanly, inherited enumerable properties are excluded, `>` inside a quoted attribute
value does not terminate the tag, single quotes and newlines inside the opening tag parse,
Buffer and string input produce identical output, and 60 blocks map to the correct handlers.

Noted, not changed: `page.parts` is only shallowly frozen, so the array itself is mutable.
This is server-side trusted code, so it was left alone rather than widening scope.

## Fifth pass: is async necessary?

Measured the three separate places async appears, rather than assuming.

| Cost | Measured | Verdict |
| --- | --- | --- |
| `async` fn call + await vs sync call | 0.073 us vs 0.002 us | 43x relative, negligible absolute |
| Sync handler + thenable check in `renderToBuffer` | -3.4% (noise) | not worth it |
| Fully sync `renderToBuffer` | 7.1% faster | blocked; handlers may be async |
| Awaited `writeChunk` helper in `render()` | **16.8% faster** to inline | **applied** |

Applied the one change that paid: `writeChunk` was an `async function` allocating a
promise per chunk even when `write()` returned true. Inlined it, awaiting `once(response,
'drain')` only on actual backpressure. Real streaming throughput on a 51 KB page went from
~730,000 to ~870,000 renders/sec (~18%), matching the isolated prediction.

Compilation must stay async — setup blocks use top-level `await` (`await shared(...)` in
`example/page.html`), so a synchronous `compileFile` would have to ban that. Handlers must
stay async-capable for database work; blocks that never await pay about 0.07 us each.

## Sixth pass: behaviour at 1,000 pages

Measured what actually degrades at scale, rather than assuming it was render speed.

| Measure | Before | After |
| --- | --- | --- |
| Compile 1,000 pages (10 KB each) | 72 ms | 78 ms |
| Retained memory ratio to source | 2.12x | 1.20x |
| Buffer memory for 9.3 MB of HTML | 17.6 MB | 9.2 MB |
| Per page | 20 KB | 11 KB |
| Render, page[0] / page[999] | 1.54 / 1.41 us | 1.63 / 1.52 us |

Findings:

- **Render cost does not depend on page count.** page[999] renders as fast as page[0].
- **Compile time is a non-issue.** 0.08 ms per page; 1,000 pages cost 78 ms at boot.
- **Memory was the real problem.** The static-run merging added in the earlier pass left
  single-slice runs as subarray views, and one surviving view pins the entire original
  source buffer alive next to the merged copies — so each page cost roughly its own size
  twice. Now every run is copied into a fresh allocation and the source is dropped,
  bringing buffer memory to ~1:1 with the HTML.
- `page.source` is removed as a result. Nothing in the codebase read it; only the docs
  referenced it.

A first prototype measurement reported 0.17x, which was a GC-liveness artifact of the
harness. Re-measured by summing the underlying ArrayBuffer allocations reachable from the
retained pages, giving 0.99x, which the real implementation then confirmed.

## Seventh pass: two-phase render

Requirement from the user: the response should be sent complete, in one go.

`render()` now resolves all request blocks concurrently, then emits. Effects:

| Measure | Before | After |
| --- | --- | --- |
| Page with 3 independent ~10 ms blocks | 42.9 ms | **14.4 ms** |
| Static-page framework overhead | 1.14 us | 1.77 us |
| Bytes written when a block fails | leading HTML already sent | **0** |
| Transfer encoding | chunked | **Content-Length** |

- Blocks run concurrently because they are independent by construction: sharing state between
  them would require setup scope, which is shared across requests and already unsafe.
- Serialization happens before any write, so export errors are atomic too.
- `Promise.all` settles on the first rejection while siblings keep running, so every handler
  promise gets its own `.catch()` to prevent unhandled rejections from killing the process.
- Writes are corked/uncorked around the loop, and uncorked before awaiting `drain`.
- `Content-Length` is only set when `response.headersSent` is false and `setHeader` exists.
  `writeHead()` sets `headersSent` immediately (verified), so `example/server.js` was changed
  to use `setHeader`. Verified over real HTTP: `Content-Length: 413`, no chunked encoding.

Cost: the static-page framework overhead rose from 1.14 us to 1.77 us, because the emit phase
builds a chunk list and totals its length before writing. That is 0.6 us against a 28 ms saving
on an I/O-bound page.

Tests added: concurrent execution (3x40 ms completing under 100 ms), zero bytes written on
failure, `Content-Length` matches `renderToBuffer().length`, and no header write when headers
are already sent.

## Eighth pass: export size caps

Closes the last unbounded-input path. `MAX_EXPORT_BYTES = 1 MB`, spent during the
snapshot walk so an oversized value is rejected as soon as the limit is crossed rather
than after the whole structure has been copied. Array element cost is charged up front so
a hostile array is rejected before a copy of it is allocated, and a string's length is
charged before it is retained.

The budget is per export: each `var` block gets a fresh one, verified by a test that
renders the same near-limit page twice.

Cost: about 1-2% on a 224 KB payload (2.61 ms before, ~2.65 ms after, stable across three
runs). An intermediate closure-based budget measured ~10% slower and an inlined variant
gained nothing back, so the final version uses a plain helper — the clearest of the three
and also the fastest.

Tests added: oversized array rejected with the path named, single oversized string
rejected, huge sparse array rejected before its elements are walked, a normal 500-row
payload well inside the limit, and the budget proven per-export rather than cumulative.

## Ninth pass: rules audit and Express example

Audited every file against `AGENTS.md` by probing each public entry point rather than
reading for compliance. Result: one genuine violation, one weakness, both fixed.

**Violation — silent coercion.** `scan()` and `compileSource()` passed input straight to
`Buffer.from`, which accepts an array and reinterprets its elements as bytes, so
`compileSource([60,112,62])` compiled `<p>` instead of rejecting a wrong-typed argument.
This is exactly what the rules forbid: "do not silently coerce, repair, default, truncate,
discard, or reinterpret invalid data". Now rejected explicitly.

**Weakness — incidental validation.** Every other entry point did throw, but only because
a Node builtin failed downstream, producing errors like `The "paths[0]" argument must be
of type string` that name neither WeldJS nor the offending argument. `compileSource`
options/filename, `compileFile` path, and the `render` response are now validated at the
boundary with errors that name what was wrong.

`shared()` already validated its own arguments and needed no change.

Added `example/express-server.js`. Express is deliberately **not** added as a dependency,
since the rules forbid adding one that is not required and the example works for anyone
who installs it themselves. Verified: the file parses (`node --check`), and the exact call
sequence it uses was exercised against a real `http.ServerResponse` — Express's `res` is
one — giving `200` with `Content-Length: 413` and no chunked encoding, and a simulated
block failure producing a clean `500` with no truncated page. The Express-specific wiring
(routing, `express.static`, error middleware) is **not** executed here because the package
is not installed.

## Tenth pass: page.handler

User feedback: serving a page should not require writing `async`, `await`, `res.end()`, or
a try/catch in the route. Added `page.handler(request, response, next?)`:

```js
app.get('/', page.handler);
```

- Renders, then ends the response.
- Forwards failures to `next`, which reaches Express's error middleware with nothing
  written, since render is already atomic.
- Sets `content-type: text/html; charset=utf-8` only when nothing has set one, so callers
  can set their own headers first.
- Without `next`, returns the promise rather than swallowing the failure. Express passes
  `next` to every route handler, so the Express path always forwards.

Verified over real HTTP without Express (Express's `res` is an `http.ServerResponse`):
200, `content-type: text/html; charset=utf-8`, `Content-Length: 413`, no chunked encoding,
response ended. Four tests added covering ending, content-type defaulting and not
overriding, error forwarding with zero bytes written, and the returned promise.

Three stale Express snippets in `docs/index.html` still showed the old
`async`/`await`/`res.end()` form and were replaced. The docs now contain no
`await page.render(req, res)` and no `res.end()` outside a comment describing their
absence.

## Eleventh pass: handler sweep

An 11-check sweep of `page.handler`, including four over real HTTP. One defect found:

- **Inconsistent error channel.** `handler` read `response.headersSent` before entering its
  promise chain, so an unusable response threw synchronously from the call site while every
  other failure arrived via `next`. `handler(req, null).catch(...)` therefore crashed rather
  than rejecting. Express masks this by catching sync throws, but the contract was
  incoherent. The header default now runs inside the chain, so all failures report the same
  way. Confirmed by re-running the sweep: "no sync throw".

Confirmed working: the response is ended exactly once on success and never on failure; a
throwing `end()` reaches `next` rather than vanishing; content-type is not set once headers
are sent; a response without `getHeader` still works; HEAD returns correct headers with an
empty body; 20 concurrent HTTP requests each received their own data; and a failing block
produced a real 500 with no page content leaked.

Tests promoted into the suite: error-channel consistency across `null`/`undefined`/`{}`/`42`,
the rejected-promise contract without `next`, and a full real-HTTP request asserting status,
content-type, Content-Length matching the body, and no chunked encoding.

## Twelfth pass: load(), removing the async wrapper

User feedback: the server was still wrapped in `async function main()` purely to hold the
`await compileFile(...)`. Added `load(filename)`, which returns the page synchronously and
compiles in the background. The whole server is now synchronous.

- Requests arriving before compilation finishes wait for it. Verified over real HTTP: a
  request fired immediately after `listen` returned 200 with the correct body, and a second
  request returned byte-identical output.
- Pages are cached by resolved path, so `load(abs)` and `load(relative)` return the same
  page and setup blocks are not run twice. This closes the caching gap noted earlier.
- `page.ready` exposes the compile promise.

Trade-off accepted: `compileFile` failed at boot, which stopped a malformed page from ever
serving. `load` cannot do that without an await, so a compile failure is instead reported
on stderr immediately, rejects `page.ready`, and fails each request through `next`. Callers
who want the old behaviour add `page.ready.catch(() => process.exit(1))`, which the example
documents.

Tests added: synchronous return and successful serve, caching across equivalent paths,
compile failure surfaced through both `ready` and `next`, and argument validation.
`clearLoaded()` was added so the cache does not leak between tests.

Docs updated: the tutorial and Express sections no longer contain an `async function main`
wrapper anywhere.

## Thirteenth pass: load() sweep

A 9-check sweep of `load()`. Three defects found, all fixed.

- **A failed compile was cached permanently.** A page that failed to compile stayed broken
  for the life of the process even after the author corrected the file, and a path that did
  not exist yet could never load once it appeared. `shared()` already evicted failed
  entries, so the library had two caches with opposite semantics. `load()` now evicts too.
- **Missing-file failures stuck** for the same reason; same fix.
- **`parts` was absent** on a loaded page, so it did not expose the same surface as a
  compiled one. Added as a getter that reads `undefined` until compilation finishes.

Confirmed working: concurrent `load()` before compilation finishes returns one page, setup
runs exactly once across repeated loads, `clearLoaded()` forces a fresh compile, `render`
and `renderToBuffer` both work through a loaded page, and 30 HTTP requests arriving during
compilation all returned 200 with their own correct data.

## Fourteenth pass: make failed compiles actually recoverable

The thirteenth pass evicted failed entries from the `load()` cache, which was an incomplete
fix. Evicting the map entry only helps a caller that calls `load()` again; a server calls
it once at boot and then holds the page object, whose `ready` promise had already rejected.
Verified: correcting the file left the held page failing forever.

The retry now lives on the page object. `ensureCompiled()` caches only a successful compile
and clears the pending promise on failure, so the next request tries again. `ready` became a
getter for the same reason — a fixed promise would replay the old error forever.

Verified with the real-server pattern: load once, hold the object, compile fails, correct
the file, and the next request succeeds with `parts` populated. No restart, no second
`load()` call.

Cost of the retry, measured on a ~16 KB page: a persistently broken page recompiles per
request at 0.45 ms, against 0.012 ms for a healthy one — about 37x, still 2,200 requests
per second. Accepted without a cooldown: this is a short-lived error state, and a retry
throttle would be speculative complexity. If a broken page under sustained load ever
matters, a minimum interval between attempts is the obvious next step.

Tests added: a held page recovering after correction, and a successful compile not being
repeated on later requests.

## Fifteenth pass: routing, CSP nonce, hot reload, includes

Four features, built in the order the user asked for. Ordering note raised up front: hot
reload needs to know about include dependencies, so `watch()` was designed to take a
dependency set and includes plugged into it without rework.

**File-based routing** (`src/router.js`). Route table built once at startup by walking the
directory; the filesystem is never consulted at request time, so traversal has nothing to
match. Verified over raw sockets, because Node's HTTP *client* normalises `%2e%2e` before
sending and made an early check look like a failure: `/blog/%2e%2e`,
`/%2e%2e/%2e%2e/etc/passwd`, `/blog/..`, `/blog/%00` and `/blog/%ZZ` all return 404.
Static routes are one Map lookup; dynamic routes are bucketed by segment count. Symlinked
directories are not followed and the walk is depth-capped at 32.

**CSP nonce**. The inline `<script>` was incompatible with a strict policy. A nonce on
`res.locals.cspNonce` or `res.locals.nonce` is applied automatically — zero configuration
for the common helmet setups. A malformed nonce is refused rather than escaped: escaping
produces a tag the policy will not match, which fails as a blank page instead of an error.

**Hot reload** (`watch`). Debounced rebuild on change, setup blocks re-run, idempotent per
page, `close()` stops it, and included files are watched too. `page.invalidate()` was added
to support it and is useful on its own.

**Includes**. `<weld src="...">` is expanded before scanning, so the scanner and compiler
are unchanged and the included markup merges into the surrounding static runs — a page with
two partials still writes two buffers. Duplicate variable names across a partial and its
page are caught by the scanner's existing check, for free. Cycles refused, depth capped
at 16.

Regression check: render throughput unchanged at 33,000-35,000 renders/sec across four runs
(one 28,294 outlier was not reproducible). Unit tests 43 -> 64; all five sweeps still pass.

One test earned its keep: "a loaded page exposes the same surface as a compiled one" failed
the moment `dependencies` was added to compiled pages but not loaded ones.

## Forward-looking risks

A review of what works today but becomes a problem as the project grows is recorded in
`TODO.md`. Two items there were confirmed by measurement rather than inspection: client-side
global collisions break every script on a page, and the 1 MB export cap is per block rather
than per page, so five blocks produced a 4.29 MB response holding 18.9 MB per in-flight
request.

## Sixteenth pass: acting on the risk review

Worked through `TODO.md`. Eight items closed, four deferred with reasons recorded there.

| Item | Outcome |
| --- | --- |
| Export cap per block, not per page | Fixed: one budget per render. The 5-block page that produced 4.29 MB now fails on the second block. |
| Client global collisions | Fixed by compile-time detection rather than the namespace change, which would break every existing page. Residual risk (external scripts) recorded. |
| Setup-scope leak | Warning on top-level `let`/`var` in setup blocks, opt-out available. Heuristic. |
| Literal `<weld>` in a page | No code needed: `&lt;weld&gt;` already passes the scanner. Now tested and documented. |
| Byte offsets in errors | Line and column, plus `.line`/`.column`. |
| `page.parts` shallow freeze | Frozen through. |
| Export limit not configurable | `maxExportBytes` option, validated at compile. |
| Packaging | LICENSE, `.gitattributes`, `types/index.d.ts`, real `package.json` fields. |

The collision fix is worth noting as a judgement call. The TODO proposed emitting into a
namespace, which is the complete fix but breaks the client contract for every page written
so far. Detecting the collision at compile time closes the confirmed failure without a
breaking change, and the namespace option is left recorded for when the syntax is settled.

One mistake mid-pass: a scripted edit to `src/serializer.js` was mangled by shell quoting
around a `'$'` literal, duplicating whole blocks. Caught by `node --check`, restored with
`git checkout`, and redone with the editor rather than a shell script. Tests confirmed the
restore before continuing.

Verified: 71 unit tests, all five sweeps, example server, and 33,215 renders/sec.

## Seventeenth pass: test everything

Ran the whole suite plus a new 13-check sweep aimed at feature *interactions*, which
nothing had covered, and a real slow-client test.

One defect found: **syntax errors never named the file.** A plain page reported
`Missing </weld> (line 3, column 3)` with no filename, and a broken partial reported a line
number belonging to the partial, which matches nothing in the page that included it. With
1,000 routed pages and shared partials this is close to undiagnosable. Errors now carry
`.filename` and name the file in the message.

Interactions confirmed working, none of which had been tested before: a CSP nonce reaches
blocks contributed by a partial; the per-page export budget covers partial blocks; a
`<script>` inside a partial is seen by the collision check; a mutable setup binding inside a
partial warns; the router serves an included page with a nonce and a correct
`Content-Length`; and a routed page that failed to compile recovers once the file is fixed,
without a restart.

Security re-checked: a nonce cannot break out of its attribute (3 payloads refused),
hostile export data still cannot break the script tag, and a traversing include path
resolves relative to the page rather than reading somewhere unexpected.

Backpressure was previously only tested against fake response objects. Verified against a
genuinely slow client: a 1.6 MB page with the client stalled for 400 ms completed correctly,
`Content-Length` matching the body exactly. This had been the most plausible remaining
production bug and it is clean.

Packaging verified: all 14 exported names present, `files`/`types`/`license` correct, the
declaration file names the real exports.

## Eighteenth pass: unused code audit

Audited every declaration and export for actual use. No dead declarations, but four
pieces of API surface with nothing behind them, all removed: `router()`'s options
argument (validated then never read), `middleware.root`, the serializer's `NONCE_PATTERN`
export, and an unused type import. `assertSerializable` and `WeldSyntaxError` were
exported, typed and never exercised by a test; they are real API, so they were tested
rather than removed. Every exported name is now exercised.

The README still described the project as "PHP-like one-file pages", which predated
includes and file-based routing. Updated.

## Nineteenth pass: coverage to 100% lines

Per-file coverage was the useful lens: every gap was an error path, and several were
covered only by throwaway sweeps rather than the suite.

| Measure | Before | After |
| --- | --- | --- |
| Lines | 97.41% | **99.84%** |
| Branches | 91.47% | **99.07%** |
| Files at 100% lines | 1 of 6 | **6 of 6** |
| Tests | 79 | 109 |

Newly covered, all reachable in real use: non-finite numbers, circular structures and
`Date`/`Map`/`Set` returned from a block — the three things a real query most often
produces; nested blocks, unsupported attributes, invalid variable names; includes past
the depth limit; the mutable-setup warning; `watch` without a callback, with a bad
dependency list, with an unwatchable dependency, closed mid-rebuild, and a rebuild that
fails then recovers; router query strings, fragments, dotfiles, missing `next`, missing
`url`, and merging into an existing `request.params`.

Four pieces of code were deleted rather than tested, because nothing could reach them:
the unclosed-attribute-value guard, the empty-segment check in dynamic matching, the
trailing-whitespace break in `parseAttributes`, and the `Array.isArray` fallback for a
page's dependency list. Removing the first required `findTagEnd` to distinguish an
unterminated quote from an unclosed tag, which also fixed a misleading error message.

One sweep assertion was found to be passing vacuously: it expected a syntax error for a
bare trailing `<weld`, did not get one, threw its own `Error('expected a syntax error')`,
and its catch matched the word "expected" in that message. The real behaviour — a trailing
`<weld` with nothing after it is not a tag and passes through — is now pinned by the suite.

Residual: one uncallable expression, `Object.getPrototypeOf(async function () {})`, whose
inner function exists to yield a constructor.

## Twentieth pass: hardening plan (P0–P4)

Objective: work the user's WeldJS Hardening Plan. Two decisions were referred back —
the export-limit definition (user chose **the full `<script>` payload**) and the browser
export namespace (deferred at the time, then chosen — see the twenty-first pass). Everything
else in P0–P4 was carried out.

### P0-1 — watch() dependency tracking

`watch()` read `page.dependencies` synchronously and fixed the watched set at call time.
Two consequences: the documented `load()` + `watch()` sequence watched only the page,
because dependencies are empty until the first compile finishes; and a `<weld src>` added
or removed later was never reflected.

Now: the page file is watched immediately, the set is reconciled once against whatever the
page already knows, again when `page.ready` settles, and again after every successful
rebuild. Handles are kept in a `path -> FSWatcher` map, so reconciliation reuses what it
holds rather than reopening. `close()` sets a flag that stops a late reconcile from
reopening anything. `watcher.files` became a live getter.

`options.dependencies` now *pins* the set (reconciliation skipped) rather than seeding it.
This is the one deliberate behaviour change: previously it also fixed the set, but only
because nothing ever updated it, so no caller can depend on the difference.

Directory-level watching was reconsidered per the plan and not chosen — see `TODO.md`.

### P0-2 — exact export size

The budget was spent during the walk against pre-escape JavaScript string length. Two
undercounts: `<`, `>`, `&` become six-byte escapes, and non-ASCII costs 2–4 UTF-8 bytes
per code unit. Probe: a block returning 200,000 `<` passed a 1 MiB budget and emitted
1.2 MB.

The budget now carries two counters. `floor` is spent during the walk and every charge is
a **strict lower bound** on the bytes that member can contribute, so tripping it proves
the output would trip too. `bytes` is the authoritative count, taken with
`Buffer.byteLength(..., 'utf8')` on the serialized string plus the `<script>` wrapper.

Retuning the floor charges downward was necessary, not cosmetic: the old ones could
*over*count (24 bytes per number, 5 per boolean), which under an exact-limit contract
would reject payloads that actually fit.

Verified the walk-time guard still fires first where it should: the existing
40,000-row and huge-sparse-array tests still fail on the floor, not on the exact count.

### P1-3 / P3-7 / P3-8 — semantics and documentation

The API reference was audited line by line against the implementation. Six documented
behaviours were wrong; all are listed in `CHANGELOG.md`. The most consequential was the
claim that each `var` block gets its own 1 MB budget — the opposite of what shipped in
the eighth pass, and the sort of error that leads someone to size a page wrongly.

While verifying the README's minimal server, `http.createServer(page.handler)` was found
to terminate the process on the first failing block: without a `next`, `handler` returns
the promise, and nothing was attached to it. Reproduced (process died, subsequent requests
refused), then replaced with the `.catch` form and re-verified (500, server alive). The
plan did not list this; shipping a quick start with that in it would have been worse than
the doc bugs being fixed.

### P2-5 / P2-6 — CI and packaging

`.github/workflows/ci.yml`: `npm test` on Node 20/22/24 (Linux) plus Node 20 on Windows
and macOS — the watcher depends on `fs.watch`, whose event behaviour is platform-specific,
so the minimum version is exercised on all three. A packaging job runs `npm pack
--dry-run`, then installs the tarball into a clean project and requires it.

**Not verified:** the workflow has not been executed. It is syntactically valid YAML and
the commands were run locally, but nothing confirms it passes on GitHub's runners until
it is pushed. The macOS and Windows watcher timings are the most likely place to need
adjustment.

### P4-9 — regression tests

109 → 125 tests. Each new test was confirmed to **fail against the previous
implementation**: reverting `src/serializer.js` to `HEAD` fails 8, reverting
`src/compiler.js` fails 3.

### Files changed in this pass

- `src/serializer.js` — two-counter budget; floor charges made strict lower bounds; exact
  UTF-8 measurement in `serialize()` and `clientScript()`.
- `src/compiler.js` — `watch()` rewritten around a reconciled watched set; setup-scope
  warning reworded as a heuristic.
- `test/weld.test.js` — 16 tests added.
- `types/index.d.ts` — `LoadedPage.parts` widened, `WatchOptions.dependencies` and
  `Watcher.files` documented accurately, `Budget` counters updated.
- `docs/index.html` — request isolation, export-size definition, and API reference.
- `README.md` — rewritten opening.
- `package.json` — `repository`, `bugs`, `homepage`.
- `.github/workflows/ci.yml` — new.
- `CHANGELOG.md`, `TODO.md`, `TASK_PROGRESS.md`.

### Tests run

- `npm test` — **125 pass, 0 fail**.
- `node --test --experimental-test-coverage` — 99.80% lines, 99.11% branches, 97.65%
  functions. `compiler.js` 99.57 / 97.95 / 96.30; the other five files at 100%.
- `npm pack --dry-run` — 11 files, 25.4 kB, exactly the intended set.
- `tsc --strict` against representative usage of the declarations — clean.
- README quick start copied verbatim into an empty directory and run — serves the
  documented HTML; returns 500 and stays alive when a block throws.

## Twenty-first pass: the browser export namespace

The one item deferred from the hardening plan. User chose `window.weld`.

`<weld var="users">` emitted `<script>const users=[…];</script>`, taking `users` as a
page-wide global. It now emits `(window.weld=window.weld||{}).users=[…];` and the
browser reads `weld.users`.

Written as one idempotent assignment expression rather than a guard statement followed
by an assignment, because blocks are emitted independently and any of them may run
first. Every block therefore creates the namespace if missing and reuses it otherwise.

### What this changed beyond the emission

The compile-time collision check had to be **retargeted, not kept**. It rejected a var
name that a page `<script>` also declared at top level — a real `SyntaxError` under bare
globals, and a false rejection under a namespace, since `weld.users` and `const users`
are unrelated. Leaving it would have rejected pages that are now correct.

What replaced it is a genuine hazard: a page declaring `weld` itself. `var weld` and
`function weld` at the top level of a classic script write to `window.weld` and destroy
the exports; `const weld` shadows them for the rest of that script. All three are silent
server-side. Rejected only on pages that actually export something.

Reserved words remain rejected as export names even though `weld.class` is legal as a
property. Relaxing it widens what pages may declare and narrowing it back would be
breaking, so it stays — recorded rather than silently changed.

### Verification

Beyond the suite, the emitted scripts were executed rather than only pattern-matched:

- Four tests run the emitted `<script>` bodies in a `vm` context against a fake `window`
  and assert on the resulting namespace — including all three orderings of a
  three-block page, overwrite semantics against a pre-existing `window.weld`, and the
  absence of any bare global.
- `deepStrictEqual` initially failed on realm mismatch: a `vm` context is its own realm,
  so objects built inside it have a different `Object.prototype`. The helper reads the
  namespace back out through `JSON.stringify` inside the context, which sidesteps that
  and also proves the result is plain data.
- The README quick start was **extracted programmatically from the README** and run, so
  the documented code is the code that was tested rather than a copy that can drift.
- Loaded in a real browser: `window.weld.users` populated, `hasOwnProperty(window,
  'users')` false, the page's own script rendered `<li>Ada</li><li>Grace</li>`, no
  console errors.

### Files changed in this pass

- `src/serializer.js` — `NAMESPACE` and the assignment form.
- `src/scanner.js` — `declaredInPageScripts` replaced by `declaresNamespace`; the
  reserved-word rationale corrected.
- `src/index.js`, `types/index.d.ts` — `NAMESPACE` exported.
- `test/weld.test.js` — 33 assertions retargeted, the two collision tests rewritten
  around the new contract, 4 namespace-execution tests added. 126 -> 130.
- `example/page.html`, `README.md`, `docs/index.html`, `CHANGELOG.md`, `TODO.md`.

### Note on the test transform

The bulk retarget of assertions was done by script and got it wrong twice before it was
right: the first attempt emitted unescaped `)` into regex literals (syntax error), and
both early attempts rewrote two *fixtures* — page-authored `<script>const users = …`
strings that represent a page's own code, not WeldJS output. Reverted and redone with
those fixtures protected. Worth recording because a bulk edit over a test file can turn
assertions green by corrupting what they assert against.

## Twenty-second pass: the first CI run

Pushed; CI ran and **failed**, which is the first thing it has ever told us.

| Job | Result |
| --- | --- |
| node 22, 24 (ubuntu) | pass |
| node 20 (ubuntu, windows, macos) | **fail** |
| package | pass |

Failing on every platform at one version and no platform at the others ruled out
the watcher timing this matrix was built to catch, and pointed at an API
difference instead.

Job logs need auth, so it was reproduced locally: downloaded Node 20.18.1 and ran
the suite. Three failures, all `ERR_UNKNOWN_BUILTIN_MODULE: node:sqlite` — added
in Node 22.5, absent in Node 20. Three `load()` tests used `example/page.html`
as a convenient real page on disk, and that page's setup block requires it.

None of those tests is about SQLite; the dependency was incidental. They now use
a fixture written to a temp file. A separate test compiles the shipped example
and is skipped, with a stated reason, when `node:sqlite` is unavailable, so the
example stays covered where it can run.

`engines` was left at `>=20`, because that is accurate: src/ uses nothing newer,
and 130 of 131 tests pass there. Only the example needs 22.5, now documented in
the README.

Verified on both: Node 20.18.1 — 130 pass, 1 skipped, 0 fail. Node 25.6.1 —
131 pass, 0 skipped, 0 fail.

This is exactly the class of bug CI exists to find. Every check before it ran on
one Node version on one platform.

### Second CI run: macOS only

Fixing that left macOS/Node 20 failing alone — the watcher timing the matrix was
built to catch.

Diagnosis needed the log, which requires a token. The job summary turned out not
to be exposed by the Checks API either; **annotations are**, so the workflow now
emits the failing assertions as one. Two throwaway CI cycles to buy a readable
failure, which beat guessing at a platform not available locally.

What it showed: five watcher tests failing with the page still at its pre-edit
content, and `a client that disconnects mid-write` reporting `started` as 1 of
10. Both are fixed-timeout races, not product bugs.

- The watcher tests slept 300 ms for a filesystem event. Enough on Linux and
  Windows, not on macOS. They now poll for the condition.
- The disconnect test destroyed each socket 10 ms after connecting. On a slow
  runner that raced the server and the request was never parsed, so the test
  passed through without exercising the disconnect. It now waits for the first
  response byte — proof the server is mid-write — before killing the socket.

Polling is stronger than sleeping here, not weaker: the assertions are unchanged
and the timeout only applies when the condition never holds. Confirmed not
vacuous by running against the pre-fix `compiler.js` — the three watcher
regression tests still fail, at the timeout. The suite also got faster, 7.5 s to
4.8 s, since a passing poll returns as soon as the event lands.

One weakness noticed and left: the tests that assert a rebuild did *not* happen
still use a fixed wait, so they would pass even if watching were entirely
broken. `close stops rebuilds for includes as well as the page` now proves the
include is watched before closing, which removes that risk for the one case
where it was cheap to remove.

## Assumptions, limitations, remaining risks

- **Serialization is ~35% slower** on large payloads (1.94 ms → 2.61 ms for a 224 KB
  output). This is the deliberate cost of reading each property exactly once. An
  earlier hand-rolled emitter avoided the copy but was 3.6x slower than the original;
  the shipped approach reuses native `JSON.stringify` and was chosen after measuring
  both. Serialization cost scales with exported payload size, not page size.
- **Peak memory during export rises by roughly the size of the exported data**, since
  the snapshot copy is live while `JSON.stringify` runs. The copy is transient. This
  was judged an acceptable trade for making validation binding; it is the one place
  the change costs memory rather than saving it.
- Merging static runs copies those bytes once at compile time, in addition to the
  retained source buffer. Runs of a single slice stay zero-copy, so the extra memory
  only materialises where merging actually reduces writes.
- `MAX_DEPTH = 64` is a chosen value, not a measured limit. Legitimate data nested
  deeper than 64 levels will now be rejected.
- `MAX_DEPTH` (64) and `MAX_EXPORT_BYTES` (1 MiB) are chosen values, not measured limits.
  `MAX_EXPORT_BYTES` is configurable per page via `maxExportBytes`; `MAX_DEPTH` is still a
  constant and can only be changed by editing the source.
- Two-phase render holds every block's value in memory until the response is emitted. One
  budget now covers the whole page, so a request is bounded by the limit rather than by
  block count times the limit.
- *(Superseded in the twentieth pass.)* The size budget previously approximated serialized
  size rather than computing it. It is now measured exactly with `Buffer.byteLength` against
  the emitted `<script>` payload; the walk-time estimate survives only as a strict lower
  bound used to fail early, and can no longer reject a payload that fits.
- The peak memory a render can hold is still somewhat above the configured limit: the
  snapshot copy, the serialized string and the response buffer coexist, and the exact check
  necessarily happens after the string exists. The floor bounds how far past the limit that
  can go, but does not make it exact.
- Time to first byte is now later by however long the slowest block takes, in exchange for
  the response completing sooner. This was the user's explicit preference.
- `parseAttributes` loops in the scanner are bounded by the attribute text length and
  always advance or throw; they were left unchanged.
- Tests exercise the streaming path with a fake response object rather than a real
  socket, so backpressure handling (`await once(response, 'drain')`) is not covered.
