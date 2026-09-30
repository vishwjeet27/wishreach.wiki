# 05. Prospect CRM & Sender Profiles

WishReach features an offline-first prospect relationship manager paired with a multi-persona sender profile system. Outreach teams and individual operators can seamlessly segment prospects and switch sender identities without leaking contact data to external cloud CRM servers.

---

## Local Prospect CRM Architecture

The CRM pipeline is designed for high-velocity outreach workflows. Prospects are stored locally within the application data store and can be imported, filtered, edited, and immediately transferred into the Campaign Generator.

```
[ Prospect Record (Name, Company, Role, Industry, Notes) ]
                           |
            +--------------+--------------+
            |                             |
            v                             v
[ Pipeline State Management ]    [ 1-Click Sequence Synthesis ]
  - New                            Transfers prospect intelligence
  - Contacted                      directly into Generator Workbench
  - Meeting Booked                 pre-filling client context
  - In Progress
  - Converted
  - Lost
```

### Pipeline Lifecycle Stages

| Lifecycle Stage | Operational Meaning | Suggested Next Step |
| :--- | :--- | :--- |
| **New** | Newly ingested or extracted lead; no touchpoint initiated. | Run Vision OCR or manual review; synthesize campaign. |
| **Contacted** | Initial cold outreach sequence transmitted. | Await response or schedule Soft Bump follow-up touch. |
| **Meeting Booked** | Prospect agreed to discovery call or product demo. | Prepare meeting brief and lock pipeline status. |
| **In Progress** | Active commercial negotiation or trial evaluation. | Share tailored case studies and ROI metrics. |
| **Converted** | Contract executed or commercial engagement finalized. | Archive prospect and record revenue outcome. |
| **Lost** | Prospect explicitly declined or disqualified. | Trigger Break-up communication and log feedback. |

### Lead Profile Data Schema

Each lead entity in WishReach contains the following fields:

- `name`: Full name of the contact.
- `company`: Target organization name.
- `role`: Executive or functional job title.
- `email`: Direct corporate email address.
- `phone`: Direct or office telephone number.
- `linkedin`: LinkedIn profile URL for social attribution.
- `industry`: Target market or operational vertical.
- `location`: Geographical base (City, Country, or Time Zone).
- `notes`: Custom pain points, background intelligence, and conversation history.
- `status`: Current pipeline stage.
- `createdAt` / `updatedAt`: ISO timestamps for historical audit trails.

### Instant Workbench Transfer
Clicking **Launch Campaign** on any prospect card instantly routes to the Generator workbench, automatically binding the prospect's company name, executive title, industry, and observed pain points into the active generation session.

---

## Multi-Sender Personas & Team Profiles

Enterprise outreach frequently demands varied sender identities—such as an SDR initiating discovery, a Technical Founder handling architectural discussions, or an Account Executive sending pricing proposals.

WishReach decouples the outreach sender from static application settings through **Sender Profiles**.

### Profile Hierarchy

1. **Primary Identity**: The default user profile configured during initial onboarding.
2. **Custom Sender Profiles**: Dedicated secondary personas configured with their own:
   - Full Name
   - Corporate Title / Designation
   - Department / Business Unit
   - Dedicated Email Signature
   - Custom Avatar Assignment

Operators can mark any sender persona as the active default or switch between personas directly inside the campaign generator before copying an outreach sequence.

---

## Built-In Avatar Suites

WishReach includes two curated suites of professional high-resolution avatars, in addition to supporting custom local file uploads:

### 1. Default Realistic Corporate Suite
Six photorealistic executive avatars optimized for business-to-business communications:
- Corporate Executive 1 (Female Executive, navy tailored suit)
- Corporate Executive 2 (Male Executive, dark charcoal blazer)
- Corporate Executive 3 (Female Senior Leader, warm studio lighting)
- Corporate Executive 4 (Male Technology Director, clean corporate background)
- Corporate Executive 5 (Female Operations Lead, modern office backdrop)
- Corporate Executive 6 (Male Founder, formal business attire)

### 2. Artistic Minimalist Suite
Six modern vector-illustrated characters featuring a soft, professional palette designed for creative, startup, and technical personas:
- Artistic Avatar 1 (Indigo blazer, contemporary clean silhouette)
- Artistic Avatar 2 (Emerald tone, modern glasses and stylized hair)
- Artistic Avatar 3 (Slate grey, sleek minimalist executive)
- Artistic Avatar 4 (Crimson and dark charcoal, warm tech aesthetic)
- Artistic Avatar 5 (Teal and navy, approachable modern lead)
- Artistic Avatar 6 (Graphite and obsidian, formal minimalist executive)

### Custom Upload Support
Users can also upload custom PNG, JPG, or SVG images. Images are resized client-side and saved into local application storage to prevent external CDN tracking.
