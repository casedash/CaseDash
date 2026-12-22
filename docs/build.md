# Build And Development

This document owns build prerequisites, developer setup, build and test commands, install flow, and developer entrypoint scripts.
See also: [docs/project.md](project.md) for repository policy, [docs/hardware.md](hardware.md) for supported hardware-provider requirements, [docs/diagnostics.md](diagnostics.md) for diagnostics validation commands, [docs/release.md](release.md) for release publication, [docs/optimize_size.md](optimize_size.md) for executable-size research, and [docs/architecture.md](architecture.md) for subsystem and build-graph structure.

## Requirements

- Windows 11
- Visual Studio 2026 Insiders (`18`) Build Tools with CMake support
- Visual Studio 2026 Insiders (`18`) C++/CLI support
- .NET Framework 4.8 SDK
- Python 3 available on `PATH` or discoverable by CMake for generated build resources and repository tooling
- vcpkg available either through the active Visual Studio developer environment or through `VCPKG_ROOT`
- NuGet package restore access for the WiX Toolset SDK when building the MSI package; the installer project accepts the WiX 7 OSMF EULA for non-interactive local and CI builds.
- Provider software or drivers for optional hardware-provider telemetry as described in [docs/hardware.md](hardware.md)
- GitHub Actions uses the `windows-2025-vs2026` runner for pull request, main-branch push, and manual build, test, format, lint, and unused-include validation.

## Current Toolchain

- `devenv.cmd` activates the Visual Studio 2026 Insiders (`18`) x64 developer environment.
- The active native compiler is MSVC `19.51.36231` for `x64`.
- The active LLVM source-analysis tool is `clangd` `20.1.8`.
- The active CMake executable in that environment is `4.2.3-msvc3`.

## Build

Always build through the repository entrypoint:

```bat
build.cmd
```

