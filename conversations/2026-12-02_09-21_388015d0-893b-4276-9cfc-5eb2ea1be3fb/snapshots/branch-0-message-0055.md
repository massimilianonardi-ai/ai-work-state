# Resume context — physical bootstrap to stream injection
Source chat 2026-12-02_09-21_388015d0-893b-4276-9cfc-5eb2ea1be3fb, branch 0, prior checkpoint 54, saved checkpoint 55. History summary, not verbatim transcript. [Task handoff](../../../tasks/m-os-bootstrap/handoff.md).

## Current product and evidence
Remote m-os/main read at save: ae563fa8f5c283b2852832ffb94d8ef1a0d3e98e. Previous exact observed ae563fa8f5c283b2852832ffb94d8ef1a0d3e98e. Local user corrected language paths and inherited core marker; final local working tree revision unknown. Confirm git status/revision and remote changes; never overwrite user edits. Known architecture: m resolves realpath (sentinel preserves trailing newline), prevents unintended sourcing, exports readonly m_BOOTSTRAP_BIN/m_ROOT, dots runtime then environment, exec args or shell. runtime-loader uses chained dot loads. Environment starts with `if exist_function m_runtime_ready && m_runtime_ready "$m_BOOTSTRAP_BIN"; then return 0; fi`; readiness function defined at end. Shell startup via --rcfile for Bash and ENV for sh/dash/ash, restores original ENV and removes marker. zsh-specific code disabled; fallback native shell without m functions. Bash preserves aliases after temporary disable, sh unaliases. Noninteractive shell startup does not automatically load functions. 
User reported all physical smoke tests passing on Linux Bash/sh/dash, including local core correction and explicit interactive context test. Full regression and other platforms pending.

## Reference implementation / provenance
- m-core: https://github.com/massimilianonardi-ai/m-core/blob/9c8e36e45e3b405f763c770c7b6d4cfeac93dab1/lib/sys/sh/loadlib-inject-stream.lib.sh (blob 9977e8dd370c9b4f00b9f31469eca8b6001680d0). Manual at res/sys/manual/loadlib-inject-stream.lib.sh. m-core main previously fb28e38fb478d0de01f379f6b4b5596c65921b2a; same generator in v0.1.1 at 5ef5172b5a9eff824f35166e5e07e6a2d9fadd24.
- rumiai-os e31d930534e6536c62d7953fca9398f9006eee28 historical validated generator; older lacks explicit external library flag. rumiai-tests runs 36548443993 and 36584756699; m-rsudo run 45345099993 (historical real-source composition, not SSH/sudo). m-rsudo script .github/scripts/r1-source-injection-test.sh at 2adc16f1d1313fe895340cd0fbad72337ffdd478. 
- Generator old API: `loadlib_inject_stream [LIBRARY_REFERENCE | --library REF LOCAL_SOURCE | --command NAME LOCAL_SOURCE]... [-- COMMAND_SOURCE ARGS...]`; explicit source file readable checks; library wrappers as functions, old loadlib case maps sys/sh/ref and auto-loads in order; named/one-shot commands execute in subshell function wrappers, quote argv, append non-TTY stdin as code. No auto dependency discovery, no runtime stdin preservation. Old bare ref path m_LIB_DIR/sys/sh/ref.lib.sh; new physical loadsyslib uses m_SYS_LIB_DIR/ref.lib.sh. Verify call sites before choosing memory namespace. Keep native exec. Old generator requires quote and filesystem environment on sender, base loaded in receiver. 
- Proposed new path sys/lib/loadlib-inject-stream.lib.sh, manual sys/manual/loadlib-inject-stream.lib.sh, lazy loadsyslib "loadlib-inject-stream". Runtime source embedded; minimal stream-specific environment; memory loaders; no filesystem-backed core/context automatically. m_RUNTIME_LIB=/dev/null readonly, NOT exported, only in receiving interpreter; no-op standard command prologue. Verify actual usage. Historical fragment test is not end-to-end validation. 
- Audit runtime top-level m_LOG_LEVEL export and duplicated log definitions; lang references m_LANG_CURRENT_DIR/m_LANG_FALLBACK_DIR/m_LANG_DIR (avoid unset/root accidental paths in stream); readpathce sentinel status; loadlib namespace, duplicates, empty bodies, dependencies, reserved names, exit status and quoting. Avoid unnecessary changes to validated physical bootstrap. 
- Physical remaining legacy-path audit not complete: pkg-catalog/install/launch, tls-ca, context-run, old lang/manual paths, cache and packaging CI. No blanket fix in stream milestone. JS and rsudo tasks must not be changed without approval.

## Proposed local vertical-slice test (NOT RUN)
From interactive m shell on sender:
```sh
loadsyslib loadlib-inject-stream || exit 1
d=$(mktemp -d)
cat > "$d/demo.lib.sh" <<'EOF'
demo() { printf 'DEMO: %s\n' "$1"; }
EOF
cat > "$d/demo" <<'EOF'
#!/bin/sh
. "${m_RUNTIME_LIB:?m: environment not initialized}" || exit 2
m_runtime_ready || exit 3
loadsyslib demo || exit 4
demo "$1"
quote "$@"
printf '\n'
EOF
loadlib_inject_stream --library demo "$d/demo.lib.sh" -- "$d/demo" "hello world" "" < /dev/null > "$d/stream.sh" || exit 1
rm "$d/demo.lib.sh" "$d/demo"
env -i PATH=/usr/bin:/bin sh < "$d/stream.sh"
```
Expected DEMO: hello world and 'hello world' ''. Adapt only after actual interface design; remove temp directory after test. Extend to repeat named commands, dependencies, status7, invalid input, stdin continuation, symlink/clean env regression. User wants simple manual smoke tests plus automated coverage. Never claim these tests ran until actually observed.

## Restart
Read task handoff first, verify current m-os main and actual m-core source, reconcile local fix publication, present compact consequential architecture synthesis before dependent code; continue in architecture then implementation only when authorized. Preserve documented decisions, do not restart already passed physical tests except relevant regressions. 
