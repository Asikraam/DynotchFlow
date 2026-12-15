# Changelog

All notable changes to **DynotchFlow** are documented in this file.

## [1.0.7] — 2026-12-15
### Fixed & Improved
- **Smart Hover Dwell (`380ms`) & Cursor Velocity Filter (`main.js`, `renderer/app.js`):** Prevents accidental Dynamic Island expansion when moving across Chrome/Edge browser tabs. Fast cursor sweeps (`|dx| + |dy| > 14px` per `60ms`) reset the dwell timer, requiring `380ms` of calm hover before expanding to `524×266` (while clicking the pill still expands instantaneously in `0ms`).
- **Tightened Top-Bezel Auto-Hide Sensor & Peek Pill (`main.js`, `renderer/styles.css`, `renderer/app.js`):** Narrowed the auto-hide reveal zone from `y <= 8px, 420px wide` → `y <= 2px, 250px wide` (`±125px`), showing only the compact pill (`peek`) after `110ms` of bezel contact before expanding on calm dwell or click, and canceling grace hold immediately if the cursor moves down into browser tabs.
- **1-Click Windows Notification Setup & Installer Hardening (`NotchBridge.cs`, `main.js`, `preload.js`, `renderer/`, `scripts/install.ps1`):** Added automatic `ToastEnabled = 1` check, a 1-click **`Win Notif`** button in Settings (`ms-settings:notifications`), and hardened `scripts/install.ps1` against `C:\Windows\System32` admin runs and skipped Electron postinstalls.

## [1.0.6] — 2026-12-09
### Added & Fixed
- **Zero-Bloat Windows Notification Mirroring with Real Brand Logos & Adaptive Island Themes (`NotchBridge.cs`, `main.js`, `renderer/`):** Reads Windows Notification Center (`wpndatabase.db` + 48-byte `-shm` WAL header) read-only via Windows' built-in `System32\winsqlite3.dll` (zero npm packages, zero MSIX, zero extra RAM; settled idle RAM remains `~18–30 MB`). Mirrors **WhatsApp Desktop/Web**, **Google Gemini**, **Discord**, **Telegram**, **Antigravity**, **ChatGPT**, **Gmail**, **Outlook**, **Instagram**, **YouTube**, **Slack**, and **Teams** with authentic inline SVG brand icons, bouncy jelly-drop physics (`notch-jelly-pop`), icon wiggle + sonar pulse ring, adaptive radial island glow matching each brand's palette, countdown bar, click-to-dismiss, fullscreen respect, and a 3-mode Settings selector (**`Full`** banner, **`Sender`** compact pill, or **`Minimal`** tiny app-only pill).
- **Silent Mandatory Auto-Updater with Streaming SHA-256 Verification (`main.js`, `installer/DynotchFlowSetup.cs`, `preload.js`, `renderer/`):** Pure-Node HTTPS updater checks GitHub Releases 12s after launch & every 6h (plus manual **Update** button in Settings & Tray). Automatically streams the latest `DynotchFlow-Setup-*-win-x64.exe` directly to `%TEMP%` via `fs.createWriteStream` (0 MB RAM buffering), verifies PE header + GitHub API `sha256` digest on the fly, and runs the installer with `--silent` to upgrade seamlessly in the background while preserving user config & calendars.
- **Smooth Long-Lyric Pill Marquee (`renderer/app.js`, `renderer/styles.css`):** Added `ResizeObserver` re-measurement (`applyPillLyricMarquee`) so lyrics set while expanded/hidden never stay clipped, synced marquee scroll duration to actual lyric line duration (`lineDurSec * 0.92`), added `flex-shrink: 0` + `will-change: transform`, and trimmed the initial marquee hold from `15%` → `8%`.

## [1.0.5] — 2026-12-07
### Fixed & Improved
- **Snappier Vocal-Synced Lyrics (`NotchBridge.cs`, `renderer/app.js`, `renderer/styles.css`):** Tightened `Playing` GSMTC polling from `300ms` → `160ms`, refreshed `GetTimelineProperties()` after metadata/thumbnail reads, raised position precision to 3 decimals, shortened the lyric evaluation ticker from `120ms` → `45ms` with immediate tick on incoming media/lyrics updates, added adaptive vocal lead compensation (`+0.38s` for Chromium/browser GSMTC, `+0.28s` for native players), and sped up pill lyric entrance (`lyric-fade-in` `0.09s` from `opacity: 0.35`) so lines appear cleanly on the vocal beat without lag.

