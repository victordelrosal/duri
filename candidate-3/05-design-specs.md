# 05 — Design Specifications

## LuxStroke — Full Product Specifications

---

## 1. Key Features List

### Hardware: LuxStroke Puck (v1.0)
- **Ambient light sensor**: VEML7700 (Vishay), range 0 to 120,000 lux, resolution 0.0036 lux at low gain — captures the difference between full moon (0.05 lux) and pre-dawn twilight (5 lux) with precision
- **Downward photodiode**: measures water surface reflectivity index for detecting fog, chop, and ice conditions
- **Temperature/humidity sensor**: Bosch BME280, for environmental load context
- **IMU**: 6-axis (accelerometer + gyroscope) for boat motion and stroke rate validation independent of GPS
- **BLE 5.0 radio**: 30m range, 6-week battery life at 2 sessions/day on CR2477 coin cell
- **Form factor**: 34mm diameter, 8mm thick, 12g, IP68 waterproof to 5m, UV-stabilised polycarbonate shell
- **Mounting**: friction-clip for gunwale, rigger bracket, or PFD strap
- **Firmware OTA**: updates delivered over BLE from the companion app

### Mobile App: LuxStroke (iOS 16+ / Android 13+)
- **Session auto-detection**: detects rowing motion via BLE Puck IMU and initiates session logging without manual start
- **Environmental Load Score (ELS)**: real-time display during session (0.1 to 10.0 scale), visible on phone lock screen widget
- **Lunar phase overlay**: pulls USNO lunar phase API on session start; displays moon phase, rise/set time, and surface illuminance estimate for the athlete's GPS coordinates
- **Live stroke rate**: derived from IMU, displayed alongside standard GPS pace
- **Session timeline**: post-session visual timeline showing ELS variation across the row, correlated with pace and HR data (if HR wearable connected)
- **Correlation Engine** (Pro): 8-week personalised model; surfaces top 3 ELS-performance patterns for the athlete
- **Periodisation nudges** (Pro): push notifications 90 minutes after a high-ELS session with specific recovery suggestions
- **Coach dashboard** (Pro): shareable read-only link to athlete's ELS history and correlation summary
- **Integrations**: Garmin Connect IQ (data field), TrainingPeaks (custom metric import), Strava (activity tagging via description append), Concept2 Logbook (API webhook)
- **Offline mode**: full session capture without cellular; syncs on next connection

---

## 2. Technical Architecture Overview

```
[LuxStroke Puck]
    BLE 5.0
        |
[Mobile App — React Native]
    |           |
[Local SQLite] [Background sync]
    |               |
[LuxStroke API — Node.js / Fastify]
    |
[PostgreSQL (TimescaleDB extension)]
    |           |           |
[ML Service]  [Astro API]  [Weather API]
(Python/       (USNO +      (OpenWeather
 scikit-learn) HORIZONS)    Copernicus)
    |
[Correlation Engine — per-athlete model]
    |
[TrainingPeaks / Garmin / Strava webhooks]
```

**Infrastructure:**
- Hosted on Railway.app (managed Postgres) + Cloudflare Workers (edge API caching for lunar/weather data)
- ML models: lightweight scikit-learn regression models serialised as ONNX, executed server-side per athlete on nightly batch jobs (not real-time inference)
- Data residency: EU region only (Frankfurt). GDPR Article 25 compliant by design — no PII in the ML training pipeline; athlete IDs are hashed pseudonyms
- Sensor firmware: written in C using Zephyr RTOS on Nordic nRF52840 SoC

**Key data schema (simplified):**
- `sessions`: id, athlete_id, start_ts, end_ts, gps_trace, els_score, moon_phase, cloud_cover_pct, ambient_lux_mean, ambient_lux_min, water_reflectivity_mean
- `strokes`: session_id, timestamp, rate, imu_quality_flag
- `athlete_models`: athlete_id, model_version, els_hr_slope, els_hrv_delta_mean, generated_at
- `nudges`: athlete_id, session_id, nudge_type, delivered_at, dismissed_at

---

## 3. User Flow (Step-by-Step)

**Onboarding (first use):**
1. Athlete downloads app, creates account (email + rowing profile: boat type, club, typical training times)
2. App prompts to pair LuxStroke Puck via BLE — searches, pairs in under 15 seconds
3. App requests permission to connect existing training platforms (Garmin/TP/Strava OAuth)
4. Short calibration row prompted: 10 minutes on water, daytime, to baseline the reflectivity sensor for that waterway
5. Onboarding complete. App shows current moon phase card and next predicted high-ELS training window

**Per-session flow:**
1. Athlete places Puck on boat (clip-on, 5 seconds)
2. App detects motion via BLE within 60 seconds of launching the shell; session auto-starts. No button press required.
3. Lock screen widget shows live ELS (updates every 30 seconds), current stroke rate, and elapsed time
4. At session end (motion stops for 3 minutes), app surfaces a 30-second post-session card: ELS summary, RPE prompt (1 tap, 1 to 10 scale), one-line contextual observation ("Tonight's ELS: 7.4 — higher than your 8-week average of 4.1")
5. Session syncs to backend; integrations push to connected platforms within 2 minutes

**Insight delivery (Pro, weekly):**
1. Every Sunday evening, app delivers a "Week in Light" summary card: 7-day ELS trend, standout session, one personalised pattern from the Correlation Engine if sufficient data exists
2. If a nudge is triggered (post high-ELS session), it arrives as a push notification with a single action: "Adjust Thursday session" — opens a pre-filled message the athlete can copy to their coach, or a direct TrainingPeaks adjustment suggestion

---

## 4. Brand Guidelines

**Product Name:** LuxStroke

