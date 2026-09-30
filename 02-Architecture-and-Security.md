# 02. Architecture & Security

WishReach is engineered according to modern enterprise security specifications. It implements a hardened multi-process architecture with strict process isolation, native hardware-backed credential encryption, and an offline-first data model.

---

## Process Boundaries & Execution Model

WishReach separates user interface rendering from privileged operating system operations using Electron's native multi-process architecture:

```
+----------------------------------------------------------------------------------------------------+
|                                      RENDERER PROCESS (UI Layer)                                   |
|  - Vanilla ES Modules (Zero client-side framework overhead)                                        |
|  - Strict DOM Hyperscript Factory (src/renderer/js/dom.js)                                         |
|  - No Node.js runtime access; no raw require(); no fs/child_process modules                        |
|                                                                                                    |
|                       [ src/renderer/js/api.js (window.wishreach) ]                                |
+--------------------------------------------------|-------------------------------------------------+
                                                   |
                                                   | ContextBridge Whitelist Boundary
                                                   |
+--------------------------------------------------v-------------------------------------------------+
|                                PRELOAD LAYER (src/main/preload.cjs)                                |
|  - Strictly audited channel whitelist (src/shared/channels.js)                                     |
|  - Isolates ipcRenderer from DOM context; exposes strongly typed async methods                     |
+--------------------------------------------------|-------------------------------------------------+
                                                   |
                                                   | ipcRenderer.invoke / ipcMain.handle
                                                   |
+--------------------------------------------------v-------------------------------------------------+
|                                     MAIN PROCESS (Node.js Core)                                    |
|  - Application Lifecycle & Window Management (src/main/main.js)                                   |
|  - IPC Handler Modules (src/main/ipc/*)                                                            |
|  - OS Credential Encryption Vault (src/main/ai/keyVault.js -> Electron safeStorage)                |
|  - Atomic Local Persistence (src/main/store/index.js -> electron-store)                            |
|  - AI Inference Gateway Dispatchers (src/main/ai/client.js)                                        |
+----------------------------------------------------------------------------------------------------+
```

---

## Defense-in-Depth Security Controls

### 1. Hardened Window Security Flags
Every `BrowserWindow` instance is initialized with immutable security properties:

```javascript
webPreferences: {
  preload: path.join(__dirname, 'preload.cjs'),
  contextIsolation: true,
  nodeIntegration: false,
  sandbox: true,
  webSecurity: true,
  allowRunningInsecureContent: false,
}
```

- **`contextIsolation: true`**: Guarantees that internal Electron scripts and preload code run in an isolated JavaScript execution context completely separate from the renderer website DOM.
- **`nodeIntegration: false`**: Completely prevents renderer scripts from executing Node.js primitives or importing system binaries.
- **`sandbox: true`**: Enforces Chromium's OS-level process sandboxing, heavily restricting operating system calls from the rendering engine.

### 2. Strict Content Security Policy (CSP)
Every HTTP response loaded inside the renderer is intercepted and stamped with a strict Content Security Policy header:

```text
default-src 'self';
script-src 'self';
style-src 'self' 'unsafe-inline';
font-src 'self';
img-src 'self' data:;
connect-src 'self';
object-src 'none';
base-uri 'self';
form-action 'none';
frame-ancestors 'none';
```

This policy prevents Cross-Site Scripting (XSS), blocks unauthorized script injection, prohibits outbound network requests from the DOM, and disallows object/iframe embeds.

### 3. Outbound Navigation Defense
External links are intercepted at the window manager level using `setWindowOpenHandler` and `will-navigate`:

- Direct in-app navigation to external websites is blocked.
- URLs are validated against a strict protocol whitelist (`https:`, `http:`, `mailto:`).
- Safe external links are delegated to the user's default system browser via Electron's `shell.openExternal`.

---

## OS DPAPI Hardware-Backed Credential Vault

Unlike standard desktop applications that persist API keys in plaintext configuration files or unencrypted JSON stores, WishReach safeguards all credentials using the native **Windows Data Protection API (DPAPI)** via Electron's `safeStorage` subsystem:

```
[ Plaintext API Key ]
        |
        v Electron safeStorage.encryptString()
[ Windows CryptProtectData API (Hardware / TPM-Backed Key) ]
        |
        v Atomic Disk Write
[ %APPDATA%\WishReach\ai_{provider}.key (Encrypted Binary Ciphertext) ]
```

### Security Properties of the DPAPI Vault
1. **Machine & User Bound**: Decryption keys are derived from the user's Windows login credentials and TPM hardware state. Even if an attacker copies the `.key` file to another computer or user account, it cannot be decrypted.
2. **Exclusion from Backups & Exports**: Exported configuration files (`wishreach-config-*.json`) explicitly omit API keys, preventing accidental credential exposure when migrating settings between workstations.
3. **Transient Memory Footprint**: Plaintext keys are read only during active inference dispatch and are never stored in renderer JavaScript memory.

---

## Offline-First Philosophy & Zero Telemetry

WishReach operates under a strict privacy-first covenant:

- **No Remote Analytics**: There are no Google Analytics, Mixpanel, PostHog, or custom tracking beacons embedded in the codebase.
- **No Remote Database**: All client data, templates, generated campaign drafts, and prospect CRM files are stored locally in `%APPDATA%\WishReach\config.json`.
- **Zero Third-Party Telemetry**: The application initiates network connections exclusively when the user triggers an AI generation, dispatching requests directly to the user's chosen inference endpoint (or keeping inference entirely on the local loopback when using Ollama).