`build.cmd` configures the maintained CMake tree under `build\cmake\` when the cache is missing, the generator changes, `CASEDASH_LINK_MAPS` changes, or `CASEDASH_FORCE_CONFIGURE` is set. Normal repeated builds reuse the existing cache and go straight to `cmake --build`.

### Build Outputs

- Final executables are written under `build\`.
- `build\cmake\compile_commands.json` is restored for `clangd`-based editors.
- The repo-root `vcpkg\` manifest install tree is preserved across clean builds.
- The vcpkg manifest installs the GTest test dependency.
- vcpkg download and registry caches live in the shared cache root so fresh worktrees reuse bootstrap downloads.

### Build Targets

- The default build targets are `CaseDash`, `CaseDashHeadless`, `CaseDashTests`, and `CaseDashTools`.
- `build.cmd /tools` builds only `CaseDashTools` for tooling refreshes.
- `build.cmd /benchmarks` and `build.cmd Release /benchmarks` also build `CaseDashBenchmarks`.
- `CaseDashHeadless.exe` is a build, CI, and website asset tool. It is not installed or published as a release payload, and it is linked as an explicit console-subsystem executable with headless-specific manifest identity.

### Generated Build Inputs

- CMake embeds the manifest that declares UTF-8 as the process active code page. Maintained native targets use explicit Win32 A API text boundaries rather than `UNICODE` macro dispatch.
- Config runtime metadata and the config review manifest are generated under `build\cmake\generated\config\` from `src\config\config.h` and `src\config\config_primitives.h`.
- Layout-edit field metadata is generated under `build\cmake\generated\layout_model\`.
- The config generator validates generated section and key spellings against `resources\config.ini`.
- The headless, tests, and tools atlas is generated under `build\cmake\generated\compressed_resources\`.
- The production atlas is generated under `build\cmake\generated\compressed_resources_app\` and excludes headless-only source strings.
- Both atlases exclude the headless-only `[layout_guide_sheet]` config section and include maintained config, localization, and deduplicated first source-use `RES_STR("...")` trace strings.
- `CaseDashHeadless.exe` alone links a generated `RCDATA` resource containing `[layout_guide_sheet]` and loads it as a diagnostics config extension before layout guide sheet export.
- The resource generator validates embedded source text as BOM-free UTF-8, writes `build\cmake\generated\resource_strings.generated.h` with the collision-checked hash seed for compile-time `RES_STR` literals, and rewrites generated outputs only when contents change.

### strictfmt Integration

- CaseDash records strictfmt as the `external\strictfmt` submodule. After cloning, run `git submodule update --init external/strictfmt` before building. Do not initialize its nested external test projects: strictfmt also uses CaseDash as a golden fixture.
- Local rapid-iteration checkouts can point CMake at a sibling strictfmt worktree with `-DCASEDASH_STRICTFMT_SOURCE_DIR=<path>` and then force configure before the next build.
- strictfmt owns the vendored tree-sitter runtime and C++ grammar under `external\strictfmt\vendor\tree-sitter\`.
- CaseDash compiles those sources into the embedded `CaseDashTools` format subcommand and formatter benchmarks.
- Grammar outputs are regenerated through `external\strictfmt\tools\regenerate_tree_sitter_grammar.py`.
- CaseDash imports strictfmt with the standalone executable target disabled. `build.cmd`, `build.cmd /tools`, and the CaseDash CMake all target do not build `build\strictfmt.exe`; standalone formatter binaries are built through strictfmt's own build scripts.
- The benchmark target keeps CaseDash include directories ahead of strictfmt include directories because both trees expose un-namespaced `util\` headers. It links CaseDash path and text-encoding utility implementations explicitly, then links strictfmt formatter libraries for formatter benchmark internals.

### Build Cache

- By default the shared cache root is `%LOCALAPPDATA%\CaseDash\cache`.
- When `LOCALAPPDATA` is unavailable, the cache root falls back to `%USERPROFILE%\.casedash\cache`.
- `CASEDASH_CACHE_ROOT` overrides the default cache root.
- `build.cmd` exports `VCPKG_DOWNLOADS` and `X_VCPKG_REGISTRIES_CACHE` from that root unless the caller already set them.
- Set `CASEDASH_FORCE_CONFIGURE=1` when `build.cmd` must refresh CMake or vcpkg state without deleting the build tree.
- Delete `build\cmake` when `devenv.cmd` or the Visual Studio toolchain changes so CMake does not reuse stale compiler paths. The repo-root `vcpkg\` install tree and shared downloads cache are preserved.

### Linker Maps

- Release linker maps are opt-in size-investigation artifacts and are not produced by the normal build.
- Run `build_maps.cmd` to configure `CASEDASH_LINK_MAPS=ON`, force the app executable to relink, write `build\CaseDash.map`, and write `build\CaseDash.map.summary.txt`.
- Add `/benchmarks` only when benchmark maps are needed. That also writes `build\CaseDashBenchmarks.map` and `build\CaseDashBenchmarks.map.summary.txt`.
- Inspect an existing map with `python tools\analyze_link_map.py build\CaseDash.map --top 25`.
- Compare two maps by inferred symbol delta with `python tools\compare_link_maps.py build\CaseDash.map path\to\other\CaseDash.map --top 10`.
- Treat analyzer object, library, and symbol rankings as investigation guides rather than exact byte ownership because symbol sizes are estimated from adjacent MSVC map addresses.
- The manual GitHub `Size Map Artifacts` workflow runs the same app map build on `windows-2025-vs2026` and uploads `CaseDash.exe`, `CaseDash.map`, `CaseDash.map.summary.txt`, and artifact metadata for remote toolchain comparisons.
- Size assumptions and active experiment guidance live in [docs/optimize_size.md](optimize_size.md).

## Test

Run unit tests after a successful build:

```bat
test.cmd
```

Diagnostics validation commands live in [docs/diagnostics.md](diagnostics.md).

## Package

Build the runtime and MSI package through the repository entrypoint:

```bat
package.cmd
```

`package.cmd` runs `build.cmd`, generates the WiX dialog and banner bitmaps under `build\installer_dialog_bmp\`, restores the WiX Toolset SDK through MSBuild, builds the x64 per-machine MSI from `installer\`, writes `build\CaseDash-<VERSION>.msi`, and writes the matching SHA-256 checksum. Local installation uses that MSI package. Release asset and installer behavior, including upgrade preservation of runtime-owned executable-side files, is maintained in [docs/release.md](release.md).

## Website

Build the static website through the repository entrypoint:

```bat
web-build.cmd
```

`web-build.cmd` runs `build.cmd`, reads themes from `resources\config.ini`, exports each theme's dashboard screenshot, layout guide sheet, and app icon through one `CaseDashHeadless.exe` diagnostics invocation when any generated asset for that theme is missing, writes theme metadata, and produces the directly openable static site under `web\dist\`. Generated website output is not committed. `web-build.cmd clean` deletes `web\dist\` first and forces all generated website assets to be rebuilt.

The `Release` workflow deploys the generated site after a successful tagged release. The manual-only `Pages` workflow rebuilds and deploys the generated site from a selected branch, tag, or commit without creating a release.

## Developer Tooling Entrypoints

- `format.cmd` incrementally builds `CaseDashTools` through `build.cmd /tools`, then checks all maintained C++ files with the embedded strictfmt and `--validate`. `format.cmd fix` rewrites them. Dependencies, build outputs, and test fixtures are excluded by `.cpp-format-ignore`. `changed` and `staged` restrict discovery through `tools\git_file_list.ps1`; `fix --restage` stages the formatted snapshot, and `fix staged --restage` stages only the selected files. Pass `--concurrency <n>` to override the native worker count.
- `CaseDashTools.exe format` embeds the strictfmt CLI implementation behind `format.cmd` and IDE integration. It reads stdin only when `--stdin` is passed, accepts direct file arguments, recursive roots through `-r <path>` or `--recursive <path>` for `.c`, `.cc`, `.cpp`, `.cxx`, `.c++`, `.h`, `.hh`, `.hpp`, `.hxx`, `.h++`, `.ipp`, `.inl`, and `.tpp` files, and newline file lists through `--files <path>`, supports `-i`, `--dry-run` or `-n`, `--style <path>`, `--concurrency <n>`, and `--verbose`, locates formatter config and ignore files as described in `external\strictfmt\docs\format.md`, parses each source through the strictfmt tree-sitter C++ grammar, rejects sources whose parse contains errors or missing nodes, and reports completed file counts, LOC, and elapsed time. Running the embedded formatter with no input prints help. The standalone `strictfmt.exe` target is built from the same source under `external\strictfmt` only by strictfmt's own build scripts.
- `CaseDashTools.exe format_model_dump <source-file>` is the formatter model inspection command. It parses one C++ source file with the same tree-sitter model path as the formatter and writes a two-space-indented YAML `SyntaxNode` tree to stdout for debugging.
- `external\strictfmt\tools\regenerate_tree_sitter_grammar.py` is the explicit maintenance tool for regenerating vendored tree-sitter C++ grammar outputs after editing `external\strictfmt\vendor\tree-sitter\tree-sitter-cpp\grammar.js`. It runs the pinned tree-sitter CLI and keeps generated parser files under `external\strictfmt\vendor\tree-sitter\tree-sitter-cpp\src\`. Macro categories in `.cpp-format` are runtime scanner inputs and do not affect parser generation. If no CLI path is provided, the tool downloads the pinned Windows CLI under `external\strictfmt\build\`.
- `test.cmd` is the maintained entrypoint for running the CTest suite against the built Release tree, including strictfmt's registered formatter tests and the CaseDash unit tests, then the lint-check and pre-commit regression tests under `tools\tests`. CaseDash directs strictfmt's formatter tests to `build\CaseDashTools.exe format` rather than a standalone `strictfmt.exe`. It prints verbose CTest output and limits each CTest test to five minutes so stalled tests fail with their last output.
- Enable the repo hook with `git config core.hooksPath .githooks`. Before each commit it runs `format.cmd fix --restage` on the whole staged snapshot, including after config or formatter updates, then runs `lint.cmd`. It temporarily stashes unstaged and untracked work and restores it even when checks fail. A restoration conflict aborts the commit and preserves the stash for manual recovery.
- `lint.cmd` is the maintained entrypoint for architecture checks, source dependency checks, include-path checks, no-local-`NOLINT` checks, header-body checks, renderer-only Direct2D boundary checks, and source-policy checks such as the project-wide `std::function`, `std::filesystem`, STL threading primitive, `std::hash`, and wide-literal bans. It builds `CaseDashTools` first only when the executable is missing, non-vendored tool source files are newer than the executable, or `CMakeLists.txt` is newer than the generated `build\cmake\build.ninja` graph, uses `tools\git_file_list.ps1` to prepare the maintained lint input file list, and runs `build\CaseDashTools.exe lint_check --config <repo>\tools\lint_config.json --check --files <list>` from the repository root. The native `lint_check` command supports `--config <path>`, `--check`, direct file arguments, `--files <path>` or `--files=<path>`, `-r <path>` or `--recursive <path>`, `--concurrency <n>`, `--no-progress`, `--report-json <path>`, `-i`, and `-v` or `--verbose`; `-i` is accepted for command-line symmetry with the formatter and does not rewrite files. `lint_check` does not read stdin or call git. `lint.cmd` forwards `--concurrency <n>` to that command, and graph-output arguments are not supported. `tools\lint_config.json` owns shared suffix groups, lint scan roots, checker eligibility, exclusions, include roots, allowlists, package dependency limits, and checker-owned source-policy or suppression rules. Clean runs print one timed success line with the completed file count and total LOC; failing runs report findings plus the timed failure line. Pass `--report-json <path>` to write the same failures as a machine-readable JSON report with `schema_version`, `failed`, and `diagnostics` fields. Pass `-v` or `--verbose` to `lint.cmd` or `CaseDashTools.exe lint_check` for source files above the configured LOC threshold and DAG topological package dependency details. The source-policy rationale lives in [docs/source_policy_guardrails.md](source_policy_guardrails.md).
- `lint.cmd includes` runs the maintained clangd unused-include check for non-vendored `.cpp` and `.h` files under `src\` and `tests\`, excludes selected provider bridge files, writes `build\clang_include_cleaner_report.txt`, uses `.clangd` `Diagnostics.UnusedIncludes: Strict`, and line-filters clangd diagnostics to `#include` directives. `lint.cmd includes changed` narrows the same check to changed eligible files. The clangd include check reports unused-include diagnostics plus clangd parse errors and does not support automatic fixing. Interactive include-lint progress updates one line as files complete, and its counter tracks completed files rather than queued files.
- `tools\update_readme_images.ps1` is the maintained entrypoint for updating the committed README screenshots under `docs\image\`. It builds the app by default and exports the `dark_cyan` and `blueprint_light` screenshots from built-in synthetic telemetry with fixed `/scale:2` rendering. Pass `-SkipBuild` only when `build\CaseDash.exe` is already current.
- `tools\optimize_png_resources.py` losslessly recompresses committed PNG resources and PNG-backed ICO frames. `tools\update_app_icon.ps1` runs it after regenerating `resources\app.ico`.
- `package.cmd` is the maintained local entrypoint for producing the release MSI outside the GitHub Release workflow. It normalizes `major.minor` versions from `VERSION` to `major.minor.0` for Windows Installer product-version rules while keeping the output filename on the original `VERSION` text.
- `web-build.cmd` is the maintained local entrypoint for producing the generated static website under `web\dist\`.
- CMake enables MSVC warning C4505 and treats it as an error so unreferenced internal functions are caught during normal builds when MSVC can diagnose them.
- Native C++ targets compile with `/GR-`; production code uses explicit project type tags instead of native RTTI. C++/CLI provider bridges keep managed casts in their `/clr` translation units.
- Release app and benchmark builds compile size-oriented code with `/Os` and `/GL`, then link with `/LTCG`, `/OPT:REF`, and non-incremental linking so whole-program optimization and reference elimination reduce the shipped executable while benchmarks measure the same optimization profile. The shipped Release app also links with `/DYNAMICBASE:NO` as an explicit executable-size tradeoff tracked in [docs/optimize_size.md](optimize_size.md). Native app code and the C++/CLI bridge targets define `_HAS_EXCEPTIONS=0`; managed bridge `try`/`catch` handling remains enabled for hardware-provider interop. Benchmark-sensitive renderer, widget, layout, telemetry, and benchmark-harness translation units retain `/O2` inside that Release profile so size work does not distort the maintained performance loops. Tests keep the normal Release compile/link path for faster local validation. The benchmark target is opt-in through `build.cmd /benchmarks`; `profile_benchmark.cmd` requests that target when it needs the benchmark executable.
- `profile_benchmark.cmd` is the maintained entrypoint for elevated benchmark profiling and daemon-backed benchmark requests. Daemon-backed requests write the ETL, xperf detail summary, process-filtered call tree, hotspot summary, and benchmark stdout under `build\profile_benchmark_daemon\requests\`.
- `devenv.cmd` is the maintained environment bootstrap for local builds and tool runs. GitHub Actions does not use this machine-local script; `build.cmd` and `format.cmd` resolve Visual Studio and package-managed native tool dependencies from the runner environment, while `lint.cmd includes` resolves LLVM clangd from the runner environment.
- `CASEDASH_CLANGD` selects an explicit clangd executable for include lint before Visual Studio or `PATH` discovery. An invalid override fails without falling back. Its Clang version must satisfy the active MSVC STL headers; MSVC `14.52` requires Clang `22` or newer. An `STL1000` error across many files indicates an incompatible analysis toolchain, so select a compatible clangd before investigating source includes.

## GitHub Validation

- The `Validation` workflow runs on every branch push, pull requests targeting `main`, and manual dispatch. New runs cancel superseded runs for the same ref.
- The workflow downloads a pinned official clangd archive under `build\clangd\`, verifies its SHA-256 checksum, logs its version, and selects it through `CASEDASH_CLANGD`. The version and checksum are maintained in `.github/workflows/validation.yml` because the runner's preinstalled LLVM can lag behind its MSVC STL headers.
- GitHub workflows restore the shared vcpkg download and registry caches under `.github-cache\CaseDash` inside the checked-out workspace before validation, then save the refreshed cache contents after the run so repeated GitHub-hosted runs reuse the same bootstrap downloads. Cache restore and save failures are best-effort and do not block validation.
- The workflow checks formatting first with `format.cmd`, then builds with `build.cmd /benchmarks`, runs architecture lint with `lint.cmd`, tests with `test.cmd`, runs a `CaseDashHeadless.exe` diagnostics export smoke test, builds the WiX MSI with `package.cmd`, and runs `lint.cmd includes` on `windows-2025-vs2026`.
- The repository branch protection requires the `Validation` job before pull requests can merge.
- The workflow uploads `build\CaseDash.exe` as the `CaseDash-exe` artifact after validation succeeds.
- The workflow uploads `build\CaseDash-<VERSION>.msi` and its checksum as the `CaseDash-msi` artifact after validation succeeds.
- The workflow uploads `build\clang_include_cleaner_report.txt` as an artifact when it is produced.
- The manual-only `Size Map Artifacts` workflow builds through `build_maps.cmd` without tests or packaging, then uploads `CaseDash-size-map-exe` and `CaseDash-size-map` artifacts for executable-size and linker-map comparison across runner toolchains.

## Releases

- [docs/release.md](release.md) owns the official release workflow.
- `VERSION` is the maintained base version used by CMake-generated build metadata.
- Tagged release builds use tags in the form `v<VERSION>`, such as `v0.1`.
- The `Release` workflow validates the tag, publishes notes from the top [docs/changelog.md](changelog.md) chunk, builds CaseDash with benchmarks, runs tests, packages `CaseDash.exe`, builds the WiX MSI, writes SHA-256 checksums, and creates the GitHub Release.

