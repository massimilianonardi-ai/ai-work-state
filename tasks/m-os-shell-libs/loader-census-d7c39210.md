# Shell library loading census — m-os/main

Revision: d7c392109467921a7153ddfedfada4094f541255. Static inventory, 2026-12-03, conversation checkpoint 13. [Source](https://github.com/massimilianonardi-ai/m-os/tree/d7c392109467921a7153ddfedfada4094f541255).

## Method and coverage
Recursive Git tree not truncated (363 entries). Retrieved all 70 production shell candidate files (m, m (Copia), sys/bin, sys/lib, sys/shell, tools), 32 CI scripts, 28 CI workflow YAML files and native supervisor C. Symlinks not counted twice. Nine relevant manuals/documents reviewed separately. Line-oriented lexical search for dot, source, loadlib, loadsyslib and loadlib_inject_stream followed by classification of returned candidates. Not a complete shell AST or runtime trace: cannot guarantee eval-generated, expanded command names, downloaded scripts, external packages or configuration contents; no code execution or migration. One initial oversized read exceeded tool-call limit, successfully retried in smaller batches. No external package repositories inspected.

## Production call counts
72 ordinary loadsyslib call sites in 31 files. 47 native dot call sites (including two loader internals, 17 command prologues and inactive zsh hooks). No ordinary loadlib call in active production source. Exclude commented code, test code, m (Copia), generated shell calls (listed separately). Counts are static sites, not executed invocations.

| Area | Files | loadsyslib |
|---|---:|---:|
| sys/bin/ | 5 | 8 |
| sys/lib/ | 3 | 7 |
| sys/lib/pkg/facility/ | 3 | 10 |
| sys/lib/pkg/ | 11 | 35 |
| sys/lib/pkg/repository/ | 9 | 12 |

### All ordinary loadsyslib calls, file and line
| File | Lines | Count |
|---|---|---:|
| sys/bin/context-run | 10 | 1 |
| sys/bin/osarch | 292 | 1 |
| sys/bin/pkg | 5,17 | 2 |
| sys/bin/srv | 5,6,7 | 3 |
| sys/bin/tls-nss-sync | 13 | 1 |
| sys/lib/context-store.lib.sh | 2 | 1 |
| sys/lib/context.lib.sh | 1,2,3,4,17 | 5 |
| sys/lib/core.lib.sh | 2 | 1 |
| sys/lib/pkg/facility/pkg-dependency.lib.sh | 1,313 | 2 |
| sys/lib/pkg/facility/pkg-facility-map.lib.sh | 1,2,5,7 | 4 |
| sys/lib/pkg/facility/pkg-facility.lib.sh | 1,2,3,4 | 4 |
| sys/lib/pkg/pkg-catalog.lib.sh | 1 | 1 |
| sys/lib/pkg/pkg-default.lib.sh | 1,2 | 2 |
| sys/lib/pkg/pkg-depend.lib.sh | 1,2,3,4,5,6 | 6 |
| sys/lib/pkg/pkg-install.lib.sh | 1,2,3,4,5,6 | 6 |
| sys/lib/pkg/pkg-integration.lib.sh | 1,2,3,4,5,6,7 | 7 |
| sys/lib/pkg/pkg-launch.lib.sh | 1,2,3,71 | 4 |
| sys/lib/pkg/pkg-local.lib.sh | 1 | 1 |
| sys/lib/pkg/pkg-provider.lib.sh | 1,93 | 2 |
| sys/lib/pkg/pkg-requirement.lib.sh | 1,2,3 | 3 |
| sys/lib/pkg/pkg-uninstall.lib.sh | 1,2 | 2 |
| sys/lib/pkg/pkg-versions.lib.sh | 1 | 1 |
| sys/lib/pkg/repository/pkg-repository-apache-maven.lib.sh | 1 | 1 |
| sys/lib/pkg/repository/pkg-repository-chrome-for-testing.lib.sh | 1 | 1 |
| sys/lib/pkg/repository/pkg-repository-chromium.lib.sh | 1 | 1 |
| sys/lib/pkg/repository/pkg-repository-geoserver.lib.sh | 1,2 | 2 |
| sys/lib/pkg/repository/pkg-repository-github.lib.sh | 1,2 | 2 |
| sys/lib/pkg/repository/pkg-repository-graalvm.lib.sh | 1 | 1 |
| sys/lib/pkg/repository/pkg-repository-nodejs.lib.sh | 1,2 | 2 |
| sys/lib/pkg/repository/pkg-repository-podman.lib.sh | 1 | 1 |
| sys/lib/pkg/repository/pkg-repository-temurin.lib.sh | 1 | 1 |

### All native dot calls, file and line
| File | Lines | Count | Classification |
|---|---|---:|---|
| m | 42,43 | 2 | bootstrap: retain |
| sys/lib/runtime-loader.lib.sh | 2 (two) | 2 | bootstrap: retain |
| sys/bin/context-run | 3 | 1 | runtime prologue: retain; /dev/null in stream |
| sys/bin/digest | 3 | 1 | runtime prologue: retain; /dev/null in stream |
| sys/bin/extract | 3 | 1 | runtime prologue: retain; /dev/null in stream |
| sys/bin/http-fetch | 3 | 1 | runtime prologue: retain; /dev/null in stream |
| sys/bin/json | 3 | 1 | runtime prologue: retain; /dev/null in stream |
| sys/bin/lang | 3 | 1 | runtime prologue: retain; /dev/null in stream |
| sys/bin/lang-set | 3 | 1 | runtime prologue: retain; /dev/null in stream |
| sys/bin/log | 3 | 1 | runtime prologue: retain; /dev/null in stream |
| sys/bin/manual | 3 | 1 | runtime prologue: retain; /dev/null in stream |
| sys/bin/osarch | 3 | 1 | runtime prologue: retain; /dev/null in stream |
| sys/bin/pager | 3 | 1 | runtime prologue: retain; /dev/null in stream |
| sys/bin/pkg | 3 | 1 | runtime prologue: retain; /dev/null in stream |
| sys/bin/shell | 3 | 1 | runtime prologue: retain; /dev/null in stream |
| sys/bin/srv | 3 | 1 | runtime prologue: retain; /dev/null in stream |
| sys/bin/state-path | 3 | 1 | runtime prologue: retain; /dev/null in stream |
| sys/bin/tls-ca | 3 | 1 | runtime prologue: retain; /dev/null in stream |
| sys/bin/tls-nss-sync | 3 | 1 | runtime prologue: retain; /dev/null in stream |
| sys/shell/bash/bashrc | 3,9,12,19 | 4 | physical shell hooks |
| sys/shell/sh/env | 7,12,18 | 3 | physical shell hooks |
| sys/shell/zsh/.zprofile | 8,15 | 2 | inactive zsh hook |
| sys/shell/zsh/.zshenv | 8,15 | 2 | inactive zsh hook |
| sys/shell/zsh/.zshrc | 8,15,25,28,37 | 5 | inactive zsh hook; legacy core path |
| sys/lib/m.environment.lib.sh | 18,35 | 2 | replace loader definitions with one |
| sys/lib/m.environment.lib.sh | 143 | 1 | physical core initialization: retain |
| sys/lib/core.lib.sh | 91,96 | 2 | state env caches: retain |
| sys/lib/pkg/pkg-launch.lib.sh | 87 | 1 | package env source: retain |
| sys/lib/pkg/pkg-catalog.lib.sh | 61,331,337 | 3 | dynamic adapter: migrate, preserve subshell |
| sys/lib/pkg/pkg-install.lib.sh | 45 | 1 | dynamic adapter: migrate, preserve subshell |

m (Copia), tracked old alternate bootstrap, excluded from active tally: dot at 128,145 (loader implementation),594 (core),646,660,671 (hooks); functions defined 121/138; no ordinary active loadlib/loadsyslib calls. Not established as externally unused; don't delete or migrate without deciding its fate.
Generated receiver in sys/lib/loadlib-inject-stream.lib.sh: loadsyslib definition emitted at 175 onward; loadlib definition 193, alias dispatch 196; eager loadsyslib emission 206. These are generator templates, not ordinary sender calls.
Native supervisor C: no matching shell loads. Tools/build-srv-supervisor.sh and tools/package-m-distribution.sh: none. No ordinary source builtin calls found. False positives excluded e.g. dscl . -read, case patterns and jar -C ... .

## CI inventory
62 dot, 37 loadsyslib, 2 loadlib textual call sites in 32 scripts and 28 workflow files. Includes fixture heredocs and sh -c bodies. Excludes loadlib_inject_stream invocations and command -v checks (m-shell-resources-public.yml:69–70).
| File | Dot lines | loadsyslib lines | loadlib lines |
|---|---|---|---|
| .github/scripts/context-libraries-test.sh | 5,71,77 | 6 | — |
| .github/scripts/context-profile-launch-state-test.sh | 5,65 | 6,66 | — |
| .github/scripts/context-profile-registry-test.sh | 5 | 6,7,8 | — |
| .github/scripts/context-store-test.sh | 5 | 6 | — |
| .github/scripts/m-cft-adapter-fixture.sh | 45 | 46 | — |
| .github/scripts/m-context-shell-public.sh | 5,159 | 95 | — |
| .github/scripts/m-geoserver-request-diagnostics-fixture.sh | 24,58 | — | — |
| .github/scripts/m-graalvm-diagnostics-test.sh | 21,22 | — | — |
| .github/scripts/m-pkg-p2-corrupt-download.sh | 73 | 74 | — |
| .github/scripts/m-pkg-p3-pinned-selector.sh | 22,60,72 | 23,61,73 | — |
| .github/scripts/m-pkg-p3-provider-versions.sh | 160 | 160 | — |
| .github/scripts/m-pkg-p4-facility-map-unit.sh | 96 | 97 | — |
| .github/scripts/m-podman-adapter-fixture.sh | 5,6 | — | — |
| .github/scripts/m-srv-host-user-profile-public.sh | 90,108,131,143 | 91,109 | — |
| .github/scripts/pkg-v2-coexistence-test.sh | 6,29 | 7,30 | — |
| .github/scripts/pkg-v2-facility-command-test.sh | 5,144,188 | 6,189 | — |
| .github/scripts/pkg-v2-global-environment-test.sh | 5,109,110,174,175,213,214,244,245 | 6,7 | — |
| .github/scripts/pkg-v2-libraries-test.sh | 5,67 | 6 | — |
| .github/scripts/pkg-v2-service-entry-test.sh | 5,27 | 6,28 | — |
| .github/scripts/runtime-physical-test.sh | 23,24,35,44 | 27,36 | — |
| .github/scripts/runtime-stream-test.sh | 12,13,24 | 18,72 | 26,75 |
| .github/scripts/state-selector-security-test.sh | 5 | 6 | — |
| .github/workflows/m-core-checkout.yml | 104,122 | 105,123 | — |
| .github/workflows/m-gpgtools-repository.yml | 49 | — | — |
| .github/workflows/m-graalvm-repository.yml | 49 | — | — |
| .github/workflows/m-pkg-p2-public.yml | 74 | 75,76 | — |
| .github/workflows/m-pkg-provider-lifecycle.yml | 40 | 41 | — |
| .github/workflows/m-pkg-v1-catalog.yml | 38,47 | 48 | — |
| .github/workflows/m-podman-repository.yml | 51 | — | — |
| .github/workflows/m-shell-resources-public.yml | 68 | — | — |

Old core source path m_LIB_DIR/sys/sh/core.lib.sh common in CI; migrate bootstrap test setup to standard runtime prologue. Old base load in context-profile-registry-test.sh and context-store-test.sh must be checked against current runtime split (no base.lib.sh source in tree). Direct native dot lookup tests shared.lib.sh/sample.lib.sh should remain and acquire companion loadlib tests. Retain env/cache sourcing and tests specifically for native dot. Runtime tests update generated references, negative codes and compatibility expectations; preserve before-EOF handshake. Old gpgtools workflow points at ./tests/pkg-repository-gpgtools-fixture.sh not present in tree. Tests not executed here, existing failures not asserted.

## Migration analysis (proposal)
- Preserve m and runtime-loader bootstrapping (loadlib not available yet), standard command prologue (. m_RUNTIME_LIB, already /dev/null in stream), startup hooks, physical core initialization and env/config sourcing. Physical wrapper uses dot internally. No global textual replacement.
- 72 ordinary calls and 4 dynamic adapter dot sites to common loadlib; generator receiver exposes one loadlib and uses it for eager load if retained. Generator selectors must use the same logical names and sender resolution. Distinguish dynamic selection from stream eligibility. Package repository adapters share function names, are loaded in isolated subshells; keep that behavior. If multiple adapters embedded, unconditional eager evaluation can override definitions; explicit registration versus load-on-demand requires review.
- Naming/lookup blocker: current loadsyslib accepts nested refs e.g. pkg/pkg-common and suffix implicit; dot searches PATH only for name without slash, not subpath. Cannot mechanically replace with loadlib pkg/pkg-common.lib.sh. Candidate exact basename+extension (all current sys/lib source basenames distinct), with system directories sys/lib, sys/lib/pkg, sys/lib/pkg/facility, sys/lib/pkg/repository in PATH, or a flattened stable projection. Alternative logical ref resolver with custom behavior costs complexity. Context selection, order, duplicate detection incl system libraries, external PATH shadowing, and path immutability need decision. Explicit dot path semantics remain separate from logical manifest.
- Bootstrap ordering blocker: m.environment.lib.sh:143 loads core, core:2 loads context, context imports dependencies; system PATH insertion currently m.environment:149–153 AFTER core/context. Need system library availability BEFORE core; context rewrites selected package PATH prefix (context:1475–1500,1568–1572). Avoid new bootstrap/context dependency cycle, preserve native exec/lib/shell/stream and clean env.
- Stale adapter paths: pkg-catalog:52 and pkg-install:36 construct m_LIB_DIR/sys/sh/pkg/repository path; actual source sys/lib/pkg/repository. Current tree lacks lib directory, deployed compatibility links unknown. Preserve catalog validation (regular readable non-symlink non-executable), adapter type validation and subshell/status semantics; do not reduce to blind substitution.
- Dot wrapper function not exact special builtin equivalent; positional params, return and missing library behavior differ. Decide one-argument contract, readable source validation vs native fatal behavior, error status, repeated loads; test against sh/dash/bash/ash. Stream no native file fallback for managed refs; dependencies explicit, no parser, no staging, real progressive output.
- Review manuals sys/manual/m:76–100, core.lib.sh, base.lib.sh, context.lib.sh, loadlib-inject-stream.lib.sh and doc/runtime-stream-injection.md. Coordinate context JS direction without silently altering its approved decisions. Package repos not inventoried; later consumer migration explicit.
- Source code not changed. No complete implementation design approved. Next step broader context review, choose naming/path/precedence and loadlib contract, then coherent migration synthesis and tests for approval.
