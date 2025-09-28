# CompatibleGlassEffectContainer internals

`CompatibleGlassEffectContainer` is the glue that lets UniversalGlass mimic SwiftUI’s native glass container prior to OS 26. This note walks through the fallback path so you can tune behaviour or debug preview issues.

## When the fallback activates

The public entry point lives in `Sources/UniversalGlass/CompatibleGlassContainers.swift`. At runtime it checks availability:

- iOS 26 / macOS 15 / tvOS 18 / watchOS 11 call directly into SwiftUI’s `GlassEffectContainer` unless you override the rendering mode with `.forceMaterial`.
- Older systems, or calls that force the material path, render through `CompatibleGlassEffectContainerFallback`.

Everything below describes that fallback pipeline.

## Capturing child views

Each child view that calls `compatibleGlassEffect` registers itself as a `GlassEffectParticipant` via an anchor preference. The participant stores:

- Geometry (through the anchor resolved later in a shared `GeometryReader`).
- Merge hints: `union` (namespace + id) and optional `effectID`.
- Styling data: requested shape, fallback material, compatible glass configuration, rendering mode, and whether the child drew its own background.
- Transition metadata so appearance/disappearance can mimic `.materialize` or `.matchedGeometry`.

Inside the container we flip the `isInCompatibleGlassContainer` environment flag to `true`, signalling child modifiers to skip drawing their own glass plate. That prevents double layering—the composite overlay handles the background.

## Grouping logic

Once SwiftUI resolves the preference, the container gathers every participant and converts the anchors into concrete frames. Participants are then grouped by priority:

1. A `GlassEffectUnion` (id + namespace) if present.
2. Otherwise an explicit `glassEffectID`.
3. Otherwise the participant’s UUID (no grouping).

This mirrors native behaviour where sharing a union key melts multiple views into one continuous sheet.

## Rendering the material

`GlassEffectFallbackOverlay` is drawn twice:

- As a background: paints the merged glass plate.
- As a mask: clips the child content to the same geometry so contnet does not escape the growing container

For each group the overlay:

- Chooses an “anchor” member (first in declaration order) to supply the primary shape and material hints.
- Computes the union of all member frames to determine the composite rect.
- Renders a single `CompatibleGlassOverlay`, which applies the material (`Material` or `Glass` fallback) inside the chosen shape. Where the OS supports `shadow(.drop:)`, the overlay adds the soft highlight to mimic native glass depth.

Because child views skip their own background drawing, the overlay becomes the only composited layer, matching the way the real container treats unions.

## Transition behaviour

`CompatibleGlassEffectTransition` rewrites transition requests:

- `.materialize` and `.matchedGeometry` fall back to `.transition(.blur)` to keep insert/remove animations soft, unless the OS ships the native API.
- `.identity` becomes a no-op.

Grouping ensures that matched geometry transitions operate on the combined glass slab rather than individual participants, so resizing or reordering keeps the illusion of one piece of glass.

## Rendering modes

The `rendering` parameter travels with each participant. Inside the container you can:

- Leave it `.automatic` (default) so OS 26+ uses native glass and earlier versions use the fallback.
- Force `.forceMaterial` when debugging or when you deliberately want the material aesthetic everywhere.
- Use `.forceGlass` on new OS builds to guarantee the real API, bypassing the fallback entirely. (here for completions sake)

## Extending the container

Want to plug in custom behaviour?

- Additional metadata can ride along in `glassEffectParticipantContext`; modifiers only need to write to the environment before registering their participant.
- If you introduce new grouping semantics, extend `GlassEffectGroupingKey` or swap in a custom overlay that consumes the same participant list.
- Heavy work stays out of the body by resolving geometry in one place and reusing it for both mask and background passes, so keep extensions mindful of that single-pass approach.

With this pipeline you get a single API that renders authentic glass on modern systems and a cohesive, union-aware fallback everywhere else.
