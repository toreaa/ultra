# Ultrarunning Platform - Complete Project Brief

**For: New Claude Code Development Session**
**Date:** 6. November 2025
**Status:** Ready to Start Development

---

## 🎯 Project Overview

Vi skal bygge **en plattform for ultraløpere** som løser problemer ingen andre apper adresserer. Start med enkle, gratis verktøy for å validere etterspørsel, deretter utvide til full plattform.

**Kjerneverdien:** "Den eneste appen bygget spesifikt for ultraløpere, av ultraløpere."

---

## 👤 Hvem Bygger Dette

**Prosjekteier:**
- Ultraløper selv (dogfooding - bruker produktet personlig)
- Teknisk bakgrunn (kan kode)
- Begrenset kapital (<€10k)
- Lite salgserfaring
- Jobber på fritid (variabel tid tilgjengelig)

**Motivasjon:**
- Primært: Bygge noe nyttig for ultraløp-communityet
- Sekundært: Potensielt sideinntekt (€2-5k/måned om 3-5 år)
- **IKKE** målet: Bli rik raskt eller venture-scale

---

## 📋 Hva Skal Bygges - Faseinndeling

### **FASE 1: Validering (Uker 1-12)** ← VI ER HER NÅ

**Mål:** Validere at folk faktisk vil bruke dette FØR vi bygger full plattform

**Hva bygges:**
1. **GI Distress Tracker** (Mage-problem tracker)
   - Logg mat/drikke under lange løp
   - Logg magesymptomer (kvalme, kramper, energinivå)
   - Se korrelasjoner: "Gu Gels gir meg kvalme ved km 50+"

2. **Cutoff Calculator** (Cutoff-kalkulator)
   - Input: Løpsdistanse, aid station-distanser, cutoff-tider
   - Output: Nødvendig pace mellom hver stasjon
   - Real-time: "Du må løpe 8 min/km neste 10km for å nå cutoff"

**Hvorfor disse to?**
- **GI tracker:** Eksisterer IKKE noe sted - helt åpent felt
- **Cutoff calc:** Finnes på web, men ikke integrert i app
- **90% av ultraløpere** får mageproblemer - #1 årsak til DNF
- Løser AKUTTE problemer folk har NÅ

**Timeline:**
- Uke 1-2: Bygg GI Tracker (4 uker total tid)
- Uke 3-4: Bygg Cutoff Calculator (3 uker total tid)
- Uke 5-7: Polering, beta-testing, lansering
- Uke 8-12: Validering, samle data

**Kostnader:** €0-500 (hosting, domene)

**Suksesskriterier (Uke 12 - GO/NO-GO beslutning):**
Trenger 3 av 5:
- ✅ 1,000+ brukere i 90 dager
- ✅ 100+ e-post registreringer (10% konvertering)
- ✅ 50+ brukere kommer tilbake 3+ ganger
- ✅ 15+ sier "ja, ville betalt"
- ✅ Organisk deling i r/ultrarunning, Facebook-grupper

**Hvis vi FEILER:** Stopp. Har bare brukt 7 uker og €0. Prøv noe annet.

**Hvis vi LYKKES:** Fortsett til Fase 2.

---

### **FASE 2: Plattform (Måned 7-12)** ← FREMTIDIG

**Bygges KUN hvis Fase 1 lykkes**

**Hva bygges:**
- Brukerkontoer (autentisering)
- Treningsdagbok (importer fra Strava/Garmin)
- Integrer GI tracker med treningsdagbok
- Freemium-modell: Gratis tier + Premium (€9.99/måned)

**Mål:** 30-50 betalende kunder, €300-500/måned

---

### **FASE 3-4: Vekst** ← FREMTIDIG (År 2-3)

**Kun hvis Fase 2 lykkes**
- Crew coordination (del live lokasjon med crew under løp)
- Treningsplaner (50K, 100-mile spesifikke)
- Native mobile apps (iOS + Android)
- Sosiale features

**Mål:** 400-500 betalende, €4-5k/måned (År 5)

---

## 🎨 Produktvisjon - Hva Gjør Oss Annerledes

### Konkurrenter og Deres Svakheter

| App | Pris | Problem |
|-----|------|---------|
| **TrainingPeaks** | $20/måned | Dyrt, ikke ultra-spesifikt |
| **Strava** | $12/måned | Ikke ultra-spesifikt, sosial fokus |
| **Intervals.icu** | Gratis | Generisk treningsdagbok |
| **Vert.run** | $25/måned | Kun coaching, ikke verktøy |