*"Lux"* references both the SI unit of illuminance (scientifically precise, signals what the product actually measures) and the Latin root for light (anchors the product emotionally in the night-training experience). *"Stroke"* is unambiguously rowing. The compound is unusual enough to be memorable and googleable. No trademark conflicts identified at filing.

**Brand Voice:**
- Precise without being clinical
- Calm without being passive
- Speaks to athletes who read training manuals for pleasure, not reluctantly
- Never uses the word "revolutionary" or "smart" unironically
- Tone models: British Rowing technical bulletins crossed with Rapha brand copy

**Tagline:** *Train in the dark. See in the data.*

**Colour Palette:**

| Role | Name | Hex | Usage |
|---|---|---|---|
| Primary | Marsh Midnight | #0D1B2A | App backgrounds, Puck hardware body |
| Accent | Lunar Silver | #C9D4DC | Primary interactive elements, data lines |
| Signal | Amber Wake | #E8A838 | ELS score display, high-load alerts |
| Neutral | Alder Fog | #7A8B99 | Secondary text, inactive states |
| White | Clean Water | #F4F7F9 | Card backgrounds, readouts |

**Typography:**
- **Headlines / ELS numerals:** Inter Display, weight 700 — chosen for numerical legibility in low light on OLED screens
- **Body / insights copy:** Inter, weight 400/500
- **Data labels / session metadata:** JetBrains Mono, weight 400 — monospaced for aligned telemetry columns
- **No serif typefaces in UI** — reserved for long-form marketing materials only (website editorial, investor deck)

**Hardware aesthetic:**
- Matte Marsh Midnight polycarbonate body
- Single flush-mounted Lunar Silver ring LED (status indicator only: solid = recording, pulse = syncing, off = standby)
- No brand logo on Puck hardware body — embossed wordmark only, recessed, not painted
- Packaging: recycled kraft card, single ink (Marsh Midnight), no plastic

---

## 5. MVP Development Timeline

### Phase 0 — Foundation (Weeks 1 to 6)
**Goal:** Working sensor firmware + raw data capture to mobile app

- Weeks 1 to 2: Hardware component sourcing, nRF52840 dev board prototyping, VEML7700 and BME280 integration
- Weeks 3 to 4: Zephyr RTOS firmware — BLE advertising, sensor polling at 1 Hz, raw data packet structure
- Weeks 5 to 6: React Native app shell — BLE pairing flow, raw session data display, local SQLite persistence

**Milestone:** 3 internal team members can complete a real session with raw data captured end-to-end

### Phase 1 — ELS Engine (Weeks 7 to 14)
**Goal:** ELS score calculation + lunar/weather API integration

- Weeks 7 to 9: ELS algorithm v1 implemented in Python service; USNO and OpenWeatherMap API integration; ELS displayed in app post-session
- Weeks 10 to 11: Session timeline view built; Strava and Garmin Connect OAuth integrations
- Weeks 12 to 14: TrainingPeaks custom metric webhook; post-session RPE capture; "Week in Light" summary card

**Milestone:** 10 beta athletes (internal + recruited from 2 rowing clubs) using the product weekly

### Phase 2 — Correlation Engine (Weeks 15 to 22)
**Goal:** Personalised physiological model after 8-week baseline

- Weeks 15 to 17: Backend ML pipeline — per-athlete regression model training on nightly batch, ONNX serialisation
- Weeks 18 to 20: In-app correlation insights display; nudge engine and push notification delivery
- Weeks 21 to 22: Coach dashboard (read-only shareable link); club squad licence admin flow

**Milestone:** 30-day retention rate above 60% in beta cohort; at least 5 athletes reporting behaviour change based on ELS data

### Phase 3 — Hardware Finalisation and Regulatory (Weeks 23 to 32)
**Goal:** CE-marked production-ready Puck, manufacturing partner selected

- Weeks 23 to 26: Industrial design finalisation; tooling quotations from 3 contract manufacturers (Poland, Czech Republic, Taiwan)
- Weeks 27 to 29: CE marking pre-compliance testing (EMC, RoHS, IP68 validation)
- Weeks 30 to 32: Manufacturing partner selected; 500-unit pilot production run ordered

**Milestone:** CE Declaration of Conformity filed; 500 units on order

### Phase 4 — Closed Launch (Weeks 33 to 40)
**Goal:** Revenue-generating launch to 3 pilot clubs, press and federation outreach

- Weeks 33 to 35: App store submissions (iOS and Android); Puck fulfilment logistics (Shopify integration, EU warehouse)
- Weeks 36 to 38: Pilot club launches: Tideway Scullers (London), Skibbereen Rowing Club (Ireland), RC Potsdam (Germany); co-branded club discount codes
- Weeks 39 to 40: First investor update with real retention and NPS data; open waitlist for general availability

**Milestone:** 250 paying customers, MRR above 2,000 EUR (hardware + subscriptions), NPS above 45

### Phase 5 — General Availability and Growth (Weeks 41 to 52)
**Goal:** 1,000 customers, rowing federation partnership, Series A prep

- Weeks 41 to 46: PR campaign targeting rowing media (RowingCelebrity, RowingNation, British Rowing Magazine); influencer seeding to masters world championship circuit
- Weeks 47 to 50: Rowing federation partnership outreach (British Rowing, Rowing Ireland, DRV Germany) for squad licence pilots
- Weeks 51 to 52: Year-1 retrospective; Series A narrative refinement; research data partnership term sheets with 2 sport science universities

**Milestone:** 1,000 active customers, 3 federation conversations in pipeline, 12-month retention data available for Series A deck

---

**Total MVP to General Availability:** 52 weeks from founding team assembled
**Headcount at launch:** 4 people (2 engineers, 1 sport scientist, 1 founder/commercial)
**Capital deployed by GA:** 580,000 to 650,000 EUR
