# 05 — Design Specifications

## Product: Moai

---

## 1. Key Features List

### Core Platform Features

| Feature | Description | Priority |
|---|---|---|
| **SIGNAL Interview Framework** | Structured elicitation protocol with facilitator guide, session templates, and coaching prompts. Delivered as a facilitator-facing web interface and printable field pack. | P0 |
| **Multilingual ASR pipeline** | Transcription supporting Russian, Uzbek, Kazakh, Turkmen, Tajik, Georgian, Armenian; with domain fine-tuning on sports coaching vocabulary | P0 |
| **Protocol Card Engine** | AI-assisted extraction of discrete coaching interventions from interview transcripts; outputs structured protocol cards with SIGNAL fields populated | P0 |
| **Protocol Library** | Searchable, filterable federation knowledge base; browse by sport, training phase, athlete level, coach | P0 |
| **Successor Coach App** | Mobile-first app (iOS + Android) for successor coaches to access library, run session plans, log outcomes | P0 |
| **Confidence Scoring + Editorial Queue** | AI flags low-confidence extractions for human sports science editor review before publication | P0 |
| **Coach Attribution System** | All protocol cards display originating coach name, federation, tenure, date of capture; coaches receive a certificate of contribution | P1 |
| **"Explain This" Expansion** | On-demand AI expansion of any protocol card into a full session plan with warm-up, drill sequence, load parameters, cool-down | P1 |
| **Outcome Logging** | Successor coaches log structured outcome notes after using a protocol; feeds back into confidence scoring over time | P1 |
| **Federation Admin Dashboard** | Usage analytics, coach roster management, elicitation engagement scheduling, protocol library statistics | P1 |
| **Offline Mode** | Full protocol library accessible offline on mobile; outcome logs sync when connection restores. Critical for field use in remote training environments. | P1 |
| **Comparison View** | Side-by-side protocol comparison: Moai-captured approach vs. nearest equivalent in public sports science literature (auto-linked via PubMed API) | P2 |
| **Protocol Export** | Export protocol cards as PDF or printable booklets for coaches without consistent device access | P2 |
| **Facilitator Certification Module** | Online training course for federation staff to become certified Moai facilitators; reduces dependence on Moai-deployed staff over time | P2 |

---

## 2. Technical Architecture Overview

### System Components

```
[Field Layer]
  Facilitator tablet/laptop (web app, works offline)
    ↓ video recording + structured session notes
  Coach smartphone (optional: voice-only recording)

[Ingestion Layer]
  Moai Ingestion API
    → Video/audio upload to object storage (Cloudflare R2 or AWS S3, region-locked per federation data residency requirements)
    → Job queue (BullMQ on Redis) triggers processing pipeline

[Processing Pipeline]
  1. ASR Service
     → Primary: Whisper large-v3 (self-hosted, GPU, multilingual)
     → Fallback: Azure Cognitive Services (for Georgian/Armenian where Whisper quality degrades)
     → Output: timestamped transcript JSON

  2. NLP / Extraction Service
     → Fine-tuned LLM (Claude API, Haiku tier for cost; Sonnet for complex passages)
     → Prompt chain: segmentation → entity extraction → SIGNAL field mapping → confidence scoring
     → Output: candidate protocol card objects (JSON)

  3. Editorial Review Queue
     → Low-confidence cards surfaced to sports science editor via web dashboard
     → Editor approves, edits, or rejects; changes fed back to improve extraction prompts

  4. Protocol Card Store
     → PostgreSQL (primary data store)
     → Cards indexed in Typesense (full-text + faceted search, self-hosted, works in low-bandwidth environments)

[Application Layer]
  Federation Admin Portal: Next.js 14, server-side rendered, hosted on Vercel/Cloudflare Pages
  Successor Coach App: React Native (Expo), published to App Store + Play Store
  Facilitator Interface: Progressive Web App (works offline via service worker + IndexedDB)

[Integration Layer]
  PubMed API: automated literature matching for Comparison View feature
  Twilio / WhatsApp Business API: delivery of protocol card summaries via WhatsApp for coaches without data plans (critical market adaptation)
  Olympic Solidarity API (future): direct federation verification for grant-linked deployments
```

### Infrastructure Principles

- **Data residency:** each federation's protocol library stored in their chosen region (EU, Central Asia, or SEA node); no cross-federation data sharing without explicit opt-in
- **Low-bandwidth first:** all coach-facing interfaces tested at 2G speeds; protocol cards under 15kb; images optional and lazy-loaded
- **On-premise option:** for government-mandated data sovereignty (e.g., Turkmenistan, Uzbekistan); Docker Compose single-node deployment with air-gap capability
- **AI cost management:** processing pipeline uses tiered model routing; 80% of cards processed by smaller, cheaper models with escalation to larger models only for complex or flagged passages

---

## 3. User Flow (Step by Step)

### Flow A: Elicitation Engagement (Facilitator + Coach)

