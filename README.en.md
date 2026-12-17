# TreeNote

**[中文](README.md)** · English | [中文](README.md)

<img src="docs/icon.png" width="92" align="right" alt="TreeNote icon">

> TreeNote — the next shape of outline notes: your points arrange themselves into a hierarchy.

A force-directed **tidy-tree card wall** for notes. Break a thought into cards; the parent/child relationships can lay themselves out as a clean, layered tree diagram — same-depth nodes share a level, parents centred over their children. Drag any node anywhere and it stays there; press **one-click tidy** to snap the whole wall back into the standard tree.

Name as many boards as you like and open any of them from the home screen.

![settled](docs/settled.png)

## A wall that is yours

A tool is worth what it remembers about you. The desktop build is a wall with **memory**: your boards, your card colours, your theme choice, which boards you actually use, and where you left off — all of it stays on your own machine.

| Your mark | How | Where it lives |
|---|---|---|
| **Card colours** | Hover a card → the colour dot → six presets (amber / rose / sky / mint / violet / lime), or "default" to clear it | Saved with the board, contrast-tuned per theme |
| **Theme follows the system** | `⌘⇧L` cycles: dark → paper-light → **follow system** (flip macOS appearance and the canvas follows live) | The desktop remembers which state you chose |
| **Starred boards (☆ → ★)** | Click the star in a library card's corner: your everyday boards float to the top instead of being buried under whatever you edited last | The desktop remembers which boards you starred |
| **Where you stopped** | Quit and relaunch: you land straight back on the same board, at the same pan and zoom | `session.json`, local to your machine |
| **Export / import** | `⌘/Ctrl+E` or the "导出 PDF" button exports a PDF; the `▾` beside it also exports **PNG images** and **JSON** (the whole board as data); "导入 .json" in the library brings a board you tried on the web into the desktop | Desktop shows a save dialog, the web edition downloads — carry or back up a board, always as a new copy |

**The web edition is deliberately forgetful** — reload or close the tab and everything is gone: <https://franky100-pig.github.io/TreeNote/> is a **fitting room**, not your study. If it feels right, install it on your own computer; that copy is the one that starts **remembering you**.

> In one line: **the web edition helps you decide in 30 seconds whether to download; the desktop app is the one you keep.** The web build writes no localStorage, uploads nothing — what you type never leaves that tab.

## What's new in v0.11.0

Carry the fitting room into your study — and find things in a big map:

- **JSON export / import**: the toolbar's "导出 PDF ▾" menu gains "导出 JSON", and the library gains "导入 .json" — export a board you liked on the web edition, import it on the desktop and it is yours (always a new board, never overwriting; colours, fold state and tidy state travel with it)
- **PNG export**: "导出 PNG 图片" in the same ▾ menu renders the same 300 DPI canvas losslessly — friendlier for WeChat or slides than a PDF
- **Outline shortcuts**: with a card selected, `Enter` adds a sibling, `Tab` a child, `Shift+Tab` outdents to the grandparent — the Workflowy / 幕布 muscle memory
- **In-canvas find**: `⌘/Ctrl+F` searches titles and notes, rings every match, `Enter` walks them and centres each card — unfolding any folded ancestor on the way
- **Fix**: a free-placement desktop board used to reopen re-tidied because the `tidy` flag never reached the file; now it persists
- **Tests**: unit 74 → 77 (export-format / import-sanitising tests), 13 smoke layers extended (`tidySaved`, `pngOk` / `jsonOk`, `outlineOk`, `findOk`, import round trip)

## What's new in v0.10.0

Big-board usability plus slip protection:

- **Fold / unfold a subtree**: a `▾N` badge appears at a card's bottom-right; one click tucks the whole branch away, and in tidy mode its siblings close the gap. The folded state is saved with the board, and PDF export only draws what is visible
- **Undo / redo**: `⌘/Ctrl+Z` / `⇧⌘Z`, covering drags, re-parenting, colour changes, creates and deletes; a delete also raises an "已删除 · 撤销" toast
- **Side editor**: double-click a card (or press ✎) to open a docked panel on the right — title and body get room to breathe, and the card updates live as you type (`Esc` finishes)
- **Library search + sort**: filter by name and order by recent / name / card count; favourites still float first
- **Window frame memory**: the desktop remembers its size and position (validated against the current displays so it never reopens off-screen)
- **Tests**: unit 73 → 74 (new fold-layout test), 13 smoke layers with new `historyOk` / `foldOk` assertions

