# Web

Back to [SKILL.md](../SKILL.md).

- **Measure the build** the same way as an HTML board: `getComputedStyle` and `getBoundingClientRect` in the browser, and tick off the measurement table.
- **Render at the board's size:** set the viewport to the frame (for example 390×844 for a phone board, 1440×900 for desktop) and `deviceScaleFactor` to the board export's scale.
- **Fidelity diff (build vs board):** capture the board frame and the build in the **same browser engine** at the same viewport and scale, then diff the two files:

  ```bash
  # board.png: the board frame captured with locator.screenshot(); build.png: the same state of the build
  npx odiff board.png build.png diff.png --threshold=0.1      # prints mismatching pixels and %
  ```

  Or save the board capture as the screenshot test's baseline file and run `expect(locator).toHaveScreenshot('state.png', { maxDiffPixelRatio: 0.01, threshold: 0.1 })` — `threshold` is the per-pixel colour tolerance, report both. Never generate that baseline from the build (`--update-snapshots`) before the board diff passes.
- **Data:** feed the board's content with `page.route(...)` mocks or fixtures; mask dynamic dates and IDs with `mask: [...]`.
- **One board width only:** other widths follow the project's responsive rules and are checked against the measurement table, not diffed; list them as "no board at this width".
- **Fonts:** wait for `document.fonts.ready` before the screenshot; self-host the real font files in test so the fallback never renders.
- **Drift traps:** CSS resets and component library defaults (button padding, input height, focus rings) overriding the board; `line-height: normal` vs the measured line height; `box-sizing` differences; rem vs px when the root font size differs; a scrollbar changing the layout width; a modal portalled to the wrong root.
- **Tokens:** CSS custom properties or the design system's token file; no raw hex in components.
