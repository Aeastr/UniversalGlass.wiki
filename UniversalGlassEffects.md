# UniversalGlass Effects

Liquid glass modifiers are the core of the package. They expose the same overload set SwiftUI ships (`glassEffect`, `glassEffect(_:in:)`, etc.) but they back-deploy cleanly while preserving the new APIs on OS 26.

## API shape
All overloads live in `UniversalGlassEffect+View.swift`:

- ``View.universalGlassEffect(rendering:)``
- ``View.universalGlassEffect(_:rendering:)``
- ``View.universalGlassEffect(_:in:rendering:)``
- ``View.universalGlassEffect(in:rendering:)``

The overloads accept an optional ``UniversalGlass`` configuration and a ``UniversalGlassRendering`` toggle. ``UniversalGlass`` bundles the fallback `Material` with an optional `Glass` value for platforms that support it.

## Deciding which path to use
Each modifier performs the same availability dance:

1. When the OS ships the native API and the caller picked `.automatic` or `.glass`, SwiftUI’s real `glassEffect` is invoked (passing along the shape and configuration if one exists).
2. When the caller forces `.material`—or the OS lacks `glassEffect`—the view flows through `UniversalGlassEffectModifier` instead.

That ensures new platform features (interactive tinting, motion response, etc.) arrive automatically without duplicating their behaviour.

## What the fallback draws
`UniversalGlassEffectModifier` handles the back-port. The modifier:

- Detects whether the view lives inside ``UniversalGlassEffectContainer``; if not, it renders its own background plate via `UniversalGlassFallbackBackground`.
- Registers itself as a `GlassEffectParticipant` using an anchor preference, capturing geometry, the requested shape, and any union/ID metadata set by other modifiers.
- Applies a `.transition(.blur)` so insert/remove animations stay soft when native transitions are unavailable.

`UniversalGlassFallbackBackground` paints the chosen `Material` and a `shadow(.drop)` to add depth.

### Built-in configurations

`UniversalGlass` exposes convenience cases that mirror Apple’s material tiers for OS 26:

- ``UniversalGlass/ultraThin`` uses clear liquid glass over `.ultraThinMaterial`.
- ``UniversalGlass/thin`` tints clear glass slightly toward the platform background.
- ``UniversalGlass/regular`` maps to `Glass.regular`.
- ``UniversalGlass/thick`` applies a deeper background tint alongside `.thickMaterial`.
- ``UniversalGlass/ultraThick`` pushes the tint further to emulate Apple’s heavier plates.

## Grouping and unions
Two environment-driven helpers coordinate multiple views:

- ``View.universalGlassEffectUnion(id:namespace:rendering:)``
- ``View.universalGlassEffectID(_:in:rendering:)``

On OS 26+ these simply forward to SwiftUI. On earlier systems they stash metadata in `glassEffectParticipantContext`. The fallback container consumes this context to merge participants, creating a single slab of glass that “melts” neighbouring elements together.

## Transitions
``View.universalGlassEffectTransition(_:)`` mirrors SwiftUI’s transitions. It maps `.materialize` and `.matchedGeometry` to `.transition(.fallbackBlur)` on older systems; `.identity` is a no-op. Once the deployment target hits OS 26, the helper forwards directly to the platform transition APIs.

When you need custom timing, reach for ``AnyTransition.blur(intensity:scale:)`` and apply
your animation on the parent view (`.animation(.spring(...), value: state)`). The
``AnyTransition/fallbackBlur`` helper exposes the same asymmetric animation UniversalGlass
uses internally so you can opt into it directly when needed.

Together these pieces let you write one set of modifiers that embrace Apple’s new liquid glass look without breaking older build targets.