## What's new in v0.9.2

First-run guidance and feedback, with the brand unified as TreeNote:

- **The guide opens itself on first run**: the very first launch (empty vault) pops the guide once, instead of dropping a new user onto a sample tree with no explanation
- **Persistent "web saves nothing" strip**: a thin bar at the bottom spells out that a reload forgets everything and points to the desktop build (dismissable for the session only)
- **Empty-canvas hint**: a freshly created blank board shows "double-click to add · hover ＋ for a child · T to tidy", then fades on the first action
- **Desktop "已保存" pulse**: a quiet "saved" confirmation after each auto-save lands
- **Web export toast**: the web edition now confirms "已下载 PDF" instead of downloading silently
- **Brand unified as TreeNote**: tab title, window title, home header and toolbar brand all read TreeNote (the package/binary stays `cardwall` for stability)

## What's new in v0.9.1

Take the wall with you:

- **Export PDF**: a new top-bar "Export PDF" button (shortcut `⌘/Ctrl+E`). It renders the current wall to a PDF — card colours, edges and both Chinese and English titles/notes kept pixel-faithful, the entire map scaled to fit one A4 page; desktop pops a save dialog for the location, the web edition downloads it directly in the browser
- **Tests**: unit tests 53 → 73 (added the PDF writer, export geometry, and web-edition download boundary tests); smoke 12 → 13 layers (new export-check that really runs the canvas → JPEG → PDF pipeline end to end)

## What's new in v0.9.0

The personal-edition trio, plus a round of boundary hardening:

- **Card colours**: six presets, applied from the hover bar; the colour is part of the card data and travels with the board
- **Theme follows the system**: the cycle went from two states to three, and the third tracks the OS live
- **Star boards in the library**: the ☆ in a card's corner turns into a filled ★, and starred boards float to the top without disturbing the recency order
- **Tests**: unit tests 35 → 53 (colour-whitelist boundaries, first-paint theme resolution, pinning boundaries, a two-sided sanitiser lockstep contract); 12 smoke layers green, now covering the pin through its real click path

## Home: named boards

Press `H`, or click **Home** in the top bar (right next to one-click tidy). Name a board as you create it, switch whenever you want; deleted boards go to the system trash, so a misclick is undoable. **A newly created board opens with one blank, unnamed card in the middle**, ready to type into.

![home](docs/home.png)

## Download

