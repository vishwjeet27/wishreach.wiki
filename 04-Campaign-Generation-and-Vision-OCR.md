# 04. Campaign Generation & Vision OCR

The Generation Workbench is the primary campaign synthesis center in WishReach. It integrates multimodal vision intelligence, 8 psychological outreach angles, and granular real-time text polishing.

---

## Multimodal Screenshot Intelligence & OCR

Manual data entry from LinkedIn profiles, job board descriptions, and company websites is time-consuming and error-prone. WishReach features a multimodal vision extractor that converts raw visual captures into structured prospect entities:

```
[ Screenshot Image (Clipboard Paste / Drop / File Selection) ]
                             |
                             v
[ Preload Buffer Conversion (Base64 Data URI) ]
                             |
                             v ipcRenderer.invoke('ai:extract-image', payload)
[ Vision AI Provider (OpenAI GPT-4o / Gemini 1.5 Flash / Groq Vision) ]
                             |
                             v Structured JSON Output Schema
{
  "clientName": "Dr. Snehal Badjate",
  "clientCompany": "Sonoclinic Diagnostic Center",
  "clientRole": "Director & Chief Radiologist",
  "clientIndustry": "Healthcare Diagnostics",
  "clientNeeds": "AI-assisted radiology reporting and workflow automation"
}
                             |
                             v
[ Form Auto-Population (Generator Workbench) ]
```

### Supported Screenshot Formats & Input Methods
- **Clipboard Paste (`Ctrl+V`)**: Take a screenshot using Windows Snipping Tool (`Win + Shift + S`) and press `Ctrl+V` anywhere on the Generator view.
- **Drag-and-Drop**: Drag PNG, JPG, or WEBP image files directly onto the screenshot drop zone.
- **File Picker**: Click **Upload Screenshot** to select an image from the local filesystem.

### Vision Provider Selection & Fallback
The platform automatically selects the active vision-capable model:
1. If Google Gemini or OpenAI is configured, their native multimodal endpoints are prioritized.
2. If only Groq is configured, vision-capable multimodal endpoints are utilized.
3. If no vision provider is configured, the user receives an alert prompting them to save an API key for a vision-capable provider in Settings.

---

## 8 Outreach Strategy Angles

WishReach synthesizes complete outreach sequences structured across 8 distinct communication angles:

| Angle | Target Objective | Tone & Psychological Mechanism |
| :--- | :--- | :--- |
| **1. Pain-Point Agitation** | Cold Initial Touch | Pinpoints a specific operational bottleneck and introduces targeted relief. |
| **2. Metrics & ROI Focus** | Executive Touch | Quantifies revenue uplift, time savings, or operational efficiency gains. |
| **3. Social Proof & Case Study**| Credibility Building | Cites anonymized or relevant industry success metrics and outcomes. |
| **4. Direct & Casual** | Peer-to-Peer Touch | Low-pressure, conversational inquiry designed for quick mobile responses. |
| **5. Value Drop** | Nurture Touch | Shares an insightful framework, market audit, or complimentary audit asset. |
| **6. Follow-up 1 (Soft Bump)** | Thread Continuation | Concise reminder referencing the initial value proposition. |
| **7. Follow-up 2 (New Value)** | Re-engagement | Introduces a fresh angle or alternative solution capability. |
| **8. Break-up Email** | Pipeline Closure | Professional closing inquiry designed to elicit a definitive binary response. |

---

## Real-Time Polishing & Regeneration

Generated campaign elements can be refined dynamically without rerunning the entire sequence:

### Single-Field Regeneration
Click the **Regenerate** button on any individual field (e.g., Subject Line or Opening Hook) to generate 3 alternative formulations without altering the rest of your campaign.

### One-Click Polish Actions
Highlight any section of generated text or use the quick polish toolbar to execute targeted contextual rewrites:

- **Make Conversational**: Lowers formal stiffness; injects natural spoken cadence.
- **Shorten by 30%**: Trims word count while preserving core value propositions.
- **Strengthen CTA**: Transforms passive requests into compelling, low-friction scheduling inquiries.
- **Add Urgency**: Injects timely market catalysts or limited-capacity framing.
- **Corporate Formal**: Elevates vocabulary for enterprise C-suite recipients.
- **Fix Grammar & Flow**: Eliminates awkward phrasing and enforces impeccable syntax.