1. Federation technical director creates an elicitation engagement in the Admin Portal; assigns coach and facilitator
2. Facilitator receives briefing pack (PDF + in-app): coach biography, sport discipline, suggested focus areas based on career record
3. Pre-session: facilitator uses the SIGNAL framework guide to prepare 12–15 opening questions tailored to the coach's known specialisms
4. Session 1 (60 min, video recorded): facilitator conducts structured interview; Moai PWA runs on tablet, showing question guide and allowing real-time note-tagging of key moments (timestamps marked as "high interest")
5. After session: facilitator uploads recording through the PWA (background upload, resumable); adds structured session summary notes
6. Processing pipeline runs: within 6–12 hours, candidate protocol cards appear in the Editorial Queue
7. Sports science editor reviews queue: approves, edits field values, adjusts confidence scores, adds literature cross-references
8. Approved cards publish to the federation's protocol library
9. Coach receives attribution notification (email or WhatsApp): "3 protocols from your session are now part of [Federation] knowledge library."
10. Steps 3–9 repeat for sessions 2–8

### Flow B: Successor Coach Using a Protocol

1. Successor coach opens Moai app; onboarded by federation admin (email invite + 5-min setup)
2. Home screen shows: recently added protocols in their sport, recommended protocols based on their athlete roster profile (entered during onboarding)
3. Coach searches for "catch timing drill, lightweight sculler, pre-competition phase"
4. Results show 3 protocol cards; coach opens the one from a senior coach whose athletes they know
5. Protocol card shows: drill name, video timestamp link (jump to the moment in the original interview), step-by-step implementation, expected outcome, contraindications, confidence level
6. Coach taps "Build Session Plan": AI generates a full 90-minute session incorporating this protocol with warm-up and context
7. Coach saves session plan to their library; marks it "scheduled for Tuesday"
8. After the session, coach opens the outcome log: rates effectiveness (1–5), adds freetext note ("athlete struggled with timing cue in step 3 — substituted verbal count"), tags athlete response
9. Outcome log syncs to the federation's library; contributes to protocol's aggregate confidence score over time

### Flow C: Federation Admin Reviewing Program Health

1. Admin logs into portal; dashboard shows: total protocols in library, average outcome score across logged sessions, elicitation engagements scheduled vs. completed, coach cohort risk (age distribution, protocols per coach)
2. Admin sees "High risk" flag on 2 coaches: over 65, fewer than 10 protocols captured, no elicitation scheduled
3. Admin uses the "Schedule Engagement" workflow: selects coach, assigns a facilitator from the Moai-certified network, sets dates
4. Admin exports a federation knowledge report (PDF) for the national sports minister's quarterly review

---

## 4. Brand Guidelines

### Name
**Moai** (pronounced: MOH-eye)

### Tagline
*Knowledge that outlasts its keeper.*

### Brand Idea
The Moai statues of Easter Island face inland, watching over the community that built them. They are monuments to the intelligence of elders — built to last, not to impress. Moai the product carries the same intention: preserve what the best coaches know, and make it available to every athlete who comes after.

### Logo Concept
A simplified, geometric Moai head in profile — reduced to five lines (forehead, nose ridge, mouth shelf, chin, back of head). Clean, slightly imperfect — hand-drawn quality, not machine-precision. Works at 16px favicon and full-page scale.

### Colour Palette

| Role | Name | Hex | Usage |
|---|---|---|---|
| Primary | Stone | `#2C2B2A` | Headers, nav, key UI elements |
| Accent | Kelp | `#4A7C59` | CTAs, active states, success indicators |
| Warm neutral | Sand | `#D4C5A9` | Background panels, card backgrounds |
| Light base | Reef | `#F5F1EA` | Page background |
| Alert | Ember | `#C1440E` | Confidence warnings, overdue flags |
| Text | Basalt | `#1A1918` | Body copy |

Palette rationale: earth tones referencing carved stone, Pacific kelp, desert sand. Warm and analogue — signals preservation and craft rather than Silicon Valley optimism. Accessible contrast ratios (WCAG AA across all primary pairings).

### Typography

| Role | Typeface | Weight | Notes |
|---|---|---|---|
| Display headings | **Fraunces** (variable) | 700 | Optical serif with "wonky" axis; suggests handmade, authoritative |
| UI headings | **Inter** | 600 | Clean, readable at small sizes |
| Body copy | **Inter** | 400 | |
| Protocol card labels | **JetBrains Mono** | 400 | Structured data; signals precision |
| Coaches' attributed quotes | **Fraunces** italic | 300 | Distinctive voice; human presence |

All typefaces available via Google Fonts. No licensing cost for SaaS deployment.

### Tone of Voice

- **Respectful, not reverent.** These coaches are professionals. Don't patronise or hero-worship.
- **Precise, not academic.** Write like a great sports journalist, not a grant application.
- **Understated confidence.** The work speaks. No hyperbole.
- **Multilingual-native.** All primary UX copy translated and culturally reviewed by native speakers in each market. No machine-translated UI.

