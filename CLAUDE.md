# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Cetus is a browser extension (Chrome and Firefox) for hacking WebAssembly games via binary instrumentation. It intercepts WASM module instantiation, instruments the binary with watchpoint callbacks using [WAIL](https://github.com/Qwokka/wail), and provides a DevTools panel UI for memory search, watchpoints, code patching, and disassembly.

## Build & Installation

No build step required — the extension runs directly from source.

**Install as developer extension:**
- Chrome: Load unpacked from the repo root via `chrome://extensions`
- Firefox: Load temporary add-on via `about:debugging`

**Clone with submodules** (required for WAIL):
```
git clone --recursive https://github.com/Qwokka/Cetus
```

## Running Tests

Tests use Puppeteer via a separate CI test repository:
```bash
git clone --recursive https://github.com/Qwokka/CetusCITests
cd CetusCITests && npm i
node index.js -d ../Cetus/
```

CI runs on push to `master` only (see [.github/workflows/CI.yml](.github/workflows/CI.yml)).

## Architecture

### Message Flow

```
Web page (CustomEvent: cetusMsgIn)
  → content/content.js  (content script bridge)
  → extension/background.js  (background page, holds state)
  → extension/view.js  (DevTools panel UI)
```

Replies flow back via `cetusMsgOut` events and `chrome.runtime` messaging.

### Key Components

- **[content/init.js](content/init.js)** — Hooks `WebAssembly.instantiate()` and `WebAssembly.Instance` to intercept WASM modules before they run. Applies saved patches and injects watchpoint callbacks via WAIL. This runs injected into the page context (not the extension context).

- **[content/cetus.js](content/cetus.js)** — `CetusInstanceContainer` manages multiple `Cetus` instances per page. Each `Cetus` instance wraps one WASM module and handles memory searching, watchpoints (up to 10 concurrent), freeze logic, symbol tracking, and stack trace capture.

- **[extension/background.js](extension/background.js)** — Background page; holds `WASMInstance` objects that mirror content-side state. Routes messages between UI and content scripts. Manages saved patches loaded from `chrome.storage`.

- **[extension/view.js](extension/view.js)** — All DevTools panel and popup UI logic. Reads/writes `WASMInstance.instanceData` which tracks search forms, bookmarks, watchpoints, symbols, patches, speed hack settings, and memory viewer state.

- **[extension/extension.js](extension/extension.js)** — Connects the popup/devtools HTML to the background page; handles patch import/export.

- **[extension/libs/](extension/libs/)** — Bundled WASM tools: `disassembler.js`, `assembler.js`, `patch.js`, `navigation.js`. These are large generated files — prefer not to hand-edit them.

### Script Injection Order (manifest.json)

At `document_start` into the content script context:
1. `shared/contentutils.js` — loads saved options
2. `content/content.js` — sets up message bridges

Then injected into the **page context** (to access `WebAssembly`):
1. `shared/utils.js`
2. `shared/wail.min.js`
3. `content/thirdparty/stacktrace/stacktrace.min.js`
4. `content/cetus.js`
5. `content/init.js`

### Storage

`chrome.storage.local` keys:
- `savedOptions` — `{ logLevel, enableWatchpoints, wpCount }`
- `savedPatches` — array of patch objects with URL matching patterns

Per-instance state lives in `WASMInstance.instanceData` in memory (not persisted across page reloads).

### Watchpoint Implementation

Watchpoints work by re-instrumenting the WASM binary via WAIL to inject JS callbacks on memory reads/writes. The `enableWatchpoints` option is a bitmask (`ENABLE_WP_READ | ENABLE_WP_WRITE | ENABLE_WP_FREEZE`). Maximum 10 concurrent watchpoints per instance.
