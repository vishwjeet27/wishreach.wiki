# 01. Getting Started

This chapter covers the installation prerequisites, development setup, production installer execution, and initial onboarding workflow for WishReach.

---

## System Requirements

| Specification | Minimum Requirement | Recommended |
| :--- | :--- | :--- |
| **Operating System** | Windows 10 x64 (Build 19041+) | Windows 11 x64 |
| **Node.js Runtime** | Node.js v18.0.0 (LTS) | Node.js v20.x (LTS) |
| **Package Manager** | npm v9.0.0+ | npm v10.x |
| **System Memory** | 4 GB RAM | 8 GB RAM or higher |
| **Disk Space** | 500 MB free storage | 1 GB free storage |
| **Display Resolution**| 1280 x 800 | 1920 x 1080 or higher |

---

## Installation from Source

For software engineers and contributors building WishReach from the official repository:

### 1. Clone the Repository
```bash
git clone https://github.com/vishwjeet27/wishreach.git
cd wishreach
```

### 2. Install Dependencies
Install all production and development dependencies in clean mode:
```bash
npm install
```

### 3. Launch the Application in Development Mode
To start the Electron application with Chromium developer tools enabled:
```bash
npm run dev
```

---

## Production Installer Execution

Pre-compiled Windows executable installers are distributed through the official repository Releases page.

1. Download `WishReach-Setup-1.0.0.exe` from the latest release.
2. Launch the NSIS installer. You may select between:
   - Current user installation (no administrative elevation required)
   - Per-machine installation
3. Specify your destination directory and enable the option to generate a desktop shortcut.
4. Launch WishReach from the Start Menu or desktop shortcut.

---

## Onboarding Wizard Walkthrough

Upon the first launch of WishReach, the application detects the absence of a configured workspace and automatically directs the user to the Onboarding Wizard.

The onboarding process collects foundational enterprise context that is injected into every subsequent AI generation:

```
[ Step 1: Company Profile ] -> [ Step 2: Core Services ] -> [ Step 3: Identity & Persona ] -> [ Step 4: AI Gateway ]
```

### Step 1: Company Profile
- **Company Name**: Official legal or operating entity name.
- **Website URL**: Primary domain used for contextual research and anchor links.
- **Corporate Email**: Domain email used for return correspondence.
- **Contact Number**: Optional corporate phone number.
- **Corporate Logo**: Upload a PNG, JPG, or SVG logo (under 2 MB) that will be embedded into email signatures and campaign dossiers.

### Step 2: Core Services & Value Propositions
- Enter a newline-separated inventory of the core services, technical capabilities, or software products your company offers.
- This information enables the AI inference engine to automatically match prospect pain points with your exact corporate solutions.

### Step 3: Identity & Sender Persona
- **Full Name**: Sender name used in email sign-offs and LinkedIn messages.
- **Job Title**: Professional designation (e.g., *Head of Business Development*, *Founding Account Executive*).
- **LinkedIn Profile**: Public profile URL for social outreach integration.
- **Avatar Selection**: Choose from the built-in *Default Realistic Avatars* suite, *Artistic Avatars* suite, or upload a custom corporate headshot.

### Step 4: AI Provider Connection
- Connect your primary AI inference provider (default: Groq).
- Keys are tested live with an authenticated handshake before onboarding concludes.
- All credentials are immediately encrypted using Windows DPAPI and stored locally.

Once completed, the onboarding state flag is committed to `%APPDATA%\WishReach\config.json`, and the user is redirected to the main dashboard workbench.
