# 04 — Solution Design

## LuxStroke: Environmental-Aware Performance Intelligence for Open-Water Rowers

---

### What It Is

LuxStroke is a hardware-software subscription platform that attaches to any existing rowing wearable or boat-mounted GPS unit and adds a dedicated **Environmental Context Layer (ECL)** to training data. The physical component is a coin-sized, waterproof, clip-on sensor module (the *LuxStroke Puck*) that captures ambient light intensity, colour temperature, water surface reflectivity (via a downward-facing photodiode), and air temperature. It pairs over Bluetooth Low Energy to a companion iOS/Android app and syncs with the athlete's existing training log (Garmin Connect, TrainingPeaks, Strava, Concept2 Logbook).

The software layer does three things:

1. **Session Tagging**: Every training session is automatically tagged with an Environmental Load Score (ELS), a composite index of luminosity deficit (how far below daylight conditions the session occurred), lunar phase contribution, cloud cover, and duration of low-light exposure. The ELS is expressed as a simple 1 to 10 number displayed alongside conventional load metrics.

2. **Physiological Correlation Engine**: Over 8 to 12 weeks of use, the app builds a personalised model correlating ELS with the athlete's HRV recovery signature, perceived exertion ratings, and performance output (pace per 500m or watts, depending on boat type). It surfaces insights such as: "Your stroke rate variability increases 18% in sessions with ELS above 7. Your next-day HRV drops an average of 6 ms after these sessions. Your current Wednesday pre-dawn sessions are being treated in your training plan as equivalent to your Saturday daylight rows. They are not."

3. **Adaptive Periodisation Nudges**: The app integrates with TrainingPeaks and Garmin Training Plans to suggest recovery adjustments after high-ELS sessions. Not prescriptive coaching, but data-grounded flags: "Consider shifting Thursday's strength session to Friday based on tonight's ELS."

---

### Who Provides It

**Provider type:** Seed-stage sports technology startup, ideally founded by a combination of a sport scientist (academic background in chronobiology or exercise physiology) and a hardware/embedded systems engineer with wearables experience.

**Ideal founding geography:** Dublin, Amsterdam, or Stockholm, each with strong rowing club density, access to university sport science departments for research partnerships, and proximity to the target customer segment.

**Not a government or NGO play.** The problem is commercially solvable and the customer is willing to pay. A non-profit or public health framing would dilute the product identity and slow iteration cycles.

---

### Core Value Proposition

*LuxStroke makes your night rows visible — not to your coach, but to your data.*

For the masters rower doing pre-dawn river sessions in November, LuxStroke is the first tool that acknowledges those sessions are physiologically harder than the numbers suggest, and adjusts the rest of the training week accordingly.

---

### Key Differentiators

| Dimension | LuxStroke | Existing tools (Garmin/TP/Strava) |
|---|---|---|
| Environmental context | Measured and modelled | Ignored entirely |
| Lunar/astronomical data | Integrated automatically | Not present |
| Target user | Club/masters open-water rower | Primarily elite or running/cycling |
| Personalised ELS model | Builds over time per athlete | Generic load algorithms |
| Hardware footprint | 12g clip-on puck, 6-week battery | None (relies on phone/watch only) |
| Data portability | Exports to TrainingPeaks, Strava | Native only |

---

### Business Model

**Revenue streams (in order of launch sequence):**

1. **Hardware sale — LuxStroke Puck**: One-time purchase, retail price 89 EUR. Low margin at launch (target 40%), used primarily as customer acquisition and retention anchor. Designed for 3-year product lifespan with firmware updates.

2. **Software subscription — LuxStroke Pro**: 9.99 EUR/month or 79 EUR/year. Unlocks the Physiological Correlation Engine, adaptive periodisation nudges, historical ELS analytics, and coach-sharing dashboard. Free tier provides basic session tagging only.

3. **Club and squad licences**: 199 EUR/year per squad (up to 20 athletes). Adds aggregate ELS visibility for coaches. Primary route to growing club word-of-mouth and rowing federation partnerships.

4. **Research data partnerships (year 3+)**: Anonymised, aggregated ELS and biometric datasets sold to sport science researchers and national rowing federations. GDPR-compliant opt-in. Estimated 15 to 25 EUR per athlete-year in aggregate research licensing value at scale.

**Unit economics target (year 2):**
- LTV per customer: 380 EUR (hardware + 3 years subscription)
- CAC: 55 EUR (primarily through rowing club partnerships and federation co-marketing)
- LTV:CAC ratio: ~7x
- Gross margin (blended hardware + software): 62%

**Funding requirement for MVP to market:** 650,000 EUR seed round covering hardware prototyping (3 iterations), firmware development, app development, regulatory compliance (CE marking for sensor module), and 6-month go-to-market in 3 pilot clubs (UK, Ireland, Germany).
