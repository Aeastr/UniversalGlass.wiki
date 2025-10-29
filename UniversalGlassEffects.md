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

`UniversalGlassConfiguration` exposes convenience cases that mirror Apple's material tiers for OS 26:

- ``UniversalGlassConfiguration/identity`` - No effect
- ``UniversalGlassConfiguration/ultraThin`` uses clear liquid glass over `.ultraThinMaterial`.
- ``UniversalGlassConfiguration/thin`` tints clear glass slightly toward the platform background.
- ``UniversalGlassConfiguration/regular`` maps to `Glass.regular`.
- ``UniversalGlassConfiguration/thick`` applies a deeper background tint alongside `.thickMaterial`.
- ``UniversalGlassConfiguration/ultraThick`` pushes the tint further to emulate Apple's heavier plates.
- ``UniversalGlassConfiguration/clear`` - Clear glass with ultra thin material fallback

### Customizing configurations (1.0+)

All configurations support chainable modifiers:

#### Tinting
```swift
.universalGlassEffect(.regular.tint(.cyan))
```

#### Interactivity
```swift
.universalGlassEffect(.regular.interactive())
```

#### Custom fallback (1.0+)
Override the material and tint used on older OS versions:
```swift
// Custom fallback material
.universalGlassEffect(.regular.fallback(material: .thin))

// Custom fallback tint
.universalGlassEffect(.thick.fallback(material: .regular, tint: .blue.opacity(0.2)))

// Remove fallback tint
.universalGlassEffect(.thick.fallback(tint: nil))
```

#### Custom shadows (1.0+)
Control shadow rendering in fallback mode:
```swift
// Custom shadow
.universalGlassEffect(
    .regular.shadow(UniversalGlassShadow(color: .red, radius: 12))
)

// No shadow
.universalGlassEffect(.regular.shadow(.none))

// Default shadow (automatically applied)
.universalGlassEffect(.regular.shadow(.default))
```

**Shadow presets:**
- `.default` - Subtle black blur (8pt radius, 0.04 opacity)
- `.none` - No shadow

## Grouping and unions
Two environment-driven helpers coordinate multiple views:

- ``View.universalGlassEffectUnion(id:namespace:rendering:)``
- ``View.universalGlassEffectID(_:in:rendering:)``

On OS 26+ these simply forward to SwiftUI. On earlier systems they stash metadata in `glassEffectParticipantContext`. The fallback container consumes this context to merge participants, creating a single slab of glass that “melts” neighbouring elements together.

## Transitions
``View.universalGlassEffectTransition(_:)`` mirrors SwiftUI's transitions. It maps `.materialize` and `.matchedGeometry` to `.transition(.fallbackBlur)` on older systems; `.identity` is a no-op. Once the deployment target hits OS 26, the helper forwards directly to the platform transition APIs.

When you need custom timing, reach for ``AnyTransition.universalGlassMaterialBlur(intensity:scale:)`` and apply
your animation on the parent view (`.animation(.spring(...), value: state)`). The
``AnyTransition/universalGlassMaterialFallbackBlur`` helper exposes the same asymmetric animation UniversalGlass
uses internally so you can opt into it directly when needed.

### Custom transitions per effect (1.0+)

Override the default transition for specific glass effects:

```swift
VStack {
    Text("Slide Transition")
        .universalGlassEffect()
        .universalGlassTransition(.slide)

    Text("Scale Transition")
        .universalGlassEffect()
        .universalGlassTransition(.scale)

    // Use built-in glass transitions
    Text("Blur Without Scale")
        .universalGlassEffect()
        .universalGlassTransition(.universalGlassMaterialBlurWithoutScale)
}
```

## Environment modifiers (1.0+)

### Global rendering mode override

Force all glass effects in a view hierarchy to use a specific rendering mode:

```swift
// Force all effects to use material fallback (great for testing!)
MyApp()
    .universalGlassRenderingMode(.material)

// Force all effects to use glass (when available)
MyApp()
    .universalGlassRenderingMode(.glass)

// Automatic (default behavior)
MyApp()
    .universalGlassRenderingMode(.automatic)
```

This is particularly useful for:
- Testing fallback behavior without changing OS version
- Debugging layout issues with material vs glass
- Creating preview variants
- A/B testing different rendering approaches

## Chaining example

All configuration methods are fully chainable:

```swift
Text("Fully Customized")
    .universalGlassEffect(
        .ultraThick
            .fallback(material: .thin, tint: .cyan.opacity(0.3))
            .shadow(UniversalGlassShadow(color: .blue, radius: 16))
            .tint(.purple)
            .interactive()
    )
    .universalGlassTransition(.opacity)
```

---

Together these pieces let you write one set of modifiers that embrace Apple's new liquid glass look without breaking older build targets.
