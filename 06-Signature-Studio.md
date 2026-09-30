# 06. Signature Studio

The Signature Studio in WishReach is an enterprise HTML email signature design environment. It generates client-safe, table-based email signatures engineered for cross-client compatibility across Microsoft Outlook, Gmail, Apple Mail, and mobile mail applications.

---

## Architectural Principles of Email Signatures

Modern desktop and web email clients (notably Microsoft Outlook on Windows and macOS) utilize disparate rendering engines, ranging from WebKit and Chromium to Microsoft Word's HTML engine. Modern CSS flexbox, grid, and external stylesheet links are routinely stripped or broken by email software.

To ensure visual consistency, WishReach generates HTML signatures conforming to strict criteria:
- **Table-Based Architecture**: Nested `<table>`, `<tr>`, and `<td>` elements with explicit padding and alignment.
- **Inline Styling**: Zero external stylesheets or `<style>` blocks; all fonts, line heights, colors, and borders are specified via inline `style=""` attributes.
- **System Typography Stacks**: Cross-platform fallback fonts (`-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif`) to ensure instant rendering without web font download delays or privacy blocks.
- **Strict HTML Sanitization**: Attribute values and personal fields are sanitized to prevent markup injection.

---

## 4 Layout Templates

| Template Name | Structural Layout | Recommended Use Case |
| :--- | :--- | :--- |
| **Executive Dual-Column** | Left column hosts avatar or corporate emblem; right column hosts title, company, vertical accent rule, and a rounded meeting booking button. | C-suite executives, Account Executives, and sales leaders seeking maximum brand authority. |
| **Minimalist Clean** | Vertical accent rule on the left with clean horizontal typographic hierarchy; eliminates heavy imagery. | Technical founders, software engineers, and consultants who prioritize fast loading and high readability. |
| **Compact Cold Outreach** | Single to double line footprint with subtle double-dash prefix (`--`) and inline separator dots. | Cold outreach sequences where an oversized graphic signature distracts from the core inquiry. |
| **Brand Card & Banner** | Horizontal top accent bar, full-width brand emblem, structured contact metadata, and full legal disclosure block. | Corporate communications, legal practices, and formal enterprise proposals. |

---

## Color Systems & Customization Options

### Accent Color Palette
Operators can select from six curated accent tones designed to maintain WCAG contrast ratios across both light and dark client reading themes:
- **Indigo** (`#4f46e5`) - Professional technology default
- **Emerald** (`#059669`) - Growth, finance, and sustainability
- **Royal Blue** (`#1d4ed8`) - Corporate enterprise and legal
- **Amber Gold** (`#d97706`) - Premium consultancy and creative
- **Crimson** (`#e11d48`) - High-impact, venture, and recruitment
- **Monochrome** (`#18181b`) - Editorial, high-fashion, and architecture

### Modular Contact & Profile Fields
- **Personal Details**: Full name, operational designation, department.
- **Corporate Metadata**: Company name, website URL, corporate phone number, direct email.
- **Visual Assets**: Avatar photograph or corporate logo image (hosted or local).
- **Calendar Booking CTA**: Custom button label and meeting scheduling URL (e.g., Cal.com, Calendly).
- **Social Connectivity**: LinkedIn, Twitter/X, and GitHub profiles.
- **Legal Compliance**: Configurable confidentiality disclosure or compliance notice.

---

## Live Preview & Multi-Format Clipboard Export

The right-hand pane provides an interactive preview environment simulating recipient mailboxes:

### Light & Dark Client Simulation
A toggle switch allows operators to preview signature rendering against both `#ffffff` (standard light inboxes) and `#1e293b` (dark mode mail clients), ensuring logo visibility and contrast integrity.

### Dual-Stream Clipboard Injection (`ClipboardItem`)
When copying signatures, WishReach utilizes the browser's asynchronous Clipboard API to write a multi-MIME payload:

```javascript
const item = new ClipboardItem({
  'text/html': new Blob([rawHtml], { type: 'text/html' }),
  'text/plain': new Blob([plainText], { type: 'text/plain' }),
});
await navigator.clipboard.write([item]);
```

- **Rich Text Copy (`Copy for Gmail / Outlook`)**: Pushes formatted DOM nodes into the OS clipboard. Pasting directly into Gmail's **Settings > Signature** or Outlook's **Signatures** dialog renders the visual table seamlessly without displaying code.
- **Copy HTML Source**: Places raw table HTML onto the clipboard for marketing automation platforms (HubSpot, SendGrid, Lemlist) or email template editors.
- **One-Click Persona Sync**: Directly writes the signature into the Primary Profile or any configured Team Persona in Settings.