**Avoid:** exclamation points, generic startup language ("game-changing", "unlock", "empower"), anything that implies the platform knows more than the coaches it serves.

---

## 5. MVP Development Timeline

### Guiding Constraint
MVP must be deployable for a pilot with one federation (target: Rowing Federation of Kazakhstan or Uzbekistan Athletics Federation) within 9 months of founding. The pilot tests the elicitation methodology and the protocol card engine — not the full feature set.

---

### Phase 1: Foundation (Months 1–2)

**Goal:** Working ASR + extraction pipeline for Russian and Uzbek; first facilitator can run a session and get protocol card drafts out the other side.

**Deliverables:**
- Whisper-based ASR service, self-hosted, Russian + Uzbek fine-tuning with sports coaching vocabulary dataset (built from public coaching interview transcripts and sports medicine texts)
- SIGNAL extraction prompt chain (Claude API, Haiku); outputs JSON protocol card candidates
- Manual editorial review interface (simple Next.js web app, internal only)
- Basic object storage + job queue infrastructure
- SIGNAL facilitator guide v1 (PDF; tested with 2 internal mock sessions)

**Team:** 2 engineers (AI/backend focus), 1 sports science advisor (part-time), founder

---

### Phase 2: Pilot-Ready Core (Months 3–5)

**Goal:** Federation admin can manage an engagement; successor coach can access protocols on mobile.

**Deliverables:**
- Federation Admin Portal v1: engagement scheduling, coach roster, editorial queue access, protocol library view
- Successor Coach App v1 (React Native): library browse, search, protocol card view, outcome logging (basic)
- Facilitator PWA v1: session recording management, timestamp tagging, upload
- Offline mode for coach app (protocol library only; no offline session management in MVP)
- Protocol card PDF export
- WhatsApp delivery prototype for markets with limited smartphone app adoption
- Data residency: Central Asia region node live

**Team:** +1 mobile engineer, +1 frontend engineer; AI pipeline engineer shifts to robustness and cost optimisation

---

### Phase 3: Pilot Execution (Months 6–8)

**Goal:** Run the pilot with 6–8 coaches at one federation. Validate elicitation methodology, extraction quality, and successor coach adoption.

**Activities:**
- 2 Moai-trained facilitators deployed to pilot federation
- 6–8 coaches through full 6-session elicitation engagement
- Target: 60–80 protocol cards captured and published to federation library
- 12–15 successor coaches onboarded to the app
- Weekly outcome log review; protocol card quality scoring
- Structured feedback sessions with technical director and participating coaches

**Deliverables:**
- Pilot report: elicitation completion rate, extraction confidence distribution, editorial queue load, successor coach engagement metrics, qualitative feedback themes
- Protocol card quality rubric (used to score and improve the extraction pipeline)
- Refined SIGNAL framework v2 based on field observations

---

### Phase 4: MVP Hardening + Second Federation Prep (Month 9)

**Goal:** Fix what broke in the pilot; prepare for second federation onboarding.

**Deliverables:**
- ASR quality improvements based on pilot transcription error analysis
- Extraction prompt chain revisions (reduce editorial queue burden by 30% vs. pilot baseline)
- Facilitator certification module v1 (async online course; 4 hours; enables federation staff to self-facilitate without Moai-deployed team)
- "Explain This" session plan expansion feature (highest-priority P1, validated by successor coach feedback in pilot)
- Pricing and contract template finalised for second federation

---

### Post-MVP Roadmap (Months 10–18)

| Feature | Target Month |
|---|---|
| Comparison View (PubMed integration) | Month 11 |
| Kazakh, Tajik, Georgian ASR support | Month 12 |
| Coach attribution certificate (automated, branded PDF) | Month 10 |
| Outcome logging analytics for admin dashboard | Month 13 |
| On-premise / air-gap deployment option | Month 15 |
| Third and fourth language support (Armenian, Kyrgyz) | Month 16 |
| Facilitator marketplace (vetted external facilitators bookable by federations) | Month 18 |

---

### Resource Requirements for MVP

| Role | Engagement | Months |
|---|---|---|
| Founding engineer (AI/backend) | Full-time | 1–9 |
| Frontend / mobile engineer | Full-time | 3–9 |
| AI/NLP engineer | Full-time | 1–9 |
| Sports science editor / advisor | Part-time (0.5 FTE) | 1–9 |
| Facilitator (pilot) | Contract (2 people) | 6–8 |
| Federation partnership lead | Full-time | 1–9 |

**Estimated MVP budget:** $420,000–$480,000 USD (9 months, team + infrastructure + pilot travel)

**Funding path:** Pre-seed round ($300k) + Olympic Solidarity development grant ($100–150k) + in-kind support from target federation (office space, coach access coordination)
