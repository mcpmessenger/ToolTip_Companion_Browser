# Proactive Hover Tooltip – Engineering Playbook

Purpose: Make native tooltips appear proactively on link hover (no Alt), render a preview via offscreen capture, and keep working across tab switches and navigations.

## 1) TL;DR (what to do next)
- Attach monitoring to the active `WebContents` via proper observers (tab change + navigation).
- Replace popup with `BubbleDialogDelegateView` anchored to the page view; parent to the browser widget for correct z-order.
- Reuse the Alt+Click preview path on hover via `TooltipService::TriggerPreviewForUrl(wc, url, screen_anchor)`.
- Add a debug overlay at the computed anchor and expand INFO logs: parent window, screen bounds, capture size, dump path.

## 2) Current state (Oct 2025)
- Alt+Click context menu "Preview link" works reliably and produces PNG dumps with `--tooltip-dump-images`.
- Proactive hover path is wired (sampling → placeholder bubble → `CopyFromSurface` capture), but bubble doesn’t show above page content yet.
- Bubble was previously visible over the spider toolbar button (views/UI stack good when parented to toolbar).

## 3) Repro & validation
### Build
```powershell
cd C:\chromium\src\src
..\..\autoninja.bat -C out\Default chrome
```
### Run with logs + image dumps
```powershell
cd C:\chromium\src\src
.\out\Default\chrome.exe --enable-logging=stderr --v=1 --tooltip-dump-images --user-data-dir=out\test-profile-tooltip "file:///C:/chromium/test_tooltip_manual.html"
```
- Dumps: `C:\chromium\src\src\tooltip_images\shot_*.png`
- Success signal: bubble on hover within ~200ms; PNG within ~1s.

## 4) Logs to watch
- Lifecycle: `TooltipService constructed / initialized successfully`
- Hover: `ElementDetector hover hit …` or `proactive synth …`
- Anchor: `Tooltip anchor … screen_bounds=… parent_window=0x…`
- Capture: `Screenshot captured: size=WxH`, `Wrote tooltip image: …\tooltip_images\shot_*.png`

## 5) Likely root causes
- Monitoring not reliably attached to the current `WebContents` across tab changes/navigation.
- Tooltip widget z-order/parenting on page surfaces; bubble exists but behind/clip.
- Coordinate conversion issues place bubble off-screen.

## 6) Implementation plan (MVP)
### A. Attach to active tab (High)
- Observe tab switches and navigation; call `TooltipService::AttachToActiveWebContents(active_wc)`. Remove timer; log attach URL/pointer.
### B. BubbleDialog (High)
- Use `views::BubbleDialogDelegateView` anchored to page view; parent to browser widget; non-activatable; show placeholder immediately.
### C. Reuse Alt+Click path (High)
- From hover with `href`, call `TooltipService::TriggerPreviewForUrl(wc, url, screen_anchor)` to start offscreen preview and update bubble.
### D. Overlay & coordinates (Medium)
- Convert via `GetNativeView()->GetBoundsInScreen()`; add dev overlay flag to draw a 2px rectangle at `screen_bounds` for 1s.
### E. Logging (Medium)
- Enable `--vmodule=chrome/browser/tooltip/*=2` and log attach, cursor/anchor bounds, parent widget, widget bounds, capture details and dump path.

## 7) File map
- `chrome/browser/tooltip/element_detector.cc`: hover sampling; proactive trigger using `TriggerPreviewForUrl`.
- `chrome/browser/tooltip/tooltip_service.{h,cc}`: lifecycle; attach; screen-space anchoring; preview trigger; dumps.
- `chrome/browser/tooltip/offscreen_preview.{h,cc}`: hidden `WebContents`; `CopyFromSurface` capture.
- `chrome/browser/ui/views/tooltip/tooltip_view.{h,cc}`: BubbleDialog replacement (MVP B).
- `chrome/browser/chrome_browser_main.cc`: `PostBrowserStart` initialization.

## 8) Acceptance criteria
- Hover any link → bubble near link within ~200ms; screenshot updates within ~1s; PNG dumped when flag is set.
- Works across tab switches and navigation without manual re-attach.

## 9) Troubleshooting
- Link errors: close running Chrome before rebuild
  ```powershell
  taskkill /f /im chrome.exe; taskkill /f /im chrome_crashpad_handler.exe; taskkill /f /im chrome_proxy.exe
  ```
- If bubble doesn’t appear: enable heavy logs and verify `screen_bounds` and parent widget match the visible page window.
- If PNG empty: confirm CopyFromSurface path; add small post-paint delay (50–100ms) if needed.

---
Maintainer: Tooltip Companion Browser team
