# Design Specifications — Candidate 1: Portway

---

## 1. Key Features List

### Rider-Facing (Mobile App — iOS/Android)
- Route assignment with turn-by-turn navigation optimised for cycling paths and URA-restricted zones
- Real-time Bluetooth pairing with cargo pod IoT sensor (temperature, humidity, door-open events)
- Delivery confirmation via photo + QR scan at dropoff
- Incident reporting (temperature breach, damaged goods, customer unavailable)
- Earnings and schedule dashboard
- Push notifications for new route assignments and bonuses

### Business Customer-Facing (Web App + Mobile)
- Delivery booking: single order, recurring route, or batch upload via CSV
- Live tracking map with ETA per delivery
- Automated compliance report download (PDF and JSON): SFA format, includes handler cert number, temperature log, timestamp, product SKU
- API webhook: POST delivery event data to customer POS/ERP on completion
- Subscription and billing management
- Portway Verify QR customisation (white-label option)

### Consumer-Facing (Web — no app required)
- QR code scan opens a mobile-optimised web page
- Shows: order summary, rider name and certification number, temperature graph (store to door), delivery timestamp, business name
- Shareable link for social proof (retailers can embed "verified cold chain" badge)

### Admin/Operations (Internal Web Dashboard)
- Fleet management: bike status, maintenance schedules, IoT sensor health
- Rider management: scheduling, certification records, performance metrics
- Zone management: import and update URA pedestrianised zone polygons (GeoJSON)
- Live dispatch view: all active deliveries on map
- Revenue and SLA reporting

---

## 2. Technical Architecture Overview

### Frontend
- **Business/Admin dashboard:** React 18 + TypeScript, hosted on Vercel
- **Consumer QR page:** Static Next.js (SSR), CDN-served, no auth required
- **Rider mobile app:** React Native (single codebase iOS/Android)

### Backend
- **API layer:** Node.js (Fastify) REST API + WebSocket for live tracking
- **Database:** PostgreSQL (primary data), Redis (session cache, live location buffer)
- **Cold chain telemetry:** MQTT broker (EMQX Cloud) receiving BLE sensor data relayed by rider phones; time-series data stored in TimescaleDB (PostgreSQL extension)
- **File storage:** AWS S3 (delivery photos, compliance report PDFs)
- **PDF generation:** Puppeteer (headless Chrome) rendering compliance reports server-side from a locked template

### IoT Layer
- **Hardware:** Teltonika TST100 BLE temperature loggers inside cargo pods, paired via BLE to rider's phone, data relayed over LTE to MQTT broker
- **Cargo pod:** Custom-fabricated insulated box (Torin-Sifan motor housing supplier in JB), fits standard cargo e-bike rear rack
- **Bike hardware:** Giant Cargo E+ or Tern GSD S10 (leased fleet; both URA-compliant, <250W assisted)

### Integrations
- **POS/ERP webhook:** Standard REST webhook, JSON payload, documented for Lightspeed and Square out of the box
- **SFA compliance format:** PDF template co-developed with SFA (planned; provisional format based on existing SFA Annex C food delivery log requirements)
- **Maps:** Mapbox GL JS (web), Mapbox React Native SDK (rider app) — chosen over Google Maps for better GeoJSON zone overlay support and cycling-specific routing

### Infrastructure
- AWS ap-southeast-1 (Singapore region) for all compute and storage — data residency requirement for SFA compliance
- GitHub Actions CI/CD
- Sentry for error monitoring
- PostHog for product analytics

---

## 3. User Flow (Step-by-Step)

### Flow A: Business Customer Books a Delivery

1. Customer logs into Portway Dashboard (web or mobile)
2. Selects "New Delivery" — enters pickup address (their cold store or stall), dropoff address, product category (fresh fruit / dairy / charcuterie / other), declared weight, and preferred 2-hour delivery window
3. System checks: is dropoff in a serviced zone? Is requested window available given current fleet capacity? Shows price quote and estimated rider arrival time
4. Customer confirms and pays (card on file or invoiced monthly for subscribers)
5. System assigns delivery to optimal rider based on current location, route load, and cargo pod temperature status
6. Rider receives push notification with pickup details

### Flow B: Rider Executes Delivery