**Hva INGEN har:**
- ❌ GI Distress Tracker
- ❌ Integrert Cutoff Calculator
- ❌ Crew Coordination
- ❌ Ultra-først design (alt bygget for 50K-100+ mile)

**Vår fordel:**
1. **First-mover** på GI tracking
2. **Bygget AV ultraløpere** (ikke generalister)
3. **Community-drevet** (vi ER brukerne)
4. **Rettferdig prising** (€10/måned vs €20/måned)

---

## 💻 Teknologiske Valg

### **Mobile Framework: React Native med Expo** ✅ ANBEFALT

**Hvorfor React Native:**
- Raskest å bygge (JavaScript/TypeScript)
- Expo gjør deployment ENKLERE (ingen Xcode/Android Studio nødvendig)
- Stort community, mange libraries
- Kan teste umiddelbart (Expo Go app)
- Gratis hosting for app-oppdateringer

**Alternativ vurdert:** Flutter (bra, men nytt språk å lære = tregere)

**Installasjon:**
```bash
npx create-expo-app ultrarunning-platform
cd ultrarunning-platform
npx expo start
```

---

### **Backend: Supabase** ✅ ANBEFALT

**Hva er Supabase:**
- PostgreSQL database (managed)
- Autentisering (email, social login)
- File storage (for bilder)
- Real-time subscriptions
- Alt managed, ingen server å drifte

**Hvorfor Supabase:**
- **Gratis tier:** 500MB database, 1GB storage, 50,000 monthly active users
- PostgreSQL = SQL (enklere for relasjonsdata enn NoSQL)
- Kan self-hoste senere (ikke låst inn)
- Gode docs, aktiv community

**Alternativ vurdert:**
- Firebase (NoSQL = vanskeligere for komplekse spørringer)
- Custom Node.js backend (for mye arbeid for Fase 1)

**Setup:**
1. Opprett Supabase-konto: supabase.com
2. Lag nytt prosjekt
3. Installer: `npm install @supabase/supabase-js`
4. Konfigurer med API keys

---

### **Hosting: Vercel (for web dashboard)** ✅ ANBEFALT

**Hvis du bygger web-versjon:**
- Gratis hosting
- Auto-deploy fra GitHub
- Perfekt for Next.js

---

### **Full Stack Oversikt**

```
┌─────────────────────────────────────┐
│   MOBILE APP (React Native/Expo)   │
│   - GI Tracker screens              │
│   - Cutoff Calculator screens       │
│   - (Later: Training log, profiles) │
└──────────────┬──────────────────────┘
               │
               │ API calls
               ▼
┌─────────────────────────────────────┐
│        SUPABASE BACKEND             │
│   - PostgreSQL Database             │
│   - Authentication                  │
│   - File Storage (photos)           │
│   - Real-time sync                  │
└─────────────────────────────────────┘
```

---

### **Database Schema (Fase 1)**

```typescript
// GI Log Entry
interface GILogEntry {
  id: string
  user_id: string  // null for Fase 1 (no auth yet)
  created_at: timestamp

  // Workout info
  workout_type: 'training' | 'race'
  distance_km: number
  duration_minutes: number
  elevation_gain_m: number

  // Foods consumed
  foods: Array<{
    name: string
    time_consumed: timestamp  // when during workout
    amount: string
    category: 'gel' | 'bar' | 'real_food' | 'drink'
  }>

  // Symptoms
  nausea_level: number        // 0-10 scale
  cramping_level: number      // 0-10 scale
  energy_level: number        // 0-10 scale
  notes: string
}

// Race for Cutoff Calculator
interface Race {
  id: string
  name: string
  distance_km: number
  aid_stations: Array<{
    name: string
    distance_from_start_km: number
    cutoff_time_minutes: number  // minutes from race start
    elevation_m: number
  }>
}

// Cutoff Calculation Result
interface CutoffResult {
  race_id: string
  current_pace_min_per_km: number
  projected_finish_time: timestamp

  stations: Array<{
    name: string
    distance_to_station_km: number
    required_pace_min_per_km: number
    arrival_time: timestamp
    cutoff_time: timestamp
    margin_minutes: number
    status: 'safe' | 'close' | 'danger'  // green/yellow/red
  }>
}
```

---

## 🗂️ GitHub Repository Struktur

