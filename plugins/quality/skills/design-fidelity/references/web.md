# Web

Back to [SKILL.md](../SKILL.md).

- **Measure the build** the same way as an HTML board: `getComputedStyle` and `getBoundingClientRect` in the browser, and tick off the measurement table.
- **Render at the board's size:** set the viewport to the frame (for example 390×844 for a phone board, 1440×900 for desktop) and `deviceScaleFactor` to the board export's scale.
- **Screenshots and diff:** Playwright `expect(page).toHaveScreenshot({ maxDiffPixelRatio: 0.01 })` or `locator.screenshot()` plus `pixelmatch`; Storybook with a visual test runner for components. Mask dynamic regions with `mask: [...]`.
- **Fonts:** wait for `document.fonts.ready` before the screenshot; self-host the real font files in test so the fallback never renders.
- **Drift traps:** CSS resets and component library defaults (button padding, input height, focus rings) overriding the board; `line-height: normal` vs the measured line height; `box-sizing` differences; rem vs px when the root font size differs; a scrollbar changing the layout width; a modal portalled to the wrong root.
- **Tokens:** CSS custom properties or the design system's token file; no raw hex in components.
