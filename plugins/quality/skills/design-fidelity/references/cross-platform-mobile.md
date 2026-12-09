# Cross-platform mobile (Flutter, React Native)

Back to [SKILL.md](../SKILL.md).

## Flutter

- **Render at the board's size:** in golden tests set `tester.view.physicalSize` and `devicePixelRatio` to the frame (for example 390×844 at 3.0) and reset them after.
- **Real fonts in goldens:** load the app's font files (for example with a font loader in `flutter_test_config.dart`); the default test font draws boxes and hides type drift.
- **Diff:** `matchesGoldenFile` with a custom `GoldenFileComparator` that allows the agreed tolerance and writes the difference image; or export the golden and diff it against the board image with a pixel diff tool.
- **Drift traps:** `TextStyle(...)` replacing the theme style and dropping `fontFamily` — use `Theme.of(context).textTheme.x!.copyWith(...)`; Material defaults (switch size, `ButtonStyle` padding, `minimumSize`, `materialTapTargetSize`, bottom sheet shape) — set the board's values; `showModalBottomSheet` on the nested navigator so the sheet sits under the tab bar — use `useRootNavigator` as the board shows; `TextHeightBehavior` and `height` changing the text box.
- **Tokens:** `ThemeData`, `ThemeExtension` for custom tokens; no `Color(0xFF...)` in widgets.

## React Native

- **Render at the board's size:** a simulator or emulator matching the frame, or a component screenshot harness at a fixed window size.
- **Diff:** a screenshot test tool (for example Detox or Maestro screenshots, or a Storybook visual runner) plus a pixel diff tool.
- **Drift traps:** platform default fonts and `fontWeight` mapping per platform; `lineHeight` vs the measured value; `Pressable` hit slop that changes layout instead of using `hitSlop`; modals rendered inside a navigator so they sit under a tab bar.
- **Tokens:** the theme object or token file; no inline colour literals in components.