```
ultrarunning-platform/
├── README.md                    # Prosjektoversikt
├── package.json
├── .gitignore
│
├── app.json                     # Expo config
├── babel.config.js
│
├── src/
│   ├── screens/                 # App screens
│   │   ├── GITracker/
│   │   │   ├── GILogScreen.tsx
│   │   │   ├── GIHistoryScreen.tsx
│   │   │   └── GIInsightsScreen.tsx
│   │   │
│   │   └── CutoffCalc/
│   │       ├── RaceInputScreen.tsx
│   │       └── ResultsScreen.tsx
│   │
│   ├── components/              # Reusable components
│   │   ├── FoodSelector.tsx
│   │   ├── SymptomSlider.tsx
│   │   └── PaceIndicator.tsx
│   │
│   ├── lib/                     # Utilities
│   │   ├── supabase.ts         # Supabase client
│   │   ├── calculations.ts     # Cutoff calc logic
│   │   └── storage.ts          # Local storage
│   │
│   ├── types/                   # TypeScript types
│   │   └── index.ts
│   │
│   └── constants/
│       ├── foods.ts            # Common ultra foods database
│       └── colors.ts
│
├── assets/                      # Images, fonts
│
└── docs/                        # Documentation
    ├── PRODUCT_PLAN.md
    ├── PHASE_1_REQUIREMENTS.md
    └── LAUNCH_PLAN.md
```

---

## 📱 Fase 1 Features - Detaljert

### **Feature 1: GI Distress Tracker**

**Brukerhistorier:**
1. Som ultraløper vil jeg **logge hva jeg spiser under trening** så jeg kan huske det til neste løp
2. Som ultraløper vil jeg **logge hvordan magen reagerer** så jeg kan se mønstre
3. Som ultraløper vil jeg **se korrelasjoner** mellom mat og symptomer over tid

**UI Flow:**
```
Home Screen
  ↓
[Log New Entry] button
  ↓
Workout Info Screen
- Type: Training / Race
- Distance: [slider] km
- Duration: [time picker]
- Elevation: [slider] m
  ↓
[Next] button
  ↓
Food Log Screen
- [Search foods] - database of 50-100 common ultra foods
- Selected foods list
- Time consumed (relative to workout start)
  ↓
[Next] button
  ↓
Symptoms Screen
- Nausea: [0-10 slider]
- Cramping: [0-10 slider]
- Energy: [0-10 slider]
- Notes: [text area]
  ↓
[Save] button
  ↓
History Screen
- List of past entries
- Click entry → see details
- Simple graphs: "Foods that caused issues"
```

**Data to Track:**
- Workout: type, distance, duration, elevation
- Foods: name, time consumed, amount, category (gel/bar/food/drink)
- Symptoms: nausea (0-10), cramping (0-10), energy (0-10), notes

**Foods Database (50-100 items):**
- Energy Gels: Gu, Maurten, SIS, Huma
- Bars: Clif, ProBar, Honey Stinger
- Real Food: Bananas, potatoes, PB&J, quesadillas, ramen
- Drinks: Tailwind, Scratch, Gatorade, Coke, pickle juice

**Phase 1 Simplifications:**
- No user accounts (data stored locally on device)
- No cloud sync
- Basic correlations (show foods that appeared when nausea >7)
- No AI/ML insights (just simple stats)

---

### **Feature 2: Cutoff Calculator**

**Brukerhistorie:**
1. Som ultraløper vil jeg **beregne nødvendig pace** for å nå cutoffs så jeg vet om jeg må løpe raskere
2. Som ultraløper vil jeg **se margin** ved hver aid station så jeg vet hvor mye tid jeg har
3. Som ultraløper vil jeg **få visuell indikasjon** (grønn/gul/rød) på min status

**UI Flow:**
```
Home Screen
  ↓
[Cutoff Calculator] button
  ↓
Race Selection Screen
- [Search existing races] or [Create custom]
  ↓
Race Input Screen (if custom)
- Race name
- Total distance
- Add Aid Stations:
  - Name
  - Distance from start
  - Cutoff time (HH:MM from start)
  - Elevation
  ↓
[Calculate] button
  ↓
Current Pace Input
- Your current pace (min/km)
- Or: Time at last aid station
  ↓
Results Screen
- Table showing each aid station:
  - Distance to station
  - Required pace
  - Estimated arrival time
  - Cutoff time
  - Margin (minutes before cutoff)
  - Status indicator (🟢🟡🔴)

- Visual timeline graph
- Advice: "Speed up!" or "You're on track"
```

