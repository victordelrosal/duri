# 03 — Problem Statement

## The Problem: Night Training is a Data Black Hole for Serious Amateur Rowers

### Core Problem

Across Eastern Europe, Scandinavia, the British Isles, and rural regions of North America and Australia, an estimated 400,000 to 600,000 club-level and masters rowers train on open water in low-light conditions — before dawn, after dusk, or under natural night sky in summer latitudes. These sessions are systematically unmonitored.

Existing rowing performance tools (Concept2 ergometers, Garmin Forerunner GPS watches, CrewNerd apps, Nielsen-Kellerman SpeedCoach units) are built for controlled, visible-environment conditions. They measure pace, stroke rate, and power output. None of them account for how environmental luminosity, water surface reflectivity, or absence of fixed visual reference points alters the psychophysiological load of a training session. A 20-kilometre row on an unlit Belarusian marsh tributary at 04:30 in October is physiologically and cognitively nothing like the same distance on a floodlit 2,000-metre course, but training management systems treat them identically.

The result: coaches and athletes make periodisation decisions using fundamentally incomplete data. They underestimate recovery requirements after nocturnal or low-visibility sessions, misattribute performance variance, and miss a genuine performance optimisation signal hidden in the relationship between environmental conditions and athlete psychophysiology.

### Customer Segment (Narrow and Specific)

**Masters rowers (age 35 to 65) training at club level in latitudes above 50°N, with a training volume of 4 to 7 sessions per week, at least 2 of which occur in low-light conditions from October through March.**

This segment is chosen because:
- Masters rowers have higher disposable income than junior athletes, making them commercially viable as a primary customer.
- They are highly self-directed in training management (many self-coach or use remote coaching), making them active consumers of performance data.
- Their physiology is meaningfully more sensitive to environmental stressors (cortisol regulation, sleep-training interaction, recovery windows) than younger athletes, amplifying the problem.
- They train year-round in conditions that generate the maximum amount of low-light rowing hours.
- They are underserved by existing sports tech, which skews toward running, cycling, and elite-level rowing infrastructure.

**Estimated segment size:** Approximately 85,000 to 120,000 individuals in the UK, Ireland, Germany, Poland, Belarus, Sweden, Norway, Canada, and New Zealand alone. Self-organised through national rowing federations and club networks. Average annual spend on training tech: 300 to 800 EUR/USD.

### Why This Problem Is Actionable Now

Three converging conditions make this solvable in 2026 in a way it was not five years ago:

1. **Affordable multi-modal wearables** — Consumer-grade HRV monitors, ambient light sensors, and GPS units can now be combined at a hardware cost below 120 EUR per unit.

2. **Edge ML for environmental sensing** — On-device inference is now powerful enough to correlate ambient luminosity readings, stroke rate telemetry, and heart rate variability in real time without requiring a cellular connection on the water.

3. **Open atmospheric data APIs** — Lunar phase, astronomical twilight, cloud cover, and surface reflectivity models are freely available via OpenWeatherMap, USNO, and ESA Copernicus APIs, enabling automatic environmental context tagging of every session without manual input from athletes.

### What Is Not Being Asked

This is not a safety product. It is not a navigation aid. It is not a substitute for head torches or buddy systems. It is purely a **performance intelligence product** that treats environmental context as a first-class training variable.
