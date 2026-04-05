# Design Specifications — Candidate 5: Duri

---

## 1. Key Features List

### Core Platform Features

**WhatsApp Advisory Engine**
- Onboarding flow via WhatsApp Business API: farmer registers by sending plot size, primary crop, and province; receives personalized intercropping starter plan within 60 seconds (automated)
- Seasonal calendar push messages: planting windows, watering schedules, harvest timing for Opuntia and Agave alongside primary banana crop
- Image-based pest and disease diagnosis: farmer sends photo of affected plant; computer vision model (fine-tuned on Indonesian dryland crop pathology) returns diagnosis + treatment recommendation in under 3 minutes
- Market price alerts: weekly Opuntia fruit (cactus pear) and sisal price feeds from Pasar Induk regional markets, delivered via WhatsApp
- SMS fallback for all messages (160-char compressed versions) for 2G-only users

**Starter Kit E-commerce + Logistics**
- WhatsApp-native ordering (no web checkout required): farmer selects kit size (0.5ha / 1ha / 2ha), confirms address, receives payment link via GoPay/OVO/bank transfer
- Cooperative bulk order portal: Kelompok Tani leader places group order with 12% volume discount at 10+ units
- Cold-chain-free packaging: Opuntia pads and Agave pups shipped in breathable hessian with moisture-retention gel sachets; viable for 14-day transit under Indonesian ambient temperature
- Last-mile delivery via JNE/Sicepat to regency capital + Ojek courier coordination for sub-district delivery

**Kelompok Tani Dashboard**
- Web dashboard (optimized for low-bandwidth, loads under 8 seconds on 3G): group-level view of member adoption, planting progress, advisory engagement rate
- Impact report generator: one-click PDF/Excel export formatted to USAID, GIZ, and Indonesian Ministry of Agriculture reporting templates
- Peer comparison module: anonymized benchmarking — "Your group's Opuntia survival rate is 74%, top groups in your province average 81%"
- Group messaging broadcast: cooperative leader can push custom announcements to all members via dashboard (delivered via WhatsApp)

**Agronomist Network (paid tier)**
- Pool of 15-20 contracted IPB University extension agronomists available for 24-hour response SLA
- Agronomist app (internal, lightweight Android): shows queue of pending farmer questions, plot context, prior conversation history; agronomist responds via structured template or free text
- Escalation routing: AI triage categorizes questions by urgency (crop failure risk = immediate human escalation; general advice = automated response first)

---

## 2. Technical Architecture Overview

```
FARMER LAYER
WhatsApp Business API (Meta)
      |
      v
DURI BACKEND (Node.js / Express, hosted on AWS Jakarta region ap-southeast-3)
      |
      |--- Message Router (classifies incoming WhatsApp messages by intent)
      |         |--- Onboarding Handler
      |         |--- Advisory Query Handler
      |         |--- Order Handler
      |         |--- Image Analysis Handler
      |
      |--- AI/ML Services
      |         |--- LLM Advisory Engine (fine-tuned Claude Haiku via Anthropic API)
      |               Context: Indonesian dryland agronomy knowledge base
      |         |--- Plant Disease Vision Model (PyTorch, fine-tuned MobileNetV3)
      |               Hosted: AWS SageMaker endpoint
      |
      |--- Data Layer
      |         |--- Farmer Profiles DB (PostgreSQL, RDS)
      |         |--- Plot + Intervention Records (PostgreSQL)
      |         |--- Message History (DynamoDB — high volume, low query complexity)
      |         |--- Market Price Feed (scheduled scraper + BPS API integration)
      |
      |--- E-commerce + Logistics
      |         |--- Order Management (custom, PostgreSQL)
      |         |--- Payment Gateway (Midtrans — covers GoPay, OVO, VA transfer)
      |         |--- Logistics API (JNE + Sicepat webhooks for tracking)
      |
      |--- Cooperative Dashboard
                |--- Next.js frontend (static export, CDN via Cloudflare)
                |--- REST API to Duri Backend
                |--- Report Generation (Puppeteer PDF renderer, serverless Lambda)
```

**Key technical constraints honored:**
- All farmer-facing interfaces work without a native app installation
- Maximum message response latency: 3 seconds (automated), 24 hours (human agronomist)
- Data residency: all farmer PII stored in AWS Jakarta (ap-southeast-3) to comply with UU PDP (Indonesia Personal Data Protection Law, 2022)
- Offline resilience: if WhatsApp API is unavailable, SMS gateway (Twilio + local Indonesian SMS aggregator Zenziva) activates as fallback

---

## 3. User Flow (Step-by-Step)

### Flow A: New Farmer Onboarding and First Advisory