**Calculations:**
```typescript
function calculateCutoffs(race, currentPace) {
  const results = []
  let currentTime = 0
  let currentDistance = 0

  for (const station of race.aidStations) {
    const distanceToStation = station.distance - currentDistance
    const timeToStation = distanceToStation / currentPace
    const arrivalTime = currentTime + timeToStation
    const margin = station.cutoffTime - arrivalTime

    let status = 'safe'
    if (margin < 15) status = 'danger'  // <15 min margin
    else if (margin < 30) status = 'close'  // 15-30 min margin

    results.push({
      stationName: station.name,
      distanceToStation,
      requiredPace: distanceToStation / (station.cutoffTime - currentTime),
      arrivalTime,
      cutoffTime: station.cutoffTime,
      margin,
      status
    })

    currentTime = arrivalTime
    currentDistance = station.distance
  }

  return results
}
```

**Pre-loaded Races (10-15 popular ultras):**
- Western States 100
- UTMB
- Hardrock 100
- Ultra-Trail du Mont-Blanc
- etc.

**Phase 1 Simplifications:**
- Assumes constant pace (no elevation adjustment)
- No GPS tracking (manual pace input)
- No real-time updates during race (static calculation)

---

## 🚀 Lansering & Distribusjon (Uke 7)

### **Hvor lanseres:**
1. **r/ultrarunning** (89k medlemmer)
   - Post tittel: "Built a free GI tracker for ultrarunners - feedback wanted"
   - Ærlig tone: "I'm an ultrarunner who got tired of tracking GI issues in spreadsheets"
   - Link til TestFlight (iOS) og Google Play Beta (Android)

2. **Facebook Ultrarunning Groups** (3-5 aktive grupper)
   - Same approach
   - Less cynical than Reddit, more supportive

3. **Ultrarunning forums**
   - ultrarunning.com
   - iRunFar comments section (on relevant articles)

### **Launch Post Template:**

```
Title: Built a Free GI Tracker for Ultrarunners - Would Love Feedback

Hey r/ultrarunning!

I'm an ultrarunner who DNF'd my last 100-miler because of GI issues
(classic, right?). Got tired of tracking food/symptoms in spreadsheets,
so I built a simple app to help figure out what works for me.

It's completely free and tracks:
- What you eat/drink during long runs
- How your stomach reacts (nausea, cramping, energy)
- Patterns over time ("Gu Gels give me nausea after km 50")

Also built a cutoff calculator that tells you the pace you need to
make each aid station cutoff (because math is hard at 3am on mile 80).

Looking for beta testers! Would love feedback from the community.

[TestFlight link] (iOS)
[Google Play Beta link] (Android)

Not trying to make money on this - just scratching my own itch and
hoping it helps others avoid the suffer-fest I had at [race name].

What features would make this actually useful for you?
```

### **Success Metrics å Spore:**

**Day 1-7:**
- TestFlight/Google Play downloads
- Reddit post upvotes/comments
- Email signups

**Week 2-4:**
- Daily/Weekly Active Users
- Return rate (how many come back?)
- Feature usage (GI tracker vs Cutoff calc)

**Week 5-12:**
- Total users
- Email list growth
- User feedback themes
- Willingness to pay (survey at week 8)

---

## 💰 Kostnader & Økonomi

### **Fase 1 Kostnader (Uke 1-12):**

| Item | Kostnad |
|------|---------|
| Supabase (free tier) | €0 |
| Expo (free tier) | €0 |
| Domene (ultrarun.tools) | €15/år |
| Apple Developer Account | €99/år (for iOS TestFlight) |
| Google Play Developer | €25 one-time (for Android) |
| **Total År 1** | **€139** |

**Kan reduseres til €0 hvis:**
- Hopper over domene (bruk Expo-lenke direkte)
- Starter kun med Android (hopp over iOS til senere)

---

### **Fase 2+ Økonomi (FREMTIDIG):**

**Pricing:**
- Gratis tier: GI tracker (siste 10 entries), Cutoff calc (unlimited)
- Premium: €9.99/måned eller €99/år

**Konverteringsantagelser:**
- 10% free → paid conversion (konservativt, typisk er 2-5%)
- €140 LTV (17 måneder gjennomsnittlig retention)
- €0-30 CAC (organisk vekst via community)

**Revenue Projections:**
- År 1: 50 betalende = €6,000/år
- År 3: 250 betalende = €30,000/år
- År 5: 500 betalende = €60,000/år

**Dette er en livsstilsbedrift, ikke venture-scale.**

---

## ✅ Neste Steg - Hva Gjøres NÅ

### **I KVELD (Day 0):**
1. Opprett GitHub repo: `ultrarunning-platform`
2. Initialiser Expo app: `npx create-expo-app ultrarunning-platform`
3. Sett opp Supabase-konto
4. Kjør app på telefon via Expo Go

