---
status: active
doc_type: project-notes
owner: engineering
last_reviewed: 2026-07-27
app_id: n/a
project_state: active
source_of_truth:
  - Library/Zepp-Adaptive-Button/app.json
  - AGENTS.md
---

# @zh40s05/zepp-adaptive-button Project Notes

## Scope

- Type: ZeppOS library published as an npm package (single ES-module source).
- Package: `@zh40s05/zepp-adaptive-button` version `1.2.2` (`main`: `zabt.js`; `license`: MIT; author ZHAO).
- Status: active.
- Target devices: ZeppOS 3.0 watches that have both physical keys (SELECT / HOME / UP / DOWN) and a touchscreen; the library fuses the two input systems. The bundled example targets a round display (`st: r`, `dw: 480`) with API version compatible/target `3.0.0`, `minVersion 3.0`.
- Entry files: main export `zabt.js`. Example app entry `example/app.js` with pages `page/index`, `page/basic`, `page/scroll`, `page/swiper-h`, `page/swiper-v`, plus a bundled copy of the library at `example/utils/zabt.js`.

## Current Behavior

- Fuses physical-key input with touchscreen buttons so key presses give the same visual feedback as touch; keys (UP/DOWN/SELECT/HOME) are auto-registered via `onKey` on the first `zabtBtn()` call — no manual `onKey` needed.
- Public exports: `zabtBtn(opts)` (create a fused button), `zabtSetLabel(w, text)`, `zabtSetNormalColor(w, color)` (auto-recalculates `focusColor`), `zabtSetScrollConfig(cfg)`, `zabtBlock()`, `zabtUnblock()`; the key handler `zabtHandleKey(key, event)` is also exported.
- Five behaviors: focus highlight during key navigation, press animation on SELECT/HOME hold, hold-to-cancel when SELECT is held over 1s (`HOLD_MS = 1000`, logs the button text), touch-focus sync (touching a button moves internal key focus), and scroll-aware focus that scrolls or page-flips to keep the focused button visible.
- `zabtBtn` accepts all `createWidget(widget.BUTTON, ...)` fields plus optional `order` (navigation order; auto-assigned by creation order, conflicts shift later), `focusColor` (defaults to `normal_color` brightened +0x28 per channel, else `0x5B6B80`), `focusSrc` (image-button highlight; falls back to the text `未定义高亮`), and `antiBounce` (blocks key input after the action for modal/popup buttons; released via `zabtUnblock()`, which also discards one residual confirm event within a 300ms window).
- `zabtSetScrollConfig(cfg)` replaces manual `setScrollMode`: `mode: 'free'` → `SCROLL_MODE_FREE`, `mode: 'swiper'` → `SCROLL_MODE_SWIPER`, `mode: 'swiper-h'` → `SCROLL_MODE_SWIPER_HORIZONTAL`; `screenHeight` and `pageSize` are auto-detected from `getDeviceInfo()` unless overridden.
- Navigation rules: no focus + SELECT triggers the smallest-order button; no focus + UP selects smallest, DOWN selects second-smallest; navigation wraps at boundaries.

## Build And Verification

- `package.json` declares no `scripts`, so there is no configured `npm run build`, `npm test`, or `npm pack` step.
- Publish from `Library/Zepp-Adaptive-Button` with `npm publish` (scoped package; `files` ships `zabt.js` and `example/`).
- Consumer install: `npm install @zh40s05/zepp-adaptive-button` or `pnpm add @zh40s05/zepp-adaptive-button`, or manually copy `zabt.js` into an app's `utils/`.
- Example verification: build the self-contained demo with `zeus build` inside `example/` (its `app.json` declares the `data:os.device.info` permission the scroll config needs).

## Local Decisions

- None recorded yet.

## Dependencies And Reuse

- No npm `dependencies`, `devDependencies`, or `peerDependencies` are declared.
- Imports ZeppOS platform modules provided by the runtime (not installed via npm): `@zos/ui`, `@zos/interaction`, `@zos/page`, `@zos/device`.
- Requires the `data:os.device.info` app.json permission for `zabtSetScrollConfig` device auto-detection.
- Reuse observed within this directory: the bundled example app consumes the library via `example/utils/zabt.js`. Other consumers were not examined (sibling projects out of scope for this review).

## Open Issues

- None recorded yet.
