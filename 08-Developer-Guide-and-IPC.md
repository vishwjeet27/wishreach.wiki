# 08. Developer Guide & IPC

This document serves as the technical reference for engineers contributing to or extending WishReach. It details project directory structure, IPC channel architecture, security isolation, development workflows, and release builds.

---

## Repository Structure

The WishReach codebase enforces a strict separation between privileged Node.js main processes and unprivileged browser renderer views:

```
wishreach/
├── assets/                  # Application icons, branding, and avatar suites
│   ├── avatars/             # Built-in realistic and artistic avatar PNG assets
│   ├── icon.ico             # Windows executable icon (multi-resolution)
│   └── icon.png             # Application logo raster
├── prompts/                 # Core prompt engineering definitions
├── src/
│   ├── main/                # Privileged Electron Main Process
│   │   ├── main.js          # App lifecycle, window management, CSP enforcement
│   │   ├── preload.cjs      # Hardened contextBridge execution layer
│   │   ├── crypto.js        # DPAPI Windows credential encryption vault
│   │   ├── groq.js          # Groq SDK streaming client
│   │   ├── providers.js     # Multi-provider client (OpenAI, Gemini, Claude, Ollama)
│   │   ├── exportPdf.js     # Headless Chromium print-to-PDF pipeline
│   │   ├── vision.js        # Multimodal OCR image extraction pipeline
│   │   └── store.js         # Local schema validation and file storage
│   ├── renderer/            # Unprivileged UI Layer (ES Modules)
│   │   ├── components/      # UI components (buttons, modals, avatars, toasts)
│   │   ├── css/             # Design tokens, variables, typography, component styles
│   │   ├── js/              # DOM utilities, client router, and reactive state
│   │   ├── pages/           # Application views (Generator, Leads, Signatures, Settings)
│   │   └── index.html       # Single Page Application HTML host
│   └── shared/              # Shared Constants & Types
│       ├── channels.js      # Immutable IPC channel registry
│       └── contentFields.js # Campaign field metadata definitions
├── package.json             # Dependencies, scripts, and build metadata
└── NOTICE                   # Permanent author attribution and legal notices
```

---

## Inter-Process Communication (IPC) Protocol

WishReach prevents hardcoded string errors across process boundaries by declaring every IPC channel inside `src/shared/channels.js` wrapped with `Object.freeze`:

```javascript
// src/shared/channels.js
export const CHANNELS = Object.freeze({
  APP_GET_VERSION: 'app:get-version',
  SETTINGS_GET: 'settings:get',
  SETTINGS_SAVE: 'settings:save',
  SETTINGS_RESET: 'settings:reset',
  AI_GENERATE: 'ai:generate',
  AI_REGENERATE: 'ai:regenerate',
  AI_POLISH: 'ai:polish',
  AI_STREAM_CHUNK: 'ai:stream-chunk',
  AI_STREAM_DONE: 'ai:stream-done',
  AI_EXTRACT_IMAGE: 'ai:extract-image',
  DRAFTS_SAVE: 'drafts:save',
  DRAFTS_LIST: 'drafts:list',
  DRAFTS_EXPORT_CSV: 'drafts:export-csv',
  CAMPAIGN_EXPORT_PDF: 'campaign:export-pdf',
  LEADS_LIST: 'leads:list',
  LEADS_SAVE: 'leads:save',
  LEADS_DELETE: 'leads:delete',
  CLIPBOARD_COPY: 'clipboard:copy',
  DIALOG_PICK_IMAGE: 'dialog:pick-image',
});
```

### Preload Context Bridge Pattern
Direct access to Electron APIs (`require('electron')`, `ipcRenderer`) is blocked in the renderer. The preload script exposes a sanitized, asynchronous API surface under `window.api`:

```javascript
// src/main/preload.cjs
const { contextBridge, ipcRenderer } = require('electron');

contextBridge.exposeInMainWorld('api', {
  app: {
    getVersion: () => ipcRenderer.invoke(CHANNELS.APP_GET_VERSION),
  },
  ai: {
    generate: (payload) => ipcRenderer.invoke(CHANNELS.AI_GENERATE, payload),
    onStreamChunk: (callback) => {
      const listener = (_event, data) => callback(data);
      ipcRenderer.on(CHANNELS.AI_STREAM_CHUNK, listener);
      return () => ipcRenderer.removeListener(CHANNELS.AI_STREAM_CHUNK, listener);
    },
  },
  leads: {
    list: () => ipcRenderer.invoke(CHANNELS.LEADS_LIST),
    save: (lead) => ipcRenderer.invoke(CHANNELS.LEADS_SAVE, lead),
    delete: (id) => ipcRenderer.invoke(CHANNELS.LEADS_DELETE, id),
  },
});
```

---

## Local Data Store Architecture

All user data (leads, templates, settings, sender profiles, and drafts) is persisted locally via `electron-store`. The store path resolves to the OS user data directory:

- **Windows**: `%APPDATA%\WishReach\config.json`
- **Linux**: `~/.config/WishReach/config.json`
- **macOS**: `~/Library/Application Support/WishReach/config.json`

Sensitive API keys are never stored in plain text; they are encrypted via `safeStorage.encryptString()` and decrypted strictly inside the main process when initiating HTTPS requests.

---

## Development & Build Commands

### 1. Install Dependencies
```bash
npm install
```

### 2. Launch Development Environment
Starts Electron with development flags and automatic debugging output:
```bash
npm run dev
```

### 3. Syntax Validation & Automated Checks
Runs syntax analysis on main process files and preload bridges:
```bash
npm test
```

### 4. Build Windows Executables
WishReach uses `electron-builder` to package desktop releases:

- **Unpackaged Directory Build** (Fast local testing without installer compression):
  ```bash
  npm run build
  ```
- **NSIS Single-Executable Installer** (Production installer outputting to `dist/`):
  ```bash
  npm run dist
  ```