### **DENNE UKA (Day 1-7):**
1. Definer database schema i Supabase
2. Opprett foods database (50-100 items)
3. Bygg første screen: GI Log input form
4. Test basic data flow: Input → Supabase → Display

### **UKE 1-2:**
Komplett GI Tracker (alle screens, basic funksjonalitet)

### **UKE 3-4:**
Komplett Cutoff Calculator

### **UKE 5-7:**
Polish, beta testing, forberede lansering

### **UKE 8-12:**
Validering, samle feedback, GO/NO-GO beslutning

---

## 🎯 GO/NO-GO Beslutning (Uke 12)

**FORTSETT til Fase 2 hvis (3 av 5):**
- ✅ 1,000+ brukere
- ✅ 100+ email signups
- ✅ 50+ repeat users
- ✅ 15+ willing to pay
- ✅ Organic sharing

**STOPP hvis (2 av 4):**
- ❌ <500 brukere
- ❌ <50 emails
- ❌ <25 repeat users
- ❌ <5 willing to pay

**Hvis STOPP:** Har bare brukt 7 uker og €139. Analyser hva som ikke fungerte. Prøv noe annet eller pivot.

**Hvis FORTSETT:** Start Fase 2 - bygg brukerkontoer og treningsdagbok.

---

## 📚 Viktige Lenker & Ressurser

**Teknologi:**
- Expo docs: https://docs.expo.dev/
- Supabase docs: https://supabase.com/docs
- React Native docs: https://reactnative.dev/

**Community:**
- r/ultrarunning: https://reddit.com/r/ultrarunning
- Facebook: Søk "ultrarunning" groups
- UltraSignup (race calendar): https://ultrasignup.com

**Inspirasjon (Lignende apper):**
- Strava (men ikke ultra-spesifikk)
- TrainingPeaks (dyrt, komplekst)
- Final Surge (gratis treningsdagbok)

---

## 💭 Filosofi Bak Prosjektet

**Hvorfor bygger vi dette:**
1. Vi ER ultraløpere - vi har disse problemene
2. Ingen andre løser dem
3. Vi kan bygge det selv
4. Vi vil hjelpe communityet

**Hva dette IKKE er:**
- ❌ Get-rich-quick scheme
- ❌ Venture-scale startup
- ❌ "Disruptive" tech

**Hva dette ER:**
- ✅ Passion project med potensial for inntekt
- ✅ 3-5 års reise til bærekraftig sideinntekt
- ✅ Genuint nyttig for ultraløp-communityet
- ✅ Lært masse underveis, selv om det ikke lykkes

---

## 🤝 Hva Trenger Du Hjelp Med?

**Teknisk:**
- [ ] Sett opp Expo + Supabase
- [ ] Design database schema
- [ ] Bygge UI-komponenter
- [ ] Deployment til TestFlight/Google Play

**Produkt:**
- [ ] Prioritering av features
- [ ] UX design for skjermer
- [ ] Feedback fra beta-testere

**Lansering:**
- [ ] Skrive Reddit-post
- [ ] Strategi for community engagement
- [ ] Måle success metrics

---

## ✨ Start Kommando for Ny Session

**Kopier dette til ny Claude Code-sesjon:**

```
Hi Claude! I'm building an ultrarunning platform. Here's the full context:

PROJECT: Ultrarunning Platform - Phase 1 (GI Tracker + Cutoff Calculator)

GOAL: Build and launch in 7 weeks to validate demand

BACKGROUND:
- I'm an ultrarunner (dogfooding this product)
- 90% of ultrarunners get GI issues - #1 DNF cause
- No app exists to track food → symptoms correlation
- I have technical skills, limited capital (<€10k), working in spare time

TECH STACK (decided):
- Mobile: React Native with Expo
- Backend: Supabase (PostgreSQL + Auth)
- Hosting: Free tiers

PHASE 1 FEATURES:
1. GI Distress Tracker - log food, symptoms, see correlations
2. Cutoff Calculator - calculate pace needed for race cutoffs

I have complete documentation ready:
- Product vision and roadmap
- Database schema
- UI wireframes
- Launch strategy

READ THIS FILE FIRST:
/Users/torelindbergabodsvik/Projects/explore/ULTRARUNNING_PLATFORM_BRIEF.md

FIRST TASK: Help me set up the GitHub repo and initialize Expo app.

Let's start!
```

---

**Dette dokumentet inneholder ALT en ny Claude Code-sesjon trenger for å starte utvikling umiddelbart.**

**Lykke til! 🏃‍♂️⛰️**