[GitHub Releases](https://github.com/Franky100-pig/TreeNote/releases/latest) ships (currently **v0.11.0**):

- **macOS** (arm64) dmg — not code-signed, so the first launch needs **right-click → Open**, or run `xattr -dr com.apple.quarantine /Applications/cardwall.app`
- **Windows** (x64) installer (`.exe`, assisted, no admin needed) + a portable `.zip`

The desktop build **remembers the last-edited board and the camera it was viewed at**, so relaunching drops you straight back in — and, as of v0.9.0, it also remembers your card colours, your theme choice and which boards you starred. Boards and camera live on the machine (`~/Library/Application Support/cardwall/vault/` on macOS, `%APPDATA%\cardwall\vault\` on Windows) and uninstalling never touches them.

## Web edition & phones

**Don't want to install anything? Try it in a browser: <https://franky100-pig.github.io/TreeNote/>**

Same app, same renderer — but **the web edition remembers nothing**: reload or close the tab and every board, card, and camera position is gone (data lives only in that tab's memory; nothing is uploaded, nothing is written to localStorage). To keep your work, download the desktop app.

### Install it on your phone (PWA)

The web edition is an installable **PWA**: once installed you get a home-screen icon, a **standalone window** (no browser chrome), and it **works offline** (the app shell is cached):

- **Android** (Chrome): open the site → ⋮ menu → **"Install app" / "Add to Home screen"**
- **iPhone / iPad** (Safari): open the site → Share → **"Add to Home Screen"** (iOS has no install prompt; it launches standalone afterwards)
- HarmonyOS browsers are not supported yet — later

Note: the installed PWA is still the **web-edition contract** — it remembers nothing. Swipe it away from the recents and you get a fresh sample board. To keep your work, download the desktop app.

Phones get a dedicated pass:

- **One finger** = a mouse: drag cards, drag empty space to pan, tap to select and float the action bar
- **Pinch with two fingers** = zoom (anchored at the pinch midpoint); **drag two fingers** = pan
- No page scroll, bounce, or double-tap zoom under the canvas; Guidance becomes a **bottom sheet** and the library is single-column
- Every visit opens a fresh sample board — edit freely, it forgets on reload

![pwa-mobile](docs/pwa-mobile.png)

## Controls

| Action | Gesture |
|---|---|
| **Guidance** | Click **Guidance** at the top-right: a floating panel dims and **blurs + locks** the board behind it, listing every gesture and offering **Home / New board / Toggle theme**. `Esc` or ✕ closes it |
| Home / open another board | `H`, or click **Home** in the top bar (also available inside Guidance); click any card to open |
| Rename the current board | Click the board name in Guidance's "Current board" section (or "rename" on a home card) |
| Edit a card | Hover it → click ✎ on the action bar, **or just double-click** (Escape cancels, Enter commits) |
| **Card colour** | Hover it → click the **colour dot** on the action bar: six presets (amber / rose / sky / mint / violet / lime), "default" clears it. Colours are saved with the board and tuned per theme for contrast |
| **New child node** | Hover it → click ＋: a child card fans out **below-right** of this card (never on top of the parent) and opens straight into edit mode |
| Delete a card | Hover it → click ✕ (or select and press Delete / Backspace) |
| New card | Double-click empty canvas (attaches to the nearest card within 320px, otherwise it becomes a root) |
| Re-parent | Drop a card onto another one (dropping onto your own descendant is blocked, to avoid cycles) |
| **One-click tidy** | Click the "一键整洁" button or press `T`: re-flow the **whole wall into the standard tree**. The button dips on press and shows "整理中…" while it works |
| **Free drag** | Drag any node where you like — it **stays where you drop it** (no snap-back) and the wall becomes free-placed; while dragging, the node and its subtree follow the cursor, everything else holds |
| Pan / zoom | Drag empty canvas / scroll wheel (anchored at the cursor, 0.2–2.5); **touch: pinch with two fingers to zoom, drag two fingers to pan** |
| Debug overlay | `F3` or `Cmd+Shift+D`: fps, card count, sim time, scale, peak speed, mechanical energy, tree target, velocity vectors |
| Toggle theme | `Cmd/Ctrl+Shift+L`: black canvas ⇄ paper-light ⇄ **follow system** (auto tracks macOS light/dark live); the mode is remembered (desktop only — the web edition forgets on reload) |
| **Star a board** | Click the **☆** in a library card's top-right corner: it becomes a filled **★** and the board floats to the top of the list regardless of recency (desktop only) |

The **Guidance** panel floats above the canvas while blurring and locking the board behind it:

![guidance](docs/guidance.png)

Hovering a card floats an action bar out of its top-right corner (✎ / ＋ / ✕) and temporarily **freezes** that card (it stops being integrated) so the bar can't slide away while you float around and your click can't miss. Editing pauses the physics world; committing resumes it.

## Physics: tidy tree, not rope

Every card has a **deterministic tree target** (tidy-tree / Reingold–Tilford style, leaf-packing):

- **Same level, same row**: nodes at the same depth share a horizontal line (parent above, child below, `levelGap` apart)
- **Parent centred over children**: a parent sits at the midpoint of its outermost children
- **No subtree overlap**: leaves are packed left-to-right along a shared cursor at `nodeGap` spacing

But the spring is **off by default**: since v0.6 the wall starts in **free placement** — every card sits where you left it and nothing tugs on its neighbour, and a drop never snaps back. The spring only engages when you press **one-click tidy** (or when you first open a board), easing the whole wall into the standard tree.

When engaged, every card is pulled to its target by a **critically damped spring** (`k = 40`, critical damping `2√k ≈ 12.6`) — it eases onto the target in ~0.6 s with no overshoot, and **never translates a whole branch rigidly**: each card arrives on its own depending on its distance, and the whole tree just resolves into one clean diagram.

The layout is **deterministic**: the same structure always packs into the same diagram — no randomness. At rest in tidy mode the wall is one tidy tree; at rest in free mode each card is frozen in place, untugged.

### Free drag feels

- **Drag any node**: it stays exactly where you drop it, and the wall becomes free-placed — no snap-back to the tree, no rigid translation of the whole board.
- **Drag carries the subtree**: in either mode, the card you grab brings its **whole subtree** along, following the cursor; everything else stays put and is not tugged.
- **Dragging a root while tidy**: if the board is currently tidy (just opened or just tidied), dragging the root re-anchors the whole tree on the root in your hand; dragging a child makes its subtree follow while the rest only **leans `childLean = 0.12`** toward the hand (the root moves only ~12%). The moment you let go, the wall switches back to free mode.

**Where does it stop?** The card you dragged **stays where you let go**, and so does everything else — the wall is now free-placed and no longer auto-arranges. To re-flow the whole wall into the standard tree, press **one-click tidy** (button or `T`).

### Key parameters (`CONFIG` in `renderer/physics.js`)

| Parameter | Value | Meaning |
|---|---|---|
| `dt` / `k` / `maxSpeed` | 1/60 s / 40 / 3000 | Fixed step, spring stiffness toward the tree target, speed clamp |
| `nodeGap` / `levelGap` / `rootGap` | 300 / 220 / 360 px | Leaf spacing / vertical level spacing / gap between separate root trees |
| `childLean` | 0.12 | Fraction the rest of the tree leans toward the hand when a child is dragged (root moves ~12%) |
| `repulsion` / `repulsionCutoff` | 22000 / 520 px | Soft anti-overlap guard, applied **only while dragging** (`a = repulsion / d`) |
| `wakeRadius` / `wakeStrength` | 520 / 0.4 | Drag wake: the moving card pushes neighbours aside by distance |
| `driftImpulse` / `driftChance` | 3 px/s / 0.0002 | A very faint, reproducible Brownian "breath" at rest (occasionally wakes a card for one ripple) |
| `sleepSpeed` / `sleepForce` / `sleepSteps` | 0.6 px/s / 30 px/s² / 60 steps | Sleep criteria: slow enough, weak enough net force, for long enough → stop integrating |

In tidy mode a card sits exactly on its tree target (the spring is zero and no other force acts), so the wall is a **fixed picture**, not a pile of cards that jitters forever; and because repulsion only acts during a drag, a quiet card's net force falls below the sleep threshold and it truly goes to sleep. In free mode the same holds — cards simply hold where you left them, untugged.

### The top bar keeps just three buttons

Since v0.7 the top bar does less on purpose: only **one-click tidy**, **Home**, and a **Guidance** button at the far right. The board name, the hint text and the theme toggle all moved into the **Guidance** panel — pressing it floats above the canvas, **blurs and locks the board behind it**, and only `Esc` / ✕ / an in-panel action dismisses it. The canvas stays clean, the main action stays one click away, and going home no longer needs a detour through the panel.

**Every node belongs to the tree**: there is no "pin" exception anymore, so one-click tidy re-flows every card; in free mode each card simply holds where you left it.

### Layouts settle down

Auto-layout is deterministic, not a random initial guess. Quiet cards **fall asleep** after 60 quiet steps: integration stops and the position freezes bit for bit, until some force genuinely exceeds the threshold and wakes it. So a settled layout is a fixed wall, not a pile of cards that jitters forever. Drift is only an occasional wake-up that lets one card float once — a ripple, not a continuous tremble.

## Where your data lives

- Default path: `~/Library/Application Support/cardwall/vault/boards/<id>.json` (macOS), one file per board
- The library has **no index file**: the directory *is* the index, and every file carries its own `name`
- Writes are atomic: write `.tmp` first, then rename; the previous version is kept as `.bak`
- Renaming only edits the `name` inside the file (no file move, no id change), so the open board never loses its reference
- Deletes go to the system trash (`shell.trashItem`), so they're recoverable
- A 0.3-era single `vault/board.json` is migrated automatically into a board named 我的第一幅图 ("my first board") — upgrading never loses your wall
- The main process sanitises every board it reads: unknown fields dropped, overlong text truncated, duplicate ids and dangling / self-referencing parents rejected
- `CARDWALL_VAULT_DIR=/tmp/xxx` overrides the location for debugging

## Development

```bash
npm install
npm start          # normal launch
npm test           # unit tests 53: physics (14) + web storage bridge (22) + theme first-paint (10) + PWA contract (7)
npm run smoke      # twelve-layer self-check: render / camera / debug / theme / interaction / editor / toolbar / guidance / persist / home / load / camera-restore
npm run dist       # package the macOS dmg → dist/cardwall-<version>-arm64.dmg
npm run dist:win   # package the Windows installer + zip (nsis; use CI when no local wine)
npm run build:web  # generate the web edition into web/ (same renderer + in-memory bridge + PWA assets)
```

Deploying the web edition (GitHub Pages; `web/` IS the site, no build dependencies):

```bash
npm run build:web
git subtree push --prefix web origin gh-pages
```

`npm run smoke` opens a hidden window, drives the real listeners with synthetic events, and only exits 0 if every layer passes.

⚠️ **Service worker maintenance rule**: whenever you change any file listed in `ASSETS` inside `pwa/service-worker.js`, bump the `CACHE` version (`cardwall-vN`) in the same commit. The activate handler deletes every other cache key, so the version bump is the only lever that pushes an update to phones that already installed the PWA.

Behind a mainland-China network, build with mirrors (a direct electron zip download otherwise times out):

```bash
ELECTRON_MIRROR="https://npmmirror.com/mirrors/electron/" \
ELECTRON_BUILDER_BINARIES_MIRROR="https://npmmirror.com/mirrors/electron-builder-binaries/" \
npm run dist
```

### Layout of the code

```
main.js                 Electron main process: window, library IPC, atomic vault writes, session.json, twelve-layer smoke assertions
preload.js              contextBridge: listBoards / createBoard / openBoard / saveBoard / renameBoard / deleteBoard / loadSession / saveSession
renderer/web-bridge.js  Web-edition storage: an in-memory twin of the same window.cardwall API (stands down under Electron; nothing survives a reload)
renderer/pwa-register.js Registers the service worker (web edition only; the Electron platform guard returns early)
pwa/manifest.json       PWA manifest: standalone display, relative start_url/scope, maskable icons included
pwa/service-worker.js   Offline shell cache: network-first navigations + stale-while-revalidate assets; caches the shell only, never data
pwa/icons/              PWA icons (192/512 + maskable + 180px apple-touch), generated from build/icon.png by scripts/gen-pwa-icons.py
.github/workflows/windows.yml  Windows packaging CI: workflow_dispatch with a tag → nsis + zip → uploaded to the release
scripts/build-web.sh    Generates the web edition into web/ (copies index.html / styles.css / renderer, injects the favicon + PWA links)
scripts/gen-pwa-icons.py Deterministically generates the PWA icon set from build/icon.png
index.html styles.css    Shell, theme tokens, card / edge / debug-panel styles
renderer/theme-boot.js  Applies the saved theme on the first frame (no light-mode flash; skipped on the web, which stores nothing)
renderer/physics.js     Tidy-tree layout + critically damped spring integrator (UMD, shared by Node tests and the browser)
renderer/app.js         World container, edge geometry, fixed-step loop, camera, editing, persistence wiring, desktop session restore
renderer/interaction.js Pan / cursor-anchored zoom / dragging / re-parenting / two-finger pinch
renderer/debug.js       F3 overlay
renderer/sample.js      The sample tree shown on first launch
build/icon.svg          Icon source; build/icon.icns is rasterised from it
test/physics.test.mjs   14 unit tests
test/web-bridge.test.mjs 22 unit tests (memory-less contract, colour whitelist boundaries, two-sided lockstep, pinning boundaries)
test/theme-boot.test.mjs 10 unit tests (first-paint theme resolution: whitelist / auto / web keeps nothing / storage failures)
test/pwa.test.mjs       7 unit tests (manifest / service-worker hardening / build-injection contract)
```

Every colour comes from the semantic tokens at the top of `styles.css` (`--bg` / `--surface` / `--ink` / `--edge` …), so one token block *is* a theme: `:root` is the default dark (pure black canvas) and `[data-theme="light"]` overrides the same tokens for the paper-light look. To add a third theme, copy a token block and teach `applyTheme` one more name — no component styles need to change.

## License

MIT