1. Farmer hears about Duri from Kelompok Tani leader or USAID field officer
2. Farmer sends WhatsApp message to Duri number: "Halo Duri" or any greeting
3. Duri responds: welcome message in Bahasa Indonesia + prompt for 3 inputs: (a) province, (b) primary crop, (c) plot size in hectare
4. Farmer replies with answers (free text; NLP parser handles variations like "satu hektar", "1 ha", "sekitar 1")
5. Duri generates personalized Starter Plan: recommended kit size, intercropping layout diagram (described in text for WhatsApp; image sent if farmer confirms image receipt is OK), and planting season timing
6. Farmer receives soft offer: "Would you like to order a starter kit? Reply YES for pricing."
7. If YES: farmer enters e-commerce flow (Flow B). If NO: farmer is enrolled in free advisory tier and receives next message at next seasonal milestone.

### Flow B: Starter Kit Purchase

1. Farmer receives kit options with prices (0.5ha: Rp 95,000 / 1ha: Rp 185,000 / 2ha: Rp 340,000)
2. Farmer selects size; Duri confirms order details and requests delivery address
3. Duri sends payment link (Midtrans-hosted, mobile-optimized); farmer pays via GoPay/OVO/bank transfer
4. Payment confirmed: Duri sends order confirmation with tracking number within 24 hours of dispatch
5. Farmer receives kit; Duri sends WhatsApp planting guide (3-message sequence over 3 days) timed to arrival
6. Day 7 post-delivery: Duri sends check-in message ("Have you planted the Opuntia pads? Send a photo if you'd like feedback")
7. Farmer's cooperative leader is notified of member's kit receipt via dashboard

### Flow C: Agronomist Query (Paid Tier)

1. Farmer sends question or photo to Duri WhatsApp
2. AI triage classifies as: (a) standard query handled by LLM, or (b) escalate to human agronomist
3. For escalated queries: farmer receives acknowledgment "A Duri agronomist will respond within 24 hours"
4. Agronomist sees query in internal app with farmer's plot profile and prior conversation
5. Agronomist responds; message delivered to farmer via WhatsApp
6. Interaction logged; if resolution confirmed by farmer, added to training dataset for LLM improvement

### Flow D: Cooperative Leader Dashboard

1. Leader visits duri.id/dashboard, logs in with phone number + OTP
2. Sees group overview: member count, kit adoption rate, advisory engagement rate, estimated soil moisture benefit (modeled from reported planting data)
3. Generates impact report: selects date range and format (PDF/Excel); receives download link within 60 seconds
4. Places bulk order for group: selects members, kit quantities; payment via invoice (30-day terms for established cooperatives)

---

## 4. Brand Guidelines

### Name
**Duri** (pronounced: "doo-ree")
- Primary meaning: thorn/spine (Indonesian) — the defining characteristic of the cactus; implies protection and resilience
- Secondary resonance: "duri dalam daging" (Indonesian idiom: "thorn in the flesh") subverted — Duri is the thorn that protects, not irritates
- One syllable per language register: works in formal Bahasa Indonesia, regional dialects, and SMS

### Color Palette

| Name | Hex | Usage |
|---|---|---|
| Spine Green | #2D6A4F | Primary brand color; CTA buttons; headers |
| Dry Earth | #C9A96E | Secondary; backgrounds; warmth |
| Cactus Flesh | #F4F1E8 | Light background; card surfaces |
| Storm Blue | #264653 | Text; data visualization anchor |
| Desert Flame | #E76F51 | Alerts; urgency indicators; pricing callouts |

**Rationale:** Palette draws from the visual ecology of dryland Indonesia — the green of surviving vegetation against ochre soil and warm evening light. Avoids the typical "agricultural green + white" cliche of most agri-tech products.

### Typography

- **Headings:** Plus Jakarta Sans Bold (Google Fonts; free; designed by an Indonesian type foundry — deliberate cultural authenticity signal)
- **Body / Interface text:** Inter Regular / Medium (universal legibility, excellent on low-DPI Android screens)
- **WhatsApp messages:** Plain text only (WhatsApp formatting limited to *bold* and _italic_; Duri uses sparingly — bold for action items only)

### Tone of Voice

- **Direct, never condescending.** Farmers are experts in their land; Duri is a collaborator with specific knowledge they don't yet have.
- **Specific, not inspirational.** Avoid motivational language. "Plant 3 Opuntia pads per row, 80cm apart, before the dry season begins in May" not "Together we can build a more resilient future."
- **Warm but efficient.** Messages are short. Every WhatsApp message has one clear action or one clear piece of information. Never two.
- **Local register.** Advisory messages written first in regional dialect equivalents, then translated to formal Bahasa — not the reverse. NTT farmers notice.
- **Never alarm unnecessarily.** Climate messaging is delivered as practical instruction, not crisis framing.

### Logo Concept
Wordmark "duri" in Plus Jakarta Sans Bold, lowercase, Spine Green. The dot of the letter "i" replaced by a stylized Opuntia pad silhouette (single oval pad, three short spine marks). Works at 24px icon size for WhatsApp profile image.

---

## 5. MVP Development Timeline

### Phase 0: Foundation (Weeks 1-6)

**Goal:** Operational infrastructure in place before any farmer touchpoint.

