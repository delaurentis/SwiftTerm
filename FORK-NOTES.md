# Shellcaster fork of SwiftTerm

Forked from [migueldeicaza/SwiftTerm](https://github.com/migueldeicaza/SwiftTerm),
branched from tag **v1.13.0** (`8e7a1e1`). Branch: `shellcaster-seam`.

Consumed by the app via a local SPM `path:` reference in
`apps/mac/Shellcaster/project.yml` (the same pattern as `swift-markdown-engine`),
not the public package URL, so this patch is what actually builds.

## Why the fork

SwiftTerm's implicit link detector is a fixed `private static`
`ghosttyImplicitLinkRegex`, with no public hook to widen or replace it. Shellcaster
needs to recognise **bare relative file paths** like `src/Main.swift:42` (which the
default Ghostty regex skips — it requires a `./ ../ ~/ /` prefix) so ⌘-click can open
them, matching the xterm.js / `links.js` behaviour. See
`doc/gpu-terminal-migration-strategy.html` (§9.1, "Option B").

## The patch (one file: `Sources/SwiftTerm/Terminal.swift`)

A minimal, self-contained, upstreamable seam on `Terminal`:

- `public var implicitLinkPatternOverride: NSRegularExpression?` — when set, REPLACES
  `ghosttyImplicitLinkRegex` for implicit detection. Supply a superset (URLs + paths).
- `public var implicitLinkValidator: ((String) -> Bool)?` — optional cheap veto over a
  matched candidate (raw substring). Runs per hover/probe, so it must be inexpensive —
  no filesystem/process work; resolve existence at open time instead.
- `var effectiveImplicitLinkRegex` — `implicitLinkPatternOverride ?? ghosttyImplicitLinkRegex`;
  the two `implicitLinkMatch` / seam call sites now read this instead of the static.

Both hooks default to `nil` → byte-for-byte upstream behaviour. The app sets them from
`SwiftTermBackend` (a path-aware pattern; existence is resolved by the existing
`ShellcasterState.openTerminalLink` → `git ls-files` path at click time).

## Re-basing on a SwiftTerm bump

Re-apply this one-file patch onto the new tag; the seam is localised around the
`ghosttyImplicitLinkRegex` definition + its two call sites. Then update the pin here and
the comment in `project.yml`. Consider opening the PR upstream to retire the fork.