1. Rider opens app, accepts assigned delivery
2. Navigates to pickup via cycling-optimised route (avoids pedestrianised motor zones)
3. At pickup: scans product QR (from customer's own label) or manually enters SKU; app confirms cargo pod is at target temperature; loads goods
4. In-transit: app silently logs temperature every 60 seconds via BLE; rider follows turn-by-turn
5. At dropoff: takes photo of delivered goods at door, scans customer QR code on door/buzzer panel (pre-registered) or enters manual confirmation code provided by customer
6. App uploads delivery record; compliance report auto-generated in background

### Flow C: Consumer Receives and Verifies

1. Recipient receives goods with a Portway-branded card (or retailer white-label card) with unique QR code
2. Scans QR on phone — no app install required
3. Sees: rider name, handler certification number, temperature graph from cold store to door, delivery timestamp, product description
4. Optional: shares "cold chain verified" badge to Instagram/WhatsApp (retailers love this for premium positioning)

---

## 4. Brand Guidelines

### Name
**Portway**
- Etymology: "port" (gateway, trade, Singapore's identity as a port city) + "way" (path, cycling route, method)
- Available as .com and .sg (verified available as of product design date)
- Tagline: *The last hundred metres, handled.*

### Logo Concept
- Wordmark: "Portway" in a modified geometric sans (Neue Haas Grotesk or Söhne), with the "o" in "Port" replaced by a minimal top-down cycle wheel icon — a circle with three spokes
- No flag iconography in primary mark (pirate spirit is the internal cultural DNA, not the external brand)
- Internal culture artifact: a small skull-and-crossed-spokes sticker on every cargo pod — riders only, not customer-facing

### Colour Palette
| Name | Hex | Use |
|---|---|---|
| Portway Teal | #0D7377 | Primary brand, CTA buttons, app nav |
| Cold White | #F4F9F9 | Backgrounds, cards |
| Cargo Slate | #2E3A3F | Body text, headings |
| Temperature Amber | #E8A838 | Alerts, temperature breach warnings |
| Compliance Green | #3DBE7A | Success states, verified badges |

Palette rationale: teal signals freshness and Singapore's green corridor ambitions; amber creates instant visual urgency for temperature alerts without using aggressive red; green anchors compliance and verification states.

### Typography
- **Display/Headings:** Sohne (Klim Type Foundry) — confident, precise, slightly industrial; suits the logistics-meets-premium-food positioning
- **Body/UI:** Inter — legible at small sizes, excellent on mobile screens in high-ambient-light outdoor conditions (rider app must be readable in Singapore sunlight)
- **Data/Tables (compliance reports):** IBM Plex Mono — communicates precision and auditability in temperature logs and timestamps

### Tone of Voice
- Direct. Short sentences. No filler.
- Technically credible without being cold.
- A slight wit is acceptable ("Cold chain, warm service") but never forced.
- When writing to food businesses: speak as a compliance partner, not a delivery app.
- When writing to consumers: speak as a premium experience, not a logistics company.
- Forbidden: "seamless", "cutting-edge", "revolutionise", "end-to-end solution."

---

## 5. MVP Development Timeline

### Phase 0 — Foundation (Weeks 1–6)
*Goal: validated tech stack, first bike instrumented, legal entity live*
- Incorporate Portway Pte Ltd, open DBS business account
- File for URA last-mile logistics operator registration
- Procure 2 Tern GSD S10 e-bikes and 2 Teltonika TST100 sensors
- Build core backend: Fastify API, PostgreSQL schema, MQTT broker integration
- Build rider app MVP: route display, BLE sensor pairing, photo confirmation
- Internal testing with 2 developer-riders on Tiong Bahru routes
- Deliverable: working cold-chain log from bike to database

### Phase 1 — Pilot (Weeks 7–14)
*Goal: 3 paying business customers, 5 riders, 50 deliveries logged with zero SFA-compliance gaps*
- Recruit 5 riders; complete SFA food handling certification (2-day course, SGD 80/rider)
- Onboard 3 beta customers from specialty food network (personal introductions required; no paid acquisition yet)
- Build customer dashboard MVP: booking, live tracking, compliance report download
- Build Portway Verify QR consumer page
- Run 50 real deliveries; capture temperature logs, photo evidence, customer feedback
- Identify and fix top 3 operational failure modes
- Deliverable: 50 deliveries, 100% SFA-compliant documentation, NPS from customers

### Phase 2 — Revenue (Weeks 15–24)
*Goal: 20 business customers, 12 riders, SGD 15K MRR*
- Launch formal onboarding funnel (referral-first; target Singapore Food Manufacturers Association members)
- Expand fleet to 8 bikes; add third district (Kampong Glam)
- Launch SaaS subscription billing (Stripe)
- Apply for Enterprise Singapore Startup SG Founder grant and URA Zero-Emission Logistics pilot scheme
- Hire first ops coordinator (SGD 3,500/month)
- Deliverable: SGD 15K MRR, 12 employed riders, operational in 3 districts

### Phase 3 — Scale Preparation (Weeks 25–36)
*Goal: Series A readiness, 20 bikes, SGD 35K MRR, expansion playbook documented*
- Expand to full 5 target districts
- Build API webhook integration (Lightspeed + Square)
- Complete SFA compliance template co-development (formal submission)
- Document Penang and KL market entry requirements
- Prepare investor deck and data room
- Deliverable: Series A raise of SGD 1.5–2M targeting Month 18 close

---

## 6. Risk Register (Top 3)

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| URA changes cycling rules in target districts | Low | High | Maintain active relationship with URA innovation office; diversification to non-pedestrianised premium zones as backup |
| Rider retention: competitors poach trained SFA-certified cyclists | Medium | Medium | Non-compete clause (6 months, Singapore-compliant), above-market pay, rider equity scheme from Month 12 |
| Temperature breach triggers SFA enforcement action against a customer | Low | High | Real-time breach alert triggers automatic abort protocol; Portway indemnity clause in customer contract covers first SGD 5K of product loss |
