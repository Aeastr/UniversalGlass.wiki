# UniversalGlass Button Styles

UniversalGlass exposes ``PrimitiveButtonStyle`` helpers that mirror SwiftUI’s `.glass` APIs while keeping the real styles when they exist. This note explains how the routing works and what the material fallback draws on earlier OS releases.

## Surface area
- ``UniversalGlassButtonStyle`` maps to `.glass`
- ``UniversalGlassProminentButtonStyle`` maps to `.glassProminent`
- ``PrimitiveButtonStyle.universalGlass(rendering:)`` and ``PrimitiveButtonStyle.universalGlassProminent(rendering:)`` mirror the SwiftUI static helpers
- ``View.universalGlassButtonStyle(isProminent:rendering:)`` and ``View.universalGlassProminentButtonStyle(rendering:)`` give you shorthand modifiers that mimic SwiftUI 6 syntax

Every entry point takes a ``UniversalGlassRendering`` argument so callers can opt into the native API (`.automatic` / `.glass`) or force the material fallback (`.material`).

## Runtime routing
`resolveShouldUseGlass(for:)` guards the primitive styles. The helper is marked `@inline(__always)` so the availability-heavy branching is substituted at the call site—keeping SwiftUI’s type-erased view tree from growing extra layers. The logic is:

1. If the platform ships OS 26 APIs and the caller did not force `.material`, call straight into `GlassButtonStyle` / `GlassProminentButtonStyle`.
2. Otherwise, render through the legacy material style.

Because `_Configuration` values from `PrimitiveButtonStyle` are still passed along, gesture handling and the `trigger` action behave the same in either branch.

## Material fallback styling
When the native glass styles are unavailable (or `.material` is forced) we wrap the configuration inside `UniversalGlassLegacyMaterialStyle`. That view:

- Applies control-size aware padding so the capsule footprint matches SwiftUI’s default metrics.
- Draws an interactive material plate via ``View.universalGlassEffect(_:in:rendering:)``—which itself routes to `Material` on pre-26 systems.
- Adds a subtle white stroke and drop shadow to mimic the elevated look of SwiftUI’s liquid glass.
- Drives press feedback with a scale animation (`reduceMotion` disables it), matching the built-in `ButtonStyle` affordance.

Prominent buttons reuse the same pipeline with two tweaks: the fallback fills the capsule with `.tint` and switches the text to an off-white foreground to match Apple’s new design.

## Interop with SwiftUI
Because these are real `PrimitiveButtonStyle`s you can:

- Layer additional modifiers (`.controlSize`, `.tint`, `.font`) exactly like the system styles.
- Use the static helpers (`.buttonStyle(.universalGlass())`) alongside SwiftUI’s `.borderedProminent` etc. The native `.glass` replacement loads as soon as your deployment target reaches OS 26.
- Opt individual call sites into `.material` to debug or to maintain platform parity when you prefer the older aesthetic.

The result is a single call that yields authentic liquid glass on new OS releases and a faithful material approximation everywhere else.
