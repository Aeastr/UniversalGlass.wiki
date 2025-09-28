# Backports

UniversalGlass ships an optional `UniversalGlassBackports` target that forwards SwiftUI’s new API names to the universal implementations. It lets you keep writing `.glass`, `glassEffect`, and `GlassEffectContainer` in projects that still deploy to pre-26, while automatically handing control back to SwiftUI once the platform reaches OS 26.

## Adding the target
Add the `UniversalGlassBackports` product alongside the main module:

```swift
.package(url: "https://github.com/aether-patina/UniversalGlass", from: "1.0.0"),

.target(
    name: "YourApp",
    dependencies: [
        .product(name: "UniversalGlass", package: "UniversalGlass"),
        .product(name: "UniversalGlassBackports", package: "UniversalGlass"),
    ]
)
```

Then import the module where you want the back-deployed API surface:

```swift
import UniversalGlass
import UniversalGlassBackports
```

Keep both imports together—`UniversalGlass` still provides the rendering logic, while the backport target exposes the Apple-style symbols when SwiftUI does not.

## What the backports expose
The target recreates the same entry points Apple ships, guarded with availability so they disappear once the native SDK provides them.

- **Button styles** (`BackportGlassButtonStyles.swift`): adds `.buttonStyle(.glass)` and `.buttonStyle(.glassProminent)`, both backed by `UniversalGlassButtonStyle` and `UniversalGlassProminentButtonStyle`.
- **Effects** (`BackportGlassEffect.swift`): reintroduces `View.glassEffect` overloads, each forwarding to the universal glass modifiers.
- **Containers & transitions** (`BackportGlassContainers.swift`): exposes `GlassEffectContainer`, `View.glassEffectUnion`, `View.glassEffectID`, and `View.glassEffectTransition` so the container syntax matches Apple’s own API.

Every symbol is marked `obsoleted: 26.0` across Apple's platforms, so you never collide with the native definitions once you build against OS 26 SDKs.

## How the forwarding works
The backport layer is intentionally thin:

1. Each extension or global function lives behind the availability gates listed above.
2. The body simply calls through to the universal API (`universalGlassEffect`, `UniversalGlassEffectContainer`, etc.).
3. Because it never reimplements behaviour, you get the same fallback routing and rendering options described in the main wiki pages.

This design means there is no extra maintenance burden: improvements to the universal implementations automatically flow into the backported names.

## When to use it
Reach for the backport target when you:

- Maintain codebases that already use Apple’s `glass` syntax and you want them to compile against pre-OS 26 SDKs.
- Build shared components that must compile on Xcode 15+ but still expose the future-facing API surface.
- Want to adopt `.glass` now without wrapping every call site in `#if` checks.

If you prefer to keep the explicit universal prefixes, omit the backport target—the core module still works on all supported OS versions.
