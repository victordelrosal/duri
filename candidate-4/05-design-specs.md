# Design Specs — Candidate 4: KORONA Pack

---

## Key Features List

### Physical Product
- Molded corn husk fiber packaging in 6 standard form factors: inner tray (4-cavity, 6-cavity), sleeve insert, void fill sheet, clamshell (small/large), and flat lid — covering 80% of secondary packaging use cases in target customer segments
- EN 13432-certified compostable (home and industrial); tested by accredited lab (e.g., TUV Austria or DIN CERTCO)
- Custom emboss tooling available from order quantities of 20,000 units (brand logo, product codes)
- Moisture resistance coating: food-safe PLA barrier layer (water-based application, maintains compostability certification)
- Color options: natural husk (off-white/cream), and one pigmented option (charcoal, from biomass char) — deliberately limited to control SKU complexity

### Compliance Platform (Web App: "KORONA Desk")
- Customer dashboard showing active certifications, expiry dates, and linked batch documentation
- Auto-generated PDF compliance certificate per order batch (QR-code linked, tamper-evident hash)
- EU PPWR Article 11 compliance checklist mapped to each SKU — updates automatically when regulation text changes
- Supplier audit report export (EcoVadis format, Sedex SMETA-compatible)
- Biomass provenance tracing: each batch linked to farmer cooperative GPS coordinates and collection date
- API endpoint for customers to pull certificate data into their own ERP/PLM systems (Odoo, SAP B1 compatible)

### Farmer Cooperative Portal
- Stover collection scheduling and logistics coordination
- Per-tonne payment tracking and seasonal advance payment requests
- Quality grading interface (moisture content, contamination flags)

---

## Technical Architecture Overview

```
[Collection Layer]
  Farmer mobile app (React Native, offline-first)
    → Biomass weight + GPS + photo upload
    → Syncs to central DB when connectivity restored

[Processing Layer]
  On-premise facility control: PLC-managed press-form lines (Siemens S7 series)
  Batch tracking: RFID tags on pallets linked to production order IDs
  Quality control: manual visual inspection + automated thickness sensor (IoT, MQTT protocol)

[Data Layer]
  Cloud: AWS eu-central-1 (Frankfurt) — GDPR compliant, EU data residency
  Database: PostgreSQL (batch records, certifications, customer orders)
  Object storage: S3 (PDF certificates, audit exports, provenance photos)
  Certificate integrity: SHA-256 hash stored on-chain (Polygon PoS — low cost, auditable)

[Customer-Facing Layer]
  Web app: Next.js 14, Tailwind CSS
  API: FastAPI (Python), REST + webhook support
  Auth: Auth0, SSO support for enterprise customers
  Mobile: PWA (no native app required for customers)

[Integrations]
  ERP connectors: Odoo 17, SAP Business One via standard REST adapters
  Logistics: DHL API for cross-border shipment tracking + customs document attachment
  Payment: Stripe (EU) for subscription billing; local bank transfer for product invoices
```

---

## User Flow (Step-by-Step)

### Customer Onboarding Flow
1. Customer lands on koronapack.mk, clicks "Get Compliant" CTA
2. Enters company details + selects target EU markets and compliance deadline
3. System auto-generates a "Compliance Gap Report" showing which of their current packaging SKUs are non-compliant with PPWR
4. Customer books a 20-minute spec call with KORONA sales team (Calendly integrated)
5. Post-call: customer receives sample kit (3 standard form factors, physical + digital certificate)
6. Customer approves samples, submits first order via KORONA Desk portal
7. Account activated, KORONA Desk subscription starts (EUR 290/year)

### Repeat Order Flow
1. Customer logs into KORONA Desk
2. Selects SKU from saved product library, enters quantity and delivery date
3. System checks production schedule and confirms lead time (standard: 12 business days)
4. Order confirmed; customer receives batch certificate auto-generated on dispatch
5. Certificate linked to their dashboard with expiry tracking and renewal alert at 90 days

### Compliance Audit Flow
1. Customer receives supplier audit request from EU retailer or brand
2. Logs into KORONA Desk, selects "Generate Audit Package"
3. System compiles: product certifications, biomass provenance report, carbon footprint estimate, social impact summary (farmer incomes)
4. One-click export to PDF or direct share link (expires in 30 days, view-only)
5. Customer shares link with auditor; KORONA Desk logs access for chain-of-custody record

---

## Brand Guidelines

