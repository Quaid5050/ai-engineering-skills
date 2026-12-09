# Cross-platform mobile (Flutter, React Native)

Back to [SKILL.md](../SKILL.md).

## Flutter

- **Render at the board's size:** in golden tests set `tester.view.physicalSize` and `devicePixelRatio` to the frame (for example 390×844 at 3.0) and reset them after.
- **Real fonts in goldens:** load the app's font files (for example with a font loader in `flutter_test_config.dart`); the default test font draws boxes and hides type drift.
- **Fidelity diff:** a golden is compared with its own stored file, so it is a regression guard, not fidelity evidence. Diff the rendered golden PNG **against the board export** with a pixel diff tool (`odiff`, ImageMagick `compare`), with `get_screenshot` or the board export at the golden's scale (export at 3x for DPR 3.0, or render the golden at 1.0). Only after that passes, run `flutter test --update-goldens` to store the regression baseline. A custom `GoldenFileComparator` with the agreed tolerance keeps CI noise down; goldens rendered on macOS and on Linux CI differ in anti-aliasing, so generate them where CI checks them.
- **Component boards:** a frame that is only a component (a toolbar, a card) is rendered at that frame's size in a test harness, not inside a phone screen.
- **Icon buttons:** `IconButton.styleFrom(minimumSize:, padding:, iconSize:, visualDensity:)` to the board's values; `tapTargetSize: MaterialTapTargetSize.padded` keeps 48 dp without changing the look only when the visible button stays the board's size — otherwise list it as an accessibility departure. Icons are exported from the design as SVG assets, not substituted with `Icons.*`.
- **Drift traps:** `TextStyle(...)` replacing the theme style and dropping `fontFamily` — use `Theme.of(context).textTheme.x!.copyWith(...)`; Material defaults (switch size, `ButtonStyle` padding, `minimumSize`, `materialTapTargetSize`, bottom sheet shape) — set the board's values; `showModalBottomSheet` on the nested navigator so the sheet sits under the tab bar — use `useRootNavigator` as the board shows; `TextHeightBehavior` and `height` changing the text box.
- **Tokens:** `ThemeData`, `ThemeExtension` for custom tokens; no `Color(0xFF...)` in widgets.

## React Native

- **Render at the board's size:** a simulator or emulator matching the frame, or a component screenshot harness at a fixed window size.
- **Diff:** a screenshot test tool (for example Detox or Maestro screenshots, or a Storybook visual runner) plus a pixel diff tool.
- **Drift traps:** platform default fonts and `fontWeight` mapping per platform; `lineHeight` vs the measured value; `Pressable` hit slop that changes layout instead of using `hitSlop`; modals rendered inside a navigator so they sit under a tab bar.
- **Tokens:** the theme object or token file; no inline colour literals in components.
