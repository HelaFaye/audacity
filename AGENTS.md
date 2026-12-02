# AGENTS.md — Audacity 2.1.1 Mac OS X VI variant

This is a historical Audacity 2.1.1 Mac OS X branch carrying the VI (accessibility/usability) build variant. It is not based on the current Audacity CMake tree. Keep work scoped to this legacy source baseline and preserve compatibility with the mainstream 2.1.1 release where the branch explicitly intends it.

## Branch-specific source and compatibility rules

- Read this branch's `README.txt`, `Makefile.am`, `configure.ac`, the affected source files, and the exact branch diff before changing the build or accessibility behavior.
- The branch's originating change describes the output as a VI-compiled version and explicitly keeps the mainstream 2.1.1 version identity unchanged for compatibility. Do not change version identifiers or compatibility strings without an explicit requirement; first locate the actual version metadata in this checkout and review downstream detection/update behavior.
- Keep VI/accessibility behavior distinct from generic UI changes. Trace keyboard focus, track navigation, screen-reader announcements, menu labels, and Mac-specific UI behavior through the actual 2.1.1 call paths before editing.
- Preserve macOS-specific code and legacy compiler/API constraints. Do not apply current Audacity CMake presets, modern source paths, or contemporary dependency assumptions to this historical tree.
- Keep changes small and attributable. When backporting a fix from a newer Audacity branch, compare the exact source/API baseline and manually adapt only the relevant behavior; do not merge current upstream wholesale.
- Test the legacy Autotools/configure and Makefile path supported by this tree, and verify the affected behavior in the intended Mac OS X build environment when available. A non-macOS compile is not proof of Mac UI or accessibility behavior.
- Inspect the CI configuration actually present on this branch (including `.travis.yml`) before adding automation. Extend an active existing job where it fits; do not copy modern GitHub Actions/CMake workflow assumptions from current Audacity or add a duplicate legacy build lane.
- Retain existing upstream copyright and license notices, especially in imported or modified source. Do not remove notices when adapting accessibility code.

## Historical-branch handling

- Treat this branch as a historical maintenance line unless a task explicitly reactivates it. Record the exact branch commit and any newer Audacity source revision used as a reference.
- Keep fixes isolated from current Audacity development. Propose a forward-port only after identifying the equivalent modern code path and validating the behavior there.
- If this branch's build system, target platform, or VI scope changes, update this file to match the verified branch state and remove obsolete instructions rather than appending contradictory notes.