## [1.0.4] — 2026-11-30
### Fixed & Improved
- **Reliable Auto-Hide Top Edge Drop-Down (`main.js`, `renderer/app.js`):** Expanded the top-bezel hover sensor (`pt.y <= b.y + 8`, `±210px`), added a `480ms` drop-down hold window (`hoverDropHoldUntil`) and clamped transition shape height (`safeHeight >= 8`) so fast cursor movement never aborts the reveal animation at `75ms` before the pill slides down, and disabled Chromium `backgroundThrottling` (`backgroundThrottling: false`) so `requestAnimationFrame` shape updates never stall while hidden.
- **Zero Click-Through Lockups (`main.js`):** Added centralized `setMouseIgnore()` enforcement directly inside the cursor polling loop (`touchTopBezel || insideShell`) so hovering the notch always disables `WS_EX_TRANSPARENT` even if forwarded `mouseenter` events drop on Windows.
- **Tray Left-Click & Shortcut Reveal (`main.js`, `preload.js`, `renderer/app.js`):** Updated `handleTrayClick()` and `onVisibilityToggle` so left-clicking the tray icon (or pressing `Ctrl+Alt+N`) while `autoHideTopEdge` is active immediately reveals and expands the Dynamic Island with a `4.5s` grace window (`revealHoldUntil`) instead of toggling invisibly.

## [1.0.3] — 2026-11-13
### Fixed & Improved
- **Live Audio Endpoint Re-Binding & Reliable Volume Scroll (`NotchBridge.cs`, `bridge.ps1`):** Added `[PreserveSig]` COM bindings + `GetId`/`GetState` device verification so switching speakers, headphones, HDMI audio, or waking from Windows sleep immediately rebinds CoreAudio to the active default output device instead of staying locked onto a stale endpoint; coalesced burst wheel commands cleanly, retried failed COM calls, and forced authoritative OS volume confirmation after every `vol:set` / `vol:mute`.
- **Startup Volume Hydration & Wheel Echo Reconciliation (`main.js`, `renderer/app.js`):** Cached `lastVolumeMsg` in `main.js` for `ready-to-show` + `notch:get-state`, guarded `deltaY === 0`, and added `volWheelHoldUntil` / `pendingVolSync` reconciliation so scrolling the volume chip never desyncs UI percentages from actual Windows master volume.

## [1.0.2] — 2026-11-11
### Fixed & Improved
- **HD Album Cover Matching for Indonesian & Global Tracks (`services.js`):** Expanded `fetchAlbumArtHD()` to query US iTunes, **Indonesia iTunes (`country=id`)**, and **Deezer** in parallel with relevance scoring (`scoreArtCandidate`), reversed *Artist — Title* fallback resolution, and wrong-artist rejection — fixing missing covers when playing Indonesian or Asian tracks in web browsers.
- **Browser Icon / Delayed Thumbnail Guard (`NotchBridge.cs`, `main.js`, `renderer/app.js`):** Added delayed Windows GSMTC thumbnail retry ticks (`thumbRetryTicks` + periodic FNV-1a hash check) so Chromium/Edge/Brave tabs that populate video artwork asynchronously replace their initial browser icon automatically, plus transparent-corner cutout detection (`isBrowserPlaceholderCutout`) that renders the clean vinyl disc instead of a browser app logo.

## [1.0.1] — 2026-11-11
### Fixed & Improved
- **Clean Player Source Badges (`renderer/app.js`):** Added `formatMediaSourceName()` with `SOURCE_APP_RULES` so Microsoft Store / UWP `AppUserModelId` strings (e.g., `SpotifyAB.SpotifyMusic__zpdnckdrzrea0!Spotify` → `Spotify`, `AppleInc.AppleMusicWin_...` → `Apple Music`, `Microsoft.ZuneMusic_...` → `Media Player`, `MSEdge._crx_...` → `Edge`) display crisp short app names instead of raw package IDs.
- **Source Pill Overflow Guard (`renderer/styles.css`):** Added `max-width: 100%; white-space: nowrap; overflow: hidden; text-overflow: ellipsis;` on `.track-source` so unknown long player IDs never clip against the column divider.
- **Documentation & Tracking Badges (`README.md`, `docs/README_ID.md`):** Added GitHub All-Releases `Downloads` badge and bumped build version metadata to `1.0.1`.

