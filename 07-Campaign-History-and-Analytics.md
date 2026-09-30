# 07. Campaign History & Export

WishReach maintains a local archive of every campaign synthesized and saved by the user. Drafts and multi-piece outreach sequences remain accessible for review, iterative refinement, and multi-format reporting.

---

## Persistent Draft Storage

When an operator synthesizes a sequence, they can save individual pieces or the entire multi-touch campaign. Each record is indexed and saved to local disk:

```
[ Saved Campaign Record ]
  ├── Metadata: id, timestamp, clientName, clientCompany, tone, goal, type
  ├── Primary Body Content: string (single-piece draft)
  └── Multi-Piece Object (allContent):
        ├── Subject Lines (3 variants)
        ├── Opening Hook
        ├── Core Cold Pitch (Email Body)
        ├── LinkedIn InMail
        ├── Follow-up Bump 1
        ├── Follow-up Bump 2
        └── Break-up Closing
```

### Full-Text Client Search
The History interface provides instantaneous local filtering across:
- Target Contact Name
- Target Company / Organization
- Message Strategy Type (Cold InMail, Follow-up, Executive Briefing)

Records are sorted reverse-chronologically with human-readable timestamps and visual status badges.

---

## Interactive Detail & Tabbed Inspection

Clicking any campaign record opens a detailed modal inspector:

- **Tabbed Asset Switching**: If the saved campaign contains multiple outreach touchpoints, the inspector dynamically generates navigation tabs for each asset. Operators can cycle through subject lines, cold emails, and follow-up threads without navigating away.
- **Copy Active Piece**: Copies only the currently active tab's formatted text to the system clipboard for immediate paste into an email client or LinkedIn message window.
- **Open in Generator**: Injects the historical campaign back into the active Generator session, populating client inputs, selected tone, and generated variants for further iterative tweaking or translation.

---

## Enterprise Export Formats

WishReach supports three export pipelines designed for sales operations, leadership reporting, and CRM synchronization:

### 1. UTF-8 BOM CSV Export
Designed for seamless ingestion into Microsoft Excel, Google Sheets, or CRM platforms.
- Includes a leading UTF-8 Byte Order Mark (`\uFEFF`) to prevent character encoding corruption or garbled accents in Microsoft Excel on Windows.
- Columns: `ID`, `Client Name`, `Company`, `Type`, `Tone`, `Goal`, `Saved At`, `Content`.

### 2. Full Structured JSON Export
Exports the complete raw database schema as a structured `.json` document.
- Ideal for custom engineering scripts, local backups, or migrating campaign intelligence into internal data warehouses.

### 3. Executive PDF Dossier Generation
Generates a branded, publication-ready PDF brief directly via Electron's headless Chromium print engine:
- Includes company header, target client name, campaign objectives, tone parameters, and clean typography blocks for each message sequence.
- Saves directly to the user's local filesystem via native OS save dialogs without contacting external cloud conversion APIs.
