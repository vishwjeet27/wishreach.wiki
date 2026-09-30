# Welcome to the WishReach Documentation

WishReach is an enterprise-grade desktop platform engineered for business development representatives (BDRs), sales development teams (SDRs), enterprise founders, and digital agencies. The platform automates and streamlines the generation of personalized, high-converting cold outreach campaigns across email and LinkedIn.

Operating on an offline-first architecture with native OS-level credential encryption, WishReach ensures that all proprietary sales playbooks, client records, and API credentials remain strictly confined to the host workstation without external telemetry or data tracking.

---

## Documentation Chapters

The documentation is organized chronologically to guide users and engineers from initial setup through production deployment and architectural extension:

| Chapter | Title | Primary Topics |
| :--- | :--- | :--- |
| **01** | [Getting Started](01-Getting-Started) | System prerequisites, installation, initial onboarding, and workstation verification. |
| **02** | [Architecture & Security](02-Architecture-and-Security) | Process isolation, sandbox security, Content Security Policy, and DPAPI key storage. |
| **03** | [Multi-Provider AI Setup](03-Multi-Provider-AI-Setup) | Configuration for Groq, OpenAI, Gemini, Claude, and local offline Ollama models. |
| **04** | [Campaign Generation & Vision OCR](04-Campaign-Generation-and-Vision-OCR) | 8 sequence strategy angles, multimodal screenshot extraction, and real-time text polishing. |
| **05** | [Prospect CRM & Sender Profiles](05-Prospect-CRM-and-Sender-Profiles) | Local pipeline tracking, multi-sender personas, profile switching, and avatar suites. |
| **06** | [Signature Studio](06-Signature-Studio) | 4 responsive table-based email layouts, rich-text clipboard transfer, and HTML sanitization. |
| **07** | [Campaign History & Export](07-Campaign-History-and-Analytics) | Persistent campaign archives, Excel-compatible CSV pipelines, and headless PDF dossier generation. |
| **08** | [Developer Guide & IPC](08-Developer-Guide-and-IPC) | Coding standards, IPC protocol reference, test automation, and Windows NSIS packaging. |
| **09** | [Legal Attribution & Licensing](09-Legal-Attribution-and-Licensing) | GNU AGPL-3.0 compliance, Section 7 preservation clauses, and author moral rights. |

---

## Core System Architecture

WishReach implements Electron's production process separation model with hardened security defaults:

- **Renderer Process**: Zero client-side frontend framework overhead. Built entirely with Vanilla ECMAScript modules and a lightweight DOM hyperscript engine.
- **Preload Boundary**: A strictly audited ContextBridge layer exposing a single, hardened `window.wishreach` interface. Node.js integration is permanently disabled in page scripts.
- **Main Process**: Node.js runtime managing secure OS interactions, local atomic persistence (`electron-store`), and credential encryption via Windows Data Protection API (DPAPI).

```
[ Renderer UI (Vanilla ES Modules) ]
               |
               v (window.wishreach ContextBridge)
[ Preload Script (src/main/preload.cjs) ]
               |
               v (ipcRenderer.invoke / ipcMain.handle)
[ Main Process (Node.js + DPAPI + Local Store) ]
```

---

## Original Authorship & Open Source Governance

WishReach is free and open-source software conceived, architected, and maintained by **Vishwjeet Singh Vilkhu**.

The software is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. Under Section 7 of the license, all downstream forks, redistributions, and user interfaces must preserve the original author credit and accompanying `NOTICE` file.