## [1.0.0] — 2026-11-11 (Initial Public Release)
### Added
- **1-Click Standalone Installer (`installer/DynotchFlowSetup.cs`) & Portable ZIP:** Extracts runtime cleanly to `%LOCALAPPDATA%\Programs\DynotchFlow`, configures Desktop & Start Menu shortcuts, and launches immediately.
- **Zero-Config Source Build (`scripts/build-bridge.js`):** Running `npm install && npm start` automatically compiles `NotchBridge.exe` when missing or stale via Windows' built-in `.NET Framework 4.x` compiler (no manual `csc.exe` command needed).
- **Native WinRT C# Bridge (`NotchBridge.cs`):** Compiled 64-bit WinRT GSMTC & CoreAudio bridge (`~6 MB` RAM) with **Per-Monitor DPI V2** and same-monitor fullscreen detection.
- **Smooth Anti-Aliased Frameless Corners:** Padded `SetWindowRgn` clipping paired with native `MakeFramelessClean` caption removal eliminates top DWM caption halo bars.
- **Hybrid Pill Lyrics & Proportional `30px` / `34px` / `40px` Scaling:** Automatically centers crisp short lyric lines without side mask fade, smoothly activates marquee on overflow, and scales pill typography/EQ bars across all three heights.
- **Dual Theme (`Normal` Glow & `Matte` Minimalist) with Exact Size Parity:** Switchable **Normal** (album-reactive ambient blur) and **Matte Minimalist** (`#09090b` / `#121215`, zero glow & disabled backdrop blur layer) themes with pixel-identical `524x266` expanded geometry, compact top-right `⚙` Settings icon (`icon-only-tab`), proportional toggle layout, and collapsible `+ JSON API` drawer.
- **Concise International English UI:** Standardized all navigation tabs (`Music`, `Calendar`, `Weather`, `Shelf`, `Settings`), calendar categories (`Study`, `Work`, `Social`, `Personal`), prayer names (`Fajr`, `Dhuhr`, `Asr`, `Maghrib`, `Isha`), weather conditions (`BMKG` & `Open-Meteo`), tray menu, and WinForms installer GUI into short, overflow-free English while keeping backward compatibility with existing local caches.
- **Universal Clean Auto-Sync Lyrics + Instrumental Hold (`services.js`, `renderer/`):**
  - Strips bracketed & unbracketed live/unofficial tags (`Live at ...`, `Stage`, `Fancam`, `Acoustic Cover`, `COLORS SHOW`, `Tiny Desk`, `Slowed + Reverb`, `Sped Up`, `Full Bass`, `// Lirik`, `#shorts`), cleans *VEVO* / separator spacing & `ft.`/`with` clauses, normalizes `$ -> s` symbols (*A$AP*, *Ty Dolla $ign*), and resolves swapped *Artist — Title* formatting automatically.
  - Multi-source zero-RAM waterfall (**LRCLIB -> iTunes canonical spelling -> duration-scored Kugou LRC -> `lyrics.ovh`**) with LRC `[offset:]` support, inline karaoke timestamp stripping, credit filtering, rapid R&B/Rap cadence transition responsiveness, automatic slowed/spedup/remix tempo scaling (`0.58x–1.55x`), click-any-line to seek, and multi-song long video (`>15 min` concert/mixtape) guard.
  - Holds the collapsed pill steady on clean track metadata (`Title · Artist`) during pre-vocal intros, `[Instrumental]`/`♪` breaks, `>= 10s` instrumental solos, and post-outro fadeouts.
- **Multi-Calendar (`.ics`), Global Timezone Auto-Detection, Atmospheric Weather & Prayer Alerts:** Zero-telemetry first-run city detection from Windows OS timezone outside Indonesia (`Open-Meteo` global weather + `AlAdhan MWL` global prayer calculations; automatic `BMKG` + `Kemenag RI` inside Indonesia), isolated per-user browser Google Calendar `Get Link` launcher (`webcal://` -> `https://`, `RRULE`, `EXDATE`, `STATUS:CANCELLED`, BOM-safe JSON loading), and Drag-In/Drag-Out Notch Shelf.

### Security & Performance
- Hard V8 heap cap (`--max-old-space-size=48`), `--in-process-gpu`, and automated post-boot (`3s`/`9s`/`18s`) + periodic (`30s`) working-set trimming keeping settled idle RAM under `< 50 MB` (`~23–40 MB`).
- Enforced `contextIsolation: true`, `nodeIntegration: false`, full HTML escaping in `escapeHtml()`, strict HTTPS validation in `fetchCustomFeed()`, and non-wildcard localhost IPC boundaries (`127.0.0.1:17420`) with explicit `HTTP 403` blocking of cross-origin browser requests (`Origin`, `OPTIONS`, `Sec-Fetch-Site: cross-site`).