### Name
**KORONA Pack** (Macedonian/South Slavic: "korona" = crown; deliberate reference to sovereignty over the means of production and to the crown-shaped dried corn husk form when peeled)

**Tagline:** "Grown here. Certified there."

### Logo Concept
Minimalist abstracted crown formed from three corn husk leaf shapes, slightly overlapping — negative space forms a central "K". Works in single color. Not ornate; structural and modern.

### Color Palette
| Role | Color | Hex |
|---|---|---|
| Primary | Husk Gold | #C9A84C |
| Secondary | Vodno Green | #2E5339 |
| Neutral | Limestone | #F4F0E8 |
| Dark | Skopje Slate | #1C2331 |
| Alert/CTA | Paprika | #C94B2E |

Rationale: gold and green reference the raw material and landscape; limestone is warm and natural, avoiding the clinical white of most packaging brands; slate replaces black for depth without harshness.

### Typography
- **Headlines:** Sora (Google Fonts, geometric sans-serif — modern but with slightly organic curves)
- **Body/UI:** Inter (neutral, highly legible at small sizes, excellent multilingual support for MK/EN/HR/SL)
- **Certification documents:** DM Serif Display for document titles (signals institutional credibility); Inter for body

### Tone of Voice
- Precise, not preachy (no sustainability lecturing)
- Competent and direct ("Here is your certificate. Here is your audit package.")
- Quietly confident about origin ("Made in North Macedonia" is a feature, not an apology)
- Never uses words: "eco-friendly," "green," "sustainable" as standalone adjectives — always qualified with specific claims ("EN 13432-certified home-compostable," "90% lower embodied carbon than virgin PET")

---

## MVP Development Timeline

### Phase 0: Foundation (Months 1–2)
- Legal entity registration (Macedonian DOO) and cooperative procurement arm setup
- IPA III grant application submission (pre-submission meeting with EU Delegation Skopje)
- Site lease negotiation for Negotino facility (700–1,200 sqm industrial unit)
- Recruitment: production manager, regulatory affairs lead, 1x sales (Balkans/CEE)
- Supplier identification: 3 press-form equipment vendors (refurbished EU industrial + new Chinese mid-tier comparison)
- **Deliverable:** Signed lease, LOIs from 5 farmer cooperative partners, grant application filed

### Phase 1: Pilot Production (Months 3–5)
- Equipment procurement and installation (2 press-form lines, pulping tank, drying system)
- EN 13432 sample submission to accredited lab (TUV Austria) — 8–10 week lead time
- First physical samples produced from corn stover; quality and form-factor testing
- Pilot customer outreach: approach 12 target manufacturers, offer free sample kits and compliance gap audit
- KORONA Desk v0.1 (internal-only): batch tracking and certificate generation, no customer portal yet
- **Deliverable:** 2 signed pilot customer agreements (minimum 3-month supply commitment)

### Phase 2: Certification and Commercial Launch (Months 6–8)
- EN 13432 certification received and published
- KORONA Desk v1.0 launched: customer onboarding, order management, certificate dashboard
- First commercial shipments dispatched
- PR: press release to Macedonian business media + Croatian/Slovenian packaging trade press
- EBRD loan drawdown (working capital for receivables gap)
- Biomass farmer cooperative formally contracted (minimum 15 farms, 500 tonnes/season commitment)
- **Deliverable:** EUR 85,000–120,000 first-year revenue contracted; 8–12 active customers

### Phase 3: Scale and Compliance Platform Deepening (Months 9–18)
- Third press-form line installed (capacity to 320 tonnes/month)
- KORONA Desk v2.0: API launch, ERP integrations, audit package export
- Blockchain provenance layer live (Polygon, batch-level)
- Second market entry: direct sales to Croatian and Slovenian distributors
- Custom tooling program launch (branded emboss, minimum order 20k units)
- Series A seed preparation: target EUR 1.2M raise (EBRD, regional VC, EU impact fund)
- **Deliverable:** Gross margin 38%+, 40+ active customers, EUR 620,000 ARR run rate

### Phase 4: Regional Platform (Months 19–30)
- Replicate biomass sourcing model in Kosovo and Albania (maize-producing neighbors)
- License KORONA Desk compliance platform to one non-competing regional packaging manufacturer (SaaS revenue stream)
- Seek EU Ecolabel for product line (supplements EN 13432, opens German and Dutch retail markets)
- **Deliverable:** Multi-country operations, EUR 2.1M revenue, platform licensing revenue > 20% of total
