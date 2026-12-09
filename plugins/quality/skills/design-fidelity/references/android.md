# Android (Jetpack Compose, Views)

Back to [SKILL.md](../SKILL.md).

- **Render at the board's size:** screenshot tests with a fixed device config (for example `@Preview(widthDp = 390, heightDp = 844)` with Paparazzi or Roborazzi, or a Compose screenshot test tool), light and dark, font scale 1.0 and 2.0.
- **Diff:** the tool's own comparison with the agreed max-diff percentage, writing the difference image; or export and diff against the board image.
- **Fonts:** bundle the real font resources; check the screenshot is not using the platform default.
- **Drift traps:** `TextStyle(...)` replacing `MaterialTheme.typography.x` — use `.copy(...)`; Material 3 defaults (`Switch` size, `Button` content padding, `minimumInteractiveComponentSize`, `ModalBottomSheet` shape and scrim); `includeFontPadding` and line height trimming; dp vs px when the board is at a different density.
- **Measure the build:** Layout Inspector for sizes, padding and fonts.
- **Tokens:** the Material theme and a custom token object; no `Color(0xFF...)` in composables.
