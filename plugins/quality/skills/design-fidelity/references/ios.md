# iOS (SwiftUI, UIKit)

Back to [SKILL.md](../SKILL.md).

- **Render at the board's size:** snapshot tests on the device the board uses (for example an iPhone 390×844 pt frame at @3x), with a fixed trait collection (light/dark, content size category).
- **Diff:** a snapshot testing library (for example `swift-snapshot-testing` with `precision` and `perceptualPrecision` set to the agreed threshold), or export the snapshot and diff it against the board image.
- **Fonts:** register custom fonts in the test target so snapshots never fall back to the system font.
- **Drift traps:** `.font(.system(...))` replacing the app's text style; default `List`/`Form` insets and row heights; `.sheet` presentation detents and corner radius; navigation bar large title vs inline; Dynamic Type growing rows that the board does not show — check large text as its own state.
- **Measure the build:** the Xcode view debugger or accessibility inspector for frames and fonts.
- **Tokens:** asset catalogue colours and a typed theme; no inline `Color(red:green:blue:)` in views.