- Week 1-2: Legal entity registration (PT Indonesia); WhatsApp Business API application submitted (Meta approval: 3-6 weeks, start immediately)
- Week 1-3: Core team hired (3 co-founders + 1 backend engineer + 1 agronomist contract)
- Week 2-4: Supply chain validation — source Opuntia spineless cuttings from existing Java suppliers (Magelang, Central Java has established Opuntia farms); negotiate 500-unit pilot supply agreement
- Week 3-6: Backend scaffold built (Node.js + PostgreSQL + AWS Jakarta); basic message routing live in staging environment
- Week 4-6: Knowledge base built — 40 core advisory templates covering Opuntia and Agave intercropping with banana, written by contracted IPB agronomist, reviewed by 3 NTT farmer focus group participants

**Deliverable:** Staging environment functional; supply chain locked; WhatsApp API approved.

---

### Phase 1: Pilot (Weeks 7-16)

**Goal:** 200 farming households enrolled across 10 Kelompok Tani groups in NTT; 150 starter kits sold; baseline farm data collected.

- Week 7-8: Field deployment prep — partner with 2 NGOs with existing NTT Kelompok Tani relationships (e.g., Yayasan Harapan Timor or similar); train 10 cooperative leaders as "Duri Champions"
- Week 7-10: MVP WhatsApp flows live (onboarding + starter plan + kit ordering + basic advisory)
- Week 9-10: First kit shipments dispatched; track delivery success rate and planting confirmation rate
- Week 10-14: Weekly NPS surveys via WhatsApp (3-question maximum); bi-weekly calls with 5 sample farmers; rapid iteration on advisory message clarity
- Week 12-16: First cooperative dashboard MVP live (read-only analytics + impact report export)
- Week 14-16: Document 5 detailed farmer case studies; measure: kit survival rate, planting compliance, advisory engagement rate

**Success metrics for Phase 1:**
- Kit activation rate (planted within 21 days of receipt): target 70%+
- 30-day advisory retention (farmer still sending messages after 30 days): target 55%+
- NPS among cooperative leaders: target 45+
- Zero data privacy incidents

**Budget for Phase 1:** USD 85,000 (grant-funded: USAID Small Grants or GIZ AgriTech Pilot window)

---

### Phase 2: Validation and Paid Tier Launch (Weeks 17-32)

**Goal:** 1,200 farming households enrolled; paid advisory tier live; agronomist network operational; unit economics validated.

- Week 17-20: Paid advisory tier launch (Rp 15,000/month); recruit and onboard 8 contract agronomists from IPB and Universitas Nusa Cendana (NTT)
- Week 19-24: AI plant disease diagnosis feature integrated (vision model trained on dataset collected in Phase 1)
- Week 22-26: Expand to NTB province; onboard 15 additional Kelompok Tani groups via Ministry of Agriculture NTB office partnership
- Week 24-30: Market price alert feature launched (Opuntia fruit + sisal price feeds)
- Week 28-32: Complete 12-month agronomic impact assessment with IPB partner researcher; prepare publishable outcomes data

**Success metrics for Phase 2:**
- Revenue run rate: Rp 180 million/month (kits + subscriptions + cooperative licenses)
- Paid advisory conversion from free tier: target 18%+
- Kit re-order rate (year 2 expansion kit): target 35%+
- Published pilot outcomes data submitted to 1 peer-reviewed journal or CGIAR working paper series

**Budget for Phase 2:** USD 220,000 (blended: Series A seed round USD 150,000 + remaining grant USD 70,000)

---

### Phase 3: Scale and Data Monetization Preparation (Weeks 33-52)

**Goal:** 5,000 farming households enrolled; impact data licensing first contract signed; path to financial self-sufficiency demonstrated.

- Week 33-40: Expand to East Java peri-volcanic dryland corridor (Malang, Blitar regencies)
- Week 35-44: Logistics optimization — negotiate regional warehousing agreements in Kupang (NTT) and Mataram (NTB) to reduce last-mile cost by 30%
- Week 40-48: Impact data product scoped and first licensing conversation with agricultural insurer (Jasindo Agri or similar) and Dole Indonesia supply chain team
- Week 44-52: Series A fundraising materials prepared; impact metrics compiled; investor roadshow in Jakarta and Singapore agri-impact VC circuit

**End of Year 1 targets:**
- 5,000 enrolled households
- Revenue: Rp 2.1 billion (approx. USD 130,000) — not yet profitable, but path to profitability visible at 12,000 households
- 1 impact data licensing letter of intent signed
- Indonesia Ministry of Agriculture formal partnership MOU for national scale pilot

---

## Summary

| Phase | Duration | Households | Key Milestone | Budget |
|---|---|---|---|---|
| 0 — Foundation | 6 weeks | 0 | Infrastructure + supply chain ready | USD 15,000 |
| 1 — Pilot | 10 weeks | 200 | First 150 kits shipped; field validated | USD 85,000 |
| 2 — Validation | 16 weeks | 1,200 | Paid tier live; agronomist network operational | USD 220,000 |
| 3 — Scale | 20 weeks | 5,000 | Data licensing; Series A ready | USD 380,000 |
| **Total** | **52 weeks** | **5,000** | | **USD 700,000** |
